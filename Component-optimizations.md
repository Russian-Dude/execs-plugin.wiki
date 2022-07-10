Without the exECS compiler plugin resolving type ID of the [Component](https://github.com/Russian-Dude/exECS/wiki/Component) instance requires access to the hashmap that stores relations between classes and type ids. To speed up resolving type id, compiler plugin generates static int property for the id in every non abstract subclass of the [Component](https://github.com/Russian-Dude/exECS/wiki/Component). This property will be initialized at runtime. To access this property compiler overrides `getComponentTypeId` method.

Before:
```kotlin
class MyComponent : Component
```
After:
```kotlin
class MyComponent : Component {

    override fun getComponentTypeId(): Int = execs_generated_component_type_id_property_for_MyComponent

    companion object {
        
        var execs_generated_component_type_id_property_for_MyComponent: Int = -1

    }
}
```