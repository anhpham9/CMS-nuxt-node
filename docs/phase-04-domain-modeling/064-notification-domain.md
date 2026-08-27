## Bài 064 - Notification Domain

---

### I. Mục tiêu

Notification Domain quản lý:

Notification
Recipient
Delivery
Channel
Status
Retry
Schedule
Preference

Không quản lý:

SMTP
Firebase
LINE API
Webhook API
II. Trách nhiệm
Notification

↓

Recipients

↓

Delivery

↓

History
III. Kiến trúc
notification_events
        │
        ├──────────────┐
        │              │
        ▼              ▼
notification_recipients
        │
        ▼
notification_deliveries
        │
        ▼
notification_templates
IV. Các bảng
notification_events

notification_recipients

notification_deliveries

notification_templates

notification_preferences

Có thể mở rộng

notification_logs

notification_schedules

notification_channels

---

### V. notification_events

Đây là Aggregate Root.

| Column     |
| ---------- |
| id         |
| event_code |
| title      |
| message    |
| event_type |
| priority   |
| status     |
| created_at |

---

### VI. event_code

Ví dụ

CONTACT_CREATED

FORM_SUBMITTED

MEMBER_REGISTERED

NEWS_PUBLISHED

PASSWORD_RESET

Không thay đổi.

Đây là Business Event.

VII. event_type

Ví dụ

system

business

marketing

security
VIII. priority
low

normal

high

urgent
IX. status
pending

processing

completed

failed

cancelled

---

### X. notification_recipients

Một Notification có nhiều người nhận.

Column

| Column          |
| --------------- |
| id              |
| notification_id |
| recipient_type  |
| recipient_id    |
| email           |
| is_read         |
| read_at         |

---

### XI. recipient_type

Ví dụ

admin

member

guest

email
XII. recipient_id

Có thể tham chiếu

admins

members

Guest sẽ NULL.

XIII. Không lưu email duy nhất

Sai

notifications

↓

email

Một Notification có thể gửi:

1 Admin
5 Member
1000 Member

Cho nên Recipient phải tách bảng.

---

### XIV. notification_deliveries

Một Notification có thể gửi qua nhiều kênh.

| Column          |
| --------------- |
| id              |
| recipient_id    |
| channel         |
| delivery_status |
| retry_count     |
| delivered_at    |

---

### XV. channel

Ví dụ

in_app

email

push

line

webhook
XVI. delivery_status
queued

sending

success

failed
XVII. Retry

Ví dụ

retry_count

↓

3

Worker sẽ Retry.

Không Retry vô hạn.

---

### XVIII. notification_templates

Template không lưu trong code.

| Column      |
| ----------- |
| id          |
| code        |
| language_id |
| subject     |
| body        |

Ví dụ

CONTACT_CREATED

↓

Tiếng Việt

↓

Tiếng Nhật

↓

Tiếng Anh

---

### XIX. notification_preferences

Cho từng Member/Admin.

| Column    |
| --------- |
| id        |
| user_type |
| user_id   |
| channel   |
| enabled   |

Ví dụ

Email

↓

OFF

---

### XX. Không gửi Email trực tiếp

Sai

Contact Service

↓

SMTP

Đúng

Contact

↓

Notification Event

↓

Worker

↓

SMTP

Domain không biết SMTP.

XXI. Quan hệ với Contact
Contact

↓

Notification Event
XXII. Quan hệ với Form
Form Submitted

↓

Notification Event
XXIII. Quan hệ với Workflow

Workflow

↓

Notification

↓

Approval

↓

Notification

XXIV. Quan hệ với Member

Notification Recipient

↓

member_id

---

### XXV. API

GET /notifications

GET /notifications/unread

PUT /notifications/{id}/read

POST /notifications/broadcast

---

### XXVI. CMS

Notification Center

- Inbox
- Broadcast
- Templates
- Retry Queue
- Schedule
- History

---

### XXVII. Index

notification_events

event_code

---

notification_recipients

recipient_id

is_read

---

notification_deliveries

delivery_status

channel

---

### XXVIII. Soft Delete

Không.

Notification là lịch sử.

Chỉ dùng:

status

---

### XXIX. Checklist

Sau bài này thống nhất:

