## Bài 019 - Audit Log & Activity System

**Mục tiêu**

CMS phải trả lời được các câu hỏi sau:

- Ai sửa bài viết này?
- Ai xóa menu?
- Ai đổi giao diện?
- Ai cấp quyền Admin?
- Ai restore database?
- Ai publish website?
- Trước khi sửa dữ liệu là gì?
- Sau khi sửa là gì?
- Địa chỉ IP nào thực hiện?
- Thực hiện bằng trình duyệt nào?

---

### Phân biệt Activity Log và Audit Log

Hai khái niệm này rất hay bị nhầm.

#### Activity Log

Theo dõi hoạt động.

Ví dụ

```Bash
Admin đăng nhập

Admin sửa bài viết

Editor upload ảnh

Customer tải tài liệu
```

Đây là Timeline.

---

#### Audit Log

Theo dõi thay đổi dữ liệu.

Ví dụ

```Bash
Role Editor

↓

Thêm quyền Delete News
```

Hoặc

```Bash
Setting

site_name

↓

Du Học ABC

↓

Du Học Nhật ABC
```

Audit Log lưu cả:

- dữ liệu cũ
- dữ liệu mới

để có thể kiểm tra sau nhiều năm.

---

### Kiến trúc

```Bash
Controller

↓

Service

↓

Repository

↓

Database
```

đồng thời

```Bash
Controller

↓

AuditService

↓

audit_logs
```

không phụ thuộc Business Logic.

---

### Thiết kế Database

#### activity_logs

```SQL
id BIGINT

user_type

user_id

action

module

entity_type

entity_id

description

metadata JSONB

ip_address

user_agent

created_at
```

Ví dụ

```Bash
id

25

user_type

admin

user_id

3

action

CREATE

module

news

entity

news

entity_id

18

description

Tạo bài viết mới
```

---

#### audit_logs

```SQL
id BIGINT

admin_id

module

entity_type

entity_id

action

old_data JSONB

new_data JSONB

reason

ip_address

user_agent

created_at

```

Ví dụ

```Bash
Admin

UPDATE

News

18

Old

{
"title":"Du học Nhật"
}

New

{
"title":"Du học Nhật Bản"
}
```

---

#### Vì sao dùng JSONB?

Không nên tạo

```Bash
old_title

new_title

old_status

new_status

...
```

Sau này sẽ có hàng nghìn field.

JSONB sẽ linh hoạt hơn rất nhiều.

---

#### Action Enum

Chuẩn hóa Action.

```Bash
LOGIN

LOGOUT

CREATE

UPDATE

DELETE

IMPORT

EXPORT

UPLOAD

DOWNLOAD

APPROVE

REJECT

PUBLISH

UNPUBLISH

RESTORE

BACKUP

CHANGE_ROLE

CHANGE_PERMISSION

CHANGE_PASSWORD

LOGIN_FAILED

```

Không dùng text tự do.

---

#### Module Enum

```Bash
news

pages

menus

forms

media

users

admins

roles

permissions

themes

widgets

settings

backup

workflow
```

---

### Metadata

Ngoài dữ liệu chính nên lưu thêm


```JSON
{
"path":"/admin/news/18",

"method":"PUT",

"browser":"Chrome",

"os":"Windows",

"device":"Desktop"
}

```

---

### Old Data / New Data

Đây là phần quan trọng nhất.

Ví dụ


```Bash
Status

Draft

↓

Published
```

Audit lưu


```Bash
old_data

{
"status":"draft"
}
```

```Bash
new_data

{
"status":"published"
}

```

---

### Diff Viewer

Sau này UI sẽ hiển thị

```Diff

Title

- Du học Nhật

+ Du học Nhật Bản
```

```Diff
Status

- Draft

+ Published
```

Admin nhìn rất dễ.

---

### Soft Delete

Không xóa Log.

Không Update Log.

