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

<p align="center">
<b>Testing & Monitoring <br>
For week ending 17/11/2017<b></p>

<b> <h2> 1. DSPACE Traffic Testing 1</b>

Test Details
 - Users: 500
 - Duration: 1 hour
 - Instance type: t2.xlarge/16GB
 - DSpace Accounts: 15 accounts representing 3 sets each with 5 accounts
 - RDS: 3 each set with its own RDS

<b> a) Dspace ASG Monitoring -CPU Utilization</b>

<b>Summary</b>

<b>Set 1:</b> Before & after the test the <b>Average CPU Utilization</b> is normal averagely between <b>28</b> and <b>45%</b>. Handling the traffic.

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap1.png)

<b>Set 2:</b> Before & after the test the <b>Average CPU Utilization</b> is normal averagely between <b>33</b> and <b>40 %</b>. Handling the traffic.

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap2.png)

<b>Set 3:</b> Before & after the test the <b>Average CPU Utilization</b> is normal averagely between <b>29</b> and <b>50 %</b>. Handling the traffic.

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap3.png)

<b> b) Postgres CPU Metrics</b>

<b>Before, During and After Testing</b>

<b>Graphs </b>

<b>Instance type:</b> t2.xlarge/8 GB

<b>RDS Set 1</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap4.png)

<b>Analysis</b>
 - <b>CPU Utilization</b> 

   - During test CPU Average is =6.89%

 - <b>Memory Utilization (Total 8 GiB)</b>

   - During test memory utilization
   - Used Memory was = 2.75 GiB

 - <b>Throughput </b>

   - Read: During test Average =762 Bps

<b>RDS Set 2</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap5.png)

<b>Analysis</b>

 - <b>CPU Utilization</b> 

   - During test CPU Average is =12%

 - <b>Memory Utilization (Total 8 GiB)</b>

   - During test memory Test Details
   - Used Memory was = 2.01 GiB

 - <b>Throughput </b>

   - Read: During test Average =241 Bps

<b>RDS Set 3</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap6.png)

<b>Analysis</b>

 - <b>CPU Utilization</b> 

   - During test CPU Average is =13%

 - <b>Memory Utilization (Total 8 GiB)</b>

   - During test memory utilization
   - Used Memory was = 3.48 GiB

 - <b>Throughput </b>

   - Read: During test Average =137 Bps

<b> c) EFS MONITORING METRICS</b>

<b>Before, During and After Testing</b>

<b>Summary</b>

 - During the test, EFS TotalIOBytes stood at an Average of <b>1Bil</b>
 - Throughput: 1,000,000,000 BilBytes/ (3*60*1024*1024 Bytes) <b>=5.3MiB/s</b>
 - File system size (in GB): 
Dividing the average throughput number (in KB/s) by the baseline throughput number (50 KB/s/GiB)
Apprx. {(5425.34KiB/s)/(50 KB/s/GiB)} = <b>108.51GiB</b>
 - The BurstCreditBalance does not change in the same period of data upload it remains at <b> 2.3 TB</b> 
 - At this point the number of connections that were hitting the EFS increased from<b> 4 to 8</b> with datawriteIO hitting an average of <b>881 MilBytes</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap7.png)

<b> <h2> 2. DSPACE Traffic Testing 2</b>

Test Details
 - Users: 1000
 - Duration: 2 hour
 - Instance type: t2.xlarge/16GB
 - DSpace Accounts: 15 accounts representing 3 sets each with 5 accounts
 - RDS: 3 each set with its own RDS

<b> a) Dspace ASG Monitoring -CPU Utilization</b>

<b>Summary</b>

<b>Set 1</b>
 - Before & after the test the <b>Average CPU Utilization</b> is normal averagely between <b>30</b> and <b>43 %</b>. Handling the traffic.

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap8.png)

<b>Set 2</b>
 - Before & after the test the <b>Average CPU Utilization</b> is normal averagely between <b>19</b> and <b>44 %</b>. Handling the traffic.
![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap9.png)

<b>Set 3</b>
 - Before & after the test the <b>Average CPU Utilization</b> is high. At some point it hits <b>91 %</b>. I averages between <b>20 and 60 %</b>. DSpace accounts in Set 3 are installed on EBS and this explains the high CPU utilization. However, still handling the traffic. 

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap10.png)

<b> b) Postgres CPU Metrics</b>

<b>Before, During and After Testing</b>

<b>Graphs</b>

<b>Instance type</b>: t2.xlarge/8 GB

<b>RDS Set 1</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap11.png)

