## XML Tag Name
None

## Short description
This plug in adds support for BPMN event based gateways. Dependent on which task/event of all outgoing flows will occur first, this flow will be followed and all other will be canceled.

## Dependencies to other plugins
None specific, but any form of event arrival plugin should be used in order to achieve events that are not triggered immediately after the gateway.

## Collaborations 
This plugin can be used in combination with the [EventArrivalRate plug in](https://github.com/bptlab/scylla/wiki/EventArrivalRate-Plug-in).

## Detailed description 
EventBased Gateways do not have to be described in the simulation file, it is enough to model them in the BPMN file as usual.  
This plugin extends the `GatewayEventPluggable` with `EventbasedGatewayEventPlugin.java`. In the course of this all events or tasks of the outgoing flows will be scheduled. If they are not the first, they will be canceled.