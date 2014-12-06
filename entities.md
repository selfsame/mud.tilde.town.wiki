```data.py``` is the namespace for different data collections.

When the server starts, it loads all the .json in ```src/edit```, converts them to dicts, and adds them to ```data.datatypes``` with their ```id``` as a key.

entity instances can be created with:
```python
import components as c

mouse = c.instance("mouse")
```
This carries out the extention and other component initializtion transformations.

An instance used in the game world should be registered, which adds a {uuid:instance} entry in data.instances
```python
c.register(mouse)
```
