A verb represents a function with which an entity interacts with the world.  Verbs are used to call the verb_component functions in components.actions.py.

```game.verbs.verbs``` is a map of regex keys to string verb names, and is used to specify how input strings are routed to verb references. 

Verbs can be called from outside the player input handler with: 

```python
from components import act

act(verb, entity, arg)
```