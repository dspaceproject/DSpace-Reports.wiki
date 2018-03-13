<p align="center">
<b>DSpace Deployment in AWS<br>
Weekly Status Report<br>
For week ending 02/03/2018 <b>

| Milestone  | Planned Date | Actual Dates| Comments
| ---------- | -------------|-------------|---------
**Category 10**
Task 1: DSpace Account Migration|26-Feb-18|02-Mar-18|Complete
Task 2: Integrate ELB with DSpace Servers|26-Feb-18|02-Mar-18|Complete
Task 3: TCO Comparison|26-Feb-18|02-Mar-18|Complete
Task 4: Test Autoscaling|26-Feb-18|02-Mar-18|Complete

# **Category 10 Summary** <br>
Migrating DSpace account from server A to server B, Integration of ELB, Testing with Autoscaling and TCO update

**Issues from last week’s call**
* EFS Backup to S3 - push lambda s3 sync function to git
* Application Load Balancer Cost
* DSpace Account Migration

**Accomplishment**
* DSpace account migrated successfully
* Autoscaling tested
* Updated TCO (ALB costs specifically)

**TCO Comparison** <br>
Refer in the below link: <br>
https://docs.google.com/spreadsheets/d/1DQoyM9XaBd1U3AsXQz5kPvBPYHFl7Qb7YJPgo7U7z04/edit#gid=0

<p align="center">
<b>Testing Report</b>

**1. DSpace Account Migration** <br>
**Steps**<br>
a) Launched **2** dspace servers each with **4** accounts

**dspaceserver1**<br>
**The DSpace/Tomcat Instances on dspaceserver2**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar2.png)

**Running DSpace/Tomcat Instances dspaceserver2**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar3.png)

**dspaceserver2**<br>
The DSpace/Tomcat Instances on dspaceserver2

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar4.png)

**Running DSpace/Tomcat Instances dspaceserver2**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar5.png)

**b) Uninstalled tomcat for the 4th account in dspaceserver2** <br>
The DSpace/Tomcat Instances on dspaceserver2 **(before and after dspace4/tomcat4 uninstall)**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar6.png)

**c) Updated the hiera config file for dspaceserver1 adding the 5th account**

**d) Ran puppet apply to install the 5th dspace on dspaceserver1** <br>
**dspaceserver1 now has 5 Tomcat instances, i.e dspace, dspace1, dspace2, dspace3, dspace4**

The DSpace/Tomcat Instances on dspaceserver1

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar7.png)

**Running DSpace/Tomcat Instances dspaceserver1**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar8.png)

**2. Application Load Balancer Metrics**

**Test 1** 

**Details** <br>
Users: 500<br>
Time: 30 mins<br>
Instance type: t2.xlarge<br>
Server(s): 1<br>
DSpace Accounts: 4

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar9.png)

**Test 2** 

**Details** <br>
Users: 800<br>
Time: 30 mins<br>
Instance type: t2.xlarge<br>
Server(s): 1<br>
DSpace Accounts: 4

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar10.png)

**Test 3** 

**Details**<br>
Users: 1000<br>
Time: 30 mins<br>
Instance type: t2.xlarge<br>
Server(s): 1<br>
DSpace Accounts: 4

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar11.png)

**3. Autoscaling**

**Test 1**

**Memory**

**Details** <br>
Users: 500 <br>
Time: 30 mins <br>
Instance type: t2.xlarge <br>
Server(s): 1 <br>
DSpace Accounts: 4

**Before test**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar12.png)

**During Test**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar13.png)

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar14.png)

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar15.png)

**After Test**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar16.png)

**Test 2**

**Memory**

**Details** <br>
Users: 800<br>
Time: 30 mins<br>
Instance type: t2.xlarge<br>
Server(s): 1<br>
DSpace Accounts: 4

**Before Test**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar17.png)

**During Test**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar18.png)

**After Test**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar19.png)

**Test 3**

**Memory**

**Details** <br>
Users: 1000 <br>
Time: 30 mins <br>
Instance type: t2.xlarge<br>
Server(s): 1<br>
DSpace Accounts: 4

**Before Test**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar20.png)

**During Test**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar21.png)

**After Test**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/mar22.png)