---
title: "Week 5 Worklog"
date: 2026-10-19
publishDate: 2026-11-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Topic:** FLASHRUSH business problem and requirements  
**Period:** 19/10/2026 to 25/10/2026

### Work undertaken


### Daily Worklog

| Day | Date | Work entry | Citations |
| --- | --- | --- | --- |
| Monday | 19/10/2026 | Study FLASHRUSH: many purchase requests in a short period with limited inventory. | [Team FLASHRUSH workshop](../../5-workshop/) |
| Tuesday | 20/10/2026 | Analyze overselling risks under concurrent purchases and record order-data consistency requirements. | [amazondynamodb: AWS User Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html) |
| Wednesday | 21/10/2026 | Sketch product browsing, purchase submission and order-status lookup; identify required interface messages. | [apigateway: AWS User Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) [Team FLASHRUSH workshop](../../5-workshop/) |
| Thursday | 22/10/2026 | Study API Gateway, Lambda, SQS and DynamoDB in the team's asynchronous order-processing design. | [apigateway: AWS User Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) [amazondynamodb: AWS User Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html); [Serverless: Tương tác Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/vi/) |
| Friday | 23/10/2026 | Consolidate initial scope and order states; distinguish an accepted request from a confirmed order. | [apigateway: AWS User Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) [Team FLASHRUSH workshop](../../5-workshop/) |
| Saturday | 24/10/2026 | Review the week’s work, write the Worklog and add references. | [amazondynamodb: AWS User Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html) [Team FLASHRUSH workshop](../../5-workshop/); [Serverless: Tương tác Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/vi/) |

### Results achieved

This week I started reading the FLASHRUSH requirements. I focused on what happens when many people try to buy a product with limited stock. The purchase button is only the start of a flow that checks inventory and updates orders in the background.

I outlined product browsing, purchase submission and order lookup. Comparing order states helped me understand what the interface needs to tell the user while a request is pending, once an order is confirmed and when stock has run out.

The team's design introduced how API Gateway, Lambda, SQS and DynamoDB fit into this flow. My work this week was mainly requirements analysis, initial scope and order-state presentation in preparation for later interface work.

### References

#### FCAJ labs

- [Serverless: Tương tác Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/vi/)

#### AWS documentation

- [Amazon API Gateway Developer Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)
- [DynamoDB: Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html)

#### Project and interface references

- [Team FLASHRUSH workshop](../../5-workshop/)
