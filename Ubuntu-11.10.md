## Upgrading from a previous installation

If you are installing the OpenQuake packages for the very first time please ignore this section and proceed to "First time installation".

If you installed the OpenQuake packages prior to 07-Jun-2011 please upgrade them as follows:

<pre>
sudo apt-get update
sudo apt-get install java-oq python-oq
</pre>

To copy the new configuration file into place (only use when updating not for first time installation):
<pre>
cp /etc/openquake/openquake.cfg.new_in_this_release /etc/openquake/openquake.cfg
cp /usr/openquake/celeryconfig.py.new_in_this_release /usr/openquake/celeryconfig.py
ps ax | grep celeryd | grep -v grep | awk '{print $1}' | xargs kill -9
/etc/init.d/postgresql restart
nohup celeryd > /tmp/celeryd.log 2>&1 3>&1 &
</pre>

After that you should be able to run the openquake command and check the installed version as follows:

<pre>
$ openquake --version
OpenQuake version 0.6.0, released 2012-03-23T20:41:06Z
</pre>

## First time installation

Please install the OpenQuake packages as follows:

<pre>
sudo apt-get install python-software-properties
sudo add-apt-repository ppa:openquake/ppa
sudo apt-get update
sudo apt-get install python-oq
</pre>

Then add the required configuration settings to the user profile:

<pre>
echo "export MPLCONFIGDIR=/tmp" >> $HOME/.bashrc
echo "export JAVA_HOME=/usr/lib/jvm/java-6-openjdk/jre" >> $HOME/.bashrc
echo 'export DJANGO_SETTINGS_MODULE="openquake.settings"' >> $HOME/.bashrc

source $HOME/.bashrc
</pre>

After that you should be able to run the openquake command and check the installed version as follows:

<pre>
$ openquake --version
OpenQuake version 0.6.0, released 2012-03-23T20:41:06Z
</pre>

## Post-installation chores

Add your Ubuntu user to the `openquake` group using the following command

<pre>
sudo gpasswd --add $USER openquake
</pre>

Edit the  /etc/postgresql/9.1/main/postgresql.conf configuration file to set the following option:
<pre>
standard_conforming_strings = off
</pre>

Restart postgres database:
<pre>
sudo service postgresql restart
</pre>
Now restart your machine.

## Using the engine

Please change to the `/usr/openquake` directory and run one of the demonstration calculations to verify that openquake works correctly:

<pre>
cd /usr/openquake
celeryd &
openquake --config_file demos/simple_fault_demo_hazard/config.gem --output_type=xml
</pre>

If all went well you should see the following files after the job completes

<pre>
cd /usr/openquake
ls demos/simple_fault_demo_hazard/computed_output/
hazardcurve-0.xml     hazardmap-0.02-mean.xml
hazardcurve-mean.xml  hazardmap-0.1-mean.xml
</pre>

## Errors and problems

### User not in the 'openquake' group

<pre>
[2011-10-11 16:18:12,251 #3 <host> CRITICAL MainProcess/16959 root] Job failed with exception: '[Errno 13] Permission denied: '/usr/openquake/demos/simple_fault_demo_hazard/computed_output''
</pre>

you will need to add your Ubuntu user to the `openquake` group using the following command

<pre>
sudo gpasswd --add your-ubuntu-user-name openquake
</pre>

then log off and log on again.

### The job appears to be stuck or hung up

Please take a look at the log file (`/tmp/celeryd.log`) first and see whether there are any obvious errors and issues.

Tip: look for errors at the end of the log file (e.g. by typing the letter `G` while viewing the log file using the `less` utility).

Pleaase note: the commands below should be used *only* on single OpenQuake user systems since they will reset/disrupt all OpenQuake jobs.

Press Ctrl-C to interrupt the calculation then run the following commands to restart the OpenQuake software executing in the background:

<pre>
for pid in `ps ax | grep celeryd | awk '{print $1}'`; do sudo kill -15 $pid; done
cd /usr/openquake && nohup celeryd --purge > /tmp/celeryd.log 2>&1 3>&1 &
</pre>


### Cannot redeclare exchange

<pre>
amqplib.client_0_8.exceptions.AMQPChannelException: (406, u"PRECONDITION_FAILED - cannot redeclare exchange 'oq.signalling' in vhost '/' with different type, durable, internal or autodelete value", (40, 10), 'Channel.exchange_declare')
</pre>

Please download the `exchange-delete` tool and use it to delete the offending exchange as follows:

<pre>
wget https://raw.github.com/wiki/gem/openquake/exchange-delete
chmod 755 exchange-delete
./exchange-delete oq.signalling
rm exchange-delete
</pre>

## Security

The installation of the OpenQuake packages is geared towards inexperienced linux/ubuntu users. The main objective is to get scientists and practitioners in the field of seismology up and running as quickly and painlessly as possible.

It also assumed that such a typical user will deploy all of the OpenQuake infrastructure (postgres database, redis key/value store, rabbitmq message broker) on a single system and use it in a "single user" fashion.

For multi-user and/or multi-machine OpenQuake deployments a number of non-trivial configuration decisions and adjustments will need to be made.

### Postgres database

OpenQuake makes use of the postgres database. The OpenQuake system requires the following postgres database users to have access to the `openquake` database: oq_admin, oq_job_init, oq_job_superv and oq_reslt_writer

To be continued..

## Getting help

Help is available either through our [mailing list](http://groups.google.com/group/openquake-dev) or on `irc.freenode.net` (freenode network) in the `#openquake` channel.

When asking for help please let us know what version of OpenQuake you are running. The version information can be obtained as follows:

<pre>
openquake --version
</pre>

The output should be similar to

<pre>
OpenQuake version 0.6.0, released 2012-03-23T20:41:06Z
</pre>

In case you ask for help on the mailing list please attach the (zipped) `/tmp/celeryd.log` file to the email.