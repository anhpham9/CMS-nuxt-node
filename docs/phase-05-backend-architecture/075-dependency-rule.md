## Bài 075 — Dependency Rule

---

### I. Mục tiêu

Sau bài này bạn phải trả lời được:

Dependency là gì?
Vì sao cần Dependency Rule?
Layer nào được phép gọi Layer nào?
Layer nào tuyệt đối không được gọi?
Vì sao Dependency Rule quan trọng hơn Folder Structure?
II. Dependency là gì?

Dependency (phụ thuộc) nghĩa là:

Một thành phần cần thành phần khác để hoạt động.

Ví dụ

Controller

↓

Service

Controller phụ thuộc Service.

Ví dụ

Repository

↓

PostgreSQL

Repository phụ thuộc Database.

III. Tại sao Dependency quan trọng?

Giả sử:

Controller

↓

Repository

↓

Controller

Hai bên gọi lẫn nhau.

↓

Circular Dependency.

↓

Rất khó bảo trì.

Hoặc

Domain

↓

Express

↓

Business bị phụ thuộc Framework.

↓

Sai hoàn toàn.

IV. Luật quan trọng nhất

Toàn bộ Backend của chúng ta chỉ có một hướng phụ thuộc.

Presentation

↓

Application

↓

Domain

↓

Infrastructure

Chỉ được đi xuống.

Không đi ngược.

V. Luật số 1

Presentation

được gọi

Application.

Controller

↓

Application Service

Đúng.

Sai

Controller

↓

Repository

Không được.

VI. Vì sao Controller không gọi Repository?

Ví dụ

Sai

Controller

↓

SELECT

↓

UPDATE

↓

Cloudinary

↓

Workflow

Controller sẽ trở thành nơi chứa toàn bộ Business.

Sau vài năm:

5000 dòng.

Không ai dám sửa.

Đúng

Controller

↓

Application Service
VII. Luật số 2

Application

được gọi

Domain.

Application

↓

Domain

Đúng.

Application điều phối.

Domain xử lý Rule.

VIII. Luật số 3

Application

được gọi

Repository.

Application

↓

Repository

Đúng.

Application là nơi điều phối Use Case.

IX. Luật số 4

Domain

không gọi

Repository.

Đây là điểm rất nhiều người hiểu sai.

Business Rule không biết Database.

Ví dụ.

Domain chỉ biết:

News

Publish

Draft

Không biết:

UPDATE news
X. Luật số 5

Domain

không gọi

Express.

Không đọc:

req.body

Không đọc:

res.json()

Không đọc:

req.user

Business không biết HTTP.

XI. Luật số 6

Domain

không gọi

Cloudinary.

Sai

Domain

↓

Cloudinary SDK

Đúng

Application

↓

Storage Service

↓

Cloudinary
XII. Luật số 7

Repository

không gọi

Service.

Sai

Repository

↓

Application

Repository chỉ làm Database.

XIII. Luật số 8

Repository

không gọi

Controller.

Không bao giờ.

XIV. Dependency Direction

Luôn như sau.

Presentation

↓

Application

↓

Domain

↓

Infrastructure

Không bao giờ:

Infrastructure

↓

Presentation
XV. Rule của Controller

Controller được:

nhận Request
gọi Service
trả Response

Controller không được:

Query SQL
Business
Upload
Workflow
Notification
XVI. Rule của Application

Application được:

gọi Domain
gọi Repository
Transaction
Workflow
Event

Application không:

đọc HTTP
đọc Express
đọc req.body
XVII. Rule của Domain

Domain được:

Validate Business
Entity
Policy
Specification

Domain không:

Database
Express
JWT
Redis
Cloudinary
XVIII. Rule của Infrastructure

Infrastructure được:

PostgreSQL
Cloudinary
Redis
SMTP
File

Infrastructure không quyết định:

Business Rule.

---

### XIX. Ví dụ hoàn chỉnh

Request:

POST /contacts

Luồng.

Controller

↓

Application

↓

Repository

↓

PostgreSQL

Không phải

Controller

↓

SQL
XX. Ví dụ Upload

Sai

Controller

↓

Cloudinary

↓

Repository

Đúng

Controller

↓

Application

↓

Storage Service

↓

Cloudinary
XXI. Ví dụ Workflow

Sai

Repository

↓

Workflow

Đúng

Application

↓

Workflow
XXII. Ví dụ Notification

Sai

Controller

↓

Notification

Đúng

Application

↓

Notification Service
XXIII. DTO được phép ở đâu?

