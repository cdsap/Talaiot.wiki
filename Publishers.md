## Publishers
In terms of publishing Talaiot include some default Publishers, but at the same time
you can extend it and create your own publisher for your requirements

### Predefined Publishers


| Property           |      Description                                                                                       |
|------------------- |--------------------------------------------------------------------------------------------------------|
| OutputPublisher    | Publish the results of the build on the console, this Publisher will only print the task name and duration |
| InfluxDbPublisher  | Publish the results of the build to the InfluxDb database defined in the configuration                |


#### OutputPublisher
Publish the results of the build by duration and task

##### OutputConfiguration

| Property  |      Description                      |
|---------- |---------------------------------------|
| order  |  Disable the output of the execution  |
| numberOfTasks  |  Disable the output of the execution  |


##### Example
```
  talaiot {
      publishers{
        outputPublisher
      }
  }
```


```
:consumer-server:domain-server:clean : 1 ms
:consumer-server:repository-server:clean : 1 ms
:consumer-server:server:clean : 2 ms
:core-network:clean : 3 ms
:core-domain:clean : 7 ms
¯\ :consumer-android:repository-android:clean : 39 ms
¯\_(ツ)_/¯ ¯\_(ツ)_/¯ ¯\_(ツ)_/¯ ¯\_(ツ)_/¯ ¯\_(ツ)_/¯ :consumer-android:app:clean : 832 ms
```


#### InfluxDbPublisher
Publish the results of the build to an InfluxDb server defined in the configuration.
It will append all the metrics as Tags defined in the Talaiot Configuration
It follows the InfluxDb Line protocol.

##### InfluxDbConfiguration

| Property  |      Description                         |
|---------- |------------------------------------------|
| dbName    | Name of the database                     |
| url       | Url of the InfluxDb Server               |
| urlMetric | Name of the metric used in the execution |

##### Example

```
talaiot {
    logger = LogTracker.Mode.INFO
    publishers {
        influxDbPublisher {
            dbName = "tracking"
            url = "http://localhost:8086"
            urlMetric = "tracking"
        }
    }
}

```
With this configuration, once the build is finished it will send to the url `http://localhost:8086/write?db=tracking` the results.

If we have activated the option if Info we can see the content generated:
```
tracking,state="EXECUTED",task=":consumer-server:repository-server:clean",gradleCaching="true",gradleVerion="5.1",d8="true",availableProcessors="12",Xmx="8G",MaxPermSize="512m",user="ivillar",project="Kotlin-Client-Server",buildId="db36fba5-4d56-4876-8a9b-9860e3cdc1a0",os="MacOSX-10.13.6"  value=1
tracking,state="EXECUTED",task=":consumer-server:server:clean",gradleCaching="true",gradleVerion="5.1",d8="true",availableProcessors="12",Xmx="8G",MaxPermSize="512m",user="ivillar",project="Kotlin-Client-Server",buildId="db36fba5-4d56-4876-8a9b-9860e3cdc1a0",os="MacOSX-10.13.6"  value=2
```



#### CustomPublisher
We may have different configurations or different services in our companies and not always InfluxDb is the solution selected. Talaiot allows you to setup your favorite environment inside `customPublisher` configuration:

| Property           |      Description                   |
|------------------- |------------------------------------|
| customPublisher    |  Custom Publisher defined          |


To create a new Publisher we need to implement the interface `Publisher`:

 ````
interface Publisher {
    fun publish(measurementAggregated: TaskMeasurementAggregated)
}
````

The function publish includes the argument `TaskMeasurementAggregated` where includes all the aggregated metrics defined in the configuration and the list of tasks executed in the build.


##### Implementing custom Publisher
In this example we want to generate a Json Publisher, we are going to generate a Json File for all the
tasks executed in a build:

###### KTS
````
class JsonPublisher : Publisher {

    override fun publish(measurementAggregated: TaskMeasurementAggregated) {

    }
}
````
Once we have the definition only we need to implement the transfdormation to Json and storing
the data.

###### Groovy
In case you are using Groovy as build system language, you can create your customer Publishers within the `buildSrc` folder. Remember to include the dependency of Talaiot. Example:
```
class JsonPublisher implements Publisher {

    @Override
    void publish(@NotNull TaskMeasurementAggregated measurementAggregated) {
    }
}
```

##### Registering custom Publisher

Finally we need to register the Custom Publisher in the `talaiot` configuration:

###### KTS
````
talaiot {
    publishers {
        customPublisher = CustomPublisher()
    }
}
````

###### Groovy
```
talaiot {
    publishers {
        customPublisher(new JsonPublisher())
    }
}
```
