<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Testing VPC Connectivity

**Project Link:** [View Project](https://nextwork.ai/projects/da091986-ef01-5973-a070-b15e174f59d8)

**Author:** Stuart

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

In this project, I will demonstrate Connecting to your Public Server from the AWS Management Console, testing connectivity between your EC2 instances, and testing VPC connectivity with the internet. I'm doing this project to learn more about testing and confirming if our VPC and EC2 insances are able to communicate.

### ✍️ What are we doing in this step?

In this step, I will set up a VPC, subnet, internet gateway, route table, security group, network ACLs, set up a private subnet, a route table, and network ACLs, and launch EC2 instances and set up your private security group because we need a proper network that connects before we can test anything.

### ✍️ What are we doing in this step?

In this step, I will set up a connection to my Public Server to troubleshoot a connection issue.

## Connecting to an EC2 Instance

Connectivity refers to how resources within a network communicate with each other and external networks, such as the internet. In AWS, this communication is controlled through route tables, gateways, security groups, and network ACLs.

My first connectivity test was whether I could connect to the public server using EC2 Instance Connect.

![Connecting to an EC2 Instance](https://nextwork.ai/stuart/uploads/da091986-ef01-5973-a070-b15e174f59d8_88727bef)

## EC2 Instance Connect

I connected to my EC2 instance using EC2 Instance Connect, which is an AWS console option to easily ssh into your instance with the console creating temporary ssh keys for you so you can connect. The keys are also deleted 60 seconds after you are done.

My first attempt at getting direct access to my public server resulted in an error, because my security group did not allow ssh because of implicit deny.

I fixed this error by adding a rule to allow ssh for anywhere ipv-4.

### ✍️ What are we doing in this step?

In this step, I will have my public server communicate with my private server to troubleshoot another connection issue.

![EC2 Instance Connect](https://nextwork.ai/stuart/uploads/da091986-ef01-5973-a070-b15e174f59d8_1cbb1b88)

## Connectivity Between Servers

Ping is an ICMP request from one device to another device to test connectivity. I used ping to test the connectivity between my public and private EC2 instance servers.

The ping command I ran was ping -c 10.0.0.90

The first ping returned nothing but 100% packet loss. This meant the pings were not successfully sending or receiving.

![Connectivity Between Servers](https://nextwork.ai/stuart/uploads/da091986-ef01-5973-a070-b15e174f59d8_defghijk)

## Troubleshooting Connectivity

I troubleshot this by analyzing my security groups and NACLS and fixing them to allow ICMP from only my public security group and subnet.

### ✍️ What are we doing in this step?

In this step, I will get my Public Server to talk to the internet and troubleshoot an error response because we want the public EC2 instance to be able to communicate with the internet.

![Troubleshooting Connectivity](https://nextwork.ai/stuart/uploads/da091986-ef01-5973-a070-b15e174f59d8_4a9e8014)

## Connectivity to the Internet

The curl command is used to transfer data to or from a server. It can also be used to test connectivity between network resources by sending a request to a server and checking whether it responds.

I used curl to test the connectivity between my public EC2 instance and the internet.

### Ping vs Curl

Ping and curl are different: ping tests connectivity between PCs, whereas curl can test connectivity to servers and retrieve or send data to/from a server.

## Connectivity to the Internet

I ran the curl command curl learn.nextwork.org, which returned a 301 Moved Permanently response.

![Connectivity to the Internet](https://nextwork.ai/stuart/uploads/da091986-ef01-5973-a070-b15e174f59d8_8ee57662)
