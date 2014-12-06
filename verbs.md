A verb represents a function with which an entity interacts with the world.  ```verbs.verbs``` is a map of regex keys to string verb names, and is used to fine tune routing of input strings to verb calls.

Verbs can be called from outside the player input handler with: 

```python
from components import act

act(verb, entity, arg)
```