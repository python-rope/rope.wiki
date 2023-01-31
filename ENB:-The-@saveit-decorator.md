This Engineering Notebook post examines the `@saveit` decorator:

```python
def saveit(func):
    """A decorator that caches the return value of a function"""

    name = "_" + func.__name__

    def _wrapper(self, *args, **kwds):
        if not hasattr(self, name):
            setattr(self, name, func(self, *args, **kwds))
        return getattr(self, name)

    return _wrapper

cacheit = saveit
```

This decorator:

- implements the **lazy singleton pattern**: the line `setattr(self, name, func(self, *args, **kwds))` is executed once,
  when the decorated function is first executed (*not* when the function's module is imported).
- injects a **private helper ivar** into `self`. The name of this ivar is `"_" + func.__name__`.
- avoids having to create helper (private) ivars explicitly.
- creates the data structures on demand, avoiding thorny issues concerning when to create data during startup.
- improves upon Leo's "finish-create" startup pattern, which I borrowed from Apple's Yellowbox framework.

**Creating factories**

`func` could return a (Callable) factory *function* (not a value), in which case the decorator would create the infrastructure for a factory, not a singleton. If so, a *separate* `@factory` decorator might be appropriate.

**Summary**

I can (mostly) ignore this decorator now :-) The decorator involves startup, not type inference.