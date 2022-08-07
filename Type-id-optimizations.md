Without the exECS compiler plugin resolving type ID of the [Component](https://github.com/Russian-Dude/exECS/wiki/Component) or [Event](https://github.com/Russian-Dude/exECS/wiki/Event) instance requires access to the hashmap that stores relations between classes and type ids. To speed up resolving type id, compiler plugin generates static int property for the id in every non abstract subclass of the [Component](https://github.com/Russian-Dude/exECS/wiki/Component) or [Event](https://github.com/Russian-Dude/exECS/wiki/Event). This property will be initialized at runtime. To access this property compiler overrides `getComponentTypeId` or `getEventTypeId` method.

Before:
```kotlin
class MyComponent : Component
```
After:
```kotlin
class MyComponent : Component {

    override fun getComponentTypeId(): Int = execs_generated_component_type_id_property_for_MyComponent

    companion object {
        
        @JvmField
        @JvmStatic
        @Transient
        @GeneratedTypeIdProperty(Component::class, MyComponent::class)
        var execs_generated_component_type_id_property_for_MyComponent: Int = -1

    }
}
```

Before:
```kotlin
class MyEvent : Event
```
After:
```kotlin
class MyEvent : Event {

    override fun getEventTypeId(): Int = execs_generated_event_type_id_property_for_MyEvent

    companion object {
        
        @JvmField
        @JvmStatic
        @Transient
        @GeneratedTypeIdProperty(Event::class, MyEvent::class)
        var execs_generated_event_type_id_property_for_MyEvent: Int = -1

    }
}
```