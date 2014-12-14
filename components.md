# actions module
[actions](https://github.com/selfsame/mud.tilde.town/blob/master/src/actions)

Actions are named functions that dispatch on lifecycle, arity, and argument predicate function evaluation.

```python
@before
@given(human, animal)
def interact(a, b):
    print name(a), "pets the", name(b)
```

The lifecycle decorators are: 
```python
@check #return False if the action has failed for this specification and is to be aborted
@before 
@action #the three cycles, only one of each will be evaluated, but all three can co-exist
@after
```

## Calling actions
```actions.core``` provides the action calling functions:

```python
act("actionname", *args)
#routes the action, returning the @action result if any

_act("actionname", *args)
#routes the action, returning the a map with "before", "action", "after" keys with return values if they were dispatched
```

### Predicates
[predicates.py](https://github.com/selfsame/mud.tilde.town/blob/master/src/predicates.py)
action the @given declaration for functions to filter valid sets of arguments.  Basic predicates simply test for the presence of a component.  predicates.py has a few composing functions ('a', 'non') which may be of interest.

```python
@action
@given(a("wandering", idle, entity), number)
def update(a, delta):
  loc = location(a)
  dests = connected_rooms(loc)
  dest = random.choice(dests)
  if act("walk", a, dest):
    a['acting']['ap'] = 20 + random.randint(1, 5)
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
