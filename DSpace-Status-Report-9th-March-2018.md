<p align="center">
<b>DSpace Deployment in AWS <br>
Weekly Status Report<br>
For week ending 09/03/2018 </b>

Milestone|Planned Date|Actual Dates|Comments
-------|:---------:|----------:|-----------
**Category 10**
Task 1: Autoscaling|26-Feb-18|02-Mar-18|Complete
Task 2: DSpace Deployment Documentation|05-Mar-18|09-Mar-18|Complete

## **Category 10 Summary**
DSpace Deployment Documentation and Autoscaling

**Issues from last week’s call**
* DSpace Deployment Documentation
* Autoscaling

**DSpace Deployment Documentation** <br>
Refer in the below repo: <br>
https://github.com/dspaceproject/DSpace-Deployment-in-AWS

<p align="center">
<b>DSpace Deployment in AWS <br>
Testing Report<br>
For week ending 09/03/2018 </b>

**1. Autoscaling**

**Test 1**

**Memory**

**Details** <br>
Users: 800<br>
Time: 30 mins<br>
Instance type: t2.xlarge<br>
Server(s): 1<br>
DSpace Accounts: 5

**a) Before test**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space1.png)

**b) During Test**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space2.png)

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space3.png)

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space4.png)

**Our DSpace Alarm (to scale up) in CW**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space5.png)

**1 Server Added**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space6.png)

**Autoscaling Group Instance Added**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space7.png)

**c) After Autoscaling - During and After Testing**

**_Server A_**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space8.png)

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space9.png)

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space10.png)

**_Server B_**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space11.png)

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space12.png)

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space13.png)

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space14.png)

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space16.png)

**d) After Test**

**_Server A_**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space17.png)

**_Server B_**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space18.png)

**_Instance was terminated _**

![image](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Weekly%20Report%203rd%20Nov/space19.png)