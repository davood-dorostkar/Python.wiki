### The test file
Firstly, let’s say the main application code is in a file called `user.py`. We will write our unit tests in a file called `test_user.py`.
### The structure
1. import the `unittest` module
2. create a test class that inherits `unittest.TestCase`. We will call it TestUser.
3. add one method for each test.
4. add an entry point to execute the tests from the command line using `unittest.main`.
```py
import unittest

class TestUser(unittest.TestCase):

    def test_user_true(self):
        pass

    def test_user_equal(self):
        pass

if __name__ == '__main__':
    unittest.main()
```
### Import from parent directory
If you need to import the main file from the parent directory:
```py
import os, sys
sys.path.append(os.path.dirname(os.path.dirname(os.path.abspath(__file__))))
import db # (= import ../db.py)
```
### Testing arguments
```py
assertEqual
assertTrue
```
like:
```py
def test_user_true(self):
    self.assertTrue(True)
```
```py
def test_user_equal(self):
    self.assertEqual(1, 1)
```
### Run the test
```py
python test_user.py
```
### Show real vs expected value
```py
self.longMessage = True
self.assertEqual(expected_age, actual_age)
```
[reference](https://codefather.tech/blog/write-unit-test-python/)