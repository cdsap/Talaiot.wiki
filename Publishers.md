### Publishers
In terms of publishing Talaiot inclide some default Publishers, but at the same time 
you can extend it and create your own publisher for your requirements

#### OutputPublisher
Simple output of the execution of the task. In console, at the end of the build will print by time each task  


| Property  |      Description                      |
|---------- |---------------------------------------|
| disabled  |  Disable the output of the execution  |



#### InfluxDbPublisher
One of the most populars Time Series Db. Talaiot will send to the server defined in the configuration the values collected during the execution


| Property  |      Description                         |
|---------- |------------------------------------------|
| dbName    | Name of the database                     |
| url       | Url of the InfluxDb Server               |
| urlMetric | Name of the metric used in the execution |

#### CustomPublisher
We may have different configurations or different services, Talaiot allows you to setup your favorite environment inside 
customPublisher configuration. 


| Property           |      Description                   |
|------------------- |------------------------------------|
| customPublisher    |  Custom Publisher ( see example)   |


## Creating custom Publishers
The configuration of Dashboards, TimeSeries DB's is different for peojects or companies. 
Talaiot allows you to create your custom Publisher dependenciung of your requirements. 

 The interface Publisher is the basic contract to publish the results of the build

````
interface Publisher {
    fun publish(measurementAggregated: TaskMeasurementAggregated)
}
````
     
The function publish includes the argument `TaskMeasurementAggregated` where includes all the aggregated metrics 
defined in the configuration and the list of tasks executed in the build. 

If we want to create or custom Publisher first of all we have to create our class implementing the `Publisher`:

````
class CustomPublisher : Publisher {

    override fun publish(measurementAggregated: TaskMeasurementAggregated) {

    }
}
````
Therefore we need to implement our logic, could be reporting to another Time/Series environment like Prometheus or generate 
our custom Json implementation to later send it. 


Finally we need to register the Custom Publisher in the `talaiot` configuration:

````
talaiot {
    publishers {
        customPublisher = CustomPublisher()
    }
}
````
Check the wiki to see different examples of custom publishers defined in Java/Groovy.

