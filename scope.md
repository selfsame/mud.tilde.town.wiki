## scope, as game specific locality 

Inform7 has a defined scope behind every action.  The subject(first arg) is implicit, and things like the room and it's contents are also available to modify action dispatch or action evaluation.

For now, we're not putting any 'shadow scope' behind the action calls.  Scope should be determined as needed, using provided arguments (extra arguments are easily used to flavor things like the current action name, location, etc.).

Separate actions can also be invoked with a scope collection as an argument.

Scope itself is currently the result of recursive action cascades. Usually they are used to get lists to search when matching player input nouns, but handle other scoping (think determining what items to list when describing a collection)

```python
@action
@given(player, equals("walk"))
def check_scope_while(e, a):
  return the(location(e),"exits").keys()

@action
@given(player, equals("drop"))
def check_scope_while(e, a):
  return act("check_inventory_scope", e) 

@action
@given(player)
def check_scope(a):
  inv = act("check_inventory_scope", a) 
  loc = location(a)
  res = act("check_scope", a, loc)
  return inv + res
```



























