# Pinia State Management

## Store Definition (Composition API — recommended)

```typescript
// stores/counter.ts
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';

export const useCounterStore = defineStore('counter', () => {
  // State
  const count = ref(0);

  // Getters
  const doubleCount = computed(() => count.value * 2);

  // Actions
  function increment() { count.value++; }
  function decrement() { count.value--; }

  async function fetchCount() {
    const res = await fetch('/api/count');
    count.value = (await res.json()).count;
  }

  // $reset() must be implemented manually in setup stores
  function $reset() {
    count.value = 0;
  }

  return { count, doubleCount, increment, decrement, fetchCount, $reset };
});
```

> **Important**: `$reset()` is NOT automatically available on setup stores (Composition API).
> You must implement it manually. It only works automatically with Options API stores.

## Options API Store (alternative)

```typescript
// stores/user.ts
import { defineStore } from 'pinia';

interface User { id: number; firstName: string; lastName: string }

export const useUserStore = defineStore('user', {
  state: () => ({
    user: null as User | null,
    token: ''
  }),
  getters: {
    isLoggedIn: (state) => state.user !== null,
    fullName: (state) => state.user ? `${state.user.firstName} ${state.user.lastName}` : ''
  },
  actions: {
    async login(email: string, password: string) {
      const res = await fetch('/api/login', {
        method: 'POST',
        body: JSON.stringify({ email, password })
      });
      const data = await res.json();
      this.user = data.user;
      this.token = data.token;
    },
    logout() {
      this.user = null;
      this.token = '';
    }
  }
  // $reset() works automatically with Options API stores
});
```

## Using Stores

```vue
<script setup lang="ts">
import { useCounterStore } from '@/stores/counter';
import { storeToRefs } from 'pinia';

const store = useCounterStore();

// Destructure reactive state with storeToRefs (preserves reactivity)
const { count, doubleCount } = storeToRefs(store);

// Actions can be destructured directly (not reactive)
const { increment, decrement } = store;

// Batch updates
store.$patch({ count: 10 });
</script>

<template>
  <p>{{ count }} (x2: {{ doubleCount }})</p>
  <button @click="increment">+</button>
  <button @click="decrement">-</button>
</template>
```

## Store Composition

```typescript
// stores/cart.ts
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';
import { useUserStore } from './user';

export const useCartStore = defineStore('cart', () => {
  const items = ref<{ id: number; price: number; quantity: number }[]>([]);
  const userStore = useUserStore();

  const total = computed(() =>
    items.value.reduce((sum, item) => sum + item.price * item.quantity, 0)
  );

  const canCheckout = computed(() => userStore.isLoggedIn && items.value.length > 0);

  async function checkout() {
    if (!canCheckout.value) return;
    await fetch('/api/checkout', {
      method: 'POST',
      headers: { Authorization: `Bearer ${userStore.token}` },
      body: JSON.stringify({ items: items.value })
    });
    items.value = [];
  }

  return { items, total, canCheckout, checkout };
});
```
