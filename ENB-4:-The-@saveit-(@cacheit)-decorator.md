This long Engineering Notebook post examines the `@saveit` (aka `@cacheit`) decorator in great detail. I spent several days studying what this decorator does, who calls it (and why), and its strengths and (maybe) weaknesses. I'll present detailed traces obtained by instrumenting the decorator.

**tl;dr:** This decorator is a clever way of lazily initializing data. The decorator likely plays a marginal role in type inference. Its docstring deserves improving, and a new name might be advisable.

This ENB is pre-writing for a better docstring for `@saveit`. The ENB shows why I can create Rope's Theory of Operation. I can write first drafts before the curse of knowledge renders everything "obvious".

### The decorator

Here is the existing decorator:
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
Those with the curse of knowledge (including me, now) might ask, "What's the big deal?" But I remember the day before yesterday when I thought this decorator might play a role in caching the results of type inference. That does not appear to be the case.

This seemingly simple decorator has complex effects. Let's take a closer look.

### Tracing the decorator

Here is the decorator, renamed, with a new docstring, and instrumented with tracing code:

<details>

```python
def inject(func):
    """
    A decorator that injects a singleton ivar (in self) if the ivar does
    not already exist.

    The ivar's name (ivar_name) is f"_{func.__name__}".

    :param func: A function/method that instantiates an object.
    
    :return: getattr(self, ivar_name), the value of the ivar.
    """
    ivar_name = f"_{func.__name__}"

    def _wrapper(self, *args, **kwargs):
        tag = "@inject"
        if not hasattr(self, ivar_name):
            # Instantiate the object.
            obj = func(self, *args, **kwargs)
            if 1:  # Tracing version.
                injected_name = f"{self.__class__.__name__}.{ivar_name}"
                func_s = repr(func).replace("<function ", "")
                i = func_s.find(" at ")
                description = f"{func_s[:i]:30} = {obj.__class__.__name__}"
                if 1:  # Brief
                    print(f"{tag} ivar: {injected_name:>30} = {description}")
                else:
                    print("")
                    g.printObj(obj, tag=f"{tag} ivar: {injected_name} = {description}")
            setattr(self, ivar_name, obj)

        return getattr(self, ivar_name)

    return _wrapper

cacheit = inject
saveit = inject
```

</details>

Here are the traces resulting from running the `test_simple_type_inferencing` test, with brief traces:

```console
ropetest\objectinfertest.py
@inject ivar:                Project._pycore = _Project.pycore                = PyCore
@inject ivar:               Project._history = _Project.history               = History
@inject ivar:      CreateFolder.__operations = Change._operations             = _ResourceOperations
@inject ivar:     GlobalScope.__scope_finder = GlobalScope._scope_finder      = _HoldingScopeFinder
@inject ivar:                PyModule._lines = PyModule.lines                 = SourceLinesAdapter
@inject ivar:        GlobalScope._get_scopes = Scope.get_scopes               = list
@inject ivar:        PyModule._logical_lines = PyModule.logical_lines         = CachingLogicalLineFinder
@inject ivar:    ClassScope._get_logical_end = Scope.get_logical_end          = int
@inject ivar:          BuiltinModule._module = BuiltinModule.module           = module
@inject ivar:      BuiltinModule._attributes = BuiltinModule.attributes       = dict
@inject ivar:  BuiltinObject._get_attributes = BuiltinClass.get_attributes    = dict
```

Some of the injected values are class (instances). Other values are ints, dicts, lists, etc. The traces don't distinguish between a class *instance* and class *name* (which might be a factory). However, I *think* all the injected values are instances, not factories.

**Note to myself**: consider using inspect to resolve ambiguities.

**Note**: The "injected" class (LHS) not be the same as the "injecting" (RHS) class, as in these entries:
```console
@inject ivar:                Project._pycore = _Project.pycore                = PyCore
@inject ivar:               Project._history = _Project.history               = History
@inject ivar:      CreateFolder.__operations = Change._operations             = _ResourceOperations
@inject ivar:        GlobalScope._get_scopes = Scope.get_scopes               = list
@inject ivar:    ClassScope._get_logical_end = Scope.get_logical_end          = int
```

