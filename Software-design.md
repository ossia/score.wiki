# Software design

## Passive View Command

For "complex" objects that are not in QAbstractItemModel's scope (generally what lies in the QGraphicsScene), the pattern is as follows : 

http://www.planetgeek.ch/2009/04/08/passive-view-command-pvc-pattern/


We try to build i-score in such a way that the Model and the View of each element are both entirely unaware of any other class than themselves and the elements they respectively contain. They only send signals, and the Presenter's task is to connect the signals to relevant slots.

More precisely : 
 * When the user realizes a *semantic* action, like creating a new event+constraint, the View sends a signal with the relevant informations (where will the new event be created).
 * The element Presenter catches the signal, creates a relevant Command object and submits it.
 * The Command object is forwarded to the network via the network plug-in.
 * The Command object's redo() method is called. The Command *must* find the object on which it applies by itself, using ModelPath and identifiers, but not pointers (else it would not work through the network).
 * The Model is modified and sends relevant signals.
 * The Presenter catches the signals and updates the View accordingly.
 
### Writing commands
A simple example to follow is : `AssignMessagesToState`, which illustrates the best practices.

### Sending commands
There is a wealth of methods useful to send commands (aggregate, macro, silently, etc...) in the `iscore/commands/dispatchers` folder.

## State machines
For complex real-time editing possibilities, like what happens in the scenario and the curve,
we use the QStateMachine framework.

However due to the complexity of the state machines involved, a typesafe layer is added upon it, which allows 
to easily have matched events and transitions at no more runtime cost than what Qt offers.

There are default events transitions for the common cases of objects being pressed, moving, released, with an alternate modifier, and a cancel option.

The general pattern relies on multiple encapsulated state machines : 

* A top-level one that will handle the current "tool" (move, create, etc...)
* Each tool is a state which encapsulates another state machine. This is because we want to be able to change the active tool while currently doing something in a sub-state, which is not possible if all the states are part of the state machine. 

Instead of relying on QGraphicsItem's facilities for knowing if an object is pressed / moved / etc., we use the "itemUnderMouse" method and a switch/case which is faster by a large amount.

Each tool state will then have cases for what happens when an object is entered and left for another object, like `ScenarioCreation_FromState` for instance.

For simpler cases, see `MoveState` in the automation plug-in, which currently handles moving a point.    

## Factories

Since we use a plug-in system, most of the objects through i-score are instantiated through factories that are loaded from the plug-ins at the opening of the document.

For instance, the available curve segment implementations are provided through a factory.

The Curve plug-in provides a container for these specific factories : if it is loaded, all the other plug-ins will be searched for factories that match this container.

# Code safety

Useful bash commands:  
* Detect duplicate uuid : 

    `egrep -roh '[a-fA-F0-9]{8}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{12}' | sort | uniq -c | grep -v ' 1 ' | awk '{ print $2 ; }' | xargs -I{} grep -R {} . `