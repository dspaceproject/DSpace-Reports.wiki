<p align="center">
<b>Dspace installation <br>
Testing & Monitoring <br>
For week ending 13/10/2017</b></p>

<b>Testing using jmeter: </b>
 - Number of users 300 - 500 on all DSpace accounts concurrently. 

<b>Datadog Monitoring: </b>

<b>CPU Before, During and After Testing</b>
We conducted 2 tests:
 - 1st Test: 12.38 -  12.50 P.M
 - 2nd Test: 14.00 - 14.20 P.M

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/capture1.png)

<b>Memory Before, During and After Testing:</b>
 - 1st Test: 12.38 -  12.50 P.M
 - 2nd Test: 14.00 - 14.20 P.M

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/capture2.png)

<b>Postgres Before, During and After Testing:</b>
 - 1st Test: 12.38 -  12.50 P.M
 - 2nd Test: 14.00 - 14.20 P.M

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/capture3.png)

<b>Apache Before, During and After Testing:</b>
 - 1st Test: 12.38 -  12.50 P.M
 - 2nd Test: 14.00 - 14.20 P.M

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/capture4.png)

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/capture5.png)

<b>Datadog Agents after Autoscaling</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/capture6.png)

<b>CPU For 1st Autoscaled Instance (Test: 14.00 - 14.20 P.M, instance launched at 14.33 P.M)</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/capture7.png)

<b>Memory For 1st Autoscaled Instance (Test: 14.00 - 14.20 P.M, instance launched at 14.33 P.M)</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/capture8.png)

<b>CPU For 2nd Autoscaled Instance (Test: 14.00 - 14.20 P.M, instance launched at 14.45 P.M)</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/capture9.png)

<b>Memory For 2nd Autoscaled Instance (Test: 14.00 - 14.20 P.M, instance launched at 14.45 P.M)</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/capture10.png)

<b>Grafana EFS Monitoring (with 5 minute interval)</b>
The test was done to monitor the number of total Inputs and Outputs in from the EFS within a specific period of time. We noted that on average for the total time used (30 minutes), there was a total of 271 MilBytes, that’s the maximum total Input OutBytes. Thus throughput is equivalent to 0.143Mb/s.

<b>I/O During and After Testing</b>

![alt text](https://github.com/dspaceproject/DSpace-Reports/blob/master/DSpace%20Testing%20-%20Monitoring%20Report%20II/capture11.png)







