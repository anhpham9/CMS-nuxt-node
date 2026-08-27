## Bài 063 — Contact Domain

---

### I. Mục tiêu

Contact Domain quản lý:

Khách liên hệ
Yêu cầu tư vấn
Trạng thái xử lý
Người phụ trách
Ghi chú
Lịch sử xử lý
Chuyển đổi thành Member/Lead

Không quản lý:

Form Builder
Email Engine
Workflow Engine
Member
II. Trách nhiệm
Contact

↓

Assignment

↓

Processing

↓

History
III. Kiến trúc
contacts
     │
     ├──────────────┐
     │              │
     ▼              ▼
contact_notes   contact_histories
     │
     ▼
contact_assignments
IV. Các bảng
contacts

contact_notes

contact_histories

contact_assignments

Có thể mở rộng:

contact_tags

contact_sources

contact_followups

---

### V. contacts

Aggregate Root.

| Column             |
| ------------------ |
| id                 |
| contact_code       |
| form_submission_id |
| member_id          |
| full_name          |
| email              |
| phone              |
| subject            |
| message            |
| status             |
| priority           |
| source             |
| assigned_admin_id  |
| created_at         |
| updated_at         |
| deleted_at         |

---

### VI. contact_code

Ví dụ

CT202600001

Không dùng ID để hiển thị.

VII. form_submission_id

Nếu Contact được tạo từ Form.

forms

↓

form_submissions

↓

contacts

Có thể NULL.

Ví dụ Contact được tạo thủ công trong CMS.

VIII. member_id

Nếu người gửi đã đăng nhập.

Có thể NULL.

Guest vẫn gửi được.

IX. status

Khuyến nghị

new

assigned

processing

waiting_customer

resolved

closed

spam

Không dùng:

0

1

2

3
X. priority
low

normal

high

urgent
XI. source

Khuyến nghị

contact_form

popup

event

landing_page

manual

api

Điều này rất hữu ích cho thống kê marketing.

XII. assigned_admin_id

Tham chiếu:

admins

Một Contact chỉ có một người phụ trách chính tại một thời điểm.

XIII. Không lưu nhiều email

Sai

email1

email2

Chỉ lưu một email chính.

Nếu sau này cần nhiều thông tin liên hệ, hãy tạo Domain riêng.

---

### XIV. contact_notes

Ghi chú nội bộ.

| Column     |
| ---------- |
| id         |
| contact_id |
| admin_id   |
| note       |
| created_at |

Không hiển thị cho khách hàng.

---

### XV. contact_histories

Lưu lịch sử thay đổi.

| Column     |
| ---------- |
| id         |
| contact_id |
| action     |
| old_value  |
| new_value  |
| created_by |
| created_at |

Ví dụ:

status

↓

new

↓

processing

---

### XVI. contact_assignments

Nếu muốn lưu lịch sử phân công.

| Column      |
| ----------- |
| id          |
| contact_id  |
| admin_id    |
| assigned_at |
| assigned_by |

Không chỉ lưu người phụ trách hiện tại.

---

### XVII. Quan hệ với Form

forms

↓

form_submissions

↓

contacts

Contact có thể được sinh tự động sau khi Form được gửi.

---

### XVIII. Quan hệ với Member
contacts

↓

member_id

Nếu người dùng đã có tài khoản.

XIX. Quan hệ với Admin
assigned_admin_id

↓

admins
XX. Quan hệ với Workflow

Workflow không nằm trong Contact.

Nếu cần quy trình duyệt:

contacts

↓

workflow_instances
XXI. Quan hệ với Notification

Khi Contact mới được tạo:

contacts

↓

notification_events

Không gửi Email trực tiếp trong Domain.

---

### XXII. API

GET /contacts

GET /contacts/{id}

POST /contacts

PUT /contacts/{id}

POST /contacts/{id}/assign

POST /contacts/{id}/close

---

### XXIII. CMS

Contact Manager:

- Danh sách Contact
- Bộ lọc
- Phân công
- Ghi chú
- Lịch sử
- Xem Form gốc
- Đổi trạng thái

---

### XXIV. Index

contacts

