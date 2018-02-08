<p align= "center">
<b>DSpace Deployment in AWS<br>
Weekly Status Report<br>
For week ending 26/01/2018</b>


| Milestone   | Planned Date| Actual Dates| comments
| ------------- |:-------------:| -----:|----------:|
| <b> Category 6 </b>                         | 
|Task 1: Components & features isolation PoCs and Pilot testing|20-Nov-17| 08-Dec-17|In complete
| <b> Category 7 </b>
|Task 2: Asynchronous component interaction experimentation & tests|20-Nov-17|08-Dec-17|Complete
| <b> Category 8 </b>
|Task 3: Elasticity implementation to overall application architecture|27-Nov-17|08-Dec-17|Complete
|<b> Category 9 </b>
|Task 4: Experimentation on automated installation & upgrade for the application architecture on AWS |20-Nov-17|31-Dec-17|In progress|
| <b> Category 10 </b>
|Task 5: Testing , Integration & Recommendations|22-Jan-18| 26-Jan-18|In progress

</p>

**Week’s Plan**
<br>Category 6,7,8,9<br>

**Category 6's Summary**
<br>Components & features isolation PoCs and Pilot testing.<br>

<b>Tasks</b>
<br>Task 1: Testing performance between EFS & EBS(SSD) on the dspace accounts  (continuation)<br>
Task 2: Monitoring  (continuation)

**Accomplishment**
<br>Ongoing tests to be done with configuration management<br>

**Category 7's Summary**
<br>Asynchronous component interaction experimentation & tests. <br>

**Imported data to DSpace accounts.**
<br>**Accomplishment**<br>
Complete

<br><b>Category 8's Summary (Autoscaling Sets)</b><br>
Elasticity implementation to overall application architecture.

<b>Tasks</b> 
<br>Task 1: Auto Scaling Sets<br>

<br><b>Accomplishment</b><br>
Complete

<b>Category 9's Summary</b>
<br>Experimentation on automated installation & upgrade for the application architecture on AWS<br>

<b>Accomplishment</b>
* Puppet-labs Apache:  Complete installation and setup  of Apache with Tomcat vhosts
* Puppet-labs Tomcat:  Complete installation and setup multiple Tomcat instances
* Puppet DSpace: Complete installation and setup of multiple DSpace accounts
* Integration of puppet apache,tomcat & dspace modules: 1 Apache manifest, 1 Tomcat manifest, 1 DSpace manifests
* CloudFormation: Complete template that creates 1 VPC, 3 subnets in 3 AZs, 1 Application Load Balancer, 3 Target Groups, 3 Launch Configurations (pulls the server initialisation script from github and S3), 3 Autoscaling Groups
* Cron jobs/scripts: 
1. Check for any changes in our modules on github and pulls them using git pull 
1. Sync manifests in our private bucket on s3

<br><b>Serverless Puppet Environment (In progress)</b><br>
The environment includes the following:
* Setup repo for each Autoscaling Sets for handling various dspace accounts
* Takes account of provisioning during Autoscaling for each Autoscaling-set (each autoscaling set handles a maximum number of accounts apprx. 5)
* SSL Termination is done on the Elastic Load Balancer

<br><b>Observations/Findings Summary</b><br>
<br><b>Pending</b><br>
Conditional deployment of DSpace accounts on respective instance/different autoscaling sets

<br><b>Accomplished<br></b>
Automated database creation (site.pp creates a database on the fly then installs DSpace accounts listed on DSpaceDirect_Sites:)

<br><b>Findings</b><br>
Provisioning of a DSpace account using hiera now takes a shorter time (1 minute 30 seconds)

<br><b>Category 10's Summary</b><br>
Testing , Integration & Recommendations

<br><b>Accomplishment</b><br>
Ongoing tests/integration using puppet

<br><b>Plans for next week</b><br>
Continue with Category 10

<p align="center">
<br>TOTAL COST OF OWNERSHIP<br>
ESTIMATES on AWS
For
<br>DSPACEDIRECT<br> 

<br>Based on the the infrastructure that is to be setup by Cloudformation; below is total cost  estimation  of the resources to be used.<br>
<b>NOTE:</b> 
<b>The Cost Estimation is based on Europe (Ireland) region and therefore price varies from one region to another</b>


