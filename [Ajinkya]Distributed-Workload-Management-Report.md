# Project Submission 1 Theme 3 - Distributed Workload Management
## Problem Statement
The motivation for this came from possible enhancements in Apache Airavata. We are tying to address and possibly come up with solution for distributed workload management. This is a hot button concern in distributed environment and there isn't any one solution, we need to come up with own solution based on application need. The crux is how micro-services communicate and work with each other? sounds easy? but it gets convoluted as we think through different building blocks and their boundaries.([reference](https://github.com/airavata-courses/spring17-workload-management/wiki))  
## Possible Solutions
As I said there isn't any trademark solution, each has its own pros and cons. Even though it is designed considering Apache Airavata, we have tried to keep it as generic as possible.   
We had to go through quite a few iterations to come up with this solution. There is huge chuck of possible solutions, we tried which best suit are requirements.   
First, we started with state-full vs state-less design and obvious inclination was always towards state-less. This design decisions motivated us to think trough centralized vs decentralized architecture.   
Still, there are quite a few implementation based concerns we are yet to address like which messaging infrastructure will best serve the need.  
 
Here are the pages which explain all of this in detail, 
* A state-full design : [reference](https://github.com/airavata-courses/spring17-workload-management/wiki/1.-A-state-full-design-for-workload-management)
* A state-less design : [reference](https://github.com/airavata-courses/spring17-workload-management/wiki/2.-A-state-less-design-for-workload-management)
* Final Design : [reference](https://github.com/airavata-courses/spring17-workload-management/wiki/%5BFinal%5D-Centralized-architecture-for-workload-management)
* Messaging infrastructures : [reference](https://github.com/airavata-courses/spring17-workload-management/wiki/Messaging-infrastructures)   

## Solution Evaluations   
Above WiKi links best explains each solution and its pros and cons. Thanks to dev@airavata.apache.org and class discussions We have been able to come towards the architectural consensus.   
## Conclusion
As we have decided to move ahead with [final design](https://github.com/airavata-courses/spring17-workload-management/wiki/%5BFinal%5D-Centralized-architecture-for-workload-management), we are building POC to uncover possible corner cases. During this we shall need to evaluate and take critical implementation decisions, any suggestions regarding messaging infrastructure, communication models would be very helpful. 
## Discussions on the Apache Airavata Developer List   
Below are the links to dev@airavata.apache.org discussions,   
* Clearing doubts regarding term workload distribution and evaluating designs based on CAP : [LINK](http://mail-archives.apache.org/mod_mbox/airavata-dev/201702.mbox/%3CCAOhYq0tQo8nry0PDYVy5pRhh-MQn8TdU%2BeQWYv2iWZ_XZr211Q%40mail.gmail.com%3E)
* Answering implementation and CD/CI concerns  : [LINK](http://mail-archives.apache.org/mod_mbox/airavata-dev/201702.mbox/%3CCAOhYq0twGd6-LH9am323Ex1qyhLewWQ9%3D%2Bu4e2YtORG5Xzzvcw%40mail.gmail.com%3E)
   