## Bài 054 - Member Domain

--- 

### I. Mục tiêu

Thiết kế toàn bộ Domain dành cho người dùng Website.

Member Domain chỉ quản lý:

- Đăng ký
- Đăng nhập Website
- Hồ sơ thành viên
- Avatar
- Session
- Refresh Token
- Email Verification
- Password Reset

Không quản lý:

- Admin
- RBAC CMS
- Workflow CMS

--- 

### II. Trách nhiệm của Domain

Member Domain chịu trách nhiệm:

Authentication

↓

Profile

↓

Security

↓

Identity

Không chịu trách nhiệm:

News

Pages

Media

Theme

RBAC

--- 

### III. Các bảng

members

member_sessions

member_refresh_tokens

member_login_histories

member_password_histories

member_email_verifications

member_password_resets

Tương lai có thể thêm:

member_social_accounts

member_devices

member_two_factor

--- 

### IV. ERD

members
│
├──────────────┐
│              │
▼              ▼
member_sessions
member_refresh_tokens

│
▼

member_login_histories

│
▼

member_password_histories

│
▼

member_email_verifications

│
▼

member_password_resets

--- 

### V. members

Bảng trung tâm.

| Column            |
| ----------------- |
| id                |
| email             |
| username          |
| password_hash     |
| full_name         |
| avatar_media_id   |
| birthday          |
| gender            |
| phone             |
| status            |
| email_verified_at |
| last_login_at     |
| created_at        |
| updated_at        |
| deleted_at        |

--- 

### VI. Không lưu

Không lưu:

role_id

Không lưu:

permission

Không lưu:

is_admin

Admin và Member là hai Domain hoàn toàn độc lập.

--- 

### VII. Username

Khuyến nghị:

Có username
Unique
Có thể dùng để đăng nhập

Nếu hệ thống chỉ cho đăng nhập bằng email thì vẫn nên giữ username để mở rộng trong tương lai.

--- 

### VIII. Email

- UNIQUE
- INDEX

Đây là định danh chính của Member.

--- 

### IX. Password

Chỉ lưu:

password_hash

Không bao giờ lưu mật khẩu gốc.

Khuyến nghị:

- Argon2id
- bcrypt (nếu chưa dùng Argon2)

--- 

### X. Avatar

Không lưu:

avatar_url

Chuẩn:

avatar_media_id

↓

media.id

--- 

### XI. Status

Khuyến nghị:

pending

active

inactive

locked

Lưu bằng VARCHAR.

--- 

### XII. Birthday

DATE

Không dùng TIMESTAMP.

--- 

### XIII. Gender

Nếu cần.

Khuyến nghị:

male

female

other

prefer_not_to_say

Không dùng số:

1

2

3

--- 

### XIV. member_sessions

| Column           |
| ---------------- |
| id               |
| member_id        |
| session_token    |
| ip_address       |
| user_agent       |
| expired_at       |
| last_activity_at |
| created_at       |

Một Member có nhiều Session.

--- 

### XV. member_refresh_tokens

| Column             |
| ------------------ |
| id                 |
| member_id          |
| refresh_token_hash |
| expired_at         |
| revoked_at         |
| created_at         |

Không lưu Refresh Token dạng plaintext.

--- 

### XVI. member_login_histories

| Column         |
| -------------- |
| id             |
| member_id      |
| ip_address     |
| user_agent     |
| login_at       |
| success        |
| failure_reason |

Dùng để:

- bảo mật
- phát hiện đăng nhập bất thường
- thống kê

--- 

### XVII. member_password_histories

| Column        |
| ------------- |
| id            |
| member_id     |
| password_hash |
| changed_at    |

Ngăn việc dùng lại mật khẩu cũ.

--- 

### XVIII. member_email_verifications

| Column                  |
| ----------------------- |
| id                      |
| member_id               |
| verification_token_hash |
| expired_at              |
| verified_at             |
| created_at              |

