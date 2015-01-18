## kind component
```json
{"kind":["tool|tools", "wrench|wrenches"]}
```
Signifies singular|plural taxonomy membership as needed. Merged with ancestral ```kind```.

```kind``` is used by [game/standard/player/input.py](https://github.com/selfsame/mud.tilde.town/blob/master/mud/game/standard/player/input.py) as an alternative to the ```regex, printed_name, name, id``` strings used for object resolution.  If a plural kind is found, a list of valid objects should be provided.
