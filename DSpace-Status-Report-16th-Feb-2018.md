<p align="center">
<b> DSpace Deployment in AWS<br>
Weekly Status Report<br>
For week ending 16/02/2018 </b>

Milestone|Planned Date|Actual Dates|Comments
--------|:-----------:|----------:|----------|
**Category 9** 
|**Task 4**: Experimentation on automated installation & upgrade for the application architecture on AWS|12-Feb-18|16-Feb-18|Done
**Category 10**
|**Task 5**: Testing , Integration & Recommendations|12-Feb-18|16-Feb-18|In progress

**Week’s Plan**

Category 10

### **Category 10's Summary**

Experimentation on automated installation & upgrade for the application architecture on AWS

**Issue’s from last week’s call**
* EFS monitoring & visibility to all instances/sets 
* Splitting of hieradata files to respective servers 
* Database flow upon existing/already created (skips creation) & continues with process flow
* TCO no upfront cost for EC2 instances (updated)

### **Category 10's Summary**

Testing, Integration & Recommendations

**Accomplishment**
* Infrastructure setup using CloudFormation  (VPC/Subnets/ALB/Database/EFS/)
* Multiple dspace accounts installation dspace,apache,tomcat - Automated process
* Multiple hieradata files (for each respective) for different autoscaling sets, run puppet apply with facter, i.e **FACTER_hostname=$HOSTNAME puppet apply**

**Hieradata Files** 

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/repo1.png)

**Github Repositories** <br>
_**Private Repo** - https://github.com/dspaceproject/dspacedirect-pilot.git_

**Other Repos - Public** <br>
_**Puppet-Labs Apache** - https://github.com/dspaceproject/apache.git <br>_
_**Tomcat modules** - https://github.com/dspaceproject/tomcat.git <br>_
_**DSpace module** - https://github.com/dspaceproject/dspace.git_

**TCO Comparison** <br>
Refer in the below link: _https://docs.google.com/spreadsheets/d/1DQoyM9XaBd1U3AsXQz5kPvBPYHFl7Qb7YJPgo7U7z04/edit#gid=1583063104_

**Wikis (DSpace Weekly Reports)**
Refer to the following repository (now sorted by month): _https://github.com/dspaceproject/DSpace-Reports/wiki_

<p align="center">
<b>Testing Report <br>
DSpace Automation & Deployment </b>

### **1. Instances** <br>
**4 Servers launched by CloudFormation:** <br>
_**Example**_ <br>
_1. Total Number of Dspace Accounts = 20_ <br>
_2. Dspace accounts per Server = 5_ <br>
_3. Number of Servers to be provisioned = 4 instances_

**Installation & Setup Timelines**

ACTIVITY|TIME TAKEN (SECONDS)
---------|------------
CF Infrastructure setup|960 seconds
Dspace Accounts setup on Server 1|922.24 seconds
Dspace Accounts setup on Server 2|892.54 seconds
Dspace Accounts setup on Server 3|899.39 seconds
Dspace Accounts setup on Server 4|894.63 seconds

### **2. Database Comparison:RDS Postgres vs Aurora Postgres** <br>
Test (500 Users - 30 minutes)

_**RDS Postgres**_ | _**Aurora Postgres**_
---------- |-------------
**1. Instance Details**
|DB instance class: db.t2.medium | DB instance class: db.r4.large
|vPCU: 2vPCU | vPCU: 2vPCU
|Memory: 4 GiB | Memory: 15.25 GiB
**2. Performance During the test**
_# of dspace direct accounts testing: 5_ | _# of dspace direct accounts testing: 20_
**Memory Used during Test**: 0.95 GiB | **Memory Used during Test**: 1.44 GiB
**CPU Utilization**: 3.27 % | **CPU Utilization**: avg 16 %
**Write throughput**: 81.8 kBps | **Write throughput**: 201 Bps
**Read throughput**: 137 Bps | **Read throughput**: 146 kBps
**No of Connections**: 151 | **No of Connections**: 600

### **Summary:**
* **Costing**: RDS is 29.67 (on-demand), 73.35 (1 year reserved with no upfront) while Aurora being 34.79 (on-demand), 56.24 (1 year reserved with no upfront) /per month.
* **Performance**: Amazon Aurora provides  twice the throughput of standard PostgreSQL running on the same hardware. Amazon achieves this by using software and hardware techniques to ensure the database engine is able to fully leverage available compute, memory, and networking.
* **Storage Auto-Scaling**: Based on database usage, Amazon Aurora storage will automatically grow, from the minimum of 10 GB up to 64 TB, in 10 GB increments, with no impact on database performance. There is no need to provision storage in advance,  whereas Amazon RDS requires you to provision up to 6 TB of storage on-the-fly with zero downtime.
* **Based on comparison Redundancy & High availability**; Amazon Aurora automatically maintains six copies of your data across three Availability Zones (AZs), and will automatically attempt to recover your database in a healthy AZ with no data loss. This makes it fault-tolerant and self-healing. 
* **In a nutshell based on the above factors, Aurora is best to work with even though on demand  the cost is higher with the difference of about  but of which is not comparable with the high performance it gives.**

### **Screenshots RDS Postgres**

**a) RDS POSTGRES CPU UTILIZATION DURING TEST**

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/repo2.png)

**b) RDS POSTGRES MEMORY UTILIZATION DURING TEST**

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/repo3.png)

**c) RDS POSTGRES THROUGHPUT DURING TEST**

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/repo4.png)

### **Screenshots RDS Postgres Aurora**

**a) RDS POSTGRES AURORA CPU UTILIZATION DURING TEST**

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/repo5.png)

**b) RDS POSTGRES AURORA MEMORY UTILIZATION DURING TEST**

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/repo6.png)

**c) RDS POSTGRES AURORA THROUGHPUT DURING TEST**

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/repo7.png)

### **Draft Architecture**

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cpu8.png)