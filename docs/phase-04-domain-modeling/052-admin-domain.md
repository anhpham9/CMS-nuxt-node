## Bài 052 - Admin Domain

--- 

### I. Mục tiêu

Thiết kế toàn bộ Domain dành cho người quản trị CMS.

Lưu ý:

Đây không phải User.

Chúng ta đã thống nhất ngay từ đầu:

Website

├── Public

├── Members

└── Admin CMS

Admin và Member hoàn toàn tách biệt.

--- 

### II. Trách nhiệm của Admin Domain

Admin Domain quản lý:

Đăng nhập CMS
Hồ sơ Admin
Avatar
Phiên đăng nhập
Refresh Token
2FA (tương lai)
Activity
RBAC

Không quản lý:

Customer
Member
Website User

--- 

### III. Các bảng trong Domain

Admin Domain gồm:

admins

admin_sessions

admin_refresh_tokens

admin_login_histories

admin_password_histories

Tương lai có thể thêm

admin_two_factor

admin_devices

admin_api_keys

--- 

### IV. ERD

admins
   │
   ├──────────────┐
   │              │
   ▼              ▼
admin_sessions
admin_refresh_tokens

   │
   ▼

admin_login_histories

   │
   ▼

admin_password_histories

--- 

### V. admins

Đây là bảng trung tâm.

admins

--- 

### VI. admins

Khuyến nghị

| Column            |
| ----------------- |
| id                |
| username          |
| email             |
| phone             |
| password_hash     |
| full_name         |
| avatar_media_id   |
| status            |
| last_login_at     |
| email_verified_at |
| created_by        |
| updated_by        |
| created_at        |
| updated_at        |
| deleted_at        |


--- 

### VII. Không lưu

Không lưu

role_name

Không lưu

permission

Không lưu

is_super_admin

RBAC sẽ quản lý riêng ở bài 053.

--- 

### VIII. Username

Nên có

username

Unique.

Không đổi sau khi tạo (khuyến nghị).

--- 

### IX. Email

Unique.

Index.

Có thể dùng để đăng nhập.

--- 

### X. Phone

Unique nếu hệ thống yêu cầu.

Nếu chỉ dùng để liên hệ thì không cần UNIQUE.

--- 

### XI. Password

Không lưu

password

Chỉ lưu

password_hash

Hash bằng:

Argon2id

Nếu chưa dùng được thì:

bcrypt

--- 

### XII. Avatar

Không lưu

avatar_url

Chuẩn:

avatar_media_id

↓

media.id

--- 

### XIII. Status

Không dùng ENUM.

Khuyến nghị

active

inactive

locked

Lưu bằng VARCHAR và kiểm tra bằng Backend Validation hoặc Master Data nếu sau này cần mở rộng.

--- 

### XIV. created_by

FK

↓

admins

Self Reference.

--- 

### XV. updated_by

↓

admins

--- 

### XVI. deleted_at

Có.

Không xóa cứng Admin.

--- 

### XVII. last_login_at

Lưu lần đăng nhập cuối.

Không cần query log.

--- 

### XVIII. email_verified_at

Cho tương lai.

--- 

### XIX. admin_sessions

Quản lý phiên.

| Column           |
| ---------------- |
| id               |
| admin_id         |
| session_token    |
| ip_address       |
| user_agent       |
| expired_at       |
| last_activity_at |
| created_at       |


--- 

### XX. Một Admin

↓

N Session.

admins

1

↓

N

admin_sessions

--- 

### XXI. admin_refresh_tokens

Nếu dùng JWT.

| Column             |
| ------------------ |
| id                 |
| admin_id           |
| refresh_token_hash |
| expired_at         |
| revoked_at         |
| created_at         |

Không lưu refresh token dạng plaintext.

--- 

### XXII. admin_login_histories

Lịch sử đăng nhập.

| Column         |
| -------------- |
| id             |
| admin_id       |
| ip_address     |
| user_agent     |
| login_at       |
| success        |
| failure_reason |


--- 

### XXIII. Password History

admin_password_histories

| Column        |
| ------------- |
| id            |
| admin_id      |
| password_hash |
| changed_at    |

Để ngăn dùng lại mật khẩu cũ.

