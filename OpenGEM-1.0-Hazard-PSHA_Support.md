The Hazard component will need to support PSHA Input models incorporating logic trees to explicitly account for epistemic uncertainties in the definition of the Earthquake Rupture forecast as well as in the use of Ground Motion Prediction Equations.

[[link_to_notes]]

* Assumptions
    * PSHA input models are defined.
    * Other components or tools depend on ground motion prediction equations.
    * There exists uncertainties in the earthquake rupture forecast definition.

* Design

The Hazard Engine Component is implemented in a modular fashion, and therefore PSHA support should be implemented as a sub-module in the application. It will need to make use of X schema, and will produce stochastic event sets and spatially correlated ground motion fields.

* User stories:
    * Some user should be able to generate a stochastic event set for X.
    * Some user needs spatially correlated ground motion field results for X.

* Implementation

The PSHA module will be implemented as a WSGI middleware with various rupture forecast models as middleware chains hanging off the execution path. 