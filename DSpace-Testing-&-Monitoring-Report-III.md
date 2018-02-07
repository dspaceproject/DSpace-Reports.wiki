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

   - During test is CPU Average is =6.89%

 - <b>Memory Utilization (Total 8 GiB)</b>

   - During test memory utilization
   - Used Memory was = 2.75 GiB

 - <b>Throughput </b>

   - Read: During test Average =762 Bps

<b>RDS Set 2</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap5.png)

<b>Analysis</b>

 - <b>CPU Utilization</b> 

   - During test is CPU Average is =12%

 - <b>Memory Utilization (Total 8 GiB)</b>

   - During test memory Test Details
 - Users: 500
 - Duration: 1 hour
 - Instance type: t2.xlarge/16GB
 - DSpace Accounts: 15 accounts representing 3 sets each with 5 accounts
 - RDS: 3 each set with its own RDSutilization
   - Used Memory was = 2.01 GiB

 - <b>Throughput </b>

   - Read: During test Average =241 Bps

<b>RDS Set 3</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap6.png)

<b>Analysis</b>

 - <b>CPU Utilization</b> 

   - During test is CPU Average is =13%

 - <b>Memory Utilization (Total 8 GiB)</b>

   - During test memory utilization
   - Used Memory was = 3.48 GiB
Test Details
 - Users: 500
 - Duration: 1 hour
 - Instance type: t2.xlarge/16GB
 - DSpace Accounts: 15 accounts representing 3 sets each with 5 accounts
 - RDS: 3 each set with its own RDSTest Details
 - Users: 500
 - Duration: 1 hour
 - Instance type: t2.xlarge/16GB
 - DSpace Accounts: 15 accounts representing 3 sets each with 5 accounts
 - RDS: 3 each set with its own RDS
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
 - Before & after the test the Average CPU Utilization is normal averagely between 30 and 43 %. Handling the traffic.

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap8.png)

<b>Set 2</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20III/cap9.png)
















