## Bài 035 - BIGINT Primary Key Strategy



### I. Mục tiêu

Sau bài này chúng ta sẽ thống nhất:

Kiểu Primary Key cho toàn bộ hệ thống.
Cách sinh ID.
Khi nào dùng BIGINT.
Khi nào KHÔNG dùng BIGINT.
Chuẩn Foreign Key.
Chiến lược mở rộng trong tương lai.

Đây sẽ là chuẩn áp dụng cho tất cả các module của dự án.

II. Vai trò của Primary Key

Primary Key là định danh duy nhất của một bản ghi.

Ví dụ:

admins

| id | username |
| -- | -------- |
| 1  | admin    |
| 2  | editor   |

id không mang ý nghĩa nghiệp vụ.

Không nên suy luận:

id = 5

↓

Admin thứ 5

Điều đó không đúng.

Primary Key chỉ có nhiệm vụ:

duy nhất (Unique)
ổn định (Immutable)
tham chiếu (Reference)
III. Các lựa chọn phổ biến

Hiện nay có các kiểu:

INT

BIGINT

UUID

ULID

Snowflake

NanoID

Composite Key

---

### IV. So sánh

| Kiểu      | Ưu điểm                | Nhược điểm         |
| --------- | ---------------------- | ------------------ |
| INT       | nhỏ                    | nhanh hết phạm vi  |
| BIGINT    | rất lớn, nhanh         | tăng tuần tự       |
| UUID      | phân tán               | index lớn, khó đọc |
| ULID      | sắp xếp theo thời gian | dài                |
| Snowflake | phân tán               | cần ID Generator   |
| Composite | đúng nghiệp vụ         | FK phức tạp        |


---

### V. Vì sao không dùng INT?

INT tối đa:

2,147,483,647

Khoảng 2,1 tỷ bản ghi.

Nghe có vẻ rất lớn.

Nhưng hãy tính:

audit_logs

notifications

page_views

activity_logs

Những bảng log có thể tăng rất nhanh trong nhiều năm vận hành.

Thiết kế ngay từ đầu bằng BIGINT sẽ tránh việc phải chuyển đổi sau này.

VI. BIGINT

BIGINT:

9,223,372,036,854,775,807

Khoảng:

9.22 × 10^18

Gần như không thể hết trong thực tế.

VII. Vì sao chọn BIGINT?

Dự án của bạn là:

Website

↓

Public

↓

Member

↓

Admin CMS

↓

REST API

↓

Node.js

↓

PostgreSQL

↓

Cloudinary

Không phải:

Distributed Database

↓

Multi-region

↓

Offline Sync

BIGINT phù hợp hơn UUID.

VIII. Ưu điểm của BIGINT
1. Index nhỏ

BIGINT:

8 byte

UUID:

16 byte

Index BIGINT nhỏ hơn, cache hiệu quả hơn.

2. JOIN nhanh

Foreign Key:

BIGINT

JOIN nhanh hơn so với UUID.

3. Debug dễ

Ví dụ:

page_id = 15

Rất dễ đọc.

UUID:

550e8400-e29b-41d4-a716-446655440000

Khó đọc và khó trao đổi khi debug.

4. SQL dễ viết

Ví dụ:

WHERE id = 15

đơn giản hơn rất nhiều.

IX. Nhược điểm của BIGINT

ID tăng tuần tự.

Ví dụ:

1

2

3

4

Có thể đoán được số lượng bản ghi.

Đây là vấn đề ở tầng Public API, không phải Database.

Chúng ta sẽ xử lý ở Phase API bằng Public ID hoặc Slug.

---

### X. BIGINT không phải Public ID

Database:

id = 125

Public Website:

/about/study-japan

Hoặc:

/news/how-to-apply

Người dùng không nhìn thấy id.

XI. Có nên dùng UUID ở API?

Có thể.

Ví dụ:

public_id
8JQ4K9X2

Hoặc:

A7P9LM2Q

Đây là một trường riêng.

Không thay thế Primary Key.

XII. ID Generator

PostgreSQL sẽ sinh ID bằng:

GENERATED ALWAYS AS IDENTITY

Không dùng:

SERIAL

Lý do:

chuẩn SQL hiện đại
quản lý sequence tốt hơn
PostgreSQL khuyến nghị
XIII. Ví dụ
id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY

Đây sẽ là chuẩn cho mọi bảng.

XIV. Foreign Key

