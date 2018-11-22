# What is an Entity Component System?
An ECS consists of three primary items:

#### Components
A component simply holds a piece of data and does not contain any game logic. Your typical component will have 
fields for primitive values and data objects.
#### Entities
An entity is a collection of components.
#### Systems
A system is typically an implementation that iteratively operates on a group of entities that share a specific set of components.

## Can you give me an example?

Let's take your average private server entity hierarchy (simplified)

![Inheritance Hierarchy](https://i.imgur.com/opqiSN7.png)

This works well but what if we want to make a Player Bot? Do we have it inherit from Player or NPC? There is no straight forward answer, you can't inhert from multiple classes. This is where Entity Component Systems come in.

![ECS Layout](https://i.imgur.com/IcdqjMF.png)

By splitting function into separate systems it encourages reuse of code while giving the flexibility to mix and match systems. It is by nature modular.

> See [Artemis's Introduction to Entity Systems](https://github.com/junkdog/artemis-odb/wiki/Introduction-to-Entity-Systems) to read more about what ECS's are, how they work and why they are preferable over OOP for game development.