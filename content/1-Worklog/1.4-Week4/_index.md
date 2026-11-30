---
title: "Week 4 Worklog"
date: 2026-10-12
publishDate: 2026-11-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Topic:** S3, CloudFront and RDS  
**Period:** 12/10/2026 to 18/10/2026

### Work undertaken


### Daily Worklog

| Day | Date | Work entry | Citations |
| --- | --- | --- | --- |
| Monday | 12/10/2026 | Create an S3 bucket; upload/copy objects and practice Versioning, checking file versions and permissions. | [AmazonS3: AWS User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html); [Khởi đầu với Amazon S3](https://000057.awsfcaj.com/vi/) |
| Tuesday | 13/10/2026 | Practice S3 static website hosting and CloudFront delivery; check CloudFront access with public access blocked on the S3 origin. | [AmazonS3: AWS User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) [AmazonCloudFront: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html); [Khởi đầu với Amazon S3](https://000057.awsfcaj.com/vi/) |
| Wednesday | 14/10/2026 | Prepare VPC, Security Groups and a DB subnet group; launch an RDS lab instance and record connection details. | [AmazonRDS: AWS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html); [Bắt đầu với Amazon RDS](https://000005.awsfcaj.com/vi/) |
| Thursday | 15/10/2026 | Connect an EC2 application to RDS; check endpoint, port and network permissions, then create/read data. | [AmazonRDS: AWS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html); [Bắt đầu với Amazon RDS](https://000005.awsfcaj.com/vi/) |
| Friday | 16/10/2026 | Create an RDS snapshot, restore a new DB instance and check data; remove unused lab resources. | [AmazonRDS: AWS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html); [Bắt đầu với Amazon RDS](https://000005.awsfcaj.com/vi/) |
| Saturday | 17/10/2026 | Review the week’s work, write the Worklog and add references. | [AmazonS3: AWS User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) [AmazonCloudFront: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) [AmazonRDS: AWS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html); [Khởi đầu với Amazon S3](https://000057.awsfcaj.com/vi/); [Bắt đầu với Amazon RDS](https://000005.awsfcaj.com/vi/) |

### Results achieved

I started with S3 object uploads, copies and file versions, then moved on to static website hosting and CloudFront. I checked access through CloudFront while public access was blocked on the S3 origin.

RDS involved several settings to compare: the VPC, Security Group, DB subnet group, endpoint and connection port from EC2. I practiced creating and reading data through the application, then created a snapshot and checked the data after restoring it to a new instance.

By the end of the week, my notes covered both content delivery through S3/CloudFront and application access to RDS. The backup notes include a data check after restoration. I also reviewed and cleaned up lab resources that were no longer needed.

### References

#### FCAJ labs

- [Khởi đầu với Amazon S3](https://000057.awsfcaj.com/vi/)
- [Bắt đầu với Amazon RDS](https://000005.awsfcaj.com/vi/)

#### AWS documentation

- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [CloudFront: Restricting access to an S3 origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Amazon RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
