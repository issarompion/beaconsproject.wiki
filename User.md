## Concept

A **User** is a user of the beacon management application "app". On this application there are: 
- Admins who manage (create, delete, update ...) the clients of a Beaconsproject
- Beacon managers who manages beacon and their contents (create, delete, update ...) of a Client

Example: 
- An "Admin" User created the "Carrefour Cesson" Client.
- A "Beacon manager" User of the Client "Carrefour Cesson" creates a Beacon "Fruits & Vegetables" and adds a Content on a promotion of oranges.

## IUser

**id_user** : `string`

**name** : `string`

**email** : `string`

**token** : `string`

**id_client** : `string`

## Features

## Create

POST `/users`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Body

| Field      |     Type    |   Description |
| ------------- | ------------- | --------- |
| name        |        string        |      name of the user |
| email        |        string        |      email of the user |
| password        |        string        |      password of the user |
| id_client        |        string        |      id of the client he belongs to |

### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IUser        |       user created |

## List

GET `/users`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IUser[]        |      array of users |


## Login

POST `/users/login`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Body

| Field      |     Type    |   Description |
| ------------- | ------------- | --------- |
| email        |        string        |      email of the user |
| password        |        string        |      password of the user |

### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IUser        |       user logged |


## Read

GET `/users/me`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |
| Authorization     |        string        |      token |


### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IUser        |      user found |


## Logout

POST `/users/login`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |
| Authorization     |        string        |      token |


### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        string        |       logout success |