# Welcome to vitest-react-profiler Wiki

React component render tracking and performance testing utilities for Vitest.

## 📖 Quick Navigation

### Getting Started

- [Installation & Setup](Getting-Started) - Get up and running in 5 minutes
- [Your First Test](Getting-Started#your-first-test) - Write your first performance test

### Documentation

- [API Reference](API-Reference) - Complete API documentation
- [Hook Profiling](Hook-Profiling) - Testing React hooks
- [React 18+ Concurrent Features](React-18-Concurrent-Features) - useTransition & useDeferredValue
- [Examples](Examples) - Real-world usage patterns
- [Best Practices](Best-Practices) - Tips and recommendations

### Advanced Topics

- [Advanced Usage](Advanced-Usage) - Custom matchers and integrations
- [Troubleshooting](Troubleshooting) - Common issues and solutions

### Contributing

- [Migration Guides](Migration-Guides) - Upgrade between versions
- [Contributing Guide](https://github.com/greydragon888/vitest-react-profiler/blob/master/CONTRIBUTING)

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

## 🧬 Enterprise-Grade Testing

This library is battle-tested with comprehensive test coverage:

### Test Suite Overview

- **857 Unit/Integration Tests** — complete code coverage (100%)
- **235 Property-Based Tests** — mathematically verified with 130,000+ randomized scenarios
- **110 Stress Tests** — validated on extreme conditions (10,000-render histories)
- **144 Performance Benchmarks** — baseline metrics for regression detection
- **100% Mutation Score** - All code paths verified with Stryker mutation testing

### Testing Methodology

**Property-Based Testing** (`fast-check`)
- Validates correctness across thousands of randomized scenarios
- Tests edge cases: threshold boundaries, consecutive counting, extreme parameters
- Example: `notToHaveRenderLoops` validated with 16 invariant tests

**Stress Testing**
- Performance under extreme conditions (up to MAX_SAFE_RENDERS = 10,000)
- Memory usage validation (< 50MB for 10,000 renders)
- Closure cache hit rate: 90-97%

**Performance Benchmarks**
- Baseline metrics: ~3,000 ops/sec (10 renders) → ~100 ops/sec (500 renders)
- Regression detection for future versions
- O(n) scaling verification

**Quality Gates**
- SonarCloud: Code quality and security analysis
- Codecov: Bundle analysis and coverage tracking
- ESLint: TypeScript strict mode
- 100% Code Coverage: Lines, functions, branches, statements

---

## 💡 Need Help?

- [Troubleshooting Guide](Troubleshooting)
- [GitHub Discussions](https://github.com/greydragon888/vitest-react-profiler/discussions)
- [Report an Issue](https://github.com/greydragon888/vitest-react-profiler/issues)