Initial thoughts and ideas on best practices for plugin scripts.
# File layout
## Explicit `door.object.kts`
```
- areas
    - edgeville
        - objects
            - lever.object.kts
```
Advantages
* Easy to identify
Disadvantages
* Potentially more verbose
* Potential duplicate package & file naming

## Plugin
```
- areas
    - edgeville
        - objects
            - lever.plugin.kts
```
Advantages
* Consistency
Disadvantages
* Will have duplicate names for common things `spawns.plugins.kts`

# DSL
## Event system
```kotlin
on { Event::class }
    .where { it.variable == 1 }
    .then {
        println("Do something")
    }
```

Alternative nomenclature:
on - subscribe
where - when (clash with kotlin), if (clash with java)
then - do
## Systems
### Aspects
```kotlin
all { ComponentA::class }
    .one { ComponentB::class }
    .exclude { ComponentC::class }
```
### Iterating
```kotlin
initialize {
}
begin {
}
inserted { e -> }
process { e -> }
removed { e -> }
end {
}
```
### Concept
```kotlin
world { world ->
    val aspect = one { Component::class }
    val system = IteratingSystem(aspect)
    system.process { e ->
    }
    world.with(system)
}
```
#### How could injections be handled?
* Could the script base extend a system? Would have to have a different script for each system e.g. `aggression.entity.kts`
`index.subscription.kts` (Doesn't seem as elegant and won't work with explicit naming)
* Could custom injections into the script base class?
* Do kotlin scripts allow lateinit variables?
# World
## World builder
```kotlin
with
dependsOn
```