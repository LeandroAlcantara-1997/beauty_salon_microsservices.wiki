# Appointment

## Appointment is a service for make users and salons appointments.

## Setup env variables in file application.env into folder env:
### Some envs have to be setups in externals tools, how RabbitMQ and Splunk.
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

## Service docker's envs

~~~env
MONGO_USER=root
MONGO_PASSWORD=password
REDIS_PASSWORD=password
SPLUNK_PASSWORD=password
~~~
## How to run project?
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

[Postman Collection](https://www.getpostman.com/collections/91e8f9483affdc1273fe)



