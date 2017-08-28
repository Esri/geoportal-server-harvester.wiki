This page contains description for Harvester Tasks.

in progress

## General

### Add a new task
  * Click on Add button
  * Select an input broker defined earlier through  [Brokers](https://github.com/Esri/geoportal-server-harvester/wiki/Brokers)
  * Select an output broker, the output broker is defined through [Brokers](https://github.com/Esri/geoportal-server-harvester/wiki/Brokers). You can select one or more output brokers, for example: you can harvest to a geoportal instance as well as to a local folder at the same time.
  * Click "Submit" button to add the new task

### Import a task
  * To import a previous exported task (in json format), click on the "Import" button
  * Select the directory and file to be imported
  * Click on "Open" to import the file, it will be imported as a task on the task list
  
## For individual tasks
Following are the actions that can be performed on individual tasks:
    
### run
  * Click the "run" link for an individual task on the "Tasks" page to run the task immediately, you can then check the progress and status of the job by clicking on the "Home" link.
  
### schedule
  * Click the "schedule" link for an individual task on the "Tasks" page to schedule the task to run at a future date/time.
  * Select one of the two options:
  ** Harvest at: to harvest at a particular time
  ** Harvest periodically: define the frequency of the harvesting task
  * Click "Submit" button to schedule the task
  
### export
  * From the tasks page, click the "export" link for an individual task to export the task.
  * The task will be exported to a json file, the file can be imported later to the same or a different harvester instance, avoiding the need to redefine the harvest task again.
  
### remove
  * Click the "remove" link for an individual task on the "Tasks" page to remove the task from the tasks list.
  
### history
  * Click the "history" link for an individual task on the "Tasks" page to view the harvesting history for the task.
  ** Start Time: the time harvesting started.
  ** End Time: the time harvesting ended.
  ** Acquired: the number of records acquired.
  ** Created: the number of records created.
  ** Updated: the number of records updated if the record has been harvested before.
  ** Failed: the number of records failed to harvest
  ** 
  
