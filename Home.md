Welcome to the beaconsproject wiki!

## .env file example

```
PROJECT_NAME=beaconsprojet
PROJECT_VERSION=1.0
GIT_URL=https://github.com/issarompion/beaconsproject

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
```


## Architecture
- [Schemas](https://github.com/issarompion/beaconsproject/wiki/Schemas)

## API
- [Client](https://github.com/issarompion/beaconsproject/wiki/Client)
- [Beacon](https://github.com/issarompion/beaconsproject/wiki/Beacon)
- [Content](https://github.com/issarompion/beaconsproject/wiki/Content)
- [User](https://github.com/issarompion/beaconsproject/wiki/User)

## Microservices
- [Communication-Kafka](https://github.com/issarompion/beaconsproject/wiki/Communication-Kafka)

## Technology
- [About Beacon](https://github.com/issarompion/beaconsproject/wiki/BeaconTechno)