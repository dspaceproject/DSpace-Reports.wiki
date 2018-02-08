<p align="center">
<b>DSpace Deployment in AWS<br>
Weekly Status Report<br>
For week ending 17/11/2017</b>

| **Milestone**      | **Planned Date**       | **Actual Date**  | **Comments** 
| ------------- |:-------------:| -----:|    ------------        |
 **Category 6** 
|**Task 1:** Components & features isolation PoCs and Pilot testing| 6-Nov-17| 10-Nov-17| In progress
**Category 7**
|**Task 2:** Asynchronous component interaction experimentation & tests| 6-Nov-17| 10-Nov-17| In progress
**Category 8**
|**Task 3:** Elasticity implementation to overall application architecture| 6-Nov-17| 10-Nov-17| In progress
**Category 9**
|**Task 4:** Experimentation on automated installation & upgrade for the application architecture on AWS| 13-Nov-17| 17-Nov-17| In progress

**Week’s Plan**

Category 6, 7, 8, 9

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
 - **Monitoring/Tests.** We have imported data into DSpace Accounts, we are still conducting  tests using jmeter (simulating between 500 and 1000 users on all DSpace accounts concurrently and monitoring using **AWS CloudWatch, Grafana ).**

### **Category 8's Summary (Autoscaling Sets)**

Elasticity implementation to overall application architecture.

**Tasks** 
 - Task 1: Auto Scaling Sets

**Accomplishment**
 - Application Load Balancer: Using Auto Scaling Sets/Groups rules for dspace accounts traffic handling

### **Category 9's Summary**

Experimentation on automated installation & upgrade for the application architecture on AWS.

**Accomplishment**
 - Puppet Apache Module: Managed to install the module which configures and manages Apache virtual hosts and web services
 - Puppet Tomcat Module:  Complete setup and installation of 5 Tomcat Instances (8080,8081,8082,8083,8084)
 - Puppet DSpace Module:  In progress

**Issues**
 - EFS performance issues/started observing movements in the Burstcreditbalance for a short duration of time during longer tests

**Plans for next week**

Category 9 and 10