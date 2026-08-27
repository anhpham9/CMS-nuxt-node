## Bài 076 — Request Lifecycle

---

### I. Mục tiêu

Sau bài này bạn phải hiểu:

Một Request bắt đầu từ đâu.
Một Request đi qua những thành phần nào.
Mỗi Layer xử lý việc gì.
Response được tạo ra như thế nào.
Business Logic xuất hiện ở đâu.
Transaction mở và đóng ở đâu.
Validation diễn ra ở những bước nào.
II. Request Lifecycle là gì?

Request Lifecycle là:

Toàn bộ hành trình của một HTTP Request từ khi người dùng gửi đi cho đến khi nhận được Response.

Ví dụ:

Người dùng nhấn:

Đăng nhập

hoặc

Tạo bài viết

hoặc

Gửi Contact

Backend sẽ xử lý theo cùng một quy trình.

III. Tổng quan
Browser

↓

Nuxt

↓

HTTPS

↓

Express

↓

Business

↓

PostgreSQL

↓

Business

↓

JSON

↓

Browser
IV. Ví dụ thực tế

Người dùng tạo Contact.

Frontend:

POST /api/public/contact

Body

{
    "name":"Nguyễn Văn A",
    "email":"abc@gmail.com",
    "message":"..."
}

Đây là điểm bắt đầu.

V. Bước 1 — Browser

Người dùng nhấn:

Gửi

Nuxt gọi:

fetch()

↓

REST API

Browser chỉ gửi Request.

Không xử lý Business.

VI. Bước 2 — Express Router

Ví dụ

POST

/api/public/contact

Router chỉ làm:

URL

↓

Controller

Không làm gì khác.

VII. Bước 3 — Middleware

Middleware chạy trước Controller.

Ví dụ.

Request ID

↓

Logging

↓

Rate Limit

↓

JWT

↓

Permission

↓

Validation sơ bộ

Nếu Middleware thất bại.

↓

Dừng Request.

Không vào Controller.

VIII. Bước 4 — Controller

Controller nhận:

req

res

Controller làm:

đọc dữ liệu
tạo DTO
gọi Application Service

Controller không:

Query SQL
Business Logic
Workflow
IX. Bước 5 — DTO

Controller chuyển dữ liệu HTTP thành DTO.

Ví dụ

req.body

↓

CreateContactDTO

Từ thời điểm này.

Business không biết HTTP nữa.

X. Bước 6 — Application Service

Đây là nơi điều phối toàn bộ Use Case.

Ví dụ

Create Contact

Application sẽ:

kiểm tra Business Rule
mở Transaction
gọi Repository
phát Event
gửi Notification
XI. Bước 7 — Domain

Domain xử lý Business Rule.

Ví dụ.

Nếu email bị blacklist

↓

Không được tạo Contact

Hoặc

News phải có Translation

Đây là Business.

XII. Bước 8 — Repository

Application gọi Repository.

Repository:

INSERT

UPDATE

SELECT

DELETE

Repository không biết:

HTTP
JWT
Workflow
XIII. Bước 9 — PostgreSQL

Database thực hiện:

INSERT

hoặc

UPDATE

Sau đó trả dữ liệu.

XIV. Bước 10 — Repository

Repository chuyển dữ liệu Database.

↓

Application.

XV. Bước 11 — Application

Application tiếp tục.

Ví dụ.

Commit Transaction

↓

Publish Event

↓

Notification

↓

Audit Log

↓

Return Result

XVI. Bước 12 — Controller

Controller nhận kết quả.

↓

Tạo Response DTO.

XVII. Bước 13 — Response

Controller trả:

{
    "success":true,
    "data":{}
}

Frontend nhận.

↓

Hiển thị.

XVIII. Sơ đồ hoàn chỉnh
Browser

↓

Nuxt

↓

HTTPS

↓

Router

↓

Middleware

↓

Controller

↓

Request DTO

↓

Application Service

↓

Domain

↓

Repository

↓

PostgreSQL

↓

Repository

↓

Application

↓

Response DTO

↓

Controller

↓

Browser

Đây chính là Request Lifecycle chuẩn.

XIX. Business nằm ở đâu?

Không phải.

Controller

Không phải.

Repository

Mà ở:

Application

↓

Domain
XX. Validation nằm ở đâu?

Có 3 cấp Validation.

Level 1

HTTP Validation

Ví dụ.

Email

bắt buộc

↓

Presentation.

Level 2

DTO Validation

Ví dụ.

String

Max Length

Enum

↓

Application.

Level 3

Business Validation

Ví dụ.

Email

đã tồn tại?

↓

Domain/Application.

---

### XXI. Transaction mở ở đâu?

Không mở trong Repository.

Mà mở:

Application

Ví dụ.

Create Contact

↓

Save Contact

↓

Save Audit

↓

Send Notification

↓

Commit
XXII. Exception xảy ra ở đâu?

Có thể xảy ra ở:

Middleware

↓

Controller

↓

Application

↓

Repository

↓

Database

Cuối cùng sẽ được xử lý bởi:

Global Error Handler.

XXIII. Logging xảy ra ở đâu?

