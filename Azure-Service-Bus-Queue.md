### Description

**Azure Service Bus Queue** provides a brokered messaging infrastructure, which is designed to integrate applications or application components.
Messages are sent to and received from queues. Queues enable you to store messages until the receiving application is available to receive and process them.

This service offers **FIFO message delivery** to one or more competing consumers means where the process / request which is received first will be processed first. A key benefit of using queues is to **the producers (senders) and consumers (receivers) don’t have to send and receive messages at the same time**. Furthermore, the producer doesn’t have to wait for a reply from the consumer to continue to process and send messages.