# Phase 03 (phiên bản chuẩn)

```Bash
phase-03-database-design/

033-database-design-principles.md
034-database-naming-convention.md
035-bigint-primary-key-strategy.md
036-common-columns-standard.md
037-audit-soft-delete-standard.md
038-foreign-key-design-standard.md
039-database-project-structure.md
040-migration-strategy-versioning.md
041-index-design-strategy.md
042-constraint-design-standard.md
043-postgresql-data-types.md
044-table-classification.md
045-master-data-design.md
046-transactional-data-design.md
047-translation-table-design.md
048-media-relations-design.md
049-settings-key-value-design.md
050-database-best-practices.md
```

---

### Phase 03 có mục tiêu gì?

Sau khi hoàn thành Phase này bạn sẽ có thể tự thiết kế bất kỳ module nào.

Ví dụ:

```Bash
Users

Admins

Roles

Permissions

Pages

News

Services

Schools

Media

Widgets

Menus

Themes

Workflow

...
```

mà không cần hỏi lại cách thiết kế Database.

Đây chính là mục tiêu của Phase này.

---

### Cách mình sẽ hướng dẫn

Khác với các Phase trước.

Phase này sẽ cực kỳ chi tiết.

Ví dụ một bài sẽ gồm khoảng:

```Bash
Giới thiệu

↓

Mục tiêu

↓

Vấn đề

↓

Enterprise Design

↓

Ưu điểm

↓

Nhược điểm

↓

Best Practice

↓

Chuẩn của dự án

↓

Ví dụ

↓

Checklist

↓

Chuẩn áp dụng cho toàn bộ CMS
```

---

Ví dụ riêng bài BIGINT sẽ gồm khoảng:

```Bash
BIGINT là gì

INT khác BIGINT

SERIAL

BIGSERIAL

IDENTITY

UUID

Snowflake

ULID

NanoID

Redis ID

Sequence

Ưu nhược

Khi nào dùng

Tại sao CMS dùng BIGINT

Tại sao không UUID

Naming

Migration

FK

Performance

...
```

Tức là mỗi bài sẽ gần như là một chương trong một cuốn sách về thiết kế hệ thống.

---

### Mình cũng sẽ thống nhất quy ước

Từ Phase này trở đi mọi bài sẽ luôn có cấu trúc cố định:

```Bash
I. Mục tiêu

II. Vì sao cần

III. Các cách thiết kế phổ biến

IV. Enterprise Best Practice

V. Chuẩn áp dụng cho dự án này

VI. Ví dụ

VII. Checklist

VIII. Ảnh hưởng tới các Phase sau
```

Nhờ vậy khi đọc lại sẽ rất dễ theo dõi.

---

### Mình đề xuất thêm một thay đổi nhỏ

Để tài liệu đẹp và chuyên nghiệp hơn, mình khuyên đổi cách đánh số thư mục như sau:

```Bash
docs/

phase-01-architecture/

phase-02-localization/

phase-03-database-design/

phase-04-module-database/

phase-05-backend/

phase-06-frontend/

phase-07-infrastructure/

phase-08-testing/

phase-09-deployment/
```

và trong mỗi phase:

```Bash
033-database-design-principles.md

034-database-naming-convention.md

035-bigint-primary-key-strategy.md
```

Đây là cách đặt tên rất phổ biến trong các tài liệu kiến trúc phần mềm vì:

- Số thứ tự luôn cố định.
- Có thể chèn thêm bài mới (033a-...) nếu cần mà không làm rối các phase khác.
- Chỉ nhìn tên file là biết nội dung.
- Dễ tìm kiếm và tạo mục lục tự động.

---

## Bài 033 - Database Design Principles

---

### I. Mục tiêu

Sau bài này chúng ta sẽ thống nhất triết lý thiết kế Database cho toàn bộ dự án.

Đây không phải là bài thiết kế bảng users hay news.

Đây là bài trả lời câu hỏi:

```Bash
Toàn bộ Database của dự án sẽ được thiết kế theo nguyên tắc nào?
```

Mọi module sau này đều phải tuân thủ các nguyên tắc này.

---

### II. Phạm vi áp dụng

Áp dụng cho toàn bộ hệ thống:

```Bash
Public Website

↓

Member Portal

↓

Admin CMS

↓

REST API

↓

Node.js

↓

PostgreSQL

↓

Cloudinary

↓

Workflow

↓

Localization

↓

Theme Engine
```

Không có ngoại lệ.

---

### III. Triết lý thiết kế

Database của dự án được xây dựng theo 10 nguyên tắc.

```Bash
1. Normalized First

2. Module Based

3. Translation First

4. BIGINT Everywhere

5. Soft Delete

6. Audit Ready

7. Repository Friendly

8. API Friendly

9. Cloud Native

10. Future Proof
```

Toàn bộ các bài sau sẽ giải thích chi tiết từng nguyên tắc.

---

