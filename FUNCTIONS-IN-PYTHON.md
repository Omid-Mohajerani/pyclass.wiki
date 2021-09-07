### Defining a Function

```python
def greet_user():
    """Display a simple greeting."""
    print("Hello!") 

greet_user()
```

***

### Passing Information to a Function
```python
def greet_user(username):
    """Display a simple greeting."""
    print(f"Hello, {username.title()}!")

greet_user('Omid')
```

***

### Passing Arguments

Positional Arguments:

```python
def describe_pet(animal_type, pet_name): 
    """Display information about a pet."""
    print(f"\nI have a {animal_type}.")
    print(f"My {animal_type}'s name is {pet_name.title()}.")

describe_pet('Cat', 'Pishi')
```
![](https://github.com/Omid-Mohajerani/pyclass/blob/main/imgs/Functions_001.png)

Keyword Arguments:
```python
def describe_pet(animal_type,pet_name):
    """ Display information about a pet """
    print(f"\nI have a {animal_type}.")
    print(f"My {animal_type}'s name is {pet_name.title()}'")


""" Here we can the functions  with arguments """
describe_pet(animal_type="cat",pet_name="pishi")
print("\n Result if we change the sequence of the keyword arguments")
describe_pet(pet_name="pishi",animal_type="cat")
```
![Keyword Arguments in Python functions](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/Function_002.png)

***

### Default Values 

```python
def describe_pet(pet_name,animal_type = 'cat'):
    """ Display information about a pet """
    print(f"\nI have a {animal_type}.")
    print(f"My {animal_type}'s name is {pet_name.title()}'")

describe_pet('pishi')
```
![](https://github.com/Omid-Mohajerani/pyclass/blob/main/imgs/Functions_001.png)

***
### Return Values

Returning a simple value
```python
def get_formatted_name(first_name,last_name):
    """ Return a full name, neatly formatted. """
    full_name = f"{first_name} {last_name}"
    return full_name.title()

myname = get_formatted_name('omid','mohajerani')
print(myname)
```
Making an Argument Optional (using default value)
```python
def get_formatted_name(first_name, last_name, middle_name=''):
     """Return a full name, neatly formatted."""
     if middle_name:
         full_name = f"{first_name} {middle_name} {last_name}"
     else:
         full_name = f"{first_name} {last_name}"
     return full_name.title()


myname = get_formatted_name('omid', 'mohajerani')
print(myname)
myfullname = get_formatted_name('omid', 'mohajerani', 'reza')
print(myfullname)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/Functions_003.png)

***
### Type hints

While type hints can help structure your projects better, they are just that — hints — and by default do not affect the runtime.
```python
def add_numbers(num1: int, num2: int) -> int:
    return num1 + num2
print(add_numbers(3, 5))
```

***

### Pass
In Python programming, the pass statement is a null statement. The difference between a comment and a pass statement in Python is that while the interpreter ignores a comment entirely, the pass is not ignored.

However, nothing happens when the pass is executed. It results in no operation (NOP).
```python
def testfunction():
    pass

testfunction()
```
***
### Storing Your Functions in Modules
Step1: save your function in file.py. 

for example cone.py
```python 
import math

def cone_area(r,h):
    pi = 3.1415926535897931
    area = pi * r * (r + math.sqrt(h**2 + r**2))
    return area


def cone_volume(r,h):
    pi = 3.1415926535897931
    volume = pi * r ** 2 * ( h / 3 )
    return volume
```

Step2: import your code and use the function. To call a function from an imported module, enter the name of the module you imported, cone, followed by the name of the function, cone_area(), separated by a dot.

```python
import cone

r = 4
h = 5
print(f" Area   of a cone with r = {r} and h = {h} is :  {cone.cone_area(r,h)}")
print(f" Volume of a cone with r = {r} and h = {h} is :  {cone.cone_volume(r,h)}\n")

```

***

### Importing Specific Functions
You can also import a specific function from a module. Here’s the general syntax for this approach:

from module_name import function_name

```python
from cone import cone_area,cone_volume

r = 4
h = 5
print(f" Area   of a cone with r = {r} and h = {h} is :  {cone_area(r,h)}")
print(f" Volume of a cone with r = {r} and h = {h} is :  {cone_volume(r,h)}\n")

```
*** 
### Using as to Give a Function an Alias

If the name of a function you’re importing might conflict with an exist- ing name in your program or if the function name is long, you can use a short, unique alias—an alternate name similar to a nickname for the function. 

```python
from cone import cone_area as cr

r = 4
h = 5
print(f" Area   of a cone with r = {r} and h = {h} is :  {cr(r,h)}")

```
***
### Using as to Give a Module an Alias
```python
import cone as c

r = 4
h = 5
print(f" Area   of a cone with r = {r} and h = {h} is :  {c.cone_area(r,h)}")
print(f" Volume of a cone with r = {r} and h = {h} is :  {c.cone_volume(r,h)}\n")

```
***
### Importing All Functions in a Module

The asterisk in the import statement tells Python to copy every func- tion from the module pizza into this program file. Because every function is imported, you can call each function by name without using the dot notation. However, it’s best not to use this approach when you’re working with larger modules that you didn’t write: if the module has a function name that matches an existing name in your project, you can get some unexpected results

```python
from cone import *

r = 4
h = 5
print(f" Area   of a cone with r = {r} and h = {h} is :  {cone_area(r,h)}")
print(f" Volume of a cone with r = {r} and h = {h} is :  {cone_volume(r,h)}\n")

```

