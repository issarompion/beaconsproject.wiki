# IUser

## Spécification

**id_user** : `string`,

**name** : `string`,

**email** : `string`,

**id_client** : `string`,

## Features

## Create

POST `/users`.

### Header

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Body

| Champ      |     Type    |   Description |
| ------------- | ------------- | --------- |
| name        |        string        |      name of the user |
| email        |        string        |      email of the user |
| password        |        string        |      password of the user |
| id_client        |        string        |      id of the client he belongs to |

### Success 200

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| value     |        IUser        |       user created |

## List

GET `/users`.

### Header

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Success 200

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| value     |        IClient[]        |      array of users |


## Login

POST `/users/login`.

### Header

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Body

| Champ      |     Type    |   Description |
| ------------- | ------------- | --------- |
| email        |        string        |      email of the user |
| password        |        string        |      password of the user |

### Success 200

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| value     |        IUser        |       user logged |
| token     |        string        |       token created |


## Read

GET `/users/me`.

### Header

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |
| Authorization     |        string        |      token |


### Success 200

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| value     |        IClient        |      user found |


## Logout

POST `/users/login`.

### Header

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |
| Authorization     |        string        |      token |


### Success 200

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| value     |        string        |       logout success |