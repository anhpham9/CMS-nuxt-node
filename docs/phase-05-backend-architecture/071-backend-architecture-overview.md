## Bài 071 - Backend Architecture Overview

---

### I. Mục tiêu

Sau bài này bạn phải trả lời được:

- Backend Architecture là gì?
- Backend gồm những thành phần nào?
- Một Request chạy như thế nào?
- Controller, Service, Repository khác nhau ở đâu?
- Vì sao cần nhiều Layer?
- Vì sao kiến trúc quan trọng hơn Framework?

Đây là bài định hướng cho toàn bộ Phase 05.

---

### II. Vị trí của Backend trong toàn hệ thống

Sau Phase 01~04, hệ thống của chúng ta có kiến trúc tổng thể như sau:

```Bash
                Browser
                   │
                   ▼
              Nuxt Frontend
                   │
             REST API (HTTPS)
                   │
                   ▼
        Node.js + Express Backend
                   │
        ┌──────────┼──────────┐
        │          │          │
        ▼          ▼          ▼
   PostgreSQL  Cloudinary   Redis*
```

(*) Redis sẽ được bổ sung ở Phase 06.

Backend chính là **trung tâm** của toàn bộ hệ thống.

Nó chịu trách nhiệm:

- xử lý nghiệp vụ
- xác thực
- phân quyền
- lưu dữ liệu
- giao tiếp với Cloudinary
- gửi Notification
- Workflow
- Search
- SEO
- Audit
...

Frontend **không làm các việc này**.

---

### III. Backend Architecture là gì?

Backend Architecture không phải:

- Express
- NestJS
- Fastify
- Sequelize
- Prisma
- PostgreSQL

Đó chỉ là **công nghệ**.

Backend Architecture là:

Cách tổ chức mã nguồn để hệ thống:

dễ đọc
dễ mở rộng
dễ bảo trì
dễ kiểm thử
ít phụ thuộc

---

### IV. Công nghệ của dự án

Trong dự án này chúng ta thống nhất sử dụng:

| Thành phần      | Công nghệ                              |
| --------------- | -------------------------------------- |
| Runtime         | Node.js                                |
| Framework       | Express                                |
| Database        | PostgreSQL                             |
| ORM             | Sequelize (hoặc Query Builder nếu cần) |
| Storage         | Cloudinary                             |
| Frontend        | Nuxt 4                                 |
| API             | REST                                   |
| Authentication  | JWT                                    |
| Process Manager | PM2                                    |
| Reverse Proxy   | Nginx                                  |

Điều quan trọng:

Kiến trúc không phụ thuộc các công nghệ trên.

Nếu sau này đổi từ Express sang Fastify thì kiến trúc vẫn giữ nguyên.

---

### V. Backend không phải một khối duy nhất

Rất nhiều dự án nhỏ có cấu trúc như sau:

```Bash
app.js

↓

newsController.js

↓

PostgreSQL
```

Hoặc

```Bash
Route

↓

Controller

↓

Database
```

Lúc đầu rất nhanh.

Sau vài tháng sẽ trở thành:

- Controller dài 1000 dòng
- Không test được
- Không tái sử dụng
- Không mở rộng được

Đó là điều chúng ta sẽ tránh.

---

### VI. Kiến trúc mục tiêu

Backend sẽ được chia thành nhiều Layer.

```Bash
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
Database
```

Đây là kiến trúc chúng ta sẽ xây dựng từng bước trong Phase 05.

---

### VII. Luồng xử lý một Request

Ví dụ:

Người dùng tạo Contact.

```Bash
Browser

↓

POST /api/public/contact

↓

Express Router

↓

Middleware

↓

Controller

↓

Application Service

↓

Domain Service

↓

Repository

↓

PostgreSQL
```

Sau đó:

```Bash
Repository

↓

Application Service

↓

Controller

↓

Response DTO

↓

Browser
```

Đây sẽ là luồng chuẩn cho **mọi Request**.

---

### VIII. Vai trò của từng thành phần

---

#### Router

Chỉ định tuyến.

Ví dụ:

```Bash
POST /contacts
```

↓

ContactController.

Router không chứa Business Logic.

---

#### Middleware

Xử lý các chức năng chung:

- JWT
- Permission
- Logging
- Validation sơ bộ
- Request ID
- Rate Limit

Middleware không xử lý nghiệp vụ.

---

#### Controller

Controller chỉ:

- nhận Request
- gọi Service
- trả Response

Controller không:

- viết SQL
- Upload Cloudinary
- tính toán Business Logic

---

#### Service

Service chứa Business Logic.

Ví dụ:

