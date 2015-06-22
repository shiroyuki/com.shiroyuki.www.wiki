# How to make Python coexist with others

Categorized in Network Programming (Primary)

## Ideas

* Use either Thrift or Protocol Buffers (PB)
* **Thrift Route:** Write code between Python and PHP (legacy code) with AMQP.
* **Thrift Route:**
* **PB Route:** Write code between Python and C++ (Speed demon) with AMQP

## References

* http://social.technet.microsoft.com/wiki/contents/articles/14403.use-the-right-tool-for-the-right-job.aspx

## Description (400 characters max)

In the modern day, many companies move away from the traditional monolith architecture where all applications or services are based on the same codebase, the same programming language or the same system, for example, Google, Facebook etc. This session will explore how you can design and develop software in Python that works with software or services developed in other languages or even in Python.

## Audiences

Software Architects, Software Developers

## Python Level

Intermediate

## Objective

(What will attendees get out of your talk? When they leave the room, what will they know that they didn’t know before?)

*EXAMPLE: This task will explore an alternative in the development of WebSocket applications with the combination of Facebook’s Tornado Framework and RabbitMQ.*

This talk will look into the possibilities that developers can use today’s technology, software design and convention, such as Apache Thrift, Protocol Buffers, JSON and Advanced Message Queue (AMQP), to design and implement applications or services, developed in Python, to work with other applications or services easily with little to no hustle.

## Detailed Abstract

In the past, designing systems to work together with inter-process communication proves to be a difficult task and the development according to such a design requires considerable skills such as network programming and data serialization. With such a demand, developers spend so much time in designing and implement the communication model and data serialization mechanism. Eventually, the whole process takes too much resource and discourage lots of people to go for good software designs. Eventually, many systems ended up in the monolith architecture which is usually unnecessarily complicated, difficult to test, inflexible, hardly efficiently scalable.

In this modern age, it is undeniable that large-scale systems are often developed with multiple programming languages. However, unlike the past time, there are many open-source projects that already provide solutions to classic problems such as inter-process inter-system communication and data serialization mechanisms. This allows everyone to design and implement the systems by using the right tools for the right jobs.

“How to make Python coexist with others” will look into  how everyone can use today’s technology, software design and convention, such as Apache Thrift, Protocol Buffers, Advanced Message Queue, Service-oriented Architecture to pass through the past time’s limitation and design and implement applications or services, developed in Python, to work with other applications or services easily with little to no hustle.

## Outline

- Today’s popular problems (e.g., data processing, business intelligence, machine learning, multimedia processing, making platforms)
- How are solutions usually designed?
- Why is implementing the solutions so difficult in the past?
- Why and how does doing the same thing become a lot easier today?
- Briefly introduce Thrift, Protocol Buffers and RabbitMQ.
- Show a sample application simulating a large-scale system.
- Demonstrate how to improve the overall performance of the sample application with RabbitMQ.
- Demonstrate how to improve the overall efficiency of the sample application with Thrift or Protocol Buffers.
- What is next? (e.g, SOA, multi-tier architecture)