### IV. Nguyên tắc 1 — Normalized First

Database ưu tiên chuẩn hóa dữ liệu (Normalization).

Ví dụ:

❌ Không làm:

```Bash
users

favorite_news_1

favorite_news_2

favorite_news_3
```

Hoặc:

```Bash
users

favorite_news_ids = "1,5,7"
```

Đúng:

```Bash
users

↓

user_favorite_news

↓

news
```

Mọi quan hệ sẽ được biểu diễn bằng bảng quan hệ.

Không lưu danh sách ID trong một cột.

---

### V. Nguyên tắc 2 — Module Based

Mỗi module sở hữu dữ liệu của chính nó.

Ví dụ:

```Bash
Users

Admins

Pages

News

Services

Media

Menus

Widgets

Themes
```

Không có bảng "tổng hợp" chứa dữ liệu của nhiều module.

Ví dụ sai:

```Bash
contents
```

chứa:

```Bash
News

Pages

Services

FAQ

...
```

Điều này làm hệ thống khó mở rộng.

---

### VI. Nguyên tắc 3 — Translation First

Localization đã được thống nhất ở Phase 02.

Do đó mọi nội dung có thể dịch sẽ mặc định dùng:

```Bash
xxx

↓

xxx_translations
```

Ví dụ:

```Bash
pages

page_translations
```

```Bash
services

service_translations
```

```Bash
news

news_translations
```

Không bao giờ thiết kế:

```Bash
title_ja

title_vi

title_en
```

---

### VII. Nguyên tắc 4 — BIGINT Everywhere

Toàn bộ khóa chính và khóa ngoại dùng:

```Bash
BIGINT
```

Không dùng:

```Bash
INT
```

Không dùng:

```Bash
UUID
```

(trừ một số trường hợp đặc biệt sẽ nói ở bài sau)

---

### VIII. Nguyên tắc 5 — Không dùng JSON thay cho Database

JSON chỉ dùng cho:

- cấu hình nhỏ
- dữ liệu động
- metadata

Không dùng JSON để thay thế quan hệ.

Ví dụ sai:

```Bash
{
  "roles":[1,2,3]
}
```

Đúng:

```Bash
roles

↓

admin_roles

↓

admins
```

---

### IX. Nguyên tắc 6 — Không lưu dữ liệu lặp

Ví dụ:

```Bash
page

↓

thumbnail
```

Không copy:

```Bash
thumbnail_url
```

vào:

```Bash
news

service

widget
```

Nếu cùng một ảnh.

Chỉ tham chiếu:

```Bash
media_id
```

---

### X. Nguyên tắc 7 — Không lưu dữ liệu tính toán

Ví dụ:

```Bash
first_name

last_name
```

Không lưu:

```Bash
full_name
```

Nếu có thể tính được.

Ví dụ khác:

Không lưu:

```Bash
comment_count
```

nếu chỉ vài chục comment.

Chỉ cache khi thật sự cần.

---

### XI. Nguyên tắc 8 — Một bảng chỉ có một trách nhiệm

Ví dụ:

```Bash
users
```

chỉ lưu:

Member.

```Bash
admins
```

chỉ lưu:

Admin.

Không gộp:

```Bash
users
```

vừa Member

vừa Admin.

---

### XII. Nguyên tắc 9 — Business Data và System Data tách biệt

Ví dụ:

Business:

```Bash
news

pages

services
```

System:

```Bash
settings

audit_logs

jobs

cache_keys
```

Không trộn.

---

### XIII. Nguyên tắc 10 — Không phụ thuộc Framework

Database phải độc lập.

Không thiết kế theo:

```Bash
Sequelize

TypeORM

Prisma
```

Sau này đổi ORM:

Database vẫn giữ nguyên.

---

### XIV. Thiết kế ưu tiên PostgreSQL

Database sẽ tận dụng các tính năng mạnh của PostgreSQL như:

- BIGINT
- Identity
- GIN Index
- Full Text Search
- JSONB (khi thực sự cần)
- Generated Column (nếu cần)
- Partial Index
- Expression Index

Nhưng không lạm dụng PostgreSQL-specific feature khiến việc bảo trì khó khăn.

---

### XV. Không tối ưu quá sớm

Ví dụ:

Website có:

```Bash
1000 bài viết
```

Không cần:

- Sharding
- Partition
- Elasticsearch
- Redis Cluster

Thiết kế đơn giản trước.

Chỉ tối ưu khi có số liệu thực tế.

---

### XVI. Thiết kế cho mở rộng

Hôm nay:

```Bash
JA

VI
```

Mai:

```Bash
EN

KO

TH

CN
```

Database không cần sửa.

Hôm nay:

```Bash
1 website
```

Mai:

```Bash
5 website
```

Kiến trúc vẫn hỗ trợ.

---

### XVII. Thiết kế cho bảo trì

Một lập trình viên mới đọc Database phải hiểu được:

