## Bài 068 - Settings Domain

---

### I. Mục tiêu

Settings Domain quản lý

System Settings
Group
Definition
Value
Validation
Scope

Không quản lý

Theme
Widget
Localization
SMTP
II. Trách nhiệm
Definition

↓

Value

↓

Validation

↓

Cache
III. Kiến trúc
setting_groups
       │
       ▼
setting_definitions
       │
       ▼
setting_values

Có thể mở rộng

setting_histories

setting_scopes
IV. Các bảng
setting_groups

setting_definitions

setting_values

Mở rộng

setting_histories

setting_scopes

---

### V. setting_groups

Aggregate Root.

| Column     |
| ---------- |
| id         |
| code       |
| name       |
| sort_order |

Ví dụ

general

company

seo

smtp

security

member

media

---

### VI. setting_definitions

Định nghĩa Setting.

| Column          |
| --------------- |
| id              |
| group_id        |
| key             |
| label           |
| data_type       |
| default_value   |
| validation_rule |
| is_public       |

Ví dụ

site_name
company_email
maintenance_mode

---

### VII. key

Ví dụ

site_name

company_phone

smtp_host

smtp_port

google_tag_manager

upload_max_size

Không đổi.

VIII. data_type

Ví dụ

string

text

number

boolean

json

media

color

email

url

Không đoán kiểu dữ liệu.

IX. default_value

Ví dụ

true

hoặc

25
X. validation_rule

Ví dụ

required

email

url

min:1

max:255

Có thể dùng JSON.

XI. is_public
true

↓

Frontend được đọc.

false

↓

Chỉ Backend.

Ví dụ

SMTP Password.

---

### XII. setting_values

Giá trị thực tế.

| Column        |
| ------------- |
| id            |
| definition_id |
| scope_type    |
| scope_id      |
| value         |
| updated_at    |

Ví dụ

site_name

↓

Du học Nhật

---

### XIII. Không lưu cột riêng

Sai

site_name

company_name

company_email

...

Đúng

setting_values
XIV. scope_type

Ví dụ

system

site

tenant

language

Chuẩn bị Multi Tenant.

XV. scope_id

Ví dụ

1

Nếu chỉ có một Website

↓

luôn là 1.

---

### XVI. setting_histories

Khuyến nghị.

| Column           |
| ---------------- |
| id               |
| setting_value_id |
| old_value        |
| new_value        |
| changed_by       |
| changed_at       |

Có thể Rollback.

---

### XVII. setting_scopes

Nếu Multi Tenant.

| Column |
| ------ |
| id     |
| code   |
| name   |

Ví dụ

default

company_a

company_b

---

### XVIII. Quan hệ với Theme

Theme không nằm trong Settings.

Ví dụ

setting

↓

active_theme_id

↓

Theme Domain.

XIX. Quan hệ với Localization
default_language

↓

Language Domain.

XX. Quan hệ với Media

Logo

↓

media_file_id

Không lưu URL.

XXI. Quan hệ với SEO
default_meta_image

↓

Media.

XXII. Quan hệ với Notification

SMTP

↓

Settings.

Notification chỉ đọc.

---

### XXIII. API
GET /settings

GET /settings/public

PUT /settings

GET /settings/groups

---

### XXIV. CMS

Settings Manager

General
Company
SEO
SMTP
Security
Upload
Cache
Maintenance

---

### XXV. Index

setting_definitions

UNIQUE(key)

---

setting_values

UNIQUE(definition_id,scope_type,scope_id)

---

### XXVI. Soft Delete

Không.

Setting nên Disable.

---

### XXVII. Checklist

Sau bài này thống nhất

- ✅ Group riêng.
- ✅ Definition riêng.
- ✅ Value riêng.
- ✅ Validation riêng.
- ✅ Scope riêng.
- ✅ History riêng.
- ✅ Cache được.

---

### XXVIII. Điều chỉnh quan trọng

Đây là phần rất nhiều CMS thiếu.

Không đọc Database mỗi Request

Sai

Frontend

↓

SELECT settings

↓

Mỗi Request.

---

Đúng

Settings

↓

