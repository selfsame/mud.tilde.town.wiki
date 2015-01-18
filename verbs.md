Verbs represent player commands.

You can register a verb like this:
```python
# register takes a name, regex, and optional map of special verb forms
bind.verb("sleep", "sleep|doze|z", {"past":"slept", "progressive":"sleeping"})
bind.verb_pattern("sleep", "on|in|under{1}","{1}")
```

```core.verbs.determine(string)``` will attempt to match the player input to a verb, then a verb_pattern.  
A list of 'tokens' will be returned.  The ```standard.player.input``` module makes use of this to contruct a scope list of entities and resolve tokens.

```standard.player.input``` will call a function of the same name as the verb, with arguments of the player and the resolved objects.  This is a rather important concept of the standard game libraries, and it's worth taking a look at [game/standard/player/input.py](https://github.com/selfsame/mud.tilde.town/blob/master/mud/game/standard/player/input.py) and [game/standard/scope.py](https://github.com/selfsame/mud.tilde.town/blob/master/mud/game/standard/scope.py)

example of a rule for the 'sleep' verb
```python
@given("player", "supporter")
def sleep(a, b):
  report("[Subject] go[es] to sleep on [object].")
```

## verb token structures

The tokens indicate the arg index of the noun.

The token form ```{2:text}``` will capture part of the input as a string instead of resolving an entity.
