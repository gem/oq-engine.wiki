The Hazard input consist in a seismic hazard model entailing the definition of one or more **seismogenic source models**, and one or more **ground motion prediction equations (GMPEs)** organized in a logic tree structure accounting for **epistemic uncertainties**.

A seismogenic source model consists of a collection of seismogenic sources. Four source typologies are considered:
 
* **Area** (a polygonal geographic region with uniform seismicity parameters)

* **Grid** (arbitrarily shaped grid with varying seismicity parameters)

* **Simple Fault** (rectangular 3D surface for simple fault representation)

* **Complex Fault** (irregular 3D surface for complex fault representation)

Each seismogenic source is associated to a **tectonic region type**. The supported tectonic region types are:

* **Shallow Active Crust**

* **Stable Continental**

* **Subduction Interface**

* **Subduction Intraslab**

At least one GMPE is required for each tectonic region type involved by the seismogenic source model.

Both the source models and the GMPEs are organized in a logic tree structure allowing the definition of epistemic uncertainties. A logic tree is defined in terms of a number of **branching levels**, each containing one or more **branch sets**. A branch sets defines one or more **branches**, each defining an uncertainty value. 

To describe epistemic uncertainties in the seismogenic source model, multiple (alternative) source models can be defined in the first branching level. Subsequent branching levels can be used to describe uncertainties on specific parameters the seismogenic sources depend upon.

To describe epistemic uncertainties in the ground motion model, a logic tree consisting of a single branching level describing the possible GMPEs is defined for each tectonic region type.

[[Notes | http://opengem.plansthis.com/9]] 

* Assumptions

* Design

* User stories

* Suggested Implementation