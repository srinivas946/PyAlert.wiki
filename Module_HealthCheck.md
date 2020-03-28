## Health_Check:
Logstash provides REST API to monitor it. Using REST API we can find the Statistics of JVM (Java Virtual Machine), Pipelines, OS, CPU, Events (In and Out).
### WorkFlow:
* When you select for health check. Logstash_HC Class queries to Logstash for  all the information related to logstash.
* REST API’s related to logstash are stored in configuration file
* Health Check Information is presented to output in command line with formatted way.

![Health_Check_Module](https://github.com/srinivas946/PyAlert/blob/master/Images/Health_Check.jpg)
