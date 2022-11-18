Service Bus also has advanced features that enable you to solve more complex messaging problems. They are as follows:

* [Scheduled Delivery](https://github.com/NeoSOFT-Technologies/azure-service-bus-poc/wiki/Features#Scheduled-Delivery)
* [Dead-Lettering](https://github.com/NeoSOFT-Technologies/azure-service-bus-poc/wiki/Features#Dead-Lettering)
* [Filtering](https://github.com/NeoSOFT-Technologies/azure-service-bus-poc/wiki/Features#Filtering)
* [Duplicate Detection](https://github.com/NeoSOFT-Technologies/azure-service-bus-poc/wiki/Features#Duplicate-Detection)
* [Auto-Delete On Idle](https://github.com/NeoSOFT-Technologies/azure-service-bus-poc/wiki/Features#Auto-Delete-On-Idle)


### Scheduled Delivery
In messaging, you can send a message to a queue or topic for **delayed processing**. Those messages are called **scheduled messages**.

Unlike regular messages, scheduled messages don’t appear in the queue until the defined enqueue time. For example, you can schedule a message at 12 pm and send it to a queue at 10 pm. The message will be invisible for consumers until 12 pm. It will be appended to the queue as a new message at 12 pm.

**Benefits and practical use cases:**

Message scheduling is helpful when you want to postpone non-critical yet essential workloads to a later point in time. Then consumers can pick them up after peak hours.

**_For example, you can delay email sending tasks until midnight to save the computational capacity of consumers._**

In order to implement this, we need to _comment SendSync method and call ScheduleMessageAsync_ which expects a message and schedule time.

```bash
 DateTimeOffset scheduleTime = DateTime.UtcNow.AddMinutes(2);
 await queueClient.ScheduleMessageAsync(message, scheduleTime);
```


### Dead-Lettering

Every Service Bus Queue will have a secondary sub-queue called **Dead-letter Queues to hold the messages that cannot be delivered to any receiver, or messages that cannot be processed further**. If the receiver has not consumed, the messages with exceptions or errors will automatically be moved to the Dead-letter Queue.
The dead-letter queue doesn't need to be explicitly created and can't be deleted or managed independent.

It helps to:

* Move the wrong messages to a separate Queue, avoiding the regular Service Bus Queue/Topic to be full of messages that will never be processed.
* Prevent message loss, as any Service Bus message that cannot be delivered will be collected and stored in the Dead-lettered Queues.

In order to implement Dead-Lettering, we need to enable this while creating queue or topic.

![Dead-Lettering1](https://user-images.githubusercontent.com/80381121/202647012-a68c10aa-1fbc-4b7f-8984-f60c318866f0.png)

We can see the Dead-Lettered message like below;

![Dead-Lettering2](https://user-images.githubusercontent.com/80381121/202647013-7d27ea36-813d-4612-bdf5-7c072278e0e3.png)

**In order to read the messages from the Dead-letter queue** for analyzing purposes, you just need to change the queue name as below:

```bash
const string queueName = "projectqueue/$DeadLetterQueue";
```

**Reasons for Service Bus Message Dead-lettering:**

* The receiver is unavailable for a specific duration due to unexpected downtimes.
* There might be communication failure, being not able to identify the receiver.
* Sometimes the receiver would forcefully dead letter a message.
* Error in the message payload or some system issues.
* Message not being picked for processing before the time to live is expired.
* Message processing errors due to exceeding the Maximum delivery count, Header Size, Maximum transfer hop count, etc.


### Filtering

**Subscribers can define which messages they want to receive from a topic.** These messages are specified in the form of one or more [named subscription rules](https://learn.microsoft.com/en-us/azure/service-bus-messaging/topic-filters). For each matching rule condition, the subscription produces a copy of the message, which may be differently annotated for each matching rule.

**Service Bus supports three filter conditions:**
1. **_SQL Filters_** : A SqlFilter holds a SQL-like conditional expression that is evaluated in the broker against the arriving messages' user-defined properties and system properties.

![Filter2](https://user-images.githubusercontent.com/80381121/202647044-3f774362-368c-46d7-94e0-66e51df6651f.png)


2. **_Boolean filters_** : The TrueFilter and FalseFilter either **cause all arriving messages (true) or none of the arriving messages (false)** to be selected for the subscription. These two filters derive from the SQL filter.

![Filter1](https://user-images.githubusercontent.com/80381121/202647028-86bd0c5b-888c-4c48-bf63-c757ddd268b5.png)


3. **_Correlation Filters_** : A CorrelationFilter holds a set of conditions that are matched against one or more of an arriving message's user and system properties.
![Filter3](https://user-images.githubusercontent.com/80381121/202647046-57de8583-51fb-400f-b3bf-0ae7b4dea6fc.png)


### Duplicate Detection

When you enable duplicate detection for a queue or topic, Azure Service Bus keeps a history of all messages sent to the queue or topic for a configure amount of time. During that interval, your queue or topic won't store any duplicate messages. **Enabling this property guarantees exactly once delivery over a user-defined span of time**.

In order to implement Duplicate Detection, we need to enable this while creating queue or topic and set the required time.

![Duplicate-Detection](https://user-images.githubusercontent.com/80381121/202647017-356ae5b1-82f7-4dd3-8238-b675006d6e31.png)

### Auto-Delete On Idle

**Auto-delete on idle** enables you to specify an **idle interval** after which the **queue is automatically deleted**. The interval is reset when there is traffic on the queue. The _minimum duration is 5 minutes_.

In order to implement Auto-Delete On Idle, we need to enable this while creating queue/topic or can set like below;

![Auto-Delete1](https://user-images.githubusercontent.com/80381121/202647008-0bafca0d-a048-4137-9e41-9474fdbd196d.png)

Fill the duration as required.
![Auto-Delete2](https://user-images.githubusercontent.com/80381121/202647010-36692b28-27f5-42d1-bb59-fbef9b57d34a.png)




