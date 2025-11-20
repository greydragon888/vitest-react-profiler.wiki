# Welcome to vitest-react-profiler Wiki!

React component render tracking and performance testing utilities for Vitest.

## 📖 Quick Navigation

### Getting Started
- [Installation & Setup](Getting-Started) - Get up and running in 5 minutes
- [Your First Test](Getting-Started#your-first-test) - Write your first performance test

### Documentation
- [API Reference](API-Reference) - Complete API documentation
- [Hook Profiling](Hook-Profiling) - Testing React hooks
- [React 18+ Concurrent Features](React-18-Concurrent-Features.md) - useTransition & useDeferredValue
- [Examples](Examples) - Real-world usage patterns
- [Best Practices](Best-Practices) - Tips and recommendations

### Advanced Topics
- [Advanced Usage](Advanced-Usage) - Custom matchers and integrations
- [Troubleshooting](Troubleshooting) - Common issues and solutions

### Contributing
- [Contributing Guide](https://github.com/greydragon888/vitest-react-profiler/blob/master/CONTRIBUTING.md)

---

## 🚀 Quick Start

```typescript
import { render } from '@testing-library/react';
import { withProfiler } from 'vitest-react-profiler';

it('should render only once', () => {
  const ProfiledComponent = withProfiler(MyComponent);
  render(<ProfiledComponent />);

  expect(ProfiledComponent).toHaveRenderedTimes(1);
});
```

[Read the full Getting Started guide →](Getting-Started)

---

## 💡 Need Help?

- [Troubleshooting Guide](Troubleshooting)
- [GitHub Discussions](https://github.com/greydragon888/vitest-react-profiler/discussions)
- [Report an Issue](https://github.com/greydragon888/vitest-react-profiler/issues)

