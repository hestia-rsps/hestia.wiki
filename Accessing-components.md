# Accessing components

There are two main ways of accessing components via a [System](Systems) or an [Entity](Entities)

In these snippets we'll be attempting to access the `Position` component.

## Systems
Systems can access components using [Component Mappers](https://github.com/junkdog/artemis-odb/wiki/ComponentMapper)
```
class System : IteratingSystem(Aspect.all(Position::class)) {

    private lateinit var positionMapper: ComponentMapper<Position>

    override fun process(entityId: Int) {
        val position = positionMapper.get(entityId)
    }
}
```
**Note:** You can access component mappers using both entityId and entity instance

## Entities
With an [Entity](https://github.com/junkdog/artemis-odb/wiki/Entity) instance you can access components using `getComponent`.


`val position = entity.getComponent(Position::class)`


> For further reading see [Artemis: using components](https://github.com/junkdog/artemis-odb/wiki/Using-components)