<b>Analysis</b>

 - <b>CPU Utilization</b> 

   - During test CPU Average is =7%

 - <b>Memory Utilization (Total 8 GiB)</b>

   - During test memory utilization
   - Used Memory was = 2.07 GiB

 - <b>Throughput </b>

   - Read: During test Average =137 Bps

<b>RDS Set 2</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap12.png)

<b>Analysis</b>

 - <b>CPU Utilization</b> 

   - During test CPU Average is =12%

 - <b>Memory Utilization (Total 8 GiB)</b>

   - During test memory utilization
   - Used Memory was =3.4 GiB GiB

 - <b>Throughput </b>

   - Read: During test Average =2 kBps

<b>RDS Set 3</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap13.png)

<b>Analysis</b>

 - <b>CPU Utilization</b> 

   - During test CPU Average is =12%

 - <b>Memory Utilization (Total 8 GiB)</b>

   - During test memory utilization
   - Used Memory was = 1.97 GiB GiB

 - <b>Throughput </b>

   - Read: During test Average =138 kBps

<b> c) EFS MONITORING METRICS</b>

<b>Before, During and After Testing</b>

<b>Summary</b>

 - During the test, EFS TotalIOBytes stood at an Average of <b>2 Bil</b>
 - Throughput: 1,000,000,000 MilBytes/(5*60*1024*1024 Bytes) =,b>3.18MiB/s</b>
 - File system size (in GB): 
Dividing the average throughput number (in KB/s) by the baseline throughput number (50 KB/s/GiB)
Apprx. Apprx. {(3255.21KiB/s)/(50 KB/s/GiB)} = <b>65.10GiB</b>
 - The BurstCreditBalance despite dropping for 3 minutes it remains at an approximate <b>2.3 TB </b>
 - At this point the number of connections that were hitting the EFS increased from<b> 3 to 8</b> with datawriteIO hitting an average of <b>669 MilBytes</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap14.png)

<b> <h2> 3. DSPACE Traffic Testing 3</b>

Test Details
 - Users: 1000
 - Duration: 2 hours
 - Instance type: t2.xlarge/16GB
 - DSpace Accounts: 15 accounts representing 3 sets each with 5 accounts
 - RDS: 1 RDS with 15 databases for all the sets

<b> a) Dspace ASG Monitoring -CPU Utilization</b>

<b>Summary</b>

<b>Set 1</b>
 - Before & after the test the <b>Average CPU Utilization</b> is normal averagely between <b>41 and 45 %</b>. Handling the traffic.

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap15.png)

<b>Set 2</b>
 - Before & after the test the <b>Average CPU Utilization</b> is normal averagely between <b>35 and 53 %</b>. Handling the traffic.

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap16.png)

<b>Set 3</b>
 - Before & after the test the <b>Average CPU Utilization</b> is high. At some point it stays between <b>60 and 91 %</b> for 1 hour. Averages at 49 for the remaining 1hour. DSpace accounts in Set 3 are installed on EBS and this explains the high CPU utilization. However, still handling the traffic.

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap17.png)

<b> b) Postgres CPU Metrics </b>

<b>Before, During and After Testing</b>

<b>Graphs </b>
<b>Instance type</b>: t2.xlarge/8 GB
<b>Single RDS for all sets</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap18.png)

<b>Analysis</b>

 - <b>CPU Utilization</b> 

   - During test CPU Average is = 18 %

 - <b>Memory Utilization (Total 8 GiB)</b>

   - During test memory utilization
   - Used Memory was = 1.48 GiB GiB

 - <b>Throughput </b>

   - Read: During test Average =193 kBps

<b> c) EFS MONITORING METRICS</b>

<b>Before, During and After Testing</b>

<b>Summary</b>

 - During the test, EFS TotalIOBytes stood at a maximum of <b>2 Bil</b> 
 - Throughput: 2,000,000,000 MilBytes/(1*60*1024*1024 Bytes) =<b>31.78MiB/s</b>
 - File system size (in GB): Dividing the average throughput number (in KB/s) by the baseline throughput number (50 KB/s/GiB) Apprx. {(32552.08KiB/s)/(50 KB/s/GiB)} = <b>651.04GiB</b>
 - The BurstCreditBalance remains at an approximate <b>2.3 TB</b> 
 - At this point the number of connections that were hitting the EFS increased from 3 to 7 with datawriteIO hitting an average of <b>690 MilBytes</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap19.png)

<b> d) EBS metrics</b>

<b>Instance type</b>: r3.xlarge/30.5GB

<b>Duration of testing</b>: 1 hour

<b>Volume size</b>: 100GB

<b>Set</b>: 3

<b>Users</b>: 1000

<b>Before, During and After Testing</b>

<b>Summary</b>
 - There is consistency in EBS performance during dspace accounts traffic testing

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap20.png)