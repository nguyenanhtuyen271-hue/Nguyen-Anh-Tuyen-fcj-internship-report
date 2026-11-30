---
title: "Self-Assessment"
date: 2026-11-26
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

The biggest change during this internship was how I looked at an application. I used to focus on whether a screen displayed correctly or an API returned data. Working on FLASHRUSH meant following what happened after a purchase request: how it entered a queue, where inventory was updated and where the interface obtained the final result.

### Self-assessment criteria

| No. | Criterion | Description | Good | Fair | Average |
| --- | --- | --- | :---: | :---: | :---: |
| 1 | Professional knowledge and skills | Subject knowledge, practical application, tools and work quality | ✅ | ☐ | ☐ |
| 2 | Learning ability | Ability to absorb new knowledge and learn quickly | ✅ | ☐ | ☐ |
| 3 | Initiative | Independent study and taking responsibility for tasks | ☐ | ✅ | ☐ |
| 4 | Responsibility | Completing work on time and maintaining quality | ☐ | ✅ | ☐ |
| 5 | Discipline | Following schedules, rules and processes | ☐ | ✅ | ☐ |
| 6 | Improvement mindset | Accepting feedback and improving | ✅ | ☐ | ☐ |
| 7 | Communication | Explaining ideas and reporting clearly | ☐ | ✅ | ☐ |
| 8 | Teamwork | Working and coordinating with the team | ☐ | ✅ | ☐ |
| 9 | Professional conduct | Respecting colleagues and the workplace | ✅ | ☐ | ☐ |
| 10 | Problem solving | Identifying issues and proposing solutions | ☐ | ✅ | ☐ |
| 11 | Contribution to the project/organization | Work effectiveness and contribution to the team | ☐ | ✅ | ☐ |
| 12 | Overall | Overall internship assessment | ✅ | ☐ | ☐ |

### What I learned to do

The early labs gave me a foundation for reading the project architecture. I practiced IAM permissions, CLI operations, VPC connectivity and work with EC2, S3 and RDS. This helped me follow the API Gateway, Lambda, SQS and DynamoDB flow in FLASHRUSH.

For Admin/Monitoring, I contributed to layouts, navigation and product/order data presentation. I compared status labels with API data, checked empty-list and connection-error displays, and worked with simulated data before comparing CloudWatch sources. This work relates directly to my Software Engineering studies.

I also learned to look more carefully at the numbers displayed on a screen. A metric needs units, a time window and an identifiable source. When retrieval fails, the interface needs to communicate that situation clearly so a missing value is not interpreted as zero orders or zero errors.

### Working with the team

Interface work depends on API responses and agreed order states. Before changing labels or presentation, I need to check those assumptions with the team. These discussions helped me ask more specific questions about data fields, possible states and update timing.

In my report, I distinguish the work I contributed to from shared project results. This makes it easier to see my own contribution and the areas where my involvement was limited to studying the design.

### What still needs practice

I need more practice tracing an interface problem to its underlying cause. A failed data request is a starting point for checking APIs, permissions and logs. Asynchronous processing also requires more practice with repeated requests and waiting for final results.

My explanations can still be too long. I want to report what I checked, what I observed and which question remains unresolved more clearly. I also need to keep checking English technical terms against the documentation so an approximate understanding does not lead to a configuration mistake.

### How I assess my progress

I consider my progress in foundational learning and coordinating interface work with the team design to be good. I can follow data through an AWS architecture and ask more specific questions. Operating and deploying a complete system independently still require further practice.

I want to continue as a Software Engineer with Cloud knowledge. My next exercise would be a small feature with authentication, an API and data storage, including logs and failure checks. Once I can complete that scope independently, I want to extend it with deployment automation and CI/CD.
