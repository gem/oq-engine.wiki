The Hazard component will need to support PSHA Input models incorporating logic trees to explicitly account for epistemic uncertainties in the definition of the Earthquake Rupture forecast as well as in the use of Ground Motion Prediction Equations.

[[Notes | http://opengem.plansthis.com/5]]

**Assumptions**

* PSHA input models are defined.
* Other components or tools depend on ground motion prediction equations.
* There exists uncertainties in the earthquake rupture forecast definition.

**Design**
This will be the first re-factoring of OpenSHA. Once re-factoring, openSHA shall contains all the classes required by the HazardCurveCalculator and the DisaggregationCalculator. All of the classes will be required by the GEM1ERF and the Gem classes developed in GEM1.

* User stories:
    * Identify, isolate and group OpenSHA core functionalities for classic PSHA calculation.
    * Identify, isolate and group OpenSHA core functionalities for ERF creation.

* Summary
    * Refactor the existing OpenSHA codebase into a lightweight library, which can be used to provide these core functionalities


Back to [[Blue prints|BluePrints]]