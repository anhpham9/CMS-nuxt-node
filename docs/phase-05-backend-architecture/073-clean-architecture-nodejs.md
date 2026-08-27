## Bài 073 — Clean Architecture (Node.js)

---

### I. Mục tiêu

Sau bài này bạn phải trả lời được:

Clean Architecture là gì?
Vì sao phải dùng Clean Architecture?
Clean Architecture khác MVC như thế nào?
Clean Architecture khác Layered Architecture ra sao?
Express có áp dụng được không?
Backend của chúng ta sẽ áp dụng ở mức nào?
II. Clean Architecture là gì?

Clean Architecture là kiến trúc phần mềm được giới thiệu bởi Robert C. Martin (Uncle Bob).

Mục tiêu:

Business không phụ thuộc Framework.

Hay nói cách khác:

Business

KHÔNG phụ thuộc

Express
Sequelize
Cloudinary
PostgreSQL
Redis
JWT

Business mới là trung tâm.

III. Vấn đề của nhiều dự án Express

Nhiều dự án có dạng:

Controller

↓

SQL

↓

Response

Ví dụ

async function createNews(req, res) {

   await sequelize.query(...)

   res.json(...)

}

Business Logic

↓

Controller

↓

SQL

↓

Framework

bị trộn lẫn.

IV. Nếu đổi Framework thì sao?

Giả sử hôm nay:

Express

Ngày mai:

Fastify

Nếu Business nằm trong Controller.

Bạn sẽ phải sửa:

Controller
SQL
Validation
Upload
Permission

gần như toàn bộ.

V. Clean Architecture giải quyết điều gì?

Clean Architecture đặt Business vào giữa.

                 Business

         không phụ thuộc ai

Framework

Database

HTTP

Storage

Email

Ngược lại:

Framework phải phụ thuộc Business.

VI. Ý tưởng cốt lõi

Clean Architecture có một quy tắc nổi tiếng:

Dependencies point inward.

Mọi phụ thuộc đều hướng vào trung tâm.

VII. Sơ đồ Clean Architecture
                 +----------------------+
                 |  Framework & Driver  |
                 +----------▲-----------+
                            │
                 +----------▲-----------+
                 | Interface Adapter    |
                 +----------▲-----------+
                            │
                 +----------▲-----------+
                 | Use Cases            |
                 +----------▲-----------+
                            │
                 +----------▲-----------+
                 | Entities             |
                 +----------------------+

Càng vào trong:

Business càng thuần.

VIII. Ý nghĩa từng vòng
Entities

Chứa:

Business Rule cốt lõi.

Ví dụ:

News

Page

Contact

Member

Không biết:

Express

Database

JSON

HTTP

Use Cases

Là nghiệp vụ.

Ví dụ

Publish News

Approve Contact

Login

Reset Password

Đây là trái tim hệ thống.

Interface Adapter

Chuyển đổi dữ liệu.

Ví dụ

DTO

Mapper

Repository Interface

Controller
Framework

Lớp ngoài cùng.

Ví dụ

Express

PostgreSQL

Cloudinary

JWT

Redis

Framework hoàn toàn có thể thay đổi.

IX. Trong Node.js sẽ như thế nào?

Chúng ta sẽ không copy nguyên sơ đồ của Uncle Bob.

Thay vào đó:

Presentation

↓

Application

↓

Domain

↓

Infrastructure

Đây là biến thể rất phổ biến.

X. Mapping sang Backend của chúng ta

Clean Architecture

↓

Backend

Presentation Layer

↓

Application Layer

↓

Domain Layer

↓

Infrastructure Layer

Đây chính là kiến trúc chúng ta sẽ học.

XI. Layer nào biết Layer nào?
Presentation

↓

Application

↓

Domain

↓

Infrastructure

Chiều gọi:

Presentation

↓

Application

↓

Domain

↓

Repository

↓

PostgreSQL

XII. Business ở đâu?

Business Rule luôn nằm ở:

Application

hoặc

Domain

Không nằm ở:

Controller

Không nằm ở:

Repository
XIII. Ví dụ

Sai

Controller

↓

Validate

↓

Upload

↓

Insert DB

↓

Notification

↓

Workflow

Controller quá nhiều việc.

Đúng

Controller

↓

Application Service

↓

Domain

↓

Repository
XIV. Repository không phải Business

Repository chỉ:

SELECT

INSERT

UPDATE

DELETE

Không xử lý:

Approve

Publish

Workflow

Permission
XV. Controller không phải Business

Controller chỉ:

Receive Request

↓

Call Service

↓

Return Response

Không làm:

SQL

Workflow

Notification

Business Rule
XVI. Vì sao Business phải độc lập?

Ví dụ

Hôm nay

Cloudinary

Mai

AWS S3

