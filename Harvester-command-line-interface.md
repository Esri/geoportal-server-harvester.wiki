##Harvester Command Line Interface

Command Line Interface application is a Java application designed to run harvesting tasks outside harvester web application. It might be usefull for any use case when the harvesting job shall be integrated with the operating system, for example to schedule job through Unix cron tab mechanism.

###General syntax:
```
java -jar harvest.jar [options] [-file <file>] | [-task <task definition>]
```
where:  

options are:  
```
   -h,--help : to display help  for the harvest command   
   -v,--version : to display harvester version number  
   -V,--verbose : to receive more detailed information during harvesting  
```	
commands are:	
```
   -f,--file <arg>  : to perform harvesting by the task defined in a file, you can either use a file can exported from the harvester application () or create the file manually.  
   -t,--task <task definition> : to perform harvesting by the task defined at the command line, this will be involve entering all the   
```	
###Task definition syntax:   




		