Mọi Foreign Key:

page_id BIGINT
language_id BIGINT
media_id BIGINT

Không dùng INT lẫn BIGINT.

Kiểu dữ liệu phải đồng nhất.

XV. Junction Table

Ví dụ:

admin_roles

| admin_id | role_id |

Cả hai đều là:

BIGINT
XVI. Translation Table

Ví dụ:

page_translations
page_id BIGINT

language_id BIGINT
XVII. Media
thumbnail_media_id BIGINT

banner_media_id BIGINT
XVIII. Sequence

Mỗi bảng có sequence riêng.

Ví dụ:

pages_id_seq

admins_id_seq

roles_id_seq

Thông thường PostgreSQL quản lý tự động với IDENTITY.

XIX. Không reset ID

Sai:

DELETE

↓

RESET SEQUENCE

Trong Production.

ID không cần liên tục.

Có khoảng trống là bình thường.

---

### XX. Không tái sử dụng ID

Ví dụ:

User 25

↓

Delete

↓

User mới

↓

id = 25

Không được phép.

ID đã cấp không bao giờ cấp lại.

XXI. Import dữ liệu

Khi import:

giữ nguyên ID nếu migrate hệ thống.
để PostgreSQL sinh ID nếu tạo mới.

Không chỉnh sequence thủ công nếu không thực sự cần.

XXII. Backup & Restore

Sau khi restore, sequence phải đồng bộ.

Ví dụ:

SELECT setval(...)

chỉ dùng khi cần.

Nếu dùng pg_dump/pg_restore đúng cách, PostgreSQL sẽ tự khôi phục giá trị sequence.

XXIII. Khi nào KHÔNG dùng BIGINT?

Một số bảng trung gian không cần cột id.

Ví dụ:

admin_roles

Có thể dùng:

PRIMARY KEY

(admin_id, role_id)

Thay vì:

id
admin_id
role_id

Điều này sẽ được phân tích kỹ hơn ở bài về Junction Table.

XXIV. Kiến trúc ID của dự án
PostgreSQL
        │
        ▼
IDENTITY
        │
        ▼
BIGINT
        │
        ▼
Repository
        │
        ▼
REST API

---

### XXV. Quy chuẩn của dự án

| Thành phần  | Chuẩn                        |
| ----------- | ---------------------------- |
| Primary Key | BIGINT                       |
| Foreign Key | BIGINT                       |
| Identity    | GENERATED ALWAYS AS IDENTITY |
| Public ID   | Nếu cần, dùng cột riêng      |
| UUID        | Không dùng làm PK            |
| SERIAL      | Không dùng cho bảng mới      |


---

### XXVI. Checklist

Sau bài này thống nhất:

- ✅ Toàn bộ Primary Key dùng BIGINT.
- ✅ Toàn bộ Foreign Key dùng BIGINT.
- ✅ Sử dụng GENERATED ALWAYS AS IDENTITY.
- ✅ Không dùng UUID làm Primary Key.
- ✅ Không dùng SERIAL cho bảng mới.
- ✅ Không reset hoặc tái sử dụng ID.
- ✅ Public ID (nếu cần) là một cột riêng, không thay thế Primary Key.
- ✅ Junction Table có thể không cần cột id nếu khóa chính tổng hợp phù hợp.

---

### Điều chỉnh cho phù hợp với dự án của bạn

Có một điểm mình muốn điều chỉnh so với nhiều hướng dẫn phổ biến.

**Quy tắc về Junction Table**

Nhiều tài liệu khuyên:

admin_roles

id
admin_id
role_id

Tuy nhiên, với kiến trúc Enterprise CMS của bạn, mình đề xuất quy tắc sau:

- Junction Table thuần túy (pure many-to-many):
    - Không có cột id.
    - Dùng Primary Key tổng hợp (Composite Primary Key).
    - Ví dụ:
admin_roles

PRIMARY KEY (admin_id, role_id)
- Junction Table có dữ liệu nghiệp vụ bổ sung (ví dụ: assigned_at, assigned_by_admin_id, expires_at...):
    - Có cột id BIGINT.
    - Thêm UNIQUE(admin_id, role_id) nếu cần đảm bảo không trùng.

Quy tắc này giúp Database vừa tối ưu, vừa linh hoạt, và sẽ được áp dụng xuyên suốt các module như role_permissions, page_widgets, user_favorite_news, service_categories... trong các phase tiếp theo.

---