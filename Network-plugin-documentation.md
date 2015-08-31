# Network plugin

The network plug-in has two parts : 

## Live editing
This part is concerned with the editing of a document with multiple simultaneous people.

The basic premise is that there is a single "virtual" document, which is shared by all.
Editing is done by using the Command pattern : each Command one does is sent to other computers.

To prevent bad things from happening, the `ObjectLocker` exists.

It allows an ongoing command to block the relevant edited objects on other computers from being edited.

For instance if someone moves a constraint in his computer, the other computers won't be able to touch this scenario.

However, we still have to handle the case where a parent constraint is deleted while somebody else edits it : the master should be able to send a "rollback" signal to the computer currently doing the command.

## Distributed execution

This is described in detail in a report.

The idea is to have constraints be able to run on different computers.

There are multiple concepts : 

- Client : a client is a computer.
- Groups : a group contains multiple clients. Elements of a scenario can be assigned to a group (e.g. a constraint).
- Permissions : A permission maps a client and a group. For instance, a client can have no permission on a group, write permission and execution permission.

For instance a constraint can be assigned to the "audio" group, and a 