# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS · CLI (CloudFormation + AWS CLI qua `./aws/lab.sh deploy v1`) |
| Tên lab và Region | `day16-dungnt`, `us-east-1` |
| Release, provider và model | `v1`, `gemini`, `gemini-3.5-flash-lite` |
| Image digest | `sha256:78fed413358a06c3a53fece6bad4c75e35d9fc88fa0f711414fd1d7bf3797667` |

## Deploy và kiểm chứng API

- Dòng xác nhận deploy từ `./aws/lab.sh deploy v1`:

```text
Successfully created/updated stack - day16-dungnt
Deployed v1 (sha256:78fed413358a06c3a53fece6bad4c75e35d9fc88fa0f711414fd1d7bf3797667). Run aws/lab.sh endpoint to get the task URL.
```

- Endpoint của task Fargate (`./aws/lab.sh endpoint`): `http://32.197.64.191:8080`
- Kết quả `./aws/lab.sh verify`:

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.5-flash-lite", "provider": "gemini", "request_id": "5a541c74d6d04206a641e50d1c91e142", "reply": "Theo ghi chú Day 16, việc triển khai chatbot trên cloud (AWS) gồm các bước chính sau:\n\n1. **Lưu trữ Image:** Đẩy Docker image của chatbot lên **ECR** (Elastic Container Registry).\n2. **Cấu hình & Lên lịch:** Sử dụng **ECS** (Elastic Container Service) để tạo task definition và quản lý/lên lịch cho dịch vụ (service) của chatbot.\n3. **Cung cấp tài nguyên tính toán:** Sử dụng **Fargate** để chạy container mà không cần quản lý máy chủ ảo (serverless compute).\n4. **Giám sát:** Thu thập logs hoạt động của chatbot thông qua **CloudWatch**."}
```

## Đối chiếu log

Log lấy từ CloudWatch Log Group `/ecs/day16-dungnt` bằng lệnh `./aws/lab.sh logs`:

```text
2026-11-30T10:19:28.057000+00:00 ecs/chatbot/88d433b37b0549aa8bca29b8ce86fc2e INFO:     agent_ready version=v1 provider=gemini model=gemini-3.5-flash-lite
2026-11-30T10:21:17.465000+00:00 ecs/chatbot/88d433b37b0549aa8bca29b8ce86fc2e INFO:     203.205.17.217:59146 - "GET /healthz HTTP/1.1" 200 OK
2026-11-30T10:21:18.012000+00:00 ecs/chatbot/88d433b37b0549aa8bca29b8ce86fc2e INFO:     203.205.17.217:54468 - "GET /version HTTP/1.1" 200 OK
2026-11-30T10:21:22.149000+00:00 ecs/chatbot/88d433b37b0549aa8bca29b8ce86fc2e INFO:     chat_ok request_id=5a541c74d6d04206a641e50d1c91e142 version=v1 latency_ms=3602 tool_calls=1
2026-11-30T10:21:22.150000+00:00 ecs/chatbot/88d433b37b0549aa8bca29b8ce86fc2e INFO:     203.205.17.217:27986 - "POST /chat HTTP/1.1" 200 OK
```

- `request_id` khớp giữa `DAY16_SMOKE` và dòng `chat_ok` trên CloudWatch: `5a541c74d6d04206a641e50d1c91e142`
- `version` (release): `v1`
- `latency_ms`: `3602`
- `tool_calls`: `1` (agent đã gọi tool `lookup_lab_topic` trước khi trả lời)

## Danh tính, đường request và secret

- **Danh tính triển khai (Deploy identity):** IAM User cá nhân `day16-cli-demo` dùng qua AWS CLI profile `day16-personal`, có quyền tạo secret trên AWS Secrets Manager, tạo/cập nhật CloudFormation stack (`day16-dungnt`), push Docker image lên ECR, đọc thông tin mạng/ECS và xem CloudWatch Logs.
- **Danh tính runtime (Runtime identity):** ECS Task Execution Role (`TaskExecutionRole`, trust policy cho `ecs-tasks.amazonaws.com` kèm điều kiện `aws:SourceAccount`) cấp quyền tối thiểu để kéo image từ đúng ECR repository của stack (`ecr:GetAuthorizationToken` kết hợp quyền pull giới hạn theo repository ARN), ghi log vào log stream trong `/ecs/day16-dungnt` (`logs:CreateLogStream`, `logs:PutLogEvents`), và đọc đúng ARN của secret chứa key trên AWS Secrets Manager (`secretsmanager:GetSecretValue`). Container không gắn ECS Task Role vì mã chatbot chỉ gọi Gemini API qua HTTPS, không gọi API nào của AWS lúc runtime.
- **Đường request tới container:** Yêu cầu từ máy học viên đi qua Internet → Internet Gateway của VPC (`10.16.0.0/16`) → Public Subnet (`10.16.1.0/24` hoặc `10.16.2.0/24`) → Security Group `ChatbotSecurityGroup` (chỉ mở inbound TCP `8080` từ IPv4 `/32` của học viên; outbound chỉ mở TCP `443` tới `0.0.0.0/0`) → Public IPv4 gắn trên ENI (`awsvpc`) của ECS Fargate task → container `chatbot` (FastAPI/Uvicorn lắng nghe cổng `8080`). Container gọi outbound HTTPS (`443`) tới Gemini API để sinh phản hồi và gửi stdout/stderr về CloudWatch Logs (`/ecs/day16-dungnt`) qua driver `awslogs`.
- **Cách runtime nhận secret:** Lệnh `./aws/lab.sh create-secret` đọc `LLM_API_KEY` từ `.env` cục bộ và lưu lên AWS Secrets Manager (`day16/day16-dungnt/llm-api-key/gemini`), không nhúng key vào Docker image hay log ứng dụng. Khi khởi chạy task, ECS sử dụng `TaskExecutionRole` để đọc secret từ Secrets Manager và inject giá trị vào biến môi trường `LLM_API_KEY` qua trường `Secrets` của Task Definition.

## Dọn tài nguyên

- Lệnh thu hồi stack CloudFormation (chạy tại gốc repo với `LAB_NAME=day16-dungnt`, `AWS_REGION=us-east-1`):

```bash
./aws/lab.sh destroy
```

- Kết quả xác nhận thu hồi stack:

```text
cleanup_ok lab=day16-dungnt
```

- Lệnh xóa secret đã tạo trên AWS Secrets Manager:

```bash
aws secretsmanager delete-secret --region us-east-1 \
  --secret-id "day16/day16-dungnt/llm-api-key/gemini" \
  --force-delete-without-recovery
```

- Kiểm tra lại trên AWS sau khi dọn:
  - `aws cloudformation describe-stacks --region us-east-1 --stack-name day16-dungnt` báo `Stack with id day16-dungnt does not exist`.
  - `aws ssm describe-parameters --region us-east-1 --parameter-filters "Key=Name,Option=BeginsWith,Values=/day16/"` trả về `[]`.
  - `aws secretsmanager list-secrets --region us-east-1` trả về `[]`.

## Phần tự chọn hoặc lỗi còn gặp

- **Mạng dual-WAN khi verify:** Máy chạy lab có 2 IPv4 công cộng đi ra ngoài (`14.238.145.227` và `203.205.17.217`). Lần đầu chạy thủ công trước đó gặp `URLError` (timeout) do Security Group chỉ cho phép IPv4 lúc chạy `deploy` trong khi kết nối tới cổng `8080` đi qua IPv4 còn lại. Trong lượt chạy hoàn chỉnh này, đã mở thêm inbound TCP `8080` cho IPv4 `/32` thứ hai (`14.238.145.227/32`) trên `ChatbotSecurityGroup`, sau đó `./aws/lab.sh verify` thành công ngay và toàn bộ Security Group đã được xóa sạch khi chạy `./aws/lab.sh destroy`.
