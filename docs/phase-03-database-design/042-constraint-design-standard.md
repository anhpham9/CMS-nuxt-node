## Bài 042 - Constraint Design Standard


### I. Mục tiêu

Sau bài này chúng ta thống nhất:

Các loại Constraint.
Khi nào dùng.
Khi nào không dùng.
Chuẩn đặt tên.
Constraint Strategy cho toàn bộ hệ thống.

---

### II. Constraint là gì?

Constraint là quy tắc mà PostgreSQL tự kiểm tra.

Ví dụ:

price

>= 0

Nếu lưu:

-500

Database sẽ từ chối.

Không cần Backend.

---

### III. Các loại Constraint

PostgreSQL hỗ trợ:

| Constraint  | Mục đích                   |
| ----------- | -------------------------- |
| PRIMARY KEY | Định danh                  |
| FOREIGN KEY | Quan hệ                    |
| UNIQUE      | Không trùng                |
| CHECK       | Điều kiện                  |
| NOT NULL    | Bắt buộc                   |
| DEFAULT     | Giá trị mặc định           |
| EXCLUDE     | Quan hệ đặc biệt (ít dùng) |


---

### IV. NOT NULL

Ví dụ:

title

luôn phải có.

title VARCHAR(255) NOT NULL

Không nên:

title NULL

rồi kiểm tra bằng Backend.

V. Khi nào dùng NOT NULL?

Bắt buộc:

code
name
slug
created_at
updated_at

Ví dụ:

slug VARCHAR(255) NOT NULL

---

### VI. Khi nào cho phép NULL?

Ví dụ:

thumbnail_media_id

Có thể chưa upload ảnh.

↓

Cho phép NULL.

VII. UNIQUE

Ví dụ:

admins.username

Không được trùng.

UNIQUE(username)

---

### VIII. Email
UNIQUE(email)

Áp dụng:

admins
users
IX. Code
languages.code

themes.code

roles.code

↓

UNIQUE.

---

### X. Slug

Thông thường:

pages.slug

↓

UNIQUE.

XI. Composite UNIQUE

Localization.

Sai:

/about

JP

/about

VI

Nếu slug được quản lý theo từng ngôn ngữ, nên dùng:

(language_id,slug)

UNIQUE.

Nếu slug là duy nhất toàn hệ thống thì chỉ cần UNIQUE(slug). Quyết định này phải thống nhất từ đầu.

---

### XII. Translation

Ví dụ:

page_translations

Không được có:

Page 5

JP

hai lần.

↓

UNIQUE(page_id,language_id)
XIII. CHECK

Ví dụ:

price >= 0
CHECK(price>=0)

---

### XIV. Sort Order
CHECK(sort_order>=0)
XV. Rating

Ví dụ:

1-5
CHECK(rating BETWEEN 1 AND 5)
XVI. Percentage
CHECK(percent>=0 AND percent<=100)

---

### XVII. File Size
CHECK(file_size>=0)
XVIII. Status

Có nên CHECK?

Ví dụ:

draft

published

archived

Có thể:

CHECK(status IN (...))

Nhưng với hệ thống lớn:

Không khuyến nghị.

Lý do:

Sau này thêm:

pending

↓

Phải ALTER TABLE.

Khuyến nghị:

Validation ở Backend.

Hoặc dùng bảng Dictionary.

---

### XIX. DEFAULT

Ví dụ:

created_at

DEFAULT now()
XX. updated_at

Có thể dùng Trigger.

Không cần DEFAULT.

XXI. Boolean

Ví dụ:

is_active BOOLEAN DEFAULT TRUE
XXII. Integer

Ví dụ:

sort_order INTEGER DEFAULT 0
XXIII. Text

Không:

DEFAULT ''

trừ khi có lý do rõ ràng.

Ưu tiên:

NULL.

---

### XXIV. Constraint Naming

Không dùng tên ngẫu nhiên.

Chuẩn:

pk_

fk_

uq_

chk_
XXV. Primary Key
pk_pages

pk_news
XXVI. Foreign Key
fk_news_category

fk_pages_language

---

### XXVII. Unique
uq_users_email

uq_admins_username

uq_languages_code
XXVIII. Check
chk_news_rating

chk_media_file_size

chk_pages_sort_order
XXIX. Default Naming

Không cần đặt tên.

XXX. Có dùng CHECK mọi nơi?

