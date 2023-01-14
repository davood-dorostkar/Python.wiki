### get the directory separator of current OS
```
import os
print(os.sep)
```
### splice the extension and file path:
```
fileName, file_type = os.path.splitext('/path/to/file.txt')
```
```
fileName : /path/to/file
fileType : .txt
```
### Make directory
```
os.mkdir('name')
```
### Change directory
```
os.chdir('/dir/')
```
### Rename file
```
os.rename(old name, new name)
```