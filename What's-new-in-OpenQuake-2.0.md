The difference in OpenQuake 2.0 is mostly in the performance of the hazard calculators.
They are *much* faster, sometimes several order of magnitudes faster. 

The changes which are not compatible with the past [are listed here](https://github.com/gem/oq-engine/wiki/Changes-between-OpenQuake-1.0-and-2.0).
Moreover a few new features have been added.

1. it is possible to avoid saving the individual hazard curves. This is useful for people working
   with large logic trees and interested only in the mean curves and/or on the quantile curves.
   Such users should set the configuration parameter `individual_curves=false` in the `job.ini`
   configuration file.

2. If you computed the hazard at the points specified by an exposure file, later risk calculations
   do not need to reimport the exposure. This is a significant improvement for large exposures.
   In practice, if the parameter `exposure_file` is specified in the `job_hazard.ini` file, you
   should removed it from the `job_risk.ini` file, otherwise it will be reimported.

3. An optimization has been added for the case where the hazard is known at the sites of the exposure.
   In that case the hazard data can be extracted directly without geospatial queries and the risk
   calculation is faster.