- bảng này dùng để làm gì
- quan hệ với bảng nào
- khóa ngoại là gì
- dữ liệu được tạo ở đâu

Không cần đọc code mới hiểu.

---

### XVIII. Không tối ưu theo giao diện

Sai:

Thiết kế Database vì:

```Bash
UI hôm nay đang cần.
```

Đúng:

Thiết kế theo:

Business Domain.

UI có thể thay đổi.

Database nên ổn định.

---

### XIX. Không tối ưu theo API

Sai:

API cần:

```Bash
{
  "page":{
      ...
  }
}
```

↓

Thiết kế bảng theo JSON.

Đúng:

Thiết kế Database trước.

API mapping sau.

---

### XX. Repository Friendly

Database phải dễ xây dựng:

```Bash
Repository

↓

Service

↓

REST API
```

Không thiết kế khiến mỗi API phải JOIN hàng chục bảng một cách bất hợp lý.

---

### XXI. Chuẩn hóa quan hệ

Chỉ sử dụng:

```Bash
1 : 1

1 : N

N : N
```

Mọi quan hệ đều phải rõ ràng.

Không có "quan hệ ngầm" qua chuỗi hoặc JSON.

---

### XXII. Không sử dụng Magic Value

Sai:

```Bash
status

1

2

3

4
```

Không ai biết là gì.

Đúng:

```Bash
status

draft

published

archived
```

Hoặc nếu cần hiệu năng:

```Bash
status

smallint
```

kèm bảng statuses hoặc enum rõ nghĩa ở tầng ứng dụng.

---

### XXIII. Thiết kế cho Audit

Ngay từ đầu phải nghĩ đến:

- ai tạo
- ai sửa
- khi nào sửa
- ai xóa
- phục hồi

Không thêm sau.

---

### XXIV. Thiết kế cho Workflow

Một bản ghi có thể trải qua:

```Bash
Draft

↓

Pending

↓

Approved

↓

Published

↓

Archived
```

Database phải hỗ trợ.

---

### XXV. Thiết kế cho CMS

Mọi module đều có khả năng:

- Publish
- Draft
- SEO
- Media
- Translation
- Workflow
- Audit

Không thiết kế riêng từng module theo các quy tắc khác nhau.

---

### XXVI. Chuẩn của dự án

Toàn bộ Database sẽ tuân theo:

| Quy tắc      | Chuẩn            |
| ------------ | ---------------- |
| Primary Key  | BIGINT           |
| Foreign Key  | BIGINT           |
| Translation  | `*_translations` |
| Media        | `media_id`       |
| Audit        | Có               |
| Soft Delete  | Có               |
| Workflow     | Có               |
| Localization | Có               |
| Repository   | Có               |
| ORM          | Không phụ thuộc  |
| Database     | PostgreSQL       |


---

### XXVII. Checklist

Sau bài này chúng ta thống nhất:

- ✅ Database ưu tiên chuẩn hóa (Normalization).
- ✅ Thiết kế theo module, không theo màn hình.
- ✅ Mọi nội dung hỗ trợ đa ngôn ngữ đều dùng bảng *_translations.
- ✅ BIGINT là chuẩn cho toàn bộ Primary Key và Foreign Key.
- ✅ Không dùng JSON thay thế quan hệ.
- ✅ Không phụ thuộc ORM hay Framework.
- ✅ Thiết kế sẵn cho Workflow, Audit, Localization và Media.
- ✅ Database luôn là nguồn dữ liệu chuẩn (Single Source of Truth).

---

### XXVIII. Ảnh hưởng tới các bài sau

Từ bài 034 trở đi, mọi quyết định về:

- Naming Convention
- BIGINT
- Common Columns
- Foreign Key
- Migration
- Index
- Translation Table
- Media
- Settings

đều phải tuân thủ các nguyên tắc đã thống nhất trong bài này.

---

### Điều chỉnh nhỏ mình đề xuất

Sau khi hoàn thiện Phase 01 và Phase 02, mình thấy có một nguyên tắc nữa rất đáng bổ sung vào "10 nguyên tắc" ở đầu bài, biến chúng thành 11 nguyên tắc.

Đó là:

```Bash
Domain Driven First
```

Nghĩa là:

- Thiết kế Database theo nghiệp vụ (Business Domain), không theo giao diện, API hay màn hình quản trị.
- Ví dụ:
    - Có module Schools vì nghiệp vụ có trường học.
    - Có module Services vì nghiệp vụ có dịch vụ.
    - Không tạo bảng kiểu home_page_blocks chỉ vì trang chủ hiện tại đang hiển thị như vậy.

Điều này sẽ giúp các module như Pages, Widgets, Menus, Themes... có tính tái sử dụng cao hơn và giữ cho toàn bộ kiến trúc nhất quán khi dự án phát triển trong nhiều năm. Đây là nguyên tắc mà mình khuyến nghị bổ sung trước khi sang Bài 034 – Database Naming Convention.

---