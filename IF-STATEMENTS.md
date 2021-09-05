### some samples 
```python
cars = ['audi', 'bmw', 'subaru', 'toyota']
for car in cars:
    if car == 'bmw':
        print(car.upper())
    else:
        print(car.title())
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/IF001.png)

Checking for Equality
```python
if car == 'bmw':
```
Ignoring Case When Checking for Equality
```python
if car.lower() == 'audi':
```

Checking for Inequality
```python
if car != 'bmw':
```
Numerical Comparisons
```python
if age == 18:
if age > 18:
if age < 18:
if age >= 18:
if age <= 18:
if age_0 >= 21 and age_1 >= 21:
if age_0 >= 21 or age_1 >= 21:
```

***

### Checking Whether a Value Is in a List
```python
cars = ['audi', 'bmw', 'subaru', 'toyota']
if 'audi' in cars:
    print(f"Yes audi is in {cars}")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/IF002.png)

***
### Checking Whether a Value Is Not in a List
```python
cars = ['audi', 'bmw', 'subaru', 'toyota']
if 'Ford' not in cars:
    print(f"Yes Ford is not in {cars}")
else:
    print(f"No Ford is  in {cars}")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/IF003.png)

***

### The if-elif-else Chain
```python
age = 12
if age < 4:
    print("Your admission cost is $0.")
elif age < 18:
    print("Your admission cost is $25.")
else:
    print("Your admission cost is $40.")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/IF004.png)

***

### Checking for Special Items
```python
requested_toppings = ['mushrooms', 'green peppers', 'extra cheese']
for requested_topping in requested_toppings:
    if requested_topping == 'green peppers':
        print("Sorry, we are out of green peppers right now.")
    else:
        print(f"Adding {requested_topping}.")
print("\nFinished making your pizza!")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/IF005.png)

***
### Checking That a List Is Not Empty
```python
requested_toppings = []
if requested_toppings:
    for requested_topping in requested_toppings:
        print(f"Adding {requested_topping}.")
    print("\nFinished making your pizza!")
else:
    print("Are you sure you want a plain pizza?")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/IF006.png)

***
### Using Multiple Lists
```python
available_toppings = ['mushrooms', 'olives', 'green peppers', 'pepperoni', 'pineapple', 'extra cheese']
requested_toppings = ['mushrooms', 'french fries', 'extra cheese']
for requested_topping in requested_toppings:
    if requested_topping in available_toppings:
        print(f"Adding {requested_topping}.")
    else:
        print(f"Sorry, we don't have {requested_topping}.")
print("\nFinished making your pizza!")

```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/IF007.png)

***
