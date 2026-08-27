## Bài 062 — Form Domain

---

### I. Mục tiêu

Form Domain quản lý:

- Form
- Form Field
- Form Submission
- Form Response
- Validation
- Conditional Logic
- File Upload
- Workflow

Không quản lý

- Widget
- Member
- Media
- Workflow Engine

---

### II. Trách nhiệm

```Bash
Form

↓

Fields

↓

Submission

↓

Validation
```

---

### III. Kiến trúc

```Bash
forms
     │
     ├──────────────┐
     │              │
     ▼              ▼
form_fields     form_translations

     │
     ▼

form_submissions

     │
     ▼

form_submission_values

     │
     ▼

form_conditions
```

---

### IV. Các bảng

Form Domain gồm

```Bash
forms

form_translations

form_fields

form_field_translations

form_conditions

form_submissions

form_submission_values
```

Có thể mở rộng

```Bash
form_notifications

form_workflows

form_integrations
```

---

### V. forms

Aggregate Root

| Column          |
| --------------- |
| id              |
| code            |
| form_type       |
| status          |
| submit_limit    |
| allow_duplicate |
| created_by      |
| updated_by      |
| created_at      |
| updated_at      |
| deleted_at      |

---

### VI. code

Ví dụ

```Bash
contact

consultation

event-register

newsletter

visa-check
```

Không đổi.

---

### VII. form_type

Ví dụ

```Bash
contact

application

survey

registration

popup
```

---

### VIII. status

```Bash
draft

published

closed

archived
```

---

### IX. submit_limit

Ví dụ

```Bash
1000
```

hoặc

```Bash
NULL
```

Không giới hạn.

---

### X. allow_duplicate

Cho phép:

Một Email gửi nhiều lần?

```Bash
true

false
```

---

### XI. form_translations

| Column             |
| ------------------ |
| id                 |
| form_id            |
| language_id        |
| title              |
| description        |
| submit_button_text |
| success_message    |

Không tạo

```Bash
title_vi

title_ja
```

---

### XII. form_fields

Đây là bảng quan trọng nhất.

| Column        |
| ------------- |
| id            |
| form_id       |
| field_code    |
| field_type    |
| is_required   |
| placeholder   |
| default_value |
| sort_order    |
| width         |
| created_at    |
| updated_at    |

---

### XIII. field_code

Ví dụ

```Bash
full_name

email

phone

birth_date

message
```

Không đổi.

---

### XIV. field_type

Ví dụ

text

textarea

email

phone

date

number

radio

checkbox

select

file

hidden
XV. width

Ví dụ

```Bash
12

6

4

3
```

Theo Grid.

---

### XVI. form_field_translations

| Column      |
| ----------- |
| id          |
| field_id    |
| language_id |
| label       |
| placeholder |
| help_text   |

Ví dụ

```Bash
Họ và tên

↓

氏名
```

---

### XVII. Validation

Không lưu trong code.

Tạo bảng

form_field_validations

| Column   |
| -------- |
| id       |
| field_id |
| rule     |
| value    |

Ví dụ

```Bash
required
```

↓

```Bash
true
```

---

```Bash
max_length
```

↓

```Bash
200
```

---

```Bash
regex
```

↓

```Bash
^[0-9]+$
```

---

### XVIII. form_conditions

Conditional Logic.

| Column          |
| --------------- |
| id              |
| field_id        |
| target_field_id |
| operator        |
| compare_value   |
| action          |

Ví dụ

Nếu

```Bash
country

=

Japan
```

↓

Hiện

```Bash
visa_type
```

---

### XIX. form_submissions

Đây là Aggregate của dữ liệu người dùng gửi.

| Column       |
| ------------ |
| id           |
| form_id      |
| member_id    |
| status       |
| submitted_ip |
| submitted_at |

Không lưu dữ liệu Form tại đây.

---

### XX. form_submission_values

| Column        |
| ------------- |
| id            |
| submission_id |
| field_id      |
| value         |


Ví dụ

```Bash
submission

↓

Email

↓

abc@gmail.com
```

---

### XXI. File Upload

Không lưu

```Bash
resume.pdf
```

Đúng

```Bash
media_file_id

↓

media_files
```

---

### XXII. Quan hệ với Media

```Bash
form_submission_values

↓

media_files
```

cho Field kiểu File.

---

### XXIII. Quan hệ với Widget

```Bash
widgets

↓

Form Widget

↓

form_id
```

Widget chỉ render Form.

---

### XXIV. Quan hệ với Workflow

Nếu Form cần duyệt.

Ví dụ

```Bash
Visa Registration

↓

workflow_instances
```

---

### XXV. Quan hệ với Member

```Bash
form_submissions

↓

member_id
```

Có thể NULL.

Guest vẫn gửi được.

---

### XXVI. API

