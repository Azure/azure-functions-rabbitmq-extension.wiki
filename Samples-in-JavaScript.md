## Output Binding Samples
This sample outputs a an object message to the specified queue on a timer trigger (every minute).

**index.js**
```javascript
module.exports = async function(context) {
    context.log("Output function firing...");
    let obj = { "name":"John", "age":30, "car":null };
    let objString = JSON.stringify(obj);
    context.done(null, objString);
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