# IClient

## Spécification

**id_client** : `string`,

**name** : `string`,

**url** : `string`,

**img** : `string`,

**lat** : `number`,

**lng** : `number`,

**address**: `string`

## Features

## Create

POST `/clients`.

### Header

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Body

| Champ      |     Type    |   Description |
| ------------- | ------------- | --------- |
| name        |        string        |      name of the client |
| url        |        string        |      website of the client |
| img        |        string        |      image source of the client |
| lat        |        string        |      latitude of the client |
| lng        |        string        |      longitude of the client |
| address        |        string        |      address of the client |


### Success 200

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| value     |        IClient        |       client created |

## List

GET `/clients`.

### Header

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Success 200

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| value     |        IClient[]        |      array of clients |


## Read

GET `/clients/:clientId`.

### Header

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Paramètre

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client to read |

### Success 200

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| value     |        IClient        |      client found |


## Delete

DELETE `/clients/:clientId`.

### Header

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        client        |      application/json |

### Paramètre

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client to delete |


### Success 200

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| value     |        IClient        |      client deleted |


## PUT

PUT `/clients/:clientId`.

### Header

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        client        |      application/json |

### Paramètre

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client to update |


### Success 200

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| value    |        IClient        |      client updated |
