## Assignment
multiple assignment:
```py
x, y, z = 1, 2, 3
x = y = z = 10
```
variable lenght assignment:
```py
x, *y, z = [1, 2, 3, 4, 5]
print(x)  # Output: 1
print(y)  # Output: [2, 3, 4]
print(z)  # Output: 5
```
## Dictionary
### Remove item from Dict
```py
dict.del('item')
```
or
```py
dict.pop('item')
```
### Loops in dictionary
by default loops iterate over dictionary keys:
```py
for key in dict:
```
if you want both key and value:
```py
for key, value in dict.items():
```
if you also need index:
```py
for i, (k, v) in enumerate(example_dict.items()):
    print(i, k, v)
```
## Strings
### Check beginning of string
```py
if str.startswith("label")
```
### Split
```py
txt = "apple#banana#cherry#orange"
x = txt.split("#")
print(x)

## ['apple', 'banana', 'cherry', 'orange']
```
### ASCII
convert string to its ascii codes
```py
for character in "1 0.1 0.2 0.3 0.4":
    ascii_values.append(ord(character))
print('\n', ascii_values)
```
## Lists
### Last element
```py
mylist[-1]
```
If there is a single element list, you can get it out with:
```py
mylist = ['name']
[element] = mylist
```
### Dynamically make a list
```py
n=5
p=[1.0/n] * n

print p
```
```py
[0.2, 0.2, 0.2, 0.2, 0.2]
```
### Make a list over a loop:
```py
new_list = [2*element for element in my_list]
```
### pop():
- `index` (optional): The position of the element to remove. If omitted, the last element is removed.
- Returns: The removed element.

1. **Pop the last element (default):**
   ```python
   numbers = [10, 20, 30, 40]
   last = numbers.pop()
   print(last)         # Output: 40
   print(numbers)      # Output: [10, 20, 30]
   ```

2. **Pop a specific element by index:**
   ```python
   numbers = [10, 20, 30, 40]
   second = numbers.pop(1)  # Removes the element at index 1
   print(second)       # Output: 20
   print(numbers)      # Output: [10, 30, 40]
   ```
## Sorting
### Natural (human) sorting
```py
def atoi(text):
    return int(text) if text.isdigit() else text


def natural_keys(text):
    return [atoi(c) for c in re.split(r'(\d+)', text)]

listOfImages.sort(key=natural_keys)
```
## JSON
convert a json string into a real dictionary:
```py
newDict = jsonString.decode("utf-8")
newDict = json.loads(newDict)
```
now you can get values by key names:
```py
newDict['mykey']
```
## Check data type
```py
a = [1, 2, 3, 4]
isinstance(a, list)
   True
isinstance(a[0], list)
   False
isinstance(a[0], int)
   True
b = [[1,2,3], [4, 5, 6], [7, 8, 9]]
isinstance(b[0], list)
   True
```