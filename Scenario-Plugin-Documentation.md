# Goals

Provide the required features of a temporal scenario, is the base element of i-score.

# Concepts
## Process

## Scenario

## Interval

### Interval Content

#### Storey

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