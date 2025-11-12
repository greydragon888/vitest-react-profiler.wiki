Complete API documentation for vitest-react-profiler.

## Table of Contents

- [Core Functions](#core-functions)
  - [withProfiler](#withprofiler)
  - [renderProfiled](#renderprofiledsimplified)
- [Sync Matchers](#sync-matchers)
- [Async Utilities](#async-utilities)
- [Async Matchers](#async-matchers)
- [ProfiledComponent API](#profiledcomponent-api)
- [TypeScript Types](#typescript-types)

---

## Core Functions

### `withProfiler(Component, displayName?)`

Wraps a React component with profiling capabilities.

**Signature:**
```typescript
function withProfiler<P>(
  Component: ComponentType<P>,
  displayName?: string
): ProfiledComponent<P>
```

**Parameters:**
- `Component` - React component to profile
- `displayName` (optional) - Custom name for debugging

**Returns:**
- `ProfiledComponent<P>` - Enhanced component with profiling methods

**Example:**
```typescript
const MyComponent = ({ title }: { title: string }) => <h1>{title}</h1>;
const ProfiledComponent = withProfiler(MyComponent, "MyComponent");

render(<ProfiledComponent title="Hello" />);

expect(ProfiledComponent).toHaveRenderedTimes(1);
```

---

### `renderProfiled()` (Simplified)

Combines `withProfiler()` and `render()` in one call.

**Signature:**
```typescript
function renderProfiled<P>(
  Component: ComponentType<P>,
  props: P,
  options?: RenderProfiledOptions
): RenderProfiledResult<P>
```

**Parameters:**
- `Component` - React component to profile
- `props` - Initial props
- `options` (optional):
  - `displayName?: string` - Custom name for profiled component
  - `renderOptions?: RenderOptions` - React Testing Library options

**Returns:**
```typescript
interface RenderProfiledResult<P> {
  component: ProfiledComponent<P>;
  rerender: (props: Partial<P>) => void;
  // All RTL utilities: container, unmount, debug, etc.
}
```

**Example:**
```typescript
const { component, rerender } = renderProfiled(Counter, { value: 0 });

expect(component).toHaveRenderedTimes(1);

rerender({ value: 1 }); // Partial props merge
expect(component).toHaveRenderedTimes(2);
```

---

## Sync Matchers

### `toHaveRendered()`

Asserts that component has rendered at least once.

```typescript
expect(ProfiledComponent).toHaveRendered();
expect(ProfiledComponent).not.toHaveRendered();
```

---

### `toHaveRenderedTimes(count)`

Asserts exact number of renders.

**Parameters:**
- `count: number` - Expected render count

```typescript
expect(ProfiledComponent).toHaveRenderedTimes(3);
expect(ProfiledComponent).not.toHaveRenderedTimes(5);
```

**Error Message:**
```
Expected 3 renders, but got 5 (1 mount, 4 updates)

  #1 [mount phase]
  #2 [update phase]
  #3 [update phase]
  #4 [update phase]
  #5 [update phase]

  💡 Tip: Use Component.getRenderHistory() to inspect all render details
```

---

### `toHaveMountedOnce()`

Asserts that component mounted exactly once.

```typescript
expect(ProfiledComponent).toHaveMountedOnce();
```

---

### `toHaveNeverMounted()`

Asserts that component never mounted.

```typescript
const ProfiledComponent = withProfiler(MyComponent);
// Don't render

expect(ProfiledComponent).toHaveNeverMounted();
```

---

### `toHaveOnlyUpdated()`

Asserts that component only updated (no mounts).

```typescript
// Useful for testing child components that remount
expect(ProfiledComponent).toHaveOnlyUpdated();
```

---

### `toHaveRenderedWithPhase(phase)`

Asserts that component rendered with specific phase.

**Parameters:**
- `phase: PhaseType` - `"mount"` | `"update"` | `"nested-update"`

```typescript
expect(ProfiledComponent).toHaveRenderedWithPhase("mount");
expect(ProfiledComponent).toHaveRenderedWithPhase("update");
```

---

### `toHaveLastRenderedWithPhase(phase)`

Asserts that last render had specific phase.

```typescript
rerender(<ProfiledComponent value={2} />);
expect(ProfiledComponent).toHaveLastRenderedWithPhase("update");
```

---

## Async Utilities

Event-based utilities for waiting on renders (no polling overhead).

### `waitForRenders(component, count, options?)`

Wait for exact render count.

**Signature:**
```typescript
function waitForRenders<P>(
  component: ProfiledComponent<P>,
  count: number,
  options?: WaitOptions
): Promise<void>
```

**Parameters:**
- `component` - Profiled component
- `count` - Expected render count
- `options.timeout?` - Max wait time in ms (default: 1000)

**Example:**
```typescript
const AsyncComponent = () => {
  const [count, setCount] = useState(0);
  useEffect(() => {
    setTimeout(() => setCount(1), 100);
  }, []);
  return <div>{count}</div>;
};

const Profiled = withProfiler(AsyncComponent);
render(<Profiled />);

// Wait for mount + async update
await waitForRenders(Profiled, 2);

expect(Profiled.getRenderCount()).toBe(2);
```

---

### `waitForMinimumRenders(component, minCount, options?)`

Wait for at least N renders.

```typescript
// Wait for at least 2 renders
await waitForMinimumRenders(ProfiledComponent, 2);

expect(ProfiledComponent.getRenderCount()).toBeGreaterThanOrEqual(2);
```

---

### `waitForPhase(component, phase, options?)`

Wait for specific render phase.

**Parameters:**
- `phase: PhaseType` - `"mount"` | `"update"` | `"nested-update"`

```typescript
const { rerender } = render(<ProfiledComponent />);

rerender(<ProfiledComponent value={2} />);
await waitForPhase(ProfiledComponent, "update");

expect(ProfiledComponent.getRendersByPhase("update").length).toBeGreaterThan(0);
```

---

## Async Matchers

Event-based matchers that wait for conditions.

### `toEventuallyRenderTimes(count, options?)`

Assert component eventually renders exact number of times.

```typescript
// Default 1000ms timeout
await expect(ProfiledComponent).toEventuallyRenderTimes(3);

// Custom timeout
await expect(ProfiledComponent).toEventuallyRenderTimes(5, { timeout: 2000 });
```

---

### `toEventuallyRenderAtLeast(minCount, options?)`

Assert component eventually renders at least N times.

```typescript
await expect(ProfiledComponent).toEventuallyRenderAtLeast(2);
```

---

### `toEventuallyReachPhase(phase, options?)`

Assert component eventually reaches specific phase.

```typescript
await expect(ProfiledComponent).toEventuallyReachPhase("update");
await expect(ProfiledComponent).toEventuallyReachPhase("mount", { timeout: 500 });
```

---

## ProfiledComponent API

Methods available on profiled components.

### `getRenderCount(): number`

Returns total number of renders.

```typescript
const count = ProfiledComponent.getRenderCount();
```

---

### `getRenderHistory(): readonly PhaseType[]`

Returns array of all render phases (frozen).

```typescript
const history = ProfiledComponent.getRenderHistory();
// ["mount", "update", "update"]
```

---

### `getLastRender(): PhaseType | undefined`

Returns phase of last render.

```typescript
const lastPhase = ProfiledComponent.getLastRender();
// "update"
```

---

### `getRenderAt(index): PhaseType | undefined`

Returns phase at specific index (0-based).

```typescript
const firstRender = ProfiledComponent.getRenderAt(0);
// "mount"
```

---

### `getRendersByPhase(phase): readonly PhaseType[]`

Returns all renders matching specific phase.

```typescript
const updates = ProfiledComponent.getRendersByPhase("update");
// ["update", "update", "update"]
```

---

### `hasMounted(): boolean`

Returns `true` if component has mounted.

```typescript
if (ProfiledComponent.hasMounted()) {
  // Component mounted
}
```

---

### `onRender(callback): UnsubscribeFn`

Subscribe to render events (real-time notifications).

**Signature:**
```typescript
function onRender(
  callback: (info: RenderEventInfo) => void
): () => void
```

**Parameters:**
- `callback` - Function called on each render
  - `info.count` - Total render count
  - `info.phase` - Current phase
  - `info.history` - All render phases (read-only)

**Returns:**
- Unsubscribe function

**Example:**
```typescript
const renders: RenderEventInfo[] = [];

const unsubscribe = ProfiledComponent.onRender((info) => {
  renders.push(info);
  console.log(`Render #${info.count}: ${info.phase}`);
});

// Trigger renders...

unsubscribe(); // Cleanup
```

---

### `waitForNextRender(options?): Promise<RenderEventInfo>`

Wait for next component render.

**Important:** Create promise BEFORE triggering action!

```typescript
// ✅ Correct: Start waiting first
const promise = ProfiledComponent.waitForNextRender({ timeout: 1000 });

// Then trigger action
fireEvent.click(button);

// Then await
const info = await promise;
expect(info.phase).toBe("update");
```

```typescript
// ❌ Wrong: Action before waiting
fireEvent.click(button);
const info = await ProfiledComponent.waitForNextRender(); // May miss render!
```

---

## TypeScript Types

### `ProfiledComponent<P>`

```typescript
interface ProfiledComponent<P> extends ComponentType<P> {
  getRenderCount(): number;
  getRenderHistory(): readonly PhaseType[];
  getLastRender(): PhaseType | undefined;
  getRenderAt(index: number): PhaseType | undefined;
  getRendersByPhase(phase: PhaseType): readonly PhaseType[];
  hasMounted(): boolean;
  onRender(callback: (info: RenderEventInfo) => void): () => void;
  waitForNextRender(options?: WaitOptions): Promise<RenderEventInfo>;
  readonly OriginalComponent: ComponentType<P>;
}
```

---

### `RenderEventInfo`

```typescript
interface RenderEventInfo {
  count: number; // Total render count
  phase: PhaseType; // "mount" | "update"
  readonly history: readonly PhaseType[]; // All phases
}
```

---

### `PhaseType`

```typescript
type PhaseType = "mount" | "update" | "nested-update";
```

---

### `WaitOptions`

```typescript
interface WaitOptions {
  timeout?: number; // Max wait time in ms (default: 1000)
}
```

---

## See Also

- [Examples](Examples) - Real-world usage
- [Hook Profiling](Hook-Profiling) - Testing hooks
- [Best Practices](Best-Practices) - Recommendations
