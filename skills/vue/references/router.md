# Vue Router

## Setup

```typescript
// router/index.ts
import { createRouter, createWebHistory } from 'vue-router';
import type { RouteRecordRaw } from 'vue-router';

const routes: RouteRecordRaw[] = [
  { path: '/', name: 'Home', component: () => import('@/views/Home.vue') },
  { path: '/about', name: 'About', component: () => import('@/views/About.vue') },
  {
    path: '/user/:id',
    name: 'User',
    component: () => import('@/views/User.vue'),
    props: true // pass route params as props
  },
  {
    path: '/dashboard',
    name: 'Dashboard',
    component: () => import('@/views/Dashboard.vue'),
    meta: { requiresAuth: true }
  },
  { path: '/:pathMatch(.*)*', name: 'NotFound', component: () => import('@/views/NotFound.vue') }
];

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes
});

export default router;
```

## Navigation

```vue
<script setup lang="ts">
import { useRouter, useRoute } from 'vue-router';
import { computed } from 'vue';

const router = useRouter();
const route = useRoute();

const userId = computed(() => route.params.id);

function goToUser(id: number) {
  router.push({ name: 'User', params: { id } });
}
</script>

<template>
  <nav>
    <RouterLink to="/">Home</RouterLink>
    <RouterLink :to="{ name: 'User', params: { id: 123 } }">User 123</RouterLink>
  </nav>
  <RouterView />
</template>
```

## Navigation Guards

Use the **return-based** pattern (Vue Router 4+). The `next()` callback is legacy and should be avoided.

```typescript
// Global guard — return false, a route location, or nothing
router.beforeEach(async (to, from) => {
  const isAuthenticated = checkAuth();

  if (to.meta.requiresAuth && !isAuthenticated) {
    // Redirect to login, preserve intended destination
    return { name: 'Login', query: { redirect: to.fullPath } };
  }
  // return nothing (or true) to allow navigation
});

// After hook
router.afterEach((to) => {
  document.title = `${to.meta.title || 'App'} - My App`;
});

// Per-route guard
const routes = [
  {
    path: '/admin',
    component: () => import('@/views/Admin.vue'),
    beforeEnter: (to, from) => {
      if (!isAdmin()) return '/unauthorized';
    }
  }
];
```

```vue
<!-- Component guards -->
<script setup lang="ts">
import { ref } from 'vue';
import { onBeforeRouteLeave, onBeforeRouteUpdate } from 'vue-router';

const hasUnsavedChanges = ref(false);

onBeforeRouteLeave(() => {
  if (hasUnsavedChanges.value) {
    return window.confirm('Unsaved changes. Leave anyway?');
  }
});

onBeforeRouteUpdate((to) => {
  fetchData(to.params.id);
});
</script>
```

## Nested Routes

```typescript
const routes = [
  {
    path: '/settings',
    component: () => import('@/views/Settings.vue'),
    children: [
      { path: '', component: () => import('@/views/settings/General.vue') },
      { path: 'profile', component: () => import('@/views/settings/Profile.vue') },
      { path: 'security', component: () => import('@/views/settings/Security.vue') }
    ]
  }
];
```

```vue
<!-- Settings.vue must include <RouterView /> for child routes -->
<template>
  <nav>
    <RouterLink to="/settings">General</RouterLink>
    <RouterLink to="/settings/profile">Profile</RouterLink>
    <RouterLink to="/settings/security">Security</RouterLink>
  </nav>
  <RouterView />
</template>
```
