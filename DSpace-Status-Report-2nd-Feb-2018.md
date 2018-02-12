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

Testing, Integration & Recommendations

**Accomplishment**
 -  Ongoing tests/integration using puppet

**Plans for next week**
 - Continue with Category 10

<p align="center">
<b>TOTAL COST OF OWNERSHIP <br>
ESTIMATES on AWS <br>
For <br>
DSPACEDIRECT </b>

Based on the the infrastructure that is to be setup by Cloudformation; below is total cost  estimation of the resources to be used. 

**NOTE:** The Cost Estimation is based on Europe (Ireland) region and therefore price varies from one region to another.


| | | | | On-demand mode | On-demand mode |Reserved mode (3 years term with partial upfront.)| Reserved mode (3 years term with partial upfront.)|Reserved mode (1 year term with partial upfront.)| 
Reserved mode (1 year term with partial upfront.)|
| ------- |:--------:|-------:|----------:|---------:|--------:|--------:|------:|------:|-----:|
|**No** | **Resources**|**No.of resources**|**Description**|**Cost Estimation option 1**|**Cost Estimation option 2**|**Cost Estimation Option 1a**| **Cost Estimation Option 2a**|**Cost Estimation Option 1c**| **Cost Estimation Option 2c**|
|  1 | EC2 Instances **Option 1** | 3 |Instance Type: t2.2xlarge (8 vCPU, Storage: EBS only, Memory: 32  GiB) Operating System: Linux Usage: 100 % Utilized/Month Each EC2 having 1 Elastic IP Storage: 50 GB/Month Snapshot Storage:50 GB/month | $ 815.16|  | $ 205.41|  | $ 295.86 |  |
|2 |EC2 Auto scaling Activity with **Option 1** | | Instance Type: t2.2xlarge (8 vCPU, Storage: EBS only, Memory: 32  GiB) Operating System: Linux Usage: 8 hours/Month/EC2 Each EC2 having 1 Elastic IP Storage: 50 GB/Month Snapshot Storage:50 GB/month|$ 22.87 | |$ 22.87 | |$ 22.87 | |
| 3|EC2 Instances Option 2 | 3 |Instance Type: t2.xlarge (4 vCPU, Storage: EBS only, Memory: 16 GiB ) Operating System: Linux Usage: 100 % Utilized /Month Each EC2 having Elastic IP Storage: 50 GB/Month Snapshot Storage:50 GB/month | | $ 442.74 | |$ 102.72 | |$ 147.84 |
| 4|EC2 Auto scaling Activity with Option 2|3 |Instance Type: t2.xlarge (4 vCPU, Storage: EBS only, Memory: 16 GiB ) Operating System: Linux Usage: 8 hours/Month/EC2 Each EC2 having 1 Elastic IP Storage: 50 GB/Month Snapshot Storage:50 GB/month| |$ 15.45 | |$ 102.72 | |$ 102.72 |
| 5|(i)RDS PostgreSQL |1 |DB Engine: PostgreSQL DB Class: db.t2.large Deployment: Multi-AZ Usage:100% Utilized/Month| $ 229.67| |$ 60.264 | |$ 70.68 | |
| 6|(ii) Aurora-PostgreSQL Compatible | 1| DB Engine: Aurora PostgreSQL Compatible DB Class: db.r4.large Deployment: Multi-AZ Usage:100% Utilized/Month| | $ 234.79| |$ 52.08 | |$ 74.4|
| 7|VPC | 1| No. of Connections: 1 Usage:100% Utilized/Month| $ 36|$ 36|$ 36|$ 36|$ 36|$ 36 |
|8 | EFS| | Usage: GiB/Month approximate 1.2 TiB * 0.30  |$ 307.2 |$ 307.2 |$ 307.2 |$ 307.2 |$ 307.2 |$ 307.2 |
|9 |Application Load Balancer |1 |US East (N. Virginia and Ohio) and US West (Oregon) per Application Load Balancer-hour (or partial hour) $0.0225 * 30(days)=0.0225*24*30; |$ 16.2 /GB |$ 16.2 /GB |$ 16.2 /GB |$ 16.2 /GB |$ 16.2 /GB |$ 16.2 /GB | 
|10| S3| 1 Bucket |Storage : 10GB Utilized/Month| $  0.23|$  0.23|$  0.23|$  0.23|$  0.23|$  0.23|
|11|Route53| |Hosted Zones: 1 Standard Queries: 1 million/month|$  0.90|$  0.90|$  0.90|$  0.90|$  0.90|$  0.90|
|12|Auto Scaling |3 |Auto Scaling is free|Free|Free|Free| Free| Free| Free|
|13|Datadog| |Monitoring tool Pro version: Core features plus alerting, custom metrics and more. Chat and email support. 15-month metric retention. For any number of hosts. Billed annually or $18 monthly With free trial for 14-days| $ 15 per host, per month *(3)| $ 45|$ 45| $ 45|$ 45|$ 45|$ 45|
| | | | **Total Estimated Cost/Month** <br> `NOTE: Difference option 1 and option 2 is based on kind of RDS and ec2 instance type  will be used.`| **$ 1525.51**| **$ 1150.51**| **$ 694.074**| **$ 575.78**|**$ 794.94**|**$ 643.22**|

**Assumptions:**
1. Total No of dispace accounts is approximated for 15 Accounts.
2. There are 5 dspace accounts running in each ec2 server.
3. For Auto scaling activity will be approximated per/month:
4. 3 Auto scaling sets. Each auto scaling set spinning up 1 instance (ec2 details above no.1 & 3) for a period of 8 hours/month. Total estimate for auto scaling activity (8 hrs * 3 ec2’s = 1 day/month)
5. Monitoring tool: Datadog (Approximately 3 hosts/ servers)
6. Storage is based on assumption of EFS (1 TiB).