```Bash
Create Contact

↓

Validate Business Rule

↓

Save Database

↓

Send Notification

↓

Start Workflow
```

Đây là trái tim của Backend.

---

#### Repository

Repository chỉ làm việc với Database.

Ví dụ:

```Bash
INSERT

UPDATE

DELETE

SELECT
```

Repository không biết:

- HTTP
- JWT
- Workflow
- Notification

---

#### Database

Chỉ lưu dữ liệu.

Không biết Business.

---

### IX. Backend không chỉ có CRUD

Nhiều người nghĩ Backend chỉ là:

```Bash
Create

Read

Update

Delete
```

Thực tế Backend của dự án này còn có:

- Upload ảnh
- Workflow
- Notification
- Search
- SEO
- Dashboard
- Logging
- Audit
- Permission
- Localization

Do đó cần một kiến trúc rõ ràng ngay từ đầu.

---

### X. Mối liên hệ với các Phase trước

Phase 01

↓

Thiết kế kiến trúc hệ thống.

Phase 02

↓

Thiết kế đa ngôn ngữ.

Phase 03

↓

Thiết kế Database.

Phase 04

↓

Thiết kế Domain.

Phase 05

↓

Biến tất cả những thiết kế trên thành Backend thực tế.

---

### XI. Mục tiêu của Phase 05

Sau khi hoàn thành Phase này, Backend sẽ có khả năng:

- tổ chức theo Module
- áp dụng Clean Architecture
- phân chia Layer rõ ràng
- dễ kiểm thử
- dễ mở rộng
- giảm phụ thuộc giữa các Module
- sẵn sàng cho Modular Monolith

---

### XII. Những gì Phase 05 không dạy

Phase này không đi sâu vào:

- Redis
- Queue
- Email
- Cloudinary
- Upload
- Scheduler
- Logging Framework
- Health Check

Những nội dung này thuộc Phase 06 – Backend Components.

---

### XIII. Những nguyên tắc xuyên suốt

Toàn bộ Backend sẽ tuân thủ các nguyên tắc:

---

#### Single Responsibility

Một class chỉ có một trách nhiệm.

---

#### Separation of Concerns

Mỗi Layer chỉ làm việc của mình.

---

#### Dependency Inversion

Layer trên không phụ thuộc trực tiếp vào Layer dưới.

---

#### High Cohesion

Các thành phần trong cùng Module liên quan chặt chẽ.

---

#### Low Coupling

Các Module phụ thuộc lẫn nhau ở mức thấp nhất.

---

#### Domain First

Business Rule luôn nằm ở Domain/Application Service.

Không nằm ở:

- Controller
- Repository
- Middleware

---

### XIV. Tại sao không dùng MVC truyền thống?

MVC rất phù hợp cho:

- Website nhỏ
- CRUD đơn giản

Nhưng với hệ thống của bạn:

- Website công khai
- CMS
- RBAC
- Workflow
- Search
- SEO
- Dashboard
- Localization
- Notification

MVC truyền thống sẽ khiến Controller ngày càng phình to.

Chúng ta sẽ sử dụng Layered Architecture kết hợp tư tưởng Clean Architecture, phù hợp hơn với hệ thống Enterprise.

---

### XV. Sơ đồ Backend hoàn chỉnh (mục tiêu cuối Phase)

```Bash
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
             Application Service
                      │
          ┌───────────┼───────────┐
          │           │           │
          ▼           ▼           ▼
    Domain Service  Validator   Event
          │
          ▼
      Repository
          │
          ▼
      PostgreSQL
          │
          ▼
        Response
```

---

### XVI. Checklist

Sau bài này, chúng ta đã thống nhất:

- ✅ Backend là trung tâm của hệ thống.
- ✅ Kiến trúc quan trọng hơn Framework.
- ✅ Backend sẽ được chia thành nhiều Layer.
- ✅ Controller không chứa Business Logic.
- ✅ Repository chỉ làm việc với Database.
- ✅ Service là nơi xử lý nghiệp vụ.
- ✅ Phase 05 chỉ tập trung vào kiến trúc, chưa đi vào các thành phần hạ tầng như Redis, Queue hay Upload.

---

### XVII. Chuẩn bị cho bài tiếp theo

Ở bài này chúng ta mới nhìn từ trên xuống.

Bài tiếp theo 072 – Project Folder Structure sẽ bắt đầu thiết kế toàn bộ cấu trúc thư mục của repository, bao gồm:

- backend/
- frontend/
- docs/
- scripts/
- database/
- deploy/
- shared/

và giải thích vì sao mỗi thư mục tồn tại, trước khi đi vào cấu trúc chi tiết bên trong mã nguồn Backend ở các bài sau.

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

---

### 

---

### 