|No            | Resources     |No.of resources|Description|Cost Estimation option 1 |Costestimation option 2
| ------------- |:-------------:| -------------:|----------:|------------------------:|--------------------:|
| 1    | EC2 Instances | 3 | Instance Type: t2.2xlarge(8 vCPU, Storage: EBS only, Memory: 32  GiB)Operating System: LinuxUsage: 100 % Utilized/MonthEach EC2 having 1 Elastic IPStorage: 50 GB/MonthSnapshot Storage:50 GB/month|$ 815.16|| 2| EC2 Auto scaling Activity with Option 1|Instance Type: t2.2xlarge (8 vCPU, Storage: EBS only, memory: 32  GiB) Operating System: Linux Usage: 8 hours/Month/EC2 Each EC2 having 1 Elastic IP Storage: 50 GB/Month Snapshot Storage:50 GB/month| zebra stripes | are neat|$1 |
| 2 | EC2 Instances | 3 | Instance Type: t2.2xlarge(8 vCPU, Storage: EBS only, Memory: 32  GiB)Operating System: LinuxUsage: 8 hours/Month/EC2Each EC2 having 1 Elastic IPStorage: 50 GB/MonthSnapshot Storage:50 GB/month| $ 22.87| |
| 3 | EC2 Instances | 3 | Instance Type: t2.xlarge(4 vCPU, Storage: EBS only, Memory: 16GiB)OperatingSystem:LinuxUsage: 100 % Utilized /Month Each EC2 having 1 Elastic IPStorage: 50 GB/MonthSnapshot Storage:50 GB/month |  | $ 442.74 |
| 4 | EC2 Auto scaling Activity with Option 2 | 3 | Instance Type: t2.xlarge(4 vCPU, Storage: EBS only, Memory:16 GiB )Operating System: Linux Usage: 8 hours/Month/EC2 Each EC2 having 1 Elastic IP Storage: 50 GB/Month Snapshot Storage:50 GB/month |  | $ 15.45 |
| 6 | (ii) Aurora-PostgreSQL Compatible | 1 | DB Engine: Aurora PostgreSQL Compatible DB Class: db.r4.large Deployment: Multi-AZ Usage:100% Utilized/Month | | $ 234.79 |
| 7 | VPC | 1 | No. of Connections: 1 Usage:100% Utilized/Month | $ 36 | $ 36 |
| 8 | EFS |   | Usage: GiB/Month approximate 1 TiB * 0.30 | $ 307.2 | $ 307.2 |
| 9 | Application Load Balancer | 1 | US East (N. Virginia and Ohio) and US West (Oregon) per Application Load Balancer-hour (or partial hour) $0.0225 * 30(days)=0.0225*24*30; | $ 16.2 /GB | $ 16.2 /GB
| 10 | S3 | 1 Bucket | Storage : 10GB Utilized/Month | $  0.23 | $  0.23 |
| 11 | Route53 |  | Hosted Zones: 1Standard Queries: 1 million/month | $  0.90 | $  0.90 |
|    |   |   |    |    |   | 
| 13 | Auto Scaling | 3 | Auto Scaling is free | Free | Free
| 14 | Datadog |  | Monitoring tool Pro version: Core features plus alerting, custom metrics and more. Chat and email support. 15-month metric retention. For any number of hosts. Billed annually or $18 monthly With free trial for 14-days
$ 15 per host, per month *(3) | $ 45 | $ 45 |
| 15 | AWS Support |  | AWS Support is a one-on-one, fast-response support channel to help you build and run applications on AWS Infrastructure Services. The cost here is based on AWS Support (Business pan).| $ 108.70 |$ 108.70
|  |  |  | | AWS Support is a one-on-one, fast-response support channel to help you build and run applications on AWS Infrastructure Services. The cost here is based on AWS Support (Business pan). | $ 1581.93 | $ 1207.21

<b>Assumptions :</b>
* Total No of dispace accounts is approximated for 15 Accounts.
* There are 5 dspace accounts running in each ec2 server.
* For Auto scaling activity will be approximated per/month:
 3 Auto scaling sets. Each auto scaling set spinning up 1 instance (ec2 details above no.1 & 3) for a period of 8 hours/month. Total estimate for auto scaling activity (8 hrs * 3 ec2’s = 1 day/month)
* Monitoring tool: Datadog (Approximately 3 hosts/ servers)
* Storage is based on assumption of EFS (1TiB)