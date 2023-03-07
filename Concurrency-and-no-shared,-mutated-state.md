# Concurrency and no shared, mutated state
**With no mutation of state, we can ignore time.** Why? Because the state is not shared and mutated, the order of execution doesn't matter. In the case of mutation, the order of execution is important; otherwise, we won't know what a program will return. 


# Actor model
In case no shared, mutated state is not possible, then the best next thing is encapsulation. One programming model that is particularly well suited to encapsulated, mutable, shared state is the actor model.

> The actor model in computer science is a mathematical model of concurrent computation that treats actor as the universal primitive of concurrent computation. In response to a message it receives, an actor can: make local decisions, create more actors, send more messages, and determine how to respond to the next message received. Actors may modify their own private state, but can only affect each other indirectly through messaging (removing the need for lock-based synchronization).

