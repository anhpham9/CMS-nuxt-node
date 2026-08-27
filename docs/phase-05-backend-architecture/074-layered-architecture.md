## Bài 074 — Layered Architecture

---

### I. Mục tiêu

Sau bài này bạn phải hiểu:

Layer là gì?
Vì sao phải chia Layer?
Layer nào chịu trách nhiệm gì?
Layer nào được phép gọi Layer nào?
Kiến trúc Backend của dự án sẽ được chia như thế nào?
II. Layer là gì?

Layer (Tầng) là cách chia hệ thống thành các phần có trách nhiệm riêng biệt.

Thay vì viết tất cả trong một file:

Controller

↓

SQL

↓

Business

↓

Validation

↓

Response

ta chia thành nhiều Layer.

Mỗi Layer chỉ làm một nhóm công việc.

III. Vì sao phải chia Layer?

Nếu không chia Layer:

Controller

3000 dòng

Controller sẽ chứa:

SQL
Validate
Upload
Workflow
Notification
Business
Mapping
Response

Sau một thời gian gần như không thể bảo trì.

IV. Kiến trúc Layer của dự án

Chúng ta thống nhất sử dụng 4 Layer chính.

Presentation Layer

↓

Application Layer

↓

Domain Layer

↓

Infrastructure Layer

Đây sẽ là kiến trúc xuyên suốt toàn bộ Backend.

V. Tổng quan
Browser

↓

Presentation

↓

Application

↓

Domain

↓

Infrastructure

↓

PostgreSQL
VI. Presentation Layer

Đây là lớp giao tiếp với bên ngoài.

Bao gồm:

Router
Controller
Request DTO
Response DTO
HTTP Status
API Response

Nhiệm vụ:

nhận Request
gọi Application
trả Response

Không xử lý Business.

Ví dụ

POST /api/news

↓

Controller

↓

Application Service

VII. Application Layer

Đây là nơi điều phối Use Case.

Ví dụ

Publish News

Application sẽ:

gọi Domain
gọi Repository
mở Transaction
phát Event

Application biết:

Business Flow

Nhưng không biết:

SQL chi tiết
Express
Cloudinary API
VIII. Domain Layer

Đây là trung tâm của hệ thống.

Chứa:

Business Rule
Entity
Domain Service
Specification
Policy

Ví dụ

Một News chỉ được Publish nếu:

Status = Draft

và

Có ít nhất một bản dịch.

Đây là Business Rule.

Không phải SQL.

IX. Infrastructure Layer

Đây là Layer làm việc với bên ngoài.

Ví dụ:

PostgreSQL
Cloudinary
Redis
SMTP
File System

Repository Implementation cũng nằm ở đây.

X. Hình ảnh tổng quan
                Client
                   │
                   ▼
         Presentation Layer
                   │
                   ▼
         Application Layer
                   │
                   ▼
            Domain Layer
                   │
                   ▼
       Infrastructure Layer
                   │
                   ▼
            External Systems

---

### XI. Trách nhiệm của từng Layer

| Layer          | Trách nhiệm         |
| -------------- | ------------------- |
| Presentation   | HTTP                |
| Application    | Use Case            |
| Domain         | Business Rule       |
| Infrastructure | Công nghệ bên ngoài |

---

### XII. Layer không được làm gì?
Presentation

Không được:

SQL
Upload
Business
Workflow
Application

Không được:

parse HTTP
đọc req.body
trả res.json()
Domain

Không được:

query Database
gọi Cloudinary SDK
gửi Email
đọc Environment
Infrastructure

Không được:

quyết định Business Rule
XIII. Ví dụ

Sai

Controller

↓

INSERT

↓

Send Mail

↓

Upload

↓

Workflow

↓

Response

Đúng

Controller

↓

Application

↓

Repository

↓

Cloudinary

↓

Notification
XIV. Vì sao Business không nằm ở Repository?

Ví dụ

Publish News

Business là:

Status phải Draft

Không phải:

UPDATE news
SET status='published'

Repository chỉ biết UPDATE.

Business nằm ở Application hoặc Domain.

XV. Vì sao Business không nằm ở Controller?

Controller là HTTP.

Mai đổi sang:

GraphQL

↓

Business vẫn giữ nguyên.

Nếu Business nằm Controller.

↓

Phải viết lại.

XVI. Mỗi Layer chỉ biết Layer gần nhất

Đây là quy tắc cực kỳ quan trọng.

Presentation

↓

Application

↓

Domain

↓

Infrastructure

Presentation

không gọi Repository.

Application

không gọi PostgreSQL trực tiếp.

Domain

không gọi Express.

