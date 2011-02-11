[[Notes | http://manage.gempad.globalquakemodel.org/33]] 

The Global Active Fault and Seismic Zone Database project will produce a database with two fundamental layers:

* an active fault layer containing site data – primarily the field observational data 
* a seismic source layer containing parameters required for PSHA

The seismic source layer is considered an initial “strawman” to be improved via integration and collaboration with other GEM (database) projects. The project will progress in close collaboration with past, present, and new regional active fault and seismic source database projects such as the ILP databases, ReSeis in Central America, FAUST, SHARE, EMME, SEA, national programmes (e.g. Japan, USA, New Zealand, China), with GEM MF, and with other global and regional seismicity and geodesy projects. 

The Global Active Fault and Seismic Zone Database project requires a tool to gather geometry of a fault section, associate observations with that geometry, create a summery form that represents the properties of the fault section, and generate a fault section from the summery table. This project aims to provide non-technical user an easy to use tool to add their information into the system. The following is a bief outline of the workflow for the tool:

The Fault Source Generator tool will need to allow for input geometry to by uploaded or manually digitized by the user. Meta data will then need to be created. The user then can choose to upload observations or go directly to the summary form. Each summery form should have allow the generation of a OQpad (etherpad) for additional notes. The summery form is a description of the fault section which can be made up of observations, or simply represent the geometry. The tool should allow the user to capture uncertainty in the fault section. This summary form is semi automated by the fields in the observation table. The form is fully editable by the user. The Summery table is then passed through a computation process to generate a fault source. A graphical representation of the geometry associated with the summary table and or fault table is available to the user through each step of the process. 

The above process should also be developed to represent folds. A fold is like a fault section but has a different set of attributes (it is also used to create through a computation process a fault source).

work-flow for GEM's modelers toolkit:

[[http://openquake.org/wp-content/uploads/2011/02/Faulted-Earth-Work-Flow2.jpg]]

* Assumptions
    * The user has fault section geometry in .shp format, or has the ability to accurately digitize a fault section
    * The user has (in some cases) field observations for fault sections
    * The fault section summery form's 10 required fields are enough information to generate a fault source
    * The fault source output has the required attributes for the modelers toolkit

* Design

The design of the component or model is described in detail here. Use complete sentences and paragraph breaks. Don't describe implementation details here.

* User stories:
    * Some user should be able to  X.
    * Some user needs to be able to Y.

* Suggested Implementation

Describe here how the component or module will be implemented. Please be detailed, but note that it is only a suggestion, actual implementation details will be hammered out at the Design Summit and also on the mailing list. Use complete sentences and paragraph breaks.


Back to [[Blue prints|BluePrints]]