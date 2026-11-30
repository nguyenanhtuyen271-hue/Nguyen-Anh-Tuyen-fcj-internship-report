---
title: "Week 9 Worklog"
date: 2026-11-16
publishDate: 2026-11-26
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Topic:** Building FLASHRUSH Admin/Monitoring with simulated data  
**Period:** 16/11/2026 to 22/11/2026

### Work undertaken


### Daily Worklog

| Day | Date | Work entry | Citations |
| --- | --- | --- | --- |
| Monday | 16/11/2026 | Continue FLASHRUSH; define Monitoring layouts, SQS message counts, dead-letter queues and Lambda metrics. | [AWSSimpleQueueService: AWS User Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html); [Serverless: Giám sát Lambda với CloudWatch và X-Ray](https://000085.awsfcaj.com/vi/) |
| Tuesday | 17/11/2026 | Prepare metric groups, headings and warnings; check units to avoid confusing messages with orders. | [AWSSimpleQueueService: AWS User Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html); [Serverless: Giám sát Lambda với CloudWatch và X-Ray](https://000085.awsfcaj.com/vi/) |
| Wednesday | 18/11/2026 | Contribute to Admin/Monitoring using simulated data; read the team's test results and record personal contributions. | [Team FLASHRUSH workshop](../../5-workshop/) [Thinking in React](https://react.dev/learn/thinking-in-react) |
| Thursday | 19/11/2026 | Create normal, warning, empty and error data scenarios; check and adjust the interface for each. | [Thinking in React](https://react.dev/learn/thinking-in-react) |
| Friday | 20/11/2026 | Review data retrieval and consistency across screens; adjust the interface following team discussions. | [Team FLASHRUSH workshop](../../5-workshop/) [Thinking in React](https://react.dev/learn/thinking-in-react) |
| Saturday | 21/11/2026 | Review the week’s work, write the Worklog and add references. | [AWSSimpleQueueService: AWS User Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) [Team FLASHRUSH workshop](../../5-workshop/) [Thinking in React](https://react.dev/learn/thinking-in-react); [Serverless: Giám sát Lambda với CloudWatch và X-Ray](https://000085.awsfcaj.com/vi/) |

### Results achieved

I continued working on Admin/Monitoring, focusing on SQS message counts, dead-letter queues and Lambda metrics. I reviewed headings, metric groups and units so the numbers on screen would be easier to interpret.

I contributed to the interface using simulated data and prepared normal, warning, empty-list and error scenarios. These checks informed display adjustments and consistency reviews across screens following discussions with the team.

This work still used simulated data, so I identified its source in the summary. I recorded results read from the team project separately from the interface work I contributed to.

### References

#### FCAJ labs

- [Serverless: Giám sát Lambda với CloudWatch và X-Ray](https://000085.awsfcaj.com/vi/)

#### AWS documentation

- [Amazon SQS: CloudWatch metrics](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)
- [AWS Lambda: Metric types](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html)

#### Project and interface references

- [Team FLASHRUSH workshop](../../5-workshop/)
- [Thinking in React](https://react.dev/learn/thinking-in-react)
