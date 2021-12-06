### Delete super user
```
python manage.py shell
from django.contrib.auth.models import User
User.objects.get(username="joebloggs", is_superuser=True).delete()
```
### Create mySQL database compatible with UTF-8
```
CREATE DATABASE <dbname> CHARACTER SET utf8;
```
