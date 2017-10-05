## Sphinx
To use Sphinx autodoc, in the root directory run these commands

```sphinx-apidoc -o . corn_app```

```make html```

If you see a console output similar to ```File ./corn_app.rst already exists, skipping.``` after updating the corn_app package and running the sphinx-apidoc command, the corn_app.rst file will have to be deleted so newer documentation can be created.

## Variables
Variables will be named in snake_case with no capital letters.

Add a comment above variables if your intentions are not obvious.

Constants should be in snake_case with all capital letters
```python
number_of_people = 5

# Holds a handle(index) to a person in an array
person_handle = None

MAX_NUMBER_OF_PEOPLE = 10
```

## Classes
Classes will be named in Upper Camel Case
```python
class ExampleClass(object):
"""Description of class on one line

Further explanation if needed

Also add __init__ function explanation in the class doctoring also

Args:
   arg1(str): describe what arg1 represents.
   arg2(float): describe what arg1 represents.

Attributes:
   arg1(str): describe what arg1 represents.
   arg2(float): describe what arg2 represents.

"""
   def __init__(arg1, arg2):
      self.arg1 = arg1
      self.arg2 = arg2

```


## Functions
Functions will be named in snake_case with no capital letters
```python
def example_function_docstring(arg1, arg2):
"""Give an one line description of the function.

Provide further description of the function if needed.

Args:
   arg1(int): describe what arg1 represents.
   arg2(str): describe what arg2 represents.

Returns:
   bool: True if arg1 is equal to arg2, False otherwise

"""
   return arg1 == arg2
```