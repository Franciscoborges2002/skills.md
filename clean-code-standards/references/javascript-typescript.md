# JavaScript / TypeScript-specific notes

JS and TS don't conflict with the core naming rules the way Go and Python do - camelCase functions/variables is already the dominant idiom here. The nuances are mostly about type safety and error handling.

## Type safety
- **TypeScript**: declare explicit types on parameters and return values. Avoid `any` - prefer `unknown` plus narrowing when the type genuinely isn't known yet, or a proper union/interface when it is. Avoid type assertions (`as Foo`) unless there's truly no better way; they bypass the type checker rather than satisfying it.
- **Plain JavaScript** (no native type syntax): use JSDoc to get equivalent value. Fold the type into the existing `@param`/`@return` tags rather than adding separate ones:
  ```
  @param {Array<number>} values Array of numbers to average. Must be non-empty.
  @return {number} The arithmetic mean.
  ```
- In TypeScript, the type is already in the function signature - don't also restate it in `@param`/`@return` unless it adds real information beyond the type itself (e.g. valid ranges, units), since duplicated types tend to drift out of sync with the code.

## Error handling
- Synchronous errors: `throw` an `Error` (or a custom subclass for domain-specific errors - e.g. `class ValidationError extends Error`), never a bare string or object.
- Async code: never leave a floating (unhandled) promise. Every `async` call either gets `await`ed inside a `try/catch`, or its rejection is explicitly handled via `.catch()`.
- In TypeScript, a `catch` block's error is typed `unknown` by default (not `any`) - narrow it before using it, e.g. `if (error instanceof Error) { ... }`.

## "Globals" in JS/TS
Modern JS/TS code is module-scoped by default, so a literal global (`window.x` / a true ambient variable) is rare and generally discouraged. When this skill says "global," in practice it usually means module-level shared state - a singleton, a cache, a shared client instance declared at the top of a file. The `g_` prefix still applies to that case: `g_dbConnection`, `g_configCache`.

## Worked example (TypeScript)

```typescript
const SUM_INITIAL_VALUE = 0;

/**
 * @brief Calculates the arithmetic mean of an array of numbers.
 * @param values Array of numbers to average. Must be non-empty.
 * @return The arithmetic mean.
 */
function calculateAverage(values: number[]): number {
  if (!Array.isArray(values)) {
    throw new TypeError('values must be an array');
  }
  if (values.length === 0) {
    throw new RangeError('values must not be empty');
  }

  let runningTotal = SUM_INITIAL_VALUE;
  for (const value of values) {
    if (!Number.isFinite(value)) {
      throw new TypeError(`values must contain only finite numbers, got: ${value}`);
    }
    runningTotal += value;
  }

  return runningTotal / values.length;
}
```

## Worked example (plain JavaScript, JSDoc types)

```javascript
const SUM_INITIAL_VALUE = 0;

/**
 * @brief Calculates the arithmetic mean of an array of numbers.
 * @param {number[]} values Array of numbers to average. Must be non-empty.
 * @return {number} The arithmetic mean.
 */
function calculateAverage(values) {
  if (!Array.isArray(values)) {
    throw new TypeError('values must be an array');
  }
  if (values.length === 0) {
    throw new RangeError('values must not be empty');
  }

  let runningTotal = SUM_INITIAL_VALUE;
  for (const value of values) {
    if (typeof value !== 'number' || !Number.isFinite(value)) {
      throw new TypeError(`values must contain only finite numbers, got: ${value}`);
    }
    runningTotal += value;
  }

  return runningTotal / values.length;
}
```