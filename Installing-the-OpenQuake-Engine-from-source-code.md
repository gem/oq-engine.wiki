# Running OpenQuake Engine from git repository 
This page describes the additional steps necessary to run the current development version of the OpenQuake engine rather than the latest public package.  We assume that you are running Ubuntu Linux 12.04 LTS and have already installed the <code>git</code> package.

## Install primary dependencies
The easiest way to install the primary dependencies for OQ Engine is to install the latest stable Ubuntu package and then remove it, leaving in the place all of its dependencies.

Here's how:
<pre>
sudo apt-get install python-software-properties
sudo add-apt-repository ppa:openquake-automatic-team/latest-master
sudo apt-get update
sudo apt-get install python-oq-engine
sudo apt-get remove --purge python-oq.*
</pre>

## Install additional dependencies
A few additional packages are necessary if using GIT:
<pre>
sudo apt-get install python-mock python-psutil
</pre>

## Get the source code from git
You'll now need to clone four source code package from git, including the OQ Engine itself. Change directory to someplace where you want to store the source code (somewhere in `/home/yourname` or `/usr/local/src/`, for example), then:
<pre>
git clone https://github.com/gem/oq-engine.git
git clone https://github.com/gem/oq-hazardlib.git
git clone https://github.com/gem/oq-risklib.git
git clone https://github.com/gem/oq-nrmllib.git
</pre>

