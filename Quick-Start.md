# Quick Start Guide

## How to setup your computer to Monitor AWS Services

### Step 1: Select AWS Services to Monitor

- **VPC**
- **S3**
- **EC2**
- **Lambda**
- **ECS**
- **ECR**
- **RDS**
- **DynamoDB**
- **Redshift**

---

### Step 2: Copy Auto Generated IAM Read-only Policy

This VS Extension is Open Source. It does not collect any info about your computer. Just for your safety Please use Fine tuned IAM Read-Only Policy below.

#### IAM READ-ONLY Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
      {
          "Sid": "ec2",
          "Effect": "Allow",
          "Action": [
              "ec2:DescribeInstances",
              "ec2:DescribeAddresses",
              "autoscaling:DescribeAutoScalingGroups"
          ],
          "Resource": "*"
      }
  ]
}
```

---

### Step 3: Create a User in your AWS Account

![Create User](https://s3.eu-north-1.amazonaws.com/cloudtoolbox.tech/app/ctb-01.gif)

---

### Step 4: Create Access Key for the Created User

!!! Save Access key and Secret Key

![Create Access Key](https://s3.eu-north-1.amazonaws.com/cloudtoolbox.tech/app/ctb-02.gif)

---

### Step 5: Download and Install AWS CLI

Download from [AWS CLI Official Site](https://aws.amazon.com/cli/)

![Install AWS CLI](https://s3.eu-north-1.amazonaws.com/cloudtoolbox.tech/app/ctb-03.gif)

---

### Step 6: Setup AWS Profile using Terminal

![Setup AWS Profile](https://s3.eu-north-1.amazonaws.com/cloudtoolbox.tech/app/ctb-04.gif)

---

### Step 7: Restart VS Code

Now you can see your profile with default profile name.

![VS Code Profile](https://i.imgur.com/xUO4FQG.png)
