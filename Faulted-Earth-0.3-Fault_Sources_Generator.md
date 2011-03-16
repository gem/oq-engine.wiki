[[Notes | http://manage.gempad.globalquakemodel.org/33]] 

The Global Active Fault and Seismic Zone Database project will produce a database with two fundamental layers:

* an active fault layer containing site data – primarily the field observational data (observed data)
* a seismic source layer containing parameters required for PSHA (inferred data) 

The seismic source layer is considered an initial “strawman” to be improved via integration and collaboration with other GEM (database) projects. The project will progress in close collaboration with past, present, and new regional active fault and seismic source database projects such as the ILP databases, ReSeis in Central America, FAUST, SHARE, EMME, SEA, national programmes (e.g. Japan, USA, New Zealand, China), with GEM MF, and with other global and regional seismicity and geodesy projects. 

The Global Active Fault and Seismic Zone Database project requires a tool to gather the geometry of faults and fault sections, associate observations with that geometry, create a summary form that represents the properties of the fault section, and generates a fault section from the summary table. This project aims to provide non-technical users an easy to use tool to add their information into the system. Please see a brief outline of the workflow for the tool under 'Design' (Figure 1):


### Assumptions
* The Fault database has a pre-calculating step that prepares the fault observations data into the expected 10 required attributes (could be as simple as documentation)
* The user has fault section geometry in .shp format, or has the ability to accurately digitize a fault section
* The user has (in some cases) field observations for fault sections
* The 10 required fields in the fault section summary form are enough information to generate a fault source
* The fault source output has the required attributes for the modeler's toolkit

### Design

The Fault Source Generator tool will need to allow for input geometry that represents Folds or Fault Sections, to be uploaded or manually digitized by the user. The user will need to complete a for that provides Metadata about this geometry. The user then can choose to upload observations or go directly to a fault or fold summary form. Each summary form should allow the generation of an OQpad (etherpad) for additional notes. The summary form is a description of the fault section or fold which can be made up of observations, or simply represent the geometry. The tool should allow the user to capture uncertainty in the fault section. The user should be able to take several fault sections and join them into a fault, or take a fault and break it into sections. This summary form is semi-automated by the fields in the observation table. The form is fully editable by the user. The summary table is then passed through a computation process to generate a fault source. A graphical representation of the geometry associated with the summary table and or fault table is available to the user through each step of the process. The system should be auditable, the metadata should allow full transparency of all the steps taken derive the fault source. The future version will allow for geometry and observation editing. Future versions of the tool will allow for multiple summary tables to be joined to create a SuperSection(©) that is editable.

Figure 1: work-flow for the Faulted Source Fault Source Generator Tool:

[[http://openquake.org/wp-content/uploads/2011/02/Fault-Source-Workflow-image.jpg]]

### User stories:
* Implement an instance of a web mapping client template for example readygxp
* Implement an instance of GeoNode (or build upon a centralized GEM GeoNode instance)
* Geometry uploader with ESRI .shp file support (other formats?) 
* Observation uploader will allow for attributes to be added to the system (file/data formats?) 
* Python computation to generate fault sources
* NRML (Natural hazards’ Risk Markup Language) schema for fault sources 

### Suggested Implementation

The tool should use an instance of GeoNode, or it should be based on an centralized GEM GeoNode instance. Consider a neat tool called readygxp (http://github.com/opengeo/readygxp) which gives us an all-purpose web mapping client template that includes the GeoNode stack.


Back to [[Blue prints|BluePrints]]