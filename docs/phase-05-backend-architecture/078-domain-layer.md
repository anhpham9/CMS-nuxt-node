## Bài 078 - Domain Layer

---

### I. Mục tiêu

Sau bài này bạn phải hiểu được:

Domain là gì?
Domain Layer có nhiệm vụ gì?
Domain KHÔNG được làm gì?
Domain gồm những thành phần nào?
Khi nào viết Domain Service?
Khi nào chỉ cần Entity?

---

### II. Domain là gì?

Domain chính là:

Business của hệ thống.

Ví dụ website của chúng ta là hệ thống quản lý du học Nhật.

Business của nó là:

News
School
Contact
Member
Form
Workflow
Notification
Localization

Đó gọi là Domain.

Không phải:

Express
PostgreSQL
Cloudinary
III. Domain Layer là gì?

Domain Layer là nơi chứa:

Business Rule thuần túy.

Ví dụ:

Một News chỉ được Publish khi:

- Có ít nhất một bản dịch
- Có SEO
- Có thumbnail
- Status = Draft

Đó là Business Rule.

Không liên quan tới Database.

IV. Domain không quan tâm công nghệ

Domain không biết:

Express

PostgreSQL

Redis

JWT

Cloudinary

SMTP

HTTP

Domain chỉ biết:

News

Member

Contact

Workflow

Permission
V. Điều gì KHÔNG thuộc Domain?

Ví dụ:

res.json()

Không.

req.body

Không.

sequelize.query()

Không.

cloudinary.uploader.upload()

Không.

VI. Domain gồm những gì?

Trong dự án này, Domain Layer sẽ gồm:

domain/

entities/

value-objects/

services/

policies/

specifications/

events/

exceptions/

Không phải Module nào cũng có đầy đủ tất cả. Chúng ta chỉ tạo khi thật sự cần.

VII. Entity

Entity là đối tượng Business.

Ví dụ:

News

Không phải:

news table

Đây là điểm cực kỳ quan trọng.

Entity ≠ Table.

Ví dụ.

Entity:

News

có thể có:

publish()

archive()

canDelete()

changeStatus()
VIII. Value Object

Ví dụ.

Email

Đây không chỉ là String.

Email phải:

đúng format
immutable
có giá trị hợp lệ

Nó là:

Value Object

Ví dụ khác:

Slug

Locale

PhoneNumber

Currency

Money

Coordinate
IX. Domain Service

Có những Business Rule:

Không thuộc riêng Entity nào.

Ví dụ:

Generate School Ranking

Liên quan:

School
Review
Rating

↓

Không đặt trong School Entity.

↓

Đặt trong:

Domain Service
X. Policy

Policy là:

Một tập luật Business.

Ví dụ.

Publish Policy

Kiểm tra:

Translation
SEO
Thumbnail

Có thể dùng ở nhiều nơi.

XI. Specification

Specification dùng để mô tả:

Một điều kiện Business.

Ví dụ.

IsPublished

Hoặc.

CanDeleteNews

Hoặc.

IsEditable

Đây là Pattern rất phổ biến trong DDD.

XII. Domain Event

Ví dụ.

News Published

Đây không phải Notification.

Chỉ là:

Business Event.

Sau đó.

Application sẽ xử lý.

XIII. Domain Exception

Ví dụ.

CannotPublishNewsException

Không dùng:

throw new Error()

Mà dùng Exception có ý nghĩa Business.

XIV. Domain không có Database

Sai.

Domain

↓

PostgreSQL

Đúng.

Domain

↓

Business Rule

Repository mới làm việc với Database.

XV. Domain không có HTTP

Sai.

req.user

Không.

Sai.

res.json()

Không.

Domain hoàn toàn không biết HTTP.

---

### XVI. Entity nên có gì?

Ví dụ.

News

Entity có thể có:

publish()

archive()

restore()

changeSlug()

changeTitle()

Đó đều là hành vi Business.

XVII. Entity không nên có gì?

Không.

save()

update()

delete()

Đó là việc của Repository.

Không.

sequelize.save()

Sai.

XVIII. Ví dụ

Sai.

news.publish()

↓

sequelize.update(...)

Entity gọi Database.

Sai.

Đúng.

News.publish()

↓

Status = Published

Sau đó.

Application.

↓

Repository.

↓

UPDATE.

XIX. Khi nào cần Domain?

Ví dụ.

GET News Detail

Chỉ đọc.

Không có Business.

↓

Không cần Domain Service.

Ví dụ.

Publish News

Có:

Rule
Workflow
Validation

↓

Cần Domain.

XX. Khi nào không cần Domain Service?

Nếu Business đơn giản.

Ví dụ.

Category

CRUD.

Không có Rule.

↓

Application.

↓

Repository.

Là đủ.

Không cần tạo Domain Service chỉ để "cho có".

XXI. Domain và Validation

Validation Business.

Ví dụ.

Không được Publish

nếu chưa có Translation.

↓

Domain.

Validation.

Email bắt buộc.

↓

Presentation.

Validation.

Độ dài Title tối đa 255.

↓

DTO/Application.

XXII. Domain và Workflow

Ví dụ.

Draft

↓

Review

↓

Approved

↓

Published

Đây là Business.

Domain phải hiểu Workflow.

XXIII. Domain và Permission

Permission.

NEWS_EDIT

Không phải Domain.

Đó là Authorization.

Thuộc Application/Infrastructure.

Domain chỉ quan tâm:

News

được phép chuyển trạng thái hay không.
XXIV. Domain và Localization

Ví dụ.

News

phải có ít nhất

một Translation.

Đó là Business.

↓

Domain.

Nhưng.

dịch sang tiếng Nhật

Không.

Đó là Localization Module.

XXV. Domain và Repository

Repository.

SELECT

INSERT

UPDATE

Domain.

Business Rule

Hai thứ khác nhau.

XXVI. Domain của dự án

Ví dụ.

News.

domain/

entities/

News.ts

NewsTranslation.ts

services/

NewsPublishService.ts

policies/

PublishPolicy.ts

exceptions/

CannotPublishException.ts
XXVII. Không phải Module nào cũng giống nhau

Ví dụ.

Settings.

Có thể chỉ cần.

entities/

Setting.ts

Không cần.

Policy.

Specification.

Event.

Không nên tạo thừa.

XXVIII. Mức độ sử dụng Domain

Chúng ta áp dụng theo nguyên tắc:

Domain chỉ phát triển khi Business phát triển.

Ban đầu.

CRUD đơn giản.

↓

Entity.

↓

Repository.

Là đủ.

Sau này.

Business lớn.

↓

Thêm:

Policy.

Specification.

Domain Service.

Event.

XXIX. Sơ đồ Domain Layer
Domain

├── Entities
├── Value Objects
├── Domain Services
├── Policies
├── Specifications
├── Events
└── Exceptions
XXX. Điều chỉnh cho dự án

Đây là điểm mình muốn thống nhất ngay từ đầu để tránh over-engineering.

Chúng ta không tạo sẵn:

domain/
├── entities/
├── value-objects/
├── services/
├── specifications/
├── policies/
├── events/
├── exceptions/

cho mọi Module.

Thay vào đó:

Ví dụ ban đầu:

news/
└── domain/
    └── entities/
        └── News.ts

Sau này khi xuất hiện Business phức tạp mới bổ sung:

news/
└── domain/
    ├── entities/
    ├── services/
    ├── policies/
    ├── events/
    └── exceptions/

Nghĩa là:

Folder được sinh ra theo nhu cầu của Business, không phải theo template.

Điều này giúp dự án gọn gàng và dễ bảo trì hơn rất nhiều.

---

### XXXI. Checklist

Sau bài này chúng ta đã thống nhất:

✅ Domain là trung tâm của Business.
✅ Domain không phụ thuộc Framework hay Database.
✅ Entity là đối tượng Business, không phải Table.
✅ Repository không thuộc Domain.
✅ Domain Service chỉ tạo khi Business liên quan nhiều Entity hoặc quá phức tạp.
✅ Value Object, Policy, Specification, Event, Exception đều là các thành phần của Domain nhưng chỉ tạo khi cần.
✅ Không tạo cấu trúc Domain "đầy đủ" cho mọi Module ngay từ đầu.

---

### XXXII. Chuẩn bị cho bài tiếp theo

Sau khi hiểu Domain, chúng ta sẽ đi tới tầng được sử dụng nhiều nhất trong toàn bộ Backend:

Application Layer

Nếu Domain trả lời:

"Business phải đúng như thế nào?"

thì Application sẽ trả lời:

"Use Case này phải được thực hiện theo trình tự nào?"

Đó chính là nội dung của 079 – Application Layer, nơi chúng ta sẽ phân biệt rõ Application Service và Domain Service, cũng như xác định chính xác nơi mở Transaction, gọi Repository, phát Event và điều phối toàn bộ nghiệp vụ.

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

---

### 

---

### 