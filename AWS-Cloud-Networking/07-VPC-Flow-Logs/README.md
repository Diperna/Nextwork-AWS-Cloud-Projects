<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# VPC Monitoring with Flow Logs

**Project Link:** [View Project](https://nextwork.ai/projects/6954a600-a89e-56b0-886b-7054da118a3b)

**Author:** Stuart

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

In this project, I will demonstrate how to monitor network traffic in AWS by setting up two VPCs, testing their peering connection, configuring VPC Flow Logs, and analyzing network traffic using Amazon CloudWatch Logs Insights. I am completing this project to learn how to effectively monitor, analyze, and troubleshoot network traffic in a cloud environment.


## In the first part of my project...

### Step 1 - Set up VPCs

In this step, I will create two vpc to build out our network.

### Step 2 - Launch EC2 instances

In this step, I will launch an EC2 instance in each VPC because I want to test the peer connection.

### Step 3 - Set up Logs

In this step, I will configure VPC Flow Logs to capture inbound and outbound network traffic and set up a CloudWatch log group to store the records. This will allow me to monitor network activity, analyze traffic patterns, and troubleshoot connectivity issues within my VPCs.

### Step 4 - Set IAM permissions for Logs

In this step, I will configure an IAM policy and role to grant VPC Flow Logs permission to write and send logs to CloudWatch. I will then finish setting up my subnet's flow logs so I can begin collecting and storing network traffic data.

## Multi-VPC Architecture

I started my project by launching two VPC's. I also created 1 public subnet for each vpc.

The CIDR blocks for VPCs 1 and 2 are 10.1.0.0/16 and 10.2.0.0/16. They have to be unique because if they are the same they will not be able to communicate.

### I also launched EC2 instances in each subnet

My EC2 instances' security groups allow SSH traffic for remote access and all ICMP IPv4 traffic from any IP address (0.0.0.0/0). This allows me to connect to my instances and perform ping tests to verify network connectivity between the two VPCs.

![Multi-VPC Architecture](https://nextwork.ai/stuart/uploads/6954a600-a89e-56b0-886b-7054da118a3b_e7fa8775)

## Logs

Logs are records of events, actions, errors, and activity within a system or network. They are useful for monitoring activity, troubleshooting issues, and identifying security threats.

Log groups are collections of related log streams in Amazon CloudWatch. They help organize, store, and manage logs in a central location, making them easier to monitor and analyze.

![Logs](https://nextwork.ai/stuart/uploads/6954a600-a89e-56b0-886b-7054da118a3b_e8398869)

### ✍️ What is a flow log?

Flow logs capture traffic to and from the network, noting who's visiting your VPC and the specific network interface it's going to.

## IAM Policy and Roles

I created an IAM policy because VPC Flow Logs require specific permissions to write and publish logs to CloudWatch. This policy defines the permissions needed to collect and store network traffic data.

I created an IAM role to allow VPC Flow Logs to use the permissions defined in my IAM policy. This gives VPC Flow Logs the necessary access to write and publish logs to CloudWatch.

A custom trust policy defines which users, services, or accounts are allowed to assume an IAM role. In this project, it allows the VPC Flow Logs service to assume my IAM role.

![IAM Policy and Roles](https://nextwork.ai/stuart/uploads/6954a600-a89e-56b0-886b-7054da118a3b_4334d777)

## In the second part of my project...

### Step 5 - Ping testing and troubleshooting

In this step, I will Get Instance 1 to send test messages to Instance 2 to test successful connection.

### Step 6 - Set up a peering connection

In this step, I will create a VPC peering connection and configure both VPCs' route tables to allow the EC2 instances to communicate with each other using their private IP addresses without routing traffic through the public internet.

### Step 7 - Analyze flow logs

In this step, I will review the flow logs recorded aboout VPC 1's public subnet and analyse the flow logs to get some insight.

## Connectivity troubleshooting

My ping responded successfully because I set up the routing tables correctly.

![Connectivity troubleshooting](https://nextwork.ai/stuart/uploads/6954a600-a89e-56b0-886b-7054da118a3b_99d4ba42)

I could receive ping replies if I ran the ping test using the other instance's public IP address, which means VPC1 instance can communicate with VPC2 instance,

## Connectivity troubleshooting

Looking at VPC 1's route table, I identified that the ping test with Instance 2's private address failed because...t

### To solve this, I set up a peering connection between my VPCs

I updated both VPCs' route tables to direct traffic through the VPC peering connection. This allows EC2 instances in separate VPCs to communicate with each other using their private IP addresses.

![Connectivity troubleshooting](https://nextwork.ai/stuart/uploads/6954a600-a89e-56b0-886b-7054da118a3b_7316a13d)

## Connectivity troubleshooting

I received successful ping replies from Instance 2's private IP address. This confirms that my VPC peering connection is working correctly and that both EC2 instances can communicate with each other across separate VPCs.

![Connectivity troubleshooting](https://nextwork.ai/stuart/uploads/6954a600-a89e-56b0-886b-7054da118a3b_4ec7821f)

## Analyzing flow logs

A VPC Flow Log contains information such as source and destination IP addresses, source and destination ports, the network protocol used, the number of packets and bytes transferred, timestamps, and whether the traffic was accepted or rejected.

The flow log I captured provides information about the source and destination IP addresses, port numbers, network protocol, and the amount of data transferred. It also shows whether the network traffic was accepted or rejected, helping me understand and monitor network activity within my VPC.

![Analyzing flow logs](https://nextwork.ai/stuart/uploads/6954a600-a89e-56b0-886b-7054da118a3b_d116818e)

## Logs Insights

CloudWatch Logs Insights is a feature that allows me to search, filter, and analyze log data using queries. It helps me identify traffic patterns, troubleshoot network issues, and better understand network activity within my VPCs.

I ran the query  stats sum(bytes) as bytesTransferred by srcAddr, dstAddr\
| sort bytesTransferred desc\
| limit 10

This query analyzes the top 10 byte transfers by source and desination ip.

![Logs Insights](https://nextwork.ai/stuart/uploads/6954a600-a89e-56b0-886b-7054da118a3b_3e1e79a1)
