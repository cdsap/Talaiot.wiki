## Metrics
Metrics help us to add more information in the execution of every task. For instance, in a Time/Series configuration it will help us to filter and group the information to bife a better response regarding the analysis of perfomance issues.
Talaiot offers some Predefined Metrics grouped by category and allows you to create your custom metrics.
The only required metrics on every buld are the `baseMetrics`. You can disable all the metrics if you want


### Predefined Metrics
| Property               |      Description                               |
|----------------------- |------------------------------------------------|
| baseMetrics            |Basic metrics of the Project                    |
| gitMetrics             |Metrics  relate to the git configuration        |
| performanceMetrics     |Metrics relatefd to the values of memory and cpu|
| gradleMetrics          |Metrics related to the configuration of Gradle  |

### Configuration Predefined Metrics

#### BaseMetrics
|  Values                |
|----------------------- |
| user                   |
| project                |
| buildId                |
| os                     |


#### PerformanceMetrics
|  Values               |
|-----------------------|
| Number Of Cores       |
| Xmx                   |
| Xms                   |
| MaxPermSize           |


#### GitMetrics
|  Values               |
|-----------------------|
| gitUser               |
| branch                |

#### GradleMetrics

|  Values                    |
|--------------------------- |
| gradleCaching              |
| gradleDaemon               |
| gradleParallel             |
| gradleConfigurationOnDemand|
| gradleVersion              |

### Disabling metrics from the execution
As we mentioned earlier we can disable the execution of the metrics. By default all
metrics are enabled.

Example ignoring GitMetrics and PerformanceMetrics
```
talaiot {
    metrics {
        gitMetrics = false
        performanceMetrics = false
    }
}
```


### Extending  custom metrics
If you need to add more information on the builds you can add more metrics under the `customMetrics` on the `MetricsConfiguration`

````
talaiot {
    metrics {
        customMetrics( "versionApp" to $version,
                       "customProperty" to getCustomProperty()
                      )
    }
}
````
