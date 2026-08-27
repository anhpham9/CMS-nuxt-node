## Bài 081 - Presentation Layer

---

### I. Mục tiêu

Sau bài này bạn phải hiểu:

Presentation Layer là gì?
Presentation có nhiệm vụ gì?
Presentation không được làm gì?
Controller thực sự chỉ nên làm những gì?
Presentation gồm những thành phần nào?
II. Presentation Layer là gì?

Presentation Layer là:

Cửa giao tiếp giữa hệ thống và bên ngoài.

Trong dự án của chúng ta, bên ngoài có thể là:

Nuxt Frontend
Mobile App
API Client
Cron Job
Webhook
Swagger

Tất cả đều đi vào hệ thống thông qua Presentation Layer.

III. Presentation không phải Business

Presentation chỉ biết:

HTTP

Không biết:

Business Rule

Ví dụ.

Presentation biết:

POST /api/admin/news

Nhưng không biết:

News có được Publish không?

Đó là việc của Domain.

IV. Presentation gồm những gì?

Trong dự án này.

Presentation Layer gồm:

Router

Controller

Request DTO

Response DTO

HTTP Status

API Response

Validation

Exception Mapping
V. Router

Router chỉ làm:

URL

↓

Controller

Ví dụ.

POST

/admin/news

↓

CreateNewsController

Không có Business.

VI. Controller

Controller là:

Điểm vào của Use Case.

Controller làm:

nhận Request
tạo DTO
gọi Application Service
trả Response

Không làm Business.

VII. Controller không được làm gì?

Không được:

SELECT

Không được:

cloudinary.upload()

Không được:

Workflow

Không được:

Business Rule
VIII. Request DTO

Controller nhận:

req.body

↓

chuyển thành:

CreateNewsRequest

Từ đó trở đi.

Không dùng req.body nữa.

IX. Response DTO

Application trả:

News

Presentation sẽ map thành:

NewsResponse

Không trả Entity trực tiếp.

X. API Response

Chúng ta thống nhất Response.

Ví dụ.

{
    "success": true,
    "data": {},
    "message": "Success"
}

Không mỗi API một kiểu.

XI. HTTP Status

Presentation quyết định:

200

201

400

401

403

404

409

422

500

Application không quan tâm HTTP Status.

XII. Validation

Presentation chỉ làm:

HTTP Validation.

Ví dụ.

email

required
title

required
file

required

Business Validation.

↓

Application/Domain.

XIII. Authentication

JWT.

↓

Middleware.

↓

Presentation.

Không nằm Domain.

XIV. Authorization

Permission.

↓

Middleware.

Hoặc.

Application.

Không nằm Controller.

XV. Exception Mapping

Ví dụ.

Application throw.

NewsNotFoundException

Presentation sẽ map.

↓

Ví dụ.

ValidationException

↓

XVI. Request Lifecycle

Presentation.

Request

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

Đây là toàn bộ trách nhiệm.

---

### XVII. Response Lifecycle

Application.

↓

Result.

↓

Controller.

↓

Response DTO.

↓

JSON.

↓

Browser.

XVIII. Một Controller chuẩn

Ví dụ.

CreateNewsController

Chỉ khoảng.

20~40 dòng.

Không phải.

500 dòng.

XIX. Một Router chuẩn

Ví dụ.

news.routes.ts

Chỉ khai báo.

GET

POST

PUT

DELETE

Không có Business.

XX. Presentation và DTO

Presentation dùng.

Request DTO

Response DTO

Domain không dùng DTO.

XXI. Presentation và Mapper

Mapper.

↓

Response DTO.

Ví dụ.

News Entity

↓

NewsResponse

Mapper thường nằm ở Presentation hoặc Application.

XXII. Presentation và Error

Presentation chịu trách nhiệm.

Error

↓

HTTP Response

Không phải Domain.

XXIII. Presentation Folder

Ví dụ.

presentation/

controllers/

routes/

dto/

responses/

validators/

Không phải Module nào cũng cần đầy đủ.

XXIV. Presentation của News

Ví dụ.

news/

presentation/

