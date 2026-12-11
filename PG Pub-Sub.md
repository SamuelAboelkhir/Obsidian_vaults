---
tags:
- Other
MOC: Programming
Course: "https://www.boot.dev/courses/learn-pub-sub-rabbitmq-golang"
---

[[_0000 Home|Home]] | [[_0006 Programming MOC|Back to Programming MOC]] | [[PG Other index|Back to index]]

# Publisher

In this course, we'll be building out components of "Peril" - a make-believe clone of the classic game ["Risk"](https://en.wikipedia.org/wiki/Risk_\(game\)). The only difference is that it's online and real-time!

![[Pasted image 20261124113915.png]]

_Pub/Sub (publish/subscribe) systems are particularly useful when many events are happening in real-time and disparate parts of the system need to react to those events._

# Subscriber

Publishers publish, and subscribers subscribe. You might also hear a few alternative terms:

- Publisher = Producer = Sender
- Subscriber = Consumer = Receiver

# Event-Driven Design

Pub/Sub systems are often used to enable ["event-driven design", or "event-driven architecture"](https://aws.amazon.com/event-driven-architecture/). An event-driven architecture uses events to trigger and communicate between decoupled systems.

Some applications use a "microservices" architecture rather than a "monolithic" one. That just means that the backend of their application has been broken up into many smaller applications that talk to each other.

![[Pasted image 20261128134846.png|578]]

While it's not _always_ the case, many microservices architectures are event-driven. Instead of one service _commanding the other services_ to do something, they just say "Hey, this thing happened, if you care about it, _you_ can do something".

![[Pasted image 20261128134900.png|587]]

In the event-driven architecture above, the "auth service" doesn't have to know anything about email verification or billing. It just says, "Hey, a user signed up!" Then the billing and email services listen for that event and do their respective jobs on their own.

# RabbitMQ

A [message broker](https://www.ibm.com/topics/message-brokers) is a middleman that allows different parts of the system to communicate without knowing about each other. Everyone is friends with the message broker, and the message broker is friends with everyone.

## What Is RabbitMQ?

[RabbitMQ](https://www.rabbitmq.com/) is a popular open-source message broker that implements the [AMQP](https://www.amqp.org/) protocol and I've personally been using it happily (well, mostly happily) for years. It's great because it's open-source, flexible, powerful, and (reasonably) easy to use. There are a few things we're going to use to interact with RabbitMQ:

1. **The RabbitMQ server:** The message broker itself. It's a server you can run locally (or on a server in production) to send and receive messages.
2. **Client library:** We'll be programming in Go, so our code will use the [AMQP library](https://github.com/rabbitmq/amqp091-go) to interact with the RabbitMQ server.
3. **Management UI:** RabbitMQ comes with a management UI that you can use to monitor and manage your RabbitMQ server. It's a web-based UI that you can access in your browser.

# Alternative Brokers

We're using RabbitMQ in this course because:

- It's popular in the industry
- It's open-source
- It can be run locally without much hassle
- I've used it for years and it's the one I'm most qualified to teach

That said, there are some others. Here's a short list:

## RabbitMQ
![[Pasted image 20261128142356.png]]
[RabbitMQ](https://www.rabbitmq.com/) is a popular open-source message broker written in [Erlang](https://www.erlang.org/) that implements the [AMQP](https://www.amqp.org/) protocol. It's flexible, powerful, and has a great built-in management UI. If you have complex routing, filtering, and delivery requirements then it can be a great choice.

## Apache Kafka
![[Pasted image 20261128142418.png]]
[Kafka](https://kafka.apache.org/) is written in Java, but despite that, is an amazing piece of software. Kafka is optimized for high-throughput, low-latency, and fault-tolerant systems. To be honest, it's more of a distributed streaming platform than a message broker. It can be easier to scale up, although it doesn't have all the features of RabbitMQ. Apache also makes [ActiveMQ](https://activemq.apache.org/) which is another popular message broker and more similar to RabbitMQ.

## Amazon SQS
![[Pasted image 20261128142429.png]]
[Amazon SQS](https://aws.amazon.com/sqs/) (Simple Queue Service) is a fully managed message queuing service on [Amazon Web Services](https://aws.amazon.com/). It's not open-source, and you can't run it locally. However, it's much less work to set up and maintain in production because it's managed by AWS. RabbitMQ offers more routing features and flexibility, in fact, SQS probably has the fewest routing features, being more like a Point-to-Point solution, but it's a great choice if you need a simple, easy-to-use, scalable message queue on AWS.

## Google Cloud Pub/Sub
![[Pasted image 20261128142440.png]]
[Google Cloud Pub/Sub](https://cloud.google.com/pubsub) is also a fully managed service. It's not open-source, but it's easy to use on [Google Cloud Platform](https://cloud.google.com/gcp) and scales well. It's a great choice if you're already using Google Cloud and want a fully managed message broker. Its usage patterns feel more similar to Kafka than RabbitMQ or SQS in my experience.

## NATS
![[Pasted image 20261128142448.png]]
[NATS](https://nats.io/) is a high-performance, open-source messaging broker written in [Go](https://golang.org/). It's known for being a "cloud-native" messaging system due to being lightweight, statically compiled, and easy to deploy. You can read [more here](https://docs.nats.io/nats-concepts/overview/compare-nats) if you're interested.

# Connect

Let's scaffold the `Peril` project! Fork and then clone [starter code from GitHub](https://github.com/bootdotdev/learn-pub-sub-starter) and move it somewhere on your machine. We will use this project for the rest of the course.

The starter code contains a few interesting things

- The `internal/gamelogic` package which contains the game logic for the Peril game.
- The `internal/routing` package which contains some routing constants for the game.
- Stubs of the `cmd/client` and `cmd/server` packages, which are `main` packages that run the client and server for the game.
- The `rabbit.sh` script: a convenience for starting and stopping RabbitMQ with Docker. You can run:
    - `./rabbit.sh start` to start RabbitMQ
    - `./rabbit.sh stop` to stop it
    - `./rabbit.sh logs` to view the server logs

# AMQP Protocol

A [communication protocol](https://www.cloudflare.com/learning/network-layer/what-is-a-protocol) is just some rules that define how messages are sent, received, and understood. You can think of the English language as a protocol: if we agree that the word "cat" refers to the little four-legged demons that have domesticated us, then we can communicate effectively about them.

[AMQP](https://www.amqp.org/) is the protocol that RabbitMQ implements.

> The Advanced Message Queuing Protocol (AMQP) is an open standard for passing business messages between applications or organizations.
> 
> -- [AMQP.org](https://www.amqp.org/about/what.html)

While Kafka, SQS, Google Pub/Sub, and NATS use their own protocols (not AMQP), AMQP is still an open standard, and other message brokers like [ActiveMQ](https://activemq.apache.org/), [Qpid](https://qpid.apache.org/), [Solace](https://solace.com/) and [Azure Service Bus](https://azure.microsoft.com/en-us/services/service-bus/) also implement it.

![[Pasted image 20261128212904.png|518]]
## Why Use AMQP?

The biggest advantage of an open protocol like AMQP is **interoperability**. If you're using RabbitMQ for your project and want to switch to another AMQP broker, you can do so without changing your code (or at least not very much of it).

[HTTP](https://en.wikipedia.org/wiki/HTTP) is another open standard: it doesn't matter if you use Go or JavaScript to write your web server, they both speak HTTP and can serve the same incoming requests.

# MQTT and STOMP

We will be using RabbitMQ and AMQP in this course, but AMQP is _not_ the only protocol for message brokers. Two other popular protocols are [MQTT](https://mqtt.org/) and [STOMP](https://stomp.github.io/).

- MQTT is designed for small [IoT](https://en.wikipedia.org/wiki/Internet_of_things) devices and as such is optimized to be lightweight and energy efficient.
- STOMP is designed for web applications and is designed to be simple and easy to use.
- AMQP is a sophisticated, feature-rich protocol that's great for complex routing, filtering, and delivery requirements.

# Exchanges and Queues

In RabbitMQ, an [exchange](https://www.rabbitmq.com/tutorials/amqp-concepts#exchanges) is where publishers send messages, typically with a routing key.

The exchange takes the message, uses the routing key as a filter, and sends the message to any queues that are listening for that routing key.

![[Pasted image 20261128232203.png|595]]

_Publishers don't know about queues at all_. They just send messages to exchanges, sometimes with a routing key.

## Terminology

- [Exchange](https://www.rabbitmq.com/tutorials/amqp-concepts#exchanges): A routing agent that sends messages to queues.
- [Binding](https://www.rabbitmq.com/tutorials/amqp-concepts#bindings): A link between an exchange and a queue that uses a **routing key** to decide which messages go to the queue.
- [Queue](https://www.rabbitmq.com/tutorials/amqp-concepts#queues): A buffer in the RabbitMQ server that holds messages until they are consumed.
- [Channel](https://www.rabbitmq.com/tutorials/amqp-concepts#amqp-channels): A virtual connection inside a connection that allows you to create queues, exchanges, and publish messages.
- [Connection](https://www.rabbitmq.com/tutorials/amqp-concepts#amqp-connections): A [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol) connection to the RabbitMQ server.

## Rabbit Script

Start RabbitMQ in the background with the provided script, if it isn't already running:

```bash
./rabbit.sh start
```

> [!TIP] You can stop it with `./rabbit.sh stop` and view the logs of the server with `./rabbit.sh logs`.

# Types of Exchanges

RabbitMQ supports several types of exchanges, each serving a different routing strategy.

![[Pasted image 20261129180559.png|497]]
In my experience, `direct` and `topic` are the most commonly useful in backend Pub/Sub architectures. I rarely have a use for sending all messages to all queues, or for routing based on the message headers.

_We'll talk more about the intricacies of routing keys later._

## Breakdown

- **Direct**: Messages are routed to the queues based on the message routing key exactly matching the binding key of the queue.
- **Topic**: Messages are routed to queues based on wildcard matches between the routing key and the routing pattern specified in the binding.
- **Fanout**: It routes messages to all of the queues bound to it, ignoring the routing key.
- **Headers**: Routes based on header values instead of the routing key. It's similar to topic but uses message header attributes for routing.

# Create a Queue

Queues are where the messages are stored after being routed through the exchange. Messages sit in a queue until they are consumed by a subscriber.

## Durability

Queues can be ["durable"](https://www.rabbitmq.com/docs/queues#durability) or "transient". Durable queues survive a RabbitMQ server restart, while transient queues do not.

_The metadata of a durable queue is stored on disk, while transient queues are only stored in memory._

## Assignment

Let's manually create a queue to capture the "pause" messages our server is sending.

1. Open the [Management UI](http://localhost:15672/#/queues) and navigate to the "Queues and Streams" tab. Click the "Add a new queue" dropdown at the bottom left.
2. Name the queue `pause_test`, because we're just going to use it temporarily to test our server's ability to publish messages.
3. Leave the durability as "Durable" and create the queue. _If you screw it up, you can click on the queue, delete it, and try again._
4. Click on the queue, then go to the "Bindings" section. You'll be able to see that the queue is already bound to the default exchange. Add another binding to the `peril_direct` exchange.
    1. "From exchange": `peril_direct`
    2. "Routing key": Use the exact string of the `PauseKey` constant from the `internal/routing` package. This is a direct exchange, so the routing key must match exactly.
5. Click "Bind".
6. Restart your server to publish a new message to the exchange.
7. If everything worked, you should see a new "ready" message populate in the queue in the management UI. It's just sitting there patiently waiting to be consumed.
8. After selecting the queue, scroll down to the "Get messages" tab. Click "Get Message(s)" to see the message that was published by the server. The payload is the JSON representation of the `PlayingState` struct with the `IsPaused` field set to `true`, though the UI may display it as an encoded string.
9. The message should still be in the queue because "Nack message requeue true" will put the message back after showing it to you.

> [!INFO] The `rabbit.sh` script starts and stops the _same container_, so changes that you add manually through the management UI will persist. If you delete the container and create another one, you will have to redo the changes.

# Transient Queues

Let's update our code to automatically create and delete transient queues, rather than doing it manually. We'll create the queues that the client will use to receive the "pause" messages from the server.

## Durable and Transient Queue Types

[Durable queues](https://www.rabbitmq.com/docs/queues#durability) survive a RabbitMQ server restart, while transient queues do not. We can also set the auto-delete and exclusive [properties](https://www.rabbitmq.com/docs/queues#properties) of our queues:
- [Exclusive](https://www.rabbitmq.com/docs/queues#exclusive-queues): The queue can only be used by the connection that created it.
- [Auto-delete](https://www.rabbitmq.com/docs/queues#temporary-queues): The queue will be automatically deleted when its last consumer unsubscribes or disconnects.

For simplicity of our game, we'll make our transient and durable queues always have the same properties:

- "Durable" queues in our system will always be non-exclusive and non-auto-delete.
- "Transient" queues will always be exclusive and auto-delete.

## Assignment

1. Update the `cmd/client` package to [connect](https://pkg.go.dev/github.com/rabbitmq/amqp091-go#Dial) to Rabbit, similar to the `cmd/server` package.
2. Use the `ClientWelcome()` function in `internal/gamelogic` to prompt the user for a username.
3. Declare and bind a transient queue by creating and using a new function in the `internal/pubsub` package. I called mine `DeclareAndBind` with this signature:

```go
func DeclareAndBind(
	conn *amqp.Connection,
	exchange,
	queueName,
	key string,
	queueType SimpleQueueType, // SimpleQueueType is an "enum" type I made to represent "durable" or "transient"
) (*amqp.Channel, amqp.Queue, error)
```

4. In `DeclareAndBind`:
    
    1. Create a new [.Channel()](https://pkg.go.dev/github.com/rabbitmq/amqp091-go#Connection.Channel) on the connection.
    2. Declare a new queue using [.QueueDeclare()](https://pkg.go.dev/github.com/rabbitmq/amqp091-go#Channel.QueueDeclare):
        1. The `durable` parameter should only be true if `queueType` is durable.
        2. The `autoDelete` parameter should be true if `queueType` is transient.
        3. The `exclusive` parameter should be true if `queueType` is transient.
        4. The `noWait` parameter should be false.
        5. The `args` parameter should be nil.
    3. Bind the queue to the exchange using [.QueueBind()](https://pkg.go.dev/github.com/rabbitmq/amqp091-go#Channel.QueueBind).
    4. Return the channel and queue.
5. Back in the `cmd/client` package, use these parameters to call `DeclareAndBind`:
    1. `exchange`: `peril_direct` (this is a constant in the `internal/routing` package)
    2. `queueName`: `pause.username` where `username` is the user's input. The `pause` section of the name is the routing key constant in the `internal/routing` package and is joined by a `.`.
    3. `routingKey`: `pause` (this is a constant in the `internal/routing` package)
    4. `queueType`: transient
6. After declaring and binding the queue, the client should wait for a Ctrl+C signal to exit.
7. Run the client! Enter `suntzu` (all lowercase) as the username.
8. It will print out some nonsense about possible commands, but you can ignore that. You can't run them yet because we haven't implemented them.
9. Check the RabbitMQ management UI to see if the queue was created and bound to the exchange.
10. Close the client. If all goes well, the queue should automatically be deleted after a few seconds.
11. Run the client as `suntzu` again, making sure the queue is recreated.
# Decoupling

One of the big advantages of a Pub/Sub architecture over a point-to-point messaging system is decoupling.

Our server publishes the "Hey, I'm pausing the game" message _once_ to the broker, and anyone who cares can get a copy of the message in their own queue, all without the server knowing or caring who's listening.

# Sync vs. Async

A communication method like HTTP is not only [point-to-point](https://en.wikipedia.org/wiki/Point-to-point_\(telecommunications\)) but also _synchronous_ by default.

![[Pasted image 20261206205303.png|593]]

"Synchronous" communication means that the sender waits for the receiver to respond before continuing. It ["blocks"](https://nodejs.org/en/learn/asynchronous-work/overview-of-blocking-vs-non-blocking) the sender until the receiver is ready.

In _asynchronous_ communication, the sender does not have to wait. It fires off the message and moves on with its duties.

As you've seen with our `"pause"` messages that our server sends to clients, it doesn't care if the clients are listening or not (they aren't even connected to their queues yet in our case!).

# Topic Exchange

As we talked about before, [topic-type exchanges](https://www.rabbitmq.com/tutorials/amqp-concepts.html#exchange-topic) are the most flexible and powerful type of exchange.

## Assignment

Open the RabbitMQ management UI and click on the [exchanges tab](http://localhost:15672/#/exchanges).

Create a new exchange with type `topic`, and name it `peril_topic`.

# Durable

Durable queues survive a server restart, and in our case, we'll also make sure they:

1. Are not deleted automatically when they are no longer in use
2. Are not exclusive (multiple consumers can share the same queue)

## Assignment

Update the `cmd/server` application to declare and bind a queue to the new `peril_topic` exchange.

1. It should be a durable queue named `game_logs`.
2. The routing key should be `game_logs.*`. _We'll go into detail on the routing key later._
3. Restart the server.

# Consumers

So as of right now, we have the following setup:

1. A publisher publishes a message
2. The message arrives in an exchange
3. The message is routed to queue(s)
4. ???
5. Profit

In all seriousness, **nothing happens** after the message arrives in the queue!

This is where [consumers](https://www.rabbitmq.com/docs/consumers#basics) come in. Consumers are programs (like our "client" program) that connect to queues and pull the messages out of them.

![[Pasted image 20261207110044.png|483]]

## Assignment

Let's configure our client consumers to process the "pause messages" and update their local game state.

1. In your `internal/pubsub` package, create a new function called `SubscribeJSON`, here's my function signature:
```go
func SubscribeJSON[T any](
    conn *amqp.Connection,
    exchange,
    queueName,
    key string,
    queueType SimpleQueueType, // an enum to represent "durable" or "transient"
    handler func(T),
) error
```
2. In `SubscribeJSON`:
    1. Call `DeclareAndBind` to make sure that the given queue exists and is bound to the exchange
    2. Get a new [chan](https://gobyexample.com/channels) of [amqp.Delivery](https://pkg.go.dev/github.com/rabbitmq/amqp091-go#Delivery) structs by using the [channel.Consume](https://pkg.go.dev/github.com/rabbitmq/amqp091-go#Channel.Consume) method.
        1. Use an empty string for the consumer name so that it will be auto-generated
        2. Set all other parameters to false/nil
    3. Start a goroutine that [ranges](https://tour.golang.org/moretypes/16) over the channel of deliveries, and for each message:
        1. Unmarshal the body (raw bytes) of each message delivery into the (generic) `T` type.
        2. Call the given `handler` function with the unmarshaled message
        3. Acknowledge the message with [delivery.Ack(false)](https://pkg.go.dev/github.com/rabbitmq/amqp091-go#Delivery.Ack) to remove it from the queue
3. Create a new function called `handlerPause` in the `cmd/client` application package. It accepts a game state struct and returns a new handler function that accepts a `routing.PlayingState` struct. This will be the `handler` we pass into `SubscribeJSON` that will be called each time a new message is consumed. Here's my signature:
    ```go
    func handlerPause(gs *gamelogic.GameState) func(routing.PlayingState)
    ```
    1. In the handler function that `handlerPause` returns:
        1. Use `defer fmt.Print("> ")` to display a new prompt (`>` ) when the function exits.
        2. Use the game state's `HandlePause` method to pause the game for the client.
4. In the `cmd/client` package's `main` function, after creating the game state, replace your previous `DeclareAndBind` call with `pubsub.SubscribeJSON`. Use the following parameters:
    1. The connection
    2. The direct exchange (constant can be found in `internal/routing`)
    3. A queue named `pause.username` where `username` is the username of the player
    4. The routing key `pause` (constant can be found in `internal/routing`)
    5. Transient queue type
    6. The new handler we just created.
5. Test the New Code
    1. Start an instance of the server and the client in separate terminals. Use `washington` as the username for the client.
    2. Spawn a unit using the client: `spawn europe infantry`
    3. Pause the game using the server. You should see the client detect (consume) the pause message
    4. Try to move a unit, the client should not allow it because the game is paused
    5. Resume the game using the server. You should see the client detect (consume) the resume message
    6. Try to move a unit, the client should allow it

	# Multi Consumers

A queue can have 0, 1, or many consumers.

![[Pasted image 20261209113725.png|550]]

- If a queue has no consumers, messages will accumulate in the queue and never be processed.
- If a queue has one consumer, that consumer will process all messages in the queue (assuming it can keep up).
- If a queue has many consumers, messages will be distributed between them in a round-robin fashion (unless you set a [priority](https://www.rabbitmq.com/docs/consumers#priority)).

Multiple queues each receive a copy of a message, but multiple consumers on one queue split the messages so each message is handled once.

The [exclusive](https://www.rabbitmq.com/docs/queues#exclusive-queues) flag on a queue tells the RabbitMQ server that only the connection that declared the queue can use it, so consumers in other processes can't connect to it. I've found that often my pub/sub needs fall into one of two categories:

- Process an event once-per-server-instance (good for ephemeral, exclusive queues with one consumer)
- Process an event once, period (good for durable, non-exclusive queues with many consumers)

**Answer the questions about the following examples.**

## Example 1

![[Pasted image 20261209113740.png|565]]

Pretend we have an architecture where users can connect to one of three game servers for live game updates. When a player's guild goes into battle, we need to notify the connected user that they won. The trouble is, we don't know which server the user is connected to. For simplicity, we decide to send the message to all three servers, and let the user's server handle the message (send it if the user is connected, ignore it if they aren't).

## Example 2

![[Pasted image 20261209113804.png|502]]

Pretend we have to resize, compress, and upload images to a cloud storage bucket. We have 20 servers that can handle the image processing. We want to make sure that each image is only processed once, but we don't care which server processes it.