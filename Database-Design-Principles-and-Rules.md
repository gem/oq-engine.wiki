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
However, if some best practices are observed, the resulting database designs will be have the qualities needed for a secure deployment as well as the subsequent scaling and tuning in the data center.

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

    CREATE TABLESPACE eqcat_bigtables LOCATION '/mnt/eqcat/ns/bigtables';
    CREATE TABLE eqcat.catalog TABLESPACE eqcat_bigtables (
    ...
    );

Please see also the [postgres manual page on table spaces](http://www.postgresql.org/docs/8.4/static/manage-ag-tablespaces.html "Postgres manual page on table spaces")


## Database users

In order to facilitate proper database security (authentication, authorisation and auditing) as well as database administration and operation (logs, tuning) each project shall introduce a database user for each major subsystem or component.

All database access permissions and authorisations will be tied to these database users.

Database log entries carry the name of the database user as well, which is valuable when troubleshooting (e.g. transaction dead locks) so please be as fine-grained as possible.

Every database user shall be prefixed by the `schema` name of the project that introduces it. Example:

    CREATE ROLE eqcat_reader LOGIN PASSWORD ’string’;

If at all possible have separate users for components that only read the database versus the ones that read *and* write.

Please see also the [postgres manual page on roles](http://www.postgresql.org/docs/8.4/static/user-manag.html "Postgres manual page on roles")

## Security considerations

Please see also the [postgres manual page on permissions](http://www.postgresql.org/docs/8.4/static/sql-grant.html "Postgres manual page on permissions")

## Naming rules

## Other rules


***


In order to begin development of a Hazard Modeller's Toolkit user interface, a PostGIS database is needed to serve the UI with data for visualization. The purpose of this blueprint is to describe the database that is needed with the above context. 

[Notes](http://manage.gempad.globalquakemodel.org/38)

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

PSHA: this is the PSHA seismic source system




### User stories:
* Create a Earthquake catalog namespace in PostGIS
* Create a PSHA seismic source system namespace in PostGIS
* Populate PostGIS Earthquake namespace with data
* Populate PostGIS PSHA seismic source system namespace with data namespace with data

### Suggested Implementation

Currently we are planning to use OpenGeo technologies to plot PSHA input models. To do this the NRML schema will need to be parsed into a PostGIS database. This DB will be accessed by the GeoServer API which will apply the appropriate SLD (style layer descriptor) (the SLD will provide the appropriate thematic representation of the layer) and then the layers is passed (when requested) to the client and rendered by OpenLayers. The SLD can only accept one geometry type per layer. Because of this each layer can only be a point, line or polygon.
Issues:  The PHSA input model has multiple geometry types.  

Because the PSHA input model has multiple geometries that are referenced by it's attributes there are a number of solutions to handle this issue on the database level. This issue and some solutions are describers [here](http://docs.geoserver.org/stable/en/user/styling/sld-tipstricks/mixed-geometries.html ), some solutions are summarized below:

Restructuring the data:
<br>
* Split the table into point lines and polygons, this could be considered the most common approach, but we must consider that the attributes are referencing multiple geometries.
* Separate geometry columns
* Add geometry type column  (preferred approach)
* Create views
* Use non-standard SLD functions (not recommended)

Back to [[Blue prints|BluePrints]]

