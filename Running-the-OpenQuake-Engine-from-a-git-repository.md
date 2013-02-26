# Running OpenQuake from git repository 
This page describes the additional steps necessary to run the current development version of the OpenQuake engine rather than the latest public package.  We assume that you are running Ubuntu Linux 12.04 LTS and have already installed the <code>git</code> package.

## Install latest package
If you have not already done so, we recommend [installing the latest openquake engine package](https://github.com/gem/oq-engine/wiki/Ubuntu-12.04) in order to pull in the required external dependencies.  

## Install additional dependencies
<pre>
sudo apt-get install python-guppy python-mock 
</pre>

## Clone the git repository
We can now clone the git repository.  If you are not intending to change the source code and contribute changes, it is sufficient to clone the master repository:
<pre>
git clone --recursive https://github.com/gem/oq-engine.git
</pre>
Developers should instead clone a fork of the git repository using a ssh key as described [in this Github article](https://help.github.com/articles/fork-a-repo).


Then install the guppy and mock python packages:

Then you will need to install the OpenQuake Hazard Library in one of two ways:

## Alternative 1: Install `oq-hazardlib` with pip
This requires root access to the machine but makes the `oq-hazardlib` available to all users without requiring any changes to the <code>PYTHONPATH</code> environment variable:
<pre>
sudo pip install git+git://github.com/gem/oq-hazardlib.git --no-deps
</pre>

## Alternative 2: Clone `oq-hazardlib` git repository and update <code>PYTHONPATH</code>

<pre>
git clone https://github.com/gem/oq-hazardlib.git
</pre>

If you would like to compile the `oq-hazardlib` C-extensions, please read [these instructions](https://github.com/gem/oq-hazardlib/wiki/Installing-C-extensions-from-git-repository).

## Clone the `oq-risklib` and `oq-nrmllib` repositories
<pre>
git clone https://github.com/gem/oq-risklib.git
git clone https://github.com/gem/oq-nrmllib.git
</pre>

## Set the PYTHONPATH

You should now set the PYTHONPATH environment variable to allow Python to find the OpenQuake engine and libraries.  If you installed the `oq-hazardlib` via pip:

<pre>
export PYTHONPATH=.:$(pwd)/nrml:$(pwd)/oq-risklib:$(pwd)/oq-engine
</pre>

If you used git clone:

<pre>
export PYTHONPATH=.:$(pwd)/nrml:$(pwd)/oq-hazardlib:$(pwd)/oq-risklib:$(pwd)/oq-engine
</pre>

The PYTHONPATH must be set before running the openquake engine, if you expect
to use the version from the git repository by default, you may want to save
this configuration in your .bashrc:

<pre>
echo "export PYTHONPATH=$PYTHONPATH" >> ~/.bashrc
</pre>

## Enter the OpenQuake engine directory
The remaining commands should be executed from the oq-engine git repository
<pre>
cd oq-engine
</pre>

## Update DB Schema
The first time you run openquake from the git repository you should update the Postgres "openquake" database schema.  Note that this will remove the contents of the existing database, so a backup should be performed if necessary <b>before</b> the schema is updated.  To update the schema, run the following command:
<pre>
sudo -u postgres ./bin/oq_create_db \
 --db-user=postgres \
 --db-name=openquake \
 --schema-path=openquake/db/schema
</pre>

## Run celery
<pre>
celeryd &
</pre>

## Run openquake
<pre>
./bin/openquake \
 --config-file=demos/simple_fault_demo_hazard/config.gem \
 --output-type=xml \
 --log-level=debug
</pre>