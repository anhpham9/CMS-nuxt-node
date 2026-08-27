## Bài 037 — Audit & Soft Delete Standard

### I. Mục tiêu

Sau bài này chúng ta thống nhất:

Chuẩn Audit Columns.
Chuẩn Soft Delete.
Khi nào dùng.
Khi nào không dùng.
Cách thiết kế Foreign Key cho Audit.
Quy tắc áp dụng cho toàn bộ Database.
II. Audit là gì?

Audit là khả năng trả lời các câu hỏi:

Ai tạo?
Ai sửa?
Ai xóa?
Khi nào?
Có thể khôi phục không?

Ví dụ:

Trang "Giới thiệu"

↓

Ai sửa hôm qua?

↓

Admin nào?

Database phải trả lời được.

III. Audit gồm những gì?

Chuẩn của dự án:

created_at

created_by_admin_id

updated_at

updated_by_admin_id

Lưu ý:

Audit trong CMS được thực hiện bởi Admin, không phải Member.

IV. Vì sao dùng *_admin_id?

Dự án của bạn tách biệt:

admins

và

users
admins: đăng nhập CMS.
users: đăng nhập khu vực thành viên.

Vì chỉ Admin được phép chỉnh sửa nội dung CMS, nên:

created_by_admin_id

updated_by_admin_id

deleted_by_admin_id

rõ ràng và không gây nhầm lẫn.

Nếu sau này có module do Member tạo (ví dụ: bình luận, hồ sơ cá nhân...), bảng đó có thể dùng:

created_by_user_id

theo đúng nghiệp vụ.

V. created_by_admin_id

Ý nghĩa:

Admin tạo bản ghi.

Ví dụ:

id = 5

tham chiếu:

admins.id
VI. updated_by_admin_id

Admin sửa gần nhất.

Ví dụ:

updated_by_admin_id = 12
VII. deleted_by_admin_id

Admin thực hiện thao tác xóa mềm.

Ví dụ:

deleted_by_admin_id = 8
VIII. Foreign Key Audit

Ví dụ:

created_by_admin_id BIGINT

FK:

admins(id)

Tương tự:

updated_by_admin_id BIGINT

deleted_by_admin_id BIGINT

---

### IX. Có bắt buộc FK không?

Có.

Khuyến nghị:

FOREIGN KEY

để đảm bảo dữ liệu nhất quán.

Nếu Admin bị xóa:

Không cascade.

Nên dùng:

ON DELETE SET NULL

để vẫn giữ lịch sử.

X. Soft Delete là gì?

Soft Delete:

Không xóa bản ghi khỏi Database.

Chỉ đánh dấu:

deleted_at

Ví dụ:

deleted_at

2026-08-10

Nghĩa là:

Đã bị xóa.

XI. Vì sao không DELETE thật?

Ví dụ:

News

↓

Delete

Sau một tuần:

Khôi phục lại bài đó.

Nếu DELETE thật:

Không thể.

Soft Delete:

Khôi phục rất dễ.

XII. Chuẩn Soft Delete

Dùng hai cột:

deleted_at

deleted_by_admin_id

Không dùng:

is_deleted
XIII. Vì sao không dùng is_deleted?

Sai:

is_deleted = true

Không biết:

Khi nào xóa?
Ai xóa?

Đúng:

deleted_at

deleted_by_admin_id

Nếu:

deleted_at IS NULL

↓

Chưa bị xóa.

---

### XIV. Có cần cả is_deleted và deleted_at?

Không.

Chỉ cần:

deleted_at

là đủ.

XV. Có nên DELETE thật?

Chỉ với:

cache
queue
session
token hết hạn
bảng log có chính sách lưu trữ

Các bảng nghiệp vụ:

Không DELETE thật.

XVI. Truy vấn mặc định

Mọi Repository mặc định:

WHERE deleted_at IS NULL

Ví dụ:

SELECT *
FROM pages
WHERE deleted_at IS NULL;
XVII. Khôi phục dữ liệu

Restore:

deleted_at = NULL

deleted_by_admin_id = NULL

Không tạo bản ghi mới.

XVIII. Audit History có đủ không?