Here is the verbose version of the traces:

<details>

```console
ropetest\objectinfertest.py

@inject ivar: Project._pycore = _Project.pycore                = PyCore
 <rope.base.pycore.PyCore object at 0x000002D80BCAFD00>

@inject ivar: Project._history = _Project.history               = History
 <rope.base.history.History object at 0x000002D80BD3CAF0>

@inject ivar: CreateFolder.__operations = Change._operations             = _ResourceOperations
 <rope.base.change._ResourceOperations object at 0x000002D80BD3CBB0>

@inject ivar: GlobalScope.__scope_finder = GlobalScope._scope_finder      = _HoldingScopeFinder
 <rope.base.pyscopes._HoldingScopeFinder object at 0x000002D80BD3CE80>

@inject ivar: PyModule._lines = PyModule.lines                 = SourceLinesAdapter
 <rope.base.codeanalyze.SourceLinesAdapter object at 0x000002D80BD3CB80>

@inject ivar: GlobalScope._get_scopes = Scope.get_scopes               = list
[
         <rope.base.pyscopes.ClassScope object at 0x000002D80BD3D1B0>
]

@inject ivar: PyModule._logical_lines = PyModule.logical_lines         = CachingLogicalLineFinder
 <rope.base.codeanalyze.CachingLogicalLineFinder object at 0x000002D80BD3D180>

@inject ivar: ClassScope._get_logical_end = Scope.get_logical_end          = int
 2

@inject ivar: BuiltinModule._module = BuiltinModule.module           = module
 <module 'builtins' (built-in)>

@inject ivar: BuiltinModule._attributes = BuiltinModule.attributes       = dict
{
            ArithmeticError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3D450>,
             AssertionError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3D510>,
             AttributeError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3D5D0>,
              BaseException:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3D690>,
            BlockingIOError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3D750>,
            BrokenPipeError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3D810>,
                BufferError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3D8D0>,
               BytesWarning:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3D990>,
          ChildProcessError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3DA50>,
     ConnectionAbortedError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3DB10>,
            ConnectionError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3DBD0>,
     ConnectionRefusedError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3DC90>,
       ConnectionResetError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3DD50>,
         DeprecationWarning:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3DE10>,
                   EOFError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3DED0>,
                   Ellipsis:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3E020>,
            EncodingWarning:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3E0B0>,
           EnvironmentError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3E170>,
                  Exception:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3E230>,
                      False:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3E320>,
            FileExistsError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3E3B0>,
          FileNotFoundError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3E470>,
         FloatingPointError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3E530>,
              FutureWarning:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3E5F0>,
              GeneratorExit:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3E6B0>,
                    IOError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3E770>,
                ImportError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3E830>,
              ImportWarning:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3E8F0>,
           IndentationError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3E9B0>,
                 IndexError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3EA70>,
           InterruptedError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3EB30>,
          IsADirectoryError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3EBF0>,
                   KeyError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3ECB0>,
          KeyboardInterrupt:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3ED70>,
                LookupError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3EE30>,
                MemoryError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3EEF0>,
        ModuleNotFoundError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3EFB0>,
                  NameError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3F070>,
         NotADirectoryError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3F130>,
             NotImplemented:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3F220>,
        NotImplementedError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3F2B0>,
                    OSError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3F370>,
              OverflowError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3F430>,
  PendingDeprecationWarning:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3F4F0>,
            PermissionError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3F5B0>,
         ProcessLookupError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3F670>,
             RecursionError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3F730>,
             ReferenceError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3F7F0>,
            ResourceWarning:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3F8B0>,
               RuntimeError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3F970>,
             RuntimeWarning:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3FA30>,
         StopAsyncIteration:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3FAF0>,
              StopIteration:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3FBB0>,
                SyntaxError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3FC70>,
              SyntaxWarning:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3FD30>,
                SystemError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3FDF0>,
                 SystemExit:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3FEB0>,
                   TabError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3FF70>,
               TimeoutError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD68070>,
                       True:     <rope.base.builtins.BuiltinName object at 0x000002D80BD68160>,
                  TypeError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD681F0>,
          UnboundLocalError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3CFA0>,
         UnicodeDecodeError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD68310>,
         UnicodeEncodeError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD683D0>,
               UnicodeError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD68490>,
      UnicodeTranslateError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD68550>,
             UnicodeWarning:     <rope.base.builtins.BuiltinName object at 0x000002D80BD68610>,
                UserWarning:     <rope.base.builtins.BuiltinName object at 0x000002D80BD686D0>,
                 ValueError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD68790>,
                    Warning:     <rope.base.builtins.BuiltinName object at 0x000002D80BD68850>,
               WindowsError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD68910>,
          ZeroDivisionError:     <rope.base.builtins.BuiltinName object at 0x000002D80BD689D0>,
            __build_class__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD68A90>,
                  __debug__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD68B50>,
                    __doc__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD68C10>,
                 __import__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD68CA0>,
                 __loader__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD68D30>,
                   __name__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD68E20>,
                __package__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD68EE0>,
                   __spec__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD68FA0>,
                        abs:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69030>,
                      aiter:     <rope.base.builtins.BuiltinName object at 0x000002D80BD690C0>,
                        all:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69150>,
                      anext:     <rope.base.builtins.BuiltinName object at 0x000002D80BD691E0>,
                        any:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69270>,
                      ascii:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69300>,
                        bin:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69390>,
                       bool:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69420>,
                 breakpoint:     <rope.base.builtins.BuiltinName object at 0x000002D80BD694E0>,
                  bytearray:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69570>,
                      bytes:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69630>,
                   callable:     <rope.base.builtins.BuiltinName object at 0x000002D80BD696F0>,
                        chr:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69780>,
                classmethod:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69810>,
                    compile:     <rope.base.builtins.BuiltinName object at 0x000002D80BD698D0>,
                    complex:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69960>,
                  copyright:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69A50>,
                    credits:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69B10>,
                    delattr:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69BA0>,
                       dict:     <rope.base.builtins.BuiltinName object at 0x000002D80B5E70D0>,
                        dir:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69CF0>,
                     divmod:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69D80>,
                  enumerate:     <rope.base.builtins.BuiltinName object at 0x000002D80B8D9F90>,
                       eval:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69ED0>,
                       exec:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69F60>,
                       exit:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6A020>,
                     filter:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6A0B0>,
                      float:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6A170>,
                     format:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6A230>,
                  frozenset:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6A2C0>,
                    getattr:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6A380>,
                    globals:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6A410>,
                    hasattr:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6A4A0>,
                       hash:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6A530>,
                       help:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6A5F0>,
                        hex:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6A680>,
                         id:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6A710>,
                      input:     <rope.base.builtins.BuiltinName object at 0x000002D80B8DA230>,
                        int:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6A830>,
                 isinstance:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6A8F0>,
                 issubclass:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6A980>,
                       iter:     <rope.base.builtins.BuiltinName object at 0x000002D80B8DA1A0>,
                        len:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6AAA0>,
                    license:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6AB60>,
                       list:     <rope.base.builtins.BuiltinName object at 0x000002D80B5E6CE0>,
                     locals:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6ACB0>,
                        map:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6AD40>,
                        max:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6AE00>,
                 memoryview:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6AE90>,
                        min:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6AF50>,
                       next:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6AFE0>,
                     object:     <rope.base.builtins.BuiltinName object at 0x000002D80B8DA050>,
                        oct:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6B130>,
                       open:     <rope.base.builtins.BuiltinName object at 0x000002D80B8D9BA0>,
                        ord:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6B250>,
                        pow:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6B2E0>,
                      print:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6B370>,
                   property:     <rope.base.builtins.BuiltinName object at 0x000002D80B8D9E70>,
                       quit:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6B4F0>,
                      range:     <rope.base.builtins.BuiltinName object at 0x000002D80B8D9C30>,
                       repr:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6B640>,
                   reversed:     <rope.base.builtins.BuiltinName object at 0x000002D80B8D9CC0>,
                      round:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6B790>,
                        set:     <rope.base.builtins.BuiltinName object at 0x000002D80B5E7FA0>,
                    setattr:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6B8E0>,
                      slice:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6B970>,
                     sorted:     <rope.base.builtins.BuiltinName object at 0x000002D80B8D9D50>,
               staticmethod:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6BAC0>,
                        str:     <rope.base.builtins.BuiltinName object at 0x000002D80B8D86A0>,
                        sum:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6BC40>,
                      super:     <rope.base.builtins.BuiltinName object at 0x000002D80B8D9DE0>,
                      tuple:     <rope.base.builtins.BuiltinName object at 0x000002D80B5E7DF0>,
                       type:     <rope.base.builtins.BuiltinName object at 0x000002D80B8DA110>,
                       vars:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6BF10>,
                        zip:     <rope.base.builtins.BuiltinName object at 0x000002D80B8D9F00>
}

@inject ivar: BuiltinObject._get_attributes = BuiltinClass.get_attributes    = dict
{
          __class__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6AA40>,
        __delattr__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6BE20>,
            __dir__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6B0D0>,
            __doc__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69E70>,
             __eq__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6BFA0>,
         __format__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6B400>,
             __ge__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6B430>,
   __getattribute__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6BCA0>,
             __gt__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6BA60>,
           __hash__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6B730>,
           __init__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6B580>,
  __init_subclass__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6B5B0>,
             __le__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6B190>,
             __lt__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6BB50>,
             __ne__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6B880>,
            __new__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6BD90>,
         __reduce__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6BDC0>,
      __reduce_ex__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD69C00>,
           __repr__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD6AC50>,
        __setattr__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD3D360>,
         __sizeof__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD74040>,
            __str__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD740D0>,
   __subclasshook__:     <rope.base.builtins.BuiltinName object at 0x000002D80BD74160>
}
```

