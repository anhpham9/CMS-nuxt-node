một công ty lớn sẽ đi như sau

```Bash
Business Requirement

↓

System Architecture

↓

Database Design

↓

API Design

↓

UI Design

↓

Coding

↓

Testing

↓

Deploy
```

---

chia toàn bộ project như sau

**Giai đoạn 1**

Architecture

(~20 bài)

không code

chỉ thiết kế

```
001 CMS Overview

002 Database Architecture

003 Authentication

004 RBAC

005 Settings

006 Backend

007 Frontend

008 Design System

009 Theme System

010 Page Builder

011 Media Manager

012 Menu Builder

013 SEO Manager

014 Runtime Theme Engine

015 Widget Engine

016 Form Builder

017 Workflow Engine

018 Notification Center

019 Audit Log

020 Scheduler & Automation
```

---

**Giai đoạn 2**

Database

(~15 bài)

thiết kế database

ERD

Indexes

FK

Naming Convention

Audit

Soft Delete

...

---

**Giai đoạn 3**

Backend

Express

REST API

Permission

Authentication

Media

...

---

**Giai đoạn 4**

Nuxt Frontend

Theme

CMS

Admin

Public

...

---

**Giai đoạn 5**

Deployment

Docker

CI/CD

Backup

Restore

Monitoring

Security

...

---

# Giai đoạn 1 - Thiết kế kiến trúc

## Bài 001 - Thiết kế toàn bộ hệ thống

**Mục tiêu**

Không viết code.

Chỉ thiết kế.

### 1. Kiến trúc tổng thể


```Bash
                    Internet

                        │

                  Nginx Reverse Proxy

                ┌───────┴────────┐

                │                │

          Nuxt Frontend     Express API

                │                │

                └───────┬────────┘

                        │

                  PostgreSQL

                        │

                  Cloudinary

                        │

                    Redis (sau này)


```

---

### 2. Các nhóm chức năng

**Public Website**

```Bash
Trang chủ

Giới thiệu

Dịch vụ

Tin tức

Danh mục tin

Liên hệ

FAQ

Tìm kiếm

404
```

---

**Member Portal**

```Bash
Đăng ký

Đăng nhập

Quên mật khẩu

Đổi mật khẩu

Thông tin cá nhân

Đổi avatar

Upload tài liệu

Download tài liệu

Xem dịch vụ

Thông báo

Lịch sử hoạt động

```

---

**Admin CMS**

```Bash
Dashboard

Quản lý người dùng

Vai trò

Phân quyền

Tin tức

Danh mục

Dịch vụ

Trang tĩnh

Media

Tài liệu

Menu

Theme

Settings

Audit Logs

Notifications

Backup

```

---

### 3. Module

Mỗi chức năng là một module.

```Bash
Auth

Users

Roles

Permissions

News

Categories

Services

Pages

Contacts

Media

Documents

Theme

Menu

Settings

Notifications

Logs

Backup

```

Không viết code lẫn nhau.

Ví dụ

News không được query sang Users.

Phải thông qua Service.

---

---

### 4. Frontend

Sau này toàn bộ frontend chỉ có 4 layout.

```Bash
layouts

public.vue

member.vue

admin.vue

empty.vue

```

---

### 5. Middleware


```Bash
middleware

guest.ts

member.ts

admin.ts

```

---

**guest**

```Bash
/login

/register

/forgot-password

```

---

**member**

```Bash
/member/\*\*

```

---

**admin**

```Bash
/admin/\*\*

```

---

### 6. Components


```Bash
components

ui

layout

public

member

admin

```

---

**ui**

```Bash
Button

Input

Card

Modal

Table

Pagination

Badge

Avatar

Dropdown

Toast

Loading

Skeleton

Tabs

Drawer

Alert

Switch

Checkbox

```

---

### 7. Composables

```Bash
useAuth()

useTheme()

useModal()

useToast()

usePagination()

useTable()

usePermission()

useUpload()

useDownload()

```

---

### 8. Pinia

```Bash

stores

auth.ts

theme.ts

user.ts

notification.ts

settings.ts
```

---

### 9. Backend


```Bash
Controller

↓

Service

↓

Repository

↓

PostgreSQL

```

---

**Ví dụ**

```Bash
LoginController

↓

AuthService

↓

UserRepository

↓

PostgreSQL

```

---

### 10. Theme

Toàn bộ website không hardcode màu.

```CSS
background:var(--primary);

```

---

### 11. Dark Mode

Chỉ đổi variables.

Không có CSS riêng.

```CSS
:root{

--background:white;

}

.dark{

--background:#121212;

}

```

---

### 12. Database

Sau này sẽ có khoảng 25–35 bảng.

```Bash
users

roles

permissions

role_permissions

user_permissions

news

categories

services

contacts

documents

uploads

pages

settings

theme_settings

menus

menu_items

notifications

audit_logs

activity_logs

media_assets

```

---

### 13. API

```Bash
/api/public

/api/member

/api/admin

```

---

### 14. Assets

```Bash
assets

css

images

icons

fonts

```

---

### 15. CSS

```Bash
variables.css

base.css

utilities.css

animations.css

```

CSS của component đi cùng component.

---

### 16. Deploy

Sau này VPS chỉ có

```Bash
deploy.sh

deploy-ci.sh

backup-db.sh

restore-db.sh

rollback.sh

logs.sh

status.sh

```