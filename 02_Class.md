## Simple class
```py
class Entity:
    def __init__(self):
       # the constructor

    def function(self, input):
        # operations
```
using the class:
```py
foo = Entity() # runs the constructor
foo.func(in)
```
## Use class in other file
first make a `__init__.py` file besides the class file, wherever it is.

if the file is near the main file:
```py
from .file import className
```
if the file is in a subfolder:
```py
from .utils.file import className
```
