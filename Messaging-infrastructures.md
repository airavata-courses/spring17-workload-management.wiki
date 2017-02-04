Messaging is a key strategy employed in many distributed environments. Message queuing is ideally suited to performing asynchronous operations. A sender can post a message to a queue, but it does not have to wait while the message is retrieved and processed. A sender and receiver do not even have to be running concurrently.

With message queuing there can be 2 possible scenarios:   
1.     ​Sending and receiving messages using a **single message queue**    
2.     **Sharing a message queue** between many senders and receivers  

​When a message is retrieved, it is removed from the queue. A message queue may also support message peeking. This mechanism can be useful if several receivers are retrieving messages from the same queue, but each receiver only wishes to handle specific messages. The receiver can examine the message it has peeked, and decide whether to retrieve the message (which removes it from the queue) or leave it on the queue for another receiver to handle.

A few basic message queuing patterns are:   
1.     **One-way messaging:** The sender simply posts a message to the queue in the expectation that a receiver will        retrieve it and process it at some point.   
2.     **Request/response messaging:** In this pattern a sender posts a message to a queue and expects a response from the receiver. The sender can resend if the message is not delivered. This pattern typically requires some form of correlation to enable the sender to determine which response message corresponds to which request sent to the receiver.   
3.     **Broadcast messaging:** In this pattern a sender posts a message to a queue, and multiple receivers can read a copy of the message. This pattern depends on the message queue being able to disseminate the same message to multiple receivers. There is a queue to which the senders can post messages that include metadata in the form of attributes. Each receiver can create a subscription to the queue, specifying a filter that examines the values of message attributes. Any messages posted to the queue with attribute values that match the filter are automatically forwarded to that subscription.  

A solution based on asynchronous messaging might need to address a number of concerns:  

**Message ordering, Message grouping:** Process messages either in the order they are posted or in a specific order based on priority. Also, there may be occasions when it is difficult to eliminate dependencies, and it may be necessary to group messages together so that they are all handled by the same receiver.   
**Idempotency:** Ideally the message processing logic in a receiver should be idempotent so that, if the work performed is repeated, this repetition does not change the state of the system.   
**Repeated messages:** Some message queuing systems implement duplicate message detection and removal based on message IDs   
**Poison messages:** A poison message is a message that cannot be handled, often because it is malformed or contains unexpected information.    
**Message expiration:** A message might have a limited lifetime, and if it is not processed within this period it might no longer be relevant and should be discarded.     
**Message scheduling:** A message might be temporarily embargoed and should not be processed until a specific date and time. The message should not be available to a receiver until this time.