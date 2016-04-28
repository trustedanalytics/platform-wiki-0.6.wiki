## System logs

Beginning from version 0.7 TAP deployment will include logsearch stack, which brings log aggregation solution.  
CloudFoundry will write all logs into remote endpoint, where logs are parsed, and stored in json format.  
User GUI (Kibana) is avalaible through new endpoint named `http://logs.<CF-DOMAIN>`  
  
First time ever user after installation needs to do one more step - configure index pattern.  
Simply follow the wizard, and set index pattern to `logstash-*` and time-field name to `@timestamp`.
   
More documentation about Kibana, query language and features can be found here: [https://www.elastic.co/products/kibana](https://www.elastic.co/products/kibana)  
  
Currently (release 0.7) only application's and CloudFoundry's infrastructure logs can be delivered into logsearch.

## CDH logs

All logs from Cloudera Cluster can be viewed through Cloudera Manager WebGUI.  
There is many separate logs for each service, role, etc.  
All aplications running on YARN/SPARK cluster write its logs into HDFS.

For now you can check yarn logs by doing ssh tunel:  
 `ssh -i keyToEnv ec2-user@CDHLauncherIP -D 7181 -L "*:8080:cdh-manager-0:7180"`
  
keyToEnv - you need to have ssh key to login at cloudera nodes. 
Next go to browser network settings (here:Mozilla Firefox) - options -> advanced -> network -> settings. In the tab select `Manual proxy configuration`. in SOCKS Host write localhost, port 7181, check for remote DNS and use SOCKS v5.  
    In your web browser write localhost:8080. Log in to cloudera. Click on yarn, on the top tab select Web UI then ResourceManager Web UI. You will be on YARN webUI. Click on running application, select your application in new window open logs tab. Now you can check your log file.  
  
After making ssh tunel, go to your web browser, write in the panel: localhost:7180, log in to cloudera then write localhost:8088. Now you can check logs for.
