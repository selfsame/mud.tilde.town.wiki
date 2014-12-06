The components that we combine into entities are simple name:data associations declared in the .json. 

The ```components``` module contains certain .py files for adding functions to implement the component behavior, component names are used to discover and call their corresponding functions.

## construct.py

When an entity is initialized, component constructor functions are found and called:

[construct.py](https://github.com/selfsame/mud.tilde.town/blob/master/src/components/construct.py)

The constructor functions take 1 arg (the value of the component) and return the transformed value. (an example is rolling the maxhp for entities)

## actions.py

Actions are a proxy for functions on entities.  The functions in actions.py are a combination of the action name and component name:

[construct.py](https://github.com/selfsame/mud.tilde.town/blob/master/src/components/actions.py)
```python
def look_entity(e, n):
  m = e['name']+" looks at "+n['name']
  send_room(e['located'], m)
```
Action handlers take two args, the acting entity and a target.  An action will find all relevant component handlers, they must compose in tandem to the desired behavior.

## serialize.py

These are called before instances are serialized to .json (if there is non serializable data, convert it here):

[serialize.py](https://github.com/selfsame/mud.tilde.town/blob/master/src/components/serialize.py)

They take 1 arg of component value and return transformed value.