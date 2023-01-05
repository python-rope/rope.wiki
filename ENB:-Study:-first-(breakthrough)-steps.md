Yesterday I started my active study of Rope's code.

These first hours of study produced several breakthroughs. I must record my thoughts *now* before the insights seem too obvious to mention!

### The initial code questions

- How can I study the code *actively*.
- How and where is the communication between classes?
- What data embodies type inference?
- How does Rope make type inferences?

I now have the general answers to the first three questions!

### The "Hello World" unit test

My long-standing plan was to use one or more unit tests as a test bed for study.

### Summary

In hindsight, I might have started single-stepping earlier. But that delay is of little importance now.

**Active study**: `ObjectInferTest.test_simple_type_inferencing` is my "Hello World" unit test.
This test:
- makes a simple (easily understood!) inference.
- executes much of Rope's startup and soi code.

**Communication**: Rope's startup logic creates Project and PyCore objects. Most classes can access these objects directly (through their own ivars) or indirectly (through the ivars of other classes directly accessible from their own ivars).

**Data**: Afaik, The `Scope` class contains all (most?) of the computed type inferences. If `scope` is a `Scope` statements of the form `scope[name]`, where `name` (a string) is a member of the scope, are the door through which all inferences may be obtained.

