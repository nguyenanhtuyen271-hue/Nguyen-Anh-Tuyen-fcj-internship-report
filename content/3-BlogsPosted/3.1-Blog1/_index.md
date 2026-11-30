---
title: "Understanding AWS IAM"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Understanding AWS IAM: Managing Users and Permissions on AWS

![AWS IAM overview showing users, groups, roles, policies, and least privilege](/images/3-BlogsPosted/3.1-Blog1/aws-iam-overview.png)

*An overview of the main IAM components. The supplied infographic is in Vietnamese.*

[View the Facebook post](https://www.facebook.com/share/p/1DrhZLrTLU/)

## 1. Introduction

When I first started learning AWS, I found many services to explore, such as EC2, S3, and VPC. Along the way, I had a question: if several people use the same AWS account, how can each person access only the resources needed for their work?

For example, a software development team might have one person managing EC2 servers while another only needs S3 to manage data. If everyone has Administrator permissions, a mistake could affect resources outside their responsibilities.

That is why I started learning about AWS Identity and Access Management (IAM).

## 2. What Is AWS IAM?

AWS IAM is a service for managing identities and access to AWS resources.

Put simply, IAM lets you define who can access resources, which actions they can perform, and which resources those actions apply to.

For example, I can create a user who is allowed to list S3 buckets but cannot delete the data stored in them.

IAM has no separate charge for creating users, groups, roles, or policies. However, the AWS resources being used may still incur charges.

## 3. Basic IAM Components

### IAM User

An IAM user is an identity created within an AWS account. A user can be assigned credentials and permissions appropriate to their needs.

For example, I can create a user called `s3-student` and grant only permission to list S3 buckets.

### IAM Group

An IAM group helps manage permissions for multiple IAM users.

Suppose five team members all need access to S3. Instead of attaching a policy to each person separately, I can add them to a group and attach the policy to that group.

### IAM Role

An IAM role allows an authorized user, application, or service to assume a role and use temporary credentials.

For example, an application running on EC2 can use an IAM role to read data from S3 without storing long-term access keys in its source code.

This is a topic I want to explore further as I start combining AWS services.

### IAM Policy

An IAM policy is a JSON document that defines access permissions.

For example, the following policy allows listing S3 buckets:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListAllMyBuckets",
      "Resource": "*"
    }
  ]
}
```

Here, `Effect` specifies whether access is allowed or denied, `Action` identifies the operation, and `Resource` identifies the relevant resources.

This policy allows listing buckets but does not automatically grant access to the objects inside them.

## 4. The Principle of Least Privilege

While learning IAM, I came across the principle of least privilege: grant only the permissions required to perform a task.

For example, if someone only needs to download files from S3, granting the full `AmazonS3FullAccess` policy would provide more permissions than necessary.

Instead, I can limit access to reading objects in a specific bucket.

This principle helps reduce the risk of accidentally deleting or changing resources that a user does not need to manage.

## 5. Practice: Creating an IAM User and Granting S3 Permissions

To better understand how IAM works, I chose an exercise that creates an IAM user with permission only to list S3 buckets.

The steps are:

1. Open AWS Management Console and navigate to IAM.
2. Create an IAM user named `s3-student`.
3. Create a policy named `S3ListBucketsOnly` with the `s3:ListAllMyBuckets` permission.
4. Attach the policy to the new user.
5. Test access with IAM Policy Simulator or by signing in as the test user.
6. Revoke the permissions and remove the test resources when finished.

If the user has only this policy and receives no additional permissions from other sources, the user can list buckets but cannot list the objects inside a bucket.



## 6. What I Learned

By studying IAM, I gained a clearer understanding of when to use users, groups, roles, and policies.

I find IAM roles particularly interesting because they allow applications to access AWS services using temporary credentials.

I also understand better why permissions should be considered from the beginning of system design.

In my next exercises, I want to use an IAM role with EC2 and S3 to explore how an application accesses data on AWS.

## 7. References

- [AWS IAM Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [AWS IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [First Cloud Journey](https://cloudjourney.awsfcaj.com/vi/)

#AWS #AWSIAM #CloudComputing #AWSStudyGroup #FirstCloudJourney
