## XML Tag Name
None

## Short description
This plugin creates the output for the resource utilization. This output contains information and mainly statistics about the simulated processes with their instances and activities as well as the used resources.

## Dependencies to other plugins
None

## Collaborations 
Can be visualized with the [scylla-ui](https://github.com/bptlab/scylla-ui/wiki).

## Detailed description
To comprehend a simulation, we need an easy presentation of the results.
The StatsLogger genereates a XML file with the most interesting data in it. This output file also represents the link between [scylla](https://github.com/bptlab/scylla/wiki) and the [scylla-ui](https://github.com/bptlab/scylla-ui/wiki) and can also be used as an interface for other applications.

```xml
<resourceUtilization>
    <configuration/>
    <processes>
        <process>
            <cost/>
            <time>
                <flow_time/>
                <effective/>
                <waiting/>
                <off_timetable/>
            </time>
            <instances>
                <instance>
                	<cost/>
                	<time/>
                </instance>
            </instances>
            <activities>
                <activity>
                    <id/>
                    <name/>
                    <cost/>
                    <time>
                        <duration/>
                        <waiting/>
                        <resources_idle/>
                    <time/>
                </activity>
            </activities>
        </process>
    </processes>
    <resources>
        <resource>
            <type/>
            <cost/>
            <time/>
        </resource>
    </resources>
</resourceUtilization>
```