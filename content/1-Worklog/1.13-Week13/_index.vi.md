---
title: "Worklog Tuần 13"
date: 2026-12-07
weight: 13
chapter: false
pre: " <b> 1.13. </b> "
---

### MỤC TIÊU TRONG WEEK 13:
- Nâng cao kỹ năng giám sát và xử lý sự cố mạng thông qua VPC Flow Logs và Amazon CloudWatch.
- Thực hành giám sát hạ tầng và trực quan hóa các chỉ số tài nguyên AWS bằng Grafana.
- Tìm hiểu và thực hành tương tác với Foundation Models trên Amazon Bedrock thông qua AWS SDK và Inference APIs.
- Xây dựng nền tảng phát triển ứng dụng Generative AI sử dụng Retrieval-Augmented Generation (RAG) và Amazon Bedrock Knowledge Bases.

**Bối cảnh:** Tiếp tục lộ trình học tập AWS sau khi hoàn thành kỳ thi tại trường, tập trung vào giám sát hạ tầng Cloud và phát triển ứng dụng AI trên AWS. Nội dung Worklog được tổng hợp vào ngày 12/12/2026.

### CÁC ĐẦU VIỆC CỦA WEEK 13:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|:---:|---|:---:|:---:|---|
| **2** | **- Thực hành Lab 31: Giám sát hạ tầng mạng với VPC Flow Logs**<br>+ Giới thiệu VPC Flow Logs<br>+ Chuẩn bị<br>* Chuẩn bị môi trường VPC<br>* Cấu hình quyền IAM<br>+ Tạo VPC Flow Logs<br>+ Gửi dữ liệu Flow Logs đến CloudWatch Logs<br>+ Phân tích lưu lượng ACCEPT và REJECT<br>+ Kiểm tra và xử lý sự cố kết nối mạng<br>+ Dọn dẹp tài nguyên | 07/12/2026 | 07/12/2026 | [Lab 31 Guide](https://000074.awsstudygroup.com/vi/)<br>[VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)<br>[CloudWatch Logs Integration](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-cwl-create-flow-log.html) |
| **3** | **- Thực hành Lab 32: Bắt đầu với Grafana trên AWS**<br>+ Giới thiệu Grafana<br>+ Chuẩn bị<br>* Chuẩn bị môi trường EC2<br>* Cấu hình quyền IAM<br>+ Cài đặt và cấu hình Grafana<br>+ Cấu hình CloudWatch Data Source<br>+ Xây dựng Dashboard giám sát<br>+ Trực quan hóa các chỉ số tài nguyên AWS<br>+ Dọn dẹp tài nguyên | 08/12/2026 | 08/12/2026 | [Lab 32 Guide](https://000029.awsstudygroup.com/vi/)<br>[Grafana CloudWatch Data Source](https://grafana.com/docs/grafana/latest/datasources/aws-cloudwatch/) |
| **4** | **- Thực hành Lab 34: Amazon Bedrock – Inference APIs**<br>+ Giới thiệu Foundation Models<br>+ Chuẩn bị<br>* Thiết lập môi trường Python và AWS SDK<br>* Kiểm tra quyền IAM và khả năng truy cập mô hình<br>+ Tương tác với Amazon Bedrock Runtime<br>* InvokeModel API<br>* Converse API<br>+ Cấu hình các tham số Inference<br>* Temperature<br>* Top P<br>* Số lượng output token tối đa<br>+ Phân tích phản hồi của mô hình | 09/12/2026 | 09/12/2026 | [Amazon Bedrock Workshop](https://github.com/aws-samples/amazon-bedrock-workshop)<br>[Inference APIs](https://github.com/aws-samples/amazon-bedrock-workshop/tree/main/01_Inference_APIs)<br>[Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) |
| **5** | **- Thực hành Lab 35: Amazon Bedrock – Knowledge Bases and RAG**<br>+ Giới thiệu Retrieval-Augmented Generation<br>+ Chuẩn bị<br>* Chuẩn bị tài liệu nguồn<br>* Cấu hình nguồn dữ liệu Amazon S3<br>* Cấu hình quyền IAM<br>+ Lựa chọn Embedding Model<br>+ Cấu hình Vector Store<br>+ Tạo Amazon Bedrock Knowledge Base<br>+ Đồng bộ nguồn dữ liệu | 10/12/2026 | 10/12/2026 | [Amazon Bedrock Workshop](https://github.com/aws-samples/amazon-bedrock-workshop)<br>[Knowledge Bases and RAG](https://github.com/aws-samples/amazon-bedrock-workshop/tree/main/02_Knowledge_Bases_and_RAG) |
| **6** | **- Tiếp tục Lab 35: Amazon Bedrock – Knowledge Bases and RAG**<br>+ Truy vấn Knowledge Base<br>* Retrieve API<br>* RetrieveAndGenerate API<br>+ Phân tích tài liệu được truy xuất và câu trả lời được sinh ra<br>+ Kiểm tra nguồn tham chiếu<br>+ So sánh phản hồi khi có và không có ngữ cảnh truy xuất<br>+ Dọn dẹp tài nguyên | 11/12/2026 | 11/12/2026 | [Knowledge Bases and RAG](https://github.com/aws-samples/amazon-bedrock-workshop/tree/main/02_Knowledge_Bases_and_RAG)<br>[Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html) |

### THÀNH TỰU ĐẠT ĐƯỢC TRONG WEEK 13:

1. Hoàn thành Lab 31: Thực hành cấu hình VPC Flow Logs, tích hợp Amazon CloudWatch Logs và phân tích lưu lượng mạng để hỗ trợ giám sát và xử lý sự cố kết nối.
2. Hoàn thành Lab 32: Thực hành thiết lập Grafana trên Amazon EC2, tích hợp CloudWatch Data Source và xây dựng Dashboard trực quan hóa các chỉ số tài nguyên AWS.
3. Hoàn thành Lab 34: Nắm được quy trình tương tác với Foundation Models trên Amazon Bedrock thông qua Python, AWS SDK, InvokeModel API và Converse API.
4. Hoàn thành Lab 35: Thực hành xây dựng ứng dụng RAG sử dụng Amazon Bedrock Knowledge Bases, bao gồm chuẩn bị dữ liệu, Embedding, lưu trữ vector, truy xuất thông tin và sinh câu trả lời dựa trên ngữ cảnh.
5. Củng cố kiến thức về Cloud Monitoring và mở rộng kỹ năng phát triển ứng dụng Generative AI trên AWS, phù hợp với định hướng chuyên ngành AI.
