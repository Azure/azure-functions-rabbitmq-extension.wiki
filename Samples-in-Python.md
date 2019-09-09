## Output Binding Samples
This sample outputs a an object message to the specified queue on a timer trigger (every minute).

**__init__.py**
```python
import logging 

def main(myTimer):
    logging.info("Output function firing...");
    message = "hi"
    return message
```

**function.json**
```javascript
{
    "scriptFile": "__init__.py",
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
**__init__.py**
```python
import logging

def main(message):
    logging.info("Receive message from output function: %s", message)
```

**function.json**
```javascript
{
    "scriptFile": "__init__.py",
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