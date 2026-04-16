---
name: vue
description: Vue 3 - Progressive JavaScript framework with Composition API, reactivity system, single-file components, Vite integration, TypeScript support
version: 2.0.0
category: toolchain
author: Claude MPM Team
license: MIT
progressive_disclosure:
  entry_point:
    summary: "Progressive JavaScript framework: Composition API with setup(), reactive refs/computed, Vue Router, Pinia state, TypeScript, Vite"
    when_to_use: "Interactive UIs with gradual adoption, SPAs with Vue Router, progressive web apps, TypeScript projects with Vue DevTools"
    quick_start: "1. npm create vue@latest 2. Choose TypeScript + Router + Pinia 3. Use setup() with ref/reactive 4. npm run dev"
  context_limit: 80
tags:
  - vue
  - vue3
  - composition-api
  - reactivity
  - sfc
  - pinia
  - router
  - vite
  - typescript
  - frontend
requires_tools: []
---

# Vue 3 - Progressive JavaScript Framework

## Overview

Vue 3 is a progressive framework for building user interfaces with the **Composition API**, a fine-grained **reactivity system**, and **single-file components** (.vue files).

```bash
npm create vue@latest my-app    # Choose TypeScript + Router + Pinia
cd my-app && npm install && npm run dev
```

**Extended guides:**
- **Architecture DDD/Hexagonale**: See [references/ddd-hexagonal.md](references/ddd-hexagonal.md) — Lire UNIQUEMENT si le projet utilise DDD/hexagonal (CLAUDE.md le mentionne, ou dossiers `domain/`+`application/`+`infrastructure/` existent, ou demande explicite) — domain layer, ports, adapters HTTP, use cases, Pinia comme état applicatif.
- **Vue Router**: See [references/router.md](references/router.md) for routing, guards, lazy loading
- **Pinia**: See [references/pinia.md](references/pinia.md) for state management
- **Testing**: See [references/testing.md](references/testing.md) for Vitest + Vue Test Utils

## Composition API

### Reactive State

```vue
<script setup lang="ts">
import { ref, reactive, computed, onMounted } from 'vue';

// ref() - primitives and objects (needs .value in script, auto-unwrapped in template)
const count = ref(0);
const user = ref({ name: 'Alice', age: 30 });
count.value++;

// reactive() - objects only (no .value needed)
const state = reactive({
  todos: [] as { id: number; text: string; done: boolean }[],
  filter: 'all'
});

// Computed
const activeTodos = computed(() => state.todos.filter(t => !t.done));
const progress = computed(() =>
  state.todos.length ? (state.todos.filter(t => t.done).length / state.todos.length) * 100 : 0
);

// Writable computed
const fullName = computed({
  get: () => `${user.value.name}`,
  set: (val: string) => { user.value.name = val; }
});

onMounted(() => fetchData());
</script>

<template>
  <p>Count: {{ count }}</p>
  <p>User: {{ user.name }}</p>
  <p>Active: {{ activeTodos.length }} | Progress: {{ progress.toFixed(1) }}%</p>
</template>
```

### Watchers

```vue
<script setup lang="ts">
import { ref, watch, watchEffect } from 'vue';

const count = ref(0);
const user = ref({ name: 'Alice' });

// Explicit dependency
watch(count, (newVal, oldVal) => console.log(`${oldVal} -> ${newVal}`));

// Watch object property (getter)
watch(() => user.value.name, (newName) => console.log(newName));

// Deep watch
watch(user, (val) => console.log('deep change'), { deep: true });

// Auto-tracking
watchEffect(() => console.log(`Count: ${count.value}, User: ${user.value.name}`));

// With cleanup
watchEffect((onCleanup) => {
  const timer = setTimeout(() => {}, 1000);
  onCleanup(() => clearTimeout(timer));
});
</script>
```

## Components

### Props with defineProps

```vue
<script setup lang="ts">
interface Props {
  title: string;
  count?: number;
  tags?: string[];
}

const props = withDefaults(defineProps<Props>(), {
  count: 0,
  tags: () => []
});
</script>

<template>
  <h1>{{ title }}</h1>
  <span v-for="tag in tags" :key="tag">{{ tag }}</span>
</template>
```