Không.

Ví dụ:

status

Không nên.

Ví dụ:

price>=0

Nên.

---

### XXXI. Có dùng Trigger thay CHECK?

Không.

CHECK luôn đơn giản hơn.

XXXII. Constraint và Backend Validation

Backend:

Kiểm tra nghiệp vụ.

Database:

Bảo vệ dữ liệu.

Hai lớp cùng tồn tại.

Ví dụ:

Backend:

Password >= 8 ký tự

Database:

NOT NULL

---

### XXXIII. Constraint và API

Nếu API lỗi.

Database vẫn bảo vệ.

Ví dụ:

API gửi:

price=-100

↓

DB từ chối.

---

### XXXIV. Constraint cho Localization
languages.code

↓

UNIQUE.

page_translations

(page_id,language_id)

↓

UNIQUE.

XXXV. Constraint cho Media
disk_name

↓

UNIQUE.

Cloudinary Public ID cũng nên UNIQUE nếu được dùng làm khóa tham chiếu.

---

### XXXVI. Constraint cho Theme
themes.code

↓

UNIQUE.

---

### XXXVII. Constraint cho Menu

Nếu có:

parent_id

Không cần CHECK.

Đã có FK.

---

### XXXVIII. Checklist

Sau bài này thống nhất:

✅ NOT NULL cho dữ liệu bắt buộc.
✅ UNIQUE cho code, slug, email, username.
✅ Composite UNIQUE cho Translation.
✅ CHECK cho dữ liệu số.
✅ Không lạm dụng CHECK với status.
✅ DEFAULT cho giá trị mặc định hợp lý.
✅ Đặt tên Constraint theo chuẩn.
✅ Backend Validation không thay thế Constraint.

---

### XXXIX. Điều chỉnh quan trọng cho dự án

Sau khi xem toàn bộ kiến trúc CMS của bạn, mình đề xuất bổ sung thêm một quy tắc mà các hệ thống Enterprise thường áp dụng:

Chia Constraint thành 3 tầng

#### 1. Database Constraint (bắt buộc)

Không phụ thuộc ứng dụng.

Ví dụ:

NOT NULL
UNIQUE
PRIMARY KEY
FOREIGN KEY
CHECK(price>=0)

---

#### 2. Business Validation (Backend)

Thuộc nghiệp vụ.

Ví dụ:

Slug không được trùng trong cùng Website.

Không được publish nếu chưa có thumbnail.

Không được xóa Role đang là Super Admin.

Không đưa vào Database.


---

#### 3. UI Validation (Frontend)

Chỉ để nâng cao trải nghiệm.

Ví dụ:

Email sai định dạng.

Password quá ngắn.

Tên quá dài.

Frontend không có quyền quyết định dữ liệu hợp lệ.

Đây là mô hình 3 lớp Validation mà mình khuyến nghị dùng xuyên suốt toàn bộ dự án:

Nuxt (UI Validation)
        │
        ▼
Node.js API (Business Validation)
        │
        ▼
PostgreSQL (Database Constraint)

Nhờ vậy:

Frontend thân thiện với người dùng.
Backend xử lý đầy đủ nghiệp vụ.
Database luôn đảm bảo tính toàn vẹn dữ liệu, kể cả khi API hoặc Frontend có lỗi.

---

### Một điểm cần điều chỉnh so với bài trước

Ở Bài 041, chúng ta đã thống nhất sử dụng Partial Index cho các bảng có deleted_at.

Điều này ảnh hưởng trực tiếp đến UNIQUE.

Ví dụ:

users.email

Nếu dùng Soft Delete, bạn thường muốn:

Người dùng A bị xóa mềm (deleted_at có giá trị).
Có thể tạo người dùng mới với cùng email.

Khi đó không nên dùng:

UNIQUE(email)

Mà nên dùng Partial Unique Index:

CREATE UNIQUE INDEX uq_users_email_active
ON users(email)
WHERE deleted_at IS NULL;

Tương tự với:

admins.username
pages.slug (nếu cho phép tái sử dụng sau khi xóa mềm)
themes.code
languages.code (nếu hỗ trợ vô hiệu hóa và tái tạo)

Đây là một chuẩn rất quan trọng của PostgreSQL mà chúng ta sẽ áp dụng xuyên suốt các module sau này để Constraint và Soft Delete hoạt động hài hòa với nhau.

---