<p align="center">
<b>DSpace Deployment in AWS<br>
Weekly Status Report<br>
For week ending 05/01/2018</b>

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
|**Task 5**: Testing , Integration & Recommendations| 1-Jan-18| 5-Jan-18| In progress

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
 - Asynchronous component interaction experimentation & tests. 

**Imported data to DSpace accounts.**

**Accomplishment**
 - Complete

### **Category 8's Summary (Autoscaling Sets)**

Elasticity implementation to overall application architecture.

**Tasks**
 - Task 1: Auto Scaling Sets

**Accomplishment**
 - Complete

**Category 9's Summary**

Experimentation on automated installation & upgrade for the application architecture on AWS

**Accomplishment**
 - Puppet-labs Apache:  Complete installation and setup  of Apache with Tomcat vhosts
 - Puppet-labs Tomcat:  Complete installation and setup multiple Tomcat instances
 - Puppet DSpace: Complete installation and setup of multiple DSpace accounts
 - Integration of puppet apache,tomcat & dspace modules: 1 Apache manifest, 1 Tomcat manifest, 1 DSpace manifests
- CloudFormation: Complete template that creates 1 VPC, 3 subnets in 3 AZs, 1 Application Load Balancer, 3 Target Groups, 3 Launch Configurations (pulls the server initialisation script from github and S3), 3 Autoscaling Groups

**Serverless Puppet Environment (In progress)**

**The environment includes the following:**

 - Setup repo for each Autoscaling Sets for handling various dspace accounts
 - Takes account of provisioning during Autoscaling for each Autoscaling-set (each autoscaling set handles a maximum number of accounts apprx. 5)
- SSL Termination is done on the Elastic Load Balancer

**Observations/Findings Summary**

From the previous meeting we had the following were noted:
 - Automated configuration management for a DSpace account using puppet
 - We are now using a single environment to deploy multiple DSpace accounts

**Pending**
 - Conditional deployment of DSpace accounts on respective instance/different autoscaling sets
 - Automated database creation during scaling

**Issues**
 - Time taken deploy a DSpace account is between 480 - 600 seconds

### **Category 10's Summary**

Testing , Integration & Recommendations

**Accomplishment**
 - Ongoing tests/integration using puppet

**Plans for next week**
 - Continue with Category 10
