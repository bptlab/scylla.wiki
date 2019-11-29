Several abstract classes are defined as entry points for developers to write plug-ins. In the following figure, they are categorized into the different stages of simulation: parsing,
initialization, execution, and reporting. 

![](https://user-images.githubusercontent.com/15227311/34771046-7118be7a-f603-11e7-95b6-d44cfd0628e3.png)

The _ParserPluggable_ offers an entry point to the input parsers, such that new simulation input, e.g., a new BPMN element, can be parsed. During initialization of the DES simulation model, the DESMO-J distribution for the arrival rate and activity distributions are set. The entry point _DistributionConversionPluggable_ allows the initialization of additional distributions. While executing a simulation experiment, events are generated, stored in queues, and if an event occurs, their event routines are executed which usually results in new events. Different entry points are available to influence DES events: _EventCreationPluggable_ to generate new type of events, _EventSchedulingPluggable_ to influence the scheduling of events, and _EventOrderTypePluggable_ to adapt the priorities of events and changing their order in the queues. For influencing the implemented BPMN behavior of the simulator, two entry points exist: one on the process instance level – _ProcessInstanceGenerationEventPluggable_– and one on the BPMN events level – BPMNConstructsPluggable. The latter ones include several sub-classes to influence the behavior of the minimum set of BPMN elements supported by the basic simulator, for instance, _BPMNStartEventPluggable_, _TaskEnableEventPluggable_. The _ExternalEventPluggable_ offers the opportunity to add behavior which is not strictly related to a single process instance, but to the general behavior of business process simulation.

Existing Plugins:
* [[BatchActivity|BatchActivity-Plugin]]
* [BoundaryEvent](https://github.com/bptlab/scylla/wiki/BoundaryEvent-Plugin)
* BpmnError
* Bpmn Escalation
* Bpmn Timer
* [DataObject](https://github.com/bptlab/scylla/wiki/DataObject-Plugin)
* [EventArrivalRate](https://github.com/bptlab/scylla/wiki/EventArrivalRate-Plugin)
* Event Order_basic
* [[Exclusive Gateway|Exclusive-Gateway-Plugin]]
* [EventBased Gateway](https://github.com/bptlab/scylla/wiki/Event-Based-Gateway-Plugin)
* Inclusive Gateway
* [StatsLogger](https://github.com/bptlab/scylla/wiki/StatsLogger-Plugin)
* Subprocess
* XesLogger