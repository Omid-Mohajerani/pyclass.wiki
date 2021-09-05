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




