## Bài 006 - CMS Core Architecture

**Mục tiêu**

Sau bài này, backend của bạn sẽ có một cấu trúc rõ ràng:
```Bash
Request → Route → Middleware → Controller → Service → Repository → Database
```

### 1. Kiến trúc tổng thể

Luồng xử lý
```Bash
Client Request
↓
Route
↓
Middleware
↓
Controller
↓
Service
↓
Repository
↓
PostgreSQL
```

Nguyên tắc

Controller chỉ nhận request và trả response.

Service chứa business logic.

Repository chỉ làm việc với database.

Middleware xử lý auth, permission, validation.

Utils là các hàm dùng chung.

---

### 2. Cấu trúc thư mục Backend

```Bash
backend/src
```

Điểm quan trọng

Mỗi module sẽ có đủ 3 lớp

Không được bỏ qua Service.

---

Ví dụ module News

Cấu trúc

Vai trò từng file

|File |Trách nhiệm|
|--|--|
|news.routes.js|   Khai báo API|
|news.controller.js| Nhận request, trả response|
|news.service.js| Chứa business logic|
|news.repository.js| Query database|
|news.validator.js| Validate request input|

---

### 3. Luồng xử lý chuẩn

Ví dụ: tạo bài viết

```Bash
POST /api/admin/news
↓
Route
↓
adminAuth
↓
checkPermission('news.create')
↓
validate(newsSchema)
↓
NewsController.create()
↓
NewsService.create()
↓
NewsRepository.insert()
↓
PostgreSQL
↓
ApiResponse.success()
```

---

### 4. Route Layer

```Bash
news.routes.js
```

Route chỉ làm

Khai báo URL

Gắn middleware

Gọi controller

Không viết logic ở đây.

---

### 5. Controller Layer

```Bash
news.controller.js
```

Controller chỉ làm

Đọc req.body

Đọc req.params

Đọc req.admin

Gọi Service

Trả response

next(error)

Không query database.

Không validate business logic.

---

### 6. Service Layer (quan trọng nhất)

```Bash
news.service.js
```

Service chứa

Business logic

Kiểm tra dữ liệu

Tạo slug

Kiểm tra trùng

Gọi nhiều repository

Ghi audit log

Gửi notification

Upload file

Transaction

Đây là nơi quan trọng nhất của module.

---

### 7. Repository Layer

```Bash
news.repository.js
```

Repository chỉ làm

SELECT

INSERT

UPDATE

DELETE

RETURNING

Không có business logic.

Không throw message tiếng Việt.

---

### 8. Chuẩn hóa Response API

```Bash
ApiResponse.success()
ApiResponse.error()
utils/apiResponse.js
```

Frontend chỉ cần đọc success và data.

---

### 9. Error Handling

```Bash
errors/AppError.js
```
Các loại lỗi

Global Error Middleware

---

### 10. Validation Layer

```Bash
validators/news.validator.js
```

Middleware

Validate request format.

Không validate business rule.

---

### 11. Transaction chuẩn

Ví dụ: tạo News + upload ảnh + ghi log

Mọi thao tác liên quan nhiều bảng phải dùng transaction.


---

### 12. Upload Architecture

Middleware

Service

Repository

Controller không upload trực tiếp.


---

### 13. Audit Logging

Mọi action admin đều ghi log

|Action| Ghi log|
|--|--|
|Create Action| news.create|
|Update Action| news.update|
|Delete Action| news.delete|
|Login Action| admin.login|
|Change Settings| settings.update|
|Restore Backup| backup.restore|

AuditService.log()

---

### 14. Base Repository (nên có)

repositories/base.repository.js

NewsRepository chỉ thêm

Giảm lặp code.


---

### 15. Tạo module mới sẽ như thế nào?

Ví dụ tạo module FAQs

Tạo file

Thêm permission

Thêm menu

Frontend

Xong.

Không cần suy nghĩ lại kiến trúc.


---

### 16. Chuẩn cuối cùng của Backend

Mỗi module phải có

|Thành phần | Bắt buộc|
|--|--|
|Route | Có|
|Controller | Có|
|Service | Có|
|Repository | Có|
|Validator | Có|
|Permission | Có|
|Audit Log | Có|
|Transaction| Nếu cần|
	

**Không được**

Query DB trong Controller

Business logic trong Route

Validation trong Repository

Response JSON thủ công mỗi nơi một kiểu

Không có transaction

Không có audit log

---