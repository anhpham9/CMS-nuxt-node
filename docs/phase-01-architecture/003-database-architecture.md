## Bài 003 - Thiết kế Database chi tiết

**Mục tiêu**

Không tạo bảng.

Chỉ thiết kế.

---

**Module Authentication**

Mình sẽ chia như sau

```Bash
Authentication

├── Admin Authentication
│
│      admins
│      admin_refresh_tokens
│      admin_login_histories
│      admin_two_factor
│      admin_password_reset_tokens
│
└── Member Authentication
       users
       user_refresh_tokens
       user_login_histories
       user_password_reset_tokens

```

Độc lập hoàn toàn.

---

**Admin**

Đây là người quản trị.

```Bash
# admins

id

username

password

email

phone

avatar

role_id

is_active

last_login

last_login_ip

failed_login_attempts

locked_until

created_at

updated_at

created_by

updated_by

```

Giải thích

id
```
BIGSERIAL
```
username
```
varchar(50)

UNIQUE
```
email
```
varchar(255)

UNIQUE
```
password
```
bcrypt
```
avatar
```
Cloudinary URL
```
role_id
```
FK

roles.id
```
is_active
```
boolean
```
failed_login_attempts
```
Đếm số lần sai.
```
locked_until
```
Khóa 30 phút.
```
created_by
```
Admin nào tạo.
```
updated_by
```
Admin nào sửa.
```

---

**User**

Đây là khách hàng.

Không liên quan Role.

```Bash

users
---------
id
email
password
status
email_verified
email_verified_at
last_login
created_at
updated_at

user_profiles
--------------
user_id
full_name
avatar
phone
birthday
gender
address
city
country
bio
...

```

---

**Role**

```Bash
roles

--------

id

name

code

description

is_system

is_active

created_at

updated_at

created_by

updated_by

deleted_at

```

Ví dụ

```
Super Admin

Admin

Editor

Content Manager

Support

Marketing
```

is_system

```
true
```

không được xóa


---

**Permission**

```Bash
# permissions

id

module

action

code

description

group_name

is_system

created_at

updated_at

```

Ví dụ

```
News

Create

news.create
```

---

**Role Permission**

```Bash
# role_permissions

role_id

permission_id

```

Many To Many

---

**Admin Refresh Token**

```Bash
# admin_refresh_tokens

id

admin_id

token

expired_at

created_at

```

---

**User Refresh Token**

```Bash
# user_refresh_tokens

id

user_id

token

expired_at

created_at

```

---

**Admin Login History**

```Bash
# admin_login_histories

id

admin_id

ip

browser

device

country

success

created_at

```

---

**User Login History**

```Bash
# user_login_histories

id

user_id

ip

browser

device

created_at

```

---

**Admin 2FA**

```Bash
# admin_two_factor

id

admin_id

secret

backup_codes

enabled

created_at

```

---

**Password Reset**

Admin

```Bash
admin_password_reset_tokens

```

User

```Bash
user_password_reset_tokens

```

---

**User Sessions**

```Bash
# user_sessions

id
user_id
refresh_token
device
ip
expired_at
created_at

```

---

**Admin Sessions**

```Bash
# admin_sessions

id
admin_id
refresh_token
device
ip
expired_at
created_at

```

---

### Quan hệ

```Bash
admins

    │

    │ 1

    ▼

roles

    │

    │ n

    ▼

role_permissions

    ▲

    │

permissions

```

User

```Bash
users

↓

login history

↓

refresh token

```

---

**Middleware**

Admin

```Bash
adminAuth

```

Member

```Bash
memberAuth

```

---

**JWT**

Admin

```JSON
{
  "admin_id": 1,
  "role_id": 2
}

```

User

```JSON
{
  "user_id": 1005
}

```

---