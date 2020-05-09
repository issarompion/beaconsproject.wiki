## AuthMessage

`topic : 'auth'`
```js
msg = {
type : 'req'|'res',
action : 'login'|'logout'|'list'|'read'|'create'|'update'|'delete',
statusCode : 200|400|401,
value : IUser|IUser[]|'ERROR_MESSAGE'
}
```

## ClientMessage

`topic : 'client'`
```js
msg = {
type : 'req'| 'res',
action : 'list'|'read'|'create'|'update'|'delete',
statusCode : 200|400|401,
value : IClient|IClient[]|'ERROR_MESSAGE'
}
```

## BeaconMessage

`topic : 'beacon'`
```js
msg = {
type : 'req'| 'res',
action : 'list'|'read'|'create'|'update'|'delete',
statusCode : 200|400|401,
value : IBeacon|IBeacon[]|'ERROR_MESSAGE'
}
```

## ContentMessage

`topic : 'content'`
```js
msg = {
type : 'req'| 'res',
action : 'list'|'read'|'create'|'update'|'delete',
statusCode : 200|400|401,
value : IBeacon|IBeacon[]|'ERROR_MESSAGE'
}
```