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

PSSS: this is the PSHA seismic source system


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