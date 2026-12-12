---
title: "Week 13 Worklog"
date: 2026-12-07
weight: 13
chapter: false
pre: " <b> 1.13. </b> "
---

### OBJECTIVES IN WEEK 13:
- Strengthen network monitoring and troubleshooting skills using VPC Flow Logs and Amazon CloudWatch.
- Practice infrastructure monitoring and AWS resource metric visualization using Grafana.
- Explore and practice interacting with Foundation Models on Amazon Bedrock through AWS SDK and Inference APIs.
- Establish a foundation for developing Generative AI applications using Retrieval-Augmented Generation (RAG) and Amazon Bedrock Knowledge Bases.

**Context:** Resumed the AWS learning roadmap after completing the university examination, focusing on cloud infrastructure monitoring and AI application development on AWS. This Worklog was compiled on 12 December 2026.

### TASKS OF WEEK 13:

| Day | Task | Start Date | End Date | References |
|:---:|---|:---:|:---:|---|
| **Mon** | **- Practice Lab 31: Network infrastructure monitoring with VPC Flow Logs**<br>+ Introduction to VPC Flow Logs<br>+ Preparation<br>* Prepare the VPC environment<br>* Configure IAM permissions<br>+ Create VPC Flow Logs<br>+ Publish flow logs to CloudWatch Logs<br>+ Analyze ACCEPT and REJECT traffic<br>+ Verify and troubleshoot network connectivity<br>+ Clean up resources | 07/12/2026 | 07/12/2026 | [Lab 31 Guide](https://000074.awsstudygroup.com/vi/)<br>[VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)<br>[CloudWatch Logs Integration](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-cwl-create-flow-log.html) |
| **Tue** | **- Practice Lab 32: Getting started with Grafana on AWS**<br>+ Introduction to Grafana<br>+ Preparation<br>* Prepare the EC2 environment<br>* Configure IAM permissions<br>+ Install and configure Grafana<br>+ Configure CloudWatch Data Source<br>+ Create monitoring dashboards<br>+ Visualize AWS resource metrics<br>+ Clean up resources | 08/12/2026 | 08/12/2026 | [Lab 32 Guide](https://000029.awsstudygroup.com/vi/)<br>[Grafana CloudWatch Data Source](https://grafana.com/docs/grafana/latest/datasources/aws-cloudwatch/) |
| **Wed** | **- Practice Lab 34: Amazon Bedrock – Inference APIs**<br>+ Introduction to Foundation Models<br>+ Preparation<br>* Set up Python and AWS SDK<br>* Verify IAM permissions and model availability<br>+ Interact with Amazon Bedrock Runtime<br>* InvokeModel API<br>* Converse API<br>+ Configure inference parameters<br>* Temperature<br>* Top P<br>* Maximum output tokens<br>+ Examine model responses | 09/12/2026 | 09/12/2026 | [Amazon Bedrock Workshop](https://github.com/aws-samples/amazon-bedrock-workshop)<br>[Inference APIs](https://github.com/aws-samples/amazon-bedrock-workshop/tree/main/01_Inference_APIs)<br>[Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) |
| **Thu** | **- Practice Lab 35: Amazon Bedrock – Knowledge Bases and RAG**<br>+ Introduction to Retrieval-Augmented Generation<br>+ Preparation<br>* Prepare source documents<br>* Configure Amazon S3 data sources<br>* Configure IAM permissions<br>+ Select an embedding model<br>+ Configure a vector store<br>+ Create an Amazon Bedrock Knowledge Base<br>+ Synchronize data sources | 10/12/2026 | 10/12/2026 | [Amazon Bedrock Workshop](https://github.com/aws-samples/amazon-bedrock-workshop)<br>[Knowledge Bases and RAG](https://github.com/aws-samples/amazon-bedrock-workshop/tree/main/02_Knowledge_Bases_and_RAG) |
| **Fri** | **- Continue Lab 35: Amazon Bedrock – Knowledge Bases and RAG**<br>+ Query the Knowledge Base<br>* Retrieve API<br>* RetrieveAndGenerate API<br>+ Examine retrieved documents and generated responses<br>+ Review source citations<br>+ Compare responses with and without retrieved context<br>+ Clean up resources | 11/12/2026 | 11/12/2026 | [Knowledge Bases and RAG](https://github.com/aws-samples/amazon-bedrock-workshop/tree/main/02_Knowledge_Bases_and_RAG)<br>[Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html) |

### ACHIEVEMENTS IN WEEK 13:

1. Completed Lab 31: Practiced configuring VPC Flow Logs, integrating Amazon CloudWatch Logs and analyzing network traffic to support network monitoring and connectivity troubleshooting.
2. Completed Lab 32: Practiced setting up Grafana on Amazon EC2, integrating CloudWatch Data Source and creating dashboards for AWS resource metric visualization.
3. Completed Lab 34: Developed practical knowledge of interacting with Foundation Models on Amazon Bedrock using Python, AWS SDK, InvokeModel API and Converse API.
4. Completed Lab 35: Practiced building RAG applications using Amazon Bedrock Knowledge Bases, including data preparation, embeddings, vector storage, information retrieval and context-based response generation.
5. Strengthened cloud monitoring knowledge and expanded Generative AI application development skills on AWS, supporting the AI specialization.
