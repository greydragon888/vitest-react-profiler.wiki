# Welcome to vitest-react-profiler Wiki

React component render tracking and performance testing utilities for Vitest.

## 📖 Quick Navigation

### Getting Started

- [Installation & Setup](Getting-Started.md) - Get up and running in 5 minutes
- [Your First Test](Getting-Started.md#your-first-test) - Write your first performance test

### Documentation

- [API Reference](API-Reference.md) - Complete API documentation
- [Hook Profiling](Hook-Profiling.md) - Testing React hooks
- **[React 18+ Concurrent Features](React-18-Concurrent-Features.md)** - useTransition & useDeferredValue
- [Examples](Examples.md) - Real-world usage patterns
- [Best Practices](Best-Practices.md) - Tips and recommendations

### Advanced Topics

- [Advanced Usage](Advanced-Usage.md) - Custom matchers and integrations
- [Troubleshooting](Troubleshooting.md) - Common issues and solutions

### Contributing

- [Migration Guides](Migration-Guides.md) - Upgrade between versions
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

[Read the full Getting Started guide →](Getting-Started.md)

---

## 🧬 Enterprise-Grade Testing

This library is battle-tested with comprehensive test coverage:

### Test Suite Overview

- **736 Unit/Integration Tests** - Complete code coverage (100%)
- **244 Property-Based Tests** - Mathematically verified with 130,000+ randomized scenarios
- **21 Stress Tests** - Validated on extreme conditions (10,000-render histories)
- **46 Performance Benchmarks** - Baseline metrics for regression detection
- **100% Mutation Score** - All code paths verified with Stryker mutation testing

### Testing Methodology

**Property-Based Testing** (`fast-check`)
- Validates correctness across thousands of randomized scenarios
- Tests edge cases: threshold boundaries, consecutive counting, extreme parameters
- Example: `notToHaveRenderLoops` validated with 17 invariant tests

**Stress Testing**
- Performance under extreme conditions (up to MAX_SAFE_RENDERS = 10,000)
- Memory usage validation (< 50MB for 5,000 renders)
- Early return optimization (< 10ms detection time)

**Performance Benchmarks**
- Baseline metrics: 464k ops/sec (100 renders) → 20k ops/sec (5000 renders)
- Regression detection for future versions
- O(n) scaling verification

**Quality Gates**
- SonarCloud: Code quality and security analysis
- Codecov: Bundle analysis and coverage tracking
- ESLint: TypeScript strict mode
- 100% Code Coverage: Lines, functions, branches, statements

---

## 💡 Need Help?

- [Troubleshooting Guide](Troubleshooting.md)
- [GitHub Discussions](https://github.com/greydragon888/vitest-react-profiler/discussions)
- [Report an Issue](https://github.com/greydragon888/vitest-react-profiler/issues)