DTO chỉ nên xuất hiện ở:

Presentation

↓

Application

Không nên xuất hiện trong Domain.

Domain nên làm việc với Entity hoặc Value Object.

XXIV. Mapper được phép ở đâu?

Mapper thường nằm:

Application

hoặc

Presentation.

Không nằm trong Repository.

XXV. Entity được phép ở đâu?

Entity thuộc:

Domain

Không thuộc:

Presentation.

XXVI. Middleware được phép gọi gì?

Middleware chỉ nên gọi:

Authentication Service
Authorization Service
Token Service

Không nên gọi:

Business Service của từng Module.

Ví dụ:

Sai

Middleware

↓

News Service
XXVII. Circular Dependency

Ví dụ

News Service

↓

Member Service

↓

News Service

↓

Circular.

↓

Rất nguy hiểm.

Giải pháp:

Tách Business.

Hoặc dùng Event.

XXVIII. Shared Module

Các Module dùng chung.

Ví dụ.

Localization

Media

Settings

Có thể được nhiều Module sử dụng.

Nhưng vẫn phải tuân thủ Dependency Rule.

---

### XXIX. Kiến trúc Dependency hoàn chỉnh
                 Presentation
                      │
                      ▼
                 Application
                  │      │
                  ▼      ▼
              Domain   Repository
                          │
                          ▼
                  Infrastructure
                          │
                          ▼
                     PostgreSQL

Lưu ý:

Repository là một phần của Infrastructure (hoặc interface ở Application/Domain và implementation ở Infrastructure tùy cách triển khai). Trong lộ trình của chúng ta, khi nói đến luồng xử lý, Repository được xem là cổng truy cập dữ liệu nằm trước các công nghệ cụ thể như PostgreSQL.

---

### XXX. Những Dependency bị cấm

❌ Controller → SQL

❌ Controller → Cloudinary

❌ Controller → Workflow

❌ Domain → Express

❌ Domain → Redis

❌ Domain → PostgreSQL

❌ Repository → Controller

❌ Repository → Service

❌ Infrastructure → Presentation

XXXI. Nguyên tắc vàng

Khi phân vân:

"File này nên gọi file kia không?"

Hãy hỏi:

"Nếu ngày mai mình đổi Framework hoặc Database, Business có phải sửa không?"

Nếu câu trả lời là Có.

↓

Dependency đang sai.

XXXII. Dependency Rule của dự án

Chúng ta thống nhất:

Presentation
    ↓
Application
    ↓
Domain
    ↓
Infrastructure

Không có ngoại lệ.

Mọi Module:

News
Contact
Member
SEO
Workflow
Dashboard
Localization

đều phải tuân theo quy tắc này.

---

### XXXIII. Checklist

Sau bài này chúng ta đã thống nhất:

✅ Dependency chỉ đi theo một chiều.
✅ Controller không gọi Repository.
✅ Domain không phụ thuộc Framework hay Database.
✅ Repository chỉ truy cập dữ liệu.
✅ Infrastructure không chứa Business Rule.
✅ Circular Dependency phải tránh bằng cách tách nghiệp vụ hoặc dùng Event.

---

### XXXIV. Điều chỉnh để phù hợp với dự án

Ở bài này mình cố tình dùng từ Application và Repository khá sớm để giải thích Dependency Rule. Tuy nhiên, chúng ta chưa đi vào cách cài đặt cụ thể.

Trong các bài tiếp theo:

076 sẽ theo dõi một Request chạy qua từng Layer.
077–081 sẽ giải thích chi tiết từng Layer.
082–089 mới bắt đầu xây dựng Controller, Service, Repository, DTO, Mapper...

Tức là hiện tại bạn chỉ cần nắm luật phụ thuộc, chưa cần quan tâm đến code hay thư mục chi tiết của từng thành phần.

---

### XXXV. Chuẩn bị cho bài tiếp theo

Đến đây chúng ta đã biết:

Có những Layer nào.
Layer nào được phép phụ thuộc Layer nào.

Nhưng chúng ta vẫn chưa thấy một Request thực tế đi qua toàn bộ hệ thống ra sao.

Vì vậy, bài 076 – Request Lifecycle sẽ mô phỏng chi tiết hành trình của một HTTP Request, từ khi người dùng nhấn nút trên giao diện Nuxt cho đến khi dữ liệu được lưu vào PostgreSQL và phản hồi quay trở lại trình duyệt. Đây sẽ là "bức tranh động" kết nối toàn bộ những gì chúng ta đã học từ bài 071 đến 075.

---

### 

---

### 
