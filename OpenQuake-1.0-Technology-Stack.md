### Technology Stack

* Python - Implementation language
* Celery - Distributed task queue library
* Django - Used mostly just for its ORM
* Redis - KVS for progress counters and other calculation runtime information
* RabbitMQ - Message broker for Celery tasks, logging channels, and other signalling
* PostgreSQL/PostGIS - Persistent storage of calculation inputs/outputs
* Ubuntu Linux 12.04 LTS - Officially supported release platform
