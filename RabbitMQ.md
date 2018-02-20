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
IConnection connection = factory.CreateConnection();
IModel model = connection.CreateModel();
IModel model = connection.CreateModel();
model.ExchangeDeclare(
    exchange: "exchangeName",
    type: ExchangeType.Fanout,
    durable: true,
    autoDelete: false,
    arguments: null);
```
