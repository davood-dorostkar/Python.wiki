### Required libs:
```
import glob
from sys import platform
```
### Get a list of files:
```
files = glob.glob("files/*", recursive=True)
```
### Open file in read-and-write mode:
```
for file in files:
    fp = open(file, "r+")
```
### Make a list out of file lines:
```
    lines = fp.readlines()
```
### Get from `begining` to the `7th to end`:
```
    first = lines[:-7]
```
### Get `7th to end` to `2nd to end`:
```
    last = lines[-7:-2]
```
### Get `2nd to end` element:
```
    url = lines[-2]
```
### Overwrite the file with custom text:
```
    fp.writelines(first)
    fp.writelines("cv_start-"+url[:-1]+"-cv_stop\n")
    fp.writelines("detail_start--detail_stop\n")
    fp.writelines(last)
    fp.writelines("\n")
```
### Close the file:
```
    fp.close
```
### Read JSON file
read file and select data by its `key`:
```
import json

with open("followers.json", "r") as read_file:
    data = json.load(read_file)
    data = data['relationships_followers']
    strlist =[]
    for item in data:
        strlist.append(item['string_list_data'])
```
### Write JSON file
```
with open("targets.json", "w") as data_file:
    json.dump(ExistingJsonObject, data_file, indent=1)
```