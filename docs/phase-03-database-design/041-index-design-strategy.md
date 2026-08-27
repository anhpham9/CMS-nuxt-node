## Bài 041 - Index Design Strategy

---

### I. Mục tiêu

Sau bài này chúng ta sẽ thống nhất:

Khi nào tạo Index.
Khi nào không tạo.
Các loại Index trong PostgreSQL.
Chuẩn đặt tên.
Composite Index.
Partial Index.
Full Text Search Index.
Index Strategy cho toàn bộ CMS.

---

### II. Index là gì?

Index giống như mục lục của một cuốn sách.

Không có Index:

1000 trang

↓

Đọc từ đầu

Có Index:

↓

Tra mục lục

↓

Đến đúng trang

Database cũng hoạt động tương tự.

III. Khi nào cần Index?

Index giúp tăng tốc:

WHERE
JOIN
ORDER BY
GROUP BY
DISTINCT
EXISTS


Ví dụ:

SELECT *
FROM news
WHERE slug='study-japan';

Nếu slug có Index:

↓

Tìm gần như ngay lập tức.

---

### IV. Index không miễn phí

Index:

✔ đọc nhanh

Nhưng:

INSERT chậm hơn
UPDATE chậm hơn
DELETE chậm hơn
chiếm dung lượng

Không tạo Index tràn lan.

V. Những cột nên Index

Luôn Index:

Primary Key
Foreign Key
Slug
Code
Email
Username

Ví dụ:

admins.username

users.email

pages.slug

news.slug
VI. Primary Key

PostgreSQL tự tạo:

PRIMARY KEY

↓

B-Tree Index

Không cần tạo thêm.

---

### VII. Foreign Key

PostgreSQL không tự tạo Index cho Foreign Key.

Ví dụ:

category_id

Bạn phải tự tạo:

CREATE INDEX idx_news_category_id
ON news(category_id);

Đây là quy tắc bắt buộc.

VIII. UNIQUE

Ví dụ:

email
UNIQUE

↓

PostgreSQL tự tạo Index.

Không tạo thêm.

IX. Slug

Ví dụ:

/about

/services

/news/abc

↓

Luôn Index.

---

### X. Code

Ví dụ:

language.code

role.code

theme.code

↓

Luôn Index.

XI. created_at

Có nên Index?

Nếu thường xuyên:

ORDER BY created_at DESC

↓

Có.

Ví dụ:

News

Media

Audit Logs

---

### XII. updated_at

Nếu Dashboard thường sắp xếp:

Mới cập nhật

↓

Có thể Index.

XIII. status

Ví dụ:

WHERE status='published'

rất thường gặp.

↓

Index.

---

### XIV. language_id

Localization.

Ví dụ:

WHERE language_id=2

↓

Index.

XV. Composite Index

Ví dụ:

WHERE

status='published'

AND language_id=2

Thay vì:

2 Index riêng.

Tạo:

(status, language_id)

---

### XVI. Thứ tự Composite Index

Sai:

(language_id,status)

nếu truy vấn chủ yếu là:

status

↓

language

Thứ tự phải phản ánh truy vấn thực tế.

XVII. Ví dụ
WHERE

status='published'

ORDER BY

published_at DESC

Composite:

(status,published_at)
XVIII. Partial Index

PostgreSQL hỗ trợ:

WHERE deleted_at IS NULL

Ví dụ:

CREATE INDEX idx_news_active
ON news(status)
WHERE deleted_at IS NULL;

Rất phù hợp với Soft Delete.

---

### XIX. Expression Index

Ví dụ:

LOWER(email)
CREATE INDEX idx_email_lower
ON users(LOWER(email));

Hỗ trợ tìm kiếm không phân biệt hoa thường.

XX. Full Text Search

PostgreSQL:

GIN Index

Ví dụ:

search_vector

↓

GIN.

---

### XXI. JSONB

Nếu sau này:

settings.value

lưu JSONB.

↓

GIN Index.

XXII. Không Index cột ít dùng

Ví dụ:

description

content

notes

