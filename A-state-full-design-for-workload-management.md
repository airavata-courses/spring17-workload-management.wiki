# A state-full design for workload management

![a state-full design](https://iu.box.com/shared/static/e9nufc7cnktpo0we3e2w96o4j02hz4wl.png)

Here each communication between micro-services could be via RPC or Messaging (eg: RabbitMQ). This approach has inherent pros and cons.   
No distributed system is safe from network failures. The key is to make wise decision in choosing between consistency and availability.   
This approach gives better control over consistency, obvious disadvantage is that if any micro-service is down, then the system availability is at stake. In this test example, we can see that Microservice-A coordinates the work and maintains the state information.   
