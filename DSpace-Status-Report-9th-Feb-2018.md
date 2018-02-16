<p align="center" >
<b>DSpace Deployment in AWS<br>
Weekly Status Report<br>
For week ending 09/02/2018</b>

| Milestone  | Planned Date | Actual Dates| Comments
| ---------- | -------------|-------------|---------
**Category 9**
| Task 4: Experimentation on automated installation & upgrade for the application architecture on AWS  | 27-Nov-17 | 31-Dec-17 | In progress
**Category 10**
|Task 5: Testing , Integration & Recommendations | 4-Jan-18 | 09-Feb-18 | In progress

**Week’s Plan**
Category 9,10

### **Category 9's Summary**
Experimentation on automated installation & upgrade for the application architecture on AWS

**Accomplishment**
  - **Orchestration: CloudFormation**
    - Sets up the entire Infrastructure including: a dedicated Amazon Virtual Private Cloud (VPC) for the stack components, with 3 public subnets; One Internet Gateway;a Route Table;3 Mount Targets;Elastic File System (EFS); Dynamic Auto Scaling Groups each with its Launch Configurations; 1 Application Load Balancer(ALB); 3 Security Groups; Aurora Postgres RDS; Instances ;Db class r4.large;S3 bucket for the manifest files; 3 Target Groups
  - **Repositories: Github & S3**  - All the modules stored in github except sensitive information stored in S3
  - **Automation:** Upon infrastructure set-up, puppet is run on the respective instances in Autoscaling Sets to install the dspace direct accounts

### **Category 10's Summary**

Testing, Integration & Recommendations

**Accomplishment**
* Infrastructure setup using CloudFormation (VPC/Subnets/ALB/Database/EFS/)
* Multiple dspace accounts installation dspace,apache,tomcat - Automated process

**TCO Comparison**

Refer in the below link:
https://docs.google.com/spreadsheets/d/1DQoyM9XaBd1U3AsXQz5kPvBPYHFl7Qb7YJPgo7U7z04/edit#gid=1583063104

**Wikis (DSpace Weekly Reports**)

Refer to the following repository:
<br>https://github.com/dspaceproject/DSpace-Reports/wiki

<p align="center">
<b>Testing Report<br>
DSpace Automation & Deployment </b>

**2 Servers launched by Autoscaling using Metrics:**

**Example**

 1. Total Number of Dspace Accounts = 10
 2. Dspace accounts per Server = 5
 3. Number of Servers to be provisioned = 2 instances

**Installation & Setup Timelines**


ACTIVITY| TIME TAKEN (SECONDS)
-------- | ----------
CF Infrastructure setup| 13 minutes (780 seconds)
2 Dspace Accounts setup| 10 minutes (583 seconds)
5 Dspace accounts setup| 20 minutes (1195 seconds)

**1. Autoscaling set 1 - Instance (id:  i-00f2bdd95c51ffe14)**

_Instance Details: t2.xlarge (vCPU- 4 /Mem- 16 GB)_

**2. Autoscaling set 2 - Instance (id: i-09a2ff3902651fd02)**

_Instance Details: t2. (vCPU- 4 /Mem- 16 GB)_

**CPU/MEMORY METRICS**

We monitored CPU utilization and memory consumption before, during and after load testing on a single server hosting 5 dspace accounts **(500 Users - 30 minutes)**. 

**Screenshots** <br>
Before (CPU - 0.7%, Memory - 6.36GB)

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cpu1.png)

During  (CPU - 99.3%, Memory - 7.99GB - went upto 9GB utilisation)

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cpu2.png)

**After**

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cpu3.png)

**Database: RDS Postgres** <br>
DB instance class: db.t2.medium<br>
vPCU: 2vPCU<br>
Memory: 4 GiB<br>
Performance During the test

**Screenshots** <br>
CPU Before the test

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cpu4.png)

**CPU: During test**

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cpu5.png)

**Memory:** Before test <br>
**used memory**: 0.6 GiB

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cpu6.png)

**Memory**: During test<br>
**used memory**: 0.9 GiB

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cpu7.png)

### **Draft Architecture**

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cpu8.png)