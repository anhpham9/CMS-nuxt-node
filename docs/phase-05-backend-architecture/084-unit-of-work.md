## Bài 084 - Unit of Work

---

### I. Mục tiêu

Sau bài này bạn phải hiểu:

Unit of Work là gì?
Vì sao cần Unit of Work?
Transaction nên mở ở đâu?
Repository có được commit không?
Một Use Case có nhiều Repository hoạt động như thế nào?
Dự án của chúng ta sẽ áp dụng UoW ra sao?
II. Vấn đề nếu không có Unit of Work

Ví dụ.

Publish một bài viết.

Use Case gồm:

1. Update News

2. Insert Notification

3. Insert Audit Log

Application.

NewsRepository.save()

↓

NotificationRepository.save()

↓

AuditRepository.save()

Nếu bước 2 lỗi.

News

OK

Notification

FAILED

Audit

Không chạy

Database sẽ thành:

News

Published

Notification

Không có

Audit

Không có

Dữ liệu bị sai.

III. Transaction là gì?

Transaction đảm bảo:

Hoặc tất cả thành công.

Hoặc.

Tất cả rollback.

Ví dụ.

BEGIN

↓

UPDATE NEWS

↓

INSERT NOTIFICATION

↓

INSERT AUDIT

↓

COMMIT

Nếu lỗi.

ROLLBACK
IV. Unit of Work là gì?

Unit of Work là:

Đối tượng chịu trách nhiệm quản lý Transaction cho một Use Case.

Không phải cho từng Repository.

Mà cho toàn bộ Use Case.

V. Một Unit of Work tương ứng một Use Case

Ví dụ.

Create News

↓

Một Transaction.

Publish News

↓

Một Transaction.

Delete Member

↓

Một Transaction.

---

### VI. Repository không mở Transaction

Sai.

Repository

↓

BEGIN

↓

INSERT

↓

COMMIT

Nếu Repository tự commit.

Không thể rollback nhiều Repository cùng lúc.

VII. Transaction nằm ở đâu?

Trong kiến trúc của chúng ta.

Transaction nằm ở:

Application Layer

Không nằm:

Controller
Repository
Domain
VIII. Luồng xử lý
Controller

↓

Application Service

↓

Unit Of Work

↓

Repository A

↓

Repository B

↓

Repository C

↓

Commit
IX. Repository không commit

Repository chỉ làm.

INSERT

UPDATE

DELETE

Không gọi.

COMMIT
X. Repository không rollback

Repository cũng không gọi.

ROLLBACK

Toàn bộ do Unit of Work quản lý.

XI. Ví dụ
Publish News

Use Case.

Update News

↓

Insert Notification

↓

Insert Audit

Nếu Audit lỗi.

↓

Rollback toàn bộ.

XII. Repository dùng chung Transaction

Giả sử.

NewsRepository

và.

AuditRepository

Phải dùng cùng.

Transaction Context

Không mở hai Transaction riêng.

XIII. Transaction Context

Có thể hình dung.

Transaction

↓

Repository A

↓

Repository B

↓

Repository C

Tất cả cùng chia sẻ.

Một Connection.

XIV. Unit of Work Interface

Ví dụ.

interface UnitOfWork {

    begin()

    commit()

    rollback()

}

Sau này có thể mở rộng.

XV. Ai tạo Unit of Work?

Bootstrap.

↓

Inject.

↓

Application Service.

Không phải Repository.

XVI. Unit of Work và Repository

Có hai cách phổ biến.

Cách 1

Repository nhận Transaction.

repository.save(news, tx)
Cách 2

Repository lấy Transaction từ Context.

Đối với dự án này, mình ưu tiên Context để giảm việc truyền tx khắp nơi.

---

### XVII. Unit of Work và Domain

Domain hoàn toàn không biết.

Transaction

Domain chỉ xử lý Business.

XVIII. Unit of Work và Controller

Controller cũng không biết.

BEGIN

hay.

COMMIT

Controller chỉ gọi Service.

XIX. Khi nào mở Transaction?

Chỉ mở khi có thay đổi dữ liệu.

Ví dụ.

Create

Update

Delete

Publish

Các Use Case chỉ đọc.

Get Detail

Search

List

Thông thường không cần Transaction.

XX. Một Transaction nên ngắn

Không nên.

BEGIN

↓

Gửi Mail

↓

Upload File

