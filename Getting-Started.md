This guide will help you install and configure vitest-react-profiler in your project.

## Requirements

- **Node.js** >= 18.0.0
- **React** >= 16.8.0 (Hooks support)
- **Vitest** >= 1.0.0
- **@testing-library/react** >= 12.0.0

## Installation

Install via your preferred package manager:

```bash
# npm
npm install --save-dev vitest-react-profiler

# yarn
yarn add -D vitest-react-profiler

# pnpm
pnpm add -D vitest-react-profiler
```

## Configuration

### 1. Create Setup File

Create a setup file for Vitest:

```typescript
// vitest-setup.ts
import "vitest-react-profiler";
```

### 2. Update Vitest Config

Configure Vitest to use the setup file:

```typescript
// vitest.config.ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    environment: "jsdom",
    setupFiles: ["./vitest-setup.ts"],
  },
});
```

### 3. Verify Installation

Run a simple test to verify everything works:

```typescript
import { render } from '@testing-library/react';
import { withProfiler } from 'vitest-react-profiler';

const TestComponent = () => <div>Hello</div>;

it('should work', () => {
  const Profiled = withProfiler(TestComponent);
  render(<Profiled />);
  expect(Profiled).toHaveRenderedTimes(1);
});
```

## Your First Test

### Example: Testing Component Renders

```typescript
import { render } from '@testing-library/react';
import { withProfiler } from 'vitest-react-profiler';
import { Counter } from './Counter';

describe('Counter performance', () => {
  it('should render only once on mount', () => {
    const ProfiledCounter = withProfiler(Counter);
    render(<ProfiledCounter />);

    expect(ProfiledCounter).toHaveRenderedTimes(1);
    expect(ProfiledCounter).toHaveMountedOnce();
  });

  it('should re-render when button clicked', () => {
    const ProfiledCounter = withProfiler(Counter);
    const { getByText } = render(<ProfiledCounter />);

    fireEvent.click(getByText('Increment'));

    expect(ProfiledCounter).toHaveRenderedTimes(2);
  });
});
```

### Example: Simplified API

Use `renderProfiled()` for more concise tests:

```typescript
import { renderProfiled } from "vitest-react-profiler";

it('should handle prop updates', () => {
  const { component, rerender } = renderProfiled(Counter, { value: 0 });

  expect(component).toHaveRenderedTimes(1);

  rerender({ value: 1 });

  expect(component).toHaveRenderedTimes(2);
});
```

## Troubleshooting

### Issue: Matchers Not Found

**Error**: `Property 'toHaveRenderedTimes' does not exist`

**Solution**: Make sure setup file is imported in `vitest.config.ts`:

```typescript
setupFiles: ["./vitest-setup.ts"]
```

### Issue: React Not Found

**Error**: `Cannot find module 'react'`

**Solution**: Install React as peer dependency:

```bash
npm install react react-dom
```

### More Issues?

Check the [Troubleshooting Guide](Troubleshooting) for more solutions.

## Next Steps

- [API Reference](API-Reference) - Learn all available methods
- [Examples](Examples) - See real-world usage patterns
- [Hook Profiling](Hook-Profiling) - Test React hooks
