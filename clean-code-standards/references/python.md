# Python-specific notes

Python has the sharpest conflict with the core naming rules of any language here, plus some extra considerations once ML/data work enters the picture.

## The PEP8 conflict (real, not cosmetic)
PEP8 - and the entire Python ecosystem's tooling, linters, and unwritten social contract - expects `snake_case` for functions and variables. This skill mandates camelCase instead. That's a deliberate override per the core rules, but it has real consequences worth knowing:

- Your code will look foreign to other Python developers and to linters like `pylint`/`ruff` running default configs (they'll flag camelCase names).
- **Hard exception, not a style choice**: Python's dunder (magic) methods - `__init__`, `__call__`, `__getitem__`, `__repr__`, etc. - and any method name *required by a framework you're subclassing* (e.g. PyTorch's `forward`, scikit-learn's `fit`/`transform`/`predict`, `__len__` for sequence protocols) must keep their exact required spelling. These are interface contracts enforced by the language or library, not naming choices - apply this skill's camelCase rule only to your own new methods/functions, never to overriding a name a framework expects.

## Type hints
Default to the `typing` module / native type hint syntax over raw runtime `isinstance` checks wherever a hint can express the constraint:
```python
def calculateAverage(values: list[float]) -> float:
```
For ML/data code specifically, hint with the actual library types where they exist - `numpy.ndarray`, `torch.Tensor`, `pandas.DataFrame` - rather than generic `Any`. Note that none of these express *shape* or *dtype* in the type system itself, so put that detail in the `@param` description instead:
```
@param features Array of shape (N, D), dtype float32. N = batch size, D = feature dimension.
```

## Error handling
- Never use a bare `except:` - always catch a specific exception type (or a small explicit tuple of types).
- Raise specific/custom exception classes for domain errors rather than generic `Exception`.
- Use `raise NewError("...") from originalError` to preserve the original traceback as the cause, mirroring the "wrap, don't swallow" rule from the core skill.

## Edge cases for ML/data work
Beyond the general edge-case rule, these come up constantly once you're past basic scripts:
- Empty dataset / empty batch.
- NaN or Inf values in input arrays (`np.isfinite`, `torch.isfinite`) - silently propagating these through a model is a classic, hard-to-debug bug.
- Shape/dimension mismatches between arrays/tensors before an operation that assumes alignment.
- Device mismatches if using PyTorch (a CPU tensor and a GPU tensor can't be combined directly) - worth an explicit check or `.to(device)` call rather than letting it crash deep in the framework.

## Docstring format note
The Python ecosystem mostly uses Google-style or NumPy-style docstrings (the format `Sphinx`'s `napoleon` extension and most ML library docs are built around), not Doxygen-style `@brief/@param/@return`. This skill still uses `@brief/@param/@return` for consistency with the other languages here - that's fine for your own/internal code, but if you're ever publishing something via Sphinx autodoc, flag it: you'd either need `napoleon`'s Doxygen-compatibility setting or a conversion pass.

## Worked example (ML-flavored)

```python
import numpy as np


def normalizeArray(values: np.ndarray) -> np.ndarray:
    """
    @brief Normalizes a numpy array to zero mean and unit variance.
    @param values Array of shape (N,) or (N, D), dtype float32/float64.
        Must be non-empty and free of NaN/Inf.
    @return A new array of the same shape, normalized to zero mean and unit variance.
    """
    if not isinstance(values, np.ndarray):
        raise TypeError("values must be a numpy ndarray")
    if values.size == 0:
        raise ValueError("values must not be empty")
    if not np.all(np.isfinite(values)):
        raise ValueError("values must not contain NaN or Inf")

    mean = values.mean()
    std = values.std()
    if std == 0:
        raise ValueError("values has zero variance; cannot normalize")

    return (values - mean) / std
```

Note `mean` and `std` stay camelCase (not `MEAN`/`STD`) - they're computed from runtime data, not fixed constants, per the core skill's constant test ("would this still make sense at the top of the file?" - no, it depends entirely on the input).