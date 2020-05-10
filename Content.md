## Concept

A **Content** is the content of a Beacon.

Example: The "Fruits & Vegetables" Beacon has contents on fruit and vegetable promotions. One Content is on the promotion of oranges added July 14, 2020 at 3:00 p.m.

## IContent

**id_content** : `string`

**content** : `string`

**id_beacon** : `string`

**timestamp** : `number`

## Features

POST `/clients/:clientId/beacons/:beaconId/contents`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Field

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client of the beacon |
| beaconId     |        string        |      id of the beacon of the content |

### Body

| Field      |     Type    |   Description |
| ------------- | ------------- | --------- |
| content        |        string        |      content of the beacon |
| id_beacon        |        string        |      id of the beacon |
| timestamp        |        number        |      timestamp of the beacon |


### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IContent        |       beacon created |

## List

GET `/clients/:clientId/beacons/:beaconId/contents`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Field

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client of the beacon |
| beaconId     |        string        |      id of the beacon of the content |

### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IContent[]        |      array of contents |


## Read

GET `/clients/:clientId/beacons/:beaconId/contents/:contentId`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Field

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client of the beacon |
| beaconId     |        string        |      id of the beacon of the content |
| contentId     |        string        |      id of the content to read |

### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IContent        |      content found |


## Delete

DELETE `/clients/:clientId/beacons/:beaconId/contents/:contentId`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Field

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client of the beacon |
| beaconId     |        string        |      id of the beacon of the content |
| contentId     |        string        |      id of the content to delete |


### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IContent        |      content deleted |


## PUT

PUT `/clients/:clientId/beacons/:beaconId/contents/:contentId`.

### Header

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Field

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client of the beacon |
| beaconId     |        string        |      id of the beacon of the content |
| contentId     |        string        |      id of the content to update |


### Success 200

| Field     |     Type   |   Description |
| ------------- | ------------- | --------- |
| body     |        IContent       |      content updated |