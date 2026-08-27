## Bài 036 — Common Columns Standard

### I. Mục tiêu

Sau bài này chúng ta sẽ thống nhất:

Mỗi bảng nên có những cột nào.
Cột nào là bắt buộc.
Cột nào là tùy chọn.
Thứ tự các cột.
Kiểu dữ liệu.
Quy tắc đặt tên.

Từ đây trở đi, mọi bảng trong dự án sẽ tuân theo cùng một cấu trúc.

II. Vì sao cần Common Columns?

Nếu mỗi lập trình viên tự thiết kế:

users
----------
id
name
created_at
updated_at
pages
----------
page_id
title
createdDate
news
----------
news_id
create_time
modify_time

thì:

Repository khó viết.
Migration thiếu nhất quán.
API khó tái sử dụng.
Audit khó triển khai.
Admin CMS khó xây dựng.

Một chuẩn thống nhất sẽ giải quyết tất cả các vấn đề trên.

---

### III. Phân loại Common Columns

Các cột dùng chung được chia thành 5 nhóm:

| Nhóm        | Mục đích                |
| ----------- | ----------------------- |
| Identity    | Định danh               |
| Status      | Trạng thái              |
| Time        | Thời gian               |
| Audit       | Theo dõi người thao tác |
| Soft Delete | Xóa mềm                 |

Trong bài này chúng ta tập trung vào ba nhóm đầu.

IV. Nhóm Identity

Mọi bảng nghiệp vụ đều bắt đầu bằng:

id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY

Ví dụ:

id

Không dùng:

user_id
page_id
news_id

cho Primary Key.

V. Nhóm Status

Không phải bảng nào cũng cần status.

Ví dụ:

languages

có thể không cần.

Nhưng:

pages

news

services

forms

thì nên có.

Chuẩn:

status

Không dùng:

state

flag

mode
Giá trị Status

Không lưu:

1

2

3

4

Khuyến nghị lưu giá trị có ý nghĩa:

draft

pending

approved

published

archived

Hoặc nếu cần tối ưu hiệu năng ở tầng DB, có thể dùng SMALLINT kết hợp hằng số (constant) ở tầng ứng dụng. Chiến lược này sẽ được quyết định thống nhất khi thiết kế từng module.

VI. Nhóm Time

Có hai cột gần như bắt buộc:

created_at

updated_at

Kiểu:

TIMESTAMPTZ

(PostgreSQL: timestamp with time zone)

Không dùng:

TIMESTAMP WITHOUT TIME ZONE
Vì sao dùng TIMESTAMPTZ?

Dự án có:

tiếng Việt
tiếng Nhật
có khả năng mở rộng sang nhiều quốc gia

Sử dụng TIMESTAMPTZ giúp lưu thời điểm tuyệt đối và dễ chuyển đổi theo múi giờ khi hiển thị.

VII. created_at

Ý nghĩa:

Ngày tạo bản ghi.

Không bao giờ sửa.

Ví dụ:

2026-07-21 09:30 UTC
VIII. updated_at

Ý nghĩa:

Ngày cập nhật gần nhất.

Mỗi lần thay đổi dữ liệu:

updated_at

được cập nhật.

IX. Không tạo nhiều cột thời gian giống nhau

Sai:

created_date

created_time

create_at

create_date

Chỉ dùng:

created_at
X. Các cột thời gian theo nghiệp vụ

Chỉ thêm khi module cần.

Ví dụ:

published_at

approved_at

verified_at

expired_at

last_login_at

sent_at

downloaded_at

Không thêm mặc định vào mọi bảng.

XI. Thứ tự cột chuẩn

Khuyến nghị:

id

...

(created data)

...

status

created_at

updated_at

(created_by)

(updated_by)

deleted_at

(deleted_by)

Việc đặt các cột chung ở cuối giúp phần dữ liệu nghiệp vụ dễ đọc hơn.

XII. Ví dụ bảng Pages
id

code

slug

status

created_at

updated_at
XIII. Ví dụ bảng Languages
id

code

name

is_default

created_at

updated_at

Không cần status nếu ngôn ngữ luôn tồn tại hoặc chỉ dùng is_active.

---

### XIV. Ví dụ bảng Media
id

disk_name

mime_type

file_size

created_at

