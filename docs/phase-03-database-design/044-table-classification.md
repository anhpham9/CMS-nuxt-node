## Bài 044 - Table Classification

---

### I. Mục tiêu

Sau bài này chúng ta sẽ thống nhất:

Database có bao nhiêu loại bảng.
Vai trò của từng loại.
Quy tắc đặt tên.
Cách tổ chức module.
Chuẩn áp dụng cho toàn bộ CMS.

---

### II. Vì sao phải phân loại bảng?

Giả sử Database có:

250 bảng

Nếu không phân loại:

rất khó đọc ERD
khó bảo trì
khó onboarding nhân sự
khó mở rộng

Do đó, mỗi bảng phải thuộc một nhóm rõ ràng.

---

### III. Các nhóm bảng của dự án

CMS của bạn sẽ chia thành 10 nhóm chính:

1. Core Tables

2. Security Tables

3. CMS Content Tables

4. Localization Tables

5. Member Tables

6. Media Tables

7. Theme Tables

8. Workflow Tables

9. System Tables

10. Log Tables

---

### IV. Core Tables

Là nền tảng của hệ thống.

Ví dụ:

languages

settings

menus

widgets

Các bảng này được nhiều module sử dụng.

---

### V. Security Tables

Liên quan đến đăng nhập CMS.

Ví dụ:

admins

roles

permissions

admin_roles

role_permissions

admin_sessions

Không liên quan đến Member.

---

### VI. Member Tables

Dành riêng cho người dùng Website.

Ví dụ:

users

user_profiles

user_documents

user_services

user_notifications

Không dùng RBAC.

---

### VII. CMS Content Tables

Ví dụ:

pages

page_translations

news

news_translations

services

service_translations

categories

Đây là dữ liệu hiển thị ra Website.

---

### VIII. Localization Tables

Ví dụ:

languages

translation_keys

translation_values

Hoặc:

page_translations

news_translations

Tùy theo kiến trúc.

---

### IX. Media Tables

Ví dụ:

media

media_folders

media_tags

media_usages

Cloudinary chỉ lưu file.

Metadata nằm trong PostgreSQL.

---

### X. Theme Tables

Ví dụ:

themes

theme_settings

theme_presets

Không lưu CSS trực tiếp.

---

### XI. Workflow Tables

Ví dụ:

workflows

workflow_steps

workflow_instances

workflow_histories

---

### XII. System Tables

Ví dụ:

system_settings

jobs

scheduled_tasks

cache_versions

Không phải dữ liệu nghiệp vụ.

---

### XIII. Log Tables

Ví dụ:

audit_logs

login_logs

api_logs

error_logs

Chỉ ghi nhận lịch sử.

---

### XIV. Dictionary Tables

Một nhóm rất quan trọng.

Ví dụ:

countries

provinces

currencies

timezones

Đặc điểm:

- thay đổi rất ít
- dữ liệu chuẩn
- thường được seed

---

### XV. Junction Tables

Là bảng nối N-N.

Ví dụ:

admin_roles

role_permissions

news_tags

Đặc điểm:

ít cột
chủ yếu gồm FK
thường dùng Composite Unique

---

### XVI. Master Tables

Lưu danh mục chuẩn.

Ví dụ:

languages

themes

roles

permissions

Thường:

có code
ít thay đổi
nhiều bảng khác tham chiếu

---

### XVII. Transaction Tables

Lưu dữ liệu phát sinh.

Ví dụ:

news

pages

contacts

user_documents

Đây là các bảng có số lượng bản ghi tăng theo thời gian.

---

### XVIII. History Tables

Lưu lịch sử.

Ví dụ:

workflow_histories

audit_logs

login_logs

Đặc điểm:

chỉ thêm
rất hiếm khi sửa
gần như không xóa

---

### XIX. Temporary Tables

Nếu cần.

Ví dụ:

import_jobs

import_rows

export_jobs

Có thể được dọn định kỳ.

---

### XX. Bảng nào cần Soft Delete?

Thông thường:

Có:

pages

news

services

users

media

Không:

audit_logs

login_logs

role_permissions

admin_roles

---

### XXI. Bảng nào cần Audit?

Có:

pages

news

services

menus

widgets

Không nhất thiết:

admin_roles

role_permissions

---

### XXII. Bảng nào cần Translation?

Có:

pages

news

services

Không:

roles

permissions

admins

---

### XXIII. Bảng nào cần Workflow?

Có:

pages

news

services

Không:

countries

currencies

roles

---

### XXIV. Bảng nào cần Theme?

Không có bảng nào "thuộc Theme" ngoại trừ:

themes

theme_settings

Các bảng khác chỉ đọc Theme khi hiển thị.

---

### XXV. Mối quan hệ tổng thể
Core
│
├── Security
│
├── Member
│
├── CMS
│
├── Media
│
├── Theme
│
├── Workflow
│
├── Localization
│
└── Logs

---

### XXVI. Chuẩn Prefix?

Không dùng:

tbl_

cms_

sys_

Tên bảng luôn là:

pages

users

media

roles

Đơn giản, rõ ràng.

---

### XXVII. Phân loại các bảng trong dự án

| Nhóm         | Ví dụ                |
| ------------ | -------------------- |
| Core         | languages, settings  |
| Security     | admins, roles        |
| Member       | users, user_profiles |
| CMS          | pages, news          |
| Localization | page_translations    |
| Media        | media                |
| Theme        | themes               |
| Workflow     | workflows            |
| System       | jobs                 |
| Logs         | audit_logs           |


---

### XXVIII. Checklist

Sau bài này chúng ta thống nhất:

- ✅ Mỗi bảng thuộc đúng một nhóm chính.
- ✅ Không tạo bảng "không rõ vai trò".
- ✅ Không dùng prefix tbl_, cms_, sys_.
- ✅ Phân biệt Master, Transaction, Junction và Log.
- ✅ Chỉ Transaction mới tăng nhanh theo thời gian.
- ✅ Log và History tách riêng khỏi dữ liệu nghiệp vụ.
- ✅ Core Tables được nhiều module dùng chung.

---

### XXIX. Điều chỉnh quan trọng cho dự án của bạn

Do dự án của bạn có kiến trúc rất rõ:

Website
│
├── Public
├── Member
├── Admin CMS
├── REST API
├── PostgreSQL
└── Cloudinary

mình đề xuất phân loại thêm theo Domain (Business Module), không chỉ theo loại bảng.

Ví dụ:

Admin Domain
    admins
    roles
    permissions

Content Domain
    pages
    news
    services

Media Domain
    media
    media_folders

Member Domain
    users
    user_profiles
    user_documents

Theme Domain
    themes
    theme_settings

Localization Domain
    languages
    page_translations


Đây chính là nền tảng để sau này:

- Backend chia thành modules/pages, modules/news, modules/media...
- Frontend Admin CMS cũng chia theo đúng các module đó.
- Tài liệu (docs/) và Migration (database/migrations/) đều thống nhất theo cùng một Domain.

Nói cách khác:

- Table Classification giúp hiểu bảng thuộc loại gì.
- Domain Classification giúp hiểu bảng phục vụ nghiệp vụ nào.

Hai cách phân loại này kết hợp với nhau sẽ giúp hệ thống của bạn vẫn rất dễ mở rộng ngay cả khi sau này có trên 300 bảng và hàng chục module khác nhau. Đây cũng sẽ là cơ sở cho Phase 04 – Module Database Design, nơi chúng ta sẽ thiết kế từng Domain một cách độc lập nhưng vẫn tuân theo cùng một kiến trúc tổng thể.

---