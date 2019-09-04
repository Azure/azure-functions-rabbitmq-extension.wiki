Shown here are samples that are a bit more extensive than the ones shown in the repository readme.

## Output Binding Samples

We support several types with this output binding. Messages in RabbitMQ are usually processed as bytes, so we can bind to either byte[], string, or POCO. Some examples are shown below.

### Object
``` C#
public static void TimerTrigger_PocoOutput(
    [TimerTrigger("00:01")] TimerInfo timer,
    [RabbitMQ(
        Hostname = "localhost",
        QueueName = "queue")] out TestClass outputMessage)
{
    outputMessage = new TestClass(1, 1);
    logger.LogInformation($"RabbitMQ output binding message: {outputMessage}");
}

public class TestClass
{
    public int x, y;

    public TestClass(int x, int y)
    {
        this.x = x;
        this.y = y;
    }
}
```
This sample is triggered on a timer, which binds the value of the output message every second. Here the output message is a POCO called TestClass.

```C#
public static void QueueTrigger_StringOutput(
    [QueueTrigger(@"samples-rabbitmq-messages")] TestClass message,
    [RabbitMQ(
        Hostname = "localhost",
        QueueName = "queue")] out TestClass outputMessage)
{
    outputMessage = message;
}
```
The output binding on this sample is triggered on a nonempty queue, which can be managed on the [Azure portal](https://portal.azure.com). To run the sample:

1. Create an Azure Storage account and go to the homepage for that account
2. Look for Queue service on the sidebar and click Queues
3. Create a queue called "samples-rabbitmq-messages"
4. Add a message to the queue in POCO format (i.e. "{ "x": 1, "y": 1 })
5. Run the sample

Note that any time the queue isn't empty, the trigger will continue to fire. You can add items to the queue while the sample is running, and the binding will listen for and detect these updates.

## Trigger Samples

The RabbitMQ trigger binding supports a number of basic EventArgs conversions. From the trigger we currently can extract the RabbitMQ [event arguments](https://www.rabbitmq.com/releases/rabbitmq-dotnet-client/v3.2.2/rabbitmq-dotnet-client-3.2.2-client-htmldoc/html/type-RabbitMQ.Client.Events.BasicDeliverEventArgs.html), or the delivered message as a string, as a JSON object if it is delivered as a valid JSON string, or as a C# [POCO](https://en.wikipedia.org/wiki/Plain_old_CLR_object). We can also extract the attributes of a RabbitMQ message using this trigger

### RabbitMQ Event Args
```C#
public static void RabbitMQTrigger_BasicDeliverEventArgs(
    [RabbitMQTrigger("localhost", "queue")] BasicDeliverEventArgs args,
    ILogger logger
    )
{
    logger.LogInformation($"RabbitMQ queue trigger function processed message: {Encoding.UTF8.GetString(args.Body)}");
}
```
Here, we extract the entire BasicDeliverEventArgs of the message when the trigger receives it, which is the default format of RabbitMQ messages. The function itself logs the received message body.

### Message as C# POCO
```C#
public static void RabbitMQTrigger_POCO(
    [RabbitMQTrigger("localhost", "queue")] OpenType.Poco pocObj,
    ILogger logger
    )
{
    logger.LogInformation($"RabbitMQ queue trigger function processed message: {pocObj}");
}
```
When the trigger is fired, we get a message from the queue named "queue" connected to "localhost" in POCO format. Like with Json objects, we will receive an error if the message isn't properly formatted as a C# object. If it is, it is then bound to the variable pocObj, which we can use for whatever we need it for.

### Configuring a Dead Letter Exchange and Queue

The developer also has to option to configure an exchange and queue for routing failed messages. To do so, they just need to pass in the dead letter exchange name, like so:
```C#
public static void RabbitMQTrigger_JsonToPOCO(
    [RabbitMQTrigger(connectionStringSetting: "rabbitMQ", "new_test_queue", "dlxName")] TestClass pocObj,
    ILogger logger)
{
    logger.LogInformation($"RabbitMQ queue trigger function processed message: {pocObj}");
}
```

This above example should fail if the message received from "new_test_queue" isn't correctly formatted as a C# object. If this is the case, we will retry message delivery. Once the message has exceeded its redelivery count threshold, we will route it to the dead letter exchange "dlxName", which will automatically route poisoned messages to a queue named "new_test_queue-poison". The extension will automatically append "-poison" to the original queue name if the DLX parameter is filled.

Note that if the developer wants to configure the DLX, they must also have matching queue headers on the sending side of the application. Otherwise, the RabbitMQ API will throw an error. For example, a console application sender that corresponds with the above trigger function would look something like:

```C#
using System;
using RabbitMQ.Client;
using System.Text;
using System.Collections.Generic;

class Send
{
    public static void Main()
    {
        Uri uri = new Uri("amqp://guest:guest@localhost:5672/");
        var factory = new ConnectionFactory() { Uri = uri };
        using(var connection = factory.CreateConnection())
        using(var channel = connection.CreateModel())
        {
            Dictionary<string, object> args = new Dictionary<string, object>();
            args["x-dead-letter-exchange"] = "dlxName";
            args["x-dead-letter-routing-key"] = "poison-queue";
            channel.QueueDeclare(queue: "new_test_queue",
                                 durable: false,
                                 exclusive: false,
                                 autoDelete: false,
                                 arguments: args);

            string message = "Hello World!";
            var body = Encoding.UTF8.GetBytes(message);

            channel.BasicPublish(exchange: "",
                    routingKey: "new_test_queue",
                    basicProperties: null,
                    body: body);
            Console.WriteLine(" [x] Sent {0}", message);
        }

        Console.WriteLine(" Press [enter] to exit.");
        Console.ReadLine();
    }
}
```
"x-dead-letter-exchange" and "x-dead-letter-routing-key" as well as "poison-queue" are constants that we use in our extension to deal with the dead letter routing logic. Currently, more complicated routing is not supported.

If needed, we can also use the trigger to read the messages inside the poison queue if we know it's not empty. The below example reads messages from the poison queue and retries them with a string format instead of POCO:

```C#
public static void RabbitMQTrigger_Process_PoisonQueue(
     [RabbitMQTrigger(connectionStringSetting: "rabbitMQ", "new_test_queue-poison")] string res,
     ILogger logger)
{
    logger.LogInformation($"RabbitMQ queue trigger function processed message: {res}");
}
```
That way, with the trigger, we can not only wait on normal messages but also deal with those that are poisoned.