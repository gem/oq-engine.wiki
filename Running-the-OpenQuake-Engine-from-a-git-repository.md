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

Then you will need to install the NHLIB in one of two ways:

## Alternative 1: Install NHLIB with pip
This requires root access to the machine but makes the NHLIB available to all users without requiring any changes to the <code>PYTHONPATH</code> environment variable:
<pre>
sudo pip install git+git://github.com/gem/nhlib.git --no-deps
</pre>

## Alternative 2: Clone NHLIB git repository and update <code>PYTHONPATH</code>

<pre>
git clone https://github.com/gem/nhlib.git
export PYTHONPATH=.:$(pwd)/nhlib
</pre>

If you would like to compile the NHLIB C-extensions, please read [these instructions](https://github.com/gem/nhlib/wiki/Installing-C-extensions-from-git-repository).

## Enter the OpenQuake engine directory
The remaining commands should be executed from the oq-engine git repository
<pre>
cd oq-engine
</pre>

## Update DB Schema
The first time you run openquake from the git repository you should update the Postgres "openquake" database schema.  Note that this will remove the contents of the existing database, so a backup should be performed if necessary <b>before</b> the schema is updated.  To update the schema, run the following command:
<pre>
sudo -u postgres ./bin/create_oq_schema \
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