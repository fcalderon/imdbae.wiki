## `/auth` endpoint

### Accepts:

POST

```json
{
  "credentials" : {
     "email": "<the user email>",
     "password": "<the user password"
   }
}
```

### Responds with

`OK` and user-token wrapper: 

```json
{ 
  "token": "<the user token to be used as authorization header>",
  "user": { "id": 0, "email": "email"}
} 
```


### Authorization

For every request that requires auth, include the Authorization header as such:
```
Authorization: Bearer <token>
```