## Bài 040 - Migration Strategy & Versioning

---

### I. Mục tiêu

Sau bài này chúng ta sẽ thống nhất:

Migration là gì.
Khi nào tạo Migration.
Không được sửa Migration cũ.
Quy tắc Versioning.
Quy trình triển khai.
Quy trình Rollback.
Chuẩn cho CI/CD.

---

### II. Migration là gì?

Migration là lịch sử thay đổi Database.

Ví dụ:

001
Create Languages

↓

002
Create Admins

↓

003
Create Roles

↓

004
Create Pages

Database được xây dựng từng bước.

Không tạo:

database.sql

duy nhất.

III. Một Migration chỉ làm một việc

Đúng:

001_create_languages.sql

002_create_admins.sql

003_create_roles.sql

Sai:

001_everything.sql
IV. Migration là lịch sử

Giống Git.

Ví dụ:

001

002

003

004

Không quay lại sửa:

001

sau khi đã chạy trên Production.

V. Không sửa Migration đã phát hành

Ví dụ:

Production đã chạy:

001

002

003

Phát hiện:

003

thiếu cột.

Không sửa:

003

Mà tạo:

004_add_status_to_pages.sql
VI. Vì sao?

Nếu sửa:

003

Developer A:

003

khác

Developer B:

003

Database sẽ mất đồng bộ.

VII. Version tăng liên tục

Chuẩn:

001

002

003

004

Không:

001

003

007
VIII. Đánh số bao nhiêu chữ số?

Khuyến nghị:

001

002

003

Đủ cho:

999 migration.

Nếu dự án rất lớn:

0001

cũng được.

Với CMS của bạn:

3 chữ số là phù hợp.

IX. Đặt tên Migration

Chuẩn:

001_create_languages.sql

002_create_admins.sql

003_create_roles.sql

Không:

update.sql

fix.sql

new.sql

---

### X. Migration không chứa Seed

Sai:

CREATE TABLE roles;

INSERT INTO roles...

Đúng:

Migration:

Create Table

Seed:

Insert Data
XI. Migration không chứa dữ liệu nghiệp vụ

Ví dụ:

Sai:

INSERT News

Migration chỉ tạo cấu trúc.

XII. Migration phải chạy nhiều lần?

Không.

Migration chỉ chạy:

1 lần

trên mỗi Database.

---

### XIII. Version Table

Mỗi Database cần một bảng:

schema_migrations

Ví dụ:

| version | executed_at |
| ------- | ----------- |
| 001     | 2026-08-20  |
| 002     | 2026-08-20  |
| 003     | 2026-08-21  |

Ứng dụng biết migration nào đã chạy.

---

### XIV. Có nên tự tạo bảng Migration?

Nếu dùng công cụ như:

Knex
Sequelize CLI
Prisma
Umzug

thì công cụ sẽ tự quản lý.

Nếu tự xây dựng hệ thống Migration thì tạo:

schema_migrations
XV. Rollback

Ví dụ:

001

002

003

Rollback:

↓

002

Migration phải hỗ trợ rollback nếu công cụ sử dụng yêu cầu.

XVI. Có nên rollback Production?

Hạn chế.

Thực tế:

Khắc phục bằng:

Migration mới.

Ví dụ:

004_fix_roles.sql

Thay vì rollback.

XVII. Migration cho ALTER TABLE

Ví dụ:

Thêm:

status

Tạo:

005_add_status_to_pages.sql

Không sửa:

001_create_pages.sql
XVIII. Migration cho Index

Ví dụ:

006_add_index_news_slug.sql
XIX. Migration cho Foreign Key

Ví dụ:

007_add_fk_news_category.sql
XX. Migration cho Trigger

Ví dụ:

008_create_trigger_pages_updated_at.sql
XXI. Migration cho Function

Ví dụ:

009_create_fn_update_updated_at.sql
XXII. Migration cho View

Ví dụ:

010_create_vw_public_news.sql

---

### XXIII. Một Migration có thể chứa nhiều câu lệnh?

Có.

Ví dụ:

CREATE TABLE ...

CREATE INDEX ...

ALTER TABLE ...

Miễn tất cả phục vụ một mục đích duy nhất.

XXIV. Transaction

Migration nên chạy trong:

BEGIN

...

COMMIT

Nếu lỗi:

↓

Rollback toàn bộ.

XXV. Migration phải idempotent?

Không.

Migration chỉ chạy một lần.

Không cần:

IF EXISTS

ở mọi câu lệnh.

XXVI. Local → Dev → Staging → Production

Thứ tự triển khai:

Developer

↓

Local

↓

Development

↓

Staging

↓

Production

Không bỏ qua bước.

---

### XXVII. Git Workflow

Migration phải commit cùng Feature.

Ví dụ:

feature/news

↓

news_controller

↓

news_table

↓

migration

Trong cùng Pull Request.

XXVIII. Chuẩn thư mục
database/

migrations/

001_create_languages.sql

002_create_admins.sql

003_create_roles.sql

---

### XXIX. Checklist

Sau bài này thống nhất:

- ✅ Migration là lịch sử thay đổi Database.
- ✅ Không sửa Migration đã chạy Production.
- ✅ Mỗi Migration chỉ phục vụ một mục đích.
- ✅ Migration và Seed tách riêng.
- ✅ Migration đánh số tăng dần.
- ✅ Tên Migration mô tả rõ chức năng.
- ✅ Migration chạy theo thứ tự.
- ✅ Dùng Transaction khi thực hiện Migration.
- ✅ Có bảng theo dõi Migration (schema_migrations hoặc do framework quản lý).

---

### XXX. Điều chỉnh quan trọng cho dự án của bạn

Dự án của bạn dùng:

- Node.js
- Express
- PostgreSQL
- REST API

và không sử dụng ORM làm trung tâm (thiết kế Database trước, code sau).

Vì vậy mình không khuyến nghị dùng Sequelize Migration hay Prisma Migration làm chuẩn.

Thay vào đó, mình đề xuất:

#### 1. Database là nguồn chân lý (Database First)

- Thiết kế Database trước.
- Migration là SQL thuần (.sql).
- Backend chỉ phản ánh đúng cấu trúc Database.

Ví dụ:

database/
├── migrations/
│   ├── 001_create_languages.sql
│   ├── 002_create_admins.sql
│   ├── 003_create_roles.sql
│   └── ...

---

#### 2. Dùng công cụ Migration Runner rất mỏng

Bạn có thể tự viết một Migration Runner Node.js rất đơn giản:

backend/
└── scripts/
    ├── migrate.js
    ├── rollback.js
    └── seed.js

Runner sẽ:

- đọc thư mục database/migrations/
- kiểm tra schema_migrations
- chạy các file chưa thực thi
- ghi lại lịch sử

Như vậy:

- Database hoàn toàn độc lập với ORM.
- Sau này có đổi từ pg sang Drizzle, Kysely hay ORM khác cũng không phải viết lại Migration.
- SQL luôn là chuẩn duy nhất của hệ thống.

Đây là cách nhiều hệ thống Enterprise lâu năm áp dụng vì Database được xem là tài sản cốt lõi của dự án, không phụ thuộc vào framework của tầng ứng dụng.

---