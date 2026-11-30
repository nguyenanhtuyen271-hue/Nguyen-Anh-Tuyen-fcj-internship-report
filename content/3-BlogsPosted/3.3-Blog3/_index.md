---
title: "Understanding AWS Lambda: Running Applications Without Managing Servers"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

![AWS Lambda execution environment diagram](/images/3-BlogsPosted/3.3-Blog3/aws-lambda-execution-environment.png)

[View the Facebook post](https://www.facebook.com/share/p/1E5T3GKh4Q/)

## 1. Introduction

When developing an application, I would normally need a server to run the program and process requests from users.

However, some applications do not have users all the time. For example, an image processing system may only need to run when someone uploads an image. Keeping a server running 24/7 while waiting for requests can waste resources.

This led me to ask whether a program could run only when it was actually needed. That is why I started learning about AWS Lambda and the Serverless Computing model.

## 2. What is AWS Lambda?

AWS Lambda is a compute service that runs code without requiring you to provision or manage servers directly.

Instead of setting up a server, installing a runtime and maintaining the application, I can write a Function and configure the conditions that cause the Function to run. AWS manages the underlying infrastructure and scales the compute resources within the service limits.

The term **Serverless** does not mean that there are no servers. Servers still exist, but AWS handles most of the infrastructure management. Developers can spend more time on application code and business logic.

## 3. How does AWS Lambda work?

One of the main characteristics of AWS Lambda is event-driven execution.

For example, I could build an application that lets users upload images and creates thumbnails for display on a website. The processing flow could be:

1. A user uploads an image to the system.
2. An event is created after the image is stored successfully.
3. The event triggers a Lambda Function.
4. Lambda runs the image processing code.
5. The processed image is stored for later use.

In this case, I do not need to build a program that runs continuously just to check for new images. Lambda can perform the work when it receives the relevant event.

## 4. Basic AWS Lambda components

While learning about Lambda, I encountered several concepts that need to be distinguished:

- **Function** is the unit that contains the source code and configuration needed to perform a task.
- **Runtime** is the execution environment for the program. AWS Lambda supports languages such as Python, Java, Node.js and .NET.
- **Handler** is the entry point that Lambda calls when it runs a Function.
- **Event** is the input data passed to a Function during one invocation. Its content depends on the event source.
- **Trigger** is the source or mechanism configured to invoke a Function, such as an API request, a file upload event or a scheduled execution.

Understanding these components makes it easier to see how code runs in a Serverless environment.

## 5. A simple Python example

To understand how Lambda receives data and returns a result, I can use a simple Function:

```python
def lambda_handler(event, context):
    name = event.get("name", "Guest")

    return {
        "message": f"Hello, {name}!"
    }
```

Suppose the input is:

```json
{
  "name": "AWS Student"
}
```

The expected result is:

```json
{
  "message": "Hello, AWS Student!"
}
```

This example does not perform a complex task, but it shows how Lambda receives an Event, processes the data and returns a result. A Function can be extended to validate data, process orders or interact with a database.

## 6. Cold starts in AWS Lambda

While learning about Lambda, I encountered the concept of a **Cold Start**.

When a suitable execution environment is not available for a request, Lambda has to create a new environment, load the source code and prepare the required components before running the Function. This can increase the response time.

If the execution environment is still available, Lambda can reuse it for later requests. This is commonly called a **Warm Start**.

Cold starts matter for applications that require low response latency. Some ways to reduce their impact include limiting unnecessary libraries, optimizing initialization code and using Provisioned Concurrency when it fits the requirements and budget.

## 7. AWS Lambda pricing

For a Lambda Function using the usual request-based pricing model, the main cost factors are the number of invocations, execution time and configured memory.

If an application only processes a few requests each day, Lambda can process work when requests arrive instead of keeping a server running continuously.

That does not mean Lambda is always cheaper than a traditional server. Applications with a high request volume, long processing times or many dependent services can still incur significant costs. The right choice depends on the characteristics of the application.

## 8. When should AWS Lambda be used?

Based on what I have learned, Lambda is a good fit for tasks such as image processing, input validation, API development, event processing and scheduled automation.

Lambda also has limits related to resources, execution time and concurrency. In addition, some event sources can deliver the same event more than once. If a Function handles payments or order creation, the application needs a mechanism to prevent duplicate processing.

This is an important consideration when using Serverless in real systems.

## 9. What I learned

Before learning about Lambda, I usually pictured a backend application as a server that runs continuously to receive and process requests.

AWS Lambda offers a different approach. For suitable workloads, an application can be organized into Functions that run when events occur.

Even without managing servers directly, developers still need to consider performance, security, cost and error handling.

I would like to learn more about combining multiple Lambda Functions to build a complete backend system and how that system behaves when many requests arrive at the same time.

## 10. References

- [First Cloud Journey](https://cloudjourney.awsfcaj.com/vi/)
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/)
- [Lambda execution environment lifecycle](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html)

#AWS #AWSLambda #Serverless #ServerlessComputing #CloudComputing #EventDriven #AWSStudyGroup #FirstCloudJourney
