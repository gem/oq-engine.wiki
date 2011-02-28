Given the amount of data we are going to handle at GEM, our software must be able to scale across a large amount of computational resources. To achieve this, we built OpenQuake on top of some key concepts: we store our results into a distributed key-value store system, called [Redis](http://code.google.com/p/redis/), and we split the computational process into a set of tasks than can be distributed and executed across serveral remote machines. This job is done by a library called [Celery](http://celeryproject.org/).

The goal is being able to scale 1) on the amount of space we need to store the results 2) on the amount of power we need to speed up the overall computation. Below find an overview of the system architecture:
![System Architecture](http://openquake.wpengine.com/wp-content/uploads/2010/12/OpenQuake-architecture.png)