- contact_code (UNIQUE)
- status
- assigned_admin_id
- email
- phone
- created_at

---

contact_notes

contact_id

---

contact_histories

contact_id

---

### XXV. Soft Delete

Chỉ áp dụng cho:

contacts

Không Soft Delete:

- contact_notes
- contact_histories
- contact_assignments

---

### XXVI. Checklist

Sau bài này thống nhất:

- ✅ Contact là Aggregate Root.
- ✅ Contact khác Form.
- ✅ Có Assignment.
- ✅ Có History.
- ✅ Có Note.
- ✅ Có Priority.
- ✅ Có Source.
- ✅ Có trạng thái xử lý.
- ✅ Có thể tạo từ Form hoặc thủ công.

---

### XXVII. Điều chỉnh quan trọng cho dự án

Với website tư vấn du học Nhật, Contact không chỉ là "liên hệ".

Thực tế sẽ có nhiều loại yêu cầu:

Liên hệ chung

Đăng ký tư vấn

Đăng ký trường

Đăng ký hội thảo

Yêu cầu báo giá

Hỏi về Visa

**Không nên tạo nhiều bảng**:

consultation_requests

visa_requests

event_requests

Thay vào đó, bổ sung:

| Column       | Ý nghĩa      |
| ------------ | ------------ |
| contact_type | Loại yêu cầu |

Ví dụ:

general

consultation

visa

school

event

---

### XXVIII. Contact Pipeline

Đối với doanh nghiệp tư vấn, Contact thường đi theo một pipeline.

Khuyến nghị thêm bảng:

contact_stages

| Column     |
| ---------- |
| id         |
| code       |
| sort_order |

Ví dụ:

Tiếp nhận

↓

Đã gọi

↓

Đang tư vấn

↓

Chờ hồ sơ

↓

Hoàn thành

Khi đó contacts sẽ lưu:

current_stage_id

thay vì chỉ có status.

status phản ánh trạng thái tổng quát (đang xử lý, đã đóng...), còn stage phản ánh vị trí trong quy trình nghiệp vụ.

---

### XXIX. Follow-up

Đây là chức năng rất hữu ích.

Tạo thêm:

contact_followups

| Column        |
| ------------- |
| id            |
| contact_id    |
| admin_id      |
| followup_at   |
| followup_type |
| note          |
| completed_at  |

Ví dụ:

Gọi điện sau 3 ngày.
Gửi Email nhắc.
Hẹn gặp trực tiếp.

Điều này giúp CMS trở thành một CRM đơn giản.

---

### XXX. Chuyển đổi thành Member hoặc Lead

Sau khi tư vấn thành công:

Contact

↓

Member

hoặc

Contact

↓

Application

Không nên sửa trực tiếp bản ghi Contact.

Thay vào đó lưu:

| Column              | Ý nghĩa              |
| ------------------- | -------------------- |
| converted_member_id | Tham chiếu Member    |
| converted_at        | Thời điểm chuyển đổi |

Nhờ đó vẫn giữ được toàn bộ lịch sử ban đầu.

---

### XXXI. Kiến trúc cuối cùng

contacts
│
├── contact_notes
│
├── contact_histories
│
├── contact_assignments
│
├── contact_followups
│
├── contact_stages
│
├── form_submissions
│
├── members
│
├── workflow_instances
│
└── notification_events

---

### XXXII. Điều chỉnh cuối cùng

Sau khi hoàn thành Contact Domain, kiến trúc nghiệp vụ được thống nhất như sau:

- contacts là Aggregate Root.
- Contact được tạo từ Form, API hoặc thủ công.
- Contact không thay thế Form Submission; nó là bản ghi nghiệp vụ để xử lý.
- Có Assignment, Note, History và Follow-up riêng.
- Hỗ trợ Pipeline thông qua contact_stages.
- Có thể chuyển đổi thành Member hoặc hồ sơ đăng ký mà vẫn giữ nguyên lịch sử Contact.

Với kiến trúc này, hệ thống của bạn không chỉ là một CMS mà còn có nền tảng để phát triển thành một CRM phục vụ quy trình tư vấn du học trong tương lai mà không cần thay đổi mô hình dữ liệu cốt lõi.

---