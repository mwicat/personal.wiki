## Create user

```python
from django.contrib.auth.models import User
user = User.objects.create_user(username='johndoe', email="",  password="yourpw")
user.groups.add(name='groupname')
user.get_all_permissions()
```