---
title: "Week 10 Worklog"
date: 2026-11-23
publishDate: 2026-11-26
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Topic:** Continuing FLASHRUSH and comparing the interface with API/CloudWatch  
**Period:** 23/11/2026 to 29/11/2026

### Work undertaken


### Daily Worklog

| Day | Date | Work entry | Citations |
| --- | --- | --- | --- |
| Monday | 23/11/2026 | Continue FLASHRUSH; review product, order and monitoring flows and identify data to compare with APIs. | [Team FLASHRUSH workshop](../../5-workshop/) |
| Tuesday | 24/11/2026 | Check loading, empty-list and connection-error states; record required interface adjustments. | [Team FLASHRUSH workshop](../../5-workshop/) |
| Wednesday | 25/11/2026 | Compare Monitoring data with CloudWatch in the team's project version; distinguish live and test data. | [AmazonCloudWatch: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |
| Thursday | 26/11/2026 | Check Lambda/SQS time windows, units and last updates; review the no-data display. | [AWSSimpleQueueService: AWS User Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) |
| Friday | 27/11/2026 | Coordinate functional checks and retain suitable results and illustrations; identify team-project data sources. | [AmazonCloudWatch: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) [Team FLASHRUSH workshop](../../5-workshop/) |
| Saturday | 28/11/2026 | Review the week’s work, write the Worklog and add references. | [AmazonCloudWatch: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) [AWSSimpleQueueService: AWS User Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) [Team FLASHRUSH workshop](../../5-workshop/) |

### Results achieved

This week I continued the FLASHRUSH product, order and Monitoring interface work. I checked loading, empty-list and connection-error states, then compared the displayed data with the APIs and fixed inconsistencies.

I checked Monitoring data against CloudWatch, including the source, units, time window and last update for Lambda/SQS metrics. I recorded live data, test data and no-data cases separately so the interface results would be clear.

I coordinated functional checks, retained suitable results and illustrations from the team project, and completed the API/CloudWatch comparison in the Worklog with the interface changes that were made.

### References

#### FCAJ labs

- [AWS CloudFormation](https://000037.awsfcaj.com/vi/)
- [Serverless: Xác thực với Amazon Cognito](https://000081.awsfcaj.com/vi/)

#### AWS documentation

- [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [Amazon SQS: CloudWatch metrics](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)
- [AWS Lambda: Metric types](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html)

#### Project and interface references

- [Team FLASHRUSH workshop](../../5-workshop/)