XVII. Dependency Direction

Luôn đi xuống.

Presentation

↓

Application

↓

Domain

↓

Infrastructure

Không đi ngược.

XVIII. Một Request

Ví dụ:

POST

/news

Luồng xử lý:

Router

↓

Controller

↓

Application

↓

Domain

↓

Repository

↓

PostgreSQL

Sau đó:

Repository

↓

Application

↓

Controller

↓

Response
XIX. Tại sao Domain ở giữa?

Vì Domain là thứ ít thay đổi nhất.

Ví dụ.

Mai đổi

Express

↓

Fastify

Không đổi Domain.

Mai đổi

Cloudinary

↓

AWS S3

Không đổi Domain.

Mai đổi

REST

↓

GraphQL

Không đổi Domain.

XX. Layer có được bỏ qua không?

Có.

Ví dụ

Presentation

↓

Application

↓

Repository

Nếu:

Business cực kỳ đơn giản.

Nhưng không khuyến nghị trong dự án này.

XXI. Layer có được thêm không?

Có.

Ví dụ

Presentation

↓

Application

↓

Workflow

↓

Domain

↓

Infrastructure

Hoặc

Presentation

↓

Application

↓

Search

↓

Infrastructure

Nhưng chỉ khi thật sự cần.

XXII. Modular Monolith

Mỗi Module đều có các Layer giống nhau.

Ví dụ

News

Presentation

Application

Domain

Infrastructure
Contact

Presentation

Application

Domain

Infrastructure

Điều này giúp tất cả Module thống nhất.

XXIII. Sai lầm phổ biến
Sai lầm 1

Repository gọi Controller.

Không bao giờ.

Sai lầm 2

Controller gọi SQL.

Không nên.

Sai lầm 3

Domain gọi Cloudinary.

Sai.

Sai lầm 4

Application đọc req.body.

Sai.

XXIV. Layer và Folder

Layer

không phải

Folder.

Ví dụ.

Layer:

Application

Sau này có thể chứa:

application/

services/

dto/

mapper/

Một Layer có thể gồm nhiều thư mục.

XXV. Layer và Module

Đây là điểm rất nhiều người nhầm.

Layer là:

Presentation

Application

Domain

Infrastructure

Module là:

News

Contact

Member

Page

Hai khái niệm này vuông góc với nhau.

Có hai cách tổ chức:

Cách 1: Layer trước (layer-first)
src/
├── controllers/
├── services/
├── repositories/
├── domains/
Cách 2: Module trước (module-first)
src/
├── news/
│   ├── presentation/
│   ├── application/
│   ├── domain/
│   └── infrastructure/
├── contact/
│   ├── presentation/
│   ├── application/
│   ├── domain/
│   └── infrastructure/

Dự án của chúng ta sẽ chọn cách thứ hai vì phù hợp với Modular Monolith và dễ mở rộng khi số lượng Domain tăng lên.

---

### XXVI. Kiến trúc cuối cùng của dự án

Sau khi hoàn thành Phase 05, Backend sẽ có tư duy như sau:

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
                 Cloudinary
                    Redis

Lưu ý rằng Redis, Cloudinary, Email... sẽ chỉ xuất hiện ở Layer Infrastructure, dù chúng ta sẽ học chi tiết chúng ở Phase 06.

---

### XXVII. Checklist

Sau bài này chúng ta đã thống nhất:

✅ Backend sử dụng Layered Architecture với 4 Layer chính.
✅ Mỗi Layer có một trách nhiệm rõ ràng.
✅ Business Rule nằm ở Application và Domain.
✅ Infrastructure là nơi làm việc với công nghệ bên ngoài.
✅ Layer và Module là hai khái niệm khác nhau.
✅ Dự án sẽ tổ chức theo Module trước, Layer sau (Module-first + Layered Architecture).

---

### XXVIII. Chuẩn bị cho bài tiếp theo

Đến đây chúng ta đã biết Backend có những Layer nào.

Nhưng vẫn còn một câu hỏi rất quan trọng:

Layer nào được phép gọi Layer nào?

Ví dụ:

Controller có được gọi Repository không?
Domain có được gọi Cloudinary không?
Repository có được gọi Service không?

Đó chính là nội dung của 075 – Dependency Rule, nơi chúng ta sẽ xây dựng "luật giao thông" cho toàn bộ Backend. Đây là một trong những bài quan trọng nhất của Phase 05, vì nếu vi phạm các quy tắc này, kiến trúc sẽ dần mất tính nhất quán dù ban đầu được thiết kế rất tốt.

---

### 

---

### 

---

### 

---

### 

---

### 