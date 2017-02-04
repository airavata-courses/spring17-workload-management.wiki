# A state-less design for workload management

![a state-less design](https://iu.box.com/shared/static/zg61t0912l1su6c0ecd8ow43o692qosu.png)

This is a purely asynchronous approach - to associate message-queues with each micro-service, where each micro-service performs it’s task, submits a request (message on bus) to the next micro-service, and continues to process more requests. This ensures more availability, and perhaps we might need to handle corner cases for failures such as message broker down, or message loss, etc.