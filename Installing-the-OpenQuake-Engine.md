Here's how to install the latest nightly-built package on Ubuntu 12.04:

<pre>
sudo apt-get install python-software-properties
sudo add-apt-repository ppa:openquake-automatic-team/latest-master
sudo apt-get update
sudo apt-get install python-oq-engine
echo 'export DJANGO_SETTINGS_MODULE="openquake.engine.settings"' >> ~/.profile
source ~/.profile
sudo apt-get install curl
curl -O https://code.djangoproject.com/raw-attachment/ticket/16778/postgis-adapter-2.patch
sudo patch /usr/lib/python2.7/dist-packages/django/contrib/gis/db/backends/postgis/adapter.py ./postgis-adapter-2.patch
</pre>

## Run OQ Engine, without calculation parallelization
You are now ready to run the OQ Engine. First, try running one of the demos included with the package. There are several demo calculations located in `/usr/openquake/engine/demos`. Example:
<pre>
openquake --run-hazard=/usr/openquake/engine/demos/hazard/SimpleFaultSourceClassicalPSHA/job.ini --no-distribute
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
From the directory `/usr/openquake/engine`, launch celery worker processes like so:
<pre>
celeryd &
</pre>

Then run `openquake` without the `--no-distribute` option:
<pre>
openquake --run-hazard=/usr/openquake/engine/demos/hazard/SimpleFaultSourceClassicalPSHA/job.ini
</pre>

## More commands
For a list of additional commands, type `openquake --help`.

## Getting help
If you need help or have questions/comments/feedback for us, you can:
  * Subscribe to the developer mailing list: https://groups.google.com/forum/?fromgroups#!forum/openquake-dev
  * Contact us on IRC: irc.freenode.net, channel #openquake