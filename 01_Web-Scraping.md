## Use selenium
```
pip install selenium
```
## Install geckodriver
download latest version [Link](https://github.com/mozilla/geckodriver/releases)

Windows: put the file somewhere in the PATH, like 'C:\Users\user\AppData\Local\Programs\Python\Python38\Scripts'

Linux: put it in '/usr/local/bin'

## Import
```
from selenium import webdriver
from selenium.webdriver.common.by import By
```
## Open and Close
```
browser = webdriver.Firefox()
browser.close()
```
## Wait
wait for DOM objects to become available. once set, remembers your choice:
```
browser.implicitly_wait(5)
```
python system wait:
```
sleep(5)
```
or
```
import time
time.sleep(10)
```