If you're planning on modifying your own copy of the code, you'll want to clone from your own fork instead.
See [forking a repository](https://help.github.com/articles/fork-a-repo).

## Set the PYTHONPATH
You'll need to add to your `PYTHONPATH` environment variable the path to each source repo clone. In this example, we've cloned the repos (see above) to `/home/yourname/`. You can set your `PYTHONPATH` like so:
<pre>
export PYTHONPATH=.:/home/yourname/oq-engine:/home/yourname/oq-hazardlib:/home/yourname/oq-risklib:/home/yourname/oq-nrmllib:$PYTHONPATH
</pre>

To avoid having to do this in every session, it's a good idea to add this `export` statement to your `.profile`, located in your home directory.

## Bootstrap the database
Now you need to set up the OQ Engine database schema.

But first, we need to change a postgres configuration to allow this action. Edit your `/etc/postgresql/9.1/main/pg_hba.conf` file and change this line
<pre>local   all             postgres                                peer</pre>
to this
<pre>local   all             postgres                                trust</pre>

You'll need to restart postgres for this change to take effect:
<pre>sudo /etc/init.d/postgresql restart</pre>

Now set up the DB schema.
<pre>
cd /path/to/oq-engine  # this is the source clone folder
sudo -u postgres ./bin/oq_create_db --db-user=postgres --db-name=openquake --schema-path=openquake/engine/db/schema
</pre>

## Patch Django
The official packaged version of Django for Ubuntu 12.04 has a [bug](https://code.djangoproject.com/ticket/16778) which requires a patch:
<pre>
curl -O https://code.djangoproject.com/raw-attachment/ticket/16778/postgis-adapter-2.patch
patch /usr/lib/python2.7/dist-packages/django/contrib/gis/db/backends/postgis/adapter.py ./postgis-adapter-2.patch
</pre>

If Django is not installed to `/usr/lib/python2.7/dist-packages`, you can try this instead:
<pre>
patch `python -c "import django; from os import path; print path.dirname(django.__file__)"`/contrib/gis/db/backends/postgis/adapter.py ./postgis-adapter-2.patch
</pre>

For more information, see: https://bugs.launchpad.net/openquake/+bug/911714

## Hazardlib speedups

To build the Hazardlib speedups see: https://github.com/gem/oq-hazardlib/wiki/Installing-C-extensions-from-git-repository

## Run OQ Engine, without calculation parallelization
You are now ready to run the OQ Engine. First, try running one of the demos included with the source code:
<pre>
./bin/openquake --run-hazard=./demos/hazard/SimpleFaultSourceClassicalPSHA/job.ini  --no-distribute
</pre>

The output should look something like this:
<pre>
[2013-03-05 11:49:05,991 #1 1.0.0.127.in-addr.arpa PROGRESS MainProcess/20223 root] **  pre_executing (hazard)
[2013-03-05 11:49:06,331 #1 1.0.0.127.in-addr.arpa PROGRESS MainProcess/20223 root] **  initializing sources
[2013-03-05 11:49:07,155 #1 1.0.0.127.in-addr.arpa PROGRESS MainProcess/20223 root] **  initializing site model
[2013-03-05 11:49:07,199 #1 1.0.0.127.in-addr.arpa PROGRESS MainProcess/20223 root] **  initializing realizations
[2013-03-05 11:49:08,587 #1 1.0.0.127.in-addr.arpa PROGRESS MainProcess/20223 root] **  executing (hazard)
[2013-03-05 11:49:08,588 #1 1.0.0.127.in-addr.arpa WARNING MainProcess/20223 root] Calculation task distribution is disabled
[2013-03-05 11:49:24,332 #1 1.0.0.127.in-addr.arpa PROGRESS MainProcess/20223 root] **  > hazard  94% complete
[2013-03-05 11:49:24,606 #1 1.0.0.127.in-addr.arpa PROGRESS MainProcess/20223 root] **  > hazard  97% complete
[2013-03-05 11:49:24,935 #1 1.0.0.127.in-addr.arpa PROGRESS MainProcess/20223 root] **  > hazard  99% complete
[2013-03-05 11:49:25,003 #1 1.0.0.127.in-addr.arpa PROGRESS MainProcess/20223 root] **  calculation 100% complete
[2013-03-05 11:49:25,015 #1 1.0.0.127.in-addr.arpa PROGRESS MainProcess/20223 root] **  post_executing (hazard)
[2013-03-05 11:49:25,107 #1 1.0.0.127.in-addr.arpa PROGRESS MainProcess/20223 root] **  post_processing (hazard)
[2013-03-05 11:49:25,371 #1 1.0.0.127.in-addr.arpa PROGRESS MainProcess/20223 root] **  export (hazard)
[2013-03-05 11:49:25,383 #1 1.0.0.127.in-addr.arpa PROGRESS MainProcess/20223 root] **  clean_up (hazard)
[2013-03-05 11:49:25,403 #1 1.0.0.127.in-addr.arpa PROGRESS MainProcess/20223 root] **  complete (hazard)
Job 1 ran successfully
Calculation 1 results:
id | output_type | name
1 | hazard_curve | hc-rlz-1
2 | hazard_curve | hc-rlz-1
3 | hazard_curve | hc-rlz-2
4 | hazard_curve | hc-rlz-2
5 | hazard_curve | mean-curves-SA(0.025)
6 | hazard_curve | mean-curves-PGA
7 | hazard_map | hazard-map(0.1)-SA(0.025)-rlz-1
8 | hazard_map | hazard-map(0.2)-SA(0.025)-rlz-1
9 | hazard_map | hazard-map(0.1)-PGA-rlz-1
10 | hazard_map | hazard-map(0.2)-PGA-rlz-1
11 | hazard_map | hazard-map(0.1)-SA(0.025)-rlz-2
12 | hazard_map | hazard-map(0.2)-SA(0.025)-rlz-2
13 | hazard_map | hazard-map(0.1)-PGA-rlz-2
14 | hazard_map | hazard-map(0.2)-PGA-rlz-2
15 | hazard_map | hazard-map(0.1)-SA(0.025)-mean
16 | hazard_map | hazard-map(0.2)-SA(0.025)-mean
17 | hazard_map | hazard-map(0.1)-PGA-mean
18 | hazard_map | hazard-map(0.2)-PGA-mean
</pre>

## Run OQ Engine, with calculation parallelization
From the root of the `oq-engine` directory, launch celery worker processes like so:
<pre>
celeryd --purge &
</pre>

Then run `bin/openquake` without the `--no-distribute` option:
<pre>
./bin/openquake --run-hazard=./demos/hazard/SimpleFaultSourceClassicalPSHA/job.ini
</pre>

## More commands
For a list of additional commands, type `./bin/openquake --help`.

## Getting help
If you need help or have questions/comments/feedback for us, you can:
  * Subscribe to the developer mailing list: https://groups.google.com/forum/?fromgroups#!forum/openquake-dev
  * Contact us on IRC: irc.freenode.net, channel #openquake