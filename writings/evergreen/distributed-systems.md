---
type: evergreen
aliases:
  - Distributed systems
domain: engineering
sources:
  - "[[kleppmann-distributed-systems|Distributed Systems]]"
description: A short introduction to the theory of distributed systems
original: "[[raspredelennye-sistemy]]"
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

### What a distributed system is
In computer systems it is customary to speak of two models of concurrency:
- *Shared-memory concurrency:* the threads of a program run on one computer and one OS instance and have access to a shared address space. Shared access to data makes concurrent execution easier; coordination relies on *locks*, *semaphores* or atomic instructions such as *compare-and-swap*.
- *Distributed systems:* coordination between computers, each with its own OS and its own memory. They communicate by messages over a network channel.

A distributed system has these properties:
- It contains many *nodes*: these can be computers, servers or phones
- These nodes are connected by an unreliable network channel
- These nodes perform a common task

#### Advantages of distributed systems
The main idea behind distributed systems is the ability to withstand a failure in some part of the system while the system continues to work.

A few advantages inherent in a distributed system:
- **Reliability**. A well-designed distributed system is more reliable. We can survive the reboot or the failure of a node without stopping the system.
- **Availability**. If a system serves users all over the world, the speed of access to a single server differs from user to user. The servers of a distributed system can be placed around the world to provide faster access.
- **Performance**. Some data processing tasks are simply too big to run on one computer. The participants of a distributed system combine their capacity and divide the tasks among themselves.

#### Faults in distributed systems
In the theory of distributed systems, a problem in the system (a network failure, a crash of a process or of a whole node) is called a *fault*. Faults are often nondeterministic because of the nature of the environment.

One of the main goals in the theory of distributed systems is to make them *fault tolerant*. In practice, a command of the theory can help to avoid potential bugs and failures that may lead to large data losses.

Another practical goal of distributed systems is to make sure that the system delivers the required performance, especially as it grows and the load increases (*scalability*).

### The network in distributed systems
In the theory of distributed systems, researchers abstract away from the details of the network. To the system it is all "bytes sent over a wire". For the purposes of study, communication is reduced to an abstraction: there are two nodes and a channel for messages between them.

What really matters about the channel between the participants of a system is:
- *latency*: the delay, the time between sending a message and receiving it
- *bandwidth*: the capacity of the channel, the volume of data per unit of time

> TCP is a good example for reasoning about the reliability of network channels in the theory of distributed systems. It is considered reliable, because by design it establishes a connection before transferring a message, and in transit it can resend lost packets and reassemble them in the right order on the other side.
> 
> But if someone pulls out our Ethernet cable and too many packets are lost, TCP gives up and returns a timeout error. So there is a non-zero probability of an error when a message is transferred, and from the point of view of the theory of distributed systems TCP is no longer that "reliable".

### Availability and fault tolerance
The availability of a system (*uptime*) is the ratio of the time the service is available to the total time.

▶ “Two nines” = 99% up = down 3.7 days/year  
▶ “Three nines” = 99.9% up = down 8.8 hours/year  
▶ “Four nines” = 99.99% up = down 53 minutes/year  
▶ “Five nines” = 99.999% up = down 5.3 minutes/year

*SLO* is the availability target of a service.
*SLA* is a specific agreement in the form of a contract that fixes the SLO and the penalty for missing it.

Availability can be achieved in different ways. We can keep adding hardware capacity to a single host, but the risk of it going down is still far from zero. *Fault tolerance* aims to get around such risks by distributing the work between the nodes of the system. This, by the way, also makes rolling upgrades possible without stopping the service.

*Fault tolerance* is the property of a system that lets it work as a whole even with a certain number of faults.

*SPOF* (single point of failure) in the theory of distributed systems is a situation in which the failure of one node or one communication channel leads to the failure of the whole system.

High availability has an economic side and its own rationality. Large national telephone networks are designed to be available at "five nines", but over decades they barely evolve: they are very slow to change, and modernising them is expensive. For most systems it is probably impractical to keep availability above "three nines", because the return on investment in achieving such availability drops many times over.

### Example: Remote Procedure Calls (RPC)
The *RPC* protocol is an example of bringing distribution into the work of programs. Code on one node calls a function on another node without having the implementation of that function itself.

Through a *stub*, the framework declares the function, but instead of executing it directly, it encodes the arguments (*marshalling*, for example as JSON or Protobuf) and sends them to the remote node for execution. On the other side come unmarshalling, execution, marshalling, and then the response is sent. The program sees all this as an ordinary call of a local function.

RPC plays an important role in modern systems and is one of the main parts of microservice architecture, which splits large applications into small services that communicate with each other by means of RPC. Such services can be scaled independently, which gives scalability and reliability to specific functions and makes rolling updates easier.

The advantage of RPC is its transparency. A remote call is executed like a local one: the program does not even know that it is communicating with anyone over the network. In practice this promise of transparency cannot be kept, because the communication channel, as is known, is unreliable. This adds a lot of complexity and problems to an implementation of RPC. For example, what should we do if a message is not delivered? Can we resend the call, is it idempotent, what has already happened on the other side, how many attempts can we make?

```dataviewjs
await dv.view("20-library/pipeline/views/text-sources");
```
