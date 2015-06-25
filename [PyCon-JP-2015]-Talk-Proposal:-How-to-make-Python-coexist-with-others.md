# PyCon[nect]: Making Python coexist with others

Categorized in Network Programming (Primary)

## Ideas

* Use either Thrift or Protocol Buffers (PB)
* **Thrift Route:** Write code between Python and PHP (legacy code) with AMQP.
* **Thrift Route:**
* **PB Route:** Write code between Python and C++ (Speed demon) with AMQP

## References

* http://social.technet.microsoft.com/wiki/contents/articles/14403.use-the-right-tool-for-the-right-job.aspx

## Description (400 characters max)

Nowadays, many companies have moved away from the monolith architecture where everything are tightly coupled and instead adopted a service-oriented approach. For example, Amazon uses the service-oriented architecture for inter-service communication. In this session, we will explore how you can design software in Python that works with other services developed using any programming languages.

## Audiences

Software Architects, Software Developers

## Python Level

Intermediate

## Objective

(What will attendees get out of your talk? When they leave the room, what will they know that they didn’t know before?)

This talk will look into how developers can use existing technology, software design and convention, such as Apache Thrift, Protocol Buffers, JSON and Advanced Message Queue (AMQP), to design and implement applications or services, developed in Python. With the overall aim of connecting to other software environments. to work with other applications or services easily with little to no hustle.

## Detailed Abstract

In the past, designing systems to support inter-process communication has proven to be a difficult task as developing software which is in accordance to such design specifications requires considerable skills in network programming and data serialization. Developers need to spend much time in designing and implementing communication models and data serialization mechanisms. Eventually, the whole process is too time consuming and takes too much resource and discourages lots of people to go for developers to create good software designs. Eventually, many systems ended up with the monolith architecture which is usually unnecessarily complicated, difficult to test, inflexible, unable to be scaled efficiently.

In this modern age, it is undeniable that large-scale systems are often developed with multiple programming languages. However, unlike the past time, there are many open-source projects that already provide solutions to classic problems such as inter-process inter-system communication and data serialization. This allows everyone to design and implement the systems by using the right tools for the right jobs.

“How to make Python coexist with others” will look into  how everyone can use today’s technology, software design and convention, such as Apache Thrift, Protocol Buffers, Advanced Message Queue, Service-oriented Architecture to design and implement applications or services based on the Python programming language. This enables developers to create software systems which work with other applications or services more easily with little to no hustle.

## Outline

- What are solutions to today’s popular problems (e.g., data processing, business intelligence, machine learning, multimedia processing, making platforms)
- How are these solutions usually designed?
- Why is implementing these solutions so difficult in the past?
- Why and how can it become easier today?
- Introduction of Thrift, Protocol Buffers and RabbitMQ.
- Discuss a sample application simulating a large-scale system.
- Demonstrate how to improve the overall performance of the sample application with RabbitMQ.
- Demonstrate how to improve the overall efficiency of the sample application with Thrift or Protocol Buffers.
- What is next in this domain? (e.g, SOA, multi-tier architecture)
