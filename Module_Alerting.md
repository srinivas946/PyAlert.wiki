## Alerting:
PyAlert tool doesn’t contains Co-relation system, but instead it will alert the scenario based on the rules written by the user.<br/>
 Input for Alerting is elastic search data. Elastic Search provides REST API to interact with it. Using that REST API when ever user write a rule, PyAlert automatically converts that rule to elastic search query. Based on the query elastic search fetch the respective results with in fraction of seconds.
### WorkFlow:
* Elasticsearch results are given to Parser module, where this module convert JSON input into user defined field conversion and assign event Id’s to each and every event that appears to it.
* Rule Trigger Class is the Parent Class for Parser where it applies the rule to trigger an alert based on user defined timeframe and aggregation.
* QueryMaker Module converts user defined rules written in Yaml files to elasticsearch queries and return the query to Alert_Engine Class
* Alert_Engine Loops all the indices available in elasticsearch and offers multi-threading for each and every index. Rule_Trigger class object is created to apply the rules for the events flow.
* If any set of event matches with the rule and aggregation provided by the user an alert will trigger with an alerted as epoch timestamp.

![Alerting_Module](https://github.com/srinivas946/PyAlert/blob/master/Images/Alert_Engine.jpg)

**Note**: Make Sure ElasticSearch Index and Rules Folder names must be similar
### Procedure to Follow while using Alerting Module:
* Write Rules in Yaml files which are located in Alert_Rules Folder, In Alert_Rules folder create a folder with the name simiar to elastisearch index name and store the rules in it.
* A Sample Rule file is available in the provided code, use the same syntax for creating rules.
* If you want to write a parser for the elasticsearch output (JSON) data. Then  go for the JSON_Parsers Folder, which is available in Settings folder, create a text file to write parser for respective elasticsearch index, make sure the file name is similar to the elasticsearch index name. After creating the file open the file and write the section name “[Parser]” below are the fields of your choice to parse json data. A Sample file is available for your reference in the provided code.
* Run  the Script, where Alert_Engine queries the elasticsearch based on user defined rules, alert will trigger with timeframe and aggregation provided. 
