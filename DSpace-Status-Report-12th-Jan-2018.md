
|Milestone|Planned Date|Actual Dates|Comments
|-------|:-------:|---------:|-------:|
**Category 6**
Task 1: Components & features isolation PoCs and Pilot testing|20-Nov-17|08-Dec-17|In progress
**Category 7**
Task 2: Asynchronous component interaction experimentation & tests|20-Nov-17|08-Dec-17|Complete
**Category 8**
Task 3: Elasticity implementation to overall application architecture|20-Nov-17|08-Dec-17|Complete
**Category 9**
Task 4: Experimentation on automated installation & upgrade for the application architecture on AWS|27-Nov-17|31-Dec-17|In progress
**Category 10**
Task 5: Testing, Integration & Recommendations|8-Jan-18|12-Jan-18|In progress

### **Week’s Plan**

Category 6,7,8,9

### **Category 6's Summary**

Components & features isolation PoCs and Pilot testing.

**Tasks** 

 - Task 1: Testing performance between EFS & EBS(SSD) on the dspace accounts  (continuation)
 - Task 2: Monitoring  (continuation)

**Accomplishment**
 - Ongoing tests to be done with configuration management

**Category 7's Summary**

Asynchronous component interaction experimentation & tests. 

**Imported data to DSpace accounts.**

**Accomplishment**
 - Complete

**Category 8's Summary (Autoscaling Sets)**

Elasticity implementation to overall application architecture.

**Tasks **
 - Task 1: Auto Scaling Sets

**Accomplishment**
 - Complete

**Category 9's Summary**

Experimentation on automated installation & upgrade for the application architecture on AWS

**Accomplishment**
  - **Puppet-labs Apache**: Complete installation and setup  of Apache with Tomcat vhosts
  - **Puppet-labs Tomcat**: Complete installation and setup multiple Tomcat instances
  - **Puppet DSpace**: Complete installation and setup of multiple DSpace accounts
  - **Integration of puppet apache,tomcat & dspace modules**: 1 Apache manifest, 1 Tomcat manifest, 1 DSpace manifests
  - **CloudFormation**: Complete template that creates 1 VPC, 3 subnets in 3 AZs, 1 Application Load Balancer, 3 Target Groups, 3 Launch Configurations (pulls the server initialisation script from github and S3), 3 Autoscaling Groups
  - **Cron jobs/scripts**: 
    - Check for any changes in our modules on github and pulls them using git pull 
    - Sync manifests in our private bucket on s3

**Serverless Puppet Environment (In progress)**

The environment includes the following:
  - Setup repo for each Autoscaling Sets for handling various dspace accounts
  - Takes account of provisioning during Autoscaling for each Autoscaling-set (each autoscaling set handles a maximum number of accounts apprx. 5)
  - SSL Termination is done on the Elastic Load Balancer

**Observations/Findings Summary**

**Pending**

1. Conditional deployment of DSpace accounts on respective instance/different autoscaling sets
2. Automated database creation during scaling

**Issues**

3. Time taken deploy a DSpace account is between 480 - 600 seconds

### **Category 10's Summary**

Testing , Integration & Recommendations

**Accomplishment**

Ongoing tests/integration using puppet

**Plans for next week**

Continue with Category 10

<p align="center">
<b>Testing Report<br>
DSpace Automation & Deployment<br> 
For week ending 12/01/2018</b>

### **1. Summary**

**a) cloud-init script:**

The cloud-init.yaml initialises the server, installs pre-requisite packages, and configures cron jobs to ensure that our environment is synchronised at all times. It also installs the 1st DSpace account.

**b) Github Repositories:**

Stores some packages/modules used as pre-requisites for dspace deployment:

  - Serverless: https://github.com/dspaceproject/serverless.git
  - Apache: https://github.com/dspaceproject/apache.git  
  - Tomcat: https://github.com/dspaceproject/tomcat.git 
  - Dspace: https://github.com/dspaceproject/dspace.git
 
**c) s3 Bucket**

Stores manifests (which has  sensitive information such as passwords, rds endpoints etc) 

