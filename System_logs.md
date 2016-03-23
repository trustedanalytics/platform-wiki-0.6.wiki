## System logs

Beginning from version 0.7 TAP deployment will include logsearch stack, which brings log aggregation solution.  
User GUI (Kibana) is avalaible through new endpoint named `http://logs.<CF-DOMAIN>`  
  
First time ever user after installation needs to do one more step - configure index pattern.  
Simply follow the wizard, and set index pattern to `logstash-*` and time-field name to `@timestamp`.
   
More documentation about query language and features can be found here: [https://www.elastic.co/products/kibana](https://www.elastic.co/products/kibana)  
  
Currently (release 0.7) only application's and CloudFoundry's infrastructure logs can be delivered into logsearch.