<p align="center">
<b>DSpace Deployment in AWS<br>
Weekly Status Report<br>
For week ending 08/12/2017</b>

| **Milestone**      | **Planned Date**       | **Actual Date**  | **Comments** 
| ------------- |:-------------:| -----:|    ------------        |
 **Category 6** 
|**Task 1:** Components & features isolation PoCs and Pilot testing| 20-Nov-17| 24-Nov-17| In progress
**Category 7**
|**Task 2:** Asynchronous component interaction experimentation & tests| 20-Nov-17| 24-Nov-17| In progress
**Category 8**
|**Task 3:** Elasticity implementation to overall application architecture| 20-Nov-17| 24-Nov-17| Complete
**Category 9**
|**Task 4:** Experimentation on automated installation & upgrade for the application architecture on AWS| 27-Nov-17| 1-Dec-17|In progress

**Week’s Plan**

Category 6,7,8,9

### **Category 6's Summary**

Components & features isolation PoCs and Pilot testing.

**Tasks** 
 - Task 1: Testing performance between EFS & EBS(SSD) on the dspace accounts  (continuation)
 - Task 2: Monitoring  (continuation)

**Accomplishment**

Ongoing Test on Java WebApp & EFS/EBS performance.

### **Category 7's Summary**

Asynchronous component interaction experimentation & tests.
 
**Imported data to DSpace accounts.**

**Accomplishment**
 - **Monitoring/Tests**. We have imported data into DSpace Accounts, we are still conducting tests using jmeter (simulating between 500 and 1000 users on all DSpace accounts concurrently and monitoring using **AWS CloudWatch, Grafana ).**

**Category 8's Summary (Autoscaling Sets)**

Elasticity implementation to overall application architecture.

**Tasks** 
 - Task 1: Auto Scaling Sets

**Accomplishment**
 - Complete

**Category 9's Summary**

Experimentation on automated installation & upgrade for the application architecture on AWS

**Accomplishment**
 - Puppet Apache: Completed a single module that installs and configures Apache with Tomcat Virtual hosts
 - Puppet Tomcat:  Completed a single module that installs and configures multiple Tomcat instances
 - Puppet DSpace:  Completed modules that install multiple DSpace accounts. Each account has it’s own module
 - Java: Completed a module that installs Java

**Plans for next week**

Continue with Category 9