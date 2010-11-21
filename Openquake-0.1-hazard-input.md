The Hazard input consist in a seismic hazard model entailing the definition a set of  **seismogenic sources**, and a set of **ground motion prediction equations (GMPEs)**.

Four seismogenic source typologies are considered:
 
* **Area** (a polygonal geographic region with uniform seismicity parameters)

* **Grid** (arbitrarily shaped grid with varying seismicity parameters)

* **Simple Fault** (rectangular 3D surface allowing simulation of finite floating ruptures)

* **Complex Fault** (irregular 3D surface allowing simulation of finite floating ruptures)


Each seismogenic source is associated to a **tectonic region type**. Tectonic region types to be supported are:

* **Shallow Active Crust**

* **Stable Continental**

* **Subduction Interface**

* **Subduction Intraslab**

A GMPE is then defined for each tectonic region type involved by the seismogenic sources model.

Epistemic uncertainties for both the seismogenic sources model and the GMPEs are defined in terms of logic trees. 

[[Notes | http://opengem.plansthis.com/9]] 

* Assumptions

* Design

* User stories:
    * Define nrml schema for seismogenic source definition
    * Define nrml schema for logic tree definition
    * Write parser to read nrml seismogenic sources model file
    * Write parser to read nrml logic tree file

* Suggested Implementation