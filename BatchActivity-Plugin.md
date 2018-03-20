## XML Tag Name
<!--
`batchActivity` for now.  
(In future commits the batchActivity definition will be moved into extension objects of the BPMN file)
-->
There is now tag in the simulation file. All the information needed will be provided in the BPMN file as extension attributes. You will se details in the next chapter.
## Short description
Batch processing enables a business process, which usually acts on a single item, to bundle the execution of
groups of process instances for particular activities in order to improve its performance.  
Each `batchActivity` has four Attributes:
- `maxBatchSize`, an integer, that defines how many processes can be executed together.
- `activationRule`, which can be either a `thresholdRule` or a `minMaxRule`. That defines when a batch is enabled to be executed.
- `groupingCharacteristic` which holds several `processVariable`s. They reference to fields of [data objects](https://github.com/bptlab/scylla/wiki/DataObject--Plug-in) which define the parameters(s) that have to be same, so that *equal* objects will be processed together.
- (Later, there should be an extra parameter that lets you define whether the instances are processed paraller or sequential. At the moment, they are processed parallel).

An example for a `batchActivity` in the simulation file:
```xml
<bsim:batchActivity>
	<bsim:maxBatchSize>3</bsim:maxBatchSize>
	<bsim:activationRule>
		<bsim:minMaxRule minInstances="1" minTimeout="PT0S" maxInstances="2" maxTimeout="PT30M"/>
	</bsim:activationRule>
	<bsim:groupingCharacteristic>
		<bsim:processVariable>Order.CustID</bsim:processVariable>
	</bsim:groupingCharacteristic>
</bsim:batchActivity>
```
and the corresponding [dataObject](https://github.com/bptlab/scylla/wiki/DataObject--Plug-in) , which is also defined in the simulation file

```xml
<bsim:dataInput id="DataObjectReference_04zmr4a" name="Order" >
	<bsim:field name="CustID" type="string">
		<bsim:arbitraryFiniteProbabilityDistribution>
			<bsim:entry value="A" frequency="1"></bsim:entry>
			<bsim:entry value="B" frequency="2"></bsim:entry>
			<bsim:entry value="C" frequency="4"></bsim:entry>
		</bsim:arbitraryFiniteProbabilityDistribution>
	</bsim:field>
</bsim:dataInput>
```

## Dependencies to other plugins
Deactivate the subProcess plugin, they exclude each other.

## Collaborations 
If the XES-Logger is active, the batch activities will be logged in there.

## Detailed description 
