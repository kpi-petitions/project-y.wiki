# Authentication via REST API

## Retrieving current user details

**GET /api/v1/users/me**

**Good Response:**

```
200 OK
{
  "url": "http://127.0.0.1:8000/api/v1/users/1/",
  "username": "admin",
  "petitions": [
    {
      "url": "http://127.0.0.1:8000/api/v1/petitions/1/",
      "title": "test",
      "text": "test",
      "deadline": "2015-09-01T00:00:00Z",
      "responsible": null,
      "signs_count": 42,
      "status": "V"
    }
  ]
}
```

**Bad Response:**

- `403 Forbidden {"detail": "Authentication credentials were not provided."}`
