
<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Access S3 from a VPC

**Project Link:** [View Project](https://nextwork.ai/projects/36d7dc8f-3a9f-51ff-91ae-662077ea9920)

**Author:** Stuart

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

In this project, I will demonstrate the ability to set up a VPC with an EC2 instance, use access keys to give my EC2 instance the power to use my AWS account, and interact with Amazon S3 through my EC2 instance. I'm doing this project to learn how to communicate with AWS services outside of a VPC.

## In the first part of my project...

### Step 1 - Architecture set up

In this step, I will create a VPC from scratch and launch an EC2 instance within it. This will establish the network environment and resources needed to perform connectivity tests.

### Step 2 - Connect to my EC2 instance

In this step, I will connect directly to an EC2 Instance to try to access an AWS service.

### Step 3 - Set up access keys

In this step, I will configure my EC2 instance with the necessary permissions to access and interact with AWS resources.

## Architecture set up

I started my project by launching a VPC and EC2 Instance.

I also set up a s3 bucket with files.

![Architecture set up](https://nextwork.ai/stuart/uploads/36d7dc8f-3a9f-51ff-91ae-662077ea9920_4334d777)

## Running CLI commands

AWS CLI is a command-line interface you install and run on your computer to control AWS services directly from the command line. I have access to AWS CLI because ec2 instances already come with it installed.

The second command I ran was aws configure.  This command is used to configure credentials.

![Running CLI commands](https://nextwork.ai/stuart/uploads/36d7dc8f-3a9f-51ff-91ae-662077ea9920_e7fa8776)

## Access keys

### Credentials

To set up my EC2 instance to interact with my AWS environment, I used the \`aws configure\` command to configure my access keys, default region, and output format. This allows me to access AWS resources through the AWS CLI.

Access keys are like a username and password that allow me to access AWS services through the command line or other applications.

Secret access keys are like the password that pairs with your access key ID.

### Best practice

IAM roles that provide temporary security credentials instead of long-term access keys. This is more secure because credentials are automatically rotated and don't need to be stored on the EC2 instance.

## In the second part of my project...

### Step 4 - Set up an S3 bucket

In this step, I will launch a bucket in Amazon S3 to get it to communicate with our EC2 instance.

### Step 5 - Connecting to my S3 bucket

In this step, I will head back to my ec2 instance and get my ec2 instance to interact with s3 bucket

## Connecting to my S3 bucket

The first command I ran was aws s3 ls. This command is used to list the S3 buckets in your account.

When I ran the command aws s3 ls again, the terminal responded with nextwork-vpc-project-stuartdiperna  This indicated it worked.

![Connecting to my S3 bucket](https://nextwork.ai/stuart/uploads/36d7dc8f-3a9f-51ff-91ae-662077ea9920_4334d778)

## Connecting to my S3 bucket

Another CLI command I ran was aws s3 ls s3://nextwork-vpc-project-stuartdiperna, which returned the file inside of nextwork-vpc-project-stuartdiperna.

![Connecting to my S3 bucket](https://nextwork.ai/stuart/uploads/36d7dc8f-3a9f-51ff-91ae-662077ea9920_4334d779)

## Uploading objects to S3

To upload a new file to my bucket, I first ran the command sudo touch /tmp/test.txt . This command creates the file.

The second command I ran was aws s3 cp /tmp/test.txt s3://nextwork-vpc-project-stuartdiperna/. This command will copy the file over to the bucket.

The third command I ran was aws s3 ls s3://nextwork-vpc-project-stuartdiperna, which validated that the two commands worked.

![Uploading objects to S3](https://nextwork.ai/stuart/uploads/36d7dc8f-3a9f-51ff-91ae-662077ea9920_3e1e79a2)
