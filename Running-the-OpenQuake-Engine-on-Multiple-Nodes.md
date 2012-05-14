# Running the OpenQuake Engine on Multiple Nodes
(WORK IN PROGRESS)

## Initial install
On all nodes, install Ubuntu and the python-oq package as described in [Ubuntu 12.04](https://github.com/gem/oq-engine/wiki/Ubuntu-12.04 )

One the master node also install postgres, 

## Overall architecture 

https://github.com/gem/oq-engine/wiki/GEM-IT-System-Architecture

## Postgres configuration
The worker nodes must be able to access the Postgres database.  The default Postgres configuration does not permit access from other machines, the file /etc/postgresql/9.1/main/pg_hba.conf should be modified to allow access to the "openquake" database from the worker nodes:  

<pre>
host   openquake   oq_admin        192.168.10.0/8 md5
host   openquake   oq_job_init     192.168.10.0/8 md5
host   openquake   oq_job_superv   192.168.10.0/8 md5
host   openquake   oq_reslt_writer 192.168.10.0/8 md5
</pre>

## Redis configuration
The "bind" parameter /etc/redis/redis.conf should be set to the IP Address of the interface on which to accept incoming connections.  

## Worker node Configuration Files

The following files should be modified to refer to the master server:
openquake.cfg, celeryconfig.py, and openquake/settings.py

## Network and security considerations

The worker nodes should be isolated from the external network using either a dedicated internal network or a firewall.
Additionally, access to the redis, rabbit, and postgres ports should be limited (again by internal LAN or firewall) so that external traffic is excluded.
