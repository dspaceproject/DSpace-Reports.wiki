<b>Dspace Installation<br>
Testing & Monitoring<br>
For Week Ending 6/10/2017<b>

<b>Testing using jmeter:
 - Number of users 300 - 500 on all DSpace accounts concurrently. 

<b>CloudWatch Monitoring</b>:
We monitored memory consumption before, during and after load testing. We created a <b>first alarm</b> to trigger an increase in group size when <b>MemoryUtilization</b> >= 90 for 300 seconds. When this was breached, additional instances were added to our Autoscaling group. A <b>second alarm</b> was created to trigger a decrease in group size when MemoryUtilization <= 80 for 300 seconds. When this was breached, instances were removed from our AutoScaling group using the <b>NewestInstance</b> termination policy. This goes on based on <b>MemoryUtilization</b> of our server. See the screenshots below representing transitions before, during and after tests were conducted using <b>200 users per domain accessing concurrently (1000 users in total) for 15 minutes</b>. We started with a single EC2 server and scaled to 3 EC2 servers. We have an AutoScaling Group with a minimum of 1 and maximum of 3 using 3 Availability Zones.

  - <b>Before Tests</b>: Decrease Group Size is under state Alarm because  MemoryUtilization <= 80 for 300 seconds

<b>Server 1: i-040bf243891253709</b>


