### Server: ci2.openquake.org
### Jenkins configuration: [oq-engine-LRT](http://ci.openquake.org/job/oq-engine-LRT/)

***

To set up ci2.openquake.org to run long running tests, the following steps were taken to prepare the environment.

1) Follow the 'First time installation' [instructions for Ubuntu 11.10](https://github.com/gem/oq-engine/wiki/Ubuntu-11.10).

2) Remove the package, since all we really want is to install the dependencies.

`sudo apt-get remove python-oq`

3) Bootstrap the database, create tablespaces, etc.

`sudo -u postgres bin/create_oq_schema --db-name=openquake --schema-path=openquake/db/schema/`

4) Add a role for jenkins to drop/build the db for running tests.

`sudo -u postgres psql -c "CREATE ROLE jenkins WITH SUPERUSER LOGIN;"`
`sudo -u postgres psql -c "ALTER ROLE jenkins WITH CREATEDB;"`

5) Modify the postgres pg_hba.conf to enable trusted local authentication for the jenkins user.

`echo "local all jenkins trust" | sudo tee --append /etc/postgresql/9.1/main/pg_hba.conf`

6) Restart postgres

`sudo /etc/init.d/postgresql restart`