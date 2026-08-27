Đây là bài cuối cùng của Phase 03.

Nếu ví toàn bộ lộ trình như xây một tòa nhà thì:

Phase 01 → Thiết kế kiến trúc tổng thể
Phase 02 → Thiết kế kiến trúc đa ngôn ngữ
Phase 03 → Xây nền móng Database

## Bài 050 - Database Best Practices

---

### I. Mục tiêu

Sau bài này chúng ta thống nhất toàn bộ:

Database Coding Standard
Database Design Rules
Naming Convention
Performance Rules
Maintainability Rules

để áp dụng cho toàn bộ CMS.

---

### II. Nguyên tắc số 1

Database phải phản ánh Business Domain.

Không thiết kế theo:

Frontend

Không thiết kế theo:

API

Mà theo:

Business

Ví dụ

News

Pages

Services

Media

Workflow

---

### III. Một bảng chỉ có một trách nhiệm

Không làm:

pages

↓

menu

↓

banner

↓

seo

↓

footer

Một bảng chỉ giải quyết một bài toán.

---

### IV. Không lưu dữ liệu trùng

Sai

news

category_name

Đúng

category_id

↓

FK.

---

### V. Không Hard-code

Sai

status="published"

Đúng

Master Data

↓

Backend Constant

↓

Validation

---

### VI. Luôn dùng BIGINT

Primary Key

↓

BIGINT GENERATED ALWAYS AS IDENTITY

Không dùng UUID làm khóa chính mặc định.

---

### VII. Không dùng SERIAL

Sai

SERIAL

Đúng

BIGINT GENERATED ALWAYS AS IDENTITY

---

### VIII. Luôn có Foreign Key

Ví dụ

news.category_id

↓

news_categories.id

Không để dữ liệu "mồ côi".

---

### IX. Không dùng tên mơ hồ

Sai

data

info

detail

value

config

Đúng

page_translations

media_folders

workflow_steps

---

### X. Không dùng Prefix

Sai

tbl_news

cms_pages

sys_users

Đúng

news

pages

users

---

### XI. Dùng số nhiều hay số ít?

Thống nhất:

snake_case

số nhiều

Ví dụ

users

pages

news_categories

media

Lưu ý: news và media vốn đã là danh từ không đổi ở số nhiều nên vẫn giữ nguyên.

---

### XII. Không dùng CamelCase

Sai

UserProfile

Đúng

user_profiles

---

### XIII. Không dùng ENUM

Không:

ENUM

Ưu tiên:

- VARCHAR
- Master Table
- Validation

---

### XIV. Không lưu nhiều giá trị trong một cột

Sai

1,2,5

Đúng

Junction Table

---

### XV. Không lưu JSON khi có thể chuẩn hóa

Sai

{
    "name":"..."
}

Đúng

↓

Column.

Chỉ dùng JSONB khi dữ liệu:

- linh hoạt
- không cố định schema
- không cần query nhiều theo từng trường

---

### XVI. Translation luôn tách bảng

Không:

title_vi

title_ja

Đúng

page_translations

---

### XVII. Media luôn tách bảng

Không:

image_url

Đúng

thumbnail_media_id

---

### XVIII. Settings dùng Key-Value

Không:

settings

200 cột

Đúng

settings

key

value

---

### XIX. Audit

Transaction Table

↓

Có:

created_at

updated_at

created_by

updated_by

---

### XX. Soft Delete

Không xóa cứng dữ liệu nghiệp vụ.

Có:

deleted_at

Theo chuẩn đã thống nhất.

---

### XXI. Index

Không index mọi cột.

Chỉ index:

- FK
- UNIQUE
- WHERE
- JOIN
- ORDER BY

---

### XXII. Constraint

Có:

- PK
- FK
- UNIQUE
- CHECK

Không phụ thuộc hoàn toàn vào Backend Validation.

---

### XXIII. Migration

Không sửa Migration cũ đã chạy trên môi trường dùng chung.

Luôn tạo Migration mới.

---

### XXIV. Seed

Master Data

↓

Seed.

---

Transaction

↓

Không Seed (trừ dữ liệu demo hoặc test).

---

### XXV. Một bảng phải trả lời được các câu hỏi

- Thuộc Domain nào?
- Là Master hay Transaction?
- Có Translation?
- Có Workflow?
- Có Soft Delete?
- Có Audit?
- Có Media?
- Có Search?
- Có SEO?

Nếu chưa trả lời được thì chưa nên tạo bảng.

---

### XXVI. Chuẩn thứ tự cột

Khuyến nghị:

id

(code)

FK

Business Columns

Status

Sort

Metadata

created_by

updated_by

created_at

updated_at

deleted_at

Ví dụ:

id
category_id
title
status
published_at
created_by
updated_by
created_at
updated_at
deleted_at

