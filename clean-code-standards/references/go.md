# Go-specific notes

Go has one conflict with the core rules that isn't just style preference - it's enforced by the compiler.

## Export-via-capitalization (not optional)
Go uses the first letter's case to control visibility: a capitalized identifier is exported (importable from other packages), a lowercase one is package-private. This is the compiler's mechanism, not a style choice you can override.

Resolution:
- **Exported** functions: still verb-first, but PascalCase - `CalculateTotal`, `FetchUserData`.
- **Unexported** (package-private) functions: the skill's standard camelCase - `calculateTotal`, `fetchUserData`.
- **Exported package-level "globals"**: the `g_` prefix won't work here, because a lowercase first letter makes Go treat it as unexported regardless of what follows. If a package-level variable genuinely needs to be exported, drop the prefix and use plain PascalCase (`ActiveConnections`), and say so in the doc comment so it's still clear it's shared state.
- **Unexported package-level "globals"**: `g_` prefix + camelCase works fine and is the common case - `g_activeConnections`.

## Error handling: return values, not exceptions
Go doesn't use try/catch for normal control flow. Apply the skill's "no silent failures" rule like this:
- Functions that can fail return `(value, error)`, and the error is always the last return value.
- Callers check `if err != nil` immediately after the call - never discard an error with `_` unless you can justify in a comment why it's truly safe to ignore.
- Wrap errors with context using `fmt.Errorf("doing X: %w", err)` - the `%w` verb preserves the chain so callers can still use `errors.Is`/`errors.As`.
- Reserve `panic` for programmer errors that should never happen at runtime (e.g. an invariant violation), not for expected failure cases like bad input - those go through the normal `error` return.

## Type safety
Go is statically typed natively, so explicit types are already the norm - the main thing to watch is overuse of `interface{}` / `any`, which quietly defeats the point. Prefer concrete types, or generics (Go 1.18+) when you need to genuinely parameterize over types.

## Constants
Local `const` declarations inside a function still follow the core rule: if it's a fixed/config-like value, `UPPER_SNAKE_CASE`; if it's computed, it's a regular `:=` variable in camelCase, not a `const` at all (Go's `const` can only hold compile-time-known values anyway, so this mostly resolves itself).

## Doc comments
Godoc tooling expects the comment to start with the identifier's own name (e.g. `CalculateAverage does X...`). Reconcile this with the skill's `@brief/@param/@return` format by leading with the godoc-style sentence, then adding the tagged lines below it.

## Worked example

```go
package stats

import "fmt"

// CalculateAverage computes the arithmetic mean of a slice of values.
//
// @brief Calculates the arithmetic mean of a slice of float64 values.
// @param values Slice of numbers to average. Must be non-empty.
// @return The arithmetic mean as a float64, and an error if values is empty.
func CalculateAverage(values []float64) (float64, error) {
	if len(values) == 0 {
		return 0, fmt.Errorf("calculating average: values must not be empty")
	}

	runningTotal := sumValues(values)

	return runningTotal / float64(len(values)), nil
}

// sumValues adds up all values in a slice.
//
// @brief Sums all elements of a slice of float64 values.
// @param values Slice of numbers to sum. May be empty (returns 0).
// @return The sum of all elements as a float64.
func sumValues(values []float64) float64 {
	const sumInitial = 0.0
	runningTotal := sumInitial

	for _, value := range values {
		runningTotal += value
	}

	return runningTotal
}
```

Note: `CalculateAverage` is exported (PascalCase, since the package's public API likely needs it), while the helper `sumValues` stays unexported (camelCase) since it's an internal implementation detail - demonstrating the export-capitalization resolution above alongside the skill's normal SRP split.