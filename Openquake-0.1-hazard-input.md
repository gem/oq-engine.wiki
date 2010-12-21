The OpenQuake hazard input as a whole is named **Hazard Input Model (HIM)**. A HIM consists of a **seismic source logic tree** and a **ground motion logic tree**, where a **logic tree** is a hierarchical structure used to systematically describe epistemic uncertainties (i.e. uncertainties due to lack of data/knowledge).

A seismic source logic tree consists of at least one branching level. The first branching level contains one or more branches, each specifying a seismic source model. The subsequent branching levels, if defined, specify uncertainties on parameters the source model depends upon. 

A seismic source model consists of a collection of seismic sources. Each source is characterized by three common parameters: ID, name, and a tectonic region type. Four source typologies are considered:
 
* **Area** (a polygonal geographic region with uniform seismicity):
   * region outer border
   * one or more magnitude frequency distributions, each associated to a focal mechanism
   * average top of rupture depth versus magnitude
   * average hypocentral depth

* **Point** (single geographical location with concentrated seismicity):
   * location coordinates
   * one or more magnitude frequency distributions, each associated to a focal mechanism
   * average top of rupture depth versus magnitude
   * average hypocentral depth

* **Simple Fault** (rectangular 3D surface for simple fault representation):
   * fault trace coordinates
   * dip angle
   * rake angle
   * lower seismogenic depth
   * upper seismogenic depth
   * magnitude frequency distribution

* **Complex Fault** (irregular 3D surface for complex fault representation):
   * fault top edge coordinates
   * fault bottom edge coordinates
   * fault rake angle
   * magnitude frequency distribution

A magnitude frequency distribution can be of two types: 

1.  truncated **Gutenberg-Richter***
1.  generic evenly-discretized, incremental magnitude frequency distribution

Tectonic region types can be of four typologies:

* **Shallow Active Crust**

* **Stable Continental**

* **Subduction Interface**

* **Subduction Intraslab**

A ground motion logic tree consists of only one branching level, containing one or more branches, each specifying a ground motion prediction equation (GMPE). A ground motion logic tree is associated to a tectonic region type. If in the HIM different tectonic region types are considered, then a ground motion logic tree for each tectonic region type must be defined.

[[Notes | http://opengem.plansthis.com/9]] 

* Assumptions

* Design

* User stories

* Suggested Implementation


Back to [[Blue prints|BluePrints]]