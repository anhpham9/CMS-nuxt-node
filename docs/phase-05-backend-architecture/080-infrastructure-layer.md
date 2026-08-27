## Bài 080 - Infrastructure Layer

---

### I. Mục tiêu

Sau bài này bạn phải hiểu:

Infrastructure Layer là gì?
Infrastructure khác Domain như thế nào?
Infrastructure khác Application như thế nào?
Những gì thuộc Infrastructure?
Những gì tuyệt đối không được đặt trong Infrastructure?
II. Infrastructure Layer là gì?

Infrastructure Layer là nơi:

Làm việc với thế giới bên ngoài.

Ví dụ:

PostgreSQL
Redis
Cloudinary
SMTP
File System
JWT Library
Cron
Queue
Elasticsearch

Đây đều là Infrastructure.

III. Domain không biết Infrastructure

Domain chỉ biết:

News

Contact

School

Workflow

Domain không biết:

PostgreSQL

Cloudinary

Redis
IV. Application cũng không nên biết chi tiết Infrastructure

Application biết:

NewsRepository

StorageService

MailService

Nhưng không biết:

pg.Pool

cloudinary.v2

redis.createClient()

Điều này giúp dễ thay đổi công nghệ.

V. Infrastructure gồm những gì?

Trong dự án này, Infrastructure sẽ chứa:

Repository

Database

Storage

Mail

Cache

Queue

Search

External API

Authentication Adapter
VI. Repository thuộc Layer nào?

Đây là điểm rất nhiều tài liệu gây nhầm lẫn.

Trong dự án của chúng ta:

Repository Implementation

thuộc:

Infrastructure

Vì Repository là nơi truy cập Database.

VII. Repository Interface đặt ở đâu?

Nếu cần abstraction:

Application

↓

Repository Interface

Còn:

Postgres Repository

nằm trong:

Infrastructure

Ví dụ:

application/
    repositories/
        NewsRepository.ts   (interface)

infrastructure/
    repositories/
        PostgresNewsRepository.ts
VIII. Database thuộc Infrastructure

Ví dụ.

PostgreSQL

Hay sau này đổi sang:

MySQL

Business không đổi.

Chỉ Infrastructure đổi.

IX. Cloudinary

Cloudinary hoàn toàn là:

Infrastructure.

Ví dụ.

Storage Service

↓

Cloudinary Adapter

Nếu sau này đổi:

AWS S3

Application gần như không phải sửa.

X. Redis

Redis là:

Infrastructure.

Không đưa Redis vào Domain.

Không đưa Redis vào Entity.

XI. SMTP

Mail.

Nodemailer

↓

SMTP

là Infrastructure.

Application chỉ gọi:

Mail Service
XII. Queue

BullMQ.

RabbitMQ.

SQS.

Kafka.

Đều thuộc:

Infrastructure.

XIII. Search Engine

Ví dụ.

Meilisearch

Elasticsearch

là Infrastructure.

Không phải Domain.

XIV. File System

Ví dụ.

fs

thuộc Infrastructure.

XV. JWT

JWT Library.

jsonwebtoken

là Infrastructure.

Business không biết JWT.

XVI. Third-party API

Ví dụ.

Google Maps

Cloudinary

Stripe

OpenAI

Đều là Infrastructure.

XVII. Infrastructure không quyết định Business

Sai.

Repository

↓

Không cho Publish

Business không nằm ở đây.

Business:

News.publish()

↓

Domain.

XVIII. Infrastructure chỉ thực hiện

Ví dụ.

Application bảo:

Lưu News

Infrastructure sẽ:

INSERT

Không tự quyết định gì.

XIX. Infrastructure có thể thay thế

Ví dụ.

Hôm nay.

Cloudinary

Mai.

AWS S3

Application không đổi.

Ví dụ.

PostgreSQL

↓

MySQL

Business không đổi.

XX. Infrastructure của dự án

Ví dụ.

News.

news/

infrastructure/

repositories/

storage/

search/
XXI. Infrastructure và Shared

Một số Infrastructure dùng chung.

Ví dụ.

Mail

Storage

Cache

Logger

Không nên đặt trong từng Module.

Có thể đưa vào:

src/shared/infrastructure/

để các Module dùng chung.

XXII. Infrastructure và Adapter

Infrastructure thường dùng Adapter.

Ví dụ.

StorageService

↓

CloudinaryAdapter

Mai đổi.

↓

S3Adapter.

Application không đổi.

XXIII. Infrastructure và Config

Environment.

.env

Config.

Database URL.

SMTP.

Cloudinary Key.

↓

Infrastructure.

XXIV. Infrastructure và Logging

Ví dụ.

Winston

hay

Pino

là Infrastructure.

Application chỉ gọi Logger abstraction.

XXV. Infrastructure Folder

Ví dụ.

infrastructure/

repositories/

storage/

mail/

cache/

search/

queue/

adapters/

config/

Không phải Module nào cũng cần đủ các thư mục này.

XXVI. Infrastructure không nên chứa

Không nên chứa:

Business Rule
Workflow
Permission Logic
HTTP Request
HTTP Response

Infrastructure chỉ hiện thực các kết nối với công nghệ.

XXVII. Sơ đồ Infrastructure
Infrastructure

├── Repositories
├── Storage
├── Mail
├── Cache
├── Queue
├── Search
├── Adapters
├── Config
└── External APIs
XXVIII. Mối quan hệ với các Layer khác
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
External Systems

Infrastructure là tầng cuối cùng trước khi giao tiếp với các hệ thống bên ngoài.

---

### XXIX. Điều chỉnh cho dự án

Đối với CMS của chúng ta, Infrastructure sẽ được chia làm hai nhóm:

1. Infrastructure theo Module

Ví dụ:

modules/
└── news/
    └── infrastructure/
        └── repositories/
            └── PostgresNewsRepository.ts

Đây là phần chỉ phục vụ riêng cho Module News.

2. Infrastructure dùng chung
shared/
└── infrastructure/
    ├── storage/
    ├── cache/
    ├── mail/
    ├── queue/
    ├── logger/
    ├── search/
    └── database/

Ví dụ:

Cloudinary
Redis
Mail
PostgreSQL Pool
Logger

được toàn bộ Module sử dụng.

Điều này giúp tránh việc mỗi Module tự tạo một CloudinaryService hay RedisClient riêng.

---

### XXX. Checklist

Sau bài này chúng ta đã thống nhất:

✅ Infrastructure là nơi giao tiếp với công nghệ bên ngoài.
✅ Repository Implementation thuộc Infrastructure.
✅ Business Rule không nằm trong Infrastructure.
✅ PostgreSQL, Redis, Cloudinary, SMTP, Queue, Search đều thuộc Infrastructure.
✅ Infrastructure có thể thay đổi mà không ảnh hưởng Business.
✅ Chia Infrastructure thành phần theo Module và phần dùng chung.

---

### XXXI. Chuẩn bị cho bài tiếp theo

Đến đây chúng ta đã hiểu đầy đủ ba Layer cốt lõi:

Domain
Application
Infrastructure

Chỉ còn một Layer cuối cùng:

Presentation Layer

Bài 081 – Presentation Layer sẽ giải thích chi tiết:

Router
Controller
Request DTO
Response DTO
Validation
API Response
Error Handling

và xác định ranh giới rõ ràng giữa HTTP và Business, hoàn thiện bức tranh Layered Architecture của toàn bộ Backend.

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

---

### 