### Events with defineEmits

```vue
<script setup lang="ts">
const emit = defineEmits<{
  update: [value: number];
  submit: [data: { name: string; email: string }];
}>();

function handleClick() {
  emit('update', 42);
}
</script>
```

### v-model with defineModel (Vue 3.4+)

Preferred approach — replaces the manual `defineProps` + `defineEmits` pattern:

```vue
<!-- CustomInput.vue -->
<script setup lang="ts">
const model = defineModel<string>();
</script>

<template>
  <input v-model="model" />
</template>

<!-- Parent.vue -->
<script setup lang="ts">
import { ref } from 'vue';
import CustomInput from './CustomInput.vue';
const search = ref('');
</script>

<template>
  <CustomInput v-model="search" />
</template>
```

Multiple v-model bindings:

```vue
<!-- UserForm.vue -->
<script setup lang="ts">
const firstName = defineModel<string>('firstName');
const lastName = defineModel<string>('lastName');
</script>

<template>
  <input v-model="firstName" />
  <input v-model="lastName" />
</template>

<!-- Parent: <UserForm v-model:first-name="first" v-model:last-name="last" /> -->
```

### Slots

```vue
<!-- Card.vue -->
<template>
  <div class="card">
    <!-- Default slot -->
    <div class="card-body">
      <slot />
    </div>

    <!-- Named slots -->
    <header class="card-header">
      <slot name="header">Default Header</slot>
    </header>
    <footer>
      <slot name="footer" />
    </footer>
  </div>
</template>

<!-- Parent.vue -->
<template>
  <Card>
    <template #header>
      <h2>My Title</h2>
    </template>
    <p>Default slot content</p>
    <template #footer>
      <button>OK</button>
    </template>
  </Card>
</template>
```

Scoped slots (pass data from child to parent):

```vue
<!-- ItemList.vue -->
<script setup lang="ts">
defineProps<{ items: { id: number; name: string }[] }>();
</script>

<template>
  <ul>
    <li v-for="item in items" :key="item.id">
      <slot name="item" :item="item" :index="items.indexOf(item)">
        {{ item.name }}
      </slot>
    </li>
  </ul>
</template>

<!-- Parent.vue -->
<template>
  <ItemList :items="items">
    <template #item="{ item, index }">
      <strong>{{ index + 1 }}.</strong> {{ item.name }}
    </template>
  </ItemList>
</template>
```

### defineExpose

Expose component methods/properties to parent via template refs:

```vue
<!-- Child.vue -->
<script setup lang="ts">
import { ref } from 'vue';
const count = ref(0);
function reset() { count.value = 0; }

defineExpose({ count, reset });
</script>

<!-- Parent.vue -->
<script setup lang="ts">
import { ref } from 'vue';
import Child from './Child.vue';
const childRef = ref<InstanceType<typeof Child>>();
// Access: childRef.value?.reset()
</script>

<template>
  <Child ref="childRef" />
</template>
```

### Teleport

Render content at a different DOM location (modals, toasts):

```vue
<template>
  <button @click="showModal = true">Open</button>
  <Teleport to="body">
    <div v-if="showModal" class="modal-overlay">
      <div class="modal">
        <slot />
        <button @click="showModal = false">Close</button>
      </div>
    </div>
  </Teleport>
</template>
```

## Template Syntax

```vue
<script setup lang="ts">
import { ref, reactive } from 'vue';

const isActive = ref(true);
const items = ref(['Apple', 'Banana', 'Cherry']);
const formData = reactive({ username: '', agree: false });
</script>

<template>
  <!-- Class/style binding -->
  <div :class="{ active: isActive, 'text-danger': !isActive }"></div>
  <div :style="{ color: isActive ? 'green' : 'gray' }"></div>

  <!-- Conditional -->
  <p v-if="isActive">Active</p>
  <p v-else>Inactive</p>
  <p v-show="isActive">Toggle display CSS</p>

  <!-- List (always use unique :key) -->
  <li v-for="(item, i) in items" :key="item">{{ i + 1 }}. {{ item }}</li>

  <!-- Events with modifiers -->
  <form @submit.prevent="handleSubmit">
    <input v-model="formData.username" @keyup.enter="handleSubmit" />
    <input type="checkbox" v-model="formData.agree" />
    <button @click.stop="handleClick">Submit</button>
  </form>
</template>
```

