## Bài 039 - Database Project Structure

---

### I. Mục tiêu

Sau bài này chúng ta sẽ thống nhất:

Cấu trúc thư mục Database.
Cách tổ chức Migration.
Cách quản lý Seed.
Cách quản lý Function.
Cách quản lý Trigger.
Cách quản lý View.
Cách quản lý Script.

Toàn bộ dự án sẽ dùng chung một cấu trúc.

---

### II. Database cũng là một Project

Sai lầm phổ biến:

backend/

database.sql

Hoặc:

database/

db.sql

Toàn bộ Database nằm trong một file.

Không thể:

review
rollback
version
CI/CD
III. Kiến trúc đề xuất

Ở mức tổng thể:

project-root/
│
├── backend/
├── frontend/
├── database/
├── docs/
└── scripts/

Database trở thành một project riêng.

IV. Cấu trúc Database

Khuyến nghị:

database/
│
├── migrations/
├── seeds/
├── functions/
├── triggers/
├── views/
├── procedures/
├── scripts/
├── backups/
└── README.md
V. migrations/

Chứa:

CREATE TABLE
ALTER TABLE
CREATE INDEX
ADD CONSTRAINT

Ví dụ:

migrations/

001_create_languages.sql

002_create_admins.sql

003_create_roles.sql

004_create_permissions.sql

005_create_pages.sql

Mỗi migration chỉ làm một thay đổi nhỏ.

Không gom nhiều thay đổi vào một file.

VI. seeds/

Seed Data.

Ví dụ:

languages

roles

permissions

settings

Cấu trúc:

seeds/

001_languages.sql

002_roles.sql

003_permissions.sql

Không trộn Seed vào Migration.

VII. functions/

Chứa:

fn_update_updated_at.sql

fn_generate_slug.sql

fn_update_search_vector.sql

Mỗi Function một file.

VIII. triggers/

Ví dụ:

trg_pages_updated_at.sql

trg_news_updated_at.sql

trg_search_vector.sql
IX. views/

Ví dụ:

vw_public_news.sql

vw_dashboard_statistics.sql

Không viết View trong Migration nếu có thể tách riêng.

X. procedures/

Nếu sau này dùng:

Stored Procedure

Ví dụ:

sp_archive_news.sql

Dự án hiện tại chưa cần nhiều nhưng nên chuẩn bị sẵn.

---

### XI. scripts/

Script phục vụ quản trị.

Ví dụ:

reset_sequence.sql

cleanup_temp.sql

rebuild_indexes.sql

vacuum_analyze.sql

Không phải Migration.

Không chạy tự động.

XII. backups/

Không commit Backup lên Git.

Chỉ dùng cục bộ.

Ví dụ:

backup_2026_08_10.sql

Thư mục này nên có trong .gitignore.

XIII. README.md

Giải thích:

Cấu trúc.
Cách chạy Migration.
Cách Seed.
Cách Restore.

Ví dụ:

database/

README.md
XIV. Theo Module hay Theo Loại?

Có hai cách tổ chức.

Cách 1

Theo loại:

migrations/

001...

002...
Cách 2

Theo module:

pages/

news/

users/
XV. Dự án này nên dùng cách nào?

Khuyến nghị:

Theo loại.

Ví dụ:

database/

migrations/

seeds/

functions/

views/

Vì:

Migration chạy theo thời gian.
Không chạy theo module.
XVI. Migration Naming

Chuẩn:

001_create_languages.sql

002_create_admins.sql

003_create_roles.sql

Không:

fix.sql

update.sql

new.sql
XVII. Function Naming

Theo chuẩn:

fn_


Ví dụ:

fn_update_updated_at.sql

fn_generate_slug.sql
XVIII. Trigger Naming
trg_

Ví dụ:

trg_news_updated_at.sql

---

### XIX. View Naming
vw_

Ví dụ:

vw_public_pages.sql
XX. Seed Naming
001_languages.sql

002_roles.sql

003_permissions.sql

Không:

roles.sql

roles_new.sql
XXI. Có nên dùng nhiều thư mục Migration?

Không.

Ví dụ:

Sai:

migration_pages

migration_news

Chỉ dùng:

migrations/
XXII. Có commit Backup không?

Không.

.gitignore

database/backups/*
XXIII. Có commit Seed không?

Có.

Seed là một phần của source code.

---

### XXIV. Có commit Migration không?

Có.

Migration là tài liệu lịch sử của Database.

Không sửa migration đã phát hành.

Nếu cần thay đổi, tạo migration mới.

XXV. Có commit Function không?

Có.

XXVI. Có commit View không?

Có.

XXVII. Cấu trúc hoàn chỉnh
database/
│
├── migrations/
│
├── seeds/
│
├── functions/
│
├── triggers/
│
├── procedures/
│
├── views/
│
├── scripts/
│
├── backups/
│
└── README.md

---

### XXVIII. Checklist

Sau bài này thống nhất:

- ✅ Database là một project riêng.
- ✅ Migration tách riêng.
- ✅ Seed tách riêng.
- ✅ Function tách riêng.
- ✅ Trigger tách riêng.
- ✅ View tách riêng.
- ✅ Script quản trị tách riêng.
- ✅ Backup không đưa lên Git.
- ✅ Mỗi migration chỉ thực hiện một thay đổi.

---

### XXIX. Điều chỉnh cho dự án của bạn

Với hệ thống của bạn gồm:

- Public Website
- Member Portal
- Admin CMS
- REST API
- Localization
- Workflow Engine
- Widget Engine
- Theme Engine

mình đề xuất mở rộng cấu trúc ngay từ đầu như sau:

database/
│
├── migrations/
├── seeds/
├── functions/
├── triggers/
├── views/
├── procedures/
├── scripts/
├── backups/
│
├── schemas/
│   ├── erd/
│   ├── modules/
│   └── dictionaries/
│
├── examples/
│
└── README.md
schemas/

Không chứa SQL chạy trực tiếp.

Chỉ chứa tài liệu thiết kế:

schemas/

erd/

    admin.drawio

    cms.drawio

modules/

    pages.md

    news.md

    media.md

dictionaries/

    status-values.md

    language-codes.md

Điều này giúp thiết kế (Design) tách biệt hoàn toàn với triển khai (Migration).

---

### XXX. Chuẩn sẽ dùng ở các Phase sau

Từ Phase 04 trở đi, mỗi module (Pages, News, Media, Users...) sẽ có:

tài liệu thiết kế trong docs/
migration trong database/migrations/
seed trong database/seeds/

Cách tổ chức này giúp dự án vẫn rõ ràng ngay cả khi sau này Database có trên 200 bảng và hàng trăm migration.

---