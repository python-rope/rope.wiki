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

Single-stepping through a simple unit test puts allowed me to ignore those parts not involved in the test. This focus allowed me to take notes on those classes that *are* involved in the tests! Here are my notes regarding the communication between classes.

```
# PyObject ivars:
self.type

# DefinedName ivars:
self.pyobject

# PyDefinedObject ivars:
self.pycore = pycore
self.ast_node
self.scope
self.parent
self.structural_attributes = None
self.concluded_attributes  # _ConcludedData
self.attributes = self.get_module()._get_concluded_data()
self.defineds = None

# _Inferred ivars:
self.get_inferred = get_inferred
self.concluded # _ConcludedData

# _ConcludedData
self.data

# PyCore ivars:
self.project
self.cache_observers
self.module_cache
self.extension_cache
self.object_info # ObjectInfoManager(project)

# Scope/GlobalScope ivars:
self.pycore
self.pyobject
self.parent
scope[name] # PyName
self.names  # GlobalScope only

# ObjectInfoManager ivars:
self.project = project
self.to_textual = transform.PyObjectToTextual(project)
self.to_pyobject = transform.TextualToPyObject(project)
self.doi_to_pyobject # doi only
```

### Startup and setUp

`ObjectInferTest.setUp` executes a simplified version of Rope's startup logic:
```python
def setUp(self):
    super().setUp()
    self.project = testutils.sample_project()
```
Alas, putting a call to `g.pdb()` after the call to `super().setUp()` falls into the debugger for *all* tests in the `ObjectInferTest` class. For now this isn't a huge concern.

If I want to single-step through `testutils.sample_project` I can:
- insert the call to `g.pdb()`,
- look around,
- kill the console :-)

An alternative might guard the call to `g.pdb()` with a test on self.description.

In any case, looking around at the *results* of the call to `testutils.sample_project()` was good enough for my initial explorations.

### Summary

In hindsight, I might have started single-stepping earlier. But that delay is of little importance now.

**Active study**: `ObjectInferTest.test_simple_type_inferencing` is my "Hello World" unit test.
This test:
- makes a simple (easily understood!) inference.
- executes much of Rope's startup and soi code.

**Communication**: Rope's startup logic creates Project and PyCore objects. Most classes can access these objects directly (through their ivars) or indirectly (through the ivars of other classes directly accessible from their ivars).

**Data**: Afaik, the `Scope` class contains all (most?) of the computed type inferences. If `scope` is a `Scope`, statements of the form `scope[name]`, where `name` (a string) is a member of the scope, provide access to all inferences!

**Type inference**: The question "How does Rope make inferences?" still remains. I'll soon start single-stepping through interesting ast visitors.

**New questions**:
- What is a `PyObject`? It clearly has a central role in soi.
- What is `_Inferred`'s role?
- What do all the data in `PyDefinedObject` mean?

**The curse of knowledge**: It's impossible for experienced devs to understand the confusion of newbies. It's imperative to document Ahas immediately, before they become "obvious". For example, in retrospect (only!), `scope[name]` is the way to access inferences about name. The unit tests scream this fact. But newbies are overwhelmed with the blah, blah of blah of a large code base. *Everything* must be learned, and internalized.

In short: a very good day at the office!