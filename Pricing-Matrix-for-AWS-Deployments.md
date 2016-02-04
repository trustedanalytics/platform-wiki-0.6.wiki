> [Wiki Home](Home) ▸ **Pricing Matrix for AWS Deployments**

The following breakdowns are only suggestions.  Please note:
 - **The deployment phase requires approximately 10 more instances than the total claimed by the platform after the deployment is finished.**
 - Price estimates are based on one-year reserved instance prices for US-East-1 region.
 - Assumes Cloud Foundry apps are 1 GB in size, with low CPU and disk utilization.
 - The workload will ultimately determine the horizontal and vertical sizing.
 - Docker Services should **never** be run in Production mode. 
 - Sizing for CDH environments must be confirmed.

<br>
##### Minimal deployment

|Options|Size|QTY|$/Hr|Ext$/Hr|RAM (GB)|CPU|
|-----------|------------|----:|------:|---------:|---------:|----:|
|**Cloud Foundry**|
||c3.large|3|0.105|0.315|11.25|6|
||m3.large|2|0.133|0.266|15|4|
||m3.xlarge|2|0.266|0.532|30|8
|*Bosh*|m3.medium|1|0.067|0.067|3.75|1|
|*nginx*|m3.medium|1|0.067|0.067|3.75|1|
|**Docker Services**|
||m3.large|1|0.133|0.133|7.5|2|
|**CDH**|
|*Basic*|m3.xlarge|7|0.266|1.862|105|28
|*+ Kerberos*|||||||
|*+ HA(N\A)*|||||||
|**Misc**|
|*Bastion*|m3.medium|1|0.067|0.067|3.75|1|
|*Consul*|t2.medium|3|0.052|0.156|4|2|
|*CDH-Launcher*|t2.small|1|0.026|0.026|2|1|
||
|**Totals**||22||3.497|186|54||


<br>
##### Single availability zone, 10 apps (smallest possible)

|Options|Size|QTY|$/Hr|Ext$/Hr|RAM (GB)|CPU|
|-----------|------------|----:|------:|---------:|---------:|----:|
|**Cloud Foundry**|
||c3.large|5|0.105|0.525|18.75|10|
||m3.large|4|0.133|0.532|30|8|
|**Docker Services**|
||m3.large|1|0.133|0.133|7.5|2|
|**CDH**|
|*Basic*|m3.xlarge|7|0.266|1.862|105|28
|*+ Kerberos*|||||||
|*+ HA(N\A)*|||||||
|**Misc**|
|*Nat*|t2.small|1|0.026|0.026|2|1|
|*Bastion*|m3.medium|1|0.067|0.067|3.75|1|
|*Bosh*|m3.medium|1|0.067|0.067|3.75|1|
|*CDH-Launcher*|t2.small|1|0.026|0.026|2|1|
||
|**Totals**||21||3.238|172.75|52||


<br>
##### Single availability zone, 100 apps

|Options|Size|QTY|$/Hr|Ext$/Hr|RAM (GB)|CPU|
|-----------|------------|----:|------:|---------:|---------:|----:|
|**Cloud Foundry**|
||c3.large|10|0.105|1.05|37.5|20|
||m3.large|1|0.1333|0.133|7.5|2|
||m3.xlarge|10|0.266|2.66|150|40|
||m3.2xlarge|0|0.532|0|0|0|
|**Docker Services**|
|*Basic*|m3.2xlarge|1|0.532|0.532|30|8
|**CDH**|
|*Basic*|m3.xlarge|10|0.266|2.66|150|40
|*+ Kerberos*|m3.large|1|0.133|0.133|7.5|2|
|*+ HA(N\A)*|||||||
|**Misc**|
|*Nat*|t2.small|1|0.026|0.026|2|1|
|*Bastion*|m3.medium|1|0.067|0.067|3.75|1|
|*Bosh*|m3.medium|1|0.067|0.067|3.75|1|
||
|**Totals**||36||7.328|392|115||


<br>
##### Dual availability zone (HA), 100 apps

|Options|Size|QTY|$/Hr|Ext$/Hr|RAM (GB)|CPU|
|-----------|------------|----:|------:|---------:|---------:|----:|
|**Cloud Foundry**|
||c3.large|20|0.105|2.1|75|40|
||m3.large|1|0.133|0.133|7.5|2|
||m3.xlarge|16|0.266|4.256|240|64|
||m3.2xlarge|0|0.532|0|0|0|
|**Docker Services**|
|*Basic*|m3.2xlarge|1|0.532|0.532|30|8
|**CDH**|
|Basic|m3.xlarge|12|0.266|3.192|180|48
|*+ Kerberos*|m3.large|1|0.133|0.133|7.5|2|
|*+ HA*|m3.xlarge|1|0.266|0.266|15|4
|**Misc**|
|*Nat*|t2.small|1|0.026|0.026|2|1|
|*Bastion*|m3.medium|1|0.067|0.067|3.75|1|
|*Bosh*|m3.medium|1|0.067|0.067|3.75|1|
||
|**Totals**||55||10.772|564.5|171||


<br>
##### Dual availability zone (HA), 1000 Apps

|Options|Size|QTY|$/Hr|Ext$/Hr|RAM (GB)|CPU|
|-----------|------------|----:|------:|---------:|---------:|----:|
|**Cloud Foundry**|
||c3.large|20|0.105|2.1|75|40|
||m3.large|1|0.133|0.133|7.5|2|
||m3.xlarge|0|0.266|0|0|0|
||m3.2xlarge|70|0.532|37.24|2100|560|
|**Docker Services**|
|*Basic*|m3.2xlarge|1|0.532|0.532|30|8
|**CDH**|
|*Basic*|m3.2xlarge|12|0.532|6.384|360|96|
|*+ Kerberos*|m3.large|1|0.133|0.133|7.5|2|
|*+ HA*|m3.2xlarge|1|0.532|0.532|30|8|
|**Misc**|
|*Nat*|t2.small|1|0.026|0.026|2|1|
|*Bastion*|m3.medium|1|0.067|0.067|3.75|1|
|*Bosh*|m3.medium|1|0.067|0.067|3.75|1|
||
|**Totals**||109||47.214|2619.5|719||