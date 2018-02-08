<p align="center">
<b>DSpace Deployment in AWS<br>
Weekly Status Report<br>
For week ending 02/02/2018</b>

| **Milestone**      | **Planned Date**       | **Actual Date**  | **Comments** 
| ------------- |:-------------:| -----:|    ------------        |
 **Category 6** 
|**Task 1:** Components & features isolation PoCs and Pilot testing| 20-Nov-17| 08-Dec-17| In progress
**Category 7**
|**Task 2:** Asynchronous component interaction experimentation & tests| 20-Nov-17| 08-Dec-17| Complete
**Category 8**
|**Task 3:** Elasticity implementation to overall application architecture| 20-Nov-17| 08-Dec-17| Complete
**Category 9**
|**Task 4:** Experimentation on automated installation & upgrade for the application architecture on AWS| 27-Nov-17|31-Dec-17|In progress
**Category 10**
|**Task 5**: Testing , Integration & Recommendations| 29-Jan-18| 02-Feb-18| In progress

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

**Accomplishment**
 - Puppet-labs Apache:  Complete installation and setup  of Apache with Tomcat vhosts
 - Puppet-labs Tomcat:  Complete installation and setup multiple Tomcat instances
 - Puppet DSpace: Complete installation and setup of multiple DSpace accounts
 - Integration of puppet apache,tomcat & dspace modules: 1 Apache manifest, 1 Tomcat manifest, 1 DSpace manifests
 - CloudFormation: Complete template that creates 1 VPC, 3 subnets in 3 AZs, 1 Application Load Balancer, 3 Target Groups, 3 Launch Configurations (pulls the server initialisation script from github and S3), 3 Autoscaling Groups
 - Cron jobs/scripts: 
   - Check for any changes in our modules on github and pulls them using git pull 
   - Sync manifests in our private bucket on s3

**Serverless Puppet Environment (In progress)**

**The environment includes the following:**
 - Setup repo for each Autoscaling Sets for handling various dspace accounts
 - Takes account of provisioning during Autoscaling for each Autoscaling-set (each autoscaling set handles a maximum number of accounts apprx. 5)
 - SSL Termination is done on the Elastic Load Balancer

**Observations/Findings Summary**

**Pending**
 - Conditional deployment of DSpace accounts on respective instance/different autoscaling sets

**Accomplished**
 - Automated database creation (creates a database on the fly then installs DSpace accounts listed on DSpaceDirect_Sites:)

**Findings**
 - Provisioning of a DSpace account using hiera now takes a shorter time (1 minute 30 seconds)

### **Category 10's Summary**

Testing , Integration & Recommendations

**Accomplishment**
 -  Ongoing tests/integration using puppet

**Plans for next week**
 - Continue with Category 10

### **TOTAL COST OF OWNERSHIP**
### **ESTIMATES on AWS**
### **For**
### **DSPACEDIRECT**

Based on the the infrastructure that is to be setup by Cloudformation; below is total cost  estimation of the resources to be used. 

**NOTE:** The Cost Estimation is based on Europe (Ireland) region and therefore price varies from one region to another.
 

|No            | Resources     |No.of resources|Description|Cost Estimation option 1 |Costestimation option 2
| ------------- |:-------------:| -------------:|----------:|------------------------:|--------------------:|

