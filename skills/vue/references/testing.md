# Testing Vue Components with Vitest

## Component Testing

```typescript
// Counter.test.ts
import { mount } from '@vue/test-utils';
import { describe, it, expect } from 'vitest';
import Counter from '@/components/Counter.vue';

describe('Counter', () => {
  it('renders initial count', () => {
    const wrapper = mount(Counter);
    expect(wrapper.text()).toContain('Count: 0');
  });

  it('increments on click', async () => {
    const wrapper = mount(Counter);
    await wrapper.find('button').trigger('click');
    expect(wrapper.text()).toContain('Count: 1');
  });

  it('accepts props', () => {
    const wrapper = mount(Counter, { props: { initialCount: 10 } });
    expect(wrapper.text()).toContain('Count: 10');
  });

  it('emits events', async () => {
    const wrapper = mount(Counter);
    await wrapper.find('button').trigger('click');
    expect(wrapper.emitted('update')).toBeTruthy();
    expect(wrapper.emitted('update')![0]).toEqual([1]);
  });
});
```

## Testing with Pinia

```typescript
import { mount } from '@vue/test-utils';
import { createPinia, setActivePinia } from 'pinia';
import { beforeEach, describe, it, expect } from 'vitest';
import UserProfile from '@/components/UserProfile.vue';
import { useUserStore } from '@/stores/user';

describe('UserProfile', () => {
  beforeEach(() => {
    setActivePinia(createPinia());
  });

  it('displays user when logged in', () => {
    const userStore = useUserStore();
    userStore.user = { id: 1, firstName: 'Alice', lastName: 'Smith' };

    const wrapper = mount(UserProfile);
    expect(wrapper.text()).toContain('Alice Smith');
  });

  it('shows login prompt when not logged in', () => {
    const wrapper = mount(UserProfile);
    expect(wrapper.text()).toContain('Please log in');
  });
});
```

## Testing with Vue Router

```typescript
import { mount } from '@vue/test-utils';
import { createRouter, createMemoryHistory } from 'vue-router';
import { describe, it, expect } from 'vitest';
import App from '@/App.vue';

describe('Router', () => {
  it('navigates to about page', async () => {
    const router = createRouter({
      history: createMemoryHistory(),
      routes: [
        { path: '/', component: { template: '<div>Home</div>' } },
        { path: '/about', component: { template: '<div>About</div>' } }
      ]
    });

    const wrapper = mount(App, {
      global: { plugins: [router] }
    });

    await router.push('/about');
    await router.isReady();
    expect(wrapper.text()).toContain('About');
  });
});
```

## Testing Composables

```typescript
import { describe, it, expect } from 'vitest';
import { useFetch } from '@/composables/useFetch';
import { flushPromises } from '@vue/test-utils';

// Mock fetch globally
globalThis.fetch = vi.fn();

describe('useFetch', () => {
  it('fetches data', async () => {
    (fetch as any).mockResolvedValueOnce({
      ok: true,
      json: () => Promise.resolve({ name: 'Alice' })
    });

    const { data, loading, execute } = useFetch<{ name: string }>('/api/user');
    expect(loading.value).toBe(false);

    execute();
    expect(loading.value).toBe(true);

    await flushPromises();
    expect(loading.value).toBe(false);
    expect(data.value).toEqual({ name: 'Alice' });
  });
});
```
