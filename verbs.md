Verbs represent player commands.

You can register a verb like this:
```python
# register takes a name, regex, and optional map of special verb forms
verbs.register("sleep", "sleep|doze|z", {"past":"slept", "progressive":"sleeping"})
```

Player commands that match a verb regex will call the verb name as an action.

```python
@after
@given(player, supporter)
def sleep(a, b):
  say("You go to sleep on", act("indefinate_name", b))
```

## input sentence structures

verbs can have associated sentence structure patterns in the form of a regex string with handlebar templates to designate the object text to be resolved.

You can register a structure for an existing verb like so:

```python
#args are verb name and 1-n patterns
verbs.register_structure("shoot", "{1}with|using{2}","{2}at{1}", "{1}")
```
The tokens indicate the arg index of the noun.

The token form ```{2:text}``` will capture part of the input as a string instead of resolving an entity.

The first argument for verb actions is the subject (usually the player unless called programmatically).

## setting the scope for noun comprehension

Once player input has been tokenized, the noun strings are matched against a list of entities called 'scope'.
(In the demo project, scope is usually a list of things in the same room.) 

Scope determination can be determined using the ```scope_while``` actions, which should return lists.

```python
@action
@given(player, equals("sleep"))
def scope_while(e, a):
  return contents_of(location(e))
```

You can also get scope for specific arguments with actions named ```scope_0_while``` (the middle number is the argument index you are determining scope for).

```python
@action
@given(player, equals("drop"))
def scope_1_while(e, a):
  return act("check_inventory_scope", e) 
```

### verb?

```predicates.verb``` will return true for names of registered verbs.