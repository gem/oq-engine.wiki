The GEM Risk calculator is intended to compute probabilistic event based assessment: using set of ground motion fields (generated through stochastic event set) the risk engine is capable of computing losses per asset and/or the aggregated loss since in this approach it is possible to take into consideration the spatial correlation of the ground motion.

[[Notes | http://opengem.plansthis.com/13]] 

* Assumptions
    * The required Hazard output component is in place.

* Design


* User stories:
    * Port risk engine to Python - Framework.
    * Port risk engine to Python - Loss Curve Calculations.
    * Calculate PO from PE for loss and loss ratio curves.
    * Compute mean loss ratios using one ground motion field.
    * Compute cumulative histogram based on a set of loss ratios for each location.
    * Compute the exceedance rate of a set of loss ratios given a set of cumulative histograms.
    * Compute the loss ratio and loss curve against a set of exceedance rates.
    * Aggregate a set of cumulative histograms.
    * Add CLI flags for probabilistic event-based risk calculation.
    * Compute mean loss / loss ratio map in probabilistic assessment.

* Suggested Implementation
