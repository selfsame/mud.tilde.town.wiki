Components can declare lifecycle functions for transforming their values by using the following decorators.
```
@construct
def foo(v): return v

@merge
def foo(a, b): return a+b

@serialize
def foo(v): return v

@deserialize
def foo(v): return v
```