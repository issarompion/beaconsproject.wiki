## Concept

A **Beacon** is a bluetooth beacon using BLE technology.

Example: "Carrefour Cesson" Client has several beacons per department. A Beacon is "Fruits & Vegetables" in the fruits and vegetables department

## IBeacon

**id_beacon** : `string`

**uuid** : `string`

**name** : `string`

**major** : `number`

**minor** : `number`

**id_client** : `string`

**id_content** : `string`

## Features

POST `/clients/:clientId/beacons`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Field

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client of the beacon |

### Body

| Field      |     Type    |   Description |
| ------------- | ------------- | --------- |
| name        |        string        |      name of the beacon |
| uuid        |        string        |      uuid of the beacon |
| minor        |        string        |      minor of the beacon |
| major        |        string        |      major of the beacon |
| id_client        |        string        |      id client of the beacon |


### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IBeacon        |       beacon created |

## List

GET `/clients/:clientId/beacons`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Field

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client of the beacon |

### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IBeacon[]        |      array of beacons |


## Read

GET `clients/:clientId/beacons/:beaconId`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Field

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client of the beacon |
| beaconId     |        string        |      id of the beacon to read |

### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IBeacon        |      beacon found |


## Delete

DELETE `clients/:clientId/beacons/:beaconId`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Field

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client of the beacon |
| beaconId     |        string        |      id of the beacon to delete |


### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IBeacon        |      beacon deleted |


## PUT

PUT `clients/:clientId/beacons/:beaconId`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Field

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client of the beacon |
| beaconId     |        string        |      id of the beacon to update |


### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IBeacon        |      beacon updated |