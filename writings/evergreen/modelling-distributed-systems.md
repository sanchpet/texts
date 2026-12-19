---
type: evergreen
aliases:
  - Modelling distributed systems
domain: engineering
sources:
  - "[[kleppmann-distributed-systems|Distributed Systems]]"
description: What a model of a distributed system is built from
original: "[[modelirovanie-raspredelennyh-sistem]]"
published: 2026-12-19
revised: 2026-12-19
revision: 1
---

```meta-bind-button
label: Publish
tooltip: "Runs the publish-note command: dates, draft off, push to the site; the button does not show on the site"
style: primary
actions:
  - type: command
    command: obsidian-shellcommands:shell-command-gardennote01
```

When working with systems, *modelling* is a very important step. A *model* is an abstraction that lets an observer of a system single out the characteristics of interest in it.

So before moving on to designing a system, or to choosing an algorithm that has to provide fault tolerance in a [[distributed-systems|distributed system]], it is necessary to understand how the theory of distributed systems models a system.

## Two simple models
Two examples give a better picture of the main problems engineers face when building distributed systems. In this revision I describe them briefly and leave links to the full versions.

### The two generals problem
This is a thought experiment[^1] that shows the problem of synchronising the state of two systems over an unreliable communication channel.

Two armies, each led by its own general, are preparing to storm a city. The city is too strong to be taken by one army, so the generals have to agree on a single time of attack: an assault by only one army will end in disaster for it. Messages can be exchanged only through a valley controlled by the enemy, so a messenger may get lost and fail to deliver the message.

Reaching agreement looks very simple: one message with the time of the assault and one confirmation are enough. The problem is that the generals cannot devise a protocol that would reliably let them coordinate their actions in a finite number of messages.

This situation models a problem in the theory of distributed systems: one node has no way to know the state of another node for certain, because the information travels over a network channel, which, as is known, is not absolutely reliable.

> The same holds for communication between people, if we look at it philosophically. We have no telepathy, and we cannot know another person's thoughts exactly. For that we use speech, text and body language. These messages may equally fail to reach the recipient (which includes being misinterpreted). In a sense, society is one large distributed system.

### The Byzantine generals problem
In the Byzantine army, three or more generals want to attack a city[^2]. All messages are delivered correctly, but there is a new problem: each general may be either honest or a traitor. The generals have two possible orders: "attack the enemy" or "retreat". If all loyal generals attack, Byzantium wins. If all loyal generals retreat, Byzantium keeps its army. But if, for lack of agreement, some loyal generals attack and others retreat, the enemy will in time destroy the whole army piece by piece.

A traitor can give opposite orders to different generals to ensure that the army is destroyed. For example, with three generals, the first may send the second and the third a message to attack, while the second may tell the third that the first ordered a retreat. In this situation the loyal third general has no way to check whether the second lied or the first gave contradictory orders. As the number of generals grows, traitors can start to coordinate their actions, and the loyal generals need to be able to make sure that all loyal generals agree on a common plan.

There is a formal proof for this problem, which I omit for now, that an exact solution requires fewer than a third of the generals to be traitors. In a system of 3f+1 generals, no more than f can be traitors.

In distributed systems this problem has a practical application wherever there are trust relationships between participants (and most systems have them). Take the system "bank, shop, customer": the shop has to allow for a customer with bad intentions; the payment service has to allow for someone setting up a fake shop; the customer, in turn, has to trust the shop in order to buy from it, although a transaction can later be disputed at the bank if the shop turns out to be a fraud. This is simply a good example of how systems are built on trust between participants, some of whom may harm others on purpose.

Systems that can keep functioning when some of their nodes may be under the control of a malicious actor are considered *Byzantine fault tolerant*.

## The model of a distributed system
A model of a distributed system describes the system from three points of view:
- The behaviour of the network;
- The behaviour of the nodes;
- Timing.

Modelling a system by these three components is a good start for designing the algorithm it will run.

It is also important to note that most distributed algorithms assume two-way communication between a pair of nodes (*point-to-point* or *unicast*). Real networks sometimes allow *broadcast* (for example, finding a printer on a local network). But the model of the Internet is still unicast, with broadcast sometimes introduced on top of it.

### Network behaviour
In two-way communication between two nodes we can observe three different behaviours of the network:
- Reliable link. Messages are received only if they were sent, and their delivery is guaranteed. Messages may arrive out of order.
- *Fair-loss* link. Messages may be lost, duplicated or delivered out of order. If the sender keeps resending over such a link, the messages get through sooner or later.
- Arbitrary link. A third actor can insert itself between the participants and act on the messages: eavesdrop on them, modify them, resend them. In general this is a *MITM* (man in the middle).

