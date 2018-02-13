<p align="center">
<b>DSpace Deployment in AWS<br>
Weekly Status Report<br>
For week ending 19/01/2018</b>

| Milestone      | Planned Dates           | Actual Date  | Comments |
| ------------- |:-------------:| -----:|      -------------            |
**Category 6**
| Task 1: Components & features isolation PoCs and Pilot testing| 20-Nov-17 | 08-Dec-17 | In progress |
**Category 7**
| Task 2: Asynchronous component interaction experimentation & tests |  20-Nov-17    |08-Dec-17    | Complete |
**Category 8**
| Task 3: Elasticity implementation to overall application architecture| 20-Nov-17      | 08-Dec-17  | Complete 
**Category 9**
| Task 4: Experimentation on automated installation & upgrade for the application architecture on AWS | 27-Nov17 | 31-Dec-17 | in Progress
**Category 10**
| Task 5: Testing , Integration & Recommendations | 15-Jan-18 | 19-Jan-18 | In Progress |

**Week’s Plan**

Category 6,7,8,9

### **Category 6's Summary**

Components & features isolation PoCs and Pilot testing.

**Tasks** 
 - Task 1: Testing performance between EFS & EBS(SSD) on the dspace accounts  (continuation)
 - Task 2: Monitoring  (continuation)

**Accomplishment**
 - Ongoing tests to be done with configuration management

### **Category 7's Summary**

Asynchronous component interaction experimentation & tests. 

**Imported data to DSpace accounts.**

**Accomplishment**
 - Complete

**Category 8's Summary (Autoscaling Sets)**

Elasticity implementation to overall application architecture.

Tasks 
 - Task 1: Auto Scaling Sets

**Accomplishment**
 - Complete

**Category 9's Summary**

Experimentation on automated installation & upgrade for the application architecture on AWS

**Accomplishment**
 - **Puppet-labs Apache**:  Complete installation and setup  of Apache with Tomcat vhosts
 - **Puppet-labs Tomcat**:  Complete installation and setup multiple Tomcat instances
 - **Puppet DSpace**: Complete installation and setup of multiple DSpace accounts
 - **Integration of puppet apache,tomcat & dspace modules**: 1 Apache manifest, 1 Tomcat manifest, 1 DSpace manifests
 - **CloudFormation**: Complete template that creates 1 VPC, 3 subnets in 3 AZs, 1 Application Load Balancer, 3 
 - Target Groups, 3 Launch Configurations (pulls the server initialisation script from github and S3), 3 Autoscaling Groups
 - **Cron jobs/scripts:**
   - Check for any changes in our modules on github and pulls them using git pull 
   - Sync manifests in our private bucket on s3
**Serverless Puppet Environment (In progress)**

**The environment includes the following:**
 - Setup repo for each Autoscaling Sets for handling various dspace accounts
 - Takes account of provisioning during Autoscaling for each Autoscaling-set (each autoscaling set handles a maximum number of accounts apprx. 5)
 - SSL Termination is done on the Elastic Load Balancer

**Observations/Findings Summary**

**Pending**
 - Conditional deployment of DSpace accounts on respective instance/different autoscaling sets

**Accomplished**
 - Automated database creation (site.pp creates a database on the fly then installs DSpace accounts listed on DSpaceDirect_Sites:)

**Findings**
 - Provisioning of a DSpace account using hiera now takes a shorter time (1 minute 30 seconds)

### **Category 10's Summary**

Testing , Integration & Recommendations

**Accomplishment**
 - tests/integratOngoingion using puppet

**Plans for next week**

Continue with Category 10


<p align="center">
<b>Testing Report <br>
DSpace Automation & Deployment <br>
For week ending 19/01/2018</b>
</p>

### **1. Summary**

**a) cloud-init script:**
 - The cloud-init.yaml initialises the server, installs pre-requisite packages, and configures cron jobs to ensure that our environment is synchronised at all times. It also installs the 1st DSpace account.

