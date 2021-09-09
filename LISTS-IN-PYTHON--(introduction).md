A list is a collection of items in a particular order.

In Python, square brackets ([]) indicate a list and individual elements in the list are separated by commas. 
```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']

print(friends)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List001.png)
***

### Accessing Elements in a List
Python considers the first item in a list to be at position 0, not position 1.
```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']

print(friends[0])
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List002.png)

By asking for the item at index -1, Python always returns the last item in the list
```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']

print(f"friend[-1] : {friends[-1]}")
print(f"friend[-2] : {friends[-2]}")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List003.png)

***
### Adding Elements to a List

Appending Elements to the End of a List
```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']

friends.append('amir')
print(friends)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List004.png)

The append() method makes it easy to build lists dynamically. For example, you can start with an empty list and then add items to the list using a series of append() calls.

```python
friends = []

friends.append('omid')
friends.append('mahboob')
friends.append('amin')
friends.append('ehsan')

print(friends)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List005.png)

***

### Inserting Elements into a List

```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']
friends[0] = 'Amir'
print(friends)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List006.png)
```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']
friends.insert(2,'abbas')
print(friends)
```

***

### Removing Elements from a List
```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']
del friends[0]
print(friends)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List007.png)

***

### Removing an Item Using the pop() Method
If we want to use the value of an item after you remove it from a list we will use pop()
```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']

myfriend = friends.pop()

print(f"myfriend variable : {myfriend}")
print(f"myfriend list : {friends}")

```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List008.png)

***

### Popping Items from any Position in a List
```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']

myfriend = friends.pop(2)

print(f"myfriend variable : {myfriend}")
print(f"myfriend list : {friends}")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List009.png)

***
### Removing an Item by Value
```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']

friends.remove('omid')
print(friends)
```

![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List010.png)

***

### Sorting a List Permanently with the sort() Method
```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']
friends.sort()
print(friends)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List011.png)

You can also sort this list in reverse alphabetical order by passing the argument reverse=True to the sort() method.

```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']
friends.sort(reverse=True)
print(friends)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List012.png)
***
### Sorting a List Temporarily with the sorted() Function

To maintain the original order of a list but present it in sorted order, you can use the sorted() function.

```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']
friends.sort(reverse=True)
print("Here is the original list:")
print(friends)
print("\nHere is the sorted list:")
print(sorted(friends))
print("\nHere is the original list again:")
print(friends)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List013.png)
***
### Finding the Length of a List
```python
friends = ['omid', 'mahboob', 'amin', 'ehsan', 'alborz']
print(len(friends))
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/List014.png)

***




