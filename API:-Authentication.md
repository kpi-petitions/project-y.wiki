# Authentication via REST API

  - Plain registration/authorization by email, username and password
  - Social networks registration/authorization

## Plain Registration

**POST /rest-auth/registration/**
```
{
   "username":"d_vader",
   "password1":"killall",
   "password2":"killall",
   "email":"dvader@example.com"
}
```

**Good Response:**

```
201 Created
Set-Cookie:  sessionid=8mngxmlfwi69mxkl9v91zy1vq9amcit0; expires=Tue, 27-Oct-2015 14:30:07 GMT; HttpOnly; Max-Age=1209600; Path=/
Set-Cookie:  csrftoken=hfzNszz0jv0WhfDp9ueypDLaosSp8GAb; expires=Tue, 11-Oct-2016 14:49:05 GMT; Max-Age=31449600; Path=/
{"key":"b61e5857dfffdb9124d25ca83aa43bbdbcac3779"}
```
Also it sets session cookie, so normally returned key will not be used. After registration user is logged in.

**Bad Response:**

- `400 Bad Request {"email":["A user is already registered with this e-mail address."]}`

- `400 Bad Request {"email":["This field is required."],"password1":["Password must be a minimum of 6 characters."]}`

## Plain Login

**POST /rest-auth/login/**
```
{
   "username":"d_vader",
   "password":"killall",
}
```

**Good Response:**

```
200 OK
Set-Cookie:  sessionid=8mngxmlfwi69mxkl9v91zy1vq9amcit0; expires=Tue, 27-Oct-2015 14:30:07 GMT; HttpOnly; Max-Age=1209600; Path=/
Set-Cookie:  csrftoken=hfzNszz0jv0WhfDp9ueypDLaosSp8GAb; expires=Tue, 11-Oct-2016 14:49:05 GMT; Max-Age=31449600; Path=/
{"key":"b61e5857dfffdb9124d25ca83aa43bbdbcac3779"}
```
Also it sets session cookie, so normally returned key will not be used.

**Bad Response:**

- `400 Bad Request {"non_field_errors":["Unable to log in with provided credentials."]}`


## Change password for plain user

**POST /rest-auth/password/change/**

Headers (it's importrant!):
```
Cookie: sessionid=g2z4ahsvxzz200xha5t8lwgdd7xol5gx; csrftoken=eExBDkRr2OKv6Psx3AAE46TpGx5mX94t
X-CSRFToken:eExBDkRr2OKv6Psx3AAE46TpGx5mX94t
```

```
{
   "old_password":"111111",
   "new_password1":"222222",
   "new_password2":"222222"
}
```

**Good response**

```
200 OK
{"success":"New password has been saved."}
```

**Bad Response:**

- `400 Bad Request {"new_password2":["The two password fields didn't match."]}`



## Social authorization: VK

1. Open in modal window `/accounts/vk/login/`
2. After login procedure VK will redirect to `/accounts/vk/login/callback/?{some parameters}` and sets session cookies
3. Close modal window and you're logged in

## Social authorization: Facebook

1. Open in modal window `/accounts/facebook/login/`
2. After login procedure VK will redirect to `/accounts/vk/login/callback/?{some parameters}` and sets session cookies
3. Close modal window and you're logged in
