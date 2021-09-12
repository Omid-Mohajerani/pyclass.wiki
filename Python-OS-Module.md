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
We want to list all files and folders in /tmp/sample
 
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/os_005.png)
```python
import os
for dirpath,dirnames,filenames in os.walk('/tmp/sample'):
    print(f"Directorie in path {dirpath} are {dirnames}")
print("\n")
for dirpath,dirnames,filenames in os.walk('/tmp/sample'):
    print(f"files in path {dirpath} are {filenames}")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/os_006.png)
example2: 
```python
import os
for dirpath,dirnames,filenames in os.walk('/tmp/sample'):
    for file in filenames:
        print(f" files in {dirpath} : {file} ")
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/os_007.png)

***

### os.path.join() 

This method joins various path components with exactly one directory separator (“/”) following each non-empty part except for the last path component. 

```python
import os
base_path = "/tmp/sample"
print(base_path)
new_path = os.path.join(base_path,"books")
print(new_path)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/os_008.png)
***
### os.path.isfile()
This method checks whether the specified path corresponds to an existing file or not. 
```python
import os
print(os.path.isfile("/tmp/sample/doc.pdf"))
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/os_009.png)
***
### os.system()
Execute Shell Commands with os.system(). In this example we created a file - echo a text in the file and then we read and printed the content.
```python
import os
os.system('touch /tmp/sample/1.txt')
os.system('echo "This is a sample text" > /tmp/sample/1.txt')
with open("/tmp/sample/1.txt") as f:
    contents = f.read()
    print(contents)
```
![](https://raw.githubusercontent.com/Omid-Mohajerani/pyclass/main/imgs/os_010.png)
