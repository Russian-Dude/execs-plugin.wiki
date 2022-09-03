Some of the [Component](https://github.com/Russian-Dude/exECS/wiki/Component)-related [SingletonEntity](https://github.com/Russian-Dude/exECS/wiki/Entity#singleton-entity) methods require resolving the Component type ID.  Since the exECS plugin [generates](https://github.com/Russian-Dude/execs-plugin/wiki/Type-id-optimizations) static properties for storing those IDs, they will be used to resolve an ID instead of the default approach based on a hashmap. SingletonEntity methods that accept an ID as an argument are declared internally and can be accessed from the outside only with proxy functions. Calls to these functions, however, will be inlined.

Before:
```kotlin
someSingleton.getComponent<MyComponent>()
```

Intermediate:
```kotlin
ExEcsGeneratedCalls.getComponentFromSingletonEntityByComponentTypeId(someSingleton, MyComponent.execs_generated_component_type_id_property_for_MyComponen)
```

After:
```kotlin
someSingleton.getComponent(MyComponent.execs_generated_component_type_id_property_for_MyComponent)
```