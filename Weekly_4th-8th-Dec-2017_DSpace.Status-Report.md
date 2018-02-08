<p align="center">
<b>DSpace Deployment in AWS<br>
Weekly Status Report<br>
For week ending 08/12/2017</b>

| **Milestone**      | **Planned Date**       | **Actual Date**  | **Comments** 
| ------------- |:-------------:| -----:|    ------------        |
 **Category 6** 
|**Task 1:** Components & features isolation PoCs and Pilot testing| 20-Nov-17| 08-Dec-17| In progress
**Category 7**
|**Task 2:** Asynchronous component interaction experimentation & tests| 20-Nov-17| 08-Dec-17| Complete
**Category 8**
|**Task 3:** Elasticity implementation to overall application architecture| 20-Nov-17| 08-Dec-17| Complete
**Category 9**
|**Task 4:** Experimentation on automated installation & upgrade for the application architecture on AWS| 27-Nov-17|8-Dec-17|In progress

</p>

**Week’s Plan**

Category 6,7,8,9

### **Category 6's Summary**

Components & features isolation PoCs and Pilot testing.

**Tasks** 
 - Task 1: Testing performance between EFS & EBS(SSD) on the dspace accounts  (continuation)
 - Task 2: Monitoring  (continuation)

**Accomplishment**
 - Ongoing tests to be done with configuration management

### **Category 7's Summary**

Asynchronous component interaction experimentation & tests. 

**Imported data to DSpace accounts.**

**Accomplishment**
 - Complete

### **Category 8's Summary (Autoscaling Sets)**

Elasticity implementation to overall application architecture.

**Tasks** 
 - Task 1: Auto Scaling Sets

**Accomplishment**
 - Complete

### **Category 9's Summary**

Experimentation on automated installation & upgrade for the application architecture on AWS

**In progress**
 - Puppet Apache:  module that installs and configures Apache virtual hosts with Tomcat
 - Puppet Tomcat:  module that installs and configures multiple Tomcat instances
 - Puppet DSpace:  5 modules for multiple DSpace accounts. Each account has its own module
 - Integration of puppet apache,tomcat & dspace modules

**Serverless Puppet Environment (In progress)**

The environment will  include the following:
 - Setup repo for each Autoscaling Sets (in trial) for handling various dspace accounts
 - Take account of provisioning during Autoscaling for each Autoscaling-set (each autoscaling set handles a maximum number of accounts apprx. 5)
 - SSL Termination will be done on the Elastic Load Balancer

**Observations/Findings Summary**

EFS performance in-terms of throughput:
 - Throughput scales automatically as filesystem grows
 - With every Gigabyte of data stored on a filesystems  your entitled to a particular  amount of throughput
 - Add all amount of throughput aggregate across your filesystem to get your expected throughput.

**Pending**
 - Establish how the initial AWS Instance setup is currently handled, customer/dspace account provisioning is done via configuration management(puppet)
 - New customer/dspace accounts setup via  puppet
 - Considering having different environment specific to each Autoscaling set

**Plans for next week**

Continue with Category 9
