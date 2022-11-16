### Description

**Azure Service Bus Queue** provides a brokered messaging infrastructure, which is designed to integrate applications or application components.
Messages are sent to and received from queues. Queues enable you to store messages until the receiving application is available to receive and process them.

This service offers **FIFO message delivery** to one or more competing consumers means where the process / request which is received first will be processed first. A key benefit of using queues is to **the producers (senders) and consumers (receivers) don’t have to send and receive messages at the same time**. Furthermore, the producer doesn’t have to wait for a reply from the consumer to continue to process and send messages.

![ServiceBusQueue](https://user-images.githubusercontent.com/87525401/202092806-22c2f72c-0cfa-484e-b534-7a00c43e4b9a.png)


**_Steps to Create Service Bus Queue_**

**Step 1:** Create Service Bus on Azure.

 _Click on AllService and then click Integration and select Service Bus._
![ServiceBus](https://user-images.githubusercontent.com/87525401/202097154-d7bc165f-2bf1-4d22-819f-b9f1c16d0fc9.png)

 _Fill in the details and Click create._
![ServiceBusDetails](https://user-images.githubusercontent.com/87525401/202099302-b903e4bf-4b6e-4bc6-b5be-aa4ed130c477.PNG)

**Step 2:** Click on Queue and create a queue.

![QueueServiceBus](https://user-images.githubusercontent.com/87525401/202100538-92d51141-3b5b-4613-8390-e8cd100f49a3.png)


**Here is the Demo.**

[![thumbnail](https://user-images.githubusercontent.com/92291258/201840320-4d580f67-ebe5-4c51-aaa2-d812a6996517.png)](https://user-images.githubusercontent.com/87525401/202156320-21c429ef-73cc-457f-807e-d71d011a9aff.mp4)