Không.

Audit Columns chỉ lưu:

Lần sửa gần nhất.

Ví dụ:

updated_by_admin_id

không cho biết:

sửa lần 1
sửa lần 2
sửa lần 3

Điều này sẽ được giải quyết bằng bảng:

audit_logs

ở các phase sau.

---

### XIX. Audit Columns ≠ Audit Log

Audit Columns:

created_at

updated_at

Audit Log:

admin

↓

Action

↓

Before

↓

After

Hai khái niệm khác nhau.

XX. Có áp dụng cho mọi bảng?

Không.

Ví dụ:

languages

settings

pages

news

services

menus

Có.

Một số bảng trung gian thuần túy:

admin_roles

role_permissions

Thông thường:

Không cần Audit.

XXI. Có áp dụng Soft Delete cho mọi bảng?

Không.

Ví dụ:

audit_logs

Không cần.

login_histories

Không cần.

notifications

Tùy nghiệp vụ.

---

### XXII. Thứ tự cột chuẩn

Khuyến nghị:

id

...

Business Columns

...

status

created_at
created_by_admin_id

updated_at
updated_by_admin_id

deleted_at
deleted_by_admin_id

Giữ thứ tự thống nhất cho mọi bảng.

XXIII. Mẫu bảng chuẩn
id

code

title

slug

status

created_at
created_by_admin_id

updated_at
updated_by_admin_id

deleted_at
deleted_by_admin_id
XXIV. Quan hệ
admins
   │
   ├──────────────┐
   │              │
created_by_admin_id
updated_by_admin_id
deleted_by_admin_id

---

### XXV. Chuẩn của dự án

| Cột                 | Bắt buộc    |
| ------------------- | ----------- |
| created_at          | ✔           |
| created_by_admin_id | Theo module |
| updated_at          | ✔           |
| updated_by_admin_id | Theo module |
| deleted_at          | Theo module |
| deleted_by_admin_id | Theo module |


---

### XXVI. Những bảng không áp dụng đầy đủ

Ví dụ:

admin_roles
role_permissions

Có thể chỉ cần:

created_at

hoặc không cần Audit nếu chỉ là bảng nối thuần túy.

---

### XXVII. Checklist

Sau bài này chúng ta thống nhất:

- ✅ Audit sử dụng *_by_admin_id.
- ✅ Member (users) không dùng để Audit CMS.
- ✅ Soft Delete dùng deleted_at.
- ✅ Không dùng is_deleted.
- ✅ deleted_by_admin_id lưu người xóa.
- ✅ Repository mặc định lọc deleted_at IS NULL.
- ✅ Audit Columns không thay thế Audit Log.
- ✅ Không áp dụng máy móc cho mọi bảng.

---

### XXVIII. Ảnh hưởng tới các bài sau

Các module như:

- Pages
- News
- Services
- Menus
- Widgets
- Themes
- Media
- Forms

đều sẽ áp dụng chuẩn Audit và Soft Delete này.

---

### Điều chỉnh quan trọng mình đề xuất

Sau khi xem toàn bộ kiến trúc CMS của bạn (Public, Member, Admin), mình đề xuất chuẩn hóa Audit theo actor, thay vì chỉ theo bảng admins.

Thay vì mặc định:
created_by_admin_id
updated_by_admin_id
deleted_by_admin_id

hãy áp dụng quy tắc:

Dữ liệu do Admin quản lý (Pages, News, Services, Menus...):
created_by_admin_id
updated_by_admin_id
deleted_by_admin_id

Dữ liệu do Member tạo (ví dụ: hồ sơ cá nhân, tài liệu người dùng tải lên, bình luận...):
created_by_user_id
updated_by_user_id
deleted_by_user_id

Điều này giúp phản ánh đúng nghiệp vụ và tránh việc ép mọi bảng đều tham chiếu admins.

Trong các module CMS mà chúng ta sẽ thiết kế sau này, mặc định vẫn dùng *_by_admin_id, còn các module Member sẽ dùng *_by_user_id khi phù hợp. Đây là quy tắc nhất quán và dễ mở rộng hơn cho toàn bộ hệ thống.

---