Không nên.

---

### XXIII. Không Index cột thay đổi liên tục

Ví dụ:

view_count

nếu cập nhật hàng giây.

Cần cân nhắc.

XXIV. Tên Index

Chuẩn:

idx_table_column

Ví dụ:

idx_news_slug

idx_news_category_id

idx_pages_status

idx_admins_username

---

### XXV. Composite Index Naming

Ví dụ:

idx_news_status_language

idx_pages_status_slug
XXVI. UNIQUE Naming

Chuẩn:

uq_table_column

Ví dụ:

uq_admins_username

uq_users_email

uq_pages_slug
XXVII. Foreign Key Naming

Theo bài trước:

fk_news_category

fk_pages_language

---

### XXVIII. Có Index mọi cột không?

Không.

Ví dụ:

Sai:

id

title

content

summary

description

created_at

updated_at

đều Index.

Điều này làm INSERT/UPDATE chậm đáng kể.

---

### XXIX. Chiến lược Index của dự án

| Cột        | Index       |
| ---------- | ----------- |
| id         | PK          |
| slug       | ✔           |
| code       | ✔           |
| username   | ✔           |
| email      | ✔           |
| status     | Theo module |
| created_at | Theo module |
| updated_at | Theo module |
| FK         | ✔           |


---

### XXX. Index cho Soft Delete

Do hầu hết các truy vấn đều lọc:

WHERE deleted_at IS NULL

Có hai lựa chọn:

#### Cách 1

Composite:

(status,deleted_at)

#### Cách 2

Partial Index.

Khuyến nghị:

Partial Index

Hiệu quả hơn trong PostgreSQL.

---

### XXXI. Index cho Localization

Ví dụ:

page_translations

Composite:

(page_id,language_id)

Đồng thời:

UNIQUE(page_id,language_id)

↓

UNIQUE sẽ tự sinh Index.

Không tạo thêm Index trùng lặp.

XXXII. Index cho Menu

Ví dụ:

parent_id

sort_order

Composite:

(parent_id,sort_order)

---

### XXXIII. Index cho Widget

Ví dụ:

page_id

position

sort_order

Composite:

(page_id,position,sort_order)

---

### XXXIV. Checklist

Sau bài này thống nhất:

✅ Không Index mọi cột.
✅ PK tự có Index.
✅ FK luôn tạo Index.
✅ UNIQUE không tạo Index lần hai.
✅ Slug, Code, Username, Email luôn Index.
✅ Dùng Composite Index theo truy vấn thực tế.
✅ Ưu tiên Partial Index cho bảng Soft Delete.
✅ Dùng GIN cho Full Text Search và JSONB.
✅ Đặt tên Index theo chuẩn.

---

### XXXV. Điều chỉnh quan trọng cho dự án

Sau khi xem toàn bộ lộ trình CMS của bạn, mình đề xuất bổ sung một quy tắc quan trọng mà nhiều tài liệu không đề cập:

#### Thiết kế Index theo Repository, không theo bảng

Đừng đặt câu hỏi:

Bảng này có những cột nào?

Hãy đặt câu hỏi:

Repository sẽ truy vấn bảng này như thế nào?

Ví dụ:

Repository của News có:

WHERE status='published'
AND language_id=?
ORDER BY published_at DESC
LIMIT 20;

Ngay từ giai đoạn thiết kế Database, ta đã có thể xác định Index phù hợp:

(status, language_id, published_at DESC)

Tương tự:

- MenuRepository → (parent_id, sort_order)
- MediaRepository → (folder_id, created_at DESC)
- AuditLogRepository → (admin_id, created_at DESC)
- UserRepository → (email), (username)

Như vậy, Index được thiết kế dựa trên hành vi truy vấn của ứng dụng, không phải chỉ dựa trên cấu trúc bảng. Đây là cách tiếp cận mà các hệ thống lớn thường áp dụng vì giúp tối ưu hiệu năng ngay từ khi thiết kế, thay vì chờ đến lúc hệ thống chậm mới bổ sung Index.

---