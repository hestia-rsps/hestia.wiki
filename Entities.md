# Entities

In ECS there is no entity class, an entity is simply a unique index in a list of [components](components).
A pre-set group of components known as an [archetype](archetype) helps distinguish different types of entities. In code, an entity is represented by a unique integer id commonly `entityId` or `entity`.

Common types of entities are:

| Entity name/Archetype | Main components (not all) |
|---|---|
| Player | Position, Networking, Health |
| Mob | Position, Health |
| Bot | Position, Decision making |
| Floor item | Position, Type, Amount |
| Floor item re-spawn point | Respawn delay, Position, Type, Amount |
| Object | Position, Type |
| Region | Id, List of objects |