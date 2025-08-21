# Building a 3-tier web application architecture with AWS
![](images/title.PNG)

## Intro

When developing a cloud-based application, the architecture and environment supporting it are just as important as the application itself. Choosing the right architecture involves weighing several key factors:

1. **Scalability:** How quickly and efficiently can the app scale up or down? How much do you value reducing the need for constant monitoring and resource management?
2. **Availability:** How consistently accessible is the app? Can it withstand long periods without failure, and if one component fails, how well is the rest of the system protected?
3. **Security:** How secure is the application overall? How are permissions and access handled across different components? If one area is compromised, what level of risk does it pose to the rest of the system?

## Enter the AWS 3-Tier Architecture

### Why 3-Tier?

The 3-tier architecture is designed to tackle the challenges of scalability, availability, and security mentioned earlier. By distributing the application across multiple Availability Zones and splitting it into three independent layers, it ensures better performance and resilience.

If one Availability Zone goes down, the application can automatically shift resources to another, keeping the system running smoothly.

Each tier is isolated with its own security group, only permitting the specific inbound and outbound traffic required for its role.

### The Three Tiers

1. **Web/Presentation Tier:** Handles the user-facing side of the application, including web servers and the frontend interface.
2. **Application Tier:** Contains the backend logic and source code responsible for processing data and executing core functions.
3. **Data Tier:** Manages and stores application data, typically housing the databases.
   
## The Scenario

So what does this look like in practice? Imagine you’re a DevOps Engineer at 'Parse', a fast-growing tech startup. The Product team has requested a new web application, and it’s your responsibility to design and implement the architecture that will support it.

Let’s dive in!

### Prerequisites

Before you begin, make sure you have the following:

* An AWS account with IAM user access
* Basic familiarity with the AWS Management Console
* Understanding of VPC networking, EC2 instances, Auto Scaling Groups, and Security Groups
* Working knowledge of Linux commands, scripting, and SSH
* Access to a command-line tool
  
## The Underlying Network Architecture

Just like building a house, a strong foundation is essential. To support our 3-tier application, we’ll first create a base network environment that everything else will run on.

This base network will include:

* 1 VPC (Virtual Private Cloud)
* 2 Public Subnets across two Availability Zones (Web Tier)
* 2 Private Subnets across two Availability Zones (Application Tier)
* 2 Private Subnets across two Availability Zones (Database Tier)
* 1 Public Route Table to connect the public subnets to an Internet Gateway
* 1 Private Route Table to connect the Application Tier subnets to a NAT Gateway
 
  ![](images/tittle%202.PNG)

## Building the VPC

At first, this might seem daunting, but by breaking it down step by step, the process becomes much clearer.

Fortunately, AWS makes this easier by allowing us to create most of the resources in a single step through the VPC Management Console (with only a bit of cleanup needed afterward).

* Open the VPC Console.
* Choose “VPC and more”.
* Name the project `Parse-webApp.`
* Set the CIDR block to 10.0.0.0/16.

To make the Parse application highly available, we’ll spread resources across multiple Availability Zones (AZs). Specifically, we’ll use:

* 2 Availability Zones: **us-east-1a** and **us-east-1b**
* 2 Public Subnets (for the Web Tier)
* 4 Private Subnets (for the Application and Database Tiers)
* A NAT Gateway will be added later when we build out the Application Tier.
![](images/1.PNG) ![](images/2.PNG) ![](images/3.PNG)

*AWS provides a helpful diagram to visualize the assets about to be created.*
![](images/4.PNG)

### Enable auto-assign IPv4

Once all the assets have been created, we need to make sure we ‘Enable auto-assign public IPv4 address’ for BOTH public subnets so we can access its resources via the Internet.
![](images/5.PNG)

### Set main route table

When a VPC is created, it comes with a default route table as its ‘main table.’ However, we want our public-rtb to serve as the main table, so select the public-rtb from the ‘Route tables’ dashboard and set it as the main table under the ‘Actions’ dropdown menu.
![](images/6.PNG)

### Create a NAT Gateway

A NAT Gateway allows instances in private subnets to access resources outside the VPC, such as the Internet, for tasks like downloading patches or installing updates.

Best practice is to deploy two NAT Gateways (one in each AZ) for high availability. For this setup, we’ll start with just one.

**Steps:**

* In the AWS Console, go to NAT Gateways.
* Click Create NAT Gateway and name it `public-NAT-1.`
* Select one of the public subnets.
* Allocate an Elastic IP.
* Create the gateway.
![](images/7.PNG)

### Configure private route tables

By default, AWS creates a separate route table for each private subnet (in our case, 4). However, we only need one private route table to manage all subnets in the Application Tier.