updated_at
XV. Cột bắt buộc và tùy chọn
Bắt buộc
id

created_at

updated_at
Tùy chọn
status

sort_order

is_active

Các cột này chỉ thêm khi nghiệp vụ cần.

XVI. Có nên thêm sort_order cho mọi bảng?

Không.

Chỉ dùng cho các module cần sắp xếp thủ công.

Ví dụ:

Menus
Widgets
Homepage Sections
Banners

Không dùng cho:

Users
Audit Logs
Roles
XVII. Có nên thêm is_active?

Không phải bảng nào cũng cần.

Ví dụ:

languages

nên có:

is_active

Trong khi:

audit_logs

không cần.

XVIII. Có nên thêm remarks hoặc notes?

Chỉ thêm khi đúng nghiệp vụ.

Không đưa vào Common Columns.

XIX. Không đưa URL vào Common Columns

Ví dụ:

thumbnail_url

image_url

Không phải cột dùng chung.

Module nào cần mới thêm, hoặc tốt hơn là tham chiếu media_id.

---

### XX. Chuẩn kiểu dữ liệu

| Cột        | Kiểu                      |
| ---------- | ------------------------- |
| id         | BIGINT                    |
| status     | VARCHAR(30) hoặc SMALLINT |
| created_at | TIMESTAMPTZ               |
| updated_at | TIMESTAMPTZ               |
| is_active  | BOOLEAN                   |
| sort_order | INTEGER                   |


---

### XXI. Mẫu chuẩn

Một bảng nghiệp vụ điển hình:

id

(code)

(name)

(slug)

(status)

(created data)

created_at

updated_at

Ở bài sau sẽ bổ sung:

created_by

updated_by

deleted_at

deleted_by
XXII. Những gì KHÔNG phải Common Columns

Không mặc định thêm:

title

description

slug

thumbnail_media_id

seo_title

language_id

Chúng thuộc về từng module cụ thể.

---

### XXIII. Chuẩn của dự án

| Cột        | Bắt buộc    |
| ---------- | ----------- |
| id         | ✔           |
| created_at | ✔           |
| updated_at | ✔           |
| status     | Theo module |
| is_active  | Theo module |
| sort_order | Theo module |

Audit và Soft Delete sẽ được chuẩn hóa ở bài kế tiếp.

---

### XXIV. Checklist

Sau bài này chúng ta thống nhất:

- ✅ Mọi bảng đều có id.
- ✅ Mọi bảng đều có created_at.
- ✅ Mọi bảng đều có updated_at.
- ✅ TIMESTAMPTZ là chuẩn cho các cột thời gian.
- ✅ status, is_active, sort_order chỉ thêm khi cần.
- ✅ Không đưa cột nghiệp vụ vào Common Columns.
- ✅ Thứ tự các cột phải nhất quán giữa các bảng.

---

### XXV. Ảnh hưởng tới các bài sau

Các bài:

Module Database Design
Migration
Repository
CRUD Generator
Admin CMS

đều sẽ giả định mọi bảng có cùng bộ Common Columns này.

---

### Điều chỉnh mình đề xuất cho toàn bộ dự án

Có một điểm mình muốn thống nhất ngay từ bây giờ để tránh phải sửa sau này:

Không dùng status cho mọi bảng

Mình đề xuất chia thành 3 nhóm bảng:

#### 1. Bảng cấu hình (Configuration)

Ví dụ:

languages
roles
permissions
settings

Không cần status.

Chỉ cần:

is_active

hoặc thậm chí không cần cả is_active nếu dữ liệu gần như cố định.

---

#### 2. Bảng nội dung (Content)

Ví dụ:

pages
news
services
widgets
forms

Nên có:

status

để hỗ trợ Workflow:

draft
pending
approved
published
archived

---

#### 3. Bảng giao dịch / nhật ký (Transactional & Log)

Ví dụ:

audit_logs
login_histories
notifications
downloads

Thông thường không cần status, vì mỗi bản ghi phản ánh một sự kiện đã xảy ra.

Quy tắc phân loại này sẽ giúp các module sau có cấu trúc hợp lý hơn, tránh tình trạng thêm status hoặc is_active một cách máy móc vào mọi bảng. Đây cũng là nền tảng để Bài 044 – Table Classification phát triển sâu hơn.

---