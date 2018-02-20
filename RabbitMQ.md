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