# IContent

## Spécification

**id_content** : `string`,

**content** : `string`,

**id_beacon** : `string`

**timestamp** : `number`,

## Features

POST `/clients/:clientId/beacons/:beaconId/contents`.

### Header

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Paramètre

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client of the beacon |
| beaconId     |        string        |      id of the beacon of the content |

### Body

| Champ      |     Type    |   Description |
| ------------- | ------------- | --------- |
| content        |        string        |      content of the beacon |
| id_beacon        |        string        |      id of the beacon |
| timestamp        |        number        |      timestamp of the beacon |


### Success 200

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| value     |        IContent        |       beacon created |

## List

GET `/clients/:clientId/beacons/:beaconId/contents`.

### Header

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Paramètre

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client of the beacon |
| beaconId     |        string        |      id of the beacon of the content |

### Success 200

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| value     |        IContent[]        |      array of contents |


## Read

GET `/clients/:clientId/beacons/:beaconId/contents/:contentId`.

### Header

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Paramètre

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client of the beacon |
| beaconId     |        string        |      id of the beacon of the content |
| contentId     |        string        |      id of the content to read |

### Success 200

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| value     |        IContent        |      content found |


## Delete

DELETE `/clients/:clientId/beacons/:beaconId/contents/:contentId`.

### Header

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Paramètre

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client of the beacon |
| beaconId     |        string        |      id of the beacon of the content |
| contentId     |        string        |      id of the content to delete |


### Success 200

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| value     |        IContent        |      content deleted |


## PUT

PUT `/clients/:clientId/beacons/:beaconId/contents/:contentId`.

### Header

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| Content-type     |        string        |      application/json |

### Paramètre

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| clientId     |        string        |      id of the client of the beacon |
| beaconId     |        string        |      id of the beacon of the content |
| contentId     |        string        |      id of the content to update |


### Success 200

| Champ     |     Type   |   Description |
| ------------- | ------------- | --------- |
| value     |        IContent       |      content updated |