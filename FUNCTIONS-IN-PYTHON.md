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



