**Note: The below is not applicable for RabbitMQ extension 1.0.0-beta and above. For later versions, queues and exchanges need to be configured outside the context of the extension.**







The developer has the option to configure an exchange and queue for routing failed messages. To do so, they just need to pass in the dead letter exchange name, like so:
```C#
public static void RabbitMQTrigger_JsonToPOCO(
    [RabbitMQTrigger("new_test_queue", ConnectionStringSetting = "rabbitMQ", DeadLetterExchangeName = "dlxName")] TestClass pocObj,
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
     [RabbitMQTrigger("new_test_queue-poison", ConnectionStringSetting = "rabbitMQ")] string res,
     ILogger logger)
{
    logger.LogInformation($"RabbitMQ queue trigger function processed message: {res}");
}
```
That way, with the trigger, we can not only wait on normal messages but also deal with those that are poisoned.