You can use the applications [iBKS Config Tool](https://apps.apple.com/fr/app/ibks-config-tool/id929525388) (On real beacon) or [MyBeacon](https://apps.apple.com/fr/app/ibks-config-tool/id929525388) (On a phone) to configure your beacons settings (uuid, minor, major)

## Setup Kafka

Install [Kafka](https://kafka.apache.org/quickstart) on your environment, start a kafka server and create 5 topics for microservices: client, beacon, content, auth, logger.

### Example

```bash
$ bin/kafka-topics.sh --create --bootstrap-server localhost:9092 --replication-factor 1 --partitions 1 --topic client
```

## Setup MongoDB

Install [Kafka](https://docs.mongodb.com/manual/installation/) on your environment, start a mongo service and create a database `your_db_name`

## Setup environment

Clone the repo and create a .env file in the project directory :
```bash
$ git clone https://github.com/issarompion/beaconsproject.git your_project_name
$ cd your_project_name
$ vim .env
```

### Example

```
PROJECT_NAME=your_project_name
PROJECT_VERSION=1.0
GIT=https://github.com/your_user_name/your_projet_name.git

DB_PORT=27017
DB_URL=mongodb://localhost
DB_NAME=your_db_name

API_URL=localhost
API_PORT=3000

KAFKA_URL=localhost
KAFKA_PORT=9092
KAFKA_TOPIC_AUTH=auth
KAFKA_TOPIC_BEACON=beacon
KAFKA_TOPIC_CLIENT=client
KAFKA_TOPIC_CONTENT=content
KAFKA_TOPIC_LOGGER=logger
KAFKA_REQUEST=req
KAFKA_RESPONSE=res
KAFKA_ACTION_LIST=list
KAFKA_ACTION_READ=read
KAFKA_ACTION_UPDATE=update
KAFKA_ACTION_DELETE=delete
KAFKA_ACTION_CREATE=create
KAFKA_ACTION_LOGIN=login
KAFKA_ACTION_LOGOUT=logout

JWT_KEY=your_jwt_key

GOOGLE_MAPS_ANDROID_API_KEY=your_google_maps_android_api_key
GOOGLE_MAPS_IOS_API_KEY=your_google_maps_ios_api_key
GOOGLE_MAPS_BROWSER_API_KEY=your_google_maps_browser_key

BEACON_IDENTIFIER=your_beacon_identifier

APP_PORT=80
```

## Run the project

### Back

#### Dev

Start a microservice by installing dependencies and run the start command

### Example with microservice webserver

```bash
$ cd your_project_name/back
$ npm run install:webserver
$ npm run start:webserver
```

#### Prod

First, you need to push your git repo online and and it in the .env file.
Start a container [Docker](https://docs.docker.com/get-docker/) of a microservice after having built its image

### Example with microservice webserver

```bash
$ cd your_project_name
$ npm run build:webserver
$ npm run prod:webserver
```

### App

#### Dev

```bash
$ cd your_project_name/app
$ npm install
$ npm run start
```

#### Prod

```bash
$ cd your_project_name/app
$ npm install
$ npm run prod
```

### Beaconer

#### Dev

```bash
$ cd your_project_name/beaconer
$ npm install
$ npm run serve
```

#### Prod iOS

```bash
$ cd your_project_name/beacon
$ npm install
$ npm run prod:ios
```

#### Prod Android

```bash
$ cd your_project_name/beacon
$ npm install
$ npm run prod:android
```