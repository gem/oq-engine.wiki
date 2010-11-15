First step in the calculation of probabilistic seismic hazard is the creation of an Earthquake Rupture Forecast (ERF) i.e. a list of all the possible ruptures - with an associated probability of occurrence in a given time span - occurring on all the seismic sources considered in a given analysis.  

OpenQuake creates the ERF using information contained in one input file and formatted according to a unified PSHA input data model (defined in the course of GEM1 - the GEM kick-off project [[http://www.globalquakemodel.org/gem1]]) currently supporting four types of seismic sources. In particular, for each source type, a set of parameters specifies the data necessary to create a Seismic Source instance and successively calculate the comprehensive set of ruptures with their probability of occurrence.

The Seismic Sources currently supported by OpenQuake are:

* Area sources
* Grid sources
* Fault sources
    * Simple geometry
    * Complex geometry 


[[Notes | http://opengem.plansthis.com/6]] 

* Assumptions
    * The stochastic event set generator requires ERF. 
    * Logic trees are used to to create ERF.
    * Ground Motion Fields (GMF) calculator requires a stochastic event set.

* Design

Still needed

* User stories:
    * Create example input files to test CLI (e.g. input to engine).
    * Compute ground-motion PMF from Hazard Curves.
    * Add Intensity Prediction Equation for active shallow zones.
    * Add CLI for the hazard component of the engine. 
    * Add Intensity Prediction Equation for subduction zones.
    * Modify config to accept a list of macro-seismic intensities, with type. (E.g, MMI at [5.0, 6.0, 7.0, 8.0] ).
    * Add Intensity Prediction Equation for stable continental regions.
    * Implement a non-threaded launch of multiple hazard calculator instances.
    * Refactor hazard curve interpolation calc to use multiple PE levels.
    * Add CLI flags to save diff. kinds of PMF (mean, median, fractiles).
    * [Optimize] Compute hazard curves by iterating sources instead of points.

* Suggested Implementation
