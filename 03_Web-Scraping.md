## Use selenium
```
pip install selenium
```
## Install geckodriver
download latest version from [Link](https://github.com/mozilla/geckodriver/releases)

Windows: put the file somewhere in the PATH, like `C:\Users\user\AppData\Local\Programs\Python\Python38\Scripts`

Linux: put it in `/usr/local/bin`

## Import
```
from selenium import webdriver
from selenium.webdriver.common.by import By
```
## Open and Close
```
browser = webdriver.Firefox()
```
```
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
## Select elements in DOM
```
element = browser.find_element(By.CLASS_NAME, "element_class")
```
```
element = browser.find_element(By.ID, "element_id")
```
```
element = browser.find_element(By.NAME, "element_name")
```
```
element = browser.find_element(By.LINK_TEXT, "element_link_text")
```
```
element = browser.find_element(By.PARTIAL_LINK_TEXT, "element_partial_link_text")
```
```
element = browser.find_element(By.TAG_NAME, "element_tag_name")
```
```
element = browser.find_element(By.CSS_SELECTOR, "element_css_selector")
```
```
element = browser.find_element(By.XPATH, "element_xpath")
```
## Select with Xpath
[more info](https://www.browserstack.com/guide/xpath-in-selenium)

absolute path:
```
html/body/form/input[3]
```
relative path:
```
//form/input[3]
```
especific select:
```
//form[@id='loginForm']/input[3]
```
```
//input[@name='name'][@value='Last Name']
```
using logical:
```
//input[@id='name' or @name='name']
```
```
//input[@id='name' and @name='name']
```
select with text:
```
//a[text()='Click Me']
```
```
//*[text()='Click Me']
```
## Type in a box
```
box.send_keys(text)
```
## Hit a button
```
btn.click()
```
## Hit Enter key
```
from selenium.webdriver.common.keys import Keys
searchBox.send_keys(Keys.ENTER)
```
