Yesterday I started my active study of Rope's code.

These first hours of study produced several breakthroughs. I must record my thoughts *now* before the insights seem too obvious to mention!

### The initial code questions

- How can I study the code *actively*.
- How and where is the communication between classes?
- What data embodies type inference?
- How does Rope make type inferences?

I now have the general answers to the first three questions!

### The "Hello World" unit test

My long-standing plan was to use one or more unit tests as a test bed for study. But what test to use?

The first candidate was `codeanalyzetest.py`. **Breakthrough**! A brief look at that test file showed that the classes in Rope's `codeanalyze` module aren't directly involved in making inferences!

The second candidate was `objectinfertest.py`. The name `test_simple_type_inferencing` looked promising:

```python
def test_simple_type_inferencing(self):
    code = dedent("""\
        class Sample(object):
            pass
        a_var = Sample()
    """)
    scope = libutils.get_string_scope(self.project, code)
    sample_class = scope["Sample"].get_object()
    a_var = scope["a_var"].get_object()
    self.assertEqual(sample_class, a_var.get_type())
```
This test got me on my way. After several hours of single-stepping (and note-taking), I had accumulated the following notes directly in the unit test:
```python
def test_simple_type_inferencing(self):
    code = dedent("""\
        class Sample(object):
            pass
        a_var = Sample()
    """)

    g.pdb()  # Same as import pdb; pdb.set_trace

    # scope is a GlobalScope.
    # scope.pyobject is a PyModule.
    scope = libutils.get_string_scope(self.project, code)
    
    # scope["Sample"] is a DefinedName.
    # scope["Sample"].pyobject is a PyClass.
    sample_class = scope["Sample"].get_object()
    
    # scope["a_var"] is an AssignedName.
    # scope["a_var"].pyobject is an _Inferred.
    # scope["a_var"].get_object() is a PyObject.
    a_var = scope["a_var"].get_object()

    self.assertEqual(sample_class, a_var.get_type())
```
But this summary is getting ahead of myself. It's *so* easy to succumb to the **curse of knowledge**! The next few sections will discuss my notes from this "debugging" session.

### Communication



### Summary

In hindsight, I might have started single-stepping earlier. But that delay is of little importance now.

**Active study**: `ObjectInferTest.test_simple_type_inferencing` is my "Hello World" unit test.
This test:
- makes a simple (easily understood!) inference.
- executes much of Rope's startup and soi code.

**Communication**: Rope's startup logic creates Project and PyCore objects. Most classes can access these objects directly (through their ivars) or indirectly (through the ivars of other classes directly accessible from their ivars).

**Data**: Afaik, The `Scope` class contains all (most?) of the computed type inferences. If `scope` is a `Scope`, statements of the form `scope[name]`, where `name` (a string) is a member of the scope, are the door through which all inferences may be obtained.

