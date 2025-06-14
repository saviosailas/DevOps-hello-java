### Goal: 

Create Jenkins pipeline to build sample UI code (e.g. Nodejs, static website or angular etc) and copy the built website pages to EC2 instance used as webserver, website should be accessible from internet through http

Create below Infrastructure

• 2 EC2 instances with Linux OS using appropriate AMI

• Create security group to allow SSH access between 2 and also allow http access for any user

• Install Jenkins on one EC2 instance

• Enable appropriate plugins to build UI

• Copy built website to other EC2 instance at right place like (/var/www/html)

> [!note]
> Note: Save all the screenshots with time date and share the folder or get evaluated with SME directly.