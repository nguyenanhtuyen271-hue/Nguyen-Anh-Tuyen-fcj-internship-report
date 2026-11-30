---
title: "Week 3 Worklog"
date: 2026-10-05
publishDate: 2026-11-26
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**Topic:** EC2, EBS, AMIs and IAM roles  
**Period:** 05/10/2026 to 11/10/2026

### Work undertaken


### Daily Worklog

| Day | Date | Work entry | Citations |
| --- | --- | --- | --- |
| Monday | 05/10/2026 | Study EC2 instance types, AMIs, EBS and key pairs; prepare networking for Linux and Windows labs. | [AWSEC2: AWS User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html); [Giới thiệu Amazon EC2](https://000004.awsfcaj.com/vi/) |
| Tuesday | 06/10/2026 | Launch Linux/Windows EC2 instances; practice SSH/RDP and stop/start, recording access and instance states. | [AWSEC2: AWS User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html); [Giới thiệu Amazon EC2](https://000004.awsfcaj.com/vi/) |
| Wednesday | 07/10/2026 | Create an EBS snapshot and AMI; launch an instance from the AMI and record backup/restore steps. | [AWSEC2: AWS User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html); [Giới thiệu Amazon EC2](https://000004.awsfcaj.com/vi/) |
| Thursday | 08/10/2026 | Prepare EC2 and S3 for a sample application; create an S3 IAM role and study instance profiles. | [AWSEC2: AWS User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html); [Cấp quyền cho ứng dụng với IAM Role](https://000048.awsfcaj.com/vi/) |
| Friday | 09/10/2026 | Attach the role to EC2; upload a file to S3 without embedded access keys, check the object and clean up unused resources. | [AWSEC2: AWS User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html); [Cấp quyền cho ứng dụng với IAM Role](https://000048.awsfcaj.com/vi/) |
| Saturday | 10/10/2026 | Review the week’s work, write the Worklog and add references. | [AWSEC2: AWS User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) [AWSEC2: AWS User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html); [Giới thiệu Amazon EC2](https://000004.awsfcaj.com/vi/); [Cấp quyền cho ứng dụng với IAM Role](https://000048.awsfcaj.com/vi/) |

### Results achieved

I worked with both Linux and Windows EC2 instances, practicing provisioning, SSH/RDP access and stop/start operations. I recorded access steps and instance states for use in later labs.

For backups, I created EBS snapshots and an AMI, launched an instance from the AMI and compared the saved configuration. The EC2-to-S3 exercise also clarified how an application uses an IAM role: I attached the role and checked the uploaded S3 object without embedding access keys in the application. My notes cover the role, instance profile and upload checks.

### References

#### FCAJ labs

- [Giới thiệu Amazon EC2](https://000004.awsfcaj.com/vi/)
- [Cấp quyền cho ứng dụng với IAM Role](https://000048.awsfcaj.com/vi/)

#### AWS documentation

- [Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [Amazon EC2: IAM roles for applications](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html)
