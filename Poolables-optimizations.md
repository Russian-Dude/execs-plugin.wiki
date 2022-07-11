ExECS compiler plugin will generate the default Pool for every [Pooalble](https://github.com/Russian-Dude/exECS/wiki/Poolable). Calls to the `fromPool` functions will be replaced with direct access calls to the generated Pools.

In order for the default Pool to be created, at least one constructor of Poolable class should have no arguments or all arguments must be optional. Priority of constructors default Pool will look for is as follows:
1. Constructor annotated with @ConstructorForDefaultPool. If annotated constructor has non optional arguments, or more than one constructor is annotated, an exception will be thrown
2. Primary constructor
3. Other constructors

Before:
```kotlin
class MyPoolableClass : Poolable
```

After:
```kotlin
class MyPoolableClass : Poolable {

    override lateinit var pool: Pool<Poolable>

    companion object {
        val execs_generated_pool_for_MyPoolableClass = Pool { MyPoolableClass() }
    }
}
```

Before:
```kotlin
val myPoolableClass = fromPool<MyPoolableClass>()
```

After:
```kotlin
val myPoolableClass = MyPoolableClass.execs_generated_pool_for_MyPoolableClass.obtain()
```