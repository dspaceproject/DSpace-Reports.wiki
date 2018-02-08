<p align="center">
<b>DSpace Deployment in AWS<br>
Weekly Status Report<br>
For week ending 13/10/2017</b>
</p>

| Milestone        | Planned Dates    | Actual Dates  | Comments 
| ------------- |:-------------:| -----:| ------- |
| **Category 5 and 6**
| Task 1: Decoupling Components & Layers with AWS capabilities| 09-Oct-17 | 13-Oct-17 | In progress
| Task 2:Components & features isolation PoCs and Pilot testing| 09-Oct-17 | 13-Oct-17 | In progress

**Week’s Plan**

Category 6 and start Category 7

### **Category 6's Summary**

Components & features isolation PoCs and Pilot testing.

**Tasks** 
 - Task 1: Testing using jmeter on App & EFS
 - Task 2: Cloudwatch/Grafana Monitoring

**Accomplishment** 
 - Ongoing Test on Java WebApp & EFS performance.

**Category 7's Summary**

Asynchronous component interaction experimentation & tests.

**Accomplishment**
 - **Component Interaction.** Based on decoupling of the infrastructure and tests conducted thereafter shows the different components Apache, webapp (java), Dspace(accounts) storage on both EFS & Postgres DB interact seamlessly. 
 - **Monitoring/Tests.** We have actively tested using jmeter simulating between 300 and 500 users on all DSpace accounts concurrently and monitoring using **AWS CloudWatch, Grafana and Datadog**. 

**Issues**
 - Areas we need to establish are the real performance metrics on the current production workloads:
    - What’s  the typical production workload throughputs if measured?
    - What’s the volume allocation for the shared storage per EC server?
    - Is there current use of provisioned IOPs or General purpose SSD?
    - AWS EFS which has no initial provisioning of file size which grows with more data addition, larger bursting rates for longer periods are achievable with the increase of the filesystem size.
Scaling-down instance based on custom-metric (memory) as average **(70%)** performance of the instances-scaled limited support (i) w**hat’s the dspace production memory utilization over a period of time to assist in our scaling efforts?**
    - Handling auto-scaling sets for different dspace(accounts) per EC2 instance

**Plans for next week**

Continue with Category 6 and Category 7