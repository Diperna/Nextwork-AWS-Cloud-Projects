<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# VPC Traffic Flow and Security

**Project Link:** [View Project](https://nextwork.ai/projects/fe5ed473-5874-57e1-a58f-d9b3d652330c)

**Author:** Stuart

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

In this project, I will demonstrate how to create a route table, create a security group, create a Network ACL (Network Access Control List). I'm doing this project to learn how to make my VPC more secure.

### ✍️ What are we doing in this step?

In this step, I will create a VPC, subnets, and internet gateway because we need this to be able to have an isolated network that also communicated with the internet.

### ✍️ What are we doing in this step?

In this step, I will create route tables because we need it to direct traffic from our resources to the internet gateway.

### What is Amazon VPC?

Amazon VPC is a virtual private cloud that is your own isolated portion of the cloud and it is useful because you get a place to store your data and resources.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to create multiple regions and figure out how to connects to the internet with routing tables and block data from flowing into our vpc using acls and security groups. We also learned multi-region deployment.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was learning multi-region deployment and how to view them all at once.

### This project took me...

This project took me 45 minutes.

## Route tables

Route tables are a set of routes that direct traffic either though the local pathways or to the internet.

Routes tables are needed to make a subnet public because something needs to path the traffic to the internet gateway.

## Route destination and target

Routes are defined by their destination and target, which mean destination means the ip address the route wants to send traffic to and target means the path it will send the traffic.

The route in my route table that directed internet-bound traffic to my internet gateway had a destination of 0.0.0.0/0  and a target of igw-0ac009c9d41aae639

### ✍️ What are we doing in this step?

In this step, I will create a security group so users can access VPC resources.

![Route destination and target](https://nextwork.ai/stuart/uploads/fe5ed473-5874-57e1-a58f-d9b3d652330c_0a07b191)

## Security groups

Security groups are like a virtual, stateful firewall at the instance level in Amazon EC2 to control incoming (inbound) and outgoing (outbound) network traffic

### Inbound vs Outbound rules

Inbound rules are for traffic flowing into a resouce. I  configured an inbound rule that allows all http traffic in.

Outbound rules are for traffic flowing out of a resource. By default, my security group's outbound rule are all allowed.

### ✍️ What are we doing in this step?

In this step, I will create a network ACL because we need better security to control what is able to access our vpc resources.

![Security groups](https://nextwork.ai/stuart/uploads/fe5ed473-5874-57e1-a58f-d9b3d652330c_92b0b0b4)

## Network ACLs

Network ACLs are list of rules that guard subnets.

### Security groups vs. network ACLs

The difference between a security group and a network ACL is that network acls are for subnets where as security groups are for individual resources.

## Default vs Custom Network ACLs

### Similar to security groups, network ACLs use inbound and outbound rules

By default, a network ACL's inbound and outbound rules will allow all traffic.

In contrast, a custom ACL’s inbound and outbound rules are automatically set to deny all traffic.

![Default vs Custom Network ACLs](https://nextwork.ai/stuart/uploads/fe5ed473-5874-57e1-a58f-d9b3d652330c_4faeb056)

## Tracking VPC Resources

I created additional AWS VPC, internet gateway, and security group Instead of my usual region, I used us-west-1. Teams would use multiple regions to have failover and to make the resource faster for users closer to the region.

EC2 Global View is a tool where you can find vpc resource across all regions. I could even narrow down my search by using global search filter. Without EC2 Global View, you'd have to manually flip back and fourth between regions.

Now that I've learnt about EC2 Global View, I'd use it again to create multiple vpcs across multiple different regions for failover and redundancy and view and manage them from the EC2 global view.

![Tracking VPC Resources](https://nextwork.ai/stuart/uploads/fe5ed473-5874-57e1-a58f-d9b3d652330c_b03ea6162)

