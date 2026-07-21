## Bài 016 - Form Builder Engine (Dynamic Form System)

**Mục tiêu**

Sau bài này, CMS sẽ có khả năng tạo form mà không cần lập trình.

Ví dụ:

- Form liên hệ
- Form đăng ký tư vấn
- Form tuyển sinh
- Form đăng ký khóa học
- Form upload hồ sơ
- Form xin học bổng
- Form khảo sát
- Form đánh giá
- Form đặt lịch
- Form tuyển dụng

...

Admin chỉ cần kéo thả.

---

### Kiến trúc

```Bash
Admin CMS

↓

Form Builder

↓

Database

↓

API

↓

Nuxt Render

↓

Submit

↓

Workflow
```

---

### Database

**forms**

Đây là Form.

| field       | type    |
| ----------- | ------- |
| id          | BIGINT  |
| name        | varchar |
| code        | varchar |
| description | text    |
| is_active   | boolean |

---

Ví dụ


```Bash
Contact
Scholarship
Consultation
Job Application
```

---

form_fields

Một form có nhiều field.

| field      | type    |
| ---------- | ------- |
| id         | BIGINT  |
| form_id    | BIGINT  |
| type       | varchar |
| label      | varchar |
| name       | varchar |
| required   | boolean |
| sort_order | int     |
| settings   | jsonb   |

---

Ví dụ

```Bash
Họ tên

↓

text
```

```Bash
Email

↓

email
```

```Bash
Điện thoại

↓

tel
```

---

**Field Types**

```Bash
Text
Textarea
Email
Password
Phone
Number
Date
Datetime
Time
Radio
Checkbox
Select
Multi Select
File Upload
Image Upload
Hidden
Switch
Rating
Signature
Color Picker
Rich Text
```

---

**settings (JSON)**

Ví dụ

```JSON
{
 "placeholder":"Nhập email",
 "maxLength":100,
 "minLength":5
}
```

---

**Select**

```JSON
{
 "options":[
   "Việt Nam",
   "Nhật",
   "Hàn Quốc"
 ]
}
```

---

**File Upload**

```JSON
{
 "maxSize":"10MB",
 "extensions":[
   "pdf",
   "docx"
 ]
}
```

---

**Validation**

Không code.

Admin cấu hình.

Ví dụ

```Bash
Required
Min Length
Regex
Unique
Email
Phone
```

---

**Validation Table**

Có thể lưu

```Bash
form_field_validations
```

| field    | type    |
| -------- | ------- |
| field_id | BIGINT  |
| rule     | varchar |
| value    | text    |

---
Ví dụ

```Bash
required
```

```Bash
min

5
```

```Bash
max

50
```

---

**Conditional Logic**

Ví dụ

```Bash
Bạn đi nước nào?
```

↓

Nếu

```Bash
Nhật
```

↓

Hiện

```Bash
Trình độ tiếng Nhật
```

Nếu

```Bash
Canada
```

↓

Hiện

```Bash
IELTS
```

---

**Logic Database**

```Bash
form_field_conditions
```

Ví dụ

```Bash
Country

=

Japan

↓

Show JLPT
```

---

**Form Submit**

Không lưu vào Email.

Mà lưu

form_submissions

| field        | type      |
| ------------ | --------- |
| id           | BIGINT    |
| form_id      | BIGINT    |
| submitted_by | BIGINT    |
| submitted_at | timestamp |

---

**Submission Data**

Không tạo cột.

Mà

```Bash
form_submission_values
```

|submission_id|
| ------------ |
|field_id|
|value|

Ví dụ

```Bash
Submission 35
```

↓

```Bash
Name

Nguyễn Văn A
```

↓

```Bash
Phone

0912...
```

---

**Attachment**

File upload

↓

Media Manager

↓

Lưu ID.

---

**Form Renderer**

Nuxt

↓

```Bash
<FormRenderer>
```

↓

API

↓

Fields

↓

Render.

---

**Admin Builder**


```Bash
Fields

↓

Drag

↓

Drop

↓

Save
```

---

**Widget**

Page Builder

↓

Form Widget

↓

Chọn

```Bash
Consultation Form
```

↓

Render.

---

**Submit Action**

Một Form có thể

```Bash
Save Database
Send Email
Send Telegram
Create CRM Lead
Webhook
Notification
Auto Reply
```

Có thể nhiều action cùng lúc.

---

**Workflow**

Submit

↓

Pending

↓

Reviewed

↓

Approved

↓

Completed

---

**Spam Protection**

Có

```Bash
Google reCAPTCHA
Cloudflare Turnstile
Rate Limit
Honeypot
```

---

**Anti Duplicate**

Ví dụ

```Bash
Email

24 giờ

↓

Không cho gửi lại.
```

---

**Draft**

Người dùng

↓

Save Draft

↓

Gửi sau.
---

**Version**

Form

↓

v1

↓

v2

↓

Rollback.

---

**Export**

Form

↓

JSON

↓

Import.

---

**Permissions**

Admin

↓

Được tạo.

Editor

↓

Chỉ xem.

---

**Analytics**

Ví dụ

```Bash
Conversion
Completion Rate
Abandon Rate
Average Time
```

---

### Backend Module

```Bash
modules/forms/

controllers/

services/

repositories/

validators/

builder/

render/

workflow/
```

---

### Frontend

```Bash
components/forms/

FormRenderer.vue

FieldRenderer.vue

ValidationMessage.vue
```

---

### API

Public


```Bash
GET

/api/public/forms/{code}
```

Submit


```Bash
POST

/api/public/forms/{code}
```

Admin


```Bash
GET

/api/admin/forms
```

```Bash
POST

/api/admin/forms
```

```Bash
PUT

/api/admin/forms/{id}
```

```Bash
DELETE

/api/admin/forms/{id}
```

---

### Cải tiến kiến trúc

Để hướng đến hệ thống lớn (Enterprise CMS), mình khuyến nghị bổ sung thêm các bảng sau:

form_versions

Lưu lịch sử thay đổi của Form.


```Bash
Form

↓

v1

↓

v2

↓

v3
```

---

**form_templates**

Ví dụ

```Bash
Contact Form
```

↓

Clone.

---

**form_events**

Ví dụ

```Bash
Before Submit
After Submit
Before Validation
After Validation
```

Plugin có thể đăng ký vào các event này.

---

**form_integrations**

Không hard-code gửi Email.

Thay vào đó:

```Bash
Integration

↓

SMTP

↓

Telegram

↓

Discord

↓

CRM

↓

Webhook

↓

Google Sheet
```

Sau này chỉ việc bật/tắt.

---

**form_workflows**

Một Form có thể có nhiều quy trình xử lý khác nhau:

```Bash
Tư vấn

↓

Chưa xử lý

↓

Đang gọi

↓

Đã tư vấn

↓

Đã đăng ký
```

---

**Form Permission**

Có thể quy định:

- ai được xem form
- ai được sửa
- ai được xem dữ liệu
- ai được export Excel
- ai được xóa

---

### Kết quả sau Bài 016

Sau bài này, hệ thống đã có:

✅ Dynamic Form Builder
✅ Dynamic Field Engine
✅ Validation Engine
✅ Conditional Logic
✅ File Upload Integration
✅ Workflow
✅ Form Analytics
✅ Form Versioning
✅ Form Templates
✅ Integrations
✅ Dynamic Form Renderer