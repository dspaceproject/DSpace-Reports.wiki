<p align="center">
<b>DSpace Deployment in AWS<br>
Weekly Status Report<br>
For week ending 17/11/2017</b>

| **Milestone**      | **Planned Date**       | **Actual Date**  | **Comments** 
| ------------- |:-------------:| -----:|    ------------        |
 **Category 6** 
|**Task 1:** Components & features isolation PoCs and Pilot testing| 23-Oct-17| 03-Nov-17| In progress
**Category 7**
|**Task 2:** Asynchronous component interaction experimentation & tests| 23-Oct-17| 03-Nov-17| In progress
**Category 8**
|**Task 3:** Elasticity implementation to overall application architecture| 23-Oct-17| 03-Nov-17| In progress

**Week’s Plan**

Category 6, 7, 8 

### **Category 6's Summary**

Components & features isolation PoCs and Pilot testing.

**Tasks** 
 - Task 1: Testing performance between EFS & EBS(SSD) on the dspace accounts  (continuation)
 - Task 2: Monitoring  (continuation)

**Accomplishment**

Ongoing Test on Java WebApp & EFS/EBS performance.

### **Category 7's Summary**

Asynchronous component interaction experimentation & tests.
 
**In-progress** - import of data to DSpace accounts.

**Accomplishment**

**Monitoring/Tests**. We are still importing data into DSpace Accounts afterwhich we will continue with our tests using jmeter (simulating between 300 and 500 users on all DSpace accounts concurrently and monitoring using **AWS CloudWatch, Grafana )**. Tests conducted will give us an accurate assessment of a **DSpace production environment workloads**. The import progress as at the time of this report was as follows:

* `dspace.dddke.net - 409,055 PDFs (10 - 15 pages) - (Approximately 32.7 GB)`
* `dspace1.dddke.net - 304,854 PDFs (10 - 15 pages) - (Approximately 24.3 GB)`
* `dspace2.dddke.net - 435,788 PDFs (10 - 15 pages) -  (Approximately 34.9 GB)`
* `dspace3.dddke.net - 10,788 PDFs (10 - 15 pages) -  (Approximately  0.8 GB)`
* `dspace4.ddd3ke.net - 11,200 PDFs (10 - 15 pages) -  (Approximately  0.9 GB)`
* `dspace5.dddke.net - 21,750 PDFs (10 - 15 pages) -  (Approximately  1.74 GB)`
* `dspace6.dddke.net - 55,500 PDFs (10 - 15 pages) -  (Approximately  4.44 GB)`
* `dspace7.dddke.net - 62,375 PDFs (10 - 15 pages) -  (Approximately  4.99 GB)`
* `dspace8.dddke.net -  55,500 PDFs (10 - 15 pages) -  (Approximately  4.55 GB)`
* `dspace9.dddke.net - 59,125 PDFs (10 - 15 pages) -  (Approximately  4.73 GB)`
* `dspace10.dddke.net - 170,672PDFs (10 - 15 pages) -  (Approximately  13.6 GB)`
* `dspace11.dddke.net - 10,042 PDFs (10 - 15 pages) -  (Approximately  0.80 GB)`
* `dspace12.dddke.net - 9,789 PDFs (10 - 15 pages) -  (Approximately 0.78 GB)`
* `dspace13.dddke.net - 71,133 PDFs (10 - 15 pages) -  (Approximately  5.69 GB)`
* `dspace14.dddke.net - 193,592 PDFs (10 - 15 pages) -  (Approximately  15.49 GB)`

**Tests and  Findings**

**Dummy Data Generation**
 - Dummy data on EFS: Generation and import of data on EFS takes a lot of time. This is evidence that EFS has performance issues (56GB took almost 10 hrs+ to generate)
 - Dummy Data on EBS(SSD):Generation and import of data on EBS takes a considerably short period of time (20GB took 30 minutes to generate)

**Dummy Data Import**
 - EBS to EFS: Import from EBS storage to EFS takes almost the same period as EFS to EFS
 - EFS to EBS: Import from EFS storage to EBS is slow as well
 - EBS to EBS: Import from EBS to EBS is quick/faster

**UI Batch Import (XMLUI)**
 - Generated PDF files in SAF and compressed to zip and uploaded through Batch Import. 

**EBS vs EFS**

We have 10 DSpace accounts (Auto-scaling set 1 and 2) on EFS and 5 DSpace accounts on EBS (set 3).

Generally, we have discovered that EBS has better performance compared to EFS. Screenshots from Tests conducted are appended on Testing & Monitoring section below.

### **Category 8's Summary (Autoscaling Sets)**

Elasticity implementation to overall application architecture.

**Tasks**
 - Task 1: Auto Scaling Sets

**Accomplishment**
 - **Target Groups:** We created the following target groups for use with our Auto Scaling Sets/Groups:
   - **dspace-staging-autoscaling-set-1:** Auto Scaling Group 1 (**dspace.dddke.net - dspace4.dddke.net**)
   - **dspace-staging-autoscaling-set-2:** Auto Scaling Group 2 (**dspace5.dddke.net - dspace9.dddke.net**)
   - **dspace-staging-autoscaling-set-3:** Auto Scaling Group 3 (**dspace10.dddke.net - dspace14.dddke.net**)

 - **Auto Scaling Groups:** Any EC2 Instance launched from the groups is registered with the respective Target Group. Each ASG has its own distinct Launch Configuration. As such, we have the following groups:
   - **dspace_staging_autoscaling_group_set_1:** Target Group - **dspace-staging-autoscaling-set-1**
   - **dspace_staging_autoscaling_group_set_2:** Target Group - **dspace-staging-autoscaling-set-2**
   - **dspace_staging_autoscaling_group_set_3:** Target Group - **dspace-staging-autoscaling-set-3**

 - **Route 53.** We have 15 Alias record sets pointing to an internet facing **Application Load Balancer** with rules to our **Target Groups**. The Load Balancer routes incoming traffic based on the subdomain name to the **Target Groups which are listed below:**

