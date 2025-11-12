Test React hooks for performance and render behavior.

## Table of Contents

- [Basic Usage](#basic-usage)
- [Simplified API](#simplified-api-with-createhookprofiler)
- [Detecting Extra Renders](#detecting-extra-renders)
- [Batch Testing](#batch-testing)
- [React.StrictMode Behavior](#reactstrictmode-behavior)
- [Examples](#examples)

---

## Basic Usage

### `profileHook(hook, initialProps?)`

Profile a React hook to track render behavior.

**Signature:**
```typescript
function profileHook<T, P>(
  hook: (props: P) => T,
  initialProps?: P
): ProfileHookResult<T, P>
```

**Example:**
```typescript
import { profileHook } from "vitest-react-profiler";

it('should not cause extra renders', () => {
  const { ProfiledHook } = profileHook(() => useMyHook());

  // Expect only 1 render on mount
  expect(ProfiledHook).toHaveRenderedTimes(1);
});
```

---

## Detecting Extra Renders

Common anti-pattern: Using `useEffect` to sync state instead of deriving it.

### ❌ Bad Hook (Extra Render)

```typescript
function useBadHook(value: number) {
  const [state, setState] = useState(value);

  useEffect(() => {
    setState(value * 2); // ⚠️ Extra render!
  }, [value]);

  return state;
}
```

**Test:**
```typescript
const { ProfiledHook } = profileHook(
  ({ value }) => useBadHook(value),
  { value: 1 }
);

// ❌ Detected: mount + effect = 2 renders
expect(ProfiledHook).toHaveRenderedTimes(2);
```

---

### ✅ Good Hook (No Extra Render)

```typescript
function useGoodHook(value: number) {
  const [multiplier] = useState(2);
  return value * multiplier; // ✅ Derived directly
}
```

**Test:**
```typescript
const { ProfiledHook } = profileHook(
  ({ value }) => useGoodHook(value),
  { value: 1 }
);

// ✅ Perfect: only mount
expect(ProfiledHook).toHaveRenderedTimes(1);
```

---

## Simplified API with `createHookProfiler`

For cleaner tests with built-in assertions:

```typescript
import { createHookProfiler } from "vitest-react-profiler";

it('should handle rerenders correctly', () => {
  const profiler = createHookProfiler(
    ({ value }) => useMyHook(value),
    { value: 1 }
  );

  profiler.expectRenderCount(1); // Throws if not 1

  profiler.rerender({ value: 2 });
  profiler.expectRenderCount(2);

  // Access return value
  const result = profiler.getResult();
});
```

**API:**
```typescript
interface HookProfiler<T, P> {
  ProfiledHook: ProfiledComponent<P>;
  result: T;
  rerender: (props: P) => void;
  expectRenderCount: (expected: number) => void;
  getResult: () => T;
}
```

---

## Batch Testing

Test multiple values with `forEach`:

```typescript
describe('useMyHook edge cases', () => {
  [0, -1, 10, 100, Number.MAX_SAFE_INTEGER].forEach((value) => {
    it(`should handle value ${value}`, () => {
      const { ProfiledHook } = profileHook(
        ({ val }) => useMyHook(val),
        { val: value }
      );

      expect(ProfiledHook).toHaveRenderedTimes(1);
    });
  });
});
```

---

## React.StrictMode Behavior

⚠️ **Important:** React.StrictMode intentionally double-invokes hooks in development.

### Expected Behavior

- **Development + StrictMode**: Hooks render 2× (mount + re-mount)
- **Production / No StrictMode**: Hooks render 1×

vitest-react-profiler **respects this behavior** - render counts reflect StrictMode.

### Example

```typescript
// In development with StrictMode:
const { ProfiledHook } = profileHook(() => useState(0));

// ⚠️ May be 2 renders (StrictMode double-invocation)
expect(ProfiledHook.getRenderCount()).toBeGreaterThanOrEqual(1);
```

**Tip:** Check test environment's StrictMode configuration if tests fail.

---

## Examples

### Example 1: Counting Hook Renders

```typescript
function useCounter(initialValue: number) {
  const [count, setCount] = useState(initialValue);
  return { count, increment: () => setCount(c => c + 1) };
}

it('should render once on mount', () => {
  const { ProfiledHook } = profileHook(
    ({ initial }) => useCounter(initial),
    { initial: 0 }
  );

  expect(ProfiledHook).toHaveRenderedTimes(1);
});
```

---

### Example 2: Testing Hook with Rerender

```typescript
it('should handle prop changes', () => {
  const { ProfiledHook, rerender } = profileHook(
    ({ value }) => useDoubleValue(value),
    { value: 1 }
  );

  expect(ProfiledHook).toHaveRenderedTimes(1);

  rerender({ value: 2 });

  expect(ProfiledHook).toHaveRenderedTimes(2);
});
```

---

### Example 3: Using All Matchers

```typescript
const { ProfiledHook } = profileHook(() => useMyHook());

// All component matchers work!
expect(ProfiledHook).toHaveRendered();
expect(ProfiledHook).toHaveRenderedTimes(1);
expect(ProfiledHook).toHaveMountedOnce();
expect(ProfiledHook).toHaveRenderedWithPhase("mount");
```

---

## See Also

- [API Reference](API-Reference) - Full API documentation
- [Examples](Examples) - More real-world examples
- [Best Practices](Best-Practices) - Tips for effective testing
