### Technology Stack

* Python - Implementation language
* Celery - Distributed task queue library
* Django - Used mostly just for its ORM
* RabbitMQ - Message broker for Celery tasks, logging channels, and other signalling
* Redis - KVS for progress counters and other calculation runtime information
* PostgreSQL/PostGIS - Persistent storage of calculation inputs/outputs
* Ubuntu Linux 12.04 LTS - Officially supported release platform
