# Device explorer

## Goal

It's the representation of the remote objects i-score communicate with. Concretely it is a tree of addresses. Each  each address match to a parameters of the software or hardware that you wish to control.

## Use
No need to have the real remote object connected, you can manage the addresses, create/remove devices, ...

Depending of the protocol used, there is some settings for each address : type of value, domain of possible values, read-only/write-only/read-write, ...

Note : every node of the device tree can have an address but doesn't need to. It can be useful when this node has child(ren).

The score provides facilities when using addresses from device explorer (auto-completion, drag'n'drop ...)