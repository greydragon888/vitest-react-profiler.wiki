# Advanced Usage

Advanced patterns and techniques.

## Table of Contents

- [Custom Matchers](#custom-matchers)
- [Integration with Other Tools](#integration-with-other-tools)
- [Performance Benchmarking](#performance-benchmarking)
- [Debugging Render Issues](#debugging-render-issues)
- [Memory Leak Detection](#memory-leak-detection)

---

## Custom Matchers

Create domain-specific assertions.

### Example: Custom Render Budget Matcher

```typescript
// test-utils/custom-matchers.ts
import type { ProfiledComponent } from "vitest-react-profiler";

declare module "vitest" {
  interface Assertion<T = any> {
    toHaveRenderedOnlyOnMount(): void;
    toMeetRenderBudget(budget: number): void;
  }
}

expect.extend({
  toHaveRenderedOnlyOnMount(component: ProfiledComponent<any>) {
    const renderCount = component.getRenderCount();
    const pass = renderCount === 1 && component.hasMounted();

    return {
      pass,
      message: () =>
        pass
          ? `Expected component to render more than once`
          : `Expected component to render only on mount, but it rendered ${renderCount} times`,
    };
  },

  toMeetRenderBudget(component: ProfiledComponent<any>, budget: number) {
    const actual = component.getRenderCount();
    const pass = actual <= budget;

    return {
      pass,
      message: () =>
        pass
          ? `Expected component to exceed render budget of ${budget}, but it rendered ${actual} times`
          : `Expected component to meet render budget of ${budget}, but it rendered ${actual} times`,
    };
  },
});
```

**Usage:**

```typescript
it('should render efficiently', () => {
  const Profiled = withProfiler(MyComponent);
  render(<Profiled />);

  expect(Profiled).toHaveRenderedOnlyOnMount();
  expect(Profiled).toMeetRenderBudget(2);
});
```

---

## Integration with Other Tools

### With React Testing Library

vitest-react-profiler works seamlessly with RTL:

```typescript
import { render, screen, fireEvent } from '@testing-library/react';
import { withProfiler } from 'vitest-react-profiler';

it('should integrate with RTL', () => {
  const Profiled = withProfiler(Counter);
  render(<Profiled />);

  const button = screen.getByRole('button');
  fireEvent.click(button);

  expect(Profiled).toHaveRenderedTimes(2);
  expect(screen.getByText('1')).toBeInTheDocument();
});
```

---

### With MSW (Mock Service Worker)

```typescript
import { rest } from 'msw';
import { setupServer } from 'msw/node';

const server = setupServer(
  rest.get('/api/data', (req, res, ctx) => {
    return res(ctx.json({ result: 'success' }));
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

it('should handle API calls', async () => {
  const Profiled = withProfiler(DataComponent);
  render(<Profiled />);

  // Wait for API response
  await expect(Profiled).toEventuallyRenderTimes(2);

  expect(screen.getByText('success')).toBeInTheDocument();
});
```

---

## Performance Benchmarking

Compare performance between implementations.

```typescript
import { performance } from 'perf_hooks';

describe('Performance comparison', () => {
  it('implementation A', () => {
    const Profiled = withProfiler(ImplementationA);
    const start = performance.now();

    render(<Profiled items={largeDataset} />);

    const duration = performance.now() - start;

    expect(Profiled).toHaveRenderedTimes(1);
    expect(duration).toBeLessThan(100); // 100ms budget
  });

  it('implementation B', () => {
    const Profiled = withProfiler(ImplementationB);
    const start = performance.now();

    render(<Profiled items={largeDataset} />);

    const duration = performance.now() - start;

    expect(Profiled).toHaveRenderedTimes(1);
    expect(duration).toBeLessThan(50); // B should be 2x faster
  });
});
```

---

## Debugging Render Issues

### Logging Render History

```typescript
it('should debug render issues', () => {
  const Profiled = withProfiler(ProblematicComponent);
  render(<Profiled />);

  // Log full render history
  const history = Profiled.getRenderHistory();
  console.log('Render history:', history);

  // Log by phase
  const mounts = Profiled.getRendersByPhase('mount');
  const updates = Profiled.getRendersByPhase('update');

  console.log(`Mounts: ${mounts.length}, Updates: ${updates.length}`);
});
```

---

### Real-Time Monitoring

```typescript
it('should monitor renders in real-time', () => {
  const Profiled = withProfiler(MyComponent);

  // Subscribe to all renders
  const unsubscribe = Profiled.onRender((info) => {
    console.log(`
      Render #${info.count}
      Phase: ${info.phase}
      History: [${info.history.join(', ')}]
    `);
  });

  render(<Profiled />);

  // Trigger actions...

  unsubscribe();
});
```

---

## Memory Leak Detection

Verify that subscriptions don't cause memory leaks.

```typescript
describe('Memory leak prevention', () => {
  it('should cleanup subscriptions', () => {
    const Profiled = withProfiler(MyComponent);
    render(<Profiled />);

    const unsubscribes: Array<() => void> = [];

    // Create multiple subscriptions
    for (let i = 0; i < 100; i++) {
      unsubscribes.push(
        Profiled.onRender(() => {
          // Handler
        })
      );
    }

    // Cleanup all
    unsubscribes.forEach(fn => fn());

    // Verify no memory leaks by triggering render
    const { rerender } = render(<Profiled key="new" />);
    rerender(<Profiled key="new2" />);

    // Should work without errors
    expect(Profiled.getRenderCount()).toBeGreaterThan(0);
  });
});
```

---

## See Also

- [API Reference](API-Reference) - Full API documentation
- [Best Practices](Best-Practices) - Recommendations
- [Troubleshooting](Troubleshooting) - Common issues