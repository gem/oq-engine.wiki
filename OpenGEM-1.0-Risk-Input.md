The Risk input encompasses four sub sets: set of ground motion fields (GMF), ground motion probability mass functions, discrete vulnerability functions and exposure portfolios. 

[[Notes | http://opengem.plansthis.com/9]] 

* Assumptions
    * The Hazard engine is able to produce the required components, and their parameters are defined.
    * The required components are in an acceptable nrml format.

* Design

This design proposes four components set of ground motion fields (GMF), probability mass functions, discrete vulnerability functions and exposure portfolios. 

* User stories:
    * Add support for input of assets contained in portfolios/gridded files.
    * Add support for input of vulnerability functions (XML).
    * Create the portfolio of assets xml file for Los Angeles.
    * Save stochastic event set + ground motion field calculation results to memcached.
    * Write parser to read shakemap(s).
    

* Suggested Implementation

