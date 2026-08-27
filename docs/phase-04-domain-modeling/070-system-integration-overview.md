## Bài 070 — System Integration Overview

---

### I. Mục tiêu

Đây là bài tổng kết toàn bộ Phase 04.

Sau bài này bạn phải trả lời được:

Hệ thống có bao nhiêu Domain?
Domain nào sở hữu dữ liệu?
Domain nào chỉ sử dụng dữ liệu?
Domain nào được phép gọi Domain nào?
Luồng dữ liệu chạy như thế nào?

Đây chính là bản đồ (Domain Map) của toàn bộ CMS.

---

### II. Các Domain đã xây dựng
Admin

RBAC

Member

Media

Localization

Page

News

Menu

Widget

Theme

Form

Contact

Notification

Workflow

Search

SEO

Settings

Dashboard

Tổng cộng:

18 Domain

---

### III. Phân loại Domain

#### Core Business Domain

Page

News

Form

Contact

Đây là nghiệp vụ chính của website.

---

#### Supporting Domain

SEO

Search

Localization

Media

Workflow

Notification

Hỗ trợ cho Core Domain.

---

#### Platform Domain

Admin

RBAC

Settings

Dashboard

Theme

Menu

Widget

Đây là hạ tầng CMS.

---

### IV. Domain Map
                   Settings
                      │
                      │
        ┌─────────────┼─────────────┐
        │             │             │
        ▼             ▼             ▼
     Theme        Localization   Notification
        │             │
        │             │
        ▼             ▼
      Widget       Search
        │             │
        └──────┬──────┘
               ▼
          Dashboard

──────────────────────────────────

Admin
  │
  ▼
RBAC

──────────────────────────────────

Page
News
Form
Contact
   │
   ├─────────────► Media
   │
   ├─────────────► SEO
   │
   ├─────────────► Workflow
   │
   ├─────────────► Search
   │
   └─────────────► Notification

---

### V. Aggregate Root

Mỗi Domain chỉ có một Aggregate Root chính.

| Domain       | Aggregate Root |
| ------------ | -------------- |
| Admin        | admins         |
| RBAC         | roles          |
| Member       | members        |
| Media        | media_files    |
| Localization | languages      |
| Page         | pages          |
| News         | news           |
| Menu         | menus          |
| Widget       | widgets        |
| Theme        | themes         |
| Form         | forms          |
| Contact      | contacts       |
| Notification | notifications  |
| Workflow     | workflows      |
| Search       | search_indexes |
| SEO          | seo_records    |
| Settings     | setting_groups |
| Dashboard    | dashboards     |

---

### VI. Domain Ownership

Mỗi dữ liệu chỉ có một chủ sở hữu.

Ví dụ:

media_files

thuộc

Media Domain

Không phải

News Domain

---

Ví dụ

seo_records

thuộc

SEO Domain

Không thuộc

Page

---

Đây là nguyên tắc rất quan trọng.

---

### VII. Không sở hữu dữ liệu của Domain khác

Sai

news

↓

media_url

Đúng

news

↓

media_file_id

↓

Media Domain

---

Sai

page

↓

meta_title

Đúng

page

↓

seo_record_id

---

### VIII. Quy tắc phụ thuộc

Một Domain chỉ được phụ thuộc theo hướng:

Core

↓

Supporting

↓

Platform

Ví dụ

News

↓

SEO

Được.

---

SEO

↓

News

Không được.

SEO không được chứa logic của News.

---

### IX. Quan hệ giữa các Domain

#### Page

Sử dụng

Media

SEO

Workflow

Search

Localization

---

#### News

Sử dụng

Media

SEO

Workflow

Search

Notification

---

#### Contact

Sử dụng

Workflow

Notification

---

#### Dashboard

Sử dụng

Search

Notification

Workflow

Contact

News

Dashboard chỉ đọc dữ liệu.

---

### X. Không gọi Repository của Domain khác

Sai

NewsService

↓

MediaRepository

Đúng

NewsService

↓

MediaService

Repository là chi tiết cài đặt của Domain.

XI. Không JOIN xuyên Domain

Sai

SELECT *

FROM news

JOIN media_files

Trong tầng nghiệp vụ.

Đúng

News

↓

MediaService

↓

Media DTO

JOIN có thể xuất hiện trong tầng đọc (Reporting/Query) nếu tối ưu hiệu năng, nhưng không nên trở thành cách giao tiếp mặc định giữa các Domain.

