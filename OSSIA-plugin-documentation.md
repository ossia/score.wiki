# OSSIA plugin

## Goals

This plugin is used for the execution part, as it implements the link between i-score and the model API.

It is also used for the network purpose, as the API offer some protocols (minuit, OSC, ...).

The API is include as a [submodule](https://github.com/OSSIA/API).

## Concept
On edition time, user can declare devices in the Explorer. After what some communication is enable between the remote device and i-score : minuit device can be explored, messages can be send out without using the scenario, and so on ...

When user ask for an execution, the OSSIA plugin translate the model of the score, as described in i-score, to a model as described by the API and then apply on it the different transport action : play/stop/fast forward, ...

The Local Device is implemented here.