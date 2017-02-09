# A centralized - Apache Mesos-Aurora Inspired - Architecture

## The idea/motivation
* This idea has been motivated from an understanding of the Aurora/Mesos architecture, and how they function. We have the orchestrator (will eventually be HA using zookeeper), which will centrally maintain the state of an experiment – in short the status of the tasks it composes. Based on the type of job request, it will fetch the task execution DAG – this DAG will be made pre-available to the orchestrator via a graph database (debatable), and this DAG is nothing but a definition of sequence of tasks needed for that experiment (not the implementation of tasks).
 
* There is a scheduler which will receive a task execution request from the orchestrator, and decide which worker will be executing it. each worker here will be analogous to the current Airavata GFAC module which executes the task. We can think of the worker to be a collection of implementations of different tasks. Eg: W1, W2, W3 in figure above will have code to execute tasks A, B, C, D.

## Architecture design
![centralized architecture](https://iu.box.com/shared/static/3u5uonuuovd6vor49092qdghrl0djvpa.jpg)

## Concerns & Solutions
There are 2 concerns which arise here:
* How does the scheduler know/decide which worker to pass on the task execution to?
* How do we upgrade a worker, say with a new task ‘E’ implementation, in such a manner that if something goes wrong with code for ‘E’, the entire worker node should not fail? In short, avoid regression testing the entire worker module.

To address the first problem, I suggest we use a paradigm similar to how Aurora agents (workers) report available capabilities to the Aurora master (scheduler). In Aurora, the slave nodes constantly report back to the master how much processing power they have; and accordingly, the master decides which slave to pass a new job request to. In our case, we can have the workers advertise to the scheduler which tasks they are capable of executing and the scheduler acts accordingly.
 
To address the second concern, I suggest we have the task implementations bundled in separate JARs, so that if there is a problem with one task the others don’t get affected and can be “repaired” without impacting other existing tasks impls. There might be better ways to do this, but this is what I could think of right now.
 
As mentioned before, adding a new task implementation – which will need upgrades to all workers will be easy and hassle-free as each worker will report back to the scheduler their capability to handle that new task, as and when upgrade finishes (incremental upgrade). Having a custom scheduler also provides us other benefits such as:
* Handling corner cases – eg: task execution on one worker fails (for some unforeseen reason), then the scheduler can retry it on a different worker.
* Prioritize experiments – scheduler higher priority experiments before normal priority ones (I just made this one up).

## Benefits
This design has the following benefits:
* Loosely coupled, independent micro-services.
* Inherently scalable in nature.
* Highly available, and consistent architecture.
* Supports incremental upgrade, without the risk of breaking any existing implementation while doing so.
* Ability to add/remove tasks in a DAG, and also add new task implementations (abstraction).
* Custom scheduler provides us greater flexibility (see below).