**b) Github Repositories:**
 - Stores some packages/modules used as pre-requisites for dspace deployment:
   - Serverless - https://github.com/dspaceproject/serverless.git
   - Apache - https://github.com/dspaceproject/apache.git  
   - Tomcat -https://github.com/dspaceproject/tomcat.git 
   - Dspace - https://github.com/dspaceproject/dspace.git

**c) s3 Bucket**
 - Stores manifests (which has  sensitive information such as passwords, rds endpoints etc). The following sample manifests can be accessed through the provided pre-signed urls (**expires in 72 hours**):
   - apache.pp - [Apache Manifest With Virtual Hosts](https://puppet-serverless.s3.amazonaws.com/manifests/apache.pp?AWSAccessKeyId=AKIAJO7I7ZRF7LON3JGQ&Expires=1516884510&Signature=m1lpsh97aZyf1VSirqW4PewKevY%3D)
   - dspace.pp - [DSpace Account 1](https://puppet-serverless.s3.amazonaws.com/manifests/dspace.pp?AWSAccessKeyId=AKIAJO7I7ZRF7LON3JGQ&Expires=1516884455&Signature=d9j0LxNMBa%2Fn1nFI17L5fCOuWeg%3D)
   - tomcat.pp - [Tomcat Instance 1](https://puppet-serverless.s3.amazonaws.com/manifests/tomcat.pp?AWSAccessKeyId=AKIAJO7I7ZRF7LON3JGQ&Expires=1516884408&Signature=LKKkY8Ezq8iZRTHOFLYaIQZ%2BTTE%3D)

**d) CloudFormation Template:**
 - Stored in s3 and can be accessed through the provided pre-signed url (**expires in 72 hours**):
   - CloudFormation [Template](https://puppet-serverless.s3.amazonaws.com/cloudformation_template/dspace_project_staging_template.json?AWSAccessKeyId=AKIAJO7I7ZRF7LON3JGQ&Expires=1516884254&Signature=XgRhwynQuAMYObBG4v5rtx53PgQ%3D)

**e) Hiera Configuration Files:**
 - in s3 and can be accesStoredsed through the provided pre-signed urls (**expires in 72 hours**):
   - hiera.yaml - [Hiera](https://puppet-serverless.s3.amazonaws.com/hiera.yaml?AWSAccessKeyId=AKIAJO7I7ZRF7LON3JGQ&Expires=1516882281&Signature=HKtfkZJgZcjcpDrBfpCsM5rXqps%3D)
   - site.pp - [DSpace Sites](https://puppet-serverless.s3.amazonaws.com/manifests/site.pp?AWSAccessKeyId=AKIAJO7I7ZRF7LON3JGQ&Expires=1516882805&Signature=5Ozouuk15A5zcp5o3HdaOMHrwMw%3D)
   - dspace.dddke.net.yaml -[ 2 DSpace Accounts](https://puppet-serverless.s3.amazonaws.com/hieradata/dspace.dddke.net.yaml?AWSAccessKeyId=AKIAJO7I7ZRF7LON3JGQ&Expires=1516882735&Signature=5O5JFVVjMQ%2Bhml6T599uXPTFzmw%3D)
   - common.yaml - [Classes](https://puppet-serverless.s3.amazonaws.com/hieradata/common.yaml?AWSAccessKeyId=AKIAJO7I7ZRF7LON3JGQ&Expires=1516882588&Signature=xuOC1Jv5sJo46kPQZEixUDTFRj8%3D)

### **2. Deployment**

**a) Infrastructure Setup**

**CloudFormation**

CloudFormation creates the entire infrastructure including bootstrapping of the 1st DSpace account. The template creates the following AWS resources;

* A single VPC
* 3 Public Subnets
* A Route Table
* One Application Load Balancer with one Listener
* Three Target Groups
* Three Auto Scaling Sets
* Three Launch Configurations
* Three Mount Targets for each Subnet
* Application Load Balancer Security Group
* Instance Security Group allowing traffic only from the Application Load Balancer Security Group
* Mount Target Security Group allowing traffic on port 2049 from the instances
* An Elastic File System which is mounted on each instance
* Fifteen Listener Rules for the Application Load Balancer
* Each Auto Scaling Group launches instances in its Target Group
* Every instance launched is bootstrapped to persistently mount the efs then installing various dspace accounts and tomcats upon booting. This is accomplished by the use of an external cloud-init file as explained below.
* The Application Load Balancer uses the different listener rules specified to send traffic to instances in a particular target group

**b) DSpace Deployment (1st Account)**

Userdata used for  bootstrapping to launch and deploy dspace account utilized as shown below:

**#include** https://raw.githubusercontent.com/dspaceproject/serverless/master/cloud-init.yaml

The cloud-init does the following:

1. Installs the following dependency packages: `wget, nfs-common, jq, git, ruby, puppet, python-pip, awscli`
2. Clones the following repository which contained in the  Puppetfile: (https://github.com/dspaceproject/serverless.git )
3. Installs librarian-puppet and cloned puppet modules (via librarian-puppet)
4. Pulls manifests from a private bucket (puppet-serverless) in S3 (samples provided above)
5. Creates a cron job (gitpull) in `/etc/cron.d/` periodically pulling updates from the repository locations
6. Mounts EFS
7. Runs puppet apply for the 1st customer account (apache, dspace and tomcat)

**c) Additional Customer deployment**

  - **Add Customer Apache configuration**

**`root@puppet# puppet apply $PUPPET_DIR/manifests/apache.pp -v`**

`Info: Loading facts`
`Info: Loading facts`
`Info: Loading facts`
`Info: Loading facts`
`Info: Loading facts`
`Warning: Config file /etc/puppet/hiera.yaml not found, using Hiera defaults`
`Notice: Compiled catalog for dspace.dddke.net in environment production in 1.11 seconds`
`Info: Applying configuration version '1516017755'`
`Notice: /Stage[main]/Apache/Package[httpd]/ensure: ensure changed 'purged' to 'present'`
`Info: /Package[httpd]: Scheduling refresh of Class[Apache::Service]`
`Notice: /Stage[main]/Apache/Exec[mkdir /etc/apache2/conf.d]/returns: executed successfully`
`Notice: /Stage[main]/Apache/File[/etc/apache2/sites-enabled/000-default.conf]/ensure: removed`
`Notice: /Stage[main]/Apache::Mod::Mime/Apache::Mod[mime]/File[mime.load symlink]/target: target changed '../mods-available/mime.load' to '/etc/apache2/mods-available/mime.load'`

  - **Deploy specific customer**

**`root@puppet:/etc/puppet# puppet apply <customer>.pp -v`**

`Info: Loading facts`
`Info: Loading facts`
`Info: Loading facts`
`Info: Loading facts`
`Info: Loading facts`
`Notice: /Stage[main]/Main/Dspace::Install[/mnt/efs/dspace]/Exec[Install DSpace to /mnt/efs/dspace]/returns:      [echo]`
`Notice: /Stage[main]/Main/Dspace::Install[/mnt/efs/dspace]/Exec[Install DSpace to /mnt/efs/dspace]/returns: `
`Notice: /Stage[main]/Main/Dspace::Install[/mnt/efs/dspace]/Exec[Install DSpace to /mnt/efs/dspace]/returns: BUILD SUCCESSFUL`
`Notice: /Stage[main]/Main/Dspace::Install[/mnt/efs/dspace]/Exec[Install DSpace to /mnt/efs/dspace]/returns: Total time: 6 seconds`
`Notice: /Stage[main]/Main/Dspace::Install[/mnt/efs/dspace]/Exec[Install DSpace to /mnt/efs/dspace]: Triggered 'refresh' from 1 events`
`Notice: /Stage[main]/Main/Dspace::Install[/mnt/efs/dspace]/Exec[Create DSpace Administrator]/returns: Administrator account created`
`Notice: /Stage[main]/Main/Dspace::Install[/mnt/efs/dspace]/Exec[Create DSpace Administrator]/returns: executed successfully`
`Notice: Finished catalog run in 418.20 seconds`
`root@puppet:/etc/puppet# ls /mnt/efs/`
`dspace`
`root@puppet:/etc/puppet# ls /mnt/efs/dspace/`
`assetstore  bin  config  etc  exports  handle-server  lib  log  reports  search  solr  triplestore  upload  var  webapps`
`root@puppet:/etc/puppet# `

  - **Install the Tomcat**

**`root@puppet:/etc/puppet# puppet apply tomcat.pp -v`**

`Info: Loading facts`
`Info: Loading facts`
`Info: Loading facts`
`Info: Loading facts`
`Info: Loading facts`
`Warning: Config file /etc/puppet/hiera.yaml not found, using Hiera defaults`
`Notice: Compiled catalog for puppet.dddke.net in environment production in 0.59 seconds`
`Info: Applying configuration version '1516020201'`
`Notice: /Stage[main]/Java/Exec[java]/returns: executed successfully`
`Notice: /Stage[main]/Main/Tomcat::Instance[tomcat]/Tomcat::Install[tomcat]/Tomcat::Install::Source[tomcat]/Group[tomcat]/ensure: created`
`Notice: /Stage[main]/Main/Tomcat::Instance[tomcat]/Tomcat::Install[tomcat]/Tomcat::Install::Source[tomcat]/User[tomcat]/ensure: created`
`Notice: /Stage[main]/Main/Tomcat::Instance[tomcat]/File[/opt]/owner: owner changed 'root' to 'tomcat'`
`Notice: /Stage[main]/Main/Tomcat::Instance[tomcat]/File[/opt]/group: group changed 'root' to 'tomcat'`
`Notice: /Stage[main]/Main/Tomcat::Instance[tomcat]/Tomcat::Install[tomcat]/Tomcat::Install::Source[tomcat]/File[/opt/tomcat]/ensure: created`

**d) Improvements**

**Accomplished**
 - Automated database creation (site.pp creates a database on the fly then installs DSpace accounts listed on DSpaceDirect_Sites:)
 - Reusing code: We have adopted the use of hiera (in progress)

**Findings****expires in 72 hours**
 - Provisioning of a DSpace account using hiera now takes a shorter time (1 minute 30 seconds)

**Issues Noted**
 - Rewriting the code to make it leaner by combing DSpace, Tomcat and Apache manifests

### **3. Sample Configuration**

**Apache vhosts**

**a) Sample DSpace sites**

**`#sudo vim /etc/apache2/sites-available/dspace.conf`**<br>
<VirtualHost *:80><br>
  ServerName puppet.dddke.net<br>
  RewriteEngine on<br>
  RewriteCond %{REQUEST_URI} ^/$<br>
  RewriteRule ^/(.*)$ /xmlui/ [l,PT]<br>
  JkMount  /xmlui* tomcat<br>
</VirtualHost>

**`#sudo vim /etc/apache2/sites-available/dspace1.conf`**<br>
<VirtualHost *:80><br>
  ServerName puppet1.dddke.net<br>
  RewriteEngine on<br>
  RewriteCond %{REQUEST_URI} ^/$<br>
  RewriteRule ^/(.*)$ /xmlui/$1 [l,PT]<br>
  JkMount  /xmlui* tomcat1<br>
</VirtualHost>

**b) workers.properties**

worker.list=tomcat,tomcat1<br>
worker.tomcat.type=ajp13<br>
worker.tomcat.port=8009<br>
worker.tomcat.host=localhost<br>

worker.tomcat1.type=ajp13<br>
worker.tomcat1.port=8109<br>
worker.tomcat1.host=localhost