# Appointment

## ***Appointment is a service for make users and salons appointments.***

## Setup env variables in file application.env into folder env:
### Some envs must have to be setups in externals tools, how RabbitMQ and Splunk.
~~~env
API_HOST_PORT="0.0.0.0:8080"
API_GRACEFUL_WAIT_TIME="30s"

MONGO_HOST=
MONGO_USER=
MONGO_PASSWORD=
MONGO_DATABASE=
MONGO_COLLECTION=

REDIS_PASSWORD=
REDIS_HOST=

RABBIT_USER=
RABBIT_PASSWORD=

SPLUNK_HOST=
SPLUNK_PASSWORD=
SPLUNK_TOKEN=
SPLUNK_SOURCE=
SPLUNK_SOURCETYPE=
SPLUNK_INDEX=
SPLUNK_PORT=


DD_ENV="desenvolvimento"
DD_SERVICE="andaime"
DD_WITH_PROFILER=falso
~~~

## Service's docker envs must be created a file .env in folder build:

~~~env
MONGO_USER=
MONGO_PASSWORD=
REDIS_PASSWORD=
SPLUNK_PASSWORD=
~~~
## How to run project?
1. Setup envs in folder envs and build
2. Setup Broker for receive messages 
3. Setup Splunk for receive events
4. Splunk and RabbitMQ must be up in the air
5. Splunk must have ssl turned off to capture events

### execute:
~~~make
make docker
~~~
## What was used in project?

* Golang
* Docker
* Redis
* MongoDB
* RabbitMQ
* Splunk

## Which are endpoints?

### Here are endpoints examples, import in your Postman:
[Postman Collection](https://www.getpostman.com/collections/91e8f9483affdc1273fe)

Access [swagger documentation](http://localhost:8080/swagger/index.html#/) with application or copy file [swagger.yml](https://github.com/LeandroAlcantara-1997/beauty_salon_microsservices/blob/main/appointments/docs/swagger.yaml) and paste in [swagger editor](https://editor.swagger.io/)

## Messages accepted by the broker
### ***The queues must have already been created to be used***
### Message Queue create-appointment example:
~~~message
{
    "user_id": 1,
    "salon_id": 1,
    "appointment_date": "2022-06-23T21:12:02.000000001Z"
}
~~~

### Message Queue make-appointment example:
~~~message
{
    "id": "62b65300e1d7eab1ea9a681d",
    "user_id": 3
}
~~~

## **Look at project progress on [kanban board](https://github.com/LeandroAlcantara-1997/beauty_salon_microsservices/projects/1)**