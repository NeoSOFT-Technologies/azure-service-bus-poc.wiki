Service Bus also has advanced features that enable you to solve more complex messaging problems. They are as follows:

* [Scheduled Delivery](https://github.com/NeoSOFT-Technologies/azure-service-bus-poc/wiki/Features)
* [Dead-lettering](https://github.com/NeoSOFT-Technologies/azure-service-bus-poc/wiki)
* [Transactional processing](https://github.com/NeoSOFT-Technologies/azure-service-bus-poc/wiki)
* [Message ordering](https://github.com/NeoSOFT-Technologies/azure-service-bus-poc/wiki)
* [Expiration (TTL)](https://github.com/NeoSOFT-Technologies/azure-service-bus-poc/wiki)
* [Duplicate detection](https://github.com/NeoSOFT-Technologies/azure-service-bus-poc/wiki)
* [Deferring](https://github.com/NeoSOFT-Technologies/azure-service-bus-poc/wiki)
* [Pub/Sub](https://github.com/NeoSOFT-Technologies/azure-service-bus-poc/wiki)


### Scheduled Delivery
In messaging, you can send a message to a queue or topic for **delayed processing**. Those messages are called **scheduled messages**.

Unlike regular messages, scheduled messages don’t appear in the queue until the defined enqueue time. For example, you can schedule a message at 12 pm and send it to a queue at 10 pm. The message will be invisible for consumers until 12 pm. It will be appended to the queue as a new message at 12 pm.

**Benefits and practical use cases:**

Message scheduling is helpful when you want to postpone non-critical yet essential workloads to a later point in time. Then consumers can pick them up after peak hours.

**_For example, you can delay email sending tasks until midnight to save the computational capacity of consumers._**

