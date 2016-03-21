Note : actions are available in menubar, context menu, shortcurs and inspector.

# Edition
## Scenario Structure Creation
_A scenario is a group of states linked by constraints. The workflow we offer is about creating states. Constraints are mostly generated automatically depending of the way the states are created_

### State linked with the start
_with and without item selected in device explorer (state filled in with selection)_
* on click on scenario background
* on drag from another state
* on click on an event

### "Flying" Element 
_will not be played until it's connected 'from the left' with the scenario_
* drop from the explorer
* copy-paste elements
* record automation in new constraint

### Constraint
_Offten automatically created on state creation_
* drag from a state to another

### Sequence
_not already a real object : it's a propagation of namespace on state creation_
* drag from an existing state

### Split
* split an event in two (usefull to have many conditions synchronised)
* split a timenode in two

***

## Device related objects
_A device is a represented as a tree of addresses_
### Device
* protocols : minuit, osc
* load xml file
* add child to a node

### Interaction
* add condition on event
* add trigger on timenode

### Process
* add new process in constraint
* interpolate states
* record automation

***
## Move item
### Scenario
_enable in each mode (scale, grow/shrink)_
* move state/event/timeNode to change duration _(= horizontally)_
* move constraint vertically
* move/resize slot

### Other Process
* move curve point
* change curve segment type
* copy-paste in constraint

### Device
_in popup or in explorer_
* edit node

***

## Edition Facilities

### Comment blocks
* can be added everywhere in scenario

### Elements Metadata
* change elements color
* every object has a unique name
* temporal object can have a label, and comments

### Manage Process View
* add new process view
* add a slot _(= a box containing process views)_
* add a rack _(= a set of slots)_

### Browse in scenario
* set any constraint in fullview
* change rack

### Browse in selection
* inspector for selected elements
* select other object by browsing in inspector
* go back in selection history

### Devices
* send a message when updating the value field
* drag'n'drop to create/fill State

***
# Execution
* play from anywhere _(use default duration when flexible constraint)_
* launch lonely state
* launch trigger by click
* choose clock frequency