XII. Domain Event

Ví dụ

News Published

↓

SEO

↓

Sinh Meta.

↓

Search

↓

Reindex.

↓

Notification

↓

Thông báo.

Các Domain không cần biết nhau.

Chỉ biết Event.

---

### XIII. Luồng Publish News
Editor

↓

News

↓

Workflow

↓

Approved

↓

SEO

↓

Search

↓

Notification

↓

Dashboard Update
XIV. Luồng Contact
Visitor

↓

Form

↓

Contact

↓

Workflow

↓

Notification

↓

Dashboard
XV. Luồng Upload Media
Upload

↓

Media

↓

Cloudinary

↓

Media File

↓

News/Page
XVI. Luồng Localization
Page

↓

Page Translation

↓

SEO Translation

↓

Search Index

↓

Frontend

---

### XVII. Dashboard

Dashboard không sở hữu dữ liệu.

Chỉ tổng hợp.

Dashboard

↓

Widget

↓

Provider

↓

Domain
XVIII. Search

Search không đọc trực tiếp Database nghiệp vụ.

Publish

↓

Index

↓

Search Document

↓

Search Result
XIX. SEO

SEO không thuộc:

News

Không thuộc

Page

SEO là Domain độc lập.

XX. Workflow

Workflow chỉ quản lý quy trình.

Không biết:

News

Page

Contact

chi tiết.

Chỉ biết

Entity

ID

---

### XXI. Notification

Notification không gửi Email trực tiếp.

Notification chỉ tạo:

Notification Event

Channel sẽ xử lý:

Email

SMS

Push

In-App

---

### XXII. Những nguyên tắc đã thống nhất

- Mỗi Domain có một Aggregate Root.
- Mỗi dữ liệu có đúng một chủ sở hữu.
- Không trùng lặp dữ liệu giữa các Domain.
- Domain giao tiếp qua Service hoặc Event.
- Không phụ thuộc vòng tròn.
- Supporting Domain không chứa nghiệp vụ của Core Domain.
- Dashboard chỉ tổng hợp dữ liệu.
- Search và SEO là Domain độc lập.
- Workflow quản lý quy trình, không quản lý nghiệp vụ.

---

### XXIII. Kiến trúc tổng thể của CMS
                    +-------------------+
                    |     Dashboard     |
                    +---------+---------+
                              |
     +------------------------+------------------------+
     |                        |                        |
     v                        v                        v
+---------+            +--------------+        +--------------+
| Search  |            | Notification |        |  Workflow    |
+----+----+            +------+-------+        +------+-------+
     |                        |                       |
     +-----------+------------+-----------------------+
                 |
                 v
     +----------------------------------------------+
     |       Page / News / Form / Contact           |
     +-------------------+--------------------------+
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
     Localization      Media          SEO
                         |
                         v
                    Cloudinary

------------------------------------------------------

Admin
   |
   v
RBAC

Settings
   |
   +--> Theme
   +--> Menu
   +--> Widget

---

### XXIV. Checklist

Sau khi hoàn thành Phase 04, bạn đã có:

- ✅ 18 Domain được tách biệt rõ ràng.
- ✅ Domain Map hoàn chỉnh.
- ✅ Aggregate Root cho từng Domain.
- ✅ Quy tắc sở hữu dữ liệu.
- ✅ Quy tắc phụ thuộc giữa các Domain.
- ✅ Luồng nghiệp vụ chính của hệ thống.
- ✅ Kiến trúc đủ để chuyển sang thiết kế Application Layer.

---

### XXV. Kết thúc Phase 04

Đến đây bạn chưa viết một dòng code nào, nhưng đã hoàn thành những phần mà nhiều dự án chỉ làm sau nhiều năm:

Kiến trúc Domain.
Phân tách trách nhiệm.
Quy tắc giao tiếp giữa các Domain.
Khả năng mở rộng cho đa ngôn ngữ, SEO, Workflow, Dashboard, Search và Media.

Đây là nền tảng rất vững để bước sang Phase 05 – Backend Architecture, nơi chúng ta sẽ bắt đầu thiết kế cấu trúc dự án Node.js/Express, Application Layer, Service, Repository, DTO, Controller, Middleware và Dependency Injection dựa trên các Domain đã xây dựng.

---

### 

---

### 

---

### 

---

### 

---

### 

---

### 