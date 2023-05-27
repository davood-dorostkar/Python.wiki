### Get current datetime obj:
```py
import datetime

DateTime = datetime.datetime(2004, 10, 22, 14, 34, 54, tzinfo = tehran, locale = 'fa_IR')
```
### Get current datetime in Jalali:
```py
import jdatetime

jdatetime.datetime.now()
```
### Get datetime in specific string format:
```py
jdatetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
```
### Convert naive datetime to location-aware:
```py
from pytz import timezone
TIME_ZONE = "Asia/Tehran"
date = jdatetime.datetime.now()

def Naive2TehranTime(date):
    tehran = timezone(TIME_ZONE)
    awaretz = tehran.localize(date, is_dst=True)
    return awaretz
```
[reference](https://pypi.org/project/pytz/)