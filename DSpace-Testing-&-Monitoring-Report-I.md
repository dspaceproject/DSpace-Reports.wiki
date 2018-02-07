<p align="center">
<b>Dspace Installation<br>
Testing & Monitoring<br>
For Week Ending 6/10/2017<b></p>

<b>Testing using jmeter:
 - Number of users 300 - 500 on all DSpace accounts concurrently. 

<b>CloudWatch Monitoring</b>:
We monitored memory consumption before, during and after load testing. We created a <b>first alarm</b> to trigger an increase in group size when <b>MemoryUtilization</b> >= 90 for 300 seconds. When this was breached, additional instances were added to our Autoscaling group. A <b>second alarm</b> was created to trigger a decrease in group size when MemoryUtilization <= 80 for 300 seconds. When this was breached, instances were removed from our AutoScaling group using the <b>NewestInstance</b> termination policy. This goes on based on <b>MemoryUtilization</b> of our server. See the screenshots below representing transitions before, during and after tests were conducted using <b>200 users per domain accessing concurrently (1000 users in total) for 15 minutes</b>. We started with a single EC2 server and scaled to 3 EC2 servers. We have an AutoScaling Group with a minimum of 1 and maximum of 3 using 3 Availability Zones.

  - <b>Before Tests</b>: Decrease Group Size is under state Alarm because  MemoryUtilization <= 80 for 300 seconds

<b>Server 1: i-040bf243891253709</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/DSpace-Testing-%26-Monitoring-Report-I/server1.png)

  - <b>During Tests</b>:

<b>Server 1: i-040bf243891253709</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/server2.png)

<b>Decrease Group Size has gone from Alarm to OK because  MemoryUtilization > 80 for 300 seconds</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/server3.png)

<b>Increase Group Size has gone from OK to Alarm because  MemoryUtilization >= 90 for 300 seconds. We expect an instance to be added to our Group</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/server4.png)

<b>Confirmation that an instance to be added to our Group</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/server5.png)

<b>See CloudWatch Dashboards for the respective servers over time</b>

<b>Server1:i-040bf243891253709</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/server6.png)

<b>Server 2: i-0403d34499d38d667</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/server7.png)

<b>Load is now shared between the 2 EC2 servers</>

<b>Server 1: i-040bf243891253709</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/server8.png)

<b>Server 2: i-0403d34499d38d667</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/server9.png)

<b>A third EC2 Instance is added to our Group as Increase Group Size is still in Alarm state after 300s</b>

<b>Server 3: i-0e9a378368fa078c5</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/server10.png)

<b>Confirmation that an instance to be added to our Group</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/server11.png)

<b>Load is now shared among 3 EC2 servers</b>

<b>Server 1: i-040bf243891253709<b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/server12.png)

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/server13.png)

<b>Server 2: i-0403d34499d38d667</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/server14.png)







