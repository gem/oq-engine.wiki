## Upgrading from a previous installation

If you are installing the OpenQuake packages for the very first time please ignore this section and proceed to "First time installation".

If you installed the OpenQuake packages prior to 07-Jun-2011 please upgrade them as follows:

<pre>
sudo apt-get remove --purge oqp
sudo apt-get remove --purge liboqj-java
sudo apt-get update
sudo apt-get install python-oq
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
echo "export JAVA_HOME=/usr/lib/jvm/java-6-openjdk/jre" >> $HOME/.bashrc
echo "export OQ_JVM_MAXMEM=2048" >> $HOME/.bashrc
echo "export OQ_ENGINE_DB_NAME=openquake" >> $HOME/.bashrc
source $HOME/.bashrc
</pre>

## Using the engine

Please change to the `/usr/openquake` directory:

<pre>
cd /usr/openquake
</pre>

and add your input models there. Feel free to add sub-directories with meaningful names e.g.:

<pre>
cd /usr/openquake
mkdir models
cp -a &lt;some-path&gt;/smoketests/classical_psha_simple models
</pre>

The command that follows should be run (once) after every Ubuntu system restart:

<pre>
cd /usr/openquake && nohup celeryd --purge > /tmp/celeryd.log 2>&1 3>&1 &
</pre>

Assuming you have a valid input model in the `/usr/openquake/models/classical_psha_simple` directory you may start a calculation by running a command like:

<pre>
cd /usr/openquake
openquake --config_file=models/classical_psha_simple/config.gem
</pre>

In case of errors and/or a hung-up calculation please take a look at the log file:

<pre>
less /tmp/celeryd.log
</pre>

Tip: look for errors at the end of the log file (e.g. by typing the letter `G` while viewing the log file using the `less` utility).

## Getting help

Help is available either through our [mailing list](http://groups.google.com/group/openquake-dev) or on `irc.freenode.net` (freenode network) in the `#openquake` channel.

When asking for help please let us know what version of OpenQuake you are running. The version information can be obtained as follows:

<pre>
openquake --version
</pre>

The output should be similar to

<pre>
OpenQuake version 0.3.9, released 2011-06-06T10:54:54
</pre>

In case you ask for help on the mailing list please attach the (zipped) `/tmp/celeryd.log` file to the email.
