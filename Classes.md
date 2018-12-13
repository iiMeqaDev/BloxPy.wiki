## Auth class

This page documents all methods of the Auth class

***

[](#top)
 - **[Functions](#functions)**
    ***
    - [AuthorizeUsername](#authorizeusername)



## Functions
### AuthorizeUsername
##### username, password
Signs into the requested user provided the details are correct

**Parameters**
- username (String)
- Password (String)

**Returns**
- user (Dictionary)
    - id (Number)
    - username (String)

**Example**
```python
Auth.AuthorizeUsername(user, pword)
```

