<p align= "center">
<b>Editing Weekly_15th 19th Jan 2018_DSpace.Status Report
<br>DSpace Deployment in AWS<br>
Weekly Status Report
<br>For week ending 26/01/2018<br>
</b>


| Milestone   | Planned Date| Actual Dates| comments
| ------------- |:-------------:| -----:|----------:|
|Task 1: Components & features isolation PoCs and Pilot testing|20-Nov-17| 08-Dec-17|In complete
|Task 2: Asynchronous component interaction experimentation & tests|20-Nov-17|08-Dec-17|Complete
|Task 3: Elasticity implementation to overall application architecture|27-Nov-17|08-Dec-17|Complete
|Task 4: Experimentation on automated installation & upgrade for the application architecture on AWS |20-Nov-17|31-Dec-17|In progress|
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
<b>Accomplishment</b>
Complete
<b>Category 9's Summary</b>
Experimentation on automated installation & upgrade for the application architecture on AWS
Accomplishment
Puppet-labs Apache:  Complete installation and setup  of Apache with Tomcat vhosts
Puppet-labs Tomcat:  Complete installation and setup multiple Tomcat instances
Puppet DSpace: Complete installation and setup of multiple DSpace accounts
Integration of puppet apache,tomcat & dspace modules: 1 Apache manifest, 1 Tomcat manifest, 1 DSpace manifests
CloudFormation: Complete template that creates 1 VPC, 3 subnets in 3 AZs, 1 Application Load Balancer, 3 Target Groups, 3 Launch Configurations (pulls the server initialisation script from github and S3), 3 Autoscaling Groups
Cron jobs/scripts: 
Check for any changes in our modules on github and pulls them using git pull 
Sync manifests in our private bucket on s3
Serverless Puppet Environment (In progress)
The environment includes the following:
Setup repo for each Autoscaling Sets for handling various dspace accounts
Takes account of provisioning during Autoscaling for each Autoscaling-set (each autoscaling set handles a maximum number of accounts apprx. 5)
SSL Termination is done on the Elastic Load Balancer
Observations/Findings Summary
Pending
Conditional deployment of DSpace accounts on respective instance/different autoscaling sets
Accomplished
Automated database creation (site.pp creates a database on the fly then installs DSpace accounts listed on DSpaceDirect_Sites:)
Findings
Provisioning of a DSpace account using hiera now takes a shorter time (1 minute 30 seconds)
Category 10's Summary
Testing , Integration & Recommendations
Accomplishment
Ongoing tests/integration using puppet
Plans for next week
Continue with Category 10