To simplify management, we’ll consolidate and apply clear naming conventions:

In the Route Tables section, pick any one of the existing private route tables.

Rename it to something like  
 `parse-webApp-rtb-private1.`

Associate this route table with all four private subnets:  
`parse-webApp-subnet-private1`  
`parse-webApp-subnet-private2`  
`parse-webApp-subnet-private3`  
`parse-webApp-subnet-private4`

This way, all private subnets share the same routing rules, and naming stays consistent.
![](images/8.PNG)

### Add a Route to the NAT Gateway

Now that we have a single private route table, we need to update it so that instances in the private subnets can reach the Internet through the NAT Gateway.

* Open the `parse-webApp-rtb-private1` route table.
* Go to the Routes tab and click Edit routes.
* Add a new route:
* Destination: 0.0.0.0/0
* Target: Select the NAT Gateway   
  `(public-NAT-1).`

* Save the changes.
![](images/9.PNG)

*At this point, private subnets can securely access the Internet without being directly exposed.*

### Clean Up Extra Route Tables

The extra private route tables created by default are unnecessary, so let’s remove them for clarity.

In the Route Tables section, delete the unused private route tables.

**Verify the setup:**

You should have a total of two route tables:
* 1 Public Route Table (associated with the 2 public subnets)
* 1 Private Route Table (associated with the 4 private subnets)
* 
![](images/10.PNG)
*This keeps the network simple, organized, and easier to manage.*

### Foundation Complete

Phew, that wasn’t so bad! With the base network architecture in place, we’re ready to move on. The next step is deploying resources (like EC2 instances) into each tier and configuring them so they can communicate seamlessly with one another.

# Tier 1: Web Tier (Frontend)

The Web Tier (also called the Presentation Tier) is where the application is delivered for users to interact with. In the Parse architecture, this is where we’ll launch the web servers that host the frontend of the application.

**What We’ll Build**

* Launch Template – Defines the EC2 instance configuration for our web servers.
* Auto Scaling Group (ASG) – Dynamically provisions and manages EC2 instances based on demand.
* Application Load Balancer (ALB) – Routes incoming traffic to healthy targets across multiple instances
![](images/tittle%203.PNG)

## Create a Web Server Launch Template

Now that we’ve set up the foundation, let’s create a Launch Template that our Auto Scaling Group (ASG) will use to dynamically spin up EC2 instances in the public subnets.

In the EC2 Console, go to Launch Templates under the Instances menu.

* Click Create Launch Template and name it `parse-webServer.`

* Configure the template with the following:
  * AMI: Amazon Linux 2
  * Instance Type: t3.micro (1 GB – Free Tier eligible)
  * Key Pair: Select a new or existing key pair

* Security Group: Create a new one with inbound rules for:  
`SSH (22)`  
`HTTP (80)`  
`HTTPS (443)`

**Ensure the template is associated with the correct Parse VPC.**

* Leave the subnets unspecified, since the ASG will handle placement across AZs.
![](images/11.PNG) ![](images/12.PNG)

*Under `‘Advanced details > User data,’` we need to paste in our script that installs an Apache web server and a basic HTML web page.You can view the specific script [here](/script/Apache-install.sh)*

## Create an Auto Scaling Group (ASG)

To maximize availability and remove single points of failure, we’ll set up an Auto Scaling Group (ASG). This group will automatically provision and manage EC2 instances across multiple Availability Zones within our public subnets.

* In the EC2 Console, go to Auto Scaling Groups.
* Click Create Auto Scaling Group.
* Choose the `parse-webServer-template` launch template created in the previous step.
* Select the parse VPC.
* Pick the two public subnets `us-east-1a` and `us-east-1b.`

*Leave scaling policies for now (we’ll refine them later if needed).*
![](images/13.PNG)

##  Application Load Balancer (ALB)

To handle incoming traffic, we’ll set up an Application Load Balancer (ALB) that will distribute HTTP/S requests across our EC2 instances.

In the EC2 Console, go to Load Balancers and select Create Load Balancer → Application Load Balancer.

We’ll need an ALB to distribute incoming HTTP traffic to the proper targets (our EC2s). The ALB will be named, parse-webServer-alb.’ We want this ALB to be ‘Internet-facing,’ so it can listen for HTTP/S requests.
![](images/14.PNG)

*Note: Creating an ALB From the ASG interface automatically attaches the default security group to our ALB. We need the parse-webServer-sg, so after the ASG is complete, we need to go back to the load balancer and make sure the proper security group is attached.*

The ALB needs to ‘listen’ over HTTP on port 80 and a target group that routes to our EC2 instances.
![](images/15.PNG)

We’ll also add a dynamic scaling policy that tells the ASG when to scale up or down EC2 instances. For this build, we’ll monitor the CPU usage and create more instances when the usage is above 50% (feel free to use whatever metric is appropriate for your application).
![](images/16.PNG)

### Group size
We want to set a minimum and maximum number of instances the ASG can provision:

Desired capacity: 2
Minimum capacity: 2
Maximum capacity: 5
Review the ASG settings and create the group!
![](images/17.PNG)

Once the ASG is fully initialized, we can go to our EC2 dashboard and see that two EC2 instances have been deployed.

*To see if our ALB is properly routing traffic, let’s go to its public DNS. We should be able to access the website we implemented when creating our EC2 launch template.*
![](images/18.PNG) ![](images/19.PNG)

## SSH
Let's confirm that we can SSH into our EC2 server
![](images/20.PNG)

## Success!

We’ve successfully built the Web Tier architecture for the Parse application!   
This tier, also known as the Presentation Layer, is where users directly interact with the app through the frontend. With the launch template, Auto Scaling Group, and Application Load Balancer in place, our web servers are now resilient, scalable, and ready to serve traffic.

# Tier 2: Application tier (Backend)
The Application Tier is essentially where the heart of our Parse app lives. This is where the source code and core operations send/retrieve data to/from the Web and Database tiers.

The structure is very similar to the Web Tier but with some minor additions and considerations.

**What we will build:**

* A launch template to define the type of EC2 instances.
* An Auto Scaling Group (ASG) to dynamically provision EC2 instances.
* An Application Load Balancer (ALB) to route traffic from the Web tier.
* A Bastion host to securely connect to our application servers.
  
![](images/tittle%204.PNG)

Create an application server launch template
This template will define what kind of EC2 instances our backend services will use, so let’s create a new template called, parse-appServer-template.’  
We will use the same settings as the parse-webServer-template (Amazon 2 Linux, t3.micro-1GB, same key pair).  
Our security group settings are where things will differ. Remember, this is a private subnet, where all of our application source code will live. We need to take precautions so it cannot be accessible from the outside.  
We want to allow `ICMP–IPv4` from the parse-webServer-sg, which allows us to ping the application server from our web server.
![](images/21.PNG) ![](images/22.PNG)

The application servers will eventually need to access the database, so we need to make sure the mySQL package is installed on each instance.

In the ‘User data’ field under ‘Advanced details,’ paste in this [script](./script/mysql-install.sh)  
*Review and create the template.*

### Create an Auto Scaling Group (ASG)
Similar to the Web Tier, we’ll create an ASG from the parse-appServer-template called,   `parse-appServer-asg`

Make sure to select the parse-vpc and the 2 private subnets (subnet-private1 and subnet-private2).
![](images/23.PNG)

### Application Load Balancer (ALB)
Now we’ll create another ALB that routes traffic from the Web Tier to the Application Tier. We’ll name it `parse-appServer-alb.`

This time, we want the ALB to be ‘Internal,’ since we’re routing traffic from our Web Tier, not the Internet.
![](images/24.PNG)

We’ll also create another target group that will target our appServer EC2 instances.

![](images/25.PNG)

*Now we can review our settings and create the group.*
![](images/26.PNG)

*Great! We should see two more EC2 instances running from our private subnets.*

### Confirm connectivity from the Web Tier

Our application servers are up and running. Let’s verify connectivity by pinging the application server from one of the web servers.    

**SSH into the web server EC2 and ping the private IP address of one of the app server EC2s.**
```
ssh -i "webServer_key.pem" ec2-user@Public_DNS
```

![](images/27.PNG)

`ping PRIVATE_IPV4_ADDRESS`

If successful, you should get a repeating response like this:
![](images/28.PNG)

*We’ve successfully pinged the app server and received a response!*

### Create a Bastion host

A bastion host is a dedicated server used to securely access a private network from a public network. We want to protect our Application Tier from potential outside access points, so we will create an EC2 instance in the Web Tier, outside of the ASG. This is the only server that will be used as a gateway to our app servers.

**In the EC2 console, launch a new instance called, ‘parse-bastionHost.’ We’ll use the same provisions as before (Amazon Linux2, t3.micro). Make sure the parse-vpc is selected, as well as one of the public subnets.**

**Create a new security group called, ‘parse-bastionHost-sg,’ and only allow SSH through My IP.**
![](images/info.PNG)

**Now we have to edit our inbound rules for the parse-appServer-sg to make sure we’re allowing SSH access ONLY from the bastion host server-sg.**

![](images/info%202.PNG)

### Test the connection

Let’s see if we can connect to our application server through our bastion host.

**IMPORTANT: To SSH into our app server, we need to ‘forward’ our key pair from our web server through an SSH Agent. You can watch this [video](https://www.youtube.com/watch?v=cHg6LWOzH98) for a better explanation and demo on how to do this.**

Once the key pair is added to the Agent, SSH into the bastion host.  
`ssh -A ec2-user@BASTIONHOST_PUBLIC_IP`

And then SSH into our app server (remember, we need the private IPv4 address).  
`ssh -A ec2-user@APPSERVER_PRIVATE_IP`

![](images/29.PNG)

### Success!

We’ve successfully built the Application Tier architecture for our parse application! Remember, this is the ‘Backend’ layer, where our source code lives and backend operations send/retrieve data to/from the Web Tier and Database Tier.

# Tier 3: Database tier (Data storage & retrieval)

Almost there! Now it's time to build the last tier of our parse application architecture: the Database. Every application needs a way to store important data, such as user login info, session data, transactions, application content, etc… Our application servers need to be able to read and write to databases to perform necessary tasks and deliver proper content/services to the Web Tier and users.

We are going to use a Relational Database Service (RDS) that uses MySQL.

**What we’ll build:**  
* A database security group that allows outbound and inbound mySQL requests to and from our app servers.
* A DB subnet group to ensure the database is created in the proper subnets.
* An RDS database with MySql.
![](images/tittle%205.PNG)

## Create a database security group
Our application servers need a way to access the database, so let’s first create a security group that allows inbound traffic from the application servers.

Create a new security group called, ‘parse-db-sg.’ Make sure the parse vpc is selected.
![](images/30.PNG)

Now, we need to add inbound AND outbound rules that allow MySQL requests to and from the application servers on port 3306.
![](images/31.PNG) ![](images/32.PNG)

We’ll need to do the same for the parse-appServer-sg.
![](images/33.PNG) ![](images/34.PNG)

## create a DB subnet group 

In the RDS console, under the ‘Subnet groups’ sidebar menu, create a new subnet group called, ‘parse-db-subnetGroup.’ Make sure the parse-vpc is selected.
![](images/35.PNG) ![](images/36.PNG)

### Remember from our diagram, we want the database located in -subnet-private3 and span multiple AZs and subnets, if necessary.

Select our two AZs (us-east-1 and us-east-2) and our private subnets (-subnet-private3 and -subnet-private4). 
![](images/37.PNG)

## Create an RDS database

Under the RDS console and the ‘Databases’ sidebar menu, create a new database with a MySQL engine.
![](images/38.PNG)

*For our purposes, we’ll stick to the ‘Free tier’ option.* 

![](images/39.PNG)

*If we were to use this database for production/dev environments, it’s best practice to enable Multi-AZ deployment for higher availability, but this does incur a cost. Multi-AZ deployments allow us to create a ‘Standby’ or ‘Failover’ database that serves as a back-up, should something happen to our main instance or AZ. It also allows us to create a ‘read-replica’ database, which, essentially, is a read-only version of our DB and allows for more efficient queries from the Application Tier*

We’ll call this database, ‘parse-webApp-db,’ and create a master username and password (we’ll use this to log into our DB from the command line, so keep this info handy).
![](images/40.PNG)

### For ‘Instance configuration,’ we’ll use a db.t2.micro and leave the defaults for ‘Storage.’

### For ‘Connectivity,’ we do not want to connect an EC2 instance but make sure the parse-vpc is selected.
![](images/41.PNG)

### Select the DB subnet group we created earlier. We also do not want to enable ‘Public access.’
![](images/42.PNG)

### Choose our parse-db-sg security group and select us-east-1a as the preferred AZ.
![](images/43.PNG)

### Under ‘Additional configuration,’ repeat the name of the database you created in the first step (without dashes).

*Leave the defaults for everything else and create the database (this may take a few minutes to fully provision).*
![](images/44.PNG)

## Connect to the Database

After the DB has been created, we’ll need the database endpoint to establish a connection from the app server.
![](images/45.PNG) ![](images/46.PNG)

If you haven't yet, SSH into the app server through our bastion host.

We should already have mySQL installed on the server, so we can run this command:  
`mysql -h YOUR_DB_ENDPOINT -P 3306 -u YOUR_DB_USERNAME -p`

*When prompted, enter the password you chose when creating the DB.*
![](images/47.PNG)

# Success!

Man, that was quite the journey! I know it wasn’t easy, but we took it step-by-step and pulled through. We’ve successfully created a highly available, 3-tier application architecture that’s ready for our Parse App!

*Remember to delete your resources (ASG, ALB, DB, NAT Gateway) and release all elastic IPs, so you don’t continue to get charged!*