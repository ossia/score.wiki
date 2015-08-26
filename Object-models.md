The approach in i-score is of document-based model.

There are two cases of objects: 
### Heavy, QObject-descendants object models (like processes, constraints, events, etc.) which have signals, slots, etc.

A document is a tree of such identified objects, materialized by the `IdentifiedObject<T>` pattern.

Since the objects have to be accessible on the network, there are ways to get the path of an object in a document : `ObjectPath` and `ModelPath<T>` which adds type-safety.

These paths use caching of the QObject pointer, hence they are really fast to use once `find()` has been called.

Be wary that paths are expected to be found and will abort if the object they refer to cannot be found, since it means that the document is not in a correct state. 

### Lightweight "data-like" objects (for the device explorer, the library, the states).
They don't own an identifier, but are identified by their position in their own tree.

Such a data-like object can be put easily in a tree structure with the `TreeNode<T>` mixin. It can then be exposed very easily to the Qt's model/view implementation.