controllers/

CreateNewsController

UpdateNewsController

DeleteNewsController

routes/

dto/
XXV. Presentation không gọi Repository

Sai.

Controller

↓

Repository

Đúng.

Controller

↓

Application
XXVI. Presentation không biết Database

Không.

SELECT

Không.

Không.

PostgreSQL

Presentation chỉ biết HTTP.

XXVII. Presentation và Middleware

Middleware cũng thuộc Presentation.

Ví dụ.

Auth

Rate Limit

Logging

Request ID

Đều chạy trước Controller.

XXVIII. Presentation của dự án

Ví dụ.

presentation/

controllers/

routes/

dto/

validators/

middlewares/

responses/

Đây sẽ là cấu trúc chuẩn.

XXIX. Điều chỉnh cho dự án

Đây là một quyết định kiến trúc mình muốn thống nhất ngay từ đầu.

Trong nhiều dự án Express, người ta thường viết:

router.post("/news", createNewsController);

và toàn bộ logic xử lý nằm trong một hàm dài.

Ở dự án này, mỗi Use Case sẽ có Controller riêng.

Ví dụ:

controllers/

CreateNewsController.ts

UpdateNewsController.ts

PublishNewsController.ts

DeleteNewsController.ts

Không tạo:

NewsController.ts

chứa hàng chục phương thức.

Điều này thống nhất với cách chúng ta đã tổ chức Application Service theo từng Use Case.

---

### XXX. Tổng hợp 4 Layer

Đến đây chúng ta đã hoàn thành toàn bộ Layer của Backend.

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

Vai trò:

| Layer          | Trách nhiệm                                |
| -------------- | ------------------------------------------ |
| Presentation   | HTTP, Router, Controller, DTO, Validation  |
| Application    | Điều phối Use Case, Transaction, Event     |
| Domain         | Business Rule, Entity, Policy              |
| Infrastructure | PostgreSQL, Redis, Cloudinary, Mail, Queue |

---

### XXXI. Checklist

Sau bài này chúng ta đã thống nhất:

✅ Presentation là cửa vào của hệ thống.
✅ Presentation chỉ xử lý HTTP.
✅ Controller rất nhỏ, chỉ điều phối.
✅ Router chỉ định tuyến.
✅ DTO tách HTTP khỏi Business.
✅ Middleware thuộc Presentation.
✅ Presentation không truy cập Repository trực tiếp.
✅ Bốn Layer của Backend đã hoàn chỉnh.

---

### XXXII. Nhìn lại Phase 05 đến thời điểm này

Từ bài 071 → 081, chúng ta đã xây dựng xong nền móng kiến trúc:

Tổng quan Backend.
Cấu trúc thư mục.
Clean Architecture.
Layered Architecture.
Dependency Rule.
Request Lifecycle.
Module Architecture.
Domain Layer.
Application Layer.
Infrastructure Layer.
Presentation Layer.

Từ bài 082 trở đi, chúng ta sẽ chuyển sang các thành phần triển khai cụ thể của kiến trúc này.

---

### XXXIII. Điều chỉnh nhỏ cho lộ trình

Đến đây mình muốn đề xuất một điều chỉnh nhỏ để lộ trình hợp lý hơn.

Ban đầu mình dự định sang Repository Pattern ngay ở bài 082. Tuy nhiên, để người học dễ tiếp cận hơn, thứ tự sau sẽ logic hơn:

082 - Dependency Injection
083 - Repository Pattern
084 - Unit of Work & Transaction
085 - Controller Design
086 - DTO Design
087 - Mapper Pattern
088 - Validation Strategy
089 - Error Handling
090 - Backend Best Practices

Lý do là Repository Pattern sẽ phụ thuộc khá nhiều vào cách chúng ta khởi tạo và inject các dependency. Nếu hiểu DI trước, bạn sẽ thấy toàn bộ Repository, Service và Controller kết nối với nhau tự nhiên hơn, thay vì phải refactor lại sau.

Theo mình, đây là thứ tự hợp lý và sát với cách xây dựng một backend Enterprise thực tế hơn.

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