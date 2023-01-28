This ENB discusses my first investigations into Rope's type inference code.

#### Goals

- Improve Rope's documentation and docstrings.
- Prepare to write AOI (Annotation-based Object Inference) using as much of Rope's existing code as possible.

#### Write early. Write too much, not too little

- Write these notes *now*, (*before* Ahas) while most things are unknown or confusing.<br>
  It's impossible to write documentation for newbies once most things before clear/obvious!
- This (and all future) ENBs will be pre-writing for new Rope documentation.<br>
  It's better to have too many notes here than too few.

#### First real study

PR [PR #653](https://github.com/python-rope/rope/pull/653) contains all my study code. This PR will always remain a draft.

I added traces (and calls to `pdb.set_trace()`) to one unit test: `ObjectInferTest.test_simple_type_inferencing`.

I also added traces to various ctors. For example, here is the trace in `PyDefinedObject.__init__`:
```python
    if getattr(g, 'trace_ctors', None):  ###
        g.trace(f"{g.get_ctor_name(self, __file__)} {ast_node.__class__.__name__:14}", g.callers())
```
To make this work, I added the following code to the unit test:
```python
    trace = False  # Set to False when running all tests.

    def get_ctor_name(self, file_name):
        """Return <module-name>.<class-name>:>20"""
        class_name = self.__class__.__name__
        module_name = g.shortFileName(file_name).replace('.py', '')
        combined_name = f"{module_name}.{class_name}"
        return f"{combined_name:>25}"

    if trace:
        g.trace_ctors = True  # True: Enable tracing in ctors.
        g.get_ctor_name = get_ctor_name  # Inject the formatting function.
```
I also added `from leo.core.leoGlobals import g` as needed in the various rope files.

These traces allowed me to locate the code that instantiates important classes.

#### First Ahas

I learned that some (most?) classes were instantiated only as needed.<br>
I wonder whether AOI will use this strategy. I suspect not...

Rope contains *many* visitor classes. I realized that I had not found *any* of them.<br>
Progress: Now I know that the test case relies on _ScopeVisitor._ClassDef.

Today's work added the following documentation to the test case:
```python
    # Calling scope["Sample"] (via _ScopeVisitor._ClassDef)
    #     instantiates pyobjects.PyClass *and* pyobjectsdef.PyClass.
    #     (Because pyobjectsDef.PyClass is a subclass of pyobjects.PyClass.)
    # scope["Sample"] is a pynamesdef.DefinedName.

*Aha!*: `pdb` shows file/module names in addition to line numbers.<br>
I never noticed (or needed) those names when working with Leo,<br>
but in Rope many classes have the same names, so this extra info is crucial!

#### First traces

I run one unit tests with `test-one-r.cmd`:

<details>

```console
@path c:\Scripts\
@language batch
echo off
cls
cd c:\Repos\ekr-clone-rope2

rem -k test_name
rem -s: don't capture stderr, stdout.
rem -x: fail fast
rem -W error::Warning

call pytest ropetest/objectinfertest.py::ObjectInferTest::test_simple_type_inferencing -s %*
```

</details>

Here are some recent traces:

```console
===== after setUp

__init__     pyobjectsdef.PyModule                _callTestMethod,test_simple_type_inferencing,get_string_scope,get_string_module
__init__        pyobjects.PyModule Module         get_string_scope,get_string_module,PyModule.__init__,PyModule.__init__
__init__        pyobjects.PyModule Module         test_simple_type_inferencing,get_string_scope,get_string_module,PyModule.__init__

===== after get_string_scope

test_simple_type_inferencing *** scope.pyobject <rope.base.pyobjectsdef.PyModule "" at 0x1cfe57cfb80>
__init__         pyobjects.PyClass ClassDef       _create_structural_attributes,visit,_ClassDef,PyClass.__init__
__init__      pyobjectsdef.PyClass                _get_structural_attributes,_create_structural_attributes,visit,_ClassDef

===== after sample_class = scope["Sample"].get_object()

sample_class: <rope.base.pyobjectsdef.PyClass "::Sample" at 0x1cfe57cf640>
```