Cache

↓

Frontend

Ví dụ

Redis.

Hoặc Memory.

---

### XXIX. Public Settings

Không phải Setting nào cũng trả về Frontend.

Ví dụ

Được phép

site_name

company_phone

company_email

facebook

youtube

---

Không được phép

smtp_password

jwt_secret

cloudinary_secret

database_password

Do đó

is_public

là rất quan trọng.

---

### XXX. Strong Data Type

Không lưu tất cả dưới dạng String rồi tự ép kiểu.

Khuyến nghị khi đọc Setting:

boolean

↓

true

Không phải

"true"

---

number

↓

25

Không phải

"25"

Service sẽ parse theo data_type.

---

### XXXI. Cache Strategy

Khuyến nghị.

Settings

↓

Redis

↓

Memory

↓

API

Khi Update

↓

Clear Cache.

---

### XXXII. Versioning

Có thể thêm

setting_versions

Nếu cần Audit cực mạnh.

Thông thường

setting_histories

là đủ.

---

### XXXIII. Settings Categories

Khuyến nghị chia rõ.

General

Company

Localization

Media

SEO

SMTP

Security

Member

Upload

Backup

Maintenance

Analytics

Social

API

Không để tất cả trong một trang.

---

### XXXIV. Điều chỉnh quan trọng cho kiến trúc của dự án

Ở Phase 01, chúng ta đã thống nhất:

theme_settings

là Key Value.

Điều này không mâu thuẫn.

Lý do:

Theme Setting là:

Theme Runtime

Ví dụ

primary_color

button_radius

font_size

Đây là dữ liệu của Theme.

---

System Setting là:

SMTP

Company

Analytics

Upload

...

Đây là dữ liệu của System.

Hai Domain khác nhau.

Không nên dùng chung bảng.

---

### XXXV. Kiến trúc cuối cùng
setting_groups
│
├── setting_definitions
│
├── setting_values
│
├── setting_histories
│
├── setting_scopes
│
└── Cache Layer

---

### XXXVI. Điều chỉnh cuối cùng (khuyến nghị)

Để đồng bộ với các Domain khác (Localization, Theme, Notification...), mình khuyến nghị không đặt cột default_value là kiểu TEXT cho mọi trường hợp.

Thay vào đó:

default_value vẫn có thể lưu dạng chuỗi trong cơ sở dữ liệu để đơn giản.
Nhưng ở tầng Service, giá trị luôn được chuyển đổi theo data_type.
Với các cấu hình phức tạp (ví dụ JSON cấu hình Analytics), nên dùng JSONB cho value hoặc tạo thêm cột value_json thay vì nhồi toàn bộ vào chuỗi.

Điều này giúp:

Không phải tự parse thủ công ở nhiều nơi.
Giảm lỗi khi thay đổi cấu hình.
Tương thích tốt với PostgreSQL.

---

### XXXVII. Kiến trúc hoàn chỉnh
setting_groups
│
├── setting_definitions
│
├── setting_values
│      ├── scope_type
│      ├── scope_id
│      └── value
│
├── setting_histories
│
├── setting_scopes
│
└── Cache Layer (Redis/Memory)

---

### XXXVIII. Tổng kết Phase 04 – Domain Modeling

Sau bài 068, Phase 04 đã hoàn thành đầy đủ các Domain cốt lõi:

Admin Domain
RBAC Domain
Member Domain
Media Domain
Localization Domain
Page Domain
News Domain
Menu Domain
Widget Domain
Theme Domain
Form Domain
Contact Domain
Notification Domain
Workflow Domain
Search Domain
SEO Domain
Settings Domain

Lưu ý về đánh số: Trong lộ trình hiện tại, các Domain kết thúc ở 068 – Settings Domain. Nếu trước đó có chênh lệch số thứ tự giữa các cuộc trao đổi, bạn nên coi 068 là bài cuối của Phase 04 và cập nhật lại mục lục để các số thứ tự khớp với các tài liệu đã hoàn thiện. Điều này sẽ giúp các Phase sau (Phase 05, 06...) có đánh số liên tục và dễ quản lý.

---