Cryptography and the *TLS* protocol are used to turn an arbitrary link into a fair-loss link.

At the transport layer, the *TCP* protocol resends and deduplicates packets, which makes it possible to turn a fair-loss link into a reliable one. But this protocol is usually configured with a timeout (60 seconds by default): if the network fails for longer than that, it stops resending. Overcoming such problems takes additional mechanisms.

### Node behaviour
Each node in the system executes an algorithm (a program). In terms of carrying out its functions, a node can behave as follows:
- *Crash-stop*: a node may fail, and then it stops executing the program for good.
- *Crash-recovery*: a node may fail at any moment and lose the state of its memory. But it can recover and continue executing the program, and the data on disk survives the failure.
- *Byzantine*: a node may, among other things, deviate from its program. In this model, faulty nodes can do anything, including crashing or acting maliciously.

Crash-stop models hardware failures: after such a failure the node is most likely lost completely (or for a long time, at least until it is repaired in the data centre). Crash-recovery is closer to software failures, after which a node can be rebooted.

The Byzantine model is the most general one: it allows any behaviour of a node. But most real systems (for example, those built on *Raft*) assume *crash-recovery* and do not protect against Byzantine nodes. Software bugs are not counted as malicious behaviour here: most nodes of a system (far more than a third) usually run similar software, and if a bug counted, such a system could not be considered *Byzantine fault tolerant*. So a fault here means a more serious deviation from the algorithm.

Why does this matter? Because, depending on how we model the behaviour of nodes, we may need different protocols to make the system *fault tolerant*. For example, in the *crash-recovery* model the algorithm obviously has to allow a node to return to work after its failure was observed, unlike in *crash-stop*.

### Timing
Timing is the set of our assumptions about the latency of messages between nodes and the speed at which nodes execute their algorithms. We can describe timing as:
- Synchronous. Message latency never exceeds a known bound. Nodes execute the algorithm at a known speed.
- Asynchronous. Messages can be delayed arbitrarily, and nodes take arbitrary time to execute the algorithm. There are no timing guarantees at all.
- Partially synchronous. The system can become asynchronous for finite periods of time, and is synchronous the rest of the time.

Most of the time systems behave synchronously: the network is fast, and the processors on the nodes do their computations. However, systems are **not always** synchronous. If an algorithm designed for a guaranteed synchronous system is used while the system is asynchronous, the errors can be very serious. It is well understood that in real systems message latency and the speed of programs on the nodes sometimes exceed their limits.

Nevertheless, some problems in the theory of distributed computing cannot be solved with a guarantee in asynchronous systems. So the partially synchronous model is accepted as a compromise: the system works as it should most of the time and only occasionally becomes asynchronous. This is the most practical model for most systems.

## Failure detector
The first step towards resisting failures in a system is being able to detect them. In distributed systems this is done by an algorithm called a *failure detector*. In crash-stop and crash-recovery systems, in its simple form, it detects a failure by sending a message and waiting for a response. If there is no response within a certain timeout, the node is marked as failed.

A perfect detector has to mark a node as failed if and only if it has really crashed. The difficulty is to tell a crashed node from one that is temporarily unavailable, and from a lost or delayed message (the two generals problem again).

Such a perfect detector can exist only in a synchronous crash-stop system with reliable links. In a partially synchronous system a perfect detector is no longer possible.

> This is because, while a system is asynchronous, there can be no failure by timeout at all. In this state the system has no timing guarantees, and the notion of a timeout loses its meaning.

In partially synchronous systems there is a failure detector that works in practice, the *eventually perfect failure detector*. Its properties are:
- It may temporarily mark a node as failed even though the node is working.
- It may temporarily consider a node to be working even though it has crashed.
- But **eventually** it marks as failed only those nodes that have really crashed.

A failure detector is critical for building *highly available* systems, because it makes it possible to design fault-tolerant algorithms and automatic recovery from failures.
```dataviewjs
await dv.view("20-library/pipeline/views/text-sources");
```

[^1]: [Two Generals' Problem](https://en.wikipedia.org/wiki/Two_Generals%27_Problem), Wikipedia
[^2]: [Byzantine fault](https://en.wikipedia.org/wiki/Byzantine_fault), Wikipedia
