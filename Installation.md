Currently we are supporting:

* **"Ubuntu 11.04":https://github.com/gem/openquake/wiki/Ubuntu-11.04**  (the recommended and easiest installation)
* **"Ubuntu 10.10 32bit":https://github.com/gem/openquake/wiki/Ubuntu-10.10-32bit**

Note: There are some other installation options within the "Legacy-Installations":https://github.com/gem/openquake/wiki/Legacy-Installation page that are not actively supported. The above tutorials refers to an installation on your _**local environment**_. We also tried an installation on a chrooted environment. Check this "guide":https://github.com/gem/openquake/wiki/Chroot-environment for a _**chrooted installation**_. 

**Dependencies**

There are a number of dependencies and services that must be installed to run OpenQuake. This is the list of dependencies needed, along with the version required, if necessary:

| *Library name*           | *Version required*      |
| redis client | >= 2.x     |
| redis server | == 2.0.4   |
| lxml |  |
| pyyaml | |
| sphinx | 1.0.5 |
| nose | |
| scipy | |
| numpy | |
| shapely | |
| django | |
| python-gflags | 1.4 |
| paramiko | |
| fabric | |
| gdal | |
| matplotlib | |
| jpype | >= 0.5.4 |
| guppy | |
| geohash | |
| rabbitmq | >= 2.1.1 |
| celery | >= 2.0.3 |
| ant | |
| JDK | 1.6 |

*Configuration*

First, we need to add a user and a virtualhost for _Celery_ in _RabbitMQ_. Start RabbitMQ and type:

<pre>
sudo rabbitmqctl add_user celeryuser celery
sudo rabbitmqctl add_vhost celeryvhost
sudo rabbitmqctl set_permissions -p celeryvhost celeryuser ".*" ".*" ".*"
</pre>

In order to have the Java side working correctly, we must set some parameters for _JPype_. Make sure you have the _JAVA_HOME_ environment variable pointing to the JDK you are using.

Then we must set up the maximum amount of Java heap space we can use in OpenQuake. To do so, define an environment variable called _OQ_JVM_MAXMEM_ (for example: OQ_JVM_MAXMEM=2048). *Remember to set a heap space that is less than the amount of your physical memory.*

We also need to build the Java OpenQuake classes for the hazard stuff.

<pre>
cd /to/your/openquake/dir/
ant build-openquake-jar
</pre>
If everything went well, you can visit the "running OpenQuake":https://github.com/gem/openquake/wiki/Running-OpenQuake page to learn which services you need to start and how to run a smoke test or the tests suite. Remember that for any problem you can get help through our "mailing list":http://groups.google.com/group/openquake-dev or on irc.freenode.net (freenode network) at #openquake.
Back to "Wiki Home":https://github.com/gem/openquake/wiki/
