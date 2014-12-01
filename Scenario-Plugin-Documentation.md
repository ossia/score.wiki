# Goals

Provide the required features of a temporal scenario, is the base element of i-score.

# Concepts
## Process
A process is something that occurs in a time duration.
A process can act in two ways : on clock, and clock-less. 
* On clock, the Process has to reimplement a `onTick(int tick)` method. `tick` shall be 0 at the beginning of the process.
* Clock-less, the Process has to reimplement a `play()` method that is called at the beginning. Afterwards, it is on its own. A `stop()` method shall be issued at the end of the interval (maybe not when looping ?).

A process can have handles : a start handle, and a end handle. They can be display in the start event of the parent interval for convenience, and maybe even merge / link with the previous handles.

### Process Shared Model
A Shared Model is the data shared across all views of this process. For instance, if the Process is a Curve, this particular Curve data (y = 5 at x = 2) does not change from one view to another.

### Process View Model
A View Model is a Model that contains informations specific to a View of a Shared Model.
For instance, a Curve could be displayed in a decimal scale somewhere, and in a log scale somewhere else.

## Scenario
A scenario contains events and intervals.

## Interval
An interval contain Process Shared Models. It's the base data of the processes, shared across every views. For instance, the value of a curve.
A given interval can have any number of interval contents. In a Scenario, for an Interval, only a single Interval Content is displayed at a time. Switching between Small / Full View is a change of View.

### Interval Content
An Interval Content is a set of positioned storeys.

#### Storey
A storey contains Process View Models.
A storey contains at most a single View Model for each Shared Model in his parent Interval.
A storey can have a front View Model : it is the one that is edited when clicking in the storey.

## Event

### Message

### State


# Software design

## Passive View Command
http://www.planetgeek.ch/2009/04/08/passive-view-command-pvc-pattern/

The base element of the plug-in (Document) plug-in is built around a recursive pattern.
At the beginning, there is an Interval. The Interval contains an IntervalContent, which contains a Storey, which contains a Process (ScenarioProcess).

The software is carefully built in such a way that the Model and the View of each element are both entirely unaware of any other class than themselves and the elements they respectively contain. They only send signals, and the Presenter's task is to connect the signals to relevant slots.

More precisely : 
 * When the user realizes a *semantic* action, like creating a new event+interval, the View sends a signal with the relevant informations (where will the new event be created).
 * The element Presenter catches the signal, creates a relevant Command object and submits it.
 * The Application Presenter catches the Command object, forwards it to the network plug-in, and applies it.
 * The Command object's redo() method is called. The Command *must* find the object on which it applies by itself, using ObjectPath and identifiers, but not pointers (else it would not work by the network).
 * The Model is modified and sends relevant signals.
 * The Presenter catches the signals and updates the View accordingly.
 

## GenMyModel : 0.3 - scenario plugin


# Things to keep in mind

# To do

 * Port the time bar to the base interval by extending it.
 * Unit tests
 * Commands
 * Complete events.