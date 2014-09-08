The difference in OpenQuake 2.0 is mostly in the performance of the hazard calculators.
They are *much* faster, sometimes several order of magnitudes faster. 

The changes which are not compatible with the past [are listed here](https://github.com/gem/oq-engine/wiki/Changes-between-OpenQuake-1.0-and-2.0).
Moreover a few new features have been added.

1. it is possible to avoid saving the individual hazard curves. This is useful for people working
   with large logic trees and interested only in the mean curves and/or on the quantile curves.
   Such users should set the configuration parameter `individual_curves=false` in the `job.ini`
   configuration file.