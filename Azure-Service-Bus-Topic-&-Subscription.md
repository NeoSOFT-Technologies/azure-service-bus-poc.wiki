### Description

A queue allows processing of a message by a single consumer. In contrast to queues, **topics and subscriptions provide a one-to-many form of communication in a publish and subscribe pattern**. It's useful for scaling to large numbers of recipients. Each published message is made available to each subscription registered with the topic.

Publisher sends a message to a topic and one or more subscribers receive a copy of the message, depending on filter rules set on these subscriptions. The subscriptions can use additional **filters to restrict the messages** that they want to receive. Publishers send messages to a topic in the same way that they send messages to a queue. But, consumers don't receive messages directly from the topic. Instead, consumers receive messages from subscriptions of the topic. 

A topic subscription resembles a virtual queue that receives copies of the messages that are sent to the topic. Consumers receive messages from a subscription identically to the way they receive messages from a queue.


![Topics](https://user-images.githubusercontent.com/80381121/202088548-e39144ba-91b1-4a41-84e4-4b8504457f67.png)


**_While a queue is often used for point-to-point communication, topics are useful in publish/subscribe scenarios._**
