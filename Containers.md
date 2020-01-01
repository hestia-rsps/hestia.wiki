## DSL
### Modifications
#### Add
#### Remove
#### Replace
#### Switch
#### Sort

### Composition
```kotlin
val composition = removeAll(269, 15309, 15313, 15317, 15321, 15325) andThen add(15333) andThen add(229, 4)
```
#### Applying
```kotlin
val container = ...
val result = container transform composition
when(result) {
    is ItemResult.Success -> TODO("Success")
    is ItemResult.Issue-> TODO("Failure")
}
```

## Internal logic
![](https://i.imgur.com/2Sz9UTv.png)