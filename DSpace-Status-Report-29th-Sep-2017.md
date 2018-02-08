<p align="center">
<b>DSpace Deployment in AWS<br>
Weekly Status Report<br>
For week ending 29/09/17<p>

| Milestone        | Planned Dates    | Actual Dates  | Comments 
| ------------- |:-------------:| -----:| ------- |
| **Category 3, 4, 5 and 6**
|**Task 1:** Implementing & Testing the Central EFS storage | 22-Sep-17 | 25-Sep-17 | Accomplished
|**Task 2:** Identify components and bottlenecks identification in existing application architecture | 26-Sep-17 | 26-Sep-17 | Accomplished
|**Task 3:** Decoupling Components & Layers with AWS capabilities | 27-Sep-17 | 27-Sep-17 | Accomplished
|**Task 4:** Components & features isolation PoCs and Pilot testing | 28-Sep-17 | 29-Sep-17 | In progress

**Week’s Plan**

Complete Categories 3 to 6: Design & Implementation.

### **Category 3's Summary**

After analyzing and decoupling the monolithic application having apache,tomcat web apps and DB within a single hosted to a  3-tier Architecture (Web, App and Database), we implemented & tested a Central EFS storage(Nas as a service)  (for the Dspace tomcat folder).

**Accomplishment**
 - Implemented & Tested a Central EFS storage(Nas as a service)  (for the each Dspace  installation)

### **Category 4's Summary**

Identify components in existing application architecture which can be isolated

**Components of the Existing Architecture**
 - Apache
 - Tomcat
 - DSpace
 - RDS Postgres database Instance
 - AWS EFS
 - Route 53
 - ELB

**Bottlenecks**
1. AWS EFS has known performance issues related to I/O , we are investigating for possible work-around/ optimal solutions and alternative options for implementation as we conduct the test
2. Introducing Auto-scaling on EC2 servers limiting the Tomcat instances that can be launched per EC2 Server to minimize the resource scaling activity due to memory upsurge on the EC2 instances
3. SSL Termination, RDS DB performance

### **Category 5's Summary**

Decoupling Components & Layers with AWS capabilities

**Accomplishments**

Making use of the following AWS services:

  - **Route 53.** We have 3 Alias record sets pointing to internet facing ELB which has our EC2 servers
    - http://dspace.dddke.net (1st DSpace running on Tomcat 1 - port 8080)
    - http://dspace1.dddke.net (2nd DSpace running on Tomcat 2 - port 8081)
    - http://dspace2.dddke.net (3rd DSpace running on Tomcat 3 - port 8082)

  - **DSpace can be accessed via the 3 subdomains using the following credentials:**
    - Email: dspace.project@digitaldividedata.com 

_N/B:  Each subdomain represents a different DSpace Instance._

  - **ELB.** We have an internet-facing ELB which routes traffic to our Tomcat EC2 servers. We are using the sticky session feature (session affinity) enabling the load balancer to bind a user's session to a specific instance. 
  - **EC2.** We have Apache, Tomcat and DSpace setup and installed. We have also configured Apache virtual hosting to serve requests from our subdomains. Tomcat is configured to serve up  web applications (webapps) from the respective DSpace installation directory mounted on EFS (/efs) as (/efs/dspace, /efs/dspace1, /efs/dspace2)
  - **AutoScaling.** The architecture will be configured  to scale up or down according to policy to be determined.
  - **RDS.** We are using RDS Postgres DB Instance for our databases (dspacedb, dspacedb1 and dspacedb2)
  - **EFS.** We have successfully implemented and tested this, we have mounted the 3 dspace folders onto the EFS (/dspace, /dspace1 and /dspace2). This allows sharing of resources amongst EC2 Tomcat instances. 

**Plans for next week **

Continue with Category 6: Components & features isolation PoCs and Pilot testing