--- 

### XXIV. Index

admins

username

Unique.

--- 

email

Unique.

--- 

status

Index.

--- 

### XXV. Sessions

Index

admin_id

session_token

--- 

### XXVI. Refresh Token

Index

admin_id

--- 

refresh_token_hash

Unique.

--- 

### XXVII. Login History

Index

admin_id

login_at

--- 

### XXVIII. FK
admin_sessions

↓

admin_id

↓

admins

--- 

admin_refresh_tokens

↓

admins

--- 

admin_login_histories

↓

admins

--- 

### XXIX. Soft Delete

Chỉ

admins

Các bảng log không cần soft delete.

Có thể xóa theo chính sách lưu trữ.

--- 

### XXX. Quan hệ với Media

admins

↓

avatar_media_id

↓

media

--- 

### XXXI. Quan hệ với RBAC

Chưa lưu:

role_id

Trong bài này.

Bài sau sẽ thiết kế:

admin_roles

roles

permissions

đầy đủ.

--- 

### XXXII. Quan hệ với Notification

Sau này:

notifications

↓

admin_id

--- 

### XXXIII. Quan hệ với Audit

Tất cả:

created_by

updated_by

↓

admins

--- 

### XXXIV. Quan hệ với Workflow

Admin

↓

Approve

↓

Workflow.

Không lưu trong bảng admins.

--- 

### XXXV. API

Admin Domain sẽ cung cấp:

POST /admin/login

POST /admin/logout

POST /admin/refresh

GET /admin/me

PUT /admin/profile

PUT /admin/password

--- 

### XXXVI. CMS

Admin Domain ảnh hưởng:

- Login
- Header
- Avatar
- Profile
- Security
- Session Management

--- 

### XXXVII. Không nên có trong Admin Domain

Không lưu:

roles

permissions

menus

notifications

settings

Chúng là Domain khác.

--- 

### XXXVIII. Checklist

Sau bài này thống nhất:

- ✅ Admin tách hoàn toàn khỏi Member.
- ✅ Dùng password_hash.
- ✅ Avatar dùng avatar_media_id.
- ✅ Session tách bảng.
- ✅ Refresh Token tách bảng.
- ✅ Login History tách bảng.
- ✅ Password History tách bảng.
- ✅ Soft Delete cho admins.
- ✅ FK đầy đủ.

--- 

### XXXIX. Điều chỉnh quan trọng cho dự án

Sau khi xem toàn bộ kiến trúc của bạn, mình đề xuất không đưa mọi thông tin quản trị vào bảng admins mà chia thành 4 lớp dữ liệu.

#### 1. Identity

admins

Chỉ lưu danh tính:

id
username
email
password_hash
full_name
avatar_media_id
status

---

#### 2. Authentication

admin_sessions

admin_refresh_tokens

Chỉ phục vụ xác thực.

Không lưu vào admins.

---

#### 3. Security

admin_login_histories

admin_password_histories

Theo dõi bảo mật.

Sau này có thể thêm:

admin_two_factor
admin_devices
admin_security_events

---

#### 4. Authorization

Không nằm trong Admin Domain.

Toàn bộ phân quyền sẽ nằm ở RBAC Domain.

Quan hệ sẽ là:

admins
    │
    ▼
admin_roles
    │
    ▼
roles
    │
    ▼
role_permissions
    │
    ▼
permissions

Điều này giúp Authentication (đăng nhập) và Authorization (phân quyền) được tách biệt rõ ràng.

--- 

### XL. Chuẩn hóa Domain theo kiến trúc DDD

Để các Domain sau thống nhất, từ bài này trở đi mỗi Domain sẽ luôn được chia thành:

| Layer          | Ví dụ trong Admin Domain                            |
| -------------- | --------------------------------------------------- |
| Identity       | `admins`                                            |
| Authentication | `admin_sessions`, `admin_refresh_tokens`            |
| Security       | `admin_login_histories`, `admin_password_histories` |
| Authorization  | Thuộc RBAC Domain (bài 053)                         |

Đây sẽ là mẫu thiết kế mà chúng ta tiếp tục áp dụng cho các Domain như Members, Media, Pages, News và các Domain khác trong những bài tiếp theo.

---