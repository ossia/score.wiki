Note : actions are available in menubar, context menu, shortcurs and inspector.

# Edition
## Scenario Structure Creation
_A [scenario](https://github.com/OSSIA/i-score/wiki/Glossary#scenario) is a group of [states](https://github.com/OSSIA/i-score/wiki/Glossary#state) linked by [constraints](https://github.com/OSSIA/i-score/wiki/Glossary#constraint). The workflow we offer is about creating states. Constraints are mostly generated automatically depending of the way the states are created_

### State linked with the start
_with and without item selected in device explorer (state filled in with selection)_
* on click on scenario background
* on drag from another state
* on click on an [event](https://github.com/OSSIA/i-score/wiki/Glossary#event)

### "Flying" Element 
_will not be played until it's connected 'from the left' with the scenario_
* drop from the [explorer](https://github.com/OSSIA/i-score/wiki/Glossary#explorer)
* copy-paste elements
* record [automation](https://github.com/OSSIA/i-score/wiki/Glossary#automation) in new constraint

### Constraint
_Offten automatically created on state creation_
* drag from a state to another

### Sequence
_not already a real object : it's a propagation of namespace on state creation_
* drag from an existing state

### Split
* split an event in two (usefull to have many conditions synchronised)
* split a [timenode](https://github.com/OSSIA/i-score/wiki/Glossary#timenode) in two

***

## Device related objects
_A [device](https://github.com/OSSIA/i-score/wiki/Glossary#device) is a represented as a tree of [addresses](https://github.com/OSSIA/i-score/wiki/Glossary#address)_
### Device
* protocols : minuit, osc
* load xml file
* add child to a node

### Interaction
* add [condition](https://github.com/OSSIA/i-score/wiki/Glossary#condition) on event
* add [trigger](https://github.com/OSSIA/i-score/wiki/Glossary#trigger) on timenode

### Process
* add new [process](https://github.com/OSSIA/i-score/wiki/Glossary#process) in constraint
* interpolate states
* record automation

***
## Move item
### Scenario
_enable in each mode (scale, grow/shrink)_
* move state/event/timeNode to change duration _(= horizontally)_
* move constraint vertically
* move/resize [slot](https://github.com/OSSIA/i-score/wiki/Glossary#slot)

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
* add new [process view](https://github.com/OSSIA/i-score/wiki/Glossary#process-view-model)
* add a [slot](https://github.com/OSSIA/i-score/wiki/Glossary#slot) _(= a box containing process views)_
* add a [rack](https://github.com/OSSIA/i-score/wiki/Glossary#rack) _(= a set of slots)_

### Browse in scenario
* set any constraint in fullview
* change rack

### Browse in selection
* [inspector](https://github.com/OSSIA/i-score/wiki/Glossary#inspector) for selected elements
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

***
# Save
* save in a compact binary file
* save in JSON, human-readable file (_be careful before editing !_)

In some addons and for research purpose, other exports are possible (like temporal automatas)

***
# Settings
We try put things in settings when needed. Example : 
* execution rate
* color skin
* shortcuts (come as soon as possible ... )
