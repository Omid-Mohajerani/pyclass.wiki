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

***

### Using get() to Access Values
Using keys in square brackets to retrieve the value you’re interested in from a dictionary might cause one potential problem: if the key you ask for doesn’t exist, you’ll get an error
```python
cars = {'omid':'ford','mahboob':'minicooper'}
print(cars['amir'])
```
Output: KeyError: 'amir'

You can use the get() method to set a default value that will be returned if the requested key doesn’t exist. The get() method requires a key as a first argument. As a second optional argument, you can pass the value to be returned if the key doesn’t exist:

```python
cars = {'omid':'ford','mahboob':'minicooper'}
amircar = cars.get('amir','No car is assigned to amir')

print(amircar)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/DIC006.png)

***
### Looping Through All Key-Value Pairs
```python
user_0 = {
              'username': 'myusername',
              'first': 'Omid',
              'last': 'Mohjerani',
              }
for key,value in user_0.items():
    print(f"Key   : {key} ")
    print(f"Value : {value}\n ")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/DIC007.png)

```python 
favorite_languages = {
       'omid': 'python',
       'hamid': 'c',
       'alborz': 'ruby',
       'amir': 'python',
       }
for name, language in favorite_languages.items():
    print(f"{name.title()}'s favorite language is {language.title()}.")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/DIC008.png)

***
### Looping Through All the Keys in a Dictionary

The keys() method is useful when you don’t need to work with all of the values in a dictionary.

```python
favorite_languages = {
       'omid': 'python',
       'hamid': 'c',
       'alborz': 'ruby',
       'amir': 'python',
       }
for name in favorite_languages.keys(): 
    print(name.title())
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/DIC009.png)

Looping through the keys is actually the default behavior when looping through a dictionary, so this code would have exactly the same output if you wrote . . .

```python
for name in favorite_languages: 

for name in favorite_languages.keys(): 
```
```python
favorite_languages = {
       'omid': 'python',
       'hamid': 'c',
       'alborz': 'ruby',
       'amir': 'python',
       }

friends = ['alborz','amir']

for name in favorite_languages.keys():
    if name in friends:
        language = favorite_languages[name]
        print(f"My friend {name.title()} likes {language}")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/DIC010.png)

***

### Looping Through a Dictionary’s Keys in a Particular Order