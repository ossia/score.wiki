# Automation

An automation is the well-known concept from most DAWs and multimedia authoring software : one draws a curve on-screen and maps it to an endpoint (for instance the gain of a guitar amplifier) and values are sent to update the endpoint.

The automation plug-in in i-score is made of two parts : 
* The Curve which represents the raw data.
* The Automation which adds a semantic context and process capabilities.

Most notably, the curve values are all between 0 and 1; it's the work of the automation to map them to the correct temporal (x) and value (y) domains. 

## Curve
The curve is a reusable component that allows representation and edition of linear numeric data.

At the highest level, a curve is the `f` in `f(x) = y`. The only restriction is the domain : x and y are between 0 and 1.

### Model
The curve is made of segments. Segments can be dynamically loaded in plug-ins.
Each segment has a start and an end, as well as optional previous and following segments. 

A segment can have two special parameters that can be controlled with the vertical and horizontal mouse movements. For instance, for a `sin` segment it would be amplitude and frequency. More parameters are possible, however they will have to be edited by hand, in the inspector for instance.

#### Creating a new segment
One can make for instance a segment to correspond to any function he wishes, by reimplementing the interfaces like `PowerSegment{Factory,Model,Serialization}` does.

### Curve state machine
Editing on a curve is based on a state machine, like for the scenario.

There is a selection tool, and a point move tool. 

A "draw" tool should be written, too.

#### Curve edition facilities
There are two options while editing a curve : 
* Lock between points : when moving a point, this will prevent it from going before his previous point (or the beginning) and after his following point (or the end).
* Edition modality : if a point is not locked, there are two possible behaviours, inspired from different authoring software.
    * Don't suppress on overlap
    * Suppress on overlap

If we start from this : (the red arrow is the mouse movement).

 ![Base](https://raw.githubusercontent.com/OSSIA/i-score/master/Documentation/Wiki/images/base.png)

Without suppress on overlap : 

 ![No suppression](https://raw.githubusercontent.com/OSSIA/i-score/master/Documentation/Wiki/images/no_suppr.png)

With suppress on overlap : 

 ![Suppression](https://raw.githubusercontent.com/OSSIA/i-score/master/Documentation/Wiki/images/suppr.png)

#### Command objects


### Curve commands