```Bash
GET /forms

GET /forms/{code}

POST /forms/{code}/submit

GET /form-submissions

GET /form-submissions/{id}
```

---

### XXVII. CMS

Form Builder gồm

- Form List
- Drag & Drop
- Field Editor
- Validation
- Conditional Logic
- Preview
- Submission List

---

### XXVIII. Index

forms

Unique

```Bash
code
```

---

form_fields

Unique

```Bash
(form_id, field_code)
```

---

form_submission_values

Index

```Bash
submission_id

field_id
```

---

### XXIX. Soft Delete

Có

```Bash
forms
```

Không Soft Delete

- submissions
- submission_values

Dữ liệu đã gửi là dữ liệu nghiệp vụ, không nên xóa mềm.

---

### XXX. Checklist

Sau bài này thống nhất

- ✅ Form là Aggregate Root.
- ✅ Field tách bảng.
- ✅ Translation riêng.
- ✅ Validation theo bảng.
- ✅ Conditional Logic riêng.
- ✅ Submission riêng.
- ✅ Value theo EAV.
- ✅ File dùng Media Domain.
- ✅ Widget chỉ render Form.

---

### XXXI. Điều chỉnh quan trọng cho dự án

Website tư vấn du học của bạn sẽ có nhiều loại Form:

```Bash
Liên hệ

↓

Đăng ký tư vấn

↓

Đăng ký hội thảo

↓

Đăng ký trường

↓

Đánh giá

↓

Liên hệ trường
```

Tất cả đều dùng chung Form Engine.

Không tạo

```Bash
contact_requests

consultation_requests

event_registrations
```

trừ khi nghiệp vụ của từng loại trở nên rất phức tạp.

---

### XXXII. EAV có phải luôn đúng?

`form_submission_values` sử dụng mô hình **EAV (Entity–Attribute–Value)**:

```Bash
Submission
        │
        ▼
Submission Values
```

Đây là lựa chọn phù hợp vì:

- mỗi Form có số lượng Field khác nhau,
- Field có thể được thêm/xóa bằng Form Builder,
- không cần Migration mỗi khi thay đổi Form.

Tuy nhiên, **EAV chỉ nên dùng cho dữ liệu động của Form**.

Không nên áp dụng EAV cho:

- Member
- News
- Page
- School

vì những Domain đó có cấu trúc dữ liệu ổn định.

---

### XXXIII. Bổ sung Form Versioning

Tương tự Widget và Page, Form cũng nên có Version.

Thêm:

`form_versions`

| Column        |
| ------------- |
| id            |
| form_id       |
| version_no    |
| snapshot_json |
| created_by    |
| created_at    |

Mục đích:

- Khôi phục Form cũ.
- Theo dõi thay đổi cấu hình.
- Không ảnh hưởng đến các Submission đã được gửi.

---

### XXXIV. Bổ sung Notification

Thay vì hard-code gửi Email sau khi Submit, nên thiết kế:

`form_notifications`

| Column            |
| ----------------- |
| id                |
| form_id           |
| event             |
| notification_type |
| recipient         |
| template_code     |

Ví dụ:

| event    | notification_type  |
| -------- | ------------------ |
| submit   | email              |
| submit   | admin_notification |
| approved | email              |

Điều này giúp sau này tích hợp:

- Email
- Slack
- LINE
- Discord
- Webhook

mà không sửa Form Engine.

---

### XXXV. Kiến trúc cuối cùng

```Bash
forms
│
├── form_translations
│
├── form_fields
│      │
│      ├── form_field_translations
│      └── form_field_validations
│
├── form_conditions
│
├── form_versions
│
├── form_notifications
│
├── form_submissions
│      │
│      └── form_submission_values
│              │
│              └── media_files (file upload)
│
└── workflow_instances (tùy chọn)
```

---

### XXXVI. Điều chỉnh cuối cùng

Sau khi hoàn thành Form Domain, kiến trúc Form Engine của hệ thống được thống nhất như sau:

- `forms` là **Aggregate Root**.
- `form_fields` định nghĩa cấu trúc Form.
- `form_field_validations` và `form_conditions` điều khiển hành vi của Form.
- `form_submissions` và `form_submission_values` lưu dữ liệu người dùng gửi theo mô hình EAV.
- `form_versions` lưu lịch sử thay đổi cấu hình Form.
- `form_notifications` tách riêng cơ chế thông báo khỏi nghiệp vụ Form.
- Mọi file upload đều tham chiếu tới `media_files`.

Kiến trúc này đủ linh hoạt để xây dựng từ một Form liên hệ đơn giản đến một hệ thống đăng ký du học nhiều bước, đồng thời vẫn phù hợp với Widget Engine, Workflow Engine và Localization mà chúng ta đã thiết kế ở các Phase trước.

---