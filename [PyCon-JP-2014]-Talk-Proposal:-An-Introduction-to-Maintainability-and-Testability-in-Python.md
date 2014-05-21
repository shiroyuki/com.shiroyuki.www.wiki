# An Introduction to Maintainability and Testability in Python

Categorized in **the Python Language**.

## Description (400 characters max)

Often people blame Python or used libraries as the reason why the code is a mess or buggy. However, most of the time, how the code is designed is usually one of the real reasons. The bad software design leads to the maintainability problem which eventually leads to the testability problem. This talk will introduce you how to design and develop code reasonably maintainable and testable.

## Audiences

Software Architects, Software Developers

## Python Level

Beginner

## Objective

(What will attendees get out of your talk? When they leave the room, what will they know that they didn't know before?)

This task will explain the common mistakes in software design, how people write Python code in the wrong way and why PEP8 and other modern design patterns are so important.

## Detailed Abstract

As far as I remember, people usually stumble on the maintainability and testability of the code. These problems are usually found in undesirable circumstance, e.g., the bugs are discovered and new features are needed to be added. Generally speaking, as the time never waits for anybody, shortcuts are generally made and the consequence is usually severe.

From my experience, there are no perfect ways to deal with such a future. However, there are a few design principles and mindset to reduce such these problems such that we can avoid making a hard choice.

I will explain how the idea or concept of PEP-8, Object Calisthenics, Pure-Old-Python-Object, SOLID principle and some enterprise design patterns can help us avoid the maintainability and testability problems and make someone's life a lot easier.

## Outline

- Maintainability Nightmare (Mostly about over engineering)
- Testability Nightmare
- Object Calisthenics
- SOLID principle
- PEP-8
- Pure-Old-Python-Object: Class Inheritance Nightmare
- Common Types of Classes
- Repository Pattern
- Strategy Pattern
- Say "NO" to the extreme defensive programming.
- A good algorithm is not always the best answer.
- On-demand Design
- Case Study: Tori Project (https://github.com/shiroyuki/Tori)