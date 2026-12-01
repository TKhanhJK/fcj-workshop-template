---
title: "Week 9 Worklog"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

- Understand how AWS Lambda interacts with other AWS services in a serverless application.
- Build a serverless image processing workflow using Lambda and Amazon S3.
- Configure an S3-based workflow for processing uploaded images.
- Understand how Lambda can access S3 through IAM permissions.
- Configure environment variables for a Lambda function.
- Create and configure an Amazon DynamoDB table for storing application data.
- Use Lambda to write data into DynamoDB.
- Understand how Lambda, S3, and DynamoDB can be combined to build a serverless application.
- Practice testing, validation, and resource cleanup after completing the workshop.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | Review the Serverless architecture and understand the interaction between Lambda, S3, and DynamoDB. Focus on how these services work together instead of repeating their basic concepts. | 30/11/2026 | 30/11/2026 | [Serverless – Interaction between Lambda with S3 and DynamoDB](https://000078.awsfcaj.com/) |
| 3 | Build the Lambda image-processing function using Node.js. Configure the function, upload the source code, and set the required environment variables such as image dimensions and destination bucket. | 01/12/2026 | 01/12/2026 | [Creating a Lambda Function for Image Processing](https://000078.awsfcaj.com/2-resize-image-function/2-1-create-lambda-function/) |
| 4 | Create the Amazon S3 buckets used for storing original and processed images. Configure the required access permissions and connect the S3 workflow with the Lambda function. | 02/12/2026 | 02/12/2026 | [Image Processing and Optimization on AWS](https://000078.awsfcaj.com/2-resize-image-function/) |
| 5 | Configure the Lambda IAM role and permissions, test the image-processing workflow, review logs, and verify that the optimized image is generated correctly. | 03/12/2026 | 03/12/2026 | [Image Processing and Optimization on AWS](https://000078.awsfcaj.com/2-resize-image-function/) |
| 6 | Create a DynamoDB table and configure its partition key/sort key. Develop a Lambda function using Python to write application data to DynamoDB and test the complete serverless workflow. | 04/12/2026 | 04/12/2026 | [Writing Data to Amazon DynamoDB](https://000078.awsfcaj.com/3-write-data-to-dynaomodb/) |

### Week 9 Achievements:

*To be updated after completing the planned learning activities and hands-on practices.*

Expected outcomes:

- Understand the interaction between Lambda, S3, and DynamoDB in a serverless architecture.
- Build a Lambda function for automated image processing.
- Configure S3 as the source and destination for image-processing operations.
- Configure IAM permissions that allow Lambda to interact with S3.
- Use Lambda environment variables to configure application behavior.
- Create a DynamoDB table with appropriate key configuration.
- Develop a Lambda function that writes data to DynamoDB.
- Test and validate a basic serverless application workflow.
- Understand how multiple managed AWS services can be combined to build a serverless solution without managing servers.
