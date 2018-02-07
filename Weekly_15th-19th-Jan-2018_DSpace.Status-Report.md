<p align="center">
<br>DSpace Deployment in AWS<br>
<br>Weekly Status Report<br>
<br>For week ending 19/01/2018<br>
<p/>

| Milestone      | Planned Dates           | Actual Date  | Comments |
| ------------- |:-------------:| -----:|      -------------            |
| Category 6
| Task 1: Components & features isolation PoCs and Pilot testing| 20-Nov-17 | 08-Dec-17 | In progress |
| Category 7
| Task 2: Asynchronous component interaction experimentation & tests |  20-Nov-17    |08-Dec-17    | Complete |
Category 8
| Task 3: Elasticity implementation to overall application architecture| 20-Nov-17      | 08-Dec-17  | Complete 
| Category 9
| Task 4: Experimentation on automated installation & upgrade for the application architecture on AWS | 27-Nov17 | 31-Dec-17 | in Progress
| Category 10
| Task 5: Testing , Integration & Recommendations | 15-Jan-18 | 19-Jan-18 | In Progress |

<b> Week’s Plan </b> 
<br> Category 6,7,8,9 <br>
<b> Category 6's Summary </b>
<br> Components & features isolation PoCs and Pilot testing.<br>
<b> Tasks </b>
<br>Task 1: Testing performance between EFS & EBS(SSD) on the dspace accounts  (continuation) <br>
<br>Task 2: Monitoring  (continuation) <br>
<b>Accomplishment</b>
<br>Ongoing tests to be done with configuration management<br>
<b>Category 7's Summary</b>
<br>Asynchronous component interaction experimentation & tests.<br> 
<br>Imported data to DSpace accounts.<br>
<b> Accomplishment</b>
<br>Complete<br>
<b>Category 8's Summary (Autoscaling Sets) </b>
<br>Elasticity implementation to overall application architecture.<br>
<b>Tasks</b> 
<br>Task 1: Auto Scaling Sets<br>
<b>Accomplishment</b>
<br>Complete<br>
<b>Category 9's Summary</b>
<br>Experimentation on automated installation & upgrade for the application architecture on AWS<br>
<b>Accomplishments</b>
<ul>
  <li><b>Puppet-labs Apache:</b>  Complete installation and setup  of Apache with Tomcat vhosts
</li>
  <li><b>Puppet-labs Tomcat:</b>  Complete installation and setup multiple Tomcat instances
</li>
  <li><b>Puppet DSpace</b>: Complete installation and setup of multiple DSpace accounts
</li>
<li><b>Integration of puppet apache,tomcat & dspace modules:</b> 1 Apache manifest, 1 Tomcat manifest, 1 DSpace manifests
</li>
<li><b>CloudFormation:</b> Complete template that creates 1 VPC, 3 subnets in 3 AZs, 1 Application Load Balancer, 3 Target Groups, 3 Launch Configurations (pulls the server initialisation script from github and S3), 3 Autoscaling Groups
</li>
<li><b>Cron jobs/scripts:</b>
      <ul>
<li>Check for any changes in our modules on github and pulls them using git pull 
</li>
<li>Sync manifests in our private bucket on s3</li>
</ul> 
</li>
</ul>

<b>Serverless Puppet Environment (In progress)</b>
<br>The environment includes the following:<br>
<ul>
<li> Setup repo for each Autoscaling Sets for handling various dspace accounts
</li>
<li>Takes account of provisioning during Autoscaling for each Autoscaling-set (each autoscaling set handles a maximum number of accounts apprx. 5)</li>
<li>SSL Termination is done on the Elastic Load Balancer
</li>
</ul>
<b>Observations/Findings Summary
Pending
</b>
<br>Conditional deployment of DSpace accounts on respective instance/different autoscaling sets<br>
<b>Accomplished</b>
<br>Automated database creation (site.pp creates a database on the fly then installs DSpace accounts listed on DSpaceDirect_Sites <br>
<b>Findings</b>
<br>Provisioning of a DSpace account using hiera now takes a shorter time (1 minute 30 seconds)<br>
<b>Category 10's Summary</b>
<br>Testing , Integration & Recommendations<br>
<b>Accomplishment</b>
<br> tests/integratOngoingion using puppet<br>
<b>Plans for next week</b>
<br>Continue with Category 10<br>


<p align="center">
<br> Testing Report <br>
<br> DSpace Automation & Deployment <br>
<br>For week ending 19/01/2018<br>
</p>

<b>1. Summary </b>
    <b>a) cloud-init script:</b>
