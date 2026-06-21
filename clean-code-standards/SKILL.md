---
name: clean-code-standards
description: Enforces a strict, language-agnostic code-quality standard - verb-first camelCase function names, camelCase variables, UPPER_SNAKE_CASE constants, g_-prefixed globals, single-responsibility functions, explicit error/edge-case handling, type safety, and a Doxygen-style @brief/@param/@return doc comment on every function. Use this skill whenever the user asks for "clean code," "strict code," "production-quality code," code that "follows our standards/conventions," or explicitly asks for fully-documented/well-typed functions. Do NOT apply these rules to ordinary, casual code requests where the user hasn't signaled they want this stricter standard - in that case write normally.
---

# Clean Code Standards

A strict set of code-quality rules to apply when the user signals they want "clean," "strict," or "production-quality" code. When triggered, apply ALL rules below together - this is an all-or-nothing standard, not a pick-and-choose menu.

## When this applies
Trigger on explicit signals: "clean code," "strict mode," "production quality," "follow our coding standards/conventions," "fully documented function," "type-safe," or similar. If the user just asks for "a function that does X" with no such signal, write normally and skip this skill.

If only *part* of a request signals this (e.g. a multi-file task where only one function is called out as needing to be "strict"), apply the full rule set to that part and write the rest normally - don't silently downgrade or silently upgrade.

## 1. Naming conventions

| Element | Convention | Example |
|---|---|---|
| Function names | verb-first, camelCase | `calculateTotal`, `fetchUserData`, `validateInput` |
| Local variables | camelCase | `userCount`, `totalPrice` |
| Constants (declared once, never reassigned) | `UPPER_SNAKE_CASE` | `MAX_RETRIES`, `DEFAULT_TIMEOUT` |
| Globals (module/file/program scope) | `g_` prefix + camelCase | `g_activeConnections`, `g_configCache` |

- "Constant" = anything declared `const`/`final`/`readonly`/etc. and never reassigned.
- "Global" = any variable declared outside function/class scope, accessible across the file or program.
- These conventions apply regardless of the target language's usual idiom (e.g. apply camelCase functions even in Python, where snake_case is more typical PEP8 style). The first time this creates a real conflict with the language's own tooling (e.g. a framework that requires snake_case method names to override a base class), flag it to the user rather than silently picking one convention.

## 2. Single responsibility per function
- Each function does ONE job. At most two steps if they're so tightly coupled that separating them would be artificial.
- If describing the function naturally requires the word "and" for two unrelated things, split it into two functions.
- Soft smell-test, not a hard rule: pushing past ~25-30 lines, or containing more than one unrelated branch of logic, usually means it's doing too much - extract a helper.
- Helper functions follow the exact same naming and documentation rules as top-level functions.

## 3. Error handling & edge cases
- No silent failures. Every error path either handles the error meaningfully or explicitly propagates it (throw/raise/return an error/Result type). Never use an empty catch block or swallow an exception.
- Validate inputs at the top of the function: null/undefined/None, empty collections, wrong types, out-of-range values.
- Explicitly handle the edge cases relevant to the function's domain: empty input, zero, negative numbers, duplicates, boundary values, etc.
- Prefer early returns / guard clauses over deep nested conditionals.

## 4. Type safety
- In statically or gradually typed languages (TypeScript, Python, Java, C#, Go, Rust, etc.), declare explicit types on every parameter, return value, and any variable whose type isn't obvious from its initializer. Avoid type-escape hatches (`any`, untyped `Object`, etc.) unless truly unavoidable - and if used, comment why.
- In dynamically typed languages with no native type syntax, add explicit runtime checks for any input whose type affects correctness, or use the language's typing extension if one exists (e.g. Python's `typing` module + type hints, which should be the default choice for Python over raw runtime checks).

## 5. Documentation: Doxygen-style header on every function
Every function - including small helpers - gets a doc comment immediately above it with this structure:

```
/**
 * @brief One-sentence description of what the function does.
 * @param paramName What this parameter is / represents.
 * @param otherParam What this parameter is / represents.
 * @return What is returned (state explicitly even for void/None - e.g. "Nothing.").
 */
```

Adapt the comment delimiters to the language, but always keep the literal `@brief`, `@param`, `@return` tags:
- C / C++ / Java / C# / JS / TS: `/** ... */` block as shown above.
- Python: triple-quoted docstring containing the same `@brief` / `@param` / `@return` lines.
- Go / Rust: native doc-comment syntax (`//` or `///`), one tag per line, same structure.

One `@param` line per parameter, in order. `@return` is always present, even when there's nothing to return.

## Worked example (JavaScript)

```javascript
/**
 * @brief Calculates the arithmetic mean of an array of numbers.
 * @param values Array of numbers to average. Must be non-empty.
 * @return The arithmetic mean as a number.
 */
function calculateAverage(values) {
  if (!Array.isArray(values)) {
    throw new TypeError('values must be an array');
  }
  if (values.length === 0) {
    throw new RangeError('values must not be empty');
  }

  const SUM_INITIAL_VALUE = 0;
  let runningTotal = SUM_INITIAL_VALUE;

  for (const value of values) {
    if (typeof value !== 'number' || Number.isNaN(value)) {
      throw new TypeError(`values must contain only numbers, got: ${value}`);
    }
    runningTotal += value;
  }

  return runningTotal / values.length;
}
```

Note what this demonstrates: verb-first camelCase function name, camelCase locals, an UPPER_SNAKE_CASE constant, guard-clause input validation, explicit edge-case handling (empty array, non-number elements), and the full `@brief/@param/@return` header.

## Checklist before returning code under this standard
- [ ] Every function name is verb-first
- [ ] camelCase variables, `UPPER_SNAKE_CASE` constants, `g_`-prefixed globals
- [ ] Each function has a single responsibility (or two tightly-coupled steps, max)
- [ ] No silent error handling; relevant edge cases are explicitly handled
- [ ] Types are declared or explicitly checked
- [ ] Every function has a `@brief`/`@param`/`@return` doc comment