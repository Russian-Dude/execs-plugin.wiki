The default implementation for creating, storing, and accessing the default pool is based on a hashmap. ExECS compiler plugin will instead generate a default pool property inside the companion object for each [Pooalble](https://github.com/Russian-Dude/exECS/wiki/Poolable). Function calls that require access to the default pool will be replaced by direct access to the generated property.

In order for the default Pool to be created, at least one constructor of Poolable class should have no arguments or all arguments must be optional. If none of the constructors meets this requirement, then the default Pool will not be generated. Priority of constructors default Pool will look for is as follows:
1. Constructor annotated with @ConstructorForDefaultPool. If the annotated constructor has non-optional arguments, or more than one constructor is annotated, an exception will be thrown
2. Primary constructor
3. Other constructors

## Generated default Pool and `pool` property

Before:
```kotlin
class MyPoolableClass : Poolable
```

After:
```kotlin
class MyPoolableClass : Poolable {

    @Transient
    override var pool: Pool<Poolable>? = null

    @Transient
    override var isInPool: Boolean = false

    companion object {

        @Transient
        @GeneratedDefaultPoolProperty(MyPoolableClass::class)
        val execs_generated_pool_for_MyPoolableClass = Pool { MyPoolableClass() }
    }
}
```

## Obtaining from the default Pool

Before:
```kotlin
val myPoolableClass = fromPool<MyPoolableClass>()
```

After:
```kotlin
val myPoolableClass = MyPoolableClass.execs_generated_pool_for_MyPoolableClass.obtain()
```

## Adding a Component from the default Pool

Before:
```kotlin
entity.addComponent<MyPoolableComponent>()
```

After:
```kotlin
entity.addComponent(MyPoolableComponent.execs_generated_pool_for_MyPoolableComponent.obtain())
```

Before:
```kotlin
val myBlueprint = EntityBlueprint {
    withComponent<MyPoolableComponent>()
}
```

After:
```kotlin
val myBlueprint = EntityBlueprint {
    withComponent(MyPoolableComponent.execs_generated_pool_for_MyPoolableComponent.obtain())
}
```

## Queuing an Event from the default Pool

Before:
```kotlin
queueEvent<MyPoolableEvent>()
```

After:
```kotlin
queueEvent(MyPoolableEvent.execs_generated_pool_for_MyPoolableEvent.obtain())
```