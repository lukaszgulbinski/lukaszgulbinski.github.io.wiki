#### RabbitMQ

##### Management Plugin

To enable management plugin go to \RabbitMQ Server\rabbitmq_server-x.x.x\sbin and execute the following commands

```shell
rabbitmq-plugins enable rabbitmq-managemenet
```

```shell
rabbitmqctl stop
```

```shell
rabbitmq-service start
```

After that the managemenet plugin will be accesible at `localhost:15672`. Credentials are guest@guest.


##### AMQP 0-9-1
RabbitMQ use AMQP 0-9-1 protocol to transport messages. High level overview of the protocol can be bound here: https://www.rabbitmq.com/tutorials/amqp-concepts.html#highlevel-overview. Documentation can be found here: https://www.rabbitmq.com/protocol.html;

##### Exchange Declaration
The following code declares an exchnage

```C#
// create connection factory
var factory = new ConnectionFactory();
factory.HostName = "localhost";
factory.UserName = "guest";
factory.Password = "guest";

// create connection
var connection = factory.CreateConnection();
var model = connection.CreateModel();

// declares exchange on the RabbitMQ server
model.ExchangeDeclare(
    exchange: "exchangeName",
    type: ExchangeType.Fanout,
    durable: true,
    autoDelete: false,
    arguments: null);
```

##### Binding Queue To The Exchange
```C#
// declares queue on the RabbitMQ server
model.QueueDeclare(
    queue: "queueName",
    durable: true,
    exclusive: false,
    autoDelete: false,
    arguments: null);

// binds queue to the exchange
model.QueueBind(
    queue: "queueName",
    exchange: "git.init.exchange",
    routingKey: "routingKeyName",
    arguments: null);
```

##### Sending Messages To The Exchange
```C#
Parallel.For(0, 1000, number =>
{
    model.BasicPublish(
        exchange: "exchangeName",
        routingKey: "routingKeyName");
                    
    Encoding.Default.GetBytes($"message {number}");
});
```