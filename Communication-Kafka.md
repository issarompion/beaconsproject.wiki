# Communication Kafka

## Authentification

`topic : 'auth'`
```js
msg = {
type : 'req'| 'res',
action : 'login'| 'logout',
statusCode : 200,
value : IUser
}
```