Note : look at the last change date ! Since it's a project based on research, some name can change over time.

### Automation
[Process](Glossary#process). Association of a curve and an address, it represents a remote value as function of time.

### Address
Minimal element of a [device](Glossary#device), it's a particular node that correspond to a remote variable. An address can be : 
* write only (message)
* read only 
* read and write (parameter)

other settings are available, some are depending of the protocol used.
### Condition
Boolean expression carried by an [event](Glossary#event). Default is TRUE. When a [timenode](Glossary#timenode) is launched, we check the conditions of all of its events. For each, if True, the [states](Glossary#states) of the event are launched, else they are disposed.

### Constraint
Non-punctual temporal object. It forces chronology between two states, by setting a min and a max duration to wait between the execution of the states. It can contain [processes](Glossary#process). 

_About processes :_
The constraint is a local time master : launch processes, can force them to stop. At each tick of his own clock, constraint ask processes for their states.

_About duration :_
* When min = max, we talk about rigid constraint. Otherway it's flexible. 
* min can be null, max inifinite
* In i-score there's a default duration, used for displayed purpose AND for 'play from here' feature 

### Device
We name 'Device' a remote object represented by list of readable/writable/listenable parameters. Example : a Max/MSP patch, a MIDI instrument. We represent a device as a tree of node that can be addresses.

### Event
Punctual object, it contains a group of states (at least one) sharing a same condition. It's carried by a timenode.

### Explorer
Panel containing device information. It shows the addresses as a tree, and columns contain settings for each one.

### Inspector
Panel containing information about the selected objects. Example : a constraint Inspector show durations and the processes contained in.

### Minuit
One of the supported protocol. Looks like OSC with a query system. [More on github](https://github.com/Minuit/minuit).

### Node (device)
Minimal element of a device, it can have one (and only one) address. Other way, it should have child(ren). A node can have both children and an address.

### OSC
One of the supported protocol. Ask the Internet for [more](https://en.wikipedia.org/wiki/Open_Sound_Control)

### Process
A temporal element contained in a constraint. Some processes are already existing (like scenario, automation, JS) but more will come in the future.

### Process View Model
In the future processes could have many kind of view, like a temporal and a logical view for a scenario. For now, there's only one.  
Process View are displayed in a slot.

### Rack
Graphical element that contains one or many slots (one below the others), attached to a constraint.

### Scenario
The base. It's the main process of i-score. It contains a temporal structure, made by states, events, constraints and timenodes.

### State
Punctual object, it contains message that will be send when the state is played.
It's a part of an event. It can have an only previous constraint and an only next constraint. Launching a state mean launching its next constraint.

### Slot
Graphical element that contains one or many process views stacked, allowing to edit the topmost one. A slot is a part of a Rack.

### TimeNode
Punctual object, it contains at least one event. It doesn't have a date before his execution, but it is available during an interval (determined by its previous contraints).
When his date is determine in execution, it launches the check of all conditions of his events. It can be interactiv with a trigger.

### Trigger
Boolean expression that can be carried by a timenode. When the timenode is in its interval of availability, this expression is checked each tick. When true, the timenode is launched : it's date is fixed and his events are launched (depending on their own conditions).
