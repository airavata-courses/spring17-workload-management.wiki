# Project Theme 3: Distributed Workload Management
## Problem Statement

Under this theme we are possibly trying to find a solution to the issue of managing distributed workload in Apache Airavata.
With a distributed workload, what matters most is end-to-end throughput and latency through the entire system, and how resources are efficiently and fairly shared among different applications. 

## Possible Solutions     
We started our discussions initially on state-full vs state-less architecture to solve the problem. Later, we discussed the centralized vs decentralized architectures. I was more inclined towards having a decentralized architecture as a centralized workflow would mean a single point of failure. Each architecture has its own pros and cons. It was a tradeoff between a centralized workflow vs dependent microservices. We had our discussions on the Apache Airavata mailing list and these discussions helped us reach a final conclusion of having a centralized architecture with a highly available orchestrator.   
Our final architecture makes all our tasks independent of each other and store the workflow logic in a centralized orchestrator (maybe graph database) which would be made highly available.      
We have made a wiki for each of these solutions with detailed explainations:   
    
* Proof-of-Concept Example : [Wiki link](https://github.com/airavata-courses/spring17-workload-management/wiki/Test-Example-&-Possible-Solutions)
* A state-full design : [Wiki link](https://github.com/airavata-courses/spring17-workload-management/wiki/1.-A-state-full-design-for-workload-management)
* A state-less design : [Wiki link](https://github.com/airavata-courses/spring17-workload-management/wiki/2.-A-state-less-design-for-workload-management)
* A centralized, Apache Mesos inspired design [Final]: [Wiki link](https://github.com/airavata-courses/spring17-workload-management/wiki/%5BFinal%5D-Centralized-architecture-for-workload-management)
* [KB] Messaging infrastructures : [Wiki link](https://github.com/airavata-courses/spring17-workload-management/wiki/Messaging-infrastructures)     

## Solution Evaluations    
We have created a wiki page for each of the solutions we discussed. The wiki pages will have detailed study of each of the solutions. The dev list and our class contributions significantly helped us reach this solution.

## Conclusion
The final architecture is motivated from an understanding of the Aurora/Mesos architecture, and how they function.
This architecture is loosely coupled, highly available and scablable which includes all our requirements.

## My Discussions on the Apache Airavata Developer List
Centralized vs Decentralized design: [Wiki link](http://mail-archives.apache.org/mod_mbox/airavata-dev/201702.mbox/%3C1486540778191.46077%40indiana.edu%3E)    
Suggested Messaging Architectures: [Wiki link](http://mail-archives.apache.org/mod_mbox/airavata-dev/201702.mbox/%3C1486103917127.67213%40indiana.edu%3E)

