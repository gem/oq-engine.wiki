# GEM database design rules and principles

## Introduction and motivation

Due to the global scope and nature of the GEM project a number of databases will be developed independently and eventually delivered to the GEM model facility.

Upon delivery these databases will need to be integrated and operated by the GEM model facility in consideration of some of the following questions and challenges:

 - what degree of interoperability between these databases is required, are there e.g. cross-cutting data and/or queries needed by GEM components?
 - what is the envisaged RAM/storage capacity required by these databases? How do we scale in case that more capacity is needed? How do we prevent capacity resource starvation?
 - what users and components are allowed what kind of access to what database artefacts? How fine-grained does the authorisation model need to be?
 - what are the computational requirements of these databases? How do we ensure a fair utilisation of computational resources? What constitutes fairness?
 - how de we make sure that database administrators and architects can read, revise and maintain the schemas of these disparate databases with reasonable effort? How about adding and revising queries etc. in the process of integration and tuning?

It will be difficult to provide answers to most of the questions above *a priori*.
However, if some best practices are observed, the resulting database designs will be have the qualities needed for a secure deployment as well as the subsequent scaling and tuning in the data centre.

Here is a selection of these best practices in a nut shell:

1. namespace everything: all database design artefacts should live in an appropriate project name space. No global names please!
1. tablespace everything: all database tables should be mapped to a table space.
1. userspace everything: all major components in a project should have an appropriate *database* user and use it when connecting to the database.
1. secure everything: all access permissions to tables must be defined explicitly for the appropriate *database* users.
1. define everything: all database design artefacts should adhere to certain naming conventions. All database tables should adhere to certain *design* conventions. Entities appearing in many databases should all be named the same way.

## Name spaces

Every database design artefact e.g. table, function, sequence etc. shall be defined in an appropriate project name space. In the postgres database these name spaces are called "schemas".
Every project shall be allocated a 5-letter prefix/schema name for each database they plan to deliver into the GEM model facility.
Example: the earthquake catalog database is allocated the `eqcat` name space (or postgres `schema`).

    CREATE SCHEMA eqcat;
    CREATE TABLE eqcat.catalog (
    ...
    );

Please see also the [postgres manual page on schemas](http://www.postgresql.org/docs/8.4/static/ddl-schemas.html "Postgres manual page on schemas")

## Table spaces

In order to facilitate capacity scaling as well as tuning all tables shall be created in a table space.
All table spaces shall be prefixed with the project's schema name e.g.:

    CREATE TABLESPACE eqcat_bigtables LOCATION '/mnt/eqcat/ts/bigtables';
    CREATE TABLE eqcat.catalog (
    ...
    ) TABLESPACE eqcat_bigtables;

Please see also the [postgres manual page on table spaces](http://www.postgresql.org/docs/8.4/static/manage-ag-tablespaces.html "Postgres manual page on table spaces")


## Database users

In order to facilitate proper database security (authentication, authorisation and auditing) as well as database administration and operation (logs, tuning) each project shall introduce a database user for each major subsystem or component.

All database access permissions and authorisations will be tied to these database users.

Every database user shall be prefixed by the `schema` name of the project that introduces it. Example:

    CREATE ROLE eqcat_reader LOGIN PASSWORD ’string’;

If at all possible have separate users for components that only read the database versus the ones that read *and* write.

Please see also the [postgres manual page on roles](http://www.postgresql.org/docs/8.4/static/user-manag.html "Postgres manual page on roles")

## Security considerations

All database user accounts must be secured e.g. by setting appropriate passwords.
Only the minimal permissions required for a working system should be granted to any one database user.

When in doubt whether to "reuse" an existing database user or introduce another one, do the latter.

Maintain a list of all database users that are in use in the system. Maintain a list of all access permissions granted to a database user.
The latter should ideally be an idempotent SQL script that can be executed (via psql) to define a users access permissions.

Please see also the [postgres manual page on permissions](http://www.postgresql.org/docs/8.4/static/sql-grant.html "Postgres manual page on permissions")

## Naming rules

SQL is case insensitive, but please stick to lower case for data definition language (DDL) artefacts.
Use underscores as opposed to camel case. Database tables and columns should ideally consist of three words at a maximum.

Avoid lengthy DDL artefact names. When in doubt define *and document* project-specific acronyms and stick to these.
The same entities should be named the same in all databases e.g. `lon` and `lat` as opposed to `longitude` and `latitude`.

Have a project dictionary listing all
 * acronyms
 * terms that have a project-specific meaning

Every index shall be prefixed by the schema and the table name. Assuming the following table definition:

    CREATE TABLE eqcat.catalog (
        id SERIAL PRIMARY KEY,
        catnum INTEGER,
        creation_date TIMESTAMP
    ) TABLESPACE eqcat_bigtables;

[An index](http://www.postgresql.org/docs/8.4/static/sql-createindex.html) should be created like so:

    CREATE INDEX eqcat_catalog_idx_catnum_creation_date
    ON eqcat.catalog(catnum, creation_date);

Please note how the name lists the columns that are being indexed.

## Other rules and recommendations

Avoid compound database table keys if at all possible.

### Rules for tables

Each table shall have a [`serial`](http://www.postgresql.org/docs/8.4/static/datatype-numeric.html#DATATYPE-SERIAL) surrogate key defined as follows:

    CREATE TABLE eqcat.catalog (
        id SERIAL PRIMARY KEY,
        ...
    ) TABLESPACE eqcat_bigtables;


***
***
***


In order to begin development of a Hazard Modeller's Toolkit user interface, a PostGIS database is needed to serve the UI with data for visualization. The purpose of this blueprint is to describe the database that is needed with the above context. 

[[link_to_notes (this goes to etherpad)]] 

### Assumptions
* There is a requirement to visualize earthquake catalog data in a UI 
* There is a requirement to visualize PSHA input models (seismic source systems) in a UI
* UI developers will have access to the PostGIS DB to populate it with data 
* The UI will have access to a PostGIS DB that is populated with data
* PostGIS is already installed on GEMsun02 as part of the GeoSuite 
* There are DB backup and maintenance procedure in place (if this assumption is not in place actions need to be take to ensure that it is before moving forward)

### Design

Name of Sever : GEMsun02
Backup and maintenance plans : 
User names :
Groups : We need a group of user that permissions to populate the DB
A postgis enabled database need to be created with the following namespaces:
HIEC: this is the Hazard Instrumental Earthquake Catalog 
HIEC needs the following columns:
<br>
eventID: int
</br><br>
Agency: text
</br><br>
Identifier: int
</br><br>
year: int
</br><br>
month: int
</br><br>
hour: int
</br><br>
minute: int
</br><br>
second: int
</br><br>
tiemError: int
</br><br>
long: double
</br><br>
lat: double
</br><br>
semiMajor90: double
</br><br>
semiMinor90: double
</br><br>
ErrorStrick: int
</br><br>
depth: double
</br><br>
depthError: double
</br><br>
Mw: double
</br><br>
SigmaMw: double
</br><br>
Ms: double
</br><br>
sigmaMs: double
</br><br>
md: double
</br><br>
sigmamb: double
</br><br>
ML: double
</br><br>
sigmaML: double

PSSS: this is the PSHA seismic source system


### User stories:
* Some user should be able to  X.
* Some user needs to be able to Y.

### Suggested Implementation

Describe here how the component or module will be implemented. Please be detailed, but note that it is only a suggestion, actual implementation details will be hammered out at the Design Summit and also on the mailing list. Use complete sentences and paragraph breaks.

Back to [[Blue prints|BluePrints]]

