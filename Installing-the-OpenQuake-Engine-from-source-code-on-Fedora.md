**DRAFT**

## Dependencies
```bash
$ sudo yum install gcc python-amqp python-celery python-lxml numpy python-paramiko scipy python-shapely python-psycopg2 python-django python-setuptools python-psutil python-mock python-futures rabbitmq-server postgresql-server postgis
```

## PostgreSQL
```bash
$ sudo postgresql-setup initdb
```

Open `/var/lib/pgsql/data/pg_hba.conf` file and add on top of the file these lines
```
local   openquake2   oq_admin                   md5
local   openquake2   oq_job_init                md5
```

```bash
$ sudo service postgresql restart
```


## Get the OpenQuake Engine code
```bash
cd ~
$ git clone https://github.com/gem/oq-engine.git
$ git clone https://github.com/gem/oq-hazardlib.git
$ git clone https://github.com/gem/oq-risklib.git
```

## Set the PYTHONPATH
You'll need to add to your `PYTHONPATH` environment variable the path to each source repo clone. In this example, we've cloned the repos (see above) to `/home/yourname/`. You can set your `PYTHONPATH` like so:
```bash
export PYTHONPATH=.:/home/yourname/oq-engine:/home/yourname/oq-hazardlib:/home/yourname/oq-risklib:$PYTHONPATH
```

## Configure the Engine and bootstrap the DB
```bash
$ echo 'POSTGIS_VERSION = (2, 1, 5)' >> oq-engine/openquake/engine/local_settings.py
$ cd oq-engine && sudo -u postgres bin/oq_create_db
```

