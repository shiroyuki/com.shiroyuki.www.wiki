# MongoDB ORM with Python

Categorized in **Database**.

## Description (400 characters max)

Have you ever thought of writing a data gateway, data mapper and collection relational mapper on top of pymongo when you need to develop a MongoDB application? This talk will give you the exposition why the ORM matters for NoSQL and how Tori ORM (https://github.com/shiroyuki/Tori) can ease the development.

## Audiences

Software Architects, Software Developers, MongoDB users

## Python Level

Beginner

## Objective

(What will attendees get out of your talk? When they leave the room, what will they know that they didn't know before?)

The attendees should be able to learn the common reoccurrence in any development of database-driven applications, understand why ORMs matter in this kind of software development and get to know available tools.

## Detailed Abstract

Any database-driven applications generally have a common set of data operations, such as CRUD operations, data mapping, relational mapping etc. It is clearly visible when an application relies on relational databases but it is also very true for one with non-relational databases like MongoDB or Riak.

To emphasize the similarity, let's see the sequence of what might happen in the development. First, we most likely develop the data gateway in order to handle CRUD operations in order to hide the prevent duplicate code. Then, we need data mapping in order to work with objects instead of a dictionary and as some data collections are related to other collections, we may need to develop the code to handle relationship between collections.

So, basically whatever we do with NoSQL databases is the same as what we usually do with relational databases.

Therefore, in this talk, we will focus on why the ORM matters for MongoDB application development and how Tori ORM (primarily on version 2.1 and higher) helps developers focus on developing functionality and features.

## Outline

- Common Development Pattern
- How can the same things happen to MongoDB, a NoSQL database?
- What is ORM? Why does it matter?
- An Introduction to Tori ORM
- Data mapping
- CRUD operations
- Relational mapping and cascading operations
- Limitations
- Future development