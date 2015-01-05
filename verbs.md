Verbs represent player commands.

You can register a verb like this:
```python
# register takes a name, regex, and map of special verb forms
verbs.register("sleep", "sleep|doze|snooze|zz", {"past":"slept", "present": "sleeps", "progressive":"sleeping"})
```

Player commands that match a verb regex will call the verb name as an action.

```python
@after
@given(player, supporter)
def sleep(a, b):
  say("You go to sleep on", act("indefinate_name", b))
```

Verb actions need a subject argument (usually the player unless called programmatically), objects are determined by parsing the rest of the input and searching the scope.

Scope for verbs can be determined using the ```"check_scope_while"``` action.

```python
@action
@given(player, equals("sleep"))
def check_scope_while(e, a):
  act("check_scope", e, location(e))
```

```predicates.verb``` will return true for names of registered verbs.