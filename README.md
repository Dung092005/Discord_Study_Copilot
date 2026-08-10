# Discord Study Copilot

> **Discord Study Copilot là một bot Discord cá nhân của Nguyễn Tiến Dũng.** Bot đọc và tóm tắt các tin nhắn bị bỏ lỡ, tìm lại câu hỏi tương tự, nhận diện deadline, tạo task và gửi nhắc việc qua DM.

Bot phù hợp với server học tập hoặc nhóm làm việc có nhiều thông báo mỗi ngày.

## Bot làm được gì?

- **Smart Catch-up:** đọc message mới, lọc noise và gửi bản tóm tắt có ưu tiên cùng link nguồn.
- **Tìm câu hỏi tương tự:** tìm trong Discord Forum bằng keyword search và semantic search.
- **Quản lý deadline:** phát hiện deadline, cho người dùng xác nhận, cập nhật thay đổi hoặc hủy deadline.
- **Nhắc việc cá nhân:** tạo task, chia task thành các bước, tính rủi ro và nhắc trước 24 giờ, 3 giờ và 1 giờ.
- **Thiết lập server:** admin chọn source channel, destination channel và channel hỏi đáp trực tiếp bằng Discord picker.

**Tác giả:** Nguyễn Tiến Dũng

**Công nghệ:** Python 3.12 · Discord · PostgreSQL 17 · pgvector · Docker Compose

## Architecture đơn giản

~~~mermaid
flowchart LR
    USER["Thành viên / Admin"]
    DISCORD["Discord"]
    BOT["Discord Study Copilot"]
    SERVICES["Services\nbusiness logic"]
    AI["AI Provider\nOpenAI hoặc Local"]
    DB[("PostgreSQL\n+ pgvector")]

    USER <--> DISCORD
    DISCORD <--> BOT
    BOT --> SERVICES
    SERVICES --> AI
    SERVICES --> DB
    SERVICES --> BOT

    classDef user fill:#EEF2FF,stroke:#6366F1,color:#1E1B4B,stroke-width:2px
    classDef bot fill:#ECFEFF,stroke:#0891B2,color:#164E63,stroke-width:2px
    classDef service fill:#F0FDF4,stroke:#16A34A,color:#14532D,stroke-width:2px
    classDef infra fill:#FFF7ED,stroke:#EA580C,color:#7C2D12,stroke-width:2px

    class USER,DISCORD user
    class BOT bot
    class SERVICES service
    class AI,DB infra
~~~

Cách đọc sơ đồ:

1. Người dùng gửi command hoặc message trong Discord.
2. Bot nhận sự kiện và chuyển việc cần xử lý cho service tương ứng.
3. Service áp dụng business rules, gọi AI khi cần và đọc/ghi PostgreSQL.
4. Bot trả summary, kết quả tìm kiếm, confirmation card, task hoặc DM reminder về Discord.

| Thành phần | Vai trò |
| --- | --- |
| Discord adapter | Nhận command/event, kiểm tra quyền và format phản hồi |
| Services | Xử lý catch-up, tìm kiếm, deadline, task và reminder |
| AI Provider | Tóm tắt, trích xuất thông tin, lập kế hoạch và tạo embedding |
| PostgreSQL + pgvector | Lưu trạng thái, lịch sử, task, deadline và chỉ mục tìm kiếm |

Nguyên tắc code: **Cog không tự viết SQL; Service không format Discord; Repository không tự gọi OpenAI.**

## Các tính năng hoạt động như thế nào?

### Smart Catch-up

Khi có message mới trong source channel:

1. Bot đọc từ message cuối đã xử lý.
2. Message Collector loại bot, message rỗng và nội dung không có giá trị.
3. AI extractor phân loại nội dung: deadline, thông báo, đổi phòng, tài liệu, câu hỏi, đồ thất lạc...
4. Rule-based policy lọc tin đồn, câu hỏi tu từ, thông tin lặp và nội dung chưa đủ chắc chắn.
5. Hệ thống đối chiếu các information item gần đây để tìm quan hệ giữa những tin nhắn khác nhau.
6. Nếu bật BRIEFING_VERIFY, verifier đọc lại message gốc trước khi chấp nhận kết quả.
7. Bot lưu kết quả và gửi bản tin kèm tên người gửi, độ ưu tiên và Discord jump URL.

~~~text
/catchup hours:4
/scan_now
~~~

Bot cũng tự quét theo SCAN_INTERVAL_HOURS.

### Tìm câu hỏi tương tự

Khi người dùng chạy /ask_before, bot:

1. Chuẩn hóa tiếng Việt và tách token.
2. Chạy BM25 để tìm câu hỏi có từ khóa giống nhau.
3. Chạy pgvector để tìm câu hỏi có ý nghĩa tương đồng.
4. Dùng Reciprocal Rank Fusion để hợp nhất hai danh sách kết quả.
5. Trả tối đa 3 câu hỏi cùng người gửi, thời gian và link mở đúng bài viết.

