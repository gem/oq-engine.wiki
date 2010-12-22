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

1.  truncated **Gutenberg-Richter**
1.  generic evenly-discretized, incremental magnitude frequency distribution

Tectonic region types can be of four typologies:

* **Shallow Active Crust**

* **Stable Continental**

* **Subduction Interface**

* **Subduction Intraslab**


Multiple seismic source models and parameters specific uncertainties can be defined using a logic tree structure.