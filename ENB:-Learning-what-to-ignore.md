The Engineering Notebook post discusses learning what to (mostly) ignore in Rope's code, so I can focus on what *is* important.

**The saveit/cacheit decorator**

Previously I thought this decorator might be involved in saving/caching results of type inference. That does not appear to be the case, but I'll say much more in another ENB.

**Clashing class names**

`pyobjects.py` and `pyobjectsdef.py` contain classes with the same names, which was confusing. I can easily live with the present naming scheme because the debugger will report both the module and class names.

Still, it would be best if docstrings clearly explain the differences between classes with the same name! I'll say more about the costs of Rope's present documentation in another ENB.
As a Leo-specific workaround, I'll disambiguate the class names in the (Leo) nodes that contain those classes.

**Rope's startup code**

`ObjectInferTest.setUp` is:
```python
def setUp(self):
    super().setUp()
    self.project = testutils.sample_project()
```
and sample_project just creates a `Project` instance. Rope's actual startup code is much more complex, but for now I think it's safe to ignore the details.