A dictionary in Python is a collection of key-value pairs. Each key is connected to a value, and you can use a key to access the value associated with that key.

### Accessing Values in a Dictionary
```python
cars = {'omid':'ford','mahboob':'minicooper'}
omids_car = cars['omid']
print(omids_car.upper())
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/DIC001.png)
***
### Adding New Key-Value Pairs
```python
cars = {'omid':'ford','mahboob':'minicooper'}
cars['alborz'] = 'bmw'
print(cars)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/DIC002.png)
***
### Starting with an Empty Dictionary
To start filling an empty dictionary, define a dictionary with an empty set of braces and then add each key­value pair on its own line.
```python
cars = {}
cars['omid'] = 'ford'
cars['mahboob'] = 'minicooper'
print(cars)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/DIC003.png)
***
### Modifying Values in a Dictionary
```python
cars = {'omid':'ford','mahboob':'minicooper'}
cars['omid'] = 'bmw'
print(cars)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/DIC004.png)

***
### Removing Key-Value Pairs
```python
cars = {'omid':'ford','mahboob':'minicooper'}
del (cars['omid'])
print(cars)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/DIC005.png)