<br>The cloud-init.yaml initialises the server, installs pre-requisite packages, and configures cron jobs to ensure that our environment is synchronised at all times. It also installs the 1st DSpace account.<br>

<b>b) Github Repositories: </b>
<br>Stores some packages/modules used as pre-requisites for dspace deployment:
<br>
<br><b>Serverless</b>-https://github.com/dspaceproject/serverless.git <br>
<br><b>Apache</b>-https://github.com/dspaceproject/apache.git<br>
<br><b>Tomcat</b>-https://github.com/dspaceproject/tomcat.git<br>
<br><b>Dspace</b>-https://github.com/dspaceproject/dspace.git<br>
<br></br>
<b>2. s3 Bucket</b>
<br>Stores manifests (which has  sensitive information such as passwords, rds endpoints etc) 
The following sample manifests can be accessed through the provided pre-signed urls (expires in 72 hours):
<br>
<b>apache.pp</b>-<a href="https://puppet-serverless.s3.amazonaws.com/manifests/apache.pp?AWSAccessKeyId=AKIAJO7I7ZRF7LON3JGQ&Expires=1516884510&Signature=m1lpsh97aZyf1VSirqW4PewKevY%3D">Apache Manifest With Virtual Hosts
</a>
<b>dspace.pp</b>- <a href="https://puppet-serverless.s3.amazonaws.com/manifests/dspace.pp?AWSAccessKeyId=AKIAJO7I7ZRF7LON3JGQ&Expires=1516884455&Signature=d9j0LxNMBa%2Fn1nFI17L5fCOuWeg%3D">DSpace Account 1
</a>
<b>tomcat.pp</b>-<a href="https://puppet-serverless.s3.amazonaws.com/manifests/tomcat.pp?AWSAccessKeyId=AKIAJO7I7ZRF7LON3JGQ&Expires=1516884408&Signature=LKKkY8Ezq8iZRTHOFLYaIQZ%2BTTE%3D"> Tomcat Instance 1
</a>
<b> d) CloudFormation Template: </b> 
<br>Stored in s3 and can be accessed through the provided pre-signed url 
(expires in 72 hours):<br>
<b>CloudFormation</b> -<br> <a href="https://puppet-serverless.s3.amazonaws.com/cloudformation_template/dspace_project_staging_template.json?AWSAccessKeyId=AKIAJO7I7ZRF7LON3JGQ&Expires=1516884254&Signature=XgRhwynQuAMYObBG4v5rtx53PgQ%3D"> Template
</a><br>
<b> e) Hiera Configuration Files: </b>
<br> in s3 and can be accesStoredsed through the provided pre-signed urls 
(expires in 72 hours):<br>
<br><b>hiera.yaml</b>- <a href="https://puppet-serverless.s3.amazonaws.com/hiera.yaml?AWSAccessKeyId=AKIAJO7I7ZRF7LON3JGQ&Expires=1516882281&Signature=HKtfkZJgZcjcpDrBfpCsM5rXqps%3D">Hiera</a><br>
<br><b>site.pp</b>-<a href="https://puppet-serverless.s3.amazonaws.com/manifests/site.pp?AWSAccessKeyId=AKIAJO7I7ZRF7LON3JGQ&Expires=1516882805&Signature=5Ozouuk15A5zcp5o3HdaOMHrwMw%3D">Dspace sites</a><br>
<br><b>dspace.dddke.net.yaml</b>- <a href="https://puppet-serverless.s3.amazonaws.com/hieradata/dspace.dddke.net.yaml?AWSAccessKeyId=AKIAJO7I7ZRF7LON3JGQ&Expires=1516882735&Signature=5O5JFVVjMQ%2Bhml6T599uXPTFzmw%3D">2 DSpace Accounts</a><br>
<br><b>common.yaml</b>-<a href="https://puppet-serverless.s3.amazonaws.com/hieradata/common.yaml?AWSAccessKeyId=AKIAJO7I7ZRF7LON3JGQ&Expires=1516882588&Signature=xuOC1Jv5sJo46kPQZEixUDTFRj8%3D">Classes
</a><br>





