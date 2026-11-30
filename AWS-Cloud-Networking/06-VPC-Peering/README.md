<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# VPC Peering

**Project Link:** [View Project](https://nextwork.ai/projects/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16)

**Author:** Stuart

---

![](https://nextwork.ai/stuart/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_88727bef)

## Introducing Today's Project!

### ✍️ What are we here to do today?

In this project, I will demonstrate how to set up multiple VPCs, establish a VPC peering connection, and verify communication through connectivity tests. I am completing this project to gain hands-on experience with VPC peering and understand how resources in separate VPCs can securely communicate with each other using private IP addresses.


## In the first part of my project...

### Step 1 - Set up my VPC

In this step, I will create two VPCs from scratch so we can demonstrate VPC peering.

### Step 2 - Create a Peering Connection

In this step, I will connect VPC-1 and VPC-2 so they can communicate.

### Step 3 - Update Route Tables

In this step, I will set up a way for traffic to come from VPC 1 and get to VPC 2 and vice versa because we need them to be able to communicate.

### Step 4 - Launch EC2 Instances

In this step, I will launch an EC2 instance in each VPC to test the peering connection and verify that both instances can communicate with each other using their private IP addresses.

## Multi-VPC Architecture

I started my project by launching two VPCs and I created one public subnet on each.

The CIDR blocks for VPCs 1 and 2 are unique. They have to be unique because if they are not unique, they won't be able to communicate with each other.

### I also launched 2 EC2 instances

I didn't set up key pairs for these EC2 instances as EC2 Instance Connect can create and manage keys for you.

![Multi-VPC Architecture](https://nextwork.ai/stuart/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_11111111)

## VPC Peering

A VPC peering connection is a private network connection between two VPCs that allows resources to communicate using their private IP addresses without sending traffic over the public internet.

VPCs use peering connections to communicate with each other over a private network connection, allowing resources to exchange data securely without routing traffic through the public internet.

The difference between a Requester and an Accepter in a peering connection is requester is the VPC that initiates a peering connection and accepter accepts the request.

![VPC Peering](https://nextwork.ai/stuart/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_1cbb1b88)

## Updating route tables

After accepting the peering connection, I need to update both VPCs' route tables to provide a path for network traffic. This allows resources in each VPC to communicate with each other through the peering connection using their private IP addresses.

My VPCs' new routes have a destination of 10.1.0.0/16 and 10.2.0.0/16 The routes' target was the peer connection for VPC-1 and VPC-2

![Updating route tables](https://nextwork.ai/stuart/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_4a9e8014)

## In the second part of my project...

### Step 5 - Use EC2 Instance Connect

In this step, I will use EC2 Instance Connect to troubleshoot a connection error.

### Step 6 - Connect to EC2 Instance 1

In this step, I will use EC2 Instance Connect to connect to Instance 1 because I have one more error to fix before it connects successfully.

### Step 7 - Test VPC Peering

In this step, I will send test messages from Instance 1 to Instance 2 and troubleshoot any connection errors. This will help me verify that both EC2 instances can successfully communicate with each other through the VPC peering connection.

## Troubleshooting Instance Connect

Next, I used EC2 Instance Connect to ssh into vpc-1 isntance.

I was stopped from using EC2 Instance Connect as the EC2 Instance did not have a public IP address.

![Troubleshooting Instance Connect](https://nextwork.ai/stuart/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_7685490c)

## Elastic IP addresses

To resolve this error, I set up Elastic IP addresses. Elastic IP addresses are static ip address you can associated to your instances.

Associating an Elastic IP address resolved the error because it gave my EC2 instance a public ip address.

![Elastic IP addresses](https://nextwork.ai/stuart/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_45663498)

## Troubleshooting ping issues

To test VPC peering, I ran the command ping VPC-2 instance IP address to see if I had a successful ping.

A successful ping test validates my VPC peering connection by confirming that EC2 instances in separate VPCs can send and receive ICMP packets using their private IP addresses.

I had to update my second EC2 instance's security group because it was not allowing ICMP requests. I added a new rule that allowed ICMP requests from the CIDR block 10.1.0.0/16.

![Troubleshooting ping issues](https://nextwork.ai/stuart/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_7a29d352)
