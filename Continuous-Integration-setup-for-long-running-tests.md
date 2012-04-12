### Server: ci2.openquake.org
### Jenkins configuration: [oq-engine-LRT](http://ci.openquake.org/job/oq-engine-LRT/)

***

To set up ci2.openquake.org to run long running tests, the following steps were taken to prepare the environment.

1) Generate an SSH as the `jenkins` user on ci.openquake.org and add it to the `authorized_keys` file for the `jenkins` user on ci2.openquake.org. This allows us to execute remote commands to ci2.openquake.org from the Jenkins context on ci.openquake.org without the need to authenticate.

2) Follow the 'First time installation' [instructions for Ubuntu 11.10](https://github.com/gem/oq-engine/wiki/Ubuntu-11.10).

3) Remove the package, since all we really want is to install the dependencies.

`sudo apt-get remove python-oq`

4) Bootstrap the database, create tablespaces, etc.

`sudo -u postgres bin/create_oq_schema --db-name=openquake --schema-path=openquake/db/schema/`

5) Add a role for jenkins to drop/build the db for running tests.

`sudo -u postgres psql -c "CREATE ROLE jenkins WITH SUPERUSER LOGIN;"`
`sudo -u postgres psql -c "ALTER ROLE jenkins WITH CREATEDB;"`

6) Modify the postgres pg_hba.conf to enable trusted local authentication for the jenkins user.

`echo "local all jenkins trust" | sudo tee --append /etc/postgresql/9.1/main/pg_hba.conf`

7) Restart postgres

`sudo /etc/init.d/postgresql restart`