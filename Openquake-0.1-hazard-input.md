The Hazard input consists in a seismic hazard model entailing the definition of one or more **source seismicity models**, and one or more **ground motion models)** both organized in a logic tree structure accounting for **epistemic uncertainties**.

A source seismicity model consists of a collection of seismic sources. Each source is characterized by three common parameters: ID, name, and a tectonic region type. Four source typologies are considered:
 
* **Area** (a polygonal geographic region with uniform seismicity parameters). An area source is characterized by the following parameters:
   * region outer border
   * one or more magnitude frequency distributions, each associated to a focal mechanism
   * average top of rupture depth versus magnitude
   * average hypocentral depth

* **Grid** (arbitrarily shaped grid with varying seismicity parameters). A grid source is defined in terms of multiple point sources, each characterized by the following parameters:
   * location coordinates
   * one or more magnitude frequency distributions, each associated to a focal mechanism
   * average top of rupture depth versus magnitude
   * average hypocentral depth

* **Simple Fault** (rectangular 3D surface for simple fault representation). The required parameters are:
   * fault trace coordinates
   * dip angle
   * rake angle
   * lower seismogenic depth
   * upper seismogenic depth
   * magnitude frequency distribution

* **Complex Fault** (irregular 3D surface for complex fault representation)
   * fault top edge coordinates
   * fault bottom edge coordinates
   * fault rake angle
   * magnitude frequency distribution

Magnitude frequency distribution can be of three types: 

1. Numbered list item**truncated Gutenberg-Richter**
1. Numbered list item item**Gaussian**
1. Numbered list item generic evenly-discretized, incremental magnitude frequency distribution

While simple fault and complex fault sources can assume all the three types of magnitude frequency distributions, area sources and grid sources can assume only type 1) and 1)

Each seismogenic source is associated to a **tectonic region type**. The supported tectonic region types are:

* **Shallow Active Crust**

* **Stable Continental**

* **Subduction Interface**

* **Subduction Intraslab**

At least one GMPE is required for each tectonic region type involved by the seismogenic source model.

Both the source models and the GMPEs are organized in a logic tree structure allowing the definition of epistemic uncertainties. A logic tree consists of one or more **branching levels**, each containing one or more **branch sets**. A branch sets contains one or more **branches**, each defining an uncertainty value. 

To describe epistemic uncertainties in the seismogenic source model, multiple (alternative) source models can be defined in the first branching level. Subsequent branching levels can be used to describe uncertainties on specific parameters the seismogenic sources depend upon. In particular uncertainties on magnitude frequency distribution parameters can be defined.

To describe epistemic uncertainties in the ground motion model, a logic tree consisting of a single branching level describing the possible GMPEs is defined for each tectonic region type.

[[Notes | http://opengem.plansthis.com/9]] 

* Assumptions

* Design

* User stories

* Suggested Implementation