### get the directory separator of current OS
```py
import os
print(os.sep)
```
### splice the extension and file path:
```py
fileName, file_type = os.path.splitext('/path/to/file.txt')
```
```py
fileName : /path/to/file
fileType : .txt
```
### Make directory
```py
os.mkdir('name')
```
### Change directory
```py
os.chdir('/dir/')
```
### Rename file
```py
os.rename(old name, new name)
```