Nếu Business phụ thuộc Cloudinary.

↓

Toàn bộ Service phải sửa.

Nếu Business chỉ biết:

StorageService

↓

Không cần sửa Business.

XVII. MVC khác Clean Architecture

MVC

Controller

↓

Model

↓

Database

Business thường nằm trong:

Controller

hoặc

Model.

Clean Architecture

Controller

↓

Application

↓

Domain

↓

Repository

Business được tách riêng.

---

### XVIII. Layered Architecture khác Clean Architecture

Layered Architecture trả lời:

Chia Layer như thế nào?

Ví dụ

Controller

↓

Service

↓

Repository

Clean Architecture trả lời:

Business phải nằm ở đâu?

Đây là hai khái niệm bổ sung cho nhau, không loại trừ nhau.

Trong dự án này, chúng ta sẽ dùng:

Layered Architecture để tổ chức các tầng.
Clean Architecture để xác định hướng phụ thuộc và vị trí của Business Logic.
XIX. Express có áp dụng được không?

Hoàn toàn có.

Express chỉ là:

HTTP Framework

Không ảnh hưởng tới:

Business

↓

Domain

↓

Application

XX. NestJS có phải Clean Architecture không?

Không.

NestJS chỉ cung cấp:

Controller

Service

Module

DI

Bạn vẫn có thể:

viết rất sạch
hoặc viết rất tệ.

Framework không quyết định Architecture.

---

### XXI. Backend của chúng ta

Kiến trúc mục tiêu:

HTTP

↓

Router

↓

Middleware

↓

Controller

↓

Application Service

↓

Domain

↓

Repository

↓

PostgreSQL

Business luôn nằm ở giữa.

---

### XXII. Lợi ích

Sau vài năm.

Nếu đổi:

Database

↓

Không ảnh hưởng Business.

Đổi

Storage

↓

Không ảnh hưởng Business.

Đổi

Framework

↓

Không ảnh hưởng Business.

Đổi

REST

↓

GraphQL

↓

Business vẫn giữ nguyên.

---

### XXIII. Những nguyên tắc quan trọng

Business không biết:

Express
Sequelize
PostgreSQL
Cloudinary
Redis
JWT

Business chỉ biết:

News
Contact
Member
Workflow
Permission

---

### XXIV. Kiến trúc chúng ta sẽ xây
                 Client
                    │
                    ▼
              Presentation
                    │
                    ▼
              Application
                    │
                    ▼
                 Domain
                    │
                    ▼
             Infrastructure
                    │
                    ▼
               PostgreSQL

Đây sẽ là kiến trúc xuyên suốt toàn bộ Backend.

---

### XXV. Những gì chưa học

Trong bài này chúng ta mới thống nhất tư tưởng.

Chưa đi sâu vào:

Presentation Layer
Application Layer
Domain Layer
Infrastructure Layer

Các bài tiếp theo sẽ lần lượt phân tích từng phần.

---

### XXVI. Checklist

Sau bài này, chúng ta đã thống nhất:

✅ Clean Architecture là một nguyên lý thiết kế, không phải Framework.
✅ Business phải độc lập với Framework và công nghệ.
✅ Express hoàn toàn có thể áp dụng Clean Architecture.
✅ Chúng ta sẽ kết hợp Clean Architecture với Layered Architecture.
✅ Business Logic sẽ nằm ở Application Layer và Domain Layer.
✅ Controller và Repository không chứa nghiệp vụ.

---

### XXVII. Một điều mình muốn bổ sung

Đến đây mình muốn bổ sung một góc nhìn thực tế để tránh hiểu lầm khi áp dụng.

Nhiều tài liệu về Clean Architecture minh họa bằng sơ đồ các vòng tròn (Entities → Use Cases → Interface Adapters → Frameworks & Drivers). Với một dự án Java hoặc .NET lớn, người ta có thể tách mỗi vòng thành một project riêng.

**Đối với dự án Node.js/Express của bạn, mình không khuyến nghị làm như vậy.**

Chúng ta sẽ áp dụng tư tưởng của Clean Architecture, nhưng tổ chức theo Modular Monolith với các Layer rõ ràng. Điều này vừa giữ được tính sạch của kiến trúc, vừa tránh việc tạo quá nhiều abstraction không cần thiết.

Nói ngắn gọn:

Chúng ta không "copy" Clean Architecture.
Chúng ta áp dụng đúng những nguyên lý cốt lõi của Clean Architecture để xây dựng một Backend Node.js thực tế, dễ bảo trì và phù hợp với quy mô CMS Enterprise.

Đó cũng là lý do ngay bài tiếp theo (074 – Layered Architecture) chúng ta sẽ học cách chuyển những nguyên lý này thành cấu trúc Layer cụ thể có thể triển khai ngay trong dự án.

---

### 