---

### XXVII. Chuẩn tạo bảng mới

Checklist:

Tên bảng

↓

PK

↓

FK

↓

Business

↓

Constraint

↓

Index

↓

Audit

↓

Soft Delete

↓

Migration

↓

Seed

---

### XXVIII. Chuẩn Review Database

Khi review PR, hãy kiểm tra:

- Đặt tên đúng chuẩn?
- Dùng BIGINT?
- Có FK?
- Có Index?
- Có Constraint?
- Có Audit?
- Có Soft Delete (nếu cần)?
- Có Translation (nếu là nội dung)?
- Có Media FK (nếu có file)?
- Có Migration?
- Có Seed (nếu là Master)?

---

### XXIX. Những lỗi phổ biến cần tránh

❌ Dùng UUID mặc định.

❌ Dùng SERIAL.

❌ Không tạo FK.

❌ Không tạo UNIQUE.

❌ Lưu URL ảnh trực tiếp.

❌ Lưu nhiều ngôn ngữ trong một bảng.

❌ Dùng ENUM cho dữ liệu có thể mở rộng.

❌ Dùng JSONB để thay thế thiết kế quan hệ.

❌ Tạo bảng "config", "data", "info" không rõ nghĩa.

❌ Chỉnh sửa Migration đã phát hành.

---

### XXX. Rulebook cho toàn bộ dự án

Từ bây giờ, mọi bảng mới trong dự án phải tuân thủ:

- BIGINT Primary Key.
- snake_case.
- Tên bảng số nhiều.
- Có FK khi có quan hệ.
- Có Audit cho dữ liệu nghiệp vụ.
- Soft Delete khi phù hợp.
- Translation tách bảng.
- Media tách Domain.
- Settings dùng Key-Value.
- Migration bất biến.
- Seed chỉ dành cho Master Data.

---

### XXXI. Checklist trước khi tạo một bảng mới

Trước khi viết Migration, hãy trả lời các câu hỏi sau:

| Câu hỏi                    | Ví dụ                              |
| -------------------------- | ---------------------------------- |
| Thuộc Domain nào?          | News, Media, Member...             |
| Là Master hay Transaction? | Master / Transaction               |
| Có cần Translation?        | Có / Không                         |
| Có cần Workflow?           | Có / Không                         |
| Có cần Media?              | `thumbnail_media_id` hay bảng nối? |
| Có cần SEO?                | `*_translations` chứa SEO          |
| Có cần Soft Delete?        | Có / Không                         |
| Có cần Audit?              | Có / Không                         |
| Có cần Seed?               | Có (Master) / Không                |

Nếu còn câu trả lời chưa rõ, hãy quay lại thiết kế trước khi viết SQL.

---

### XXXII. Tổng kết Phase 03

Sau 18 bài của Phase 03, chúng ta đã xây dựng được một bộ tiêu chuẩn Database hoàn chỉnh:

| Bài | Nội dung                        |
| --- | ------------------------------- |
| 033 | Database Design Principles      |
| 034 | Database Naming Convention      |
| 035 | BIGINT Primary Key Strategy     |
| 036 | Common Columns Standard         |
| 037 | Audit & Soft Delete Standard    |
| 038 | Foreign Key Design Standard     |
| 039 | Database Project Structure      |
| 040 | Migration Strategy & Versioning |
| 041 | Index Design Strategy           |
| 042 | Constraint Design Standard      |
| 043 | PostgreSQL Data Types           |
| 044 | Table Classification            |
| 045 | Master Data Design              |
| 046 | Transactional Data Design       |
| 047 | Translation Table Design        |
| 048 | Media Relations Design          |
| 049 | Settings Key-Value Design       |
| 050 | Database Best Practices         |

---

### XXXIII. Chuẩn bị cho Phase 04

Đến đây, chúng ta không còn học quy tắc chung nữa.

Từ Phase 04, chúng ta sẽ bắt đầu thiết kế Database theo từng Domain dựa trên toàn bộ các quy chuẩn đã xây dựng.

Thứ tự mình đề xuất là:

phase-04-domain-database-design/
│
├── 051-admin-domain.md
├── 052-rbac-domain.md
├── 053-member-domain.md
├── 054-media-domain.md
├── 055-page-domain.md
├── 056-news-domain.md
├── 057-menu-domain.md
├── 058-widget-domain.md
├── 059-theme-domain.md
├── 060-workflow-domain.md
...

Khác với các phase trước, từ Phase 04 trở đi chúng ta sẽ đi vào thiết kế ERD thực tế, xác định từng bảng, từng cột, từng FK, từng index và từng migration cho từng Domain, để sau khi hoàn thành có thể bắt đầu triển khai code Backend và Frontend theo đúng kiến trúc đã xây dựng từ đầu.

---