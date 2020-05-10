## Concept

A **Client** is an establishment (museum, school, supermarket ...) where there are beacons.

Example: Carrefour wants to use Beaconsproject, the supermarket "Carrefour Cesson" in the city of Cesson is a Client.

##  IClient

**id_client** : `string`

**name** : `string`

**url** : `string`

**img** : `string`

**lat** : `number`

**lng** : `number`

**address**: `string`

## Features

## Create

POST `/clients`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Body

| Field      |     Type    |   Description |
| ------------- | ------------- | --------- |
| name        |        string        |      name of the client |
| url        |        string        |      website of the client |
| img        |        string        |      image source of the client |
| lat        |        string        |      latitude of the client |
| lng        |        string        |      longitude of the client |
| address        |        string        |      address of the client |


### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IClient        |       client created |

## List

GET `/clients`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IClient[]        |      array of clients |


## Read

GET `/clients/:clientId`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Field

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client to read |

### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IClient        |      client found |


## Delete

DELETE `/clients/:clientId`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        client        |      application/json |

### Field

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client to delete |


### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IClient        |      client deleted |


## PUT

PUT `/clients/:clientId`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        client        |      application/json |

### Field

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client to update |


### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body    |        IClient        |      client updated |
