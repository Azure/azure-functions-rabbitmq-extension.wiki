## Output Binding Samples

This sample outputs a string to a specified queue in RabbitMQ.

``` Java
@FunctionName("RabbitMQOutputExample")
public void run(
            @TimerTrigger(name = "keepAliveTrigger", schedule = "0 */5 * * * *") String timerInfo,
            @RabbitMQOutput(connectionStringSetting = "rabbitMQ", queueName = "hello") OutputBinding<String> output,
            final ExecutionContext context) {
        output.setValue("Some string");
}
```

## Trigger Samples

The below sample provides an example of getting a String as an input from a rabbitMQ queue.

``` Java
@FunctionName("RabbitMQTriggerExample")
public void run(
            @RabbitMQTrigger(connectionStringSetting = "rabbitMQ", queueName = "TestQueue") String input,
            final ExecutionContext context) {
        context.getLogger().info("Java HTTP trigger processed a request." + input);
}
```


The example below provides an example of how to get a POJO serialized as a string from rabbitMQ queue.
```Java
class SomePojo
{
    public int X;
}

@FunctionName("RabbitMQTriggerExample")
public void Run(
     @RabbitMQTrigger(connectionStringSetting = "ConnectionString", queueName = "TestQueue") SomePojo input,
     final ExecutionContext context) {
        context.getLogger().info("Java HTTP trigger processed a request." + input.X);
}
```