Có nhiều loại Logging.

Request Log

Middleware.

Business Log

Application.

SQL Log

Repository.

Audit Log

Application.

XXIV. Event phát ở đâu?

Ví dụ.

News Published

Application sẽ:

Publish Event

Sau đó:

Notification

Search

Cache

Workflow

sẽ lắng nghe Event.

XXV. Upload xảy ra ở đâu?

Không Upload trong Controller.

Đúng.

Controller

↓

Application

↓

Storage Service

↓

Cloudinary
XXVI. Permission kiểm tra ở đâu?

Không trong Repository.

Không trong Domain.

Mà:

Middleware.

Hoặc.

Application.

Tùy loại Permission.

XXVII. Một Request lớn

Ví dụ.

Create News

Luồng.

Browser

↓

Router

↓

Middleware

↓

Controller

↓

DTO

↓

Application

↓

Validate Business

↓

Upload Image

↓

Repository

↓

Save News

↓

Commit

↓

Event

↓

Notification

↓

Response

Đây là quy trình đầy đủ.

---

### XXVIII. Request và Layer

| Layer          | Vai trò         |
| -------------- | --------------- |
| Presentation   | HTTP            |
| Application    | Use Case        |
| Domain         | Business        |
| Infrastructure | External System |

Request sẽ luôn đi qua các Layer này theo đúng thứ tự.

---

### XXIX. Một Request không phải lúc nào cũng đi qua tất cả

Ví dụ:

GET /health

Có thể:

Controller

↓

Response

Không cần Domain.

Hoặc.

GET /version

Không cần Database.

Điều này hoàn toàn bình thường.

XXX. Request Lifecycle của dự án

Từ nay.

Mọi Module:

News
Contact
Member
Dashboard
Workflow
Notification
Settings
Localization

đều sử dụng cùng một Lifecycle.

Không có Module nào tự tạo quy trình riêng.

XXXI. Sơ đồ cuối cùng
                   Browser
                       │
                       ▼
                    Nuxt App
                       │
                 HTTP Request
                       │
                       ▼
                Express Router
                       │
                       ▼
                  Middleware
                       │
                       ▼
                  Controller
                       │
                       ▼
                 Request DTO
                       │
                       ▼
             Application Service
                       │
          ┌────────────┴────────────┐
          │                         │
          ▼                         ▼
     Domain Rules             Repository
                                        │
                                        ▼
                                   PostgreSQL
                                        │
                                        ▼
                                   Repository
                                        │
                                        ▼
                               Application Service
                                        │
                                        ▼
                                  Response DTO
                                        │
                                        ▼
                                   Controller
                                        │
                                        ▼
                                      Browser
XXXII. Điều chỉnh để phù hợp với dự án

Đến đây mình muốn bổ sung một điểm rất quan trọng.

Ở các sơ đồ trước, mình đặt:

Application

↓

Domain

↓

Repository

để giúp bạn hiểu vai trò của từng Layer.

Tuy nhiên, trong thực tế của dự án này, không phải mọi Use Case đều bắt buộc phải đi qua Domain Service riêng.

Ví dụ:

GET News Detail

chỉ cần:

Application

↓

Repository

là đủ.

Ngược lại:

Publish News

sẽ đi qua:

Application

↓

Domain

↓

Repository

Vì có Business Rule phức tạp.

Do đó, Domain Layer không phải là một "trạm bắt buộc" trong mọi Request. Nó được sử dụng khi có nghiệp vụ cần được đóng gói thành Domain Rule. Điều này giúp kiến trúc vừa sạch vừa không bị "over-engineering".

---

### XXXIII. Checklist

Sau bài này chúng ta đã thống nhất:

✅ Mọi Request đều có một Lifecycle thống nhất.
✅ Controller chỉ điều phối HTTP.
✅ DTO tách HTTP khỏi Business.
✅ Application điều phối Use Case.
✅ Domain xử lý Business Rule khi cần.
✅ Repository chỉ truy cập dữ liệu.
✅ Transaction, Event và Audit thuộc Application.
✅ Không phải Request nào cũng bắt buộc đi qua Domain Layer.

---

### XXXIV. Tổng kết phần mở đầu của Phase 05

Đến đây, chúng ta đã hoàn thành 6 bài nền tảng:

071 — Backend Architecture Overview
072 — Project Folder Structure
073 — Clean Architecture
074 — Layered Architecture
075 — Dependency Rule
076 — Request Lifecycle

Từ bài 077 trở đi, chúng ta sẽ không còn nói về lý thuyết tổng quan nữa, mà sẽ bắt đầu xây dựng từng thành phần của kiến trúc.

Bài tiếp theo là 077 – Module Architecture, nơi chúng ta sẽ trả lời:

"Một Domain như News, Contact hay Member sẽ được tổ chức thành Module như thế nào để vừa tuân thủ Layered Architecture, vừa phù hợp với Modular Monolith?"

Đây là bước chuyển từ kiến trúc tổng thể sang kiến trúc của từng Module, là nền tảng trước khi đi vào Controller, Service và Repository ở các bài sau.

---

### 