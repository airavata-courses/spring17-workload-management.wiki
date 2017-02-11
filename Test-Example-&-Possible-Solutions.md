# A simple test example for design discussions

On the face of it, any discussion on workload distribution between micro-services resonates with the topic of micro-services communication. There does exist some sort of correlation between micro-services communication and it’s impact on how that micro-services perform the work/task assigned under those circumstances. The goal is to make sure we have maximum independence between micro-services, and investigate the workflow pattern in which these micro-services will operate such that we can find the right balance between availability & consistency. 

Again, from our preliminary analysis we can assert that these solutions may not be generic and the specific use-case will have a big decisive role. To fuel our analysis on the right design, we need an example, on which we can base our discussions. Say we have the following 4 micro-services, which each perform a specific task as mentioned in the box.

## Test example: 4 micro-services

![test example for discussing workload management](https://iu.box.com/shared/static/liwczahloyyypvckqyywrlyynmbg45ju.png)

* Microservice-A: A typical gateway middleware micro-service, which will receive job submission requests - either via an API client, or UI.
* Microservice-B: A micro-service which performs data staging, i.e. performs file transfer to/from the cloud. These could be input files needed for a job to execute, directories per job, etc.
* Microservice-C: A micro-service which submits the job to appropriate endpoint, eg: an HPC cluster, or Mesos. This micro-service also monitors the job for completion or failure.
* Microservice-D: Micro-service to fetches the generated job output file. This could also be the error file if job fails.

_These micro-services are just for demonstration purposes, and solely used for discussions related to workload distribution_
## Possible design solutions

The problem is how to make each micro-service work independently with concrete distributed communication infrastructure. We can think of it as a workflow where each micro-service does it's part of work and communicates the output. The next underlying micro-service identifies and picks up that output and takes it further towards the final outcome. The crux here is, none of the micro-services need to worry about other micro-services in a pipeline. 

As of now the options we are exploring are:
1. A state-full design (synchronous/asynchronous)
2. A state-less design (asynchronous)

## A state-full design for workload distribution

We discuss this design and it's impact - with pros and cons in a separate Wiki page [here](https://github.com/airavata-courses/spring17-workload-management/wiki/1.-A-state-full-design-for-workload-management)

## A state-less design for workload distribution

We discuss this design and it's impact - with pros and cons in a separate Wiki page [here](https://github.com/airavata-courses/spring17-workload-management/wiki/2.-A-state-less-design-for-workload-management)

## A centralized, Apache Mesos/Aurora inspired architecture

We discuss this design and it's impact - with pros and cons in a separate Wiki page [here](https://github.com/airavata-courses/spring17-workload-management/wiki/%5BFinal%5D-Centralized-architecture-for-workload-management)
