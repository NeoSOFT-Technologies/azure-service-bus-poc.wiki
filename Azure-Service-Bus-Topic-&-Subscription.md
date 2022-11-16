### Description

A queue allows processing of a message by a single consumer. In contrast to queues, **topics and subscriptions provide a one-to-many form of communication in a publish and subscribe pattern**. It's useful for scaling to large numbers of recipients. Each published message is made available to each subscription registered with the topic.

Publisher sends a message to a topic and one or more subscribers receive a copy of the message, depending on filter rules set on these subscriptions. The subscriptions can use additional **filters to restrict the messages** that they want to receive. Publishers send messages to a topic in the same way that they send messages to a queue. But, consumers don't receive messages directly from the topic. Instead, consumers receive messages from subscriptions of the topic. 

A topic subscription resembles a virtual queue that receives copies of the messages that are sent to the topic. Consumers receive messages from a subscription identically to the way they receive messages from a queue.


![Topics](https://user-images.githubusercontent.com/80381121/202088548-e39144ba-91b1-4a41-84e4-4b8504457f67.png)


**_While a queue is often used for point-to-point communication, topics are useful in publish/subscribe scenarios._**

**_Steps to Create Service Bus Topis & Subscription_**

**Step 1:** Create Service Bus on Azure.

 _Click on AllService and then click Integration and select Service Bus._
![ServiceBus](https://user-images.githubusercontent.com/87525401/202097154-d7bc165f-2bf1-4d22-819f-b9f1c16d0fc9.png)

 _Fill in the details and Click create._
![ServiceBusDetails](https://user-images.githubusercontent.com/87525401/202099302-b903e4bf-4b6e-4bc6-b5be-aa4ed130c477.PNG)

**Step 2:** Click on Queue and create a queue.

![QueueServiceBus](https://user-images.githubusercontent.com/87525401/202100538-92d51141-3b5b-4613-8390-e8cd100f49a3.png)
