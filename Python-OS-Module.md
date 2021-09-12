### os.uname()
Gives the system-dependent version information
```python
import os
uname = os.uname()
print(uname)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/os_001.png)
***
### os.getcwd() 
This method returns the location of the current working directory (CWD).
```python
import os
print(os.getcwd())
```
*** 
### os.listdir()
```python
import os
print(os.listdir())
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/os_002.png)
***
### os.chdir() 
It changes CWD to the specified path.
```python
import os
print(os.getcwd())
os.chdir("/Users/omidmohajerani")
print(os.getcwd())
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/os_003.png)
***
### os.mkdir() 
This method creates a new directory according to the specified path. In case the specified directory already exists a FileExistsError is raised.
```python
import os
print("First we create a test folder ")
os.mkdir('test')
print("The first mkdir is running successfully ")
print("If we run it again will raise an error ")
os.mkdir('test')
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/os_004.png)

### os.makedirs()

This method creates a directory recursively. It means that while creating a leaf directory if any of the intermediate level directories specified in the path is missing then the method creates them all.
***
### os.walk()
This method generates the filenames in a directory tree by walking the tree in either a top-down or bottom-up manner
