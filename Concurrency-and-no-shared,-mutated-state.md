# Concurrency and no shared, mutated state
**With no mutation of state, we can ignore time.** Why? Because the state is not shared and mutated, the order of execution doesn't matter. In the case of mutation, the order of execution is important; otherwise, we won't know what a program will return. 


# Actor model
In case no shared, mutated state is not possible, then the best next thing is encapsulation. One programming model that is particularly well suited to encapsulated, mutable, shared state is the actor model.

> The actor model in computer science is a mathematical model of concurrent computation that treats actor as the universal primitive of concurrent computation. In response to a message it receives, an actor can: make local decisions, create more actors, send more messages, and determine how to respond to the next message received. Actors may modify their own private state, but can only affect each other indirectly through messaging (removing the need for lock-based synchronization).

## Properties of actors
- Actors communicate through immutable messages, which are processed in sequential order.
>  It is a viable alternative to methods when creating an object-oriented language, though methods are far more popular.
> Since the messages are immutable and the messages are processed one at a time, there is no possibility of corrupted, mutable, shared state.

- In response to a message it receives, an actor can: make local decisions, create more actors, send more messages, and determine how to respond to the next message received.
- Actors tend to represent cross-cutting concerns like Logging and Security rather than OOP objects like User and Message.
- Actors may modify their own private state, but can only affect each other indirectly through messaging (removing the need for lock-based synchronization).
- The actor also receives a pointer to the sender in case it wants to return a message.



## How to identify actors in a system?
The general approach to using actors is to consider what you are modeling from the perspective of communication, decide what the main players are and how they communicate with each other, and create actors to represent these players.


# Streams
A stream, generally, is a potentially infinite, sequential container for data. With a stream, in a functional program, we have a memory area, objects coming into the stream, and objects leaving the stream.
> Instead of mutating state, we can think of later objects as being a later evolutional stage of a previous object without any notion of time.

## Components of a stream
1. Source
1. Flow
1. Sink

## Idea of streams as immutable
If we have a stream through which objects Xt flow at time t. All Xt's makes up X. So at time t X is not changing. It’s not that Xt changes into Xt+1 but rather Xt and Xt+1 and every other Xt all exist at the same time to form X. When we look at it this way, we can see X as an unchanging object that exists all at once. _Its all matter of perspective, or how we conceive streams._

> Viewing objects as streams allows you to see the entire lifetime of a changing object as a stream that doesn’t change at all. Streams are an important tool for handling concurrency.



