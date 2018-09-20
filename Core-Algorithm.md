MQTT listens on registered subscriptions
Also require API for applying new subscriptions or publications


MQTT Interface
1. Read DB for existing subscriptions
2. Apply subscriptions ( subscribe to MQTT_SERVER )
3. Respond to subscription by subscribe and store subscription in DB
4. Pass through publications from api for example a button press to toggle a light.

API
1. Server runs and listens for api calls from front end
api spec
* api/publish/topic/value... - one off events passed to MQTT Interface for processing
* api/subscribe/topic - add new subscription
* api/unsubscribe/topic - remove subscription on MQTT Interface which will update DB
