Shown here are samples that are a bit more extensive than the ones shown in the repository readme.

## Output Binding Samples

We support several types with this output binding. Messages in RabbitMQ are usually processed as bytes, so we can bind to either byte[], string, or POCO. Some examples are shown below.

### String
See README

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

The RabbitMQ trigger binding supports a number of basic EventArgs conversions. From the trigger we currently can extract the RabbitMQ [event arguments](https://www.rabbitmq.com/releases/rabbitmq-dotnet-client/v3.2.2/rabbitmq-dotnet-client-3.2.2-client-htmldoc/html/type-RabbitMQ.Client.Events.BasicDeliverEventArgs.html), or the delivered message as a string, as a JSON object if it is delivered as a valid JSON string, or as a C# [POCO](https://en.wikipedia.org/wiki/Plain_old_CLR_object). We can also extract the attributes of a RabbitMQ message using this trigger - see the README for details.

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

### Message as String
See README

### Message as JSON Object
```C#
public static void RabbitMQTrigger_Json(
    [RabbitMQTrigger("localhost", "queue")] JsonValue jsonObj,
    ILogger logger
    )
{
    logger.LogInformation($"RabbitMQ queue trigger function processed message: {jsonObj}");
}
```
When the trigger is fired, we get a message from the queue named "queue" connected to "localhost" in JsonValue format. This function errors on any improperly formatted Json message coming from the queue. Otherwise, the message is bound to the variable jsonObj, and we can see its contents by logging.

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