- ✅ Notification là Aggregate Root.
- ✅ Recipient riêng.
- ✅ Delivery riêng.
- ✅ Channel riêng.
- ✅ Template riêng.
- ✅ Retry riêng.
- ✅ Schedule mở rộng.
- ✅ Không gọi SMTP trực tiếp.

---

### XXX. Điều chỉnh quan trọng cho dự án

Website du học của bạn sẽ phát sinh nhiều loại Notification:

Liên hệ mới

↓

Đăng ký tư vấn

↓

Tin tức mới

↓

Đổi mật khẩu

↓

Phê duyệt bài viết

↓

Backup thất bại

Tất cả đều dùng Notification Domain.

Không tạo

contact_notifications

member_notifications

admin_notifications

---

### XXXI. Phân biệt Notification Event và Delivery

Đây là điểm quan trọng nhất.

**Notification Event**

Ví dụ:

CONTACT_CREATED

chỉ có một Event.

---

**Delivery**

Có thể sinh:

Admin A

↓

Email
Admin A

↓

In-App
Admin B

↓

Email

Một Event có thể tạo hàng chục Delivery.

Không nên gộp chung.

---

### XXXII. Scheduled Notification

Khuyến nghị thêm:

notification_schedules

| Column          |
| --------------- |
| id              |
| notification_id |
| scheduled_at    |
| executed_at     |
| status          |

Ví dụ:

- Gửi Email sau 1 ngày.
- Nhắc lịch hội thảo trước 24 giờ.

---

### XXXIII. Notification Channel Registry

Không hard-code:

email

push

line

Khuyến nghị thêm:

notification_channels

| Column      |
| ----------- |
| id          |
| code        |
| enabled     |
| config_json |

Ví dụ:

| code     |
| -------- |
| email    |
| line     |
| firebase |
| webhook  |

Sau này có thể bật/tắt từng Channel mà không sửa code.

---

### XXXIV. Template Variables

Template không nên chứa dữ liệu cố định.

Ví dụ:

Xin chào {{full_name}}

Yêu cầu {{contact_code}}

đã được tiếp nhận.

Notification Service sẽ render:

{{full_name}}

↓

Nguyễn Văn A

Không lưu Email đã render trong Template.

---

### XXXV. Kiến trúc cuối cùng

notification_events
│
├── notification_recipients
│
├── notification_deliveries
│
├── notification_templates
│
├── notification_preferences
│
├── notification_channels
│
├── notification_schedules
│
└── notification_logs

---

### XXXVI. Điều chỉnh cuối cùng (quan trọng)

Có một điểm mình khuyến nghị điều chỉnh để thống nhất với các Domain trước.

Không lưu title và message trực tiếp trong notification_events

Thay vào đó:

notification_events chỉ lưu thông tin nghiệp vụ:

| Column          |
| --------------- |
| id              |
| event_code      |
| event_type      |
| payload (JSONB) |
| priority        |
| status          |
| created_at      |

Ví dụ payload:

{
  "contact_id": 125,
  "contact_code": "CT202600125",
  "admin_id": 8
}

Khi cần gửi:

- Chọn notification_template theo event_code.
- Chọn ngôn ngữ của người nhận.
- Render Template với payload.
- Tạo notification_deliveries.

Ưu điểm:

- Không trùng lặp nội dung giữa nhiều người nhận.
- Hỗ trợ đa ngôn ngữ tự nhiên.
- Dễ thay đổi Template mà không ảnh hưởng Event.
- Phù hợp với Event-Driven Architecture mà chúng ta đã xây dựng từ Phase 01.

---

### XXXVII. Kiến trúc hoàn chỉnh

notification_events
│
├── payload (JSONB)
│
├── notification_recipients
│      │
│      └── notification_deliveries
│
├── notification_templates
│
├── notification_preferences
│
├── notification_channels
│
├── notification_schedules
│
└── notification_logs

Sau bài này, Notification Domain của hệ thống đã đủ khả năng hỗ trợ:

- In-App Notification cho Admin và Member.
- Email, Push, LINE, Webhook thông qua nhiều Channel.
- Đa ngôn ngữ bằng Template.
- Retry và Schedule.
- Event-Driven Architecture.
- Mở rộng thêm các kênh mới mà không cần thay đổi mô hình dữ liệu cốt lõi.

---