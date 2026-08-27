## Bài 079 - Application Layer

---

### I. Mục tiêu

Sau bài này bạn phải hiểu:

Application Layer là gì?
Application Layer khác Domain Layer như thế nào?
Application Service làm gì?
Những gì không được đặt trong Application?
Vì sao Application là trái tim của Backend?
II. Application Layer là gì?

Application Layer là nơi thực hiện:

Use Case của hệ thống.

Ví dụ:

Đăng nhập

↓

Create News

↓

Publish News

↓

Delete Member

↓

Approve Contact

↓

Upload Image

Mỗi Use Case tương ứng với một Application Service.

III. Application không phải Business

Đây là điều rất nhiều người hiểu sai.

Application:

Không tạo Business Rule.

Application chỉ:

Điều phối Business.

Ví dụ.

Business:

News chỉ Publish khi:

Có Translation

Có Thumbnail

Có SEO

↓

Domain.

Application chỉ làm:

Kiểm tra

↓

Gọi Repository

↓

Commit

↓

Event
IV. Vai trò của Application

Application giống như:

Người điều phối.

Ví dụ.

Controller

↓

Application

↓

Domain

↓

Repository

↓

Notification

↓

Cache

↓

Response

Application gọi tất cả.

V. Một Use Case

Ví dụ.

Publish News

Application sẽ:

Load News

↓

Gọi Domain

↓

Kiểm tra Rule

↓

Repository Update

↓

Commit

↓

Event

↓

Return

Đó là nhiệm vụ của Application.

VI. Application không biết HTTP

Sai.

req.body

Không.

Sai.

res.json()

Không.

Application chỉ nhận:

DTO

Không nhận:

Express Request
VII. Application không biết Database

Application biết:

Repository

Không biết:

UPDATE news

SQL nằm trong Repository.

VIII. Application Service

Ví dụ.

CreateNewsService

Không phải:

NewsService

Chúng ta ưu tiên Use Case.

Ví dụ.

CreateNews

UpdateNews

DeleteNews

PublishNews

Rõ nghĩa hơn.

IX. Một Service = Một Use Case

Ví dụ.

Sai.

NewsService

5000 dòng

Đúng.

CreateNewsService

UpdateNewsService

PublishNewsService

DeleteNewsService

Nhỏ.

Dễ test.

X. Transaction mở ở đâu?

Chỉ mở:

Application.

Không mở:

Repository.

Ví dụ.

Application

↓

BEGIN

↓

Repository

↓

Repository

↓

Repository

↓

COMMIT
XI. Event phát ở đâu?

Ví dụ.

News Published

Application sẽ:

Publish Event

Không phải Domain.

XII. Notification gửi ở đâu?

Application.

Ví dụ.

Publish News

↓

Notification

Không phải Repository.

XIII. Upload ở đâu?

Application.

Upload Image

↓

Storage Service

↓

Cloudinary

Không phải Controller.

XIV. Workflow ở đâu?

Ví dụ.

Draft

↓

Review

↓

Published

Application điều phối.

Domain kiểm tra Rule.

XV. Cache ở đâu?

Ví dụ.

Update News

↓

Clear Cache

Application.

Không phải Repository.

XVI. Search Index ở đâu?

Ví dụ.

Publish News

↓

Update Search Index

Application.

XVII. Audit Log ở đâu?

Ví dụ.

Delete Member

↓

Write Audit Log

Application.

XVIII. Repository được gọi ở đâu?

Application.

Ví dụ.

Application

↓

NewsRepository

↓

MemberRepository
XIX. Application gọi Domain

Ví dụ.

Application

↓

News.publish()

↓

Domain kiểm tra.

↓

Application lưu.

XX. Application không viết Business

Sai.

if(title.length<3)

Nếu đây là Business.

↓

Đưa Domain.

Application chỉ điều phối.

XXI. DTO xuất hiện ở đâu?

Request DTO.

↓

Application.

Response DTO.

↓

Application.

XXII. Mapper ở đâu?

Mapper thường nằm.

Application.

Ví dụ.

NewsEntity

↓

NewsResponseDTO
XXIII. Ví dụ đầy đủ

Publish News.

Controller