~~~text
/ask_before question:"Tìm lại slide buổi học ở đâu?"
/qa_reindex limit:2000
~~~

Embedding mặc định dùng text-embedding-3-small với 1.536 chiều. Tham số RRF và ngưỡng similarity được cấu hình trong .env.

### Deadline và task

Deadline không được tự động bật nhắc ngay khi AI phát hiện. Luồng xử lý là:

~~~text
message deadline
    ↓
extract + kiểm tra thay đổi
    ↓
confirmation card
    ↓
người dùng xác nhận
    ↓
user deadline + task + reminder
~~~

Lệnh chính:

~~~text
/deadlines
/today
/plan task_id:12
/task_done task_id:12
~~~

Deadline mơ hồ sẽ được đánh dấu cần xác minh. Deadline được cập nhật sẽ yêu cầu xác nhận lại; deadline bị hủy sẽ hủy task liên quan.

### Thiết lập server

Admin chạy:

~~~text
/setup
  source:      channel bot cần quét
  destination: channel nhận bản tin
  qa:          Forum hoặc Text Channel hỏi đáp

/setup_show
~~~

Cấu hình được lưu theo guild_id. Các biến channel ID trong .env chỉ dùng để bootstrap nếu server chưa có cấu hình.

## Cấu trúc source code

~~~text
app/
├── bot/
│   ├── client.py              # Discord client và lifecycle
│   ├── cogs/                  # command/event adapters
│   └── views.py               # confirmation buttons
├── services/
│   ├── briefing_service.py   # catch-up và relation matching
│   ├── qa_search_service.py  # hybrid search
│   ├── deadline_service.py   # deadline workflow
│   ├── task_service.py       # task, plan và risk
│   ├── reminder_service.py   # DM reminder
│   └── llm/                  # OpenAI hoặc local provider
├── repositories/             # PostgreSQL access layer
├── models/                   # domain models
├── migrations/               # schema versioning
└── prompts/                 # prompt tách khỏi Python

evals/                        # retrieval và relation benchmark
tests/                        # unit và integration tests
~~~

## Chạy local

### Yêu cầu

- Docker Desktop và Docker Compose V2.
- Discord bot token với Message Content Intent.
- OpenAI API key nếu dùng LLM_PROVIDER=openai.

### Cấu hình

~~~powershell
Copy-Item .env.example .env
~~~

Điền tối thiểu:

~~~env
DISCORD_TOKEN=...
OPENAI_API_KEY=...
DATABASE_URL=postgresql://discord_copilot:change_me_local_only@localhost:5433/discord_copilot
BOT_TIMEZONE=Asia/Ho_Chi_Minh
~~~

Một số biến quan trọng:

| Biến | Mặc định | Ý nghĩa |
| --- | --- | --- |
| OPENAI_MODEL | gpt-4o-mini | Model tóm tắt, extraction và planning |
| OPENAI_EMBEDDING_MODEL | text-embedding-3-small | Model tạo vector |
| BRIEFING_VERIFY | true | Bật verifier độc lập |
| SCAN_INTERVAL_HOURS | 2 | Chu kỳ catch-up tự động |
| QA_RRF_K | 60 | Hằng số của RRF |
| QA_CANDIDATE_LIMIT | 20 | Candidate từ mỗi retriever |

### Khởi động

~~~powershell
docker compose up -d --build
docker compose ps
docker compose logs -f bot
~~~

Sau khi bot online:

~~~text
/setup
/qa_reindex limit:2000
/setup_show
~~~

PostgreSQL chạy trong Docker volume. Dừng bot nhưng giữ dữ liệu bằng:

~~~powershell
docker compose down
~~~

Chỉ dùng docker compose down -v khi muốn xóa database local.

## Kiểm thử

~~~powershell
docker compose --profile test run --rm --build test
~~~

Test bao phủ deadline workflow, briefing cache, verifier fallback, chống lặp thông tin, Forum indexing, BM25/RRF và task planning.

Live eval:

~~~powershell
python -m evals.qa_retrieval
python -m evals.relation_50
~~~

evals.qa_retrieval có thể phát sinh chi phí OpenAI API.

## Bảo mật và vận hành

- Không commit .env, token hoặc API key.
- PostgreSQL chỉ bind vào 127.0.0.1 ở máy host.
- Discord OAuth scopes: bot, applications.commands.
- Cần bật Message Content Intent.
- Xem log: docker compose logs -f bot.
- Restart bot: docker compose restart bot.
- Build lại: docker compose up -d --build --force-recreate bot.

## Tác giả

Nguyễn Tiến Dũng
