```python
from api_client_core import BaseAPI, endpoint
from api_client_core.types import RestResponse

from .models import User


class UsersAPI(BaseAPI):
    @endpoint.get("/users/{username}")
    def get_user(self, username: str) -> RestResponse[User]:
        ...
```

```pycon
>>> client = MyAPIClient()
>>> r = client.users.get_user("yugokato")
>>> assert r.status_code == 200
>>> r.response
User(
    username='yugokato',
    role='Senior Python SDET',
    location='Portland, OR',
    specialties=[
        'Python',
        'Test Automation',
        'Framework Development',
        'Tools & Infrastructure',
        'CI/CD'
    ],
    status='Automating everything'
)
```
