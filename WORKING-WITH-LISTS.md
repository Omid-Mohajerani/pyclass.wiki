### Looping Through an Entire List

```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']

for friend in friends:
    print(friend)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List015.png)

```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']

for friend in friends:
    print(f"{friend.title()} is my friend")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List016.png)


***

### Making Numerical Lists

Using the range() Function

```python
for value in range(1, 5):
    print(value)
```
### Using range() to Make a List of Numbers
```python
numbers = list(range(1, 6))
print(numbers)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List017.png)

If you pass the third argument to range(), Python uses that value as a step size when generating numbers.

```python
even_numbers = list(range(2, 11, 2))
print(even_numbers)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List018.png)

***
### Min, Max, Sum
```python
digits = [1, 2, 3, 4, 5, 6, 7, 8, 9, 0]
print(f"Min : {min(digits)}")
print(f"Max : {max(digits)}")
print(f"Sum : {sum(digits)}")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List019.png) 

***
### Slicing a List
```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']

print(friends[0:3])
print(friends[3:])
print(friends[:3])
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List020.png)

***
### Looping Through a Slice

```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']
for friend in friends[0:2]:
    print(f"{friend.title()}")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List021.png)

***
### Copying a List
To copy a list, you can make a slice that includes the entire original list by omitting the first index and the second index ([:])
```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']
your_friends = friends[:]
print(f"Your friends List : {your_friends}")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List022.png)

### IMPORTANT NOTE: 
If we copy with list slice it is creating a new list. To prove that we actually have two separate lists, we’ll add a new friend to each list and print the output.

```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']
your_friends = friends[:]

friends.append("Amir")
your_friends.append("Hamid")


print(f"friends friends List : {friends}")
print(f"Your friends List : {your_friends}")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List023.png)

If we had simply set friend_foods equal to my_foods, we would not produce two separate lists.

```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']
your_friends = friends

friends.append("Amir")

print(f"friends friends List : {friends}")
print(f"Your friends List : {your_friends}")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List024.png)

This syntax actually tells Python to associate the new variable your_friends with the list that is already associated with friends, so now both variables point to the same list.

***
### Tuples
Sometimes you’ll want to create a list of items that cannot change. Tuples allow you to do just that. Python refers to values that cannot change as immutable, and an immutable list is called a tuple.
A tuple looks just like a list except you use parentheses instead of square brackets.
```python
friends = ('omid', 'mahboob', 'amin', 'ehsan', 'alborz')
print(f"friends Tuple : {friends}")
```
Let’s see what happens if we try to change one of the items in the tuple dimensions:

```python
friends = ('omid', 'mahboob', 'amin', 'ehsan', 'alborz')
friends[0] = 'Amir'
```
TypeError: 'tuple' object does not support item assignment

![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List025.png)

***
### Looping Through All Values in a Tuple
Just like loop in the list
```python
friends = ('omid', 'mahboob', 'amin', 'ehsan', 'alborz')

for friend in friends:
    print(f"My friend in tuple : {friend}")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List026.png)

***
### Writing over a Tuple

Although you can’t modify a tuple, you can assign a new value to a variable that represents a tuple. Actually we are overriding a tuple. 

```python
friends = ('omid', 'mahboob', 'amin', 'ehsan', 'alborz')
friends = ('Amir', 'mahboob', 'amin', 'ehsan', 'alborz')

for friend in friends:
    print(f"My friend in tuple : {friend}")
```


