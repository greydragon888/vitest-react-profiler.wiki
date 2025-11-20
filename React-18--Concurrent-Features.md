Complete guide to testing React components with Concurrent rendering features.

## Table of Contents

- [Overview](#overview)
- [Automatic Support](#automatic-support)
- [useTransition / startTransition](#usetransition--starttransition)
- [useDeferredValue](#usedeferredvalue)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [Real-World Examples](#real-world-examples)
- [Further Reading](#further-reading)

---

## Overview

React 18 introduced **Concurrent Rendering** - the ability for React to interrupt, pause, and resume rendering work. This enables powerful features for building responsive UIs.

### Key Features

**useTransition / startTransition**
- Mark state updates as non-urgent (can be interrupted)
- Keep UI responsive during expensive operations
- Ideal for: search, filtering, tab switching

**useDeferredValue**
- Defer rendering of expensive components
- Prioritize urgent updates (like typing)
- Ideal for: large lists, charts, visualizations

### Why This Matters

Concurrent Features can produce **multiple renders** for a single user action:
- Urgent update (e.g., input value changes)
- Non-urgent update (e.g., filtered results appear)
- Interrupted renders (React pauses/resumes work)

**vitest-react-profiler automatically tracks all of these renders!**

---

## Automatic Support

The library uses React's built-in `<Profiler>` API, which **handles Concurrent mode automatically**.

### No Configuration Needed

```typescript
import { withProfiler } from 'vitest-react-profiler';
import { useTransition } from 'react';

// Just wrap your component - Concurrent Features work automatically!
const ProfiledComponent = withProfiler(MyTransitionComponent);
```

### What's Supported

- **useTransition** - Tracks all transition renders
- **useDeferredValue** - Tracks deferred updates
- **Interrupted renders** - Handled correctly by React
- **Priority-based rendering** - Urgent vs non-urgent updates
- **React 16.8-19+** - Full compatibility

**Suspense data fetching** - Requires specialized libraries (React Query, SWR)

---

## useTransition / startTransition

Test components using transitions for non-urgent updates.

### Basic Example

```typescript
import { useState, useTransition } from 'react';
import { render, fireEvent, waitFor } from '@testing-library/react';
import { withProfiler } from 'vitest-react-profiler';

function SearchComponent() {
  const [isPending, startTransition] = useTransition();
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);

  const handleSearch = (value: string) => {
    // Urgent: Update input immediately (responsive UI)
    setQuery(value);

    // Non-urgent: Update results (can be interrupted)
    startTransition(() => {
      const filtered = performExpensiveSearch(value);
      setResults(filtered);
    });
  };

  return (
    <div>
      <input
        value={query}
        onChange={(e) => handleSearch(e.target.value)}
        placeholder="Search..."
      />
      <div data-testid="status">{isPending ? 'Searching...' : 'Ready'}</div>
      <ul>
        {results.map(item => <li key={item.id}>{item.name}</li>)}
      </ul>
    </div>
  );
}

it('should track renders during transitions', async () => {
  const Profiled = withProfiler(SearchComponent);
  const { getByPlaceholderText, getByTestId } = render(<Profiled />);

  // Initial mount
  expect(Profiled).toHaveMountedOnce();

  // Type in search
  const input = getByPlaceholderText('Search...');
  fireEvent.change(input, { target: { value: 'test' } });

  // Wait for transition to complete
  await waitFor(() => {
    expect(getByTestId('status')).toHaveTextContent('Ready');
  });

  // Verify renders were tracked
  // React may produce 2-3 renders:
  // 1. query state changes (urgent)
  // 2. results state changes (non-urgent)
  expect(Profiled.getRenderCount()).toBeGreaterThanOrEqual(2);
});
```

### Multiple Rapid Transitions

React optimizes rapid transitions by batching updates:

```typescript
it('should handle rapid typing with transitions', async () => {
  const Profiled = withProfiler(SearchComponent);
  const { getByPlaceholderText } = render(<Profiled />);

  const input = getByPlaceholderText('Search...');

  // Type rapidly
  fireEvent.change(input, { target: { value: 'a' } });
  fireEvent.change(input, { target: { value: 'ab' } });
  fireEvent.change(input, { target: { value: 'abc' } });

  // Wait for final transition
  await waitFor(() => {
    expect(screen.getByTestId('status')).toHaveTextContent('Ready');
  });

  // React may batch some updates
  // Use toBeGreaterThanOrEqual instead of exact count
  expect(Profiled.getRenderCount()).toBeGreaterThan(1);
});
```

### Common Use Cases

**Search interfaces:**
```typescript
const handleSearch = (value: string) => {
  setInput(value);  // Urgent: show in input immediately

  startTransition(() => {
    setResults(searchData(value));  // Non-urgent: can wait
  });
};
```

**Tab switching:**
```typescript
const handleTabChange = (tabId: string) => {
  setActiveTab(tabId);  // Urgent: highlight tab

  startTransition(() => {
    setTabContent(loadTabContent(tabId));  // Non-urgent: load content
  });
};
```

**Filtering large lists:**
```typescript
const handleFilterChange = (filter: string) => {
  setFilterText(filter);  // Urgent: show in input

  startTransition(() => {
    setFilteredItems(items.filter(item => item.matches(filter)));  // Non-urgent
  });
};
```

---

## useDeferredValue

Test components using deferred values for performance optimization.

### Basic Example

```typescript
import { useState, useDeferredValue, memo } from 'react';
import { render, fireEvent, waitFor } from '@testing-library/react';
import { withProfiler } from 'vitest-react-profiler';

// Expensive component that renders large list
const ExpensiveList = memo(({ query }: { query: string }) => {
  const items = generateItems(query, 1000);

  return (
    <ul>
      {items.map(item => <li key={item.id}>{item.text}</li>)}
    </ul>
  );
});

function DeferredFilterComponent() {
  const [input, setInput] = useState('');
  const deferredInput = useDeferredValue(input);

  return (
    <div>
      <input
        value={input}
        onChange={(e) => setInput(e.target.value)}
        placeholder="Filter items..."
      />
      <div data-testid="immediate">{input}</div>
      <div data-testid="deferred">{deferredInput}</div>
      <ExpensiveList query={deferredInput} />
    </div>
  );
}

it('should track deferred value updates', async () => {
  const Profiled = withProfiler(DeferredFilterComponent);
  const { getByPlaceholderText, getByTestId } = render(<Profiled />);

  // Initial mount
  expect(Profiled).toHaveMountedOnce();

  // Type in filter
  const input = getByPlaceholderText('Filter items...');
  fireEvent.change(input, { target: { value: 'test' } });

  // Immediate value updates instantly
  expect(getByTestId('immediate')).toHaveTextContent('test');

  // Wait for deferred value to catch up
  await waitFor(() => {
    expect(getByTestId('deferred')).toHaveTextContent('test');
  });

  // Profiler tracked: mount + input update + deferred update
  expect(Profiled.getRenderCount()).toBeGreaterThanOrEqual(2);
});
```

### Rapid Updates

With rapid typing, deferred values lag behind:

```typescript
it('should handle rapid typing efficiently', async () => {
  const Profiled = withProfiler(DeferredFilterComponent);
  const { getByPlaceholderText, getByTestId } = render(<Profiled />);

  const input = getByPlaceholderText('Filter items...');

  // Type quickly
  fireEvent.change(input, { target: { value: 'a' } });
  fireEvent.change(input, { target: { value: 'ab' } });
  fireEvent.change(input, { target: { value: 'abc' } });

  // Immediate value is up-to-date
  expect(getByTestId('immediate')).toHaveTextContent('abc');

  // Deferred value catches up
  await waitFor(() => {
    expect(getByTestId('deferred')).toHaveTextContent('abc');
  });

  // Multiple renders tracked (React may batch)
  expect(Profiled.getRenderCount()).toBeGreaterThanOrEqual(2);
});
```

### Common Use Cases

**Large list rendering:**
```typescript
const [filter, setFilter] = useState('');
const deferredFilter = useDeferredValue(filter);

return (
  <>
    <input value={filter} onChange={e => setFilter(e.target.value)} />
    <ExpensiveList filter={deferredFilter} />  {/* Deferred re-renders */}
  </>
);
```

**Charts and visualizations:**
```typescript
const [data, setData] = useState(initialData);
const deferredData = useDeferredValue(data);

return <ComplexChart data={deferredData} />;  {/* Renders defer */}
```

**Expensive calculations:**
```typescript
const [value, setValue] = useState(0);
const deferredValue = useDeferredValue(value);
const result = useMemo(() => expensiveCalc(deferredValue), [deferredValue]);
```

---

## Best Practices

### 1. Use Async Matchers

Concurrent renders may take time to settle. Use async matchers:

```typescript
// May fail due to timing
expect(component).toHaveRenderedTimes(3);

// Waits for renders
await expect(component).toEventuallyRenderAtLeast(2);
```

### 2. Wait for Transitions to Complete

Always wait for `isPending` to become `false`:

```typescript
// Trigger transition
fireEvent.change(input, { target: { value: 'test' } });

// Wait for completion
await waitFor(() => {
  expect(screen.getByTestId('status')).toHaveTextContent('Ready');
});

// Now safe to assert
expect(component.getRenderCount()).toBeGreaterThanOrEqual(2);
```

### 3. Use Minimum Render Counts

React batches updates unpredictably. Use `toBeGreaterThanOrEqual`:

```typescript
// Fragile (exact count may vary)
expect(component).toHaveRenderedTimes(4);

// Stable (minimum count)
expect(component.getRenderCount()).toBeGreaterThanOrEqual(2);
```

### 4. Test Behavior, Not Internals

Focus on user-visible behavior:

```typescript
// Good: Test what users see
expect(screen.getByTestId('results')).toHaveTextContent('Apple');

// Avoid: Testing React's internal scheduling
// (exact render count can vary between React versions)
```

### 5. Combine with Event-Based API

For complex async scenarios:

```typescript
it('should track transition lifecycle', async () => {
  const Profiled = withProfiler(Component);
  const renders: RenderEventInfo[] = [];

  // Subscribe to renders
  const unsubscribe = Profiled.onRender(info => {
    renders.push(info);
    console.log(`Render #${info.count}: ${info.phase}`);
  });

  render(<Profiled />);

  // Trigger transition...

  await waitFor(() => {
    expect(renders.length).toBeGreaterThanOrEqual(2);
  });

  unsubscribe();
});
```

---

## Troubleshooting

### Issue: Render counts vary between test runs

**Symptom:**
```typescript
// Sometimes passes, sometimes fails
expect(component).toHaveRenderedTimes(3);
```

**Cause:** React batches updates differently based on timing.

**Solution:** Use minimum counts:
```typescript
// Stable
expect(component.getRenderCount()).toBeGreaterThanOrEqual(2);
```

---

### Issue: Tests timeout waiting for renders

**Symptom:**
```
Error: Timeout waiting for renders
```

**Cause:** Transition or deferred value not settling.

**Solution:** Check status/state:
```typescript
// Increase timeout and verify status
await waitFor(() => {
  expect(screen.getByTestId('status')).toHaveTextContent('Ready');
}, { timeout: 5000 });
```

---

### Issue: Deferred value never updates

**Symptom:** Test hangs waiting for deferred value.

**Cause:** Component not re-rendering after deferral.

**Solution:** Verify state dependency:
```typescript
// Ensure component uses deferred value
const deferredValue = useDeferredValue(value);

// Pass to child component
<ExpensiveComponent value={deferredValue} />

// Log for debugging
console.log('Immediate:', value, 'Deferred:', deferredValue);
```

---

### Issue: "Too many renders" error

**Symptom:**
```
Error: Component rendered 10000 times
```

**Cause:** Infinite render loop (likely in component logic, not Concurrent Features).

**Solution:** Check `useEffect` dependencies and state updates:
```typescript
// Infinite loop
useEffect(() => {
  setState(newValue);  // No dependencies!
});

// Correct
useEffect(() => {
  setState(newValue);
}, [dependency]);
```

---

## Real-World Examples

### Full Search Implementation

See [`examples/concurrent/components/TransitionExample.tsx`](https://github.com/greydragon888/vitest-react-profiler/blob/master/examples/concurrent/components/TransitionExample.tsx) for a complete search UI with:
- Input responsiveness (urgent updates)
- Results filtering (non-urgent updates)
- Loading states (`isPending`)
- Full test coverage

### Deferred List Filtering

See [`examples/concurrent/components/DeferredExample.tsx`](https://github.com/greydragon888/vitest-react-profiler/blob/master/examples/concurrent/components/DeferredExample.tsx) for:
- Large list rendering (1000+ items)
- Input responsiveness vs expensive rendering
- Visual difference between immediate and deferred values
- Performance optimization patterns

### Integration Tests

See [`tests/integration/concurrent.test.tsx`](https://github.com/greydragon888/vitest-react-profiler/blob/master/tests/integration/concurrent.test.tsx) for:
- 8 comprehensive test cases
- Edge cases (rapid updates, batching)
- API consistency verification
- Real-world scenarios

---

## Further Reading

### Official React Documentation

- [useTransition](https://react.dev/reference/react/useTransition) - React official docs
- [useDeferredValue](https://react.dev/reference/react/useDeferredValue) - React official docs
- [Concurrent React](https://react.dev/blog/2022/03/29/react-v18#what-is-concurrent-react) - React 18 announcement

### Related Wiki Pages

- [Examples](Examples.md) - More usage patterns
- [Hook Profiling](Hook-Profiling.md) - Testing custom hooks
- [Best Practices](Best-Practices.md) - General recommendations
- [Troubleshooting](Troubleshooting.md) - Common issues

### Example Code

- [examples/concurrent/](https://github.com/greydragon888/vitest-react-profiler/tree/master/examples/concurrent) - Full working examples
- [examples/concurrent/README.md](https://github.com/greydragon888/vitest-react-profiler/blob/master/examples/concurrent/README.md) - Detailed guide with patterns

---

## Summary

- **vitest-react-profiler fully supports React 18+ Concurrent Features**
- **No configuration needed** - automatic tracking via React's Profiler API
- **Works with useTransition, useDeferredValue, and future features**
- **Battle-tested** with 8 integration tests and comprehensive examples

**Ready to test your Concurrent components?** Check out the [examples](https://github.com/greydragon888/vitest-react-profiler/tree/master/examples/concurrent) to get started!
