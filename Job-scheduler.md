Job scheduling service. The job scheduler allows users to import data from a SQL database into TAP's HDFS. The data can be imported in batch as well as scheduling periodic automatic updates.

### Import data from a SQL database
Inside page `Job Scheduler` you can select `Import data` page to schedule a data import job. You will be prompt to enter some job parameters.

![](https://github.com/trustedanalytics/platform-wiki/blob/master/wikiImages/TAP_job-scheduler_navigation.png)

* `Name` - is a name of your job

![](https://github.com/trustedanalytics/platform-wiki/blob/master/wikiImages/TAP_job-scheduler_job-name.png)

* `JDBC Uri` - this value can be entered directly or you can fill fields above. Required schema of jdbc uri: 
```
jdbc:driver://host:port/database_name
```
![](https://github.com/trustedanalytics/platform-wiki/blob/master/wikiImages/TAP_job-scheduler_jdbc-uri.png) 

* `Username` and `Password` - these are the credentials to connect to the data source

![](https://github.com/trustedanalytics/platform-wiki/blob/master/wikiImages/TAP_job-scheduler_username-password.png)
* `Table` - This is the name of the database table that will be imported into HDFS 

![](https://github.com/trustedanalytics/platform-wiki/blob/master/wikiImages/TAP_job-scheduler_table.png)
* `Destination dir` - This is the directory where you will import data
* `Choose import mode` - there are 3 possible modes: `Append`, `Overwrite` and `Incremental`
  * `Append` - each import will fetch whole table into separate file. Results of previous imports will not be overwritten. Files on hdfs will have names: part-m-00000, part-m-00001 and so on.
  * `Overwrite` - each import will fetch whole table and overwrite results of previous import.
  * `Incremental` - import will fetch records starting from `Value` from specified `Column name`. Each next import will fetch records with `Value` higher then last fetched `Value` from specified `Column name`. We recommend using column which is auto-incremented.  
    * `Column name` - it's column from database, from which `Value` will be checked
    * `Value` - it's value from which you want import database
 
![](https://github.com/trustedanalytics/platform-wiki/blob/master/wikiImages/TAP_job-scheduler_import-mode-incremental.png)
* `Start time` - The start time of your job
  * Be aware that when you enter `Start time` from the past Oozie will try to catch up execution of jobs from the past.
* `End time` - The end time of your job. 
  * `End time` should be always after `Start time`
* `Frequency` - The frequency with which your job will be submitted
* `Timezone` - The id of the time zone of the entered start and end time

![](https://github.com/trustedanalytics/platform-wiki/blob/master/wikiImages/TAP_job-scheduler_set-job-schedule.png)
### Job browser
In page `Job browser` you could see submitted jobs. There are two pages inside: `Workflow jobs` and `Coordinator jobs`.

![](https://github.com/trustedanalytics/platform-wiki/blob/master/wikiImages/TAP_job-scheduler_workflow-jobs.png)
* `Coordintator jobs` - In this page you can see list of coordinator jobs. Coorinator jobs contain configuration and manage to spawn workflow jobs. You can click on `See details` to get additional information.
  * `Details` - Additional information about coordinator job

![](https://github.com/trustedanalytics/platform-wiki/blob/master/wikiImages/TAP_job-scheduler_coordinator-jobs_details.png)
  * `Started workflow jobs` - List of workflow jobs spawned by coordinator job. Each workflow job on the list have `See details` field, whcich will redirect you to selected workflow job details.

![](https://github.com/trustedanalytics/platform-wiki/blob/master/wikiImages/TAP_job-scheduler_coordinator-started-workflows.png)
* `Workflow jobs` - In this page you can see list of workflow jobs. Workflow job represent import from database to hdfs.  You can click on `See details` to get additional information.
  * `Details` - Additional information about workflow job

![](https://github.com/trustedanalytics/platform-wiki/blob/master/wikiImages/TAP_job-scheduler_workflow-jobs_details.png)
  * `See logs` - Here you can see logs related to workflow job

![](https://github.com/trustedanalytics/platform-wiki/blob/master/wikiImages/TAP_job-scheduler_see-logs.png)

