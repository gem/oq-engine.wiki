A logic tree structure allows the definition of epistemic uncertainties. Two approaches are provided to process logic trees:

* **MONTE CARLO**: seismogenic source models and ground motion prediction equations are obtained by randomly sampling the branching levels of the logic tree. Uncertainties defined for specific parameters can be defined as correlated (that is apply in the same way to all the sources for which the parameter is defined) or uncorrelated (that is apply indipendenlty to each single source for which the parameter is defined).

* **DETERMINISTIC**: seismogenic source models and ground motion prediction equations are derived for each logic tree end-branch. Uncertainties defined for specific parameters are assumed correlated.

The MONTE CARLO approach allows the treatment of complex logic trees, where the number of end-branch models is large and therefore calculation for each end-branch model is unfeasible, and inclusion of uncorrelated uncertainties, which require random sampling of uncertainty values. The DETERMINISTIC approach can be used instead for simple logic trees, where the number of end-branch models is limited, and that consider only correlated uncertainties.

[[Notes | http://opengem.plansthis.com/9]] 

* Assumptions

* Design

* User stories

* Suggested Implementation


Back to [[Blue prints|BluePrints]]