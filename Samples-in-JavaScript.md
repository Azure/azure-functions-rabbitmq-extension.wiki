## Output Binding Samples
This sample outputs a an object message to the specified queue on a timer trigger (every minute).

**index.js**
```javascript
module.exports = async function(context) {
    context.log("Output function firing...");
    context.done(null, "Hello, world!");
}
```

**function.json**
```javascript
{
    "scriptFile": "index.js",
    "entryPoint": "",
    "dataType": "string",
    "bindings": [
        {
            "type": "timerTrigger",
            "schedule": "0 */1 * * * *",
            "name": "myTimer",
            "direction": "in"
        },
        {
            "dataType": "string",
            "type": "rabbitMQ",
            "direction": "out",
            "name": "$return",
            "queueName": "queue",
            "connectionStringSetting": "rabbitMQConnection"
        }
    ],
    "disabled": false
}
```

## Trigger Samples
**index.js**
```javascript
module.exports = async function(context, message) {
    context.log('Node.js RabbitMQ trigger function processed work item: ', message);
    context.done();
}
```

**function.json**
```javascript
{
    "scriptFile": "index.js",
    "disabled": false,
    "dataType": "string",
    "bindings": [
        {
            "dataType": "string",
            "type": "rabbitMQTrigger",
            "connectionStringSetting": "rabbitMQConnection",
            "queueName": "queue",
            "name": "message"
        }
    ]
}
```