##PSHA Hazard Modeller's Toolkit
### Introduction
The Modeller's Toolkit is the second fundamental component developed by GEM together with the hazard modelling community. This toolkit is intended to become a fundamental instrument for the creation of PSHA input models. These models will be one of the inputs to the OpenQuake Hazard engine. The tool should allow the user to visualize data from:

* Earthquake catalogs 
* Fault databases 
* Fault Sources
* Strain Tables (later version)

The tool is also intended to provide the user with some basic GIS tools such as:

* Select by location
* Select by attribute
* Snap end points
* Some basis thematic mapping options

With the above capabilities the user should be able to make a selection of data, and pass that selection to throw a list of pre-coded algorithms that will generate in a logi tree format a PSHA input models
Our intention is to initially incorporate basic functionalities and progressively extend them. An initial version of this toolkit will be probably included in version 0.3 of OpenQuake.

[[Notes | http://manage.gempad.globalquakemodel.org/6]] 

### Assumptions

* EarthQuake Catalog (instrumental and historical seismicity catalogues) data are in NRML format
* Fault database are in NRML format
* Fault sources are in NRML format

New features:

1. Tools for visualization and exploration of input data (source models, ground motion prediction equations, logic trees) 
1. Tools for visualization and exploration of output data (hazard curves, hazard maps, disaggregation) 

work-flow for GEM's modelers toolkit:

[[http://openquake.org/wp-content/uploads/2011/02/Modelers-Toolkit-workflow.jpg]]

Back to [[Blue prints|BluePrints]]