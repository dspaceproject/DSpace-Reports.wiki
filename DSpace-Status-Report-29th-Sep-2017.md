<p align="center" >
<b>DSpace Deployment in AWS<br>
Weekly Status Report<br>
For week ending 29/09/17</b>

| Milestone | Planned Date| Actual Dates | Comments
| ----------|:-----------:| ------------:|---------:|
| <b> Category 3, 4, 5 and 6</b>         | |         |          |
| **Task** 1:Implementing & Testing the Central EFS storage     | 22-Sep-17     |   25-Sep-17 |Accomplished|
|**Task** 2:  Identify components and bottlenecks identification in existing application architecture | 26-Sep-17 |26-Sep-17 | Accomplished
|**Task** 3: Decoupling Components & Layers with AWS capabilities | 27-Sep-17 | 27-Sep-17 | Accomplished
|**Task** 4: Components & features isolation PoCs and Pilot testing | 28-Sep-17,29-Sep-17 |28-Sep-17 | In progress

<br>**Week’s Plan**<br>
Complete Categories 3 to 6: Design & Implementation.

<br>**Category 3's Summary**<br>
After analysing and decoupling the monolithic application having apache,tomcat web apps and DB within a single hosted to a  3-tier Architecture (Web, App and Database), we implemented & tested a Central EFS storage(Nas as a service)  (for the Dspace  tomcat folder).

<br>**Accomplishment**<br>
Implemented & Tested a Central EFS storage(Nas as a service)  (for the each Dspace  installation)

<br>**Category 4's Summary**<br>
Identify components in existing application architecture which can be isolated

<br>**Components of the Existing Architecture**<br>
* Apache
* Tomcat
* DSpace
* RDS Postgres database Instance
* AWS EFS
* Route 53
* ELB

**Bottlenecks**
* AWS EFS has known performance issues related to I/O , we are investigating for possible work-around/ optimal solutions and alternative options for implementation as we conduct the test
* Introducing Auto-scaling on EC2 servers limiting the Tomcat instances that can be launched per EC2 Server to minimize the resource scaling activity due to memory upsurge on the EC2 instances
* SSL Termination, RDS DB performance

<br>**Category 5's Summary**<br>
Decoupling Components & Layers with AWS capabilities

<br>**Accomplishments**<br>
Making use of the following AWS services:

* Route 53. We have 3 Alias record sets pointing to internet facing ELB which has our EC2 servers
    - http://dspace.dddke.net (1st DSpace running on Tomcat 1 - port 8080)
    - http://dspace1.dddke.net (2nd DSpace running on Tomcat 2 - port 8081)
    - http://dspace2.dddke.net (3rd DSpace running on Tomcat 3 - port 8082)

               DSpace can be accessed via the 3 subdomains using the following credentials:
                         Email: dspace.project@digitaldividedata.com 
                           
               N/B:  Each subdomain represents a different DSpace Instance.

* <b>ELB.</b> We have an internet-facing ELB which routes traffic to our Tomcat EC2 servers. We are using the sticky session feature (session affinity) enabling the load balancer to bind a user's session to a specific instance. 
* <b>EC2.</b> We have Apache, Tomcat and DSpace setup and installed. We have also configured Apache virtual hosting to serve requests from our subdomains. Tomcat is configured to serve up  web applications (webapps) from the respective DSpace installation directory mounted on EFS (/efs) as (/efs/dspace, /efs/dspace1, /efs/dspace2)
* <b>AutoScaling.</b> The architecture will be configured  to scale up or down according to policy to be determined.
* <b>RDS.</b> We are using RDS Postgres DB Instance for our databases (dspacedb, dspacedb1 and dspacedb2)
* <b>EFS.</b> We have successfully implemented and tested this, we have mounted the 3 dspace folders onto the EFS (/dspace, /dspace1 and /dspace2). This allows sharing of resources amongst EC2 Tomcat instances. 

<br>**Plans for next week**<br> 
Continue with Category 6: Components & features isolation PoCs and Pilot testing


