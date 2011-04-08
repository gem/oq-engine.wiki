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
<p>
eventID: int
<p>
Agency: text
<p>
Identifier: int
<p>
year: int
<p>
month: int
<p>
hour: int
<p>
minute: int
<p>
second: int
<p>
tiemError: int
<p>
long: double
<p>
lat: double
<p>
semiMajor90: double
<p>
semiMinor90: double
<p>
ErrorStrick: int
<p>
depth: double
<p>
depthError: double
<p>
Mw: double
<p>
SigmaMw: double
<p>
Ms: double
<p>
sigmaMs: double
<p>
md: double


PSSS: this is the PSHA seismic source system

The HIEC needs the following 

### User stories:
* Some user should be able to  X.
* Some user needs to be able to Y.

### Suggested Implementation

Describe here how the component or module will be implemented. Please be detailed, but note that it is only a suggestion, actual implementation details will be hammered out at the Design Summit and also on the mailing list. Use complete sentences and paragraph breaks.

Back to [[Blue prints|BluePrints]]