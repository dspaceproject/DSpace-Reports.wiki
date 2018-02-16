<p align="center" >
DSpace Deployment in AWS
<br>Weekly Status Report<br>
For week ending 09/02/2018

| Milestone  | Planned Date | Actual Dates| Comments
| ---------- | -------------|-------------|---------
Category 9 
| Task 4: Experimentation on automated installation & upgrade for the application architecture on AWS  | 27-Nov-17 | 31-Dec-17 | In progress
| Category 10  |
|Task 5: Testing , Integration & Recommendations | 4-Jan-18 | 09-Feb-18 | In progress

<br>**Week’s Plan**<br>
Category 9,10

<br>**Category 9's Summary**<br>
Experimentation on automated installation & upgrade for the application architecture on AWS

 **Accomplishment**
<br>**Orchestration: CloudFormation**<br>
Sets up the entire Infrastructure including:
a dedicated Amazon Virtual Private Cloud (VPC) for the stack components, with 3 public subnets; One Internet Gateway;a Route Table;3 Mount Targets;Elastic File System (EFS); Dynamic Auto Scaling Groups each with its Launch Configurations; 1 Application Load Balancer(ALB); 3 Security Groups; Aurora Postgres RDS; Instances ;Db class r4.large;S3 bucket for the manifest files; 3 Target Groups


 <br>**Repositories:  Github & S3**<br>
  All the modules stored in github except sensitive information stored in S3

<br>**Automation:** <br>
 Upon infrastructure set-up, puppet is run on the respective instances in Autoscaling Sets to install the dspace direct accounts

<br>**Category 10's Summary**<br>
Testing , Integration & Recommendations

<br>**Accomplishment**<br>
* Infrastructure setup using CloudFormation  (VPC/Subnets/ALB/Database/EFS/)
* Multiple dspace accounts installation dspace,apache,tomcat - Automated process

<br>**TCO Comparison**<br>
Refer in the below link:
https://docs.google.com/spreadsheets/d/1DQoyM9XaBd1U3AsXQz5kPvBPYHFl7Qb7YJPgo7U7z04/edit#gid=1583063104

<br>**Wikis (DSpace Weekly Reports**)<br>
Refer to the following repository:
<br>https://github.com/dspaceproject/DSpace-Reports/wiki<br>























