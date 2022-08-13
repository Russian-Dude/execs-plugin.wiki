Most of the exECS core elements are implemented as interfaces in order not to restrict their use with other classes, allowing, if necessary, to combine these interfaces with classes from other libraries and frameworks. Because of the fact that interfaces can not have backing fields for properties, default implementations of properties in the interfaces are based on the static hashmaps. ExECS compiler plugin overrides those properties in child non-abstract classes if they have not yet been overridden by the user.

Those properties are:
* `insideEntities` property of PoolableComponent
* `world` property of ObservableCompomponent
* `insideEntitiesSet` property of RichComponent
* `entityId` property of UniqueComponent
* `pool` and `isInPool` properties of Poolable