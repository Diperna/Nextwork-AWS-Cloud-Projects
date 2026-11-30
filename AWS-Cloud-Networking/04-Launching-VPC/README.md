<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Launching VPC Resources

**Project Link:** [View Project](https://nextwork.ai/projects/8f49d756-9e51-58c0-856a-e71e54f064ab)

**Author:** Stuart

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

In this project, I will demonstrate how to launch EC2 instances in both public and private subnets and use the Amazon VPC wizard to quickly create and configure VPCs. I am completing this project to gain hands-on experience with EC2 instances and better understand how they operate within different network environments in AWS.

### ✍️ What are we doing in this step?

In this step, I will create a VPC, subnets, an internet gateway, a route table, a security group, network ACLs, and private resources. This setup will provide a secure network environment for launching and running EC2 instances in both public and private subnets.

### ✍️ What are we doing in this step?

In this step, I will launch an EC2 instance within my public subnet, configure its network settings, and establish a way to access it. This will allow the instance to communicate with the public internet while following the security rules configured within my VPC.


## Setting Up Direct VM Access

Directly accessing an EC2 instance means connecting to the virtual machine using a method such as SSH. This allows me to run commands, install software, configure settings, and manage the instance remotely.

### SSH is a key method for directly accessing a VM

SSH traffic means secure shell it is an encrypted network communication that allows users to securely connect to and manage remote servers, such as AWS EC2 instances. SSH typically uses TCP port 22 and allows users to execute commands, configure settings, and transfer files securely.

### To enable direct access, I set up key pairs

Key pairs are used to securely connect to an AWS EC2 instance. They consist of two cryptographic keys: a public key, which AWS stores on the EC2 instance, and a private key, which the user keeps secure. The private key is used to authenticate when connecting to the instance through SSH without needing a password.

A private key's file format means the type of file used to store the private key. My private key's file format was .pem

## Launching a public server

I had to change my EC2 instance's networking settings by selecting my custom VPC, public subnet, and security group.

### ✍️ What are we doing in this step?

In this step, I will launch an EC2 instance within my private subnet to serve as a backend server. I will configure its security settings to prevent direct access from the public internet while allowing communication with the public EC2 instance within my VPC.

![Launching a public server](https://nextwork.ai/stuart/uploads/8f49d756-9e51-58c0-856a-e71e54f064ab_88727bef)

## Launching a private server

My private server has its own dedicated security group because we do not want the same rules as the security group for public as we want different levels of access.

My private server's security group's source is my public ec2 instances security group which means instances associated with that security group can connect to my private server.

### ✍️ What are we doing in this step?

In this step, I will launch an entire VPC setup in a new way to save time.

![Launching a private server](https://nextwork.ai/stuart/uploads/8f49d756-9e51-58c0-856a-e71e54f064ab_4a9e8014)

## Speeding up VPC creation

I used an alternative way to set up an Amazon VPC! This time, I used VPC and more, which let me set up routing tables, subnets, an IGW, and more with ease.

A VPC resource map is a map that shows your VPC flow from subnets to route tables to the IGW.

My new VPC has a CIDR block of 10.0.0.0/16. It is possible for my new VPC to have the same IPv4 CIDR block as my existing VPC because they are isolated portions of the cloud but they wont be able to communicated with each other.

![Speeding up VPC creation](https://nextwork.ai/stuart/uploads/8f49d756-9e51-58c0-856a-e71e54f064ab_1cbb1b88)

## Speeding up VPC creation

### Tips for using the VPC resource map

When determining the number of public subnets in my VPC, I only had two options: 0-2 This was because having 1 is unreliable.

The setup page also offered the option to create NAT gateways, which allow resources within private subnets to access the internet without allowing unsolicited inbound connections from the public internet.

![Speeding up VPC creation](https://nextwork.ai/stuart/uploads/8f49d756-9e51-58c0-856a-e71e54f064ab_8ee57662)
