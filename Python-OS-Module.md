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
