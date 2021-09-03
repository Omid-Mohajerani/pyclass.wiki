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