Không lưu token gốc.

--- 

### XIX. member_password_resets

| Column           |
| ---------------- |
| id               |
| member_id        |
| reset_token_hash |
| expired_at       |
| used_at          |
| created_at       |

--- 

### XX. Index

members

- email UNIQUE
- username UNIQUE
- status INDEX

member_sessions

INDEX

member_id

--- 

member_refresh_tokens

UNIQUE

refresh_token_hash

--- 

### XXI. Soft Delete

Chỉ:

members

Log không cần Soft Delete.

--- 

### XXII. Quan hệ với Media

members

↓

avatar_media_id

↓

media

--- 

### XXIII. Quan hệ với Localization

Member có thể chọn:

preferred_language_id

↓

languages

Không lưu:

language = "ja"

--- 

### XXIV. Quan hệ với Settings

Khi Member đăng ký:

- Password Policy
- Email Verification
- Session Timeout

đều lấy từ:

settings

Không hard-code.

--- 

### XXV. Quan hệ với Notification

Sau này:

notifications

↓

member_id

--- 

### XXVI. Quan hệ với Workflow

Thông thường:

Không.

Member không tham gia Workflow CMS.

--- 

### XXVII. API

Member Domain sẽ cung cấp:

POST /members/register

POST /members/login

POST /members/logout

POST /members/refresh

POST /members/forgot-password

POST /members/reset-password

POST /members/verify-email

GET /members/me

PUT /members/profile

PUT /members/password

--- 

### XXVIII. Không nên có trong Member Domain

Không lưu:

roles

permissions

pages

news

widgets

menus

workflow

Member Domain chỉ quản lý thành viên.

--- 

### XXIX. Checklist

Sau bài này thống nhất:

- ✅ Member tách hoàn toàn khỏi Admin.
- ✅ Password Hash riêng.
- ✅ Avatar dùng media.
- ✅ Session riêng.
- ✅ Refresh Token riêng.
- ✅ Login History riêng.
- ✅ Password History riêng.
- ✅ Email Verification riêng.
- ✅ Password Reset riêng.
- ✅ Soft Delete chỉ áp dụng cho members.

--- 

### XXX. Điều chỉnh quan trọng cho dự án

Dựa trên yêu cầu của dự án Website du học Nhật, mình đề xuất bổ sung một lớp Member Profile thay vì nhồi mọi thông tin vào bảng members.

**Không nên**

members

full_name
birthday
gender
phone
address
passport_no
education
...

Sau vài năm bảng sẽ rất lớn.

---

**Kiến trúc khuyến nghị**

members
│
└───────1
        │
        ▼
member_profiles

**members**

Chỉ lưu Identity và Authentication:

id
email
username
password_hash
status
email_verified_at
last_login_at
...


**member_profiles**

Lưu thông tin cá nhân:

id
member_id
full_name
full_name_kana
birthday
gender
phone
country_code
avatar_media_id
preferred_language_id
timezone
bio
created_at
updated_at

Lợi ích:

- members luôn nhỏ và truy vấn nhanh.
- Có thể mở rộng member_profiles mà không ảnh hưởng Authentication.
- Dễ thêm các bảng như member_addresses, member_educations, member_passports trong tương lai.

--- 

### XXXI. Chuẩn mở rộng cho Website du học

Do đây là hệ thống tư vấn du học, sau này nhiều khả năng sẽ phát sinh:

members
│
├── member_profiles
├── member_addresses
├── member_educations
├── member_documents
├── member_favorite_schools
├── member_consultations
└── member_application_histories

Vì vậy, members nên chỉ đóng vai trò Identity, còn toàn bộ dữ liệu nghiệp vụ sẽ được tách thành các Domain hoặc bảng chuyên biệt.

Đây sẽ là nền tảng rất tốt để sau này phát triển Member Portal mà không phải thay đổi cấu trúc Authentication ban đầu.

---