**Target Group 1 subdomains**
 - http://dspace.dddke.net
 - http://dspace1.dddke.net
 - http://dspace2.dddke.net
 - http://dspace3.dddke.net
 - http://dspace4.dddke.net

**Target Group 2 subdomains**
 - http://dspace5.dddke.net
 - http://dspace6.dddke.net
 - http://dspace7.dddke.net
 - http://dspace8.dddke.net
 - http://dspace9.dddke.net

**Target Group 3 subdomains**
 - http://dspace10.dddke.net
 - http://dspace11.dddke.net
 - http://dspace12.dddke.net
 - http://dspace13.dddke.net
 - http://dspace14.dddke.net

 - **Application Load Balancer**: We have an Application Load Balancer configured to do Host-Based Routing. The configuration as follows:
   - Requests to dspace.dddke.net, `dspace1.dddke.net, dspace2.dddke.net, dspace3.dddke.net, dspace4.dddke.net` are sent to one target group
   - Requests to `dspace5.dddke.net, dspace6.dddke.net, dspace7.dddke.net, dspace8.dddke.net, dspace9.dddke.net` to another
   - Requests to `dspace10.dddke.net, dspace11.dddke.net, dspace12.dddke.net, dspace13.dddke.net, dspace14.dddke.net` to another 
  - and all others **(by way of a default rule)** are be sent to another target group. 

We are using a listener **(HTTP: 80)** with rules to route requests to targets in our **3 Target Groups**. In total, we have 16 rules as shown below:

**AS set/Target Group 1**

![Image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/astg1.png)

**AS set/Target Group 2**

![Image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/astg2.png)

**AS set/Target Group 3**

![Image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/astg3.png)

**Issues**

 1. Generation and import of huge amounts of dummy data takes considerably lot of time {upload -appx. for 20GB longer that expected}. 

**Plans for next week**

Complete Category 6, 7, 8, 9 and 10

<p align="center">
<b>Testing & Monitoring <br>
For week ending 03/11/2017<b>

### 1. **￼DSPACE Dummy Data Upload**

**a) Dspace Instance Monitoring - CPU Utilization METRICS**

**Summary**
 - Dspace instance (t2.xlarge) -16GB ram /4 VCPUs
 - The **Average CPU Utilization** during concurrent uploads (5 DSpace accounts) is considerably normal below 35%

**Average CPU Utilization Graphs**

![Image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/astg4.png)

**b) Postgres CPU Metrics During Upload**
**Instance:** t2.large/8 GB

**Analysis**
 - CPU Utilization during upload: Average = 3%
 - Memory used during upload: Average = 3.99 GiB

**c) EBS Monitoring - METRICS**

![Image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/astg5.png)

**d) EFS MONITORING -METRICS**

**Summary**
 - During the test, EFS TotalIOBytes stood at maximum of 215 MilBytes for a period of 10 minutes
 - Throughput: 215,000,000 MilBytes/ (10*60*1024*1024 Bytes) =**0.34MiB/s**
 - File system size (in GB): Dividing the average throughput number (in KB/s) by the baseline throughput number **(50 KB/s/GiB)** Apprx. {(349KiB/s)/(50 KB/s/GiB)} = **7GiB**
 - The BurstCreditBalance does not change given the same period data upload it remain at **2.3 TB**
 - At this point the number of connections that were hitting the EFS increased from **3 to 4** with datawriteIO hitting an average of **215 MilBytes**

![Image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/astg6.png)

### 2. **￼DSPACE Traffic testing**

**a) Dspace Instance Monitoring -CPU Utilization**

**Summary**
 - Before & after the test the Average CPU Utilization is normal averagely at 35 %. Handling the traffic.

![Image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/astg7.png)

**b) Postgres CPU Metrics**

**Before, During and After Testing**

**Graphs**

**Instance type**: t2.xlarge/8 GB

![Image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/astg8.png)

**Analysis**
 - **CPU Utilization**
   - During test is CPU Average is normal (39%)
 - **Memory Utilization (Total 8 GiB)**
   - During test memory utilization 3.762GiB (47%)
   - Used Memory was = 2.0 GiB
 - **Throughput** 
   - Read: During test (15:34-16:36 hrs) Average =592 Bps

**c) EFS MONITORING METRICS (40 minutes)**

**Before, During and After Testing**

**Summary**
 - During the test, EFS TotalIOBytes stood at maximum of **398 MilBytes** for a period of 10 minutes
 - Throughput: 398,000,000 MilBytes/ (10*60*1024*1024 Bytes) =**0.5MiB/s**
 - File system size (in GB): Dividing the average throughput number (in KB/s) by the baseline throughput number (50 KB/s/GiB) Apprx. {(647KiB/s)/(50 KB/s/GiB)} = **13 GiB**
 - The BurstCreditBalance is not consumed/used given the same period data upload it remain at **2.3 TB** 
 - At this point the number of connections that were hitting the EFS increased from **3 to 4** with datawriteIO hitting an average of **338 MilIOBytesl**

![Image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/astg9.png)