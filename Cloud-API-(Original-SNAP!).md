## Remarks

* All text sent via url is encoded. That means that special characters are encode into something that is not special. It can be done by applying `encodeURIComponent()` [Read more](http://www.w3schools.com/jsref/jsref_encodeURIComponent.asp)




## Sign up

### Request
```
GET https://snapcloud.miosoft.com/miocon/app/login?_app=SnapCloudSignUp&Username={{username}}&Email={{encoded email}}
```

### Response
```
ERROR: User name taken
```
```
Account created
```