↓

Gọi API khác

↓

COMMIT

Transaction sẽ giữ Connection rất lâu.

Đúng.

BEGIN

↓

SQL

↓

COMMIT

↓

Gửi Mail
XXI. Không đưa việc chậm vào Transaction

Sai.

BEGIN

↓

Cloudinary Upload

↓

Redis

↓

SMTP

↓

COMMIT

Đúng.

Upload trước

↓

BEGIN

↓

Save DB

↓

COMMIT

Hoặc:

BEGIN

↓

Save DB

↓

COMMIT

↓

Queue gửi Mail
XXII. Unit of Work và Event

Nếu dùng Domain Event.

Thường.

Commit

↓

Publish Event

Không publish trước Commit.

XXIII. Nested Transaction

Ví dụ.

Service A.

↓

Service B.

↓

Service C.

Không nên.

Mỗi Service tự mở Transaction.

Chỉ Service ngoài cùng.

↓

Mở Transaction.

XXIV. Một Use Case = Một Transaction

Đây là nguyên tắc rất quan trọng.

Không.

Một Use Case

↓

3 Transaction

Đúng.

Một Use Case

↓

Một Transaction
XXV. Unit of Work Folder

Ví dụ.

shared/

application/

UnitOfWork.ts

Implementation.

shared/

infrastructure/

PostgresUnitOfWork.ts
XXVI. Quan hệ với Repository
Application Service
        │
        ▼
   Unit of Work
    ├───────────────┐
    ▼               ▼
NewsRepository  AuditRepository
    │               │
    └──────┬────────┘
           ▼
      PostgreSQL
XXVII. Điều chỉnh cho dự án

Đây là điểm mình muốn thống nhất.

Chúng ta không tạo Transaction trong Repository.

Ví dụ sai.

save(news){

   BEGIN

   INSERT

   COMMIT

}

Repository chỉ thực hiện câu lệnh SQL.

Việc mở và đóng Transaction luôn thuộc về Application Service thông qua Unit of Work.

XXVIII. Đọc dữ liệu có cần Unit of Work?

Thông thường.

Không.

Ví dụ.

Search News

Get Detail

List Schools

Không cần.

Chỉ khi có yêu cầu đặc biệt (ví dụ cần mức cô lập giao dịch cao hoặc nhiều truy vấn phải nhất quán tuyệt đối) mới cân nhắc dùng Transaction cho thao tác đọc.

XXIX. Ví dụ hoàn chỉnh

Use Case.

Publish News

Luồng.

Controller

↓

PublishNewsService

↓

UnitOfWork.begin()

↓

NewsRepository.save()

↓

NotificationRepository.save()

↓

AuditRepository.save()

↓

UnitOfWork.commit()

Nếu có lỗi.

UnitOfWork.rollback()

---

### XXX. Checklist

Sau bài này chúng ta đã thống nhất:

✅ Một Use Case tương ứng một Unit of Work.
✅ Unit of Work quản lý Transaction.
✅ Repository không commit, không rollback.
✅ Transaction thuộc Application Layer.
✅ Transaction nên ngắn.
✅ Không đưa Mail, Upload, API ngoài vào Transaction.
✅ Đọc dữ liệu thông thường không cần Transaction.

---

### XXXI. Một lưu ý thực tế với Node.js

Trong Node.js, Transaction thường gắn với một database connection.

Điều đó có nghĩa là:

BEGIN

↓

Mọi Repository tham gia Transaction phải dùng chính connection đó.

Đây là lý do Unit of Work thường phải quản lý:

Transaction
Database Connection
Lifetime của Connection

Thay vì để mỗi Repository tự lấy một connection mới từ Pool.

---

### XXXII. Chuẩn bị cho bài tiếp theo

Đến đây chúng ta đã có:

Dependency Injection.
Repository Pattern.
Unit of Work.

Bây giờ chúng ta quay lại tầng trên cùng của Request Lifecycle:

HTTP Request
      │
      ▼
Controller
      ▼
Application Service

Bài 085 – Controller Design sẽ đi sâu vào cách thiết kế Controller theo chuẩn Enterprise:

Mỗi Controller nên có bao nhiêu method?
Controller nhận và trả gì?
Những gì tuyệt đối không được viết trong Controller?
Cách tổ chức Controller để đồng nhất với kiến trúc Use Case mà chúng ta đã xây dựng.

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