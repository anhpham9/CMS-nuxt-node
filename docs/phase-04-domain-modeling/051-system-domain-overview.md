thiết kế:

- Business Domain
- ERD
- Table
- Relationship
- Aggregate
- Database
- API ảnh hưởng
- CMS ảnh hưởng

đầy đủ

# Phase 04

phase-04-domain-modeling/

051-system-domain-overview.md

052-admin-domain.md

053-rbac-domain.md

054-member-domain.md

055-media-domain.md

056-localization-domain.md

057-page-domain.md

058-news-domain.md

059-menu-domain.md

060-widget-domain.md

061-theme-domain.md

062-form-domain.md

063-contact-domain.md

064-notification-domain.md

065-workflow-domain.md

066-search-domain.md

067-seo-domain.md

068-settings-domain.md

069-dashboard-domain.md

070-domain-best-practices.md
070-system-integration-overview.md

Khoảng 20 bài.

---

## Tại sao thêm 051 System Domain Overview?

Đây là điều mình muốn bổ sung.

Trước khi thiết kế từng Domain riêng lẻ, chúng ta cần nhìn toàn hệ thống.

Ví dụ:

                 Admin
                    │
                    │
             RBAC
                    │
                    │
    ┌───────────────┼───────────────┐
    │               │               │
 Pages          News           Services
    │               │               │
    └──────┬────────┘               │
           │                        │
       Translation                  │
           │                        │
           ├───────────────┐        │
           │               │        │
         Media         Workflow     │
           │               │        │
           └───────────────┘        │
                    │
                 Settings
                    │
                  Theme

Nếu không có sơ đồ tổng quan này thì khi thiết kế từng Domain sẽ rất dễ bị lệch.

--- 

## Bài 051 - System Domain Overview

--- 

### I. Mục tiêu

Sau bài này chúng ta sẽ xác định:

Toàn bộ Business Domain.
Ranh giới (Boundary) của từng Domain.
Domain nào phụ thuộc Domain nào.
Domain nào được phép tham chiếu Domain nào.
Quy tắc giao tiếp giữa các Domain.

Đây sẽ là bản đồ tổng thể trước khi đi vào thiết kế chi tiết từng Domain.

--- 

### II. Domain là gì?

Domain là một nhóm chức năng có cùng mục tiêu nghiệp vụ, không đơn thuần là một bảng dữ liệu.

Ví dụ:

Media
Pages
News
Members
Workflow

Mỗi Domain có:

Database riêng (nhiều bảng)
Service riêng
API riêng
Logic nghiệp vụ riêng

--- 

### III. Các Domain của hệ thống

Theo kiến trúc hiện tại, hệ thống được chia thành:

Core Domains
-----

Admin

RBAC

Members

Settings

---

Content Domains
-----

Pages

News

Menus

Widgets

Theme

---

Infrastructure Domains
-----

Media

Localization

Workflow

Notification

Search

SEO

---

Interaction Domains
-----

Forms

Contacts

Dashboard

--- 

### IV. Phân tầng Domain

                    Public Website
                           ▲
                           │
                    REST API Layer
                           ▲
                           │
                  Domain Services
                           ▲
                           │
                Database (PostgreSQL)


Mỗi Domain chỉ nên giao tiếp thông qua Service Layer, không truy cập trực tiếp vào bảng của Domain khác để thực hiện nghiệp vụ phức tạp.

--- 

### V. Core Domain

Core Domain là nền tảng của toàn hệ thống.

Bao gồm:

Admin

RBAC

Settings

Nếu Core Domain gặp lỗi thì toàn bộ CMS gần như không hoạt động.

--- 

### VI. Supporting Domain

Các Domain hỗ trợ.

Ví dụ:

Media

Localization

Workflow

SEO

Search

Chúng không tạo ra nội dung nhưng được nhiều Domain khác sử dụng.

--- 

### VII. Business Domain

Đây là nơi tạo ra giá trị cho Website.

Ví dụ:

Pages

News

Forms

Menus

Widgets

Đây là những Domain mà người dùng cuối trực tiếp nhìn thấy.

--- 

### VIII. Domain Dependency

Quy tắc phụ thuộc:

Pages
 ├── Media
 ├── Workflow
 ├── Localization
 └── SEO

News
 ├── Media
 ├── Workflow
 ├── Localization
 └── SEO

Widgets
 ├── Media
 └── Localization

Các Domain nội dung không phụ thuộc lẫn nhau. Ví dụ Pages không nên biết cấu trúc bên trong News.

--- 

### IX. Nguyên tắc giao tiếp

Một Domain:

- Có thể tham chiếu Domain hỗ trợ (Media, Localization...).
- Không nên sửa dữ liệu nội bộ của Domain khác.
- Chỉ gọi Service hoặc API công khai của Domain khác nếu cần.

--- 

### X. Quy tắc cho các bài tiếp theo

Từ bài 052 trở đi, mỗi Domain sẽ được thiết kế theo cùng một khuôn mẫu:

- Mục tiêu Domain.
- Chức năng.
- Phạm vi trách nhiệm.
- ERD.
- Danh sách bảng.
- Quan hệ giữa các bảng.
- Quan hệ với Domain khác.
- Quy tắc nghiệp vụ.
- Index & Constraint.
- API chịu ảnh hưởng.
- CMS chịu ảnh hưởng.
- Checklist thiết kế.

Nhờ vậy, toàn bộ tài liệu sẽ có cấu trúc thống nhất và rất dễ tra cứu.

--- 

### Kết thúc Bài 051

Sau bài này, chúng ta có bản đồ Domain của toàn bộ CMS.

Từ Bài 052, chúng ta sẽ bắt đầu thiết kế Admin Domain với đầy đủ:

ERD
Các bảng (admins, admin_sessions, admin_refresh_tokens, ...)
Quan hệ với RBAC
Quan hệ với Audit
Quan hệ với Media (avatar)
Quan hệ với Notification
Chuẩn Migration và Index

Đây sẽ là bước đầu tiên để biến toàn bộ kiến trúc đã xây dựng thành Database thực tế có thể triển khai.

---