Audit Log phải bất biến (immutable).

Muốn dọn dẹp chỉ


```Bash
Archive

↓

Cold Storage

↓

Backup

```

---

### Timeline UI

Ví dụ

```Bash
09:00

●

Super Admin

Đăng nhập
```

```Bash
09:03

●

Editor

Sửa bài viết

Du học Nhật
```

```Bash
09:06

●

Admin

Restore Database
```

Giống Github Timeline.

---

### Bộ lọc

Admin cần lọc theo


```Bash
Ngày

User

Module

Action

IP

Browser

Success

Failed

```

---

### Tìm kiếm

Ví dụ


```Bash
Editor
```

↓

Hiện toàn bộ hoạt động của Editor.

Hoặc

```Bash
DELETE
```

↓

Toàn bộ thao tác xóa.

Hoặc

```Bash
News
```

↓

Toàn bộ thay đổi của News.

---

### Dashboard

Widget


```Bash
Hoạt động gần đây

09:10

Editor sửa bài

-------

09:20

Backup thành công

-------

09:30

Workflow được duyệt
```

---

### Export

Cho phép xuất


```Bash
CSV

Excel

PDF

JSON
```

để phục vụ kiểm toán.

---

### Notification

Một số Audit có thể sinh Notification.

Ví dụ

```Bash
Role bị thay đổi
```

↓

Email

```Bash
Restore Database
```

↓

Telegram

```Bash
Đăng nhập thất bại 10 lần
```

↓

Slack

---

### API

Admin

```Bash
GET

/api/admin/activity-logs
```


```Bash
GET

/api/admin/audit-logs
```


```Bash
GET

/api/admin/activity-logs/:id
```


```Bash
GET

/api/admin/audit-logs/:id
```


Lưu ý: **không có POST/PUT/DELETE** cho Audit Log. Chỉ hệ thống mới được ghi log.

---

### Service Layer

```Bash
ActivityLogService

log()
```

```Bash
AuditLogService

record()
```

Ví dụ

```JavaScript
await ActivityLogService.log({

userId,

action:"LOGIN",

module:"auth",

description:"Admin đăng nhập"

})
```

```JavaScript
await AuditLogService.record({

adminId,

module:"news",

action:"UPDATE",

oldData,

newData

})
```

Mọi Controller chỉ gọi Service, không thao tác trực tiếp với bảng log.

---

### Cấu trúc thư mục


```Bash
backend/

src/

    services/

        activityLog.service.js

        auditLog.service.js

    repositories/

        activityLog.repository.js

        auditLog.repository.js

    controllers/

        activityLogs.controller.js

        auditLogs.controller.js

    routes/

        activityLogs.routes.js

        auditLogs.routes.js

frontend/

pages/admin/

    activity-logs/

    audit-logs/

```

---

### Mối liên hệ với các module khác

```Bash
Workflow Engine
        │
        ├──────────────┐
News Module            │
        │              │
Media Module           │
        │              │
Settings Module        │
        ▼              ▼
     Audit Log & Activity System
                │
                ▼
      Notification Center
                │
                ▼
         Dashboard Widget

```

---

### Kết quả sau Bài 019

Sau bài này, kiến trúc CMS của bạn sẽ có:

- ✅ Activity Timeline ghi nhận mọi hoạt động của Admin và User.
- ✅ Audit Log lưu vết mọi thay đổi dữ liệu cùng old_data và new_data.
- ✅ Chuẩn hóa Action, Module và Metadata để dễ lọc, tìm kiếm và thống kê.
- ✅ Hỗ trợ Diff Viewer, Export và Dashboard Activity.
- ✅ Thiết kế bất biến (immutable) phù hợp cho kiểm toán và bảo mật.
- ✅ Là nền tảng để Bài 020 – Scheduler, Queue & Automation Engine có thể tự động ghi log và phát sinh thông báo khi các tác vụ nền được thực thi.

---