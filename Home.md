# Project Theme 3: Distributed Workload Management

_Welcome to the wiki for discussions related to **distributed workload management**!_

Theme 3 focuses on finding possible solutions to the issue of managing workloads in a distributed environment with a micro-services based architecture, with emphasis on how these would benefit *Apache Airavata*. This leads to finding the best way that different micro-services (eg: Airavata micro-services) should communicate and distribute work, in such a way that:

1. We maintain the ability to scale these micro-services whenever needed (autoscale perhaps?).
2. The architecture achieves fault tolerance.
3. We can deploy these micro-services independently, or better in a containerized manner – keeping in mind the ability to use devops for deployment.

**Work distribution capabilities** ([reference](http://courses.airavata.org/projects.html))
* Decoupling
* Impedance mismatch
* Scaling, Elasticity
* Fault Tolerance (Resilience)
* Asynchronous Communications 

**Work distribution patterns** ([reference](http://courses.airavata.org/slides/CS649-Spring17-Distributed-Workload.pdf))
* Independently deployable and fully contained
* Design for automation
* Design for Failure
* Auto-Scaling
  * Circuit Breaker pattern
  * Timeouts 

**Pragmatic Concerns** ([reference](http://courses.airavata.org/slides/CS649-Spring17-Distributed-Workload.pdf))
* Business logic should be stateless.
* Data Caching becomes important.
* Contributor on-boarding is important.
* Developers are “humans”
  * Make learning, development, testing IDE compatibility and deployment seamless so they can have some life.