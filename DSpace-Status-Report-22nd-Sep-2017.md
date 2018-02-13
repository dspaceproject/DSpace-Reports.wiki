
|Milestone | Planned Date| Actual Dates| Comments|
|--------|:-------:|--------:|----------|
| **Category 1, 2 & 3**
|**Task 1**: Dspace documentation & application architecture discovery| 18-Sep-17| 18-Sep-17 | Accomplished|
|**Task 2**:Initial Installation and setup of DSpace| 18-Sep-17|18-Sep-17|Accomplished|
|**Task 3**: Multiple DSpace Instances on a single EC2 Server|19-Sep-17|19-Sep-17|Accomplished|
|**Task 4**:Apache (mod_jk) proxy Single EC2 server to integrate with Tomcat EC2 Instances|19-Sep-17|19-Sep-17|Accomplished|
|**Task 5**:Decoupling the components of the application Architecture (Web,Application,Database)|20-Sep-17|20-Sep-17|Accomplished|
|**Task 6**: Migration of internal EC2 hosted DB within  the Tomcat EC2 server to RDS Postgres DB Instance|20-Sep-17|20-Sep-17|Accomplished|
|**Task 7**: Investigating & experimenting on Shared storage Amazon EFS for Dspace folders|21-Sep-17|21-Sep-17|Accomplished|
|**Task 8**:Implementing & Testing the Central EFS storage|22-Sep-17|22-Sep-17|In progress|

**Week's Plan:**

Complete Categories 1 to 3: Complete architecture

### **Category 1 & 2's Summary**

We setup and installed a single DSpace Instance  also configured Apache Standalone to receive requests and route to various Tomcat Instances.

**Accomplishments:**

Successfully installed  and setup
 - Single DSpace instance on EC2 Server initially on a (t2.medium), both hosting **Postgres database and Tomcat App.**

### **Category 3's Summary**
 - Setup and installed **multiple DSpace** Instances, and migrated the internal EC2 hosted DB within the Tomcat EC2 server to AWS RDS Postgres DB Instance. 
 - Analysed and decoupled the monolithic application having **apache,tomcat web apps** and DB within a single hosted to a **3-tier Architecture** (Web, App and Database).

**Tasks**
  - Task 1: Multiple DSpace Instances
  - Task 2: Apache (mod_jk) proxy to integrate with Tomcat
  - Task 3: Decoupling the components of the application Architecture (Web,Application,Database)
    - Potential bottlenecks Memory and shared EC2 infrastructure for all the applications
  - Task 4: Migration of internal EC2 hosted DB within  the Tomcat EC2 server to RDS Postgres DB Instance
  -Task 5: Investigating & experimenting on Shared storage Amazon EFS for Dspace folders
  - Task 6: Implementing & Testing the Central EFS storage

**Accomplishments:**

Setup and installed
  - Three(3) Multi-DSpace instances each running on its own tomcat instance, and Postgres DB to handle the requests. 
  - Dspace instances served by AWS RDS Postgres database Instance. 
  - Apache to Load balance traffic between the Tomcat Instances.
  - Implementing & Testing a Central EFS storage(Nas as a service)  (for the Dspace  tomcat folder)

**Issues:**

1. AWS EFS (Elastic File System)coverage is limited to the following regions:
    - US East (Ohio) Region 
    - US East (N. Virginia) Region 
    - US West (Oregon) Region 
    - EU (Frankfurt) Region
    - EU (Ireland) Region
    - Asia Pacific (Sydney) Region

2. Tomcat seems to be a memory consumer for the initial setup we are using (t2.large) this will be upgrade to t2.2xlarge or m4.large when testing for Testing
3. Ascertain if the webapps change or any other component (Dspace asset store/postgres DB) in the course of the application lifecycle

**Plans for next week**

Complete Categories 4 to 6: Design & Implementation.