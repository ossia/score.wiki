# Goals

Provide the required features of a temporal scenario, is the base element of i-score.

# Concepts
## Process
A process is something that occurs in a time duration.
A process can act in two ways : on clock, and clock-less. 
* On clock, the Process has to reimplement a `onTick(int tick)` method. `tick` shall be 0 at the beginning of the process.
* Clock-less, the Process has to reimplement a `play()` method that is called at the beginning. Afterwards, it is on its own. A `stop()` method shall be issued at the end of the interval (maybe not when looping ?).

A process can have handles : a start handle, and a end handle. They can be display in the start event of the parent interval for convenience, and maybe even merge / link with the previous handles.

### Process Model
A Shared Model is the data shared across all views of this process. For instance, if the Process is a Curve, this particular Curve data (y = 5 at x = 2) does not change from one view to another.

### Process View Model
A View Model is a Model that contains informations specific to a View of a Shared Model.
For instance, a Curve could be displayed in a decimal scale somewhere, and in a log scale somewhere else.

## Scenario
A scenario contains time nodes, events, states and constraints.

This is described in detail here : http://tenor2015.tenor-conference.org/papers/13-Celerier-OSSIA.pdf

## Constraint
A constraint contains Process Shared Models. It's the base data of the processes, shared across every views. For instance, the value of a curve.
A given constraint can have multiple racks. In a Scenario, for a constraint, only a single rack is displayed at a time. A constraint also has a full view with an associated rack.

### Rack
A rack is a stack of slots.

#### Slots
A slot contains Process View Models.
A slot contains at most a single View Model for each Shared Model in his parent Interval.
A slot can have a front View Model : it is the one that is edited when clicking in the storey.

## Event

### Message

### State

### Interaction between model, view model for constraint and scenario

This is a complicated part.

Constraints, like said before, contain processes. However to display them, there is a lot of freedom.
The display of the data in the constraints is done in racks, which contains slots, which contains process views.

However a process can have multiple different views : for instance the Scenario currently has a "temporal" view model, where the lenghts are respected, but an "atemporal" view where the length in pixels of the constraints bears no relationship to the constraint's actual duration. These two views should be able to coexist, and to be displayed simultaneously without particular effort.

Hence, one can create multiple different process view models for a single process model, and put these views in the slots he wishes.

Now, since a Scenario is a process, we chose to add a bit more flexibility. 
Remember that a constraint has a small view (when shown as part of a scenario), and a full view. 
The full view is part of the constraint model, however the indicator of the small view is part of the constraint view model.
There is one constraint view model per constraint per scenario view model (since for instance we might like to have two "atemporal views" of a scenario, with different constraint having different lengths to put different things in evidence, and see them at the same time.).

This means that for instance, a scenario can be displayed twice, and the constraints in this scenario will show different racks in each view. This allows for instance for a case where each constraints has a rack with "audio" curves, and another rack with "video" curves. Instead of displaying them all one under the other, which would skew the vertical spacing between constraints, the scenario can just be displayed twice, once with all the "audio" racks set-up, and the other with all the "video" racks.




## GenMyModel : 0.3 - scenario plugin


# Things to keep in mind

# To do

 * Port the time bar to the base interval by extending it.
 * Unit tests
 * Commands
 * Complete events.