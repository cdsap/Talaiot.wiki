With the metrics configuration we can adapt our requirements to the data we are adding on the information for 
every task.
The Default Configuration of Metrics includes:

Basic Metrics + gitMetrics + Performance metrics

But is possible that this solution doesn't solve your problem, and we offer the next configuration

| Property               |      Description                               |
|----------------------- |------------------------------------------------|
| gitMetrics             |Enable/Disable Git Metrics                             |
| performanceMetrics     |Enable/Disable Performance Metrics                     |
| customMetrics          |Confioguration to add new metrics (see example) |
| gradleMetrics          |Enable/Disable Gradle Metrics |

#### BaseMetrics
|  Values               |
|----------------------- |
| user             |
| project     |
| buildId          |
| os          |



#### PerformanceMetrics
Extracted from   Gradle Root's project configuration  and runtime Environment

|  Values               |
|----------------------- |
| totalMemory             |
| freeMemory     |
| maxMemory          |
| Xmx          |
| MaxPermSize          |


#### GitMetrics
|  Values               |  
|----------------------- | 
| gitUser             |
| branch     |         

#### GradleMetrics       
Extracted from Gradle Root's project configuration
        
|  Values               |     
|----------------------- |    
| gradleCaching             |       
| gradleDaemon     | 
| gradleParallel     | 
| gradleConfigurationOnDemand     | 
| gradleVersion     | 
               
 
               