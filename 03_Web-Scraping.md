## Use selenium
```py
pip install selenium
```
## Install geckodriver
download latest version from [Link](https://github.com/mozilla/geckodriver/releases)

Windows: put the file somewhere in the PATH, like `C:\Users\user\AppData\Local\Programs\Python\Python38\Scripts`

Linux: put it in `/usr/local/bin`

## Import
```py
from selenium import webdriver
from selenium.webdriver.common.by import By
```
## Open and Close
```py
browser = webdriver.Firefox()
```
```py
browser.close()
```
## Wait
wait for DOM objects to become available. once set, remembers your choice:
```py
browser.implicitly_wait(5)
```
python system wait:
```py
sleep(5)
```
or
```py
import time
time.sleep(10)
```
## Select elements in DOM
```py
element = browser.find_element(By.CLASS_NAME, "element_class")
```
```py
element = browser.find_element(By.ID, "element_id")
```
```py
element = browser.find_element(By.NAME, "element_name")
```
```py
element = browser.find_element(By.LINK_TEXT, "element_link_text")
```
```py
element = browser.find_element(By.PARTIAL_LINK_TEXT, "element_partial_link_text")
```
```py
element = browser.find_element(By.TAG_NAME, "element_tag_name")
```
```py
element = browser.find_element(By.CSS_SELECTOR, "element_css_selector")
```
```py
element = browser.find_element(By.XPATH, "element_xpath")
```
## Select with Xpath
[more info](https://www.browserstack.com/guide/xpath-in-selenium)

absolute path:
```py
html/body/form/input[3]
```
relative path:
```py
//form/input[3]
```
especific select:
```py
//form[@id='loginForm']/input[3]
```
```py
//input[@name='name'][@value='Last Name']
```
using logical:
```py
//input[@id='name' or @name='name']
```
```py
//input[@id='name' and @name='name']
```
select with text:
```py
//a[text()='Click Me']
```
```py
//*[text()='Click Me']
```
## Type in a box
```py
box.send_keys(text)
```
## Hit a button
```py
btn.click()
```
## Hit Enter key
```py
from selenium.webdriver.common.keys import Keys
searchBox.send_keys(Keys.ENTER)
```