## Lifecycle Hooks

```vue
<script setup lang="ts">
import { onMounted, onBeforeUnmount, onErrorCaptured } from 'vue';

onMounted(() => { /* DOM ready, fetch data */ });
onBeforeUnmount(() => { /* cleanup subscriptions, timers */ });
onErrorCaptured((err, instance, info) => {
  console.error(err, info);
  return false; // prevent propagation
});
</script>
```

Full order: `onBeforeMount` -> `onMounted` -> `onBeforeUpdate` -> `onUpdated` -> `onBeforeUnmount` -> `onUnmounted`

## Provide / Inject

```vue
<!-- Provider.vue -->
<script setup lang="ts">
import { ref, provide } from 'vue';
import type { InjectionKey } from 'vue';

interface Theme { primary: string; secondary: string }
export const ThemeKey: InjectionKey<Ref<Theme>> = Symbol('theme');

const theme = ref<Theme>({ primary: '#007bff', secondary: '#6c757d' });

// Pass the ref itself to preserve reactivity (NOT theme.value)
provide(ThemeKey, theme);
</script>

<!-- Consumer.vue (any depth) -->
<script setup lang="ts">
import { inject } from 'vue';
import { ThemeKey } from './Provider.vue';

const theme = inject(ThemeKey);
const permissions = inject<string[]>('permissions', []);
</script>

<template>
  <div :style="{ color: theme?.primary }">Themed content</div>
</template>
```

## Composables

```typescript
// composables/useFetch.ts
import { ref, type Ref } from 'vue';

export function useFetch<T>(url: string, options: { immediate?: boolean } = {}) {
  const data = ref<T | null>(null) as Ref<T | null>;
  const error = ref<Error | null>(null);
  const loading = ref(false);

  async function execute() {
    loading.value = true;
    error.value = null;
    try {
      const res = await fetch(url);
      if (!res.ok) throw new Error(res.statusText);
      data.value = await res.json();
    } catch (e) {
      error.value = e as Error;
    } finally {
      loading.value = false;
    }
  }

  if (options.immediate) execute();
  return { data, error, loading, execute };
}
```

```vue
<script setup lang="ts">
import { useFetch } from '@/composables/useFetch';

const { data: user, loading, error } = useFetch<{ name: string }>('/api/user', { immediate: true });
</script>

<template>
  <div v-if="loading">Loading...</div>
  <div v-else-if="error">{{ error.message }}</div>
  <div v-else>{{ user?.name }}</div>
</template>
```

## Async Components & Suspense

```vue
<script setup lang="ts">
import { defineAsyncComponent } from 'vue';

const HeavyChart = defineAsyncComponent(() => import('@/components/HeavyChart.vue'));
</script>

<template>
  <Suspense>
    <template #default><HeavyChart /></template>
    <template #fallback>Loading chart...</template>
  </Suspense>
</template>
```

## Generic Components

```vue
<script setup lang="ts" generic="T extends { id: number }">
defineProps<{ items: T[]; selected?: T }>();
const emit = defineEmits<{ select: [item: T] }>();
</script>

<template>
  <div v-for="item in items" :key="item.id" @click="emit('select', item)">
    <slot :item="item">{{ item.id }}</slot>
  </div>
</template>
```

## Best Practices

1. Use `<script setup>` with Composition API over Options API
2. Prefer `ref()` everywhere; use `reactive()` only for complex objects
3. Use `defineModel()` for v-model (3.4+), not manual props+emits
4. Always `:key` v-for loops with unique IDs
5. Use Pinia over Vuex for state management
6. Lazy-load routes and heavy components
7. Extract reusable logic into composables (`use*` naming)
8. Use `provide`/`inject` with `InjectionKey<T>` for type safety
