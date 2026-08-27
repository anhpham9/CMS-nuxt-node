## Bài 085 - Controller Design

---

### I. Mục tiêu

Sau bài này bạn phải hiểu:

- Controller thực sự là gì?
- Controller nên làm gì?
- Controller không được làm gì?
- Controller nên nhỏ đến mức nào?
- Mỗi Controller nên có bao nhiêu action?
- Cách tổ chức Controller trong dự án của chúng ta.

---

### II. Controller là gì?

Controller là:

**Điểm vào (Entry Point) của một HTTP Request.**

Nó chịu trách nhiệm:

```Bash
HTTP Request

↓

Application Service

↓

HTTP Response
```

Controller không phải nơi xử lý Business.

---

### III. Controller nằm ở đâu?

```Bash
Presentation Layer

    Router
        │
        ▼
   Controller
        │
        ▼
Application Service
```

Controller thuộc Presentation Layer.

---

### IV. Controller chỉ có một nhiệm vụ

Controller chỉ điều phối.

Ví dụ.


```Bash
Nhận Request

↓

Validate cơ bản

↓

Tạo DTO

↓

Gọi Service

↓

Map Response

↓

Trả JSON
```

Hết.

---

### V. Controller không được làm gì?

Không được.

```Bash
SELECT
```

Không được.

```Bash
Business Rule
```

Không được.

```Bash
Workflow
```

Không được.

```Bash
Permission Logic
```

Không được.

```Bash
Transaction
```

Không được.

```Bash
Cloudinary Upload Logic
```

Không được.

```Bash
Send Mail
```

---

### VI. Một Controller chuẩn nhỏ như thế nào?

Controller thường chỉ khoảng:

```Bash
20 ~ 40 dòng
```

Nếu.

```Bash
200 dòng
```

↓

Có vấn đề.

---

### VII. Một Request

Ví dụ.

```Bash
POST /admin/news
```

↓

```Bash
CreateNewsController
```

↓

```Bash
CreateNewsService
```

Không phải.

```Bash
NewsController.create()
```

---

### VIII. Một Controller = Một Use Case

Đây là quyết định kiến trúc của dự án.

Không làm.

```Bash
NewsController

create()

update()

delete()

publish()

preview()

duplicate()

restore()

archive()
```

Mà tách.

```Bash
CreateNewsController

UpdateNewsController

DeleteNewsController

PublishNewsController

PreviewNewsController
```

---

### IX. Vì sao?

Mỗi Use Case.

↓

Một Controller.

Ưu điểm.

- Dễ đọc.
- Dễ test.
- Dễ DI.
- Dễ mở rộng.

---

### X. Luồng xử lý

```Bash
Browser

↓

Router

↓

Controller

↓

Application Service

↓

Repository

↓

Database
```

Controller chỉ đứng ở đầu.

---

### XI. Controller nhận gì?

Controller nhận.

```Bash
HTTP
```

Ví dụ.

```Bash
req.body

req.params

req.query

req.file

req.user
```

---

### XII. Controller trả gì?

Không trả.

```Bash
Entity
```

Không trả.

```Bash
Sequelize Model
```

Chỉ trả.

```Bash
Response DTO
```

---

### XIII. Controller và DTO

Ví dụ.

```Bash
req.body

↓

CreateNewsRequest
```

↓

Service.

---

Service.

↓

```Bash
News
```

↓

```Bash
NewsResponse
```

↓

JSON.

---

### XIV. Controller không biết Repository

Sai.

```Bash
Controller

↓

Repository
```

Đúng.

```Bash
Controller

↓

Application Service
```

---

### XV. Controller không biết Database

Sai.

```Bash
SELECT *
```

Không.

---

Không.

```Bash
INSERT
```

---

Không.

```Bash
UPDATE
```

---

### XVI. Controller không biết Transaction

Sai.

```Bash
BEGIN
```

Không.

---

Sai.

```Bash
COMMIT
```

Không.

---

### XVII. Controller không biết Business

Ví dụ.

```Bash
News có được Publish không?
```

Controller không biết.

↓

Service xử lý.

---

### XVIII. Validation

Controller chỉ xử lý.

```Bash
HTTP Validation
```

Ví dụ.

```Bash
email required

title required
```

---

Business Validation.

↓

Application.

Ví dụ.

```Bash
Slug đã tồn tại?
```

---

### XIX. Mapping

Controller chịu trách nhiệm.

```Bash
HTTP

↓

DTO
```

và.

```Bash
Entity

↓

Response DTO
```

---

### XX. Exception

Controller không bắt.

```Bash
try

catch

Business
```

Thường dùng Global Exception Handler.

---

### XXI. Authentication

Controller không Verify JWT.

Middleware làm.

↓

Controller chỉ nhận.

```Bash
req.user
```

---

### XXII. Authorization

