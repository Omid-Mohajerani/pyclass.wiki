### s4h1 : Calculate volume of a sphere using function with return value 
```python
def sphere_volume(r):
    pi = 3.1415926535897931
    volume = (4.0/3.0)* pi * (r**3)
    return volume

r= 6.0
print(f"Volume of sphere with r = {r} :  {sphere_volume(r)}")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/s4h1.png)
### s4h2 : Calculate area of a sphere using function with return value 
```python
def sphere_area(r):
    pi = 3.1415926535897931
    area = 4.0 * pi * (r**2)
    return area

r= 6.0
print(f"Area of sphere with r = {r} :  {sphere_area(r)}")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/s4h2.png)
### s4h3 : Calculate area or volume of a sphere based on user input
```python
def sphere(userinput,r):
    pi = 3.1415926535897931
    if(userinput.lower() == 'area'):
        area = 4.0 * pi * (r**2)
        return area
    elif(userinput.lower() == 'volume'):
        volume = (4.0/3.0)* pi * (r**3)
        return volume
# Acceptable user values are volume or area
acceptabblevalues = ['volume', 'area']
#Get user input and validate with acceptable values
print("This program will calculate area or volume of sphere based on the user input")
userinput = input("Do you want to calculate Area or Volume ? : ")
if userinput.lower() not in acceptabblevalues:
    print("Acceptable values are Area or Volume")
    exit()
# Get r from user
r = float(input("Pleae enter r value : "))

sphearvariable = sphere(userinput,r)

print(f"{userinput.title()} of sphere with r = {r} :  {sphearvariable}")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/s4h3.png)
### s4h4 : Calculate area and volume of a cone

![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/s4h4_00.png)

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

r = 4
h = 5
print(f" Area   of a cone with r = {r} and h = {h} is :  {cone_area(r,h)}")
print(f" Volume of a cone with r = {r} and h = {h} is :  {cone_volume(r,h)}\n")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/s4h4.png)

***

### s5h1: add 3 lists and print in reversed Decussated 
```python
list1 = [1,2,3]
list2 = [4,5,6]
list3 = [7,8,9]
newlist = list1[:] + list2[:] + list3[:]
print(newlist[::-2])
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/s5h1.png) 
***
### s5h2: add 3 lists and print in reversed Decussated ( in one line of code)
```python
list1 = [1,2,3]
list2 = [4,5,6]
list3 = [7,8,9]
print((list1[:]+list2[:]+list3[:])[::-2])
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/s5h1.png) 

***
### s5h23: Ask a list of fruits from the User and show the number of unique fruits
```python
firstfruit = input("Enter name of a fruit: ")
fruits = []
fruits.append(firstfruit.title())
condition = "True"
while condition == "True":
    nextfruite = input("Enter name of another fruite or enter 'End' to finish: ")
    if nextfruite.title() == "End":
        condition = "False"
        break
    fruits.append(nextfruite.title())
    print(f"All fruits:    {fruits}")
    uniquefruits = set(fruits)
    print(f"Unique fruits: {uniquefruits}")
print(f"You have entered {len(fruits)} fruits that {len(uniquefruits)} are unique")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/s5h3.png)

***

