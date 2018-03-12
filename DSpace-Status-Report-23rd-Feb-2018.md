<p align="center">
<b>DSpace Deployment in AWS<br>
Weekly Status Report<br>
For week ending 23/02/2018</b>


| Milestone  | Planned Date | Actual Dates| Comments
| ---------- | -------------|-------------|---------
**Category 10**
Task 1: EFS Backup using various methods|19-Feb-18|23-Feb-18|Complete
Task 2: TCO Comparison|19-Feb-18|23-Feb-18|Complete

# **Category 10 Summary** <br>
EFS Backup Testing on the various methods available and selecting the most effective and cost efficient way
Issues from last week’s call

**EFS Backup to S3** <br>
* Application Load
* Balancer Cost

**Accomplishment** <br>
* Infrastructure setup using CloudFormation  (VPC/Subnets/ALB/Database/EFS/)
* Used Multiple methods to backup data on EFS

**Issue** <br>
* While using Lambda function to trigger the backup process, the lambda only picked the default VPC instead of the VPC we created which has the  primary EFS

**TCO Comparison** <br>
Refer in the below link: <br>
https://docs.google.com/spreadsheets/d/1DQoyM9XaBd1U3AsXQz5kPvBPYHFl7Qb7YJPgo7U7z04/edit#gid=0

<p align="center">
<b>Testing Report <br>
EFS Backup <b>

1. Mounting & Backup Timelines

ACTIVITY|TIME TAKEN (SECONDS)
--------|------------
Backup 193 GiB data to S3 using s3 sync|7 hours
Back of 1TB data to S3 using s3 sync|Approximately 11⁄2 days
Subsequent Backups|Few Seconds/Minutes

**Summary:**
* **Costing**: Of all the methods, S3 is the cheapest because S3 lifecycle policies which reduce the cost. EFS storage costs between **.30/GB-month - .36/GB-month** depending on the region. Pricing for EFS File Sync is simple. You pay per-GB for data copied to Amazon EFS. You can track the amount of data synced with Amazon CloudWatch. EFS file syncing costs **.01/per-GB. S3 costs .023 / GB** for the first 50 TB/ month in standard storage.
* **Performance**: Backing up using Lambda Function will take the longest time since it first archives the data using tar then uploading to S3. Rsync and S3 sync take relatively the same time
* **In conclusion syncing to S3 is the best cost effective way**

**2. Screenshots for Various methods used**

**a) EFS-TO-EFS Backup** <br>
**I. Rsync command in EC2 instance where both the production and Backup EFS are mounted**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/23rdfeb1.png)

**II. Using AWS Data Pipeline**

**_Cloudformation Snippet part of the Data Pipeline Setup_**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/23rdfeb2.png)

**b. Backup to S3 Lambda Function**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/23rdfeb3.png)

**Instance launched by Lambda**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/23rdfeb4.png)