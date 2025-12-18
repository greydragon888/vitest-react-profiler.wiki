# Best Practices

Tips and recommendations for effective performance testing.

## Table of Contents

- [General Guidelines](#general-guidelines)
- [When to Use Which API](#when-to-use-which-api)
- [Performance Budgets](#performance-budgets)
- [Testing Strategies](#testing-strategies)
- [Common Pitfalls](#common-pitfalls)
- [CI/CD Integration](#cicd-integration)

---

## General Guidelines

### 1. Automatic Cleanup

All profiled components are automatically cleared between tests - no manual cleanup needed!

```typescript
// ✅ No cleanup needed
it('test 1', () => {
  const Profiled = withProfiler(MyComponent);
  render(<Profiled />);
  expect(Profiled).toHaveRenderedTimes(1);
});

it('test 2', () => {
  // Profiled component from test 1 is automatically cleared
  const Profiled = withProfiler(MyComponent);
  render(<Profiled />);
  expect(Profiled).toHaveRenderedTimes(1); // ✅ Clean slate
});
```

---

### 2. Use Descriptive Names

Give profiled components meaningful names for better debugging:

```typescript
// ✅ Good
const ProfiledDashboard = withProfiler(UserDashboard, "UserDashboard");

// ❌ Less helpful
const Profiled = withProfiler(UserDashboard);
```

---

### 3. Test With Real Data

Use production-like data sizes for meaningful results:

```typescript
// ❌ Unrealistic
it('should render list efficiently', () => {
  const ProfiledList = withProfiler(ItemList);
  render(<ProfiledList items={[1, 2, 3]} />);
  expect(ProfiledList).toHaveRenderedTimes(1);
});

// ✅ Realistic
it('should render list efficiently', () => {
  const ProfiledList = withProfiler(ItemList);
  const items = Array.from({ length: 1000 }, (_, i) => ({ id: i }));
  render(<ProfiledList items={items} />);
  expect(ProfiledList).toHaveRenderedTimes(1);
});
```

---

## When to Use Which API

### `withProfiler()` + `render()`

**Use when:**

- You need fine-grained control
- Sharing profiled component across tests
- Testing complex scenarios

```typescript
describe('MyComponent', () => {
  let ProfiledComponent: ProfiledComponent<Props>;

  beforeEach(() => {
    ProfiledComponent = withProfiler(MyComponent);
  });

  it('test 1', () => {
    render(<ProfiledComponent value={1} />);
    expect(ProfiledComponent).toHaveRenderedTimes(1);
  });

  it('test 2', () => {
    render(<ProfiledComponent value={2} />);
    expect(ProfiledComponent).toHaveRenderedTimes(1);
  });
});
```

---

### `renderProfiled()`

**Use when:**

- Writing quick tests
- One profiled component per test
- Prefer concise code

```typescript
it('should handle prop updates', () => {
  const { component, rerender } = renderProfiled(MyComponent, { value: 1 });

  expect(component).toHaveRenderedTimes(1);

  rerender({ value: 2 });

  expect(component).toHaveRenderedTimes(2);
});
```

---

## Performance Budgets

Set realistic performance goals and test against them.

### Example: Render Count Budget

```typescript
const MAX_RENDERS_ON_MOUNT = 1;
const MAX_RENDERS_ON_UPDATE = 2;

describe('Performance budgets', () => {
  it('should not exceed mount budget', () => {
    const Profiled = withProfiler(ExpensiveComponent);
    render(<Profiled />);

    expect(Profiled.getRenderCount()).toBeLessThanOrEqual(MAX_RENDERS_ON_MOUNT);
  });

  it('should not exceed update budget', () => {
    const Profiled = withProfiler(ExpensiveComponent);
    const { rerender } = render(<Profiled value={1} />);

    rerender(<Profiled value={2} />);

    expect(Profiled.getRenderCount()).toBeLessThanOrEqual(MAX_RENDERS_ON_UPDATE);
  });
});
```

---

### Custom Performance Matcher

```typescript
// test-utils/matchers.ts
expect.extend({
  toMeetPerformanceBudget(component: ProfiledComponent<any>, budget: number) {
    const actual = component.getRenderCount();
    const pass = actual <= budget;

    return {
      pass,
      message: () =>
        pass
          ? `Expected component to exceed budget of ${budget} renders, but it rendered ${actual} times`
          : `Expected component to stay within budget of ${budget} renders, but it rendered ${actual} times`,
    };
  },
});

// Usage
it('should meet performance budget', () => {
  const Profiled = withProfiler(MyComponent);
  render(<Profiled />);

  expect(Profiled).toMeetPerformanceBudget(2);
});
```

---

## Testing Strategies

### Test Memoization

Always verify memoization works:

```typescript
const MemoComponent = memo(({ data }) => <Visualization data={data} />);

it('should respect memo', () => {
  const Profiled = withProfiler(MemoComponent);
  const MemoProfiled = memo(Profiled); // ⚠️ Important!

  const data = { value: 1 };
  const { rerender } = render(<MemoProfiled data={data} />);

  // Same reference - no re-render
  rerender(<MemoProfiled data={data} />);
  expect(Profiled).toHaveRenderedTimes(1);
});
```

---

### Test State Updates

Verify state updates don't cause extra renders:

```typescript
it('should batch state updates', () => {
  const Profiled = withProfiler(MultiStateComponent);
  const { getByText } = render(<Profiled />);

  // Trigger multiple state updates
  fireEvent.click(getByText("Update All"));

  // React should batch them into 1 render
  expect(Profiled).toHaveRenderedTimes(2); // mount + batched update
});
```

---

## Common Pitfalls

### Pitfall 1: Forgetting memo Wrapper for Profiled Component

```typescript
// ❌ Wrong - Profiler bypasses memo
const Profiled = withProfiler(memo(Component));
const { rerender } = render(<Profiled data={data} />);
rerender(<Profiled data={data} />);
expect(Profiled).toHaveRenderedTimes(1); // ❌ Fails!

// ✅ Correct - Additional memo wrapper
const Profiled = withProfiler(memo(Component));
const MemoProfiled = memo(Profiled);
const { rerender } = render(<MemoProfiled data={data} />);
rerender(<MemoProfiled data={data} />);
expect(Profiled).toHaveRenderedTimes(1); // ✅ Passes!
```

---

### Pitfall 2: Timing Issues in Async Tests

```typescript
// ❌ Wrong - May miss render
fireEvent.click(button);
const info = await Profiled.waitForNextRender();

// ✅ Correct - Wait before action
const promise = Profiled.waitForNextRender();
fireEvent.click(button);
const info = await promise;
```

---

### Pitfall 3: React.StrictMode

Remember that StrictMode doubles renders in development:

```typescript
// ⚠️ May fail in development with StrictMode
expect(ProfiledHook).toHaveRenderedTimes(1);

// ✅ Tolerant of StrictMode
expect(ProfiledHook.getRenderCount()).toBeGreaterThanOrEqual(1);
```

---

## CI/CD Integration

### Fail on Performance Regression

```typescript
describe('Performance regression tests', () => {
  it('should not regress on render count', () => {
    const Profiled = withProfiler(CriticalComponent);
    render(<Profiled />);

    // Hard limit based on baseline
    expect(Profiled.getRenderCount()).toBeLessThanOrEqual(3);
  });
});
```

---

### Generate Performance Reports

```typescript
// vitest.setup.ts
afterEach(() => {
  const results = getAllProfiledComponents().map(c => ({
    name: c.displayName,
    renders: c.getRenderCount(),
  }));

  // Log for CI analysis
  console.log(JSON.stringify(results, null, 2));
});
```

---

## See Also

- [API Reference](API-Reference.md) - Full API documentation
- [Examples](Examples.md) - Real-world usage
- [Troubleshooting](Troubleshooting.md) - Common issues