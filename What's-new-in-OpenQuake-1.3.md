Here are the novelties of the forthcoming release of the OpenQuake Engine, as compared to the latest stable release, 1.2.

1. We have a new hazard calculator, which can be invoked by setting in the job.ini file

   `calculation_mode = classical_tiling`

This calculators is the same as the classical calculator (i.e. you will get the same numbers) but
instead of considering all the hazard sites at once, it splits them in tiles and compute the
hazard curves for each tile sequentially. The intended usage is for very large calculations
that exceed the available memory. It is especially convenient when you have very large logic trees
and you are interested only in the statistics (i.e. mean curves and quantile curves). In that case you should use it with the option `individual_curves=false`. Notice that this calculator is still in an experimental stage and at the moment is does not support UHS curves. Hazard maps and hazard curves are supported, instead.

2. We have a new risk calculator, which can be invoked by setting in the job.ini file

   `calculation_mode = classical_damage`

This calculator is able to compute the damage distribution for each asset starting from the hazard curves produced by the classical (or classical_tiling) calculator and a set of fragility functions. Also this calculator should be considered in experimental stage.

3. A lot of functionality has been ported from the engine to oq-lite, i.e. a lite version of the engine
that does not depend on PostgreSQL/PostGIS/Django nor from RabbitMQ/Celery. This version is much easier to install than the regular engine and it is meant for small/medium computation that do not require a cluster.

Currently the following calculators have been ported (all are to be intended as experimental):

1. classical hazard
2. event based hazard
3. scenario hazard
4. classical risk
5. scenario damage
6. classical damage

Others will be ported in the near future.