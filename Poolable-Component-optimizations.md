Generates simple implementation of `insideEntities` property for all Poolable [Components](https://github.com/Russian-Dude/exECS/wiki/Component). Poolable optimizations will be applied as well.

Before:
```kotlin
class MyComponent : Component, Poolable
```
After:
```kotlin
class MyComponent : PoolableComponent {

    override var insideEntities: Int = 0

}
```