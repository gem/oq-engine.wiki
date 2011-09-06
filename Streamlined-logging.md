# Streamlined logging

The openquake's logging facilities could be improved and simplified.
The purpose of this blueprint is to propose a way of refactoring logging
system in order to make it more flexible in terms of configuration and
more manageable in terms of code maintenance.


## The way it is (in 0.4.3)

There are three different log sources:

1. openquake process;
2. celery main process and celery tasks;
3. java code (invoked from both of the above).

There is very little similar between them. The first is configured partially
using command line arguments (it is only possible to set logging level and
choose destination from either stderr or logfile) and partially using config
file (only for enabling AMQPHandler, which once enabled makes openquake
silently ignore "logfile" command line option). The second is configured
the way celery allows: again only stderr or logfile and level filter. The way
java logging works is the most obscure: it formats messages on java code side,
attaches only timestamp and level values and sends all messages through jpype
to python code, which publishes them in rabbitmq queue without carrying
timestamp value.

There are several issues with such architecture.


### Rigidity

The log levels are fixed and it is impossible to fine-tune them without
modifying the code. For openquake and celery it is possible to set level
filter, but there is no way to adjust levels per logger. If a particular
deployment being debugged needs more verbose messages on a particular celery
task, only the whole level filter could be changed. If administrators want
to receive email every time a "CRITICAL" occurs they need to modify code
in non-obvious way. If one wants to change the log message format, he/she
needs to deal with hard-coded format lines.


### Inconsistency

All three log sources are configured differently. Openquake's and celery's
command line configuration abilities look similar, but they differ in option
names. Log messages format differs for all three sources as well. For celery
it even seems to be impossible to change log message format without patching
its code.


### Scatter

There is no way to see all log messages regarding a job in order of appearance
no matter where they came from. One need to deal with two files / console
outputs and one amqp queue. AMQPHandler is supposed to fix that but for the
time of writing it didn't.


### Code duplication

logs.AMQPHandler and java.AMQPConnection do pretty much the same. They share
no code though.


### Capturing stdout/stderr

It causes many troubles in testing environment and in runtime as well.


## Proposed changes

The main idea is to have only one logging source with a possibility of having
one centralized logging destination.


### Java

Logging on Java side should be changed in order to pass to corresponding
python object not only formatted string but either whole log record object
or its data and metadata in parts. All code dealing with configuration
of log4j should be removed. Instead logging to stderr on the java side should
be disabled and all log messages (with whatever level) should unconditionally
go through jpype to python object without losing any information. Corresponding
python object should have nothing to do with AMQP and instead create python
log records from what was provided by java, mapping as much java log record
properties to python log record object as possible, and make them pass through
standard python logging, as if they were issued by python code. Capturing
stderr/stdout of jvm subprocess can be removed entirely. Classes which deal
with java logging on both sides should not include "AMQP" in their names and
use something like "JavaToPythonLogBridge" instead.


### AMQP

Using AMQP as a transport for logging records should be transparent and
completely independent of everything else. Sending part should be pluggable
to python logging and implemented as handler (as it mostly is now). The
receiving part ("log messages consumer") in turn should recreate log records
and *log* them as if they were issued on a local machine in current process
and never went through amqp.

For delivering log messages the name of the logger should be used as a routing
key instead of severity. Therefore it will be possible to attach "consumer"
to any logger of interest, or to all of them. Severity will be available
as a log record metadata.


### Log record data

All logger names used in openquake should start with common prefix, like "oq.".
Names of loggers related in any way to jobs should start with "oq.job.X," where
"X" is job id value (integer or "None" if job id is not yet known or available)
and also contain value of job id in log record data.

Each log record transmitted by amqp handler should contains process id,
hostname and original log record timestamp.

We need to revise our usage of logging levels: which log records do we call
"warning", where is the difference between "critical" and "error" and between
"debug" and "info", etc.


### Supervision

For supervision purposes loggers with names like "oq.job.X.failed" and
"oq.job.X.succeeded" should be introduced. Special handlers can be run
by supervisors in order to catch such log messages and perform cleanup.


### Configuration

Ideally all hardcoded configuration should be removed, including format
strings, handlers and filters. Instead configuration should be external
to source code, for example it could be in /etc/openquake/logging.cfg file
(see [logging.config docs](
http://docs.python.org/library/logging.config.html#logging.config.fileConfig)).


### Celery

We need to make celery master process logging configurable besides using
--logfile and --loglevel command line parameters. For example, we may place
a logging initialization code (which would load configuration from file)
to the celeryconfig.py.