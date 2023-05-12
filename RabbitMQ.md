# RabbitMQ
> A message queuing software to send indirect (async) messages from one microservice to another.

`amqplib` is a great NPM package to configure RabbitMQ with through JavaScript.

## Context
- **Direct** Messaging: One microservice directly sends a message to another, receiving an immediate and direct response back.
    - notifying
    - command
- **Indirect** Messaging: An intermediary between the endpoints in the communication process (two parties do not need to know each other).

Usually indirect messages are sent through a 'message queue'. The main advantages of indirect messaging include:
- security
- scalability
- extensibility
- reliability

Messages will be sent to a message queue where other microservices will pull messages from the queue in their own time. Multiple queues can exist with different names.

## Why RabbitMQ
- stable
- reliable (mature)
- implements Advanced Message Queueing Protocol (AMQP)

The RabbitMQ server can either direct messages to a:
- named queue (microservice pushes to queue, another microservice pulls from queue)
- message exchange

Once our RabbitMQ server is started, we can 'assert' whether a message queue exists (if not, we create).

We can either send:
- **single-recipient msgs**: *one-to-one*
- **notification msgs**: *one-to-many*

