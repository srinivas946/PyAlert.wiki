## Reporting:
PyAlert offers Reporting System based on Daily, Weekly and Monthly timeframes. Output Formats are of type Word, PPT, CSV, JSON.<br/>
Input for Reporting Module is Elasticsearch which is similar to Alerting Module. User can define his own rules to generate report using Yaml Files, those yaml files are convert to elasticsearch queries by PyAlert.
### WorkFlow:
* Elasticsearch results are pushed to parser class where it converts the output data of elasticsearch into field format defined by the user while writing the parser.
* Report_Engine class reads requests the query from the QueryMaker Class. 
* QueryMaker Class converts user defined rule written in Yaml file into elasticsearch query. This query is given to Report_Engine class later this query is used to fetch the elasticsearch results which is done by Parser class
* Report_Engine creates an object for Output_Formatting Class. Based on user defined output format and timeframe, the report will be generated in”Generated_Reports” Folder.

![Reporting_Module](https://github.com/srinivas946/PyAlert/blob/master/Images/Report_Engine.jpg)

### Procedure to Follow while using Reporting Module:
* Write Rules in Yaml files which are located in Report_Rules Folder, In Report_Rules folder create a folder with the name simiar to elastisearch index name and store the rules in it.
* A Sample Rule file is available in the provided code, use the same syntax for creating rules.
* If  you want to write a parser for the elasticsearch output (JSON) data. Then  go for the Report_Parsers Folder, which is available in Settings folder, create a text file to write parser for respective elasticsearch index, make sure the file name is similar to the elasticsearch index name. After creating the file open the file and write the section name “[Parser]” below are the fields of your choice to parse json data. A Sample file is available for your reference in the provided code.
* Run  the Script, where Report_Engine queries the elasticsearch based on user defined rules, alert will trigger with timeframe and aggregation provided.
