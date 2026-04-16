# DDD & Architecture Hexagonale en Vue 3 + Pinia

> **Théorie complète** : voir skill `clean-ddd-hexagonal` (règles des dépendances, anti-patterns, arbres de décision).
> Ce fichier couvre uniquement la **traduction en Vue 3 + Pinia + TypeScript**.

## Structure de dossiers

```
src/
├── domain/              # DOMAINE : TypeScript pur — ZÉRO import Vue, Pinia, fetch, axios
│   ├── user/
│   │   ├── User.ts      # Entité
│   │   ├── Email.ts     # Value Object
│   │   └── UserRepository.ts  # Interface = port secondaire
│   └── errors.ts
├── application/         # APPLICATION : cas d'utilisation (orchestrent domaine + ports)
│   └── user/
│       └── CreateUserUseCase.ts
├── infrastructure/      # INFRASTRUCTURE : adaptateurs secondaires
│   └── api/
│       └── HttpUserRepository.ts  # Implémente UserRepository via fetch/axios
├── stores/              # ÉTAT APPLICATION : Pinia (coordonne use cases + état UI)
│   └── userStore.ts
└── components/          # ADAPTATEUR PRIMAIRE : composants Vue (appellent les stores)
```

## Entité + Value Object (TypeScript pur)

```typescript
// domain/user/Email.ts
import { DomainError } from '../errors';

export class Email {
  private constructor(private readonly value: string) {}

  static create(raw: string): Email {
    if (!raw.includes('@')) throw new DomainError(`Email invalide : ${raw}`);
    return new Email(raw.toLowerCase().trim());
  }

  toString(): string { return this.value; }
}

// domain/user/User.ts
import { Email } from './Email';

export class User {
  constructor(
    public readonly id: string,
    public readonly email: Email,
    public readonly name: string,
  ) {}

  static create(email: string, name: string): User {
    return new User(crypto.randomUUID(), Email.create(email), name.trim());
  }
}
```

## Port (interface dans le domaine)

```typescript
// domain/user/UserRepository.ts
import type { User } from './User';

export interface UserRepository {
  findById(id: string): Promise<User | null>;
  findByEmail(email: string): Promise<User | null>;
  save(user: User): Promise<void>;
}
```

## Adaptateur HTTP (infrastructure)

```typescript
// infrastructure/api/HttpUserRepository.ts
import type { UserRepository } from '@/domain/user/UserRepository';
import { User, Email } from '@/domain/user/User';

export class HttpUserRepository implements UserRepository {
  constructor(private readonly baseUrl: string) {}

  async findById(id: string): Promise<User | null> {
    const res = await fetch(`${this.baseUrl}/users/${id}`);
    if (res.status === 404) return null;
    const data = await res.json();
    return new User(data.id, Email.create(data.email), data.name);
  }

  async findByEmail(email: string): Promise<User | null> {
    const res = await fetch(`${this.baseUrl}/users?email=${encodeURIComponent(email)}`);
    if (!res.ok) return null;
    const list = await res.json();
    if (!list[0]) return null;
    return new User(list[0].id, Email.create(list[0].email), list[0].name);
  }

  async save(user: User): Promise<void> {
    await fetch(`${this.baseUrl}/users`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ id: user.id, email: user.email.toString(), name: user.name }),
    });
  }
}
```

## Cas d'utilisation (application)

```typescript
// application/user/CreateUserUseCase.ts
import type { UserRepository } from '@/domain/user/UserRepository';
import { User } from '@/domain/user/User';
import { DomainError } from '@/domain/errors';

export interface CreateUserCommand { email: string; name: string }

export class CreateUserUseCase {
  constructor(private readonly repo: UserRepository) {}

  async execute(cmd: CreateUserCommand): Promise<User> {
    const existing = await this.repo.findByEmail(cmd.email);
    if (existing) throw new DomainError('Email déjà utilisé');
    const user = User.create(cmd.email, cmd.name);
    await this.repo.save(user);
    return user;
  }
}
```

## Composition Root (main.ts)

Seul endroit qui connaît les types concrets — câble les adaptateurs aux ports.

```typescript
// main.ts
import { createApp } from 'vue';
import { createPinia } from 'pinia';
import App from './App.vue';
import { HttpUserRepository } from '@/infrastructure/api/HttpUserRepository';
import { CreateUserUseCase } from '@/application/user/CreateUserUseCase';

const userRepo = new HttpUserRepository(import.meta.env.VITE_API_URL);

const app = createApp(App);
app.provide('createUserUseCase', new CreateUserUseCase(userRepo));
app.use(createPinia()).mount('#app');
```

## Store Pinia (état application — NE FAIT PAS de HTTP)

Le store Pinia **appelle les use cases**, il ne contacte pas l'API directement.

```typescript
// stores/userStore.ts
import { defineStore } from 'pinia';
import { ref, inject } from 'vue';
import type { CreateUserUseCase } from '@/application/user/CreateUserUseCase';
import type { User } from '@/domain/user/User';

export const useUserStore = defineStore('user', () => {
  const currentUser = ref<User | null>(null);
  const loading = ref(false);
  const error = ref<string | null>(null);

  const createUserUseCase = inject<CreateUserUseCase>('createUserUseCase')!;

  async function createUser(email: string, name: string) {
    loading.value = true;
    error.value = null;
    try {
      currentUser.value = await createUserUseCase.execute({ email, name });
    } catch (e) {
      error.value = e instanceof Error ? e.message : 'Erreur inconnue';
    } finally {
      loading.value = false;
    }
  }

  return { currentUser, loading, error, createUser };
});
```

## Composant Vue (adaptateur primaire)

```vue
<!-- components/UserForm.vue -->
<script setup lang="ts">
import { ref } from 'vue';
import { useUserStore } from '@/stores/userStore';
import { storeToRefs } from 'pinia';

const store = useUserStore();
const { currentUser, loading, error } = storeToRefs(store);
const email = ref('');
const name = ref('');
</script>

<template>
  <form @submit.prevent="store.createUser(email, name)">
    <input v-model="email" type="email" placeholder="Email" />
    <input v-model="name" placeholder="Nom" />
    <button :disabled="loading" type="submit">Créer</button>
    <p v-if="error" class="text-red-500">{{ error }}</p>
    <p v-if="currentUser">Créé : {{ currentUser.name }}</p>
  </form>
</template>
```

## Anti-patterns à éviter

| Anti-pattern | Problème | Solution |
|---|---|---|
| `fetch()` dans le store Pinia | Le store connaît HTTP | Passer par le use case |
| `fetch()` dans un composant | Le composant connaît HTTP | Passer par le store |
| Logique métier dans un composant | Couplage UI/domaine | Déplacer dans `domain/` ou `application/` |
| Entité domaine avec `ref()` de Vue | Domaine dépend de Vue | Entités en TypeScript pur |
| Store Pinia = Repository | Confusion des rôles | Store = état UI, Repository = accès données |
| Importer axios dans le domaine | Violation de la règle des dépendances | Axios uniquement dans `infrastructure/` |

## Règle des dépendances

```
components/ → stores/ → application/ → domain/
infrastructure/ → domain/   (implémente ses interfaces)
main.ts → tout              (composition root uniquement)
```

`domain/` n'importe **jamais** Vue, Pinia, fetch, axios, ou tout autre outil externe.
