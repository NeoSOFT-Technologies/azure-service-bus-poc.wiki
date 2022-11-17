### Description

A queue allows processing of a message by a single consumer. In contrast to queues, **topics and subscriptions provide a one-to-many form of communication in a publish and subscribe pattern**. It's useful for scaling to large numbers of recipients. Each published message is made available to each subscription registered with the topic.

Publisher sends a message to a topic and one or more subscribers receive a copy of the message, depending on filter rules set on these subscriptions. The subscriptions can use additional **filters to restrict the messages** that they want to receive. Publishers send messages to a topic in the same way that they send messages to a queue. But, consumers don't receive messages directly from the topic. Instead, consumers receive messages from subscriptions of the topic. 

A topic subscription resembles a virtual queue that receives copies of the messages that are sent to the topic. Consumers receive messages from a subscription identically to the way they receive messages from a queue.

![Topics](https://user-images.githubusercontent.com/80381121/202193388-88c2aeda-d6f9-4eac-b56d-e4d77f0da1dc.png)


**_While a queue is often used for point-to-point communication, topics are useful in publish/subscribe scenarios._**

**_Steps to Create Service Bus Topis & Subscription_**

**Step 1:** Create Service Bus on Azure.

 _Click on AllService and then click Integration and select Service Bus._
![ServiceBus](https://user-images.githubusercontent.com/87525401/202097154-d7bc165f-2bf1-4d22-819f-b9f1c16d0fc9.png)

 _Fill in the details and Click create._
![ServiceBusDetails](https://user-images.githubusercontent.com/87525401/202099302-b903e4bf-4b6e-4bc6-b5be-aa4ed130c477.PNG)

**Step 2:** Click on Topics and create a Topic.

![Topic1](https://user-images.githubusercontent.com/80381121/202193475-64a3650f-f6d7-4521-b606-3c427f4a2f46.png)

**Step 3:** Click on your topic name and in that create on Subscription to create it.

![Subscription1](https://user-images.githubusercontent.com/80381121/202195429-b5114668-7806-458b-b49f-686c1d8481bd.png)

_Fill the Subscription name and create a Subscription._
![Subscription2](https://user-images.githubusercontent.com/80381121/202195459-77547deb-17ce-4e26-9f22-95347b91f661.png)

#### Demo Video

[![thumbnail](https://user-images.githubusercontent.com/92291258/201840320-4d580f67-ebe5-4c51-aaa2-d812a6996517.png)](https://user-images.githubusercontent.com/80381121/202369797-dd289393-e1c9-4a3e-8e35-e18b662b8655.mp4
)