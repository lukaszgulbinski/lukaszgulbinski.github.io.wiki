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
