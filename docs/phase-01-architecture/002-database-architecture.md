## BÀI 002 - Thiết kế Database Framework

**Mục tiêu**

Thiết kế một database có thể dùng được cho:

```Bash
Website công ty
Website trường học
Website du học
Website bệnh viện
Website bán hàng (mở rộng)
CRM (mở rộng)

không phải sửa cấu trúc.

```

---

**Quy tắc 1**

Chia database thành các module


```Bash
Authentication

Authorization

CMS

Media

Theme

Settings

Notification

Logs

Member

System

```

---

**Module Authentication**

Chỉ phục vụ đăng nhập.

Các bảng


```Bash
users

refresh_tokens

password_reset_tokens

email_verification_tokens

two_factor_secrets

login_histories

```

---

**Module Authorization**


```Bash
roles

permissions

role_permissions

user_permissions

```

---

**Module CMS**


```Bash
pages

news

news_categories

services

service_categories

contacts

faqs

banners

```

---

**Module Member**


```Bash

member_profiles

member_documents

member_uploads

member_services

member_notifications
```

---

**Module Theme**


```Bash
theme_settings

theme_presets

```

---

**Module Media**


```Bash
media_assets

media_folders

```

---

**Module System**


```Bash
settings

menus

menu_items

languages

```

---

**Module Logs**


```Bash
audit_logs

activity_logs

system_logs

```

---

**Module Notification**


```Bash
notifications

notification_templates

notification_queue

```

---

**Quan hệ giữa các module**

```Bash
users
   │
   ├──────────────┐
   │              │
roles         member_profiles
   │
permissions

news
   │
categories

services
   │
service_categories

menus
   │
menu_items

theme_settings

settings

media_assets

```

---

**Quy tắc đặt tên bảng**

```Bash
users

news_categories

media_assets

member_profiles

```

---

**Quy tắc đặt Primary Key**

Mọi bảng đều

```Bash
id

```

---

**Quy tắc khóa ngoại**

Tên khóa ngoại luôn là

```Bash
# xxx_id

role_id

user_id

category_id

service_id

created_by

updated_by
```

---

**Quy tắc Timestamp**

Mọi bảng đều có

```Bash
created_at

updated_at

deleted_at
```

---

**Quy tắc Audit**

Mọi bảng đều có

```Bash
created_by

updated_by

# Ví dụ

users

----------------

id

username

...

created_by

updated_by
```

---

**Quy tắc Status**

```Bash
is_active boolean

```

Nếu nhiều trạng thái

```Bash
status smallint

# Ví dụ

0 Draft

1 Published

2 Archived

```

---

**Chuẩn hóa News**

Không lưu category dạng text.


```Bash
news

category_id

```

---

**Chuẩn hóa Services**

```Bash
services

service_categories

```

---

**Chuẩn hóa Menu**

Không hardcode menu.

```Bash
menus

menu_items

# Ví dụ

Main Menu

Footer Menu

Member Menu

Admin Menu

```

---

**Chuẩn hóa Settings**

```Bash
settings

--key

--value

```

---

**Chuẩn hóa Theme**

Tách riêng

```Bash
theme_settings

```

---

**Chuẩn hóa Upload**

Sau này 1 tin có nhiều ảnh.

```Bash
media_assets

--entity_type

--entity_id

```

---

**Chuẩn hóa Notification**

Một thông báo

```Bash

notifications
```

Một user

```Bash

user_notifications
```

---

**Chuẩn hóa Audit**

```Bash
audit_logs

# Ví dụ

UPDATE NEWS

DELETE USER

LOGIN

LOGOUT

```

---

**Quy tắc Index**

Ví dụ

```Bash
username

email

slug

created_at

category_id

role_id

```

đều tạo Index.

---

**Chuẩn BIGINT**

```Bash
id BIGSERIAL PRIMARY KEY

```

Ưu điểm:

- Nhanh.
- Dễ debug.
- Hiệu năng tốt.

---