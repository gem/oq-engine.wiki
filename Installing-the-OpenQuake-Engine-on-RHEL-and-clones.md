**DRAFT, internal use only**

Supported releases: **RHEL/Scientific Linux/CentOS 7**.  
**This setup is not tested by our CI, use at your own risk**.

## Dependencies

### Dependencies

The following dependencies are required. They will be installed automatically by the `oq-engine` package:

```
sudo python-amqp python-celery python-lxml numpy scipy python-shapely python-psycopg2 python-django python-setuptools python-psutil python-mock python-futures rabbitmq-server postgresql-server postgis
```


### Install the OpenQuake Engine

Before installing the OpenQuake Engine you need to add the _OpenQuake Packages_ YUM repo:

```bash
$ curl -s http://ftp.openquake.org/rhel/7/openquake.repo | sudo tee /etc/yum.repos.d/openquake.repo
```

Now it's possible to install the OpenQuake Engine using YUM:

```bash
$ sudo yum install python-oq-engine
```

### Post-installation tasks

## PostgreSQL initialization
```bash
$ sudo postgresql-setup initdb
```

Open `/var/lib/pgsql/data/pg_hba.conf` file and add on top of the file these lines
```
## localhost in IPv4
host   openquake2   oq_admin        127.0.0.1/32     md5
host   openquake2   oq_job_init     127.0.0.1/32     md5
## localhost in IPv6
host   openquake2   oq_admin        ::1/128       md5
host   openquake2   oq_job_init     ::1/128       md5
```
Then restart PostgreSQL
```bash
$ sudo service postgresql restart
```

## Start rabbitmq-server
```bash
$ sudo service rabbitmq-server start
```


## Configure the Engine and bootstrap the DB
```bash
$ sudo -u postgres oq_create_db
$ oq-engine/bin/oq-engine --upgrade-db
```
A previously installed database can be removed running the `dropdb` tool
```bash
sudo -u postgres dropdb openquake2
```

## Start celery
```bash
$ cd /usr/share/openquake/engine && celery worker --purge
```