Common issues and solutions.

## Table of Contents

- [Installation Issues](#installation-issues)
- [TypeScript Errors](#typescript-errors)
- [Matcher Errors](#matcher-errors)
- [Async Timing Issues](#async-timing-issues)
- [React.StrictMode Issues](#reactstrictmode-issues)
- [CI/CD Issues](#cicd-issues)

---

## Installation Issues

### Matchers Not Found

**Error:**
```text
Property 'toHaveRenderedTimes' does not exist on type 'Assertion<ProfiledComponent<Props>>'
```

**Solution:**
Ensure setup file is imported in `vitest.config.ts`:

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    setupFiles: ["./vitest-setup.ts"], // ✅ Must include this
  },
});
```

And setup file imports the library:

```typescript
// vitest-setup.ts
import "vitest-react-profiler"; // ✅ Registers matchers
```

---

### React Not Found

**Error:**
```text
Cannot find module 'react'
```

**Solution:**
Install React as peer dependency:

```bash
npm install react react-dom
```

---

## TypeScript Errors

### Generic Type Errors

**Error:**
```text
Type 'ProfiledComponent<Props>' is not assignable to type 'ComponentType<Props>'
```

**Solution:**
ProfiledComponent extends ComponentType, so you can pass it anywhere:

```typescript
const Profiled: ProfiledComponent<Props> = withProfiler(MyComponent);

// ✅ Works fine
render(<Profiled {...props} />);
```

---

### Missing Type Definitions

**Error:**
```text
Could not find a declaration file for module 'vitest-react-profiler'
```

**Solution:**
Types are included in the package. If you still get errors:

1. Check `tsconfig.json` has correct `moduleResolution`:

```json
{
  "compilerOptions": {
    "moduleResolution": "node"
  }
}
```

2. Restart TypeScript server in your IDE

---

## Matcher Errors

### Matcher Fails Unexpectedly

**Issue:** Test fails even though render count looks correct.

**Debug steps:**

1. Log render history:
```typescript
const history = ProfiledComponent.getRenderHistory();
console.log('History:', history);
```

2. Check for StrictMode (see below)

3. Verify no other code is triggering renders:
```typescript
// Subscribe to see all renders
ProfiledComponent.onRender((info) => {
  console.log(`Render #${info.count}: ${info.phase}`);
});
```

---

### .not Assertion Fails

**Error:**
```text
Expected component NOT to render 1 times, but it did
```

**Explanation:** `.not` reverses the assertion:

```typescript
// ❌ Wrong - expects NOT 1 render
expect(ProfiledComponent).not.toHaveRenderedTimes(1);

// ✅ Correct - expects exactly 1 render
expect(ProfiledComponent).toHaveRenderedTimes(1);
```

---

## Async Timing Issues

### waitForNextRender Misses Render

**Issue:** Promise never resolves or misses the render.

**Solution:** Create promise BEFORE triggering action:

```typescript
// ❌ Wrong - Action before waiting
fireEvent.click(button);
const info = await Profiled.waitForNextRender(); // ⚠️ May miss render!

// ✅ Correct - Wait before action
const promise = Profiled.waitForNextRender();
fireEvent.click(button);
const info = await promise;
```

---

### Timeout Errors

**Error:**
```text
Timeout: No render occurred within 1000ms
```

**Solutions:**

1. Increase timeout:
```typescript
await expect(Profiled).toEventuallyRenderTimes(2, { timeout: 5000 });
```

2. Check if render actually happens:
```typescript
// Add listener to see if render occurs
Profiled.onRender((info) => {
  console.log(`Render detected: ${info.count}`);
});
```

3. Check for React errors (may prevent render):
```typescript
// Check console for React warnings
```

---

## React.StrictMode Issues

### Double Renders in Development

**Issue:** Tests pass locally but fail in CI (or vice versa).

**Cause:** React.StrictMode intentionally double-invokes components in development.

**Expected behavior:**
- **Development + StrictMode**: 2× renders
- **Production / No StrictMode**: 1× render

**Solution 1:** Write StrictMode-tolerant tests:

```typescript
// ❌ Fragile
expect(ProfiledHook).toHaveRenderedTimes(1);

// ✅ StrictMode-tolerant
expect(ProfiledHook.getRenderCount()).toBeGreaterThanOrEqual(1);
```

**Solution 2:** Disable StrictMode in tests:

```typescript
// test-utils/render.ts
import { render as rtlRender } from '@testing-library/react';

export function render(ui: React.ReactElement) {
  return rtlRender(ui); // No StrictMode wrapper
}
```

---

## CI/CD Issues

### Flaky Tests in CI

**Issue:** Tests pass locally but fail randomly in CI.

**Common causes:**

1. **Timing sensitivity**: CI environments are slower
   - Solution: Increase timeouts

2. **StrictMode differences**: Development vs production
   - Solution: Use StrictMode-tolerant assertions

3. **Parallel test execution**: Tests interfere with each other
   - Solution: Ensure proper test isolation

**Example fix:**

```typescript
// ❌ Timing-sensitive
await expect(Profiled).toEventuallyRenderTimes(2, { timeout: 100 });

// ✅ CI-friendly
await expect(Profiled).toEventuallyRenderTimes(2, { timeout: 5000 });
```

---

### Coverage Issues

**Issue:** Coverage reports show unexpected numbers.

**Solution:** Ensure correct Vitest configuration:

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    coverage: {
      provider: 'v8', // or 'istanbul'
      include: ['src/**/*.{ts,tsx}'],
      exclude: [
        'src/**/*.test.{ts,tsx}',
        'src/**/index.ts', // Re-exports
      ],
    },
  },
});
```

---

## Still Having Issues?

1. Check [GitHub Issues](https://github.com/greydragon888/vitest-react-profiler/issues)
2. Ask in [GitHub Discussions](https://github.com/greydragon888/vitest-react-profiler/discussions)
3. [Create a new issue](https://github.com/greydragon888/vitest-react-profiler/issues/new) with:
   - Minimal reproduction
   - Environment details (Node, React, Vitest versions)
   - Error messages and stack traces

---

## See Also

- [API Reference](API-Reference) - Full API documentation
- [Best Practices](Best-Practices) - Recommendations
- [Examples](Examples) - Working examples