</details>

### What does the decorator do?

Heh. I omitted this section in the first draft due to the curse of (newly-acquired) knowledge!

This is a clever, useful decorator. Let's look again at the wrapper, including its context

```python
name = "_" + func.__name__

def _wrapper(self, *args, **kwds):
    if not hasattr(self, name):
        setattr(self, name, func(self, *args, **kwds))
    return getattr(self, name)
```
After much study it is now "clear" that this code does two things:

- It implements the **lazy singleton pattern**: the line `setattr(self, name, func(self, *args, **kwds))` is only ever executed once,
  and then only when the decorated function is first executed (*not* when the function's module is imported).
- It injects a **private helper ivar** into `self`. The name of this ivar is `"_" + func.__name__`, but see below.

Notes:
- *Only this decorator* is ever going to use the private ivar.
- This decorator could be called "lazy": the *wrapper* calls `func` (and injects the helper ivar)
  only when first executed, *not* at import time.
- `func` could return a (Callable) factory *function* (not a value).
  In that case the decorator itself creates the infrastructure for a factory, not a singleton.

### Suggestions

1. `f"_singleton_{func.__name__}.replace('__', '_')` would be a better name for the private helper ivar.
2. `@singleton` seems like a better name than either `@saveit` or `@cacheit`.
3. If Rope *does* use this decorator to create factories, then a *separate* `@factory` decorator would be a good idea.
   - In that case, `f"_factory_{func.__name__}.replace('__', '_')` would be a good name for the private helper ivar.
   - More importantly, the docstring for `@factory` would be different from the docstring of `@singleton`!

### Summary

This decorator is clever:
- It avoids having to create helper (private) ivars explicitly.
- It creates the data structures on demand, avoiding thorny issues concerning when to create data during startup.
- It approves upon Leo's "finish-create" startup pattern.

`@singleton` seems like a better name than either `saveit` or `cacheit`.

A *separate* `@factory` decorator would be appropriate if `func` returns a factory instead of an unchanging value.

I can (mostly) ignore this decorator now. The decorator involves startup, not type inference.