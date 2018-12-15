# Accessing Systems

Systems can be accessed from another [System](Systems) or from [World](world)

In these snippets, we'll be attempting to access the `CacheSystem` system.

## Systems
Systems can access other systems via [injection](https://github.com/junkdog/artemis-odb/wiki/%40Wire) which is automatically handled by Artemis.

Systems can be accessed with either a weak or strong dependency.

**Only local or core plugin systems should have a strong dependency.**
> See [Plugin Dependencies](plugin-dependencies) map for the list of core plugins

### Weak
```
@Wire(failOnNull = false)
class System : PassiveSystem() {

    private var cacheSystem: CacheSystem? = null

}
```

### Strong

```
class System : PassiveSystem() {

    private lateinit var cacheSystem: CacheSystem

}
```

## World
[World](world) can access systems using `getSystem`.


`val cacheSystem = world.getSystem(CacheSystem::class)`