## Summary

- When user logged in, an api call will return the login API information and user will make another login API call based on that info.
- When user is performing an action that requires communication between local and remote, a connect API is firstly called to establish connection between user and server. Server will return all available API calls information for that user.
- These API info will be stored locally
- Project information is transmitted via XML source code.
- Meta information (such as user id and hashed password) is transmitted via form-data


## Authentication

### Connect

Connect is essential for most of the API calls. It logs in the user before each API call.

The call will return a session cookie, eg.

```
abozy1F4A10FA29925880B=9dc2aa792df23771b27d8e3bc786e71e2dcce1d1d403548c46fcf7f8f32e78091f89a8bfd9167f7f709578517dc441fa9fe68072c7ab245479db803e98ad0250
```

**Request**
```
GET https://snapcloud.miosoft.com/miocon/app/login?_app=SnapCloud
```
**Response**
```
Service=login&Parameters=Username,Password&Method=Post&Note=&URL=https://snapcloud.miosoft.com/miocon/app/{{ identifier }}
```
### Login
After connect is called, the server will return an encoded URL with unique identifier for this call
eg.
```
https://snapcloud.miosoft.com/miocon/app/.503316481.10FADF92CF39F.C5508591316597A906BD08D435C8A341
```

`.503316481.10FADF92CF39F.C5508591316597A906BD08D435C8A341` is the unique identifier

**Request**

```
POST https://snapcloud.miosoft.com/miocon/app/{{ api identifier }}
```
**Form data**
- Username
- Password(hashed)

**Response**

Server will response with list of API calls available. These API information will be saved in local js.

```
Service={{ API service }}&Parameters={{ parameters eg. Username, Password }}&Method={{ method }}&Note=&URL=https:%2F%2Fsnapcloud.miosoft.com%2Fmiocon%2Fapp%2F{{ api identifier }}

...

```

```
ERROR: {{ error msg }}
```
### Logout
**Request**
```
GET https://snapcloud.miosoft.com/miocon/app/{{ api identifier }}
```
**Response**
```
User: {{ username }} has been logged out.
```

### Sign up

**Request**
```
GET https://snapcloud.miosoft.com/miocon/app/login?_app=SnapCloudSignUp&Username={{ username }}&Email={{ encoded email }}
```

**Response**
```
ERROR: {{ error msg }}
```
or
```
Account created
```

> Thank you for signing up to use the Snap! programming language cloud server.
>
> Your chosen username is
>
>     {{ username }}
>
> Your initial password is
>
>      {{ password }}
>
> You can change this to a password of your choosing after you log in.
>
> If you did not intend to sign up, please contact us.
>
> Note to parents/guardians: Snap! is a programming language for young people presented by the University of California, Berkeley. Your child has signed up for an account to allow storage and/or sharing of programs that s/he creates. For more information please visit http://snap.berkeley.edu
>
> We store the email address used to create the account so that we can, on request, send a password reset email for forgotten passwords. We do not send any other emails, and do not allow third parties access to the email address. If you do not want your child to have an account on our system, please contact us.
>
> Privacy policy: http://snap.berkeley.edu/privacy
>
> Terms of Service: http://snap.berkeley.edu/tos

### Change Password
**Request**
```
POST https://snapcloud.miosoft.com/miocon/app/{{ api identifier }}
```
**Form data**
- Old Password
- New Password

**Response**
```
Password has been changed
```

### Reset Password
**Request**
```
GET https://snapcloud.miosoft.com/miocon/app/login?_app=SnapCloudResetPW&Username={{ username }}
```
**Response**
```
Password reset key has been issued
```
> Hi {{ username }},
>
> we have received a request to reset your Snap! password. If you would like to reset you password, please follow this link:
>
> https://snapcloud.miosoft.com/miocon/app/login?_app=SnapCloudResetPW&Username=tiotao&PWresetKey=93rd9m,
>
> or copy the URL into your browser's address bar.
>
> If you do not wish to reset your password you can simply ignore and delete this email.

## Project Management

### Get Public Project

**Request**
```
GET https://snapcloud.miosoft.com/miocon/app/login?_app=SnapCloudPublic&{{ project id }}
```

**Response**
```
unknown
```
### Save Project
**Request**
```
POST https://snapcloud.miosoft.com/miocon/app/{{ api identifier }}
```
**Form data**
- ProjectName
- SourceCode
- Media
- SourceSize
- MediaSize

**Response**
```
Project saved
```
### Get Project List
**Request**
```
GET https://snapcloud.miosoft.com/miocon/app/{{ api identifier }}
```
**Response**
```
ProjectName={{ project name }}&Updated={{ update date and time }}&Notes=&Public={{ is public }}&Thumbnail={{ thumbnail data }}&URL= {{ unknown url }}&DeleteURL={{ unknown url }}
...

```
### Get Project
**Request**
```
POST https://snapcloud.miosoft.com/miocon/app/{{ api identifier }}
```
**Form data**
- ProjectName
**Response**
```
ProjectName={{ project name }}&Updated={{ update date and time }}&SourceCode={{ XML source code }}}&Public={{  is public project }}
```

### Delete Project
**Request**
```
POST https://snapcloud.miosoft.com/miocon/app/{{ api identifier }}
```
**Form data**
- ProjectName
**Response**
```
Project {{ project name }} has been deleted.
```
### Publish Project
**Request**
```
POST https://snapcloud.miosoft.com/miocon/app/{{ api identifier }}
```
**Form data**
- ProjectName
**Response**
```
Project published
```

### Unpublish Project
**Request**
```
POST https://snapcloud.miosoft.com/miocon/app/{{ api identifier }}
```
**Form data**
- ProjectName
**Response**
```
Project unpublished
```


## Remarks

* All text sent via url is encoded. That means that special characters are encode into something that is not special. It can be done by applying `encodeURIComponent()` [Read more](http://www.w3schools.com/jsref/jsref_encodeURIComponent.asp)

* {{ API identifier }} is formed by three components, {{ api id }}.{{ unknwon id }}.{{ unknwon id }}. these components are user specific.