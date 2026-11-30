---
title: "Week 6 Worklog"
date: 2026-10-26
publishDate: 2026-11-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Topic:** API Gateway, Lambda, SQS and DynamoDB  
**Period:** 26/10/2026 to 01/11/2026

### Work undertaken


### Daily Worklog

| Day | Date | Work entry | Citations |
| --- | --- | --- | --- |
| Monday | 26/10/2026 | Read the FLASHRUSH design; identify interface, API, queue and data components and record AWS service responsibilities. | [apigateway: AWS User Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) [Team FLASHRUSH workshop](../../5-workshop/); [Serverless: Front-end gọi API Gateway](https://000079.awsfcaj.com/vi/); [Serverless: Tương tác Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/vi/); [Serverless: Xử lý đơn hàng với SQS-SNS](https://000083.awsfcaj.com/vi/) |
| Tuesday | 27/10/2026 | Study product lookup, order submission and order lookup APIs; identify interface inputs and outputs. | [apigateway: AWS User Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html); [Serverless: Front-end gọi API Gateway](https://000079.awsfcaj.com/vi/) |
| Wednesday | 28/10/2026 | Analyze DynamoDB product/order data and PENDING, CONFIRMED and OUT_OF_STOCK states. | [amazondynamodb: AWS User Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html); [Serverless: Tương tác Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/vi/) |
| Thursday | 29/10/2026 | Study API Gateway, Lambda, SQS and background processing; distinguish request acceptance from the final order result. | [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html); [Serverless: Xử lý đơn hàng với SQS-SNS](https://000083.awsfcaj.com/vi/) |
| Friday | 30/10/2026 | Read the team's retry-handling and conditional inventory-update design; record interface implications. | [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) [amazondynamodb: AWS User Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html); [Serverless: Tương tác Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/vi/); [Serverless: Xử lý đơn hàng với SQS-SNS](https://000083.awsfcaj.com/vi/) |
| Saturday | 31/10/2026 | Review the week’s work, write the Worklog and add references. | [apigateway: AWS User Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) [lambda: AWS User Guide](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) [amazondynamodb: AWS User Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html); [Serverless: Front-end gọi API Gateway](https://000079.awsfcaj.com/vi/); [Serverless: Tương tác Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/vi/); [Serverless: Xử lý đơn hàng với SQS-SNS](https://000083.awsfcaj.com/vi/) |

### Results achieved

I continued reading the FLASHRUSH design by following the APIs the interface would use: product lookup, purchase submission and order lookup. I noted the request and response data for each screen.

Tracing API Gateway, Lambda, SQS and the background Lambda helped explain the wait between submitting a request and receiving an order result. I also compared PENDING, CONFIRMED and OUT_OF_STOCK with the DynamoDB data.

I read the team's design for repeated requests and conditional inventory updates. By the end of the week, I could follow the API, queue and data components as one flow and identify what the interface needs to display while an order is processing.

### References

#### FCAJ labs

- [Serverless: Front-end gọi API Gateway](https://000079.awsfcaj.com/vi/)
- [Serverless: Tương tác Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/vi/)
- [Serverless: Xử lý đơn hàng với SQS-SNS](https://000083.awsfcaj.com/vi/)

#### AWS documentation

- [Amazon API Gateway Developer Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)
- [AWS Lambda: Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [DynamoDB: Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html)

#### Project and interface references

- [Team FLASHRUSH workshop](../../5-workshop/)
