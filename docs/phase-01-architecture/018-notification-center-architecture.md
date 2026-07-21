## Bài 018 - Notification Center Architecture

**Mục tiêu**

Mọi sự kiện quan trọng trong hệ thống đều có thể phát sinh thông báo.

Ví dụ:

Có người gửi form liên hệ.
Có bài viết chờ duyệt.
Backup thất bại.
Workflow bị từ chối.
Có phiên đăng nhập bất thường.
Đã hoàn thành import dữ liệu.
Có bình luận mới.
Có tài liệu mới được tải lên.

Thay vì từng module tự gửi thông báo, tất cả đều phát sinh Event, sau đó Notification Center quyết định gửi đến đâu.

```Bash
News Module
        │
Contact Module
        │
Workflow Module
        │
Media Module
        │
        ▼
   Event Bus
        │
        ▼
Notification Center
        │
 ┌──────┼─────────┬──────────┐
 │      │         │          │
Bell  Email   Telegram   WebSocket

```

---

### Kiến trúc

Notification không phụ thuộc module nào.

```Bash
Any Module

↓

Emit Event

↓

Notification Service

↓

Channel

↓

User
```

Ví dụ

```Bash
Workflow Approved

↓

NotificationService

↓

Bell

+

Email
```

---

### Phân loại Notification

#### 1. System Notification

Do hệ thống sinh ra.

Ví dụ

```Bash
Backup completed

Database restored

Cache cleared

Server restarted
```

---

#### 2. Business Notification

Do nghiệp vụ sinh ra.

Ví dụ

```Bash
Có bài viết mới

Có khách hàng đăng ký

Có liên hệ mới

Có bình luận mới
```

---

#### 3. Security Notification

Ví dụ

```Bash
Sai mật khẩu 5 lần

Đăng nhập từ IP mới

Reset password

Đổi Role

Đổi Permission
```


---

#### 4. Personal Notification

Chỉ gửi cho một người.

Ví dụ

```Bash
Workflow của bạn được duyệt

Tài liệu của bạn bị từ chối

Bạn được gán nhiệm vụ mới
```

---

### Bảng notifications

```SQL
id BIGINT

type

title

message

icon

level

status

created_at

updated_at
```

Trong đó:

- type: system, business, security, personal.
- level: info, success, warning, error.
- status: unread, read, archived.

---

### Bảng notification_receivers

Một thông báo có thể gửi cho nhiều người.

```SQL
id BIGINT

notification_id BIGINT

admin_id BIGINT

is_read BOOLEAN

read_at TIMESTAMP

created_at TIMESTAMP
```

Không nên lưu một cột admin_id ngay trong bảng notifications, vì như vậy sẽ không hỗ trợ gửi cho nhiều người.

---

### Event Catalog

Mỗi module chỉ phát sinh Event.

Ví dụ:

```Bash
NEWS_CREATED

NEWS_UPDATED

NEWS_DELETED

CONTACT_SUBMITTED

FORM_APPROVED

MEDIA_UPLOADED

BACKUP_FINISHED

LOGIN_SUCCESS

LOGIN_FAILED

WORKFLOW_APPROVED
```

Notification Service sẽ đăng ký lắng nghe các Event này.

---

### Channel

Một Notification có thể gửi qua nhiều kênh:

```Bash
In-App

Email

Telegram

Slack

Discord

Web Push

SMS
```

Thiết kế theo dạng mở để sau này chỉ cần thêm Adapter.

---

### Notification Preferences

Mỗi Admin có thể bật/tắt từng loại thông báo.

Ví dụ:

```Bash
Backup

☑ Bell

☑ Email

□ Telegram
```

Hoặc:

```Bash
Workflow

☑ Bell

□ Email
```

---

### Giao diện quản trị

Menu:

Notifications

```Bash
├── Inbox
├── Unread
├── Archived
├── Preferences
├── Channels
```


---

### Widget Dashboard

Ví dụ:

```Bash
🔔 5 thông báo mới

09:00
Có liên hệ mới

08:55
Workflow được duyệt

08:30
Backup hoàn tất
```


---

### Realtime

Nếu sau này bổ sung Socket.IO hoặc Server-Sent Events:

```Bash
Admin A tạo bài viết

↓

Notification Service

↓

WebSocket

↓

Bell hiện ngay

Không cần F5
```

Kiến trúc Notification không cần thay đổi.


---

### Cấu trúc thư mục

```Bash
backend/
└── src/
    ├── events/
    │   ├── eventBus.js
    │   ├── eventTypes.js
    │   └── listeners/
    │
    ├── services/
    │   ├── notification.service.js
    │   ├── emailNotification.service.js
    │   ├── bellNotification.service.js
    │   └── telegramNotification.service.js
    │
    ├── controllers/
    │   └── notifications.controller.js
    │
    └── routes/
        └── notifications.routes.js

```

---