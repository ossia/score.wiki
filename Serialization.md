
There is a unified serialization method through the whole of i-score, which uses a variant based on the visitor pattern.

## Concepts

Some concepts are very important : 
- Objects should always be on a valid state when outside of their constructor. Hence, most objects have a constructor that takes a deserializer in argument and calls `deserializer.writeTo(*this);`
- For polymorphic classes, it sometimes make more sense for objects to be deserialized from their base class, and sometimes from their concrete class.
- To prevent unnecessary clutter of source files, the serialization code is present in `[ClassName]Serialization.cpp`. Thanks to template usage, no header is needed.
- For now there are three ways to serialize an object : 
  - As a binary, in a `QDataStream` (everywhere)
  - As a `QJsonObject` (most objects)
  - As a `QJsonValue` (for value types where there is generally a single member).

### Examples

Relevant examples : 
- For simple "value-like" classes please see `TimeValue` which is a good example.
- For a simple object without inheritance, please see `TimeNodeModel`. Please note how the `TimeNodeModel` serializes its parent class, `IdentifiedObject<TimeNodeModel>` and how the deserializing constructor first calls to the deserializing constructor of the parent class. This is necessary because we just want, in the client code, to do : `TimeNodeModel m; Serializer s; s.readFrom(m);`.
- For an example of polymorphic object : `ProcessModel`. Here the deserialization requires lookup in the process factory, so we have to save an identifier for our process beforehand. Since we can't make a `new ProcessModel(deserialize, parent)`, we have a utility method `createProcess` (in a header) that is used to deserialize these processes.
- The `ConstraintModel`  serialization / deserialization show how a `ProcessModel` is saved in practice.


## Use

Thanks to the serialization, i-score provide two save file format : binary and JSON. Binaries are of course lighter but JSON is very usefull in a ''debugging'' purpose.

The user can also export in JSON a selection he made in the score.

Serialization are used with the commands : 
* to be send on the network if collaborating mode
* to be saved in a backupfile and reloaded if i-score crashes