↓

PublishNewsRequest

↓

PublishNewsService

↓

News.publish()

↓

Repository.save()

↓

Event

↓

Response

Đây là Use Case chuẩn.

---

### XXIV. Application không được làm gì?

Không.

SELECT

Không.

Không.

cloudinary.upload()

Thông qua:

Storage Service.

Không.

res.json()

Không.

req.body
XXV. Một Application Folder

Ví dụ.

application/

services/

dto/

commands/

queries/

mappers/

validators/

Không phải Module nào cũng cần đủ tất cả.

XXVI. Command và Query

Có thể chia.

commands/

Create

Update

Delete
queries/

List

Detail

Search

Đây là bước chuẩn bị cho CQRS nếu sau này cần.

XXVII. Service giao tiếp Module

Ví dụ.

News.

↓

Member.

Application sẽ gọi.

Member Application

Không gọi Repository trực tiếp.

XXVIII. Application Layer của dự án

Ví dụ.

news/

application/

services/

CreateNewsService

PublishNewsService

DeleteNewsService

dto/

requests/

responses/

mappers/
XXIX. Những gì KHÔNG nên đưa vào Application

Không nên đưa:

SQL
ORM Model
Express Request
Express Response
Cloudinary SDK
Redis SDK

Application nên làm việc thông qua abstraction (Repository, Storage Service, Mail Service...).

XXX. Một Use Case hoàn chỉnh

Ví dụ.

Create School

Luồng.

Controller

↓

DTO

↓

Application

↓

Validate Domain

↓

Repository

↓

Media

↓

Translation

↓

Event

↓

Response

Application là nơi kết nối mọi thứ.

XXXI. Phân biệt Domain Service và Application Service

Đây là phần dễ nhầm nhất.

Domain Service

Trả lời câu hỏi:

Business phải đúng như thế nào?

Ví dụ.

School Ranking

News Publish Policy

Tuition Calculation

Đó là Business.

Application Service

Trả lời câu hỏi.

Use Case này thực hiện như thế nào?

Ví dụ.

Load News

↓

Check Permission

↓

Publish

↓

Save

↓

Send Notification

↓

Clear Cache

Đó là điều phối.

---

### XXXII. Điều chỉnh cho dự án

Đây là quyết định kiến trúc mình muốn thống nhất ngay.

Chúng ta không tạo một file NewsService.ts khổng lồ.

Thay vào đó:

news/
└── application/
    └── services/
        ├── CreateNewsService.ts
        ├── UpdateNewsService.ts
        ├── DeleteNewsService.ts
        ├── PublishNewsService.ts
        └── RestoreNewsService.ts

Lợi ích:

Mỗi file chỉ xử lý một Use Case.
Dễ đọc.
Dễ test.
Dễ phân quyền.
Git ít conflict khi nhiều người cùng phát triển.

Đây là phong cách thường thấy ở các hệ thống lớn sử dụng Clean Architecture hoặc Vertical Slice Architecture.

---

### XXXIII. Checklist

Sau bài này chúng ta đã thống nhất:

✅ Application Layer điều phối toàn bộ Use Case.
✅ Business Rule nằm ở Domain, không nằm ở Application.
✅ Transaction được mở và đóng tại Application.
✅ Repository được gọi từ Application.
✅ Event, Notification, Audit, Cache được điều phối từ Application.
✅ Mỗi Use Case tương ứng với một Application Service riêng.
✅ Không tạo các Service "khổng lồ" theo Domain.

---

### XXXIV. Chuẩn bị cho bài tiếp theo

Đến đây chúng ta đã hiểu:

Domain quyết định điều gì được phép xảy ra.
Application quyết định thực hiện Use Case theo trình tự nào.

Bài tiếp theo sẽ đi đến tầng gần với HTTP nhất:

080 – Presentation Layer

Chúng ta sẽ tìm hiểu chi tiết về:

Router
Controller
Request DTO
Response DTO
API Response
Validation
Error Handling

và xác định chính xác Presentation Layer được phép làm gì và tuyệt đối không được làm gì. Đây sẽ là nền tảng trước khi bắt đầu xây dựng REST API thực tế cho toàn bộ CMS.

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