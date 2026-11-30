---
title: "Week 7 Worklog"
date: 2026-11-02
publishDate: 2026-11-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Topic:** CloudWatch and Admin/Monitoring design  
**Period:** 02/11/2026 to 08/11/2026

### Work undertaken


### Daily Worklog

| Day | Date | Work entry | Citations |
| --- | --- | --- | --- |
| Monday | 02/11/2026 | Study React/TypeScript admin interface organization; identify overview, product and order features. | [Thinking in React](https://react.dev/learn/thinking-in-react) |
| Tuesday | 03/11/2026 | Sketch admin navigation and required data; relate interface data to project APIs. | [Team FLASHRUSH workshop](../../5-workshop/) [Thinking in React](https://react.dev/learn/thinking-in-react) |
| Wednesday | 04/11/2026 | Define total orders, orders by status and inventory; distinguish accepted requests from successful orders. | [Team FLASHRUSH workshop](../../5-workshop/) |
| Thursday | 05/11/2026 | Study CloudWatch and Lambda/SQS monitoring metrics; record units, time windows and meanings. | [AmazonCloudWatch: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) [AWSSimpleQueueService: AWS User Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html); [Thực hành Amazon CloudWatch](https://000008.awsfcaj.com/vi/); [Serverless: Giám sát Lambda với CloudWatch và X-Ray](https://000085.awsfcaj.com/vi/) |
| Friday | 06/11/2026 | Distinguish simulated data from AWS data; define loading, missing-data and metric-retrieval failure displays. | [AmazonCloudWatch: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) [Thinking in React](https://react.dev/learn/thinking-in-react); [Thực hành Amazon CloudWatch](https://000008.awsfcaj.com/vi/) |
| Saturday | 07/11/2026 | Review the week’s work, write the Worklog and add references. | [AmazonCloudWatch: AWS User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) [AWSSimpleQueueService: AWS User Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) [Thinking in React](https://react.dev/learn/thinking-in-react); [Thực hành Amazon CloudWatch](https://000008.awsfcaj.com/vi/); [Serverless: Giám sát Lambda với CloudWatch và X-Ray](https://000085.awsfcaj.com/vi/) |

### Results achieved

I began preparing the React/TypeScript Admin/Monitoring interface. I grouped the administration screens into overview, products and orders, then sketched navigation and the API data needed for each screen.

For Monitoring, I studied Lambda and SQS metrics in CloudWatch. I paid attention to units and time windows because queue message counts and order counts describe different things. The interface also needs separate displays for loading, missing data and retrieval errors.

The preparation now includes screen layouts and notes on metric meanings. I also considered how to identify simulated data separately from AWS data before displaying it.

### References

#### FCAJ labs

- [Thực hành Amazon CloudWatch](https://000008.awsfcaj.com/vi/)
- [Serverless: Giám sát Lambda với CloudWatch và X-Ray](https://000085.awsfcaj.com/vi/)

#### AWS documentation

- [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [Amazon SQS: CloudWatch metrics](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)
- [AWS Lambda: Metric types](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html)

#### Project and interface references

- [Team FLASHRUSH workshop](../../5-workshop/)
- [Thinking in React](https://react.dev/learn/thinking-in-react)