The following sample manifests can be accessed through the provided pre-signed urls **(expires in 72 hours)**:
 
  - apache.pp - [Apache Manifest With Virtual Hosts]( https://s3-eu-west-1.amazonaws.com/puppet-serverless/manifests/apache.pp?X-Amz-Credential=AKIAJFE3GQBM6BZLBIDQ%2F20180115%2Feu-west-1%2Fs3%2Faws4_request&X-Amz-Expires=259200&X-Amz-SignedHeaders=host&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20180115T093234Z&X-Amz-Signature=3abab4a489c727631280aec68d9c652045a4f6b175f1624afa7d12a3408eb760)
  - dspace.pp - [DSpace Account 1](https://s3-eu-west-1.amazonaws.com/puppet-serverless/manifests/dspace.pp?X-Amz-Credential=AKIAJFE3GQBM6BZLBIDQ%2F20180115%2Feu-west-1%2Fs3%2Faws4_request&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-SignedHeaders=host&X-Amz-Expires=259200&X-Amz-Date=20180115T093346Z&X-Amz-Signature=74ea4ec485e2381b1e333f86dc7460081da7536255fb86787238fab9d986d97f)
  - tomcat.pp - [Tomcat Instance 1](https://s3-eu-west-1.amazonaws.com/puppet-serverless/manifests/tomcat.pp?X-Amz-SignedHeaders=host&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJFE3GQBM6BZLBIDQ%2F20180115%2Feu-west-1%2Fs3%2Faws4_request&X-Amz-Expires=259200&X-Amz-Date=20180115T093414Z&X-Amz-Signature=d5f5e9ac8e13481b9743e1593f6fe3b29441eadc8635dfdee9e1cd085a911a0e)

**CloudFormation Template: **

Stored in s3 and can be accessed through the provided pre-signed url **(expires in 72 hours)**:

CloudFormation - [Template](https://s3-eu-west-1.amazonaws.com/puppet-serverless/cloudformation_template/dspace_project_staging_template.json?X-Amz-Credential=AKIAJFE3GQBM6BZLBIDQ%2F20180115%2Feu-west-1%2Fs3%2Faws4_request&X-Amz-Expires=259200&X-Amz-Date=20180115T115124Z&X-Amz-SignedHeaders=host&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Signature=0592e25e8e9e63215397363df99d3c071d4b3a27b8b721e7e745fd4ff3b64c33)

### **Deployment**

**a) Infrastructure Setup**

**CloudFormation**

CloudFormation creates the entire infrastructure including bootstrapping of the 1st DSpace account.

The template creates the following AWS resources;

  - A single VPC
  - 3 Public Subnets
  - A Route Table
  - One Application Load Balancer with one Listener
  - Three Target Groups
  - Three Auto Scaling Sets
  - Three Launch Configurations
  - Three Mount Targets for each Subnet
  - Application Load Balancer Security Group
  - Instance Security Group allowing traffic only from the Application Load Balancer Security Group
  - Mount Target Security Group allowing traffic on port 2049 from the instances
  - An Elastic File System which is mounted on each instance
  - Fifteen Listener Rules for the Application Load Balancer
  - Each Auto Scaling Group launches instances in its Target Group
  - Every instance launched is bootstrapped to persistently mount the efs then installing various dspace accounts and tomcats upon booting. This is accomplished by the use of an external cloud-init file as explained below.
  - The Application Load Balancer uses the different listener rules specified to send traffic to instances in a particular target group

**b. DSpace Deployment (1st Account)**

Userdata used for  bootstrapping to launch and deploy dspace account utilized as shown below:

**#include** `https://raw.githubusercontent.com/dspaceproject/serverless/master/cloud-init.yaml`

The cloud-init does the following:

1. Installs the following dependency packages: **wget, nfs-common, jq, git, ruby, puppet, python-pip, awscli**
2. Clones the following repository which contained in the  Puppetfile: (`https://github.com/dspaceproject/serverless.git`)
3. Installs librarian-puppet and cloned puppet modules (via librarian-puppet)
4. Pulls manifests from a private bucket (puppet-serverless) in S3 (samples provided above)
5. Creates a cron job (gitpull) in /etc/cron.d/ periodically pulling updates from the repository locations
6. Mounts EFS
7. Runs puppet apply for the 1st customer account (apache, dspace and tomcat):

c) Additional Customer deployment

  **Add Customer Apache configuration**

`**root@puppet# puppet apply $PUPPET_DIR/manifests/apache.pp -v**`<br>
`Info: Loading facts`<br>
`Info: Loading facts`<br>
`Info: Loading facts`<br>
`Info: Loading facts`<br>
`Info: Loading facts`<br>
`Warning: Config file /etc/puppet/hiera.yaml not found, using Hiera defaults`<br>
`Notice: Compiled catalog for dspace.dddke.net in environment production in 1.11 seconds`<br>
`Info: Applying configuration version '1516017755'`<br>
`Notice: /Stage[main]/Apache/Package[httpd]/ensure: ensure changed 'purged' to 'present'`<br>
`Info: /Package[httpd]: Scheduling refresh of Class[Apache::Service]`<br>
`Notice: /Stage[main]/Apache/Exec[mkdir /etc/apache2/conf.d]/returns: executed successfully`<br>
`Notice: /Stage[main]/Apache/File[/etc/apache2/sites-enabled/000-default.conf]/ensure: removed`<br>
`Notice: /Stage[main]/Apache::Mod::Mime/Apache::Mod[mime]/File[mime.load symlink]/target: target changed '../mods-available/mime.load' to '/etc/apache2/mods-available/mime.load'`

**Deploy specific customer**

`**root@puppet:/etc/puppet# puppet apply <customer>.pp -v**`<br>
`Info: Loading facts`<br>
`Info: Loading facts`<br>
`Info: Loading facts`<br>
`Info: Loading facts`<br>
`Info: Loading facts`<br>
`Notice: /Stage[main]/Main/Dspace::Install[/mnt/efs/dspace]/Exec[Install DSpace to /mnt/efs/dspace]/returns:      [echo]`<br>
`Notice: /Stage[main]/Main/Dspace::Install[/mnt/efs/dspace]/Exec[Install DSpace to /mnt/efs/dspace]/returns: `
`Notice: /Stage[main]/Main/Dspace::Install[/mnt/efs/dspace]/Exec[Install DSpace to /mnt/efs/dspace]/returns: BUILD SUCCESSFUL`<br>
`Notice: /Stage[main]/Main/Dspace::Install[/mnt/efs/dspace]/Exec[Install DSpace to /mnt/efs/dspace]/returns: Total time: 6 seconds`<br>
`Notice: /Stage[main]/Main/Dspace::Install[/mnt/efs/dspace]/Exec[Install DSpace to /mnt/efs/dspace]: Triggered 'refresh' from 1 events`<br>
`Notice: /Stage[main]/Main/Dspace::Install[/mnt/efs/dspace]/Exec[Create DSpace Administrator]/returns: Administrator account created`<br>
`Notice: /Stage[main]/Main/Dspace::Install[/mnt/efs/dspace]/Exec[Create DSpace Administrator]/returns: executed successfully`<br>
`Notice: Finished catalog run in 418.20 seconds`<br>
`root@puppet:/etc/puppet# ls /mnt/efs/`<br>
`dspace`<br>
`root@puppet:/etc/puppet# ls /mnt/efs/dspace/`<br>
`assetstore  bin  config  etc  exports  handle-server  lib  log  reports  search  solr  triplestore  upload  var  webapps`<br>
`root@puppet:/etc/puppet# `

**Install the Tomcat**

`**root@puppet:/etc/puppet# puppet apply tomcat.pp -v**`<br>
`Info: Loading facts`<br>
`Info: Loading facts`<br>
`Info: Loading facts`<br>
`Info: Loading facts`<br>
`Info: Loading facts`<br>
`Warning: Config file /etc/puppet/hiera.yaml not found, using Hiera defaults`<br>
`Notice: Compiled catalog for puppet.dddke.net in environment production in 0.59 seconds`<br>
`Info: Applying configuration version '1516020201'`<br>
`Notice: /Stage[main]/Java/Exec[java]/returns: executed successfully`<br>
`Notice: /Stage[main]/Main/Tomcat::Instance[tomcat]/Tomcat::Install[tomcat]/Tomcat::Install::Source[tomcat]/Group[tomcat]/ensure: created`<br>
`Notice: /Stage[main]/Main/Tomcat::Instance[tomcat]/Tomcat::Install[tomcat]/Tomcat::Install::Source[tomcat]/User[tomcat]/ensure: created`<br>
`Notice: /Stage[main]/Main/Tomcat::Instance[tomcat]/File[/opt]/owner: owner changed 'root' to 'tomcat'`<br>
`Notice: /Stage[main]/Main/Tomcat::Instance[tomcat]/File[/opt]/group: group changed 'root' to 'tomcat'`<br>
`Notice: /Stage[main]/Main/Tomcat::Instance[tomcat]/Tomcat::Install[tomcat]/Tomcat::Install::Source[tomcat]/File[/opt/tomcat]/ensure: created`

**d) Improvements**

**Issues Noted**
1. Rewriting the code to make it leaner by combing DSpace, Tomcat and Apache manifests 
2. Reusing code: We are working on adopting and using  hiera
3. Provisioning of a DSpace account takes considerable  time (8-10minutes) hopefully  adopting 1 & 2 above will improve