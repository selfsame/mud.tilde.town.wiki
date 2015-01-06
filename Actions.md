# actions module
[actions](https://github.com/selfsame/mud.tilde.town/blob/master/src/actions)

Actions are named functions that dispatch on lifecycle, arity, and argument predicate function checks. They and are used as often as possible whenever functions handle 'game' behavior or operate on entities.

Actions are modelled after the functions/actions/rulebooks of the [inform7 language](http://www.plover.net/~pscion/inform7.html#actions).

Multiple actions of the same name can be declared for specific situations, declared in a order that covers general use first with cascading refinements. 

```python
@action
@given(entity, anything)
def close(a, b):
  say("You can't close that.")

@action
@given(entity, a(closed, container))
def close(a, b):
  say("It's already closed.")

@action
@given(entity, a(opened, container))
def close(a, b):
  b["closed"] = True
  say("You close the "+name(b)+".")
  return True
```

### lifecycle decorator

The first decorator on an action declares the lifecycle that it is invoked in: 
```python
#check returns True to succeed or False to abort the action
@check 
#the three cycles, at most one version will be invoked, but all three can co-exist
@before 
@action 
@after
```

### argument decorator

```@given(player, a(located, thing), number)```

The predicate decorator allow you to dispatch the action based on the arity count and predicate Truth of args.

Predicates are simple boolean functions of one arg. They usually serve as type signatures and component existence checks. 

[predicates.py](https://github.com/selfsame/mud.tilde.town/blob/master/src/predicates.py) has some composition functions that attempt to make predicates composable in a readable way. (```a, non, equals```  )


## Calling actions
```actions.core``` provides the action calling functions:

```python
act("actionname", *args)
#routes the action, returning the @action result if any

_act("actionname", *args)
#routes the action, returning the a map with "before", "action", "after" keys with return values if they were dispatched
```

## Organization

action namespaces are placed in the actions module, and require the following import to be registered:
```python
import sys, os
sys.path.append(os.path.join(os.path.dirname(__file__), '..'))
from core import *
```
The actions/__init__.py file will then need to import * from the submodule to make them available for use

The order in which the submodules are imported and the functions are ordered is very important for how actions override each other.  Broad catch-alls should be placed on top, with a cascading hierarchy of refinements for edge cases.

## Rational

1. Dispatching functions by argument types/arity is a feature of many languages, and allows some useful design patterns.
2. Entities are *combinations* of components. Predicate dispatch facilitates this. 
3. Decentralization.  You can release 'libraries' of behavior without having to override generic functions, this means libraries can compose easily.
4. Decoupled. If components change structure, predicates can be updated to preserve the semantic references.