[Systems](https://github.com/Russian-Dude/exECS/wiki/System) and [SingletonEntities](https://github.com/Russian-Dude/exECS/wiki/Entity#singleton-entity) are WorldAccessors. The code examples below show the optimizations of Systems, but the same applies to SingletonEntities.

### Entity-Component related method calls

ComponentMapper property will be generated for every Component type that is **explicitly** accessed from an Entity. These properties will be actualized every time the WorldAccessor changes the World in which it is registered.
```kotlin
entity.removeComponent<MyComponent>() // the type is specified explicitly so the call will be optimized
```
```kotlin
entity.removeComponent(someVarWithComponentType) // the type is specified implicitly so the call will NOT be optimized
```
Before:
```kotlin
class MySystem : IterableActingSystem(/* ... */) {

    override fun act(entity: Entity, delta: Double) {
        entity.getComponent<MyComponent>()
    }
}
```
After:
```kotlin
class MySystem : IterableActingSystem(/* ... */) {

    @JvmField
    @Transient
    @GeneratedComponentMapperProperty(MyComponent::class)
    var generated_component_mapper_for_MyComponent: ComponentMapper<MyComponent>? = null

    override fun act(entity: Int, delta: Double) {
        generated_component_mapper_for_MyComponent[entity]
    }
}
```

### GetSystem and getSingletonEntity
Every System or SingletonEntity that is **explicitly** accessed with `getSystem` or `getSingletonEntity` will be cached. These properties will be actualized every time the WorldAccessor changes the World in which it is registered and/or when instance of required type is registered/removed from the World.

Before:
```kotlin
class MySystem : ActingSystem() {

    override fun act(delta: Double) {
        getSystem<MyOtherSystem>()
    }
}
```

After:
```kotlin
class MySystem : ActingSystem() {

    @JvmField
    @Transient
    @GeneratedSystemProperty(MyOtherSystem::class)
    var generated_system_property_for_MyOtherSystem: MyOtherSystem? = null

    override fun act(delta: Double) {
        generated_system_property_for_MyOtherSystem
    }
}
```