Controller không kiểm tra.

```Bash
Permission
```

Middleware.

Hoặc.

Application.

---

### XXIII. Upload

Controller không Upload.

Sai.

```Bash
Controller

↓

Cloudinary
```

---

Đúng.

```Bash
Controller

↓

Upload Service
```

---

### XXIV. Mail

Controller không gửi.

```Bash
SMTP
```

Đúng.

```Bash
Controller

↓

Mail Service
```

---

### XXV. Controller Folder

Ví dụ.

```Bash
news/

presentation/

controllers/

CreateNewsController.ts

UpdateNewsController.ts

DeleteNewsController.ts
```

---

### XXVI. Router

Router.

```Bash
POST

↓

CreateNewsController
```

Không gọi.

Repository.

---

### XXVII. Dependency

Controller chỉ inject.

```Bash
Application Service
```

Không inject.

```Bash
Repository
```

---

### XXVIII. Logging

Controller không ghi.

```Bash
Business Log
```

Middleware.

Hoặc.

Application.

---

### XXIX. Một ví dụ hoàn chỉnh

```Bash
POST /admin/news

↓

CreateNewsController

↓

CreateNewsRequest DTO

↓

CreateNewsService

↓

Unit Of Work

↓

NewsRepository

↓

PostgreSQL

↓

News Entity

↓

NewsResponse DTO

↓

JSON
```

---

### XXX. Điều chỉnh cho dự án

Đây là một quyết định rất quan trọng.

Chúng ta sẽ dùng:

```Bash
One Controller

=

One Use Case
```

Ví dụ.

```Bash
CreateNewsController
```

chỉ có.

```Bash
execute()
```

Không có.

```Bash
create()

update()

delete()
```

trong cùng Controller.

Điều này giúp Controller cực nhỏ.

---

### XXXI. Vì sao chỉ có execute()?

Controller bản chất chỉ thực hiện một hành động.

Ví dụ.

```Bash
Create News
```

↓

execute()

---

```Bash
Delete News
```

↓

execute()

---

Tên Controller đã mô tả Use Case.

Không cần.

```Bash
delete()
```

lần nữa.

---

### XXXII. Có cần BaseController không?

Đối với dự án này.

Không.

Không tạo.

```Bash
BaseController

↓

CRUD
```

Chỉ có thể có BaseController nếu dùng chung:

- Response helper
- Error helper

Nhưng không chứa Business.

---

### XXXIII. Controller và REST

Ví dụ.

```Bash
POST /admin/news
```

↓

```Bash
CreateNewsController
```

---


```Bash
PUT /admin/news/:id
```

↓

```Bash
UpdateNewsController
```

---

```Bash
DELETE /admin/news/:id
```

↓

```Bash
DeleteNewsController
```

REST chỉ quyết định URL và HTTP Method.

Không quyết định kiến trúc bên trong.

---

### XXXIV. Checklist

Sau bài này chúng ta đã thống nhất:

- ✅ Controller thuộc Presentation Layer.
- ✅ Controller chỉ điều phối Request và Response.
- ✅ Controller không chứa Business Rule.
- ✅ Controller không truy cập Repository.
- ✅ Controller không quản lý Transaction.
- ✅ Mỗi Controller tương ứng một Use Case.
- ✅ Mỗi Controller chỉ có một phương thức execute().
- ✅ Controller nhận Request DTO và trả Response DTO.

---

### XXXV. Một lưu ý thực tế

Nhiều framework (đặc biệt là ASP.NET MVC, Laravel hoặc các tutorial Express) thường tổ chức như sau:

```Bash
NewsController

├── index()
├── show()
├── create()
├── update()
├── delete()
├── publish()
├── archive()
```

Cách này phù hợp với các ứng dụng CRUD nhỏ.

Tuy nhiên, trong hệ thống Enterprise có nhiều Business Rule, một Controller như vậy sẽ nhanh chóng dài hàng trăm dòng và rất khó bảo trì.

Vì vậy, chúng ta chọn mô hình:

```Bash
CreateNewsController

UpdateNewsController

DeleteNewsController

PublishNewsController

ArchiveNewsController
```

Mỗi Controller chỉ có một trách nhiệm, đúng với nguyên tắc Single Responsibility Principle (SRP).

---

### XXXVI. Chuẩn bị cho bài tiếp theo

Đến đây Request đã đi được đến Controller.

Câu hỏi tiếp theo là:

```Bash
Application Service nên được thiết kế như thế nào?
```

Một Service có nên chứa nhiều Use Case?

Có nên tạo NewsService với hàng chục phương thức, hay mỗi Use Case có một Service riêng?

Đó chính là nội dung của 086 – Service Design, nơi chúng ta sẽ thống nhất cách tổ chức toàn bộ tầng Application theo đúng triết lý Clean Architecture và Use Case-Oriented Design.

---