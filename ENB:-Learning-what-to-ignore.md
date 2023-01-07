The Engineering Notebook post discusses learning what to (mostly) ignore in Rope's code, so I can focus on what *is* important.

**The saveit/cacheit decorator**

Previously I thought this decorator might be involved in saving/caching results of type inference. That does not appear to be the case, but I'll say much more in another ENB.

**Clashing class names**

`pyobjects.py` and `pyobjectsdef.py` contain classes with the same names. I would prefer that these classes have separate names, but I can easily live with the present naming scheme. When single-stepping through code, the debugger will, for example, report that an object is a `pyobjectsdef.PyClass`. In other words, the module name suffices to disambiguate the classes.

All classes should have proper docstrings, especially those classes with clashing names. The docstring should clearly describe the differences between the two classes. I'll say more about the costs of Rope's present documentation in another ENB.

As a Leo-specific workaround, I'll disambiguate the class names in the (Leo) nodes that contain those classes.

**Rope's startup code**

`ObjectInferTest.setUp` is:
```python
def setUp(self):
    super().setUp()
    self.project = testutils.sample_project()
```
and sample_project just creates a `Project` instance. Rope's actual startup code is much more complex, but for now I think it's safe to ignore the details.