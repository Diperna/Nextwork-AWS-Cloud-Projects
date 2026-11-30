<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# VPC Endpoints

**Project Link:** [View Project](https://nextwork.ai/projects/749fab76-0a0b-5822-9b31-c7863050c9bd)

**Author:** Stuart

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

In this project, I will demonstrate how to use VPC endpoints to privately access an S3 bucket from my VPC and test the connection using S3 bucket policies. I am completing this project to learn how to securely connect my VPC to other AWS services without sending traffic over the public internet.


## In the first part of my project...

### Step 1 - Architecture set up

In this step, I will create a VPC from scratch, launch an EC2 instance, and set up an S3 bucket. These resources will allow me to test private connectivity between my EC2 instance and Amazon S3 using a VPC endpoint.

### Step 2 - Connect to EC2 instance

In this step, I will connect directly to the EC2 instance.

### Step 3 - Set up access keys

In this step, I will give my EC2 instance access to my AWS environment so it can communicate with outside resources.

### Step 4 - Interact with S3 bucket

In this step, I will head back to my EC2 instance and get my EC2 instance to access your S3 bucket so we can use resource privately.

## Architecture set up

I started my project by launching an EC2 instance.

I also set up an S3 bucket with files uploaded inside.

![Architecture set up](https://nextwork.ai/stuart/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_4334d777)

## Access keys

### Credentials

To set up my EC2 instance to interact with my AWS environment, I configured VPC, EC2, Access keys, and S3 Bucket.

Access keys are credentials that allow applications and servers to authenticate with AWS and interact with other AWS services and resources.

A secret access key is like a password that pairs with an access key ID to authenticate requests to AWS services.

### Best practice

Although I'm using access keys in this project, a best practice alternative is to use AWS CLI V2 and the aws login command to use your existing console credentials in the CLI or Use AWS CloudShell, a browser-based CLI, to run commands.

## Connecting to my S3 bucket

The command I ran was. aws s3 ls. This command is used to list s3 buckets in account.

The terminal responded with  nextwork-vpc-project-stuartdiperna. This indicated that the access keys I set up worked and allowed me to view my buckets.

![Connecting to my S3 bucket](https://nextwork.ai/stuart/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_4334d778)

## Connecting to my S3 bucket

I also tested the command aws s3 ls s3://nextwork-vpc-project-stuartdiperna, which returned the files stored in my bucket.

![Connecting to my S3 bucket](https://nextwork.ai/stuart/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_4334d779)

## Uploading objects to S3

To upload a new file to my bucket, I first ran the command sudo touch /tmp/nextwork.txt. This command creates a text file.

The second command I ran was aws s3 cp /tmp/nextwork.txt s3://nextwork-vpc-project-stuartdiperna.  This command will copy the file into my S3 bucket.

The third command I ran was aws s3 ls s3://nextwork-vpc-project-stuartdiperna which validated that my file got copied over to my s3 bucket.

![Uploading objects to S3](https://nextwork.ai/stuart/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_3e1e79a2)

## In the second part of my project...

### Step 5 - Set up a Gateway

In this step, I will create a VPC endpoint to allow my VPC to communicate directly with Amazon S3 over a private connection without using the public internet.

### Step 6 - Bucket policies

I am limiting access to my S3 bucket to only traffic from my endpoint.

### Step 7 - Update route tables

In this step, I will test my VPC endpoint setup and troubleshoot a connectivity issue.

![In the second part of my project...](https://nextwork.ai/stuart/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_67081648)

### Step 8 - Validate endpoint conection

In this step, I will test my VPC endpoint setup (again) and restrict my VPC's access to your AWS environment because we need to make sure my setup works and restrict my vpc access so it is concise.

## Setting up a Gateway

I set up an S3 Gateway endpoint, which allows resources within my VPC to communicate directly with Amazon S3 without using the public internet. It works by adding a route to the VPC's route table, providing a secure and private connection to S3 without requiring an Internet Gateway or NAT Gateway.

### What are endpoints?

An endpoint is an AWS service that allows private connections between your VPC and other AWS services without routing traffic over the public internet.

![Setting up a Gateway](https://nextwork.ai/stuart/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_09bcaa8a)

## Bucket policies

A bucket policy is a type of IAM policy used to set access permissions for an S3 bucket.

My bucket policy will deny all actions (s3:\*) on your S3 bucket and its objects to everyone (Principal: "\*"), unless the access is from the VPC endpoint with the ID defined in aws:sourceVpce.

![Bucket policies](https://nextwork.ai/stuart/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_7316a13d)

## Bucket policies

Right after saving my bucket policy, my S3 bucket page displayed access denied warnings. This indicates that my bucket policy is working as intended by restricting access to requests coming through my VPC endpoint.

I also had to update my route table because I needed a path from my instance to my endpoint to my aws services.

![Bucket policies](https://nextwork.ai/stuart/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_4ec7821f)

## Route table updates

To update my route table, I went to the endpoint, hit manage route tables and created a route to my endpoint.

After updating my public subnet's route table, my terminal could return the file within my S3 bucket.

![Route table updates](https://nextwork.ai/stuart/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_d116818e)

## Endpoint policies

An endpoint policy is policy you can configure to set up endpoints using json.

I updated my endpoint's policy by going to vpc endpoint, going to policy, and editing it to deny traffic.  I could see the effect of this right away, because I ran a command to show bucket files on my instance and it was denied.

![Endpoint policies](https://nextwork.ai/stuart/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_3e1e79a3)

