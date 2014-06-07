# An Introduction to Forward-compatible Code

Categorized in **Python 3k**.

## Description (400 characters max)

Until 2020, many developers will be struggling to support both Python 2.7 and Python 3 at the same time. Many companies cannot afford to double their effort to ensure the smooth transition.

This talk is to introduce the forward compatibility to ensure that the development can go on with a single codebase while supporting both versions.

## Audiences

Software Engineers, Open-source Contributors

## Python Level

Intermediate

## Objective

(What will attendees get out of your talk? When they leave the room, what will they know that they didn't know before?)

The audiences should be able to get idea on how to write forward-compatible code for both Python 2.7 and Python 3 while they are maintaining only one single codebase.

## Detailed Abstract

Python 3 has been released for about 5 years. Nevertheless, lots of projects are struggling to make a full switch to Python 3. This causes lots of developers either to spend effort to deal with the incompatibility or to exclusively support either Python 2 or 3.

Since Python 3.3 was released, I have been relying on forward-compatibility tricks which automatically helps me writing code for both Python 2.7 and Python 3.3 with little effort.

Therefore, this talk will introduce those magic tricks and help developers to gradually transiting to Python 3.3 with just one single codebase.

## Outline

- What is forward-compatibility?
- Trade-off in forward-compatibility
- Use unit tests to guarantee the smooth transition.
- Division
- Object Hash and Mutability
- String, Byte and Unicode
- Collection Iterators
- Exception Handling
- Use ImportError to handle module re-organization
- Reiterating on the Benefit of Python 3