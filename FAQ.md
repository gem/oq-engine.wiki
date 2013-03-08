**DatabaseError: invalid byte sequence for encoding "UTF8": 0x00**

A more detailed stack trace:

<pre>
Traceback (most recent call last):
  File "/usr/bin/openquake", line 9, in <module>
    load_entry_point('openquake==0.8.3', 'console_scripts', 'openquake')()
  File "/usr/lib/pymodules/python2.7/openquake/bin/oqscript.py", line 192, in main
    args.config_file, ajob, user_name, args.force_inputs)
  File "/usr/lib/pymodules/python2.7/openquake/engine.py", line 996, in import_job_profile
    job_profile = _prepare_job(params, sections, user_name, job, force_inputs)
  File "/usr/lib/python2.7/dist-packages/django/db/transaction.py", line 217, in inner
    res = func(*args, **kwargs)
  File "/usr/lib/pymodules/python2.7/openquake/engine.py", line 718, in _prepare_job
    job_profile = _get_job_profile(calc_mode, job_type, owner)
  File "/usr/lib/python2.7/dist-packages/django/db/transaction.py", line 217, in inner
    res = func(*args, **kwargs)
  File "/usr/lib/pymodules/python2.7/openquake/engine.py", line 706, in _get_job_profile
    job_profile.save()
  File "/usr/lib/python2.7/dist-packages/django/db/models/base.py", line 460, in save
    self.save_base(using=using, force_insert=force_insert, force_update=force_update)
  File "/usr/lib/python2.7/dist-packages/django/db/models/base.py", line 553, in save_base
    result = manager._insert(values, return_id=update_pk, using=using)
  File "/usr/lib/python2.7/dist-packages/django/db/models/manager.py", line 195, in _insert
    return insert_query(self.model, values, **kwargs)
  File "/usr/lib/python2.7/dist-packages/django/db/models/query.py", line 1436, in insert_query
    return query.get_compiler(using=using).execute_sql(return_id)
  File "/usr/lib/python2.7/dist-packages/django/db/models/sql/compiler.py", line 791, in execute_sql
    cursor = super(SQLInsertCompiler, self).execute_sql(None)
  File "/usr/lib/python2.7/dist-packages/django/db/models/sql/compiler.py", line 735, in execute_sql
    cursor.execute(sql, params)
  File "/usr/lib/python2.7/dist-packages/django/db/backends/postgresql_psycopg2/base.py", line 44, in execute
    return self.cursor.execute(query, args)
django.db.utils.DatabaseError: invalid byte sequence for encoding "UTF8": 0x00
</pre>

This error is related to a bug in Django 1.3.x and requires a patch:
<pre>
curl -O https://code.djangoproject.com/raw-attachment/ticket/16778/postgis-adapter-2.patch
patch /usr/lib/python2.7/dist-packages/django/contrib/gis/db/backends/postgis/adapter.py ./postgis-adapter-2.patch
</pre>

If Django is not installed to `/usr/lib/python2.7/dist-packages`, you can try this instead:
<pre>
patch `python -c "import django; from os import path; print path.dirname(django.__file__)"`/contrib/gis/db/backends/postgis/adapter.py ./postgis-adapter-2.patch
</pre>

See also:
[https://bugs.launchpad.net/openquake/+bug/911714](https://bugs.launchpad.net/openquake/+bug/911714)
[https://code.djangoproject.com/ticket/16778](https://code.djangoproject.com/ticket/16778)

***
**ConnectionError: Error 111 connecting localhost:6379. Connection refused.**

A more detailed stack trace:

<pre>
File "/usr/lib/pymodules/python2.6/redis/client.py", line 315, in _execute_command
    self.connection.send(command, self)
File "/usr/lib/pymodules/python2.6/redis/client.py", line 82, in send
    self.connect(redis_instance)
File "/usr/lib/pymodules/python2.6/redis/client.py", line 62, in connect
    raise ConnectionError(error_message)
redis.exceptions.ConnectionError: Error 111 connecting localhost:6379. Connection refused.
</pre>

This is because Redis server is not running. Please look at the "running OpenQuake": https://github.com/gem/oq-engine/wiki/Running-OpenQuake page to learn how to start Redis.

***
**error: [Errno 111] Connection refused**

A more detailed stack trace:

<pre>
File "/usr/local/lib/python2.6/dist-packages/carrot/connection.py", line 135, in connection
    self._connection = self._establish_connection()
File "/usr/local/lib/python2.6/dist-packages/carrot/connection.py", line 148, in _establish_connection
    return self.create_backend().establish_connection()
File "/usr/local/lib/python2.6/dist-packages/carrot/backends/pyamqplib.py", line 208, in establish_connection
    connect_timeout=conninfo.connect_timeout)
File "/usr/local/lib/python2.6/dist-packages/amqplib/client_0_8/connection.py", line 125, in __init__
    self.transport = create_transport(host, connect_timeout, ssl)
File "/usr/local/lib/python2.6/dist-packages/amqplib/client_0_8/transport.py", line 220, in create_transport
    return TCPTransport(host, connect_timeout)
File "/usr/local/lib/python2.6/dist-packages/amqplib/client_0_8/transport.py", line 58, in __init__
    self.sock.connect((host, port))
File "", line 1, in connect
error: [Errno 111] Connection refused
</pre>

This is because RabbitMQ server is not running. Please look at the [running OpenQuake page](https://github.com/gem/oq-engine/wiki/Running-OpenQuake) to learn how to start RabbitMQ.

Back to "Wiki Home":https://github.com/gem/oq-engine/wiki