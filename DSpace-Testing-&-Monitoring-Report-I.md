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

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server1.png)

  - <b>During Tests</b>:

<b>Server 1: i-040bf243891253709</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server2.png)

<b>Decrease Group Size has gone from Alarm to OK because  MemoryUtilization > 80 for 300 seconds</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server3.png)

<b>Increase Group Size has gone from OK to Alarm because  MemoryUtilization >= 90 for 300 seconds. We expect an instance to be added to our Group</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server4.png)

<b>Confirmation that an instance to be added to our Group</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server5.png)

<b>See CloudWatch Dashboards for the respective servers over time</b>

<b>Server1:i-040bf243891253709</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server6.png)

<b>Server 2: i-0403d34499d38d667</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server7.png)

<b>Load is now shared between the 2 EC2 servers</b>

<b>Server 1: i-040bf243891253709</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server8.png)

<b>Server 2: i-0403d34499d38d667</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server9.png)

<b>A third EC2 Instance is added to our Group as Increase Group Size is still in Alarm state after 300s</b>

<b>Server 3: i-0e9a378368fa078c5</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server10.png)

<b>Confirmation that an instance to be added to our Group</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server11.png)

<b>Load is now shared among 3 EC2 servers</b>

<b>Server 1: i-040bf243891253709<b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server12.png)

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server13.png)

<b>Server 2: i-0403d34499d38d667</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server14.png)

<b>Server 3: i-0e9a378368fa078c5</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server15.png)

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server16.png)

<b>Issues</b>
 - Memory is a custom metric. 
 - Checking if the jmeter script releases connections after tests are done.
 - The CloudWatchClient.pm module caches instance metadata locally.

<b>Grafana (RDS and EFS)<b>

<b>RDS</b>
<b>Before Testing</b>

|<b> S/No  | Metrics (RDS)     | Result    </b>|
| ------|:----------------: |---------: |
| 1     |CPU Utilization    |1%         |
| 2     |Client Connections |Average 537|
| 3     |Free Memory        |6.16 GiB   |
| 4     |Free Storage       |18.78 GiB  |
| 5     |ReadIOPs           |1.10       |
| 6     |WriteIOPs          |1.63       |
| 7     |Read Latency       |0ns        |
| 8     |Write Latency      |2.6ms      |
| 9     |Read Throughput    |0          |
| 10    |Write Throughput   |293        |
| 11    |Network Received   |499Bps     |
| 12    |Network Transmitted|1.9kBps    |

<b>Screenshot Before Testing</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server17.png)

<b>After Testing</b>

|<b> S/No  | Metrics (RDS)     | Result    </b>|
| ------|:----------------: |---------: |
| 1     |CPU Utilization    |4%         |
| 2     |Client Connections |692        |
| 3     |Free Memory        |5.8        |
| 4     |Free Storage       |18.78      |
| 5     |ReadIOPs           |0          |
| 6     |WriteIOPs          |1.21       |
| 7     |Read Latency       |0          |
| 8     |Write Latency      |1.43       |
| 9     |Read Throughput    |0          |
| 10    |Write Throughput   |19.2       |
| 11    |Network Received   |57.8kBps   |
| 12    |Network Transmitted|54.6kBps   |

<b>Screenshot After Testing</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server18.png)

<b>Issues</b>
 - It should be noted that grafana currently installed uses cloudwatch metrics therefore limited to default metrics. 

<b>EFS</b>
<b>Before Testing</b>

|<b> S/No  | Metrics (RDS)   | Result </b>|
| ------|:----------------: |---------: |
| 1 | DataWriteIOBytes_Average | 138.5 KiB |
| 2 | DataReadIOBytes_Average  | 14.1 KiB |
| 3 | MetadataIOBytes_Average  | 4.0 KiB |
| 4 | ClientConnections_sum    | 4 |
| 5 | BurstCreditBalance_Average| 1.696 TiB|
| 6 | PermittedThroughput_Average|  105 MBps|
| 7 | PercentIOLimit|  15% |

<b>After Testing</b>

|<b> S/No  | Metrics (RDS)   | Result </b>|
| ------|:----------------: |---------: |
| 1 | DataWriteIOBytes_Average | 134.0 KiB |
| 2 | DataReadIOBytes_Average  | 4.4 KiB |
| 3 | MetadataIOBytes_Average  | 4.0 KiB |
| 4 | ClientConnections_sum    | 4 |
| 5 | BurstCreditBalance_Average| 1.688 TiB|
| 6 | PermittedThroughput_Average|  105 MBps|
| 7 | PercentIOLimit|  18% |

<b>Screenshot (15 minutes Testing)</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace-Testing---Monitoring-Report-I/server19.png)