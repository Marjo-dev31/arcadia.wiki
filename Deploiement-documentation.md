This document explain the script to deploy our application.
There are several stages and they have to be done in order

# Step 1: MySQL database
I use Amazon Web Services and create a RDS (Relational Databases Services).
I copy the end-point to connect to database on MySQL Workbench and define environment variable DB_HOST in API.
In API copy the script in dbinit/init.sql and go to MySQL Workbench and paste the script after connection.

Backup is done every 24 hours.

See official documentation to know how to create a RDS: https://docs.aws.amazon.com/rds/

# Step 2: MongoDb database
I use Atlas MongoDb and create a cluster. In my cluster I create database, collections and documents.
I copy the end-point to define environment variable MONGODB_URI

Backup is done every 7 days.

See official documentation to create a cluster: https://www.mongodb.com/docs/atlas/

# Step 3: Api Express.JS
I use Amazon Web Services and create an EC2 (Elastic Compute Cloud) service.
I create an instance, a key pair and a security group.
I connect to the instance by SSH protocol and the key pair.
Now I install and update node.js and git; clone the repository Github.
In backend file, install pm2 and caddy. I create a CaddyFile with EC2 public IP + nip.io to define a proxi sever and a secure connection with HTTPS.
Next start the server with command 'pm2 start src/index.js' and close the terminal.
I copy the https end-point+nip.io to define the product URL in Angular project. 

See official documentation to create an instance: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html

# Step 4: Angular project
I use Amazon Web Service and S3 (Simple Storage Service) bucket. 
Before to create a bucket, you need to build your Angular application.
Then I create a bucket and upload dist folder. I enable static web site hosting and add a bucket policy.

Now I create a Cloud Front connected with the S3 bucket to make secure connection with HTTPS protocol.

See official documentation to create a S3 bucket: https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html  

# Deployment architecture

![image](https://github.com/user-attachments/assets/8c3598ae-7bb8-4d11-8609-cd4560b31dc5)

# Maintenance
For now, I need to manually deploy the application when I push new code on main branch.

# Evolution
 - Create CI/CD pipeline
 - Upgrade Angular project to Angular 18
 - Optimize queries to optimize performance

