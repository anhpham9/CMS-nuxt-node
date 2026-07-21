## Bài 017 - Workflow Engine & Approval System

**Mục tiêu**

Sau bài này CMS sẽ hỗ trợ quy trình làm việc (Workflow) giống các hệ thống lớn như:

- WordPress Enterprise
- Drupal
- Adobe Experience Manager (AEM)
- Liferay
- SharePoint
- Sitecore


```Bash
Editor

↓

Submit Review

↓

Reviewer

↓

Approve

↓

Publisher

↓

Publish
```

---

### Workflow là gì?

Ví dụ bài viết.

```Bash
Editor

↓

Tạo bài

↓

Reviewer

↓

Kiểm tra

↓

Manager

↓

Duyệt

↓

Publisher

↓

Publish
```

---

**Không chỉ News**

Workflow áp dụng cho

- News
- Pages
- Forms
- Menus
- Theme
- Widgets
- Media
- Files
- SEO
- Settings

Toàn bộ CMS.

---

### Kiến trúc

```Bash
Module

↓

Workflow

↓

States

↓

Transitions

↓

Approval

↓

History

↓

Notification
```

---

### Database

**workflows**

Định nghĩa Workflow.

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
News Workflow
Page Workflow
Media Workflow
```

---

**workflow_states**

Ví dụ

| id | name      |
| -- | --------- |
| 1  | Draft     |
| 2  | Review    |
| 3  | Approved  |
| 4  | Published |
| 5  | Rejected  |
| 6  | Archived  |

---

**workflow_transitions**

Ví dụ

| from     | to        |
| -------- | --------- |
| Draft    | Review    |
| Review   | Approved  |
| Approved | Published |
| Review   | Rejected  |
| Rejected | Draft     |


---

**workflow_roles**

Ai được chuyển trạng thái.

|workflow_state|role|

Ví dụ

```Bash
Draft

↓

Editor
```

```Bash
Review

↓

Reviewer
```

```Bash
Approved

↓

Manager
```

```Bash
Published

↓

Publisher
```

---

**workflow_instances**

Đây là trạng thái của từng record.

Ví dụ

```Bash
News

ID = 35
```

↓

Workflow

↓

Review

| entity_type | entity_id | state  |
| ----------- | --------- | ------ |
| news        | 35        | Review |


---

**History**

workflow_histories

| field                | type      |
| -------------------- | --------- |
| id                   | BIGINT    |
| workflow_instance_id | BIGINT    |
| from_state           | BIGINT    |
| to_state             | BIGINT    |
| action_by            | BIGINT    |
| comment              | text      |
| created_at           | timestamp |

---

Ví dụ

```Bash
Draft

↓

Review

↓

Editor A
```

```Bash
Review

↓

Approved

↓

Manager B
```

---

**Approval Comment**

Có thể

```Bash
Approve
```

↓

Comment

```Bash
Đã kiểm tra.
```

Hoặc

```Bash
Reject
```

↓

```Bash
Sai chính tả.
```

---

**Workflow UI**

Ví dụ

```Bash
Draft

↓

Review

↓

Approved

↓

Published
```

Hiển thị Timeline.

---

**Timeline**

Ví dụ

```Bash
08:15

Editor tạo bài
```

↓

```Bash
08:20

Gửi Review
```

↓

```Bash
09:00

Reviewer Reject
```

↓

```Bash
09:10

Editor sửa
```

↓

```Bash
09:15

Approve
```

---

**Notification**

Workflow đổi trạng thái.

↓

Gửi Notification.

Ví dụ

```Bash
Reviewer

↓

Có bài mới.
```

```Bash
Manager

↓

Có bài chờ duyệt.
```

---

**Permission**

Không phải ai cũng

```Bash
Publish
```

Ví dụ

Editor

```Bash
✓ Draft
```

Reviewer

```Bash
✓ Review
```

Publisher

```Bash
✓ Publish
```

---

**Multi Approval**

Có thể yêu cầu

```Bash
2 Reviewer

↓

Approve

↓

Manager
```

Ví dụ

```Bash
Reviewer A

Approve
```

↓

```Bash
Reviewer B

Approve
```

↓

```Bash
Manager
```

---

**Escalation**

Nếu

```Bash
Review

>

48 giờ
```

↓

Thông báo

```Bash
Manager
```

---

**Auto Transition**

Ví dụ

```Bash
Approved

↓

Sau 8h sáng

↓

Publish
```

Hoặc

```Bash
Published

↓

30 ngày

↓

Archive
```

---

**Scheduled Publish**

Ví dụ

```Bash
Approve

↓

Publish

↓

10/12/2027

08:00
```

Không cần người thao tác.

---

**Scheduled Archive**

Ví dụ

```Bash
News

↓

365 ngày

↓

Archive
```

---

**Workflow Condition**

Ví dụ

```Bash
Category

=

Announcement
```

↓

Manager phải duyệt.

```Bash
Category

=

News
```

↓

Không cần.

---

**Version**

Workflow luôn gắn với Version.

Ví dụ

```Bash
Page

v4
```

↓

Review.

Không ảnh hưởng

```Bash
v3
```

đang chạy.

---

**Draft Editing**

Published

↓

Editor sửa.

Không sửa trực tiếp.

Tạo

```Bash
Draft v2
```

↓

Review.

↓

Publish.

---

**Rollback**

Ví dụ

```Bash
v5
```

lỗi.

↓

Rollback

```Bash
v4
```

---

**Locking**

Reviewer đang duyệt.

↓

Editor không sửa.

Hoặc

```Bash
Read Only
```

---

**Conflict**

Hai người sửa.

↓

Merge.

Hoặc

↓

Thông báo conflict.

---

**Workflow Engine**

Backend

```Bash
WorkflowService
```

↓

Không module nào tự đổi trạng thái.

Đều gọi Workflow Engine.

Ví dụ

News

↓

WorkflowService

↓

Publish.

---

**State Machine**

Workflow thực chất là

Finite State Machine.

```Bash
Draft

↓

Review

↓

Approved

↓

Published
```

Không thể

```Bash
Draft

↓

Published
```

nếu không có Transition.

---

### Workflow Event

```Bash
Before Transition
After Transition
Before Publish
After Publish
```

Plugin có thể hook.

---

### Notification Engine

Workflow

↓

Event

↓

Notification

↓

Email

↓

Telegram

↓

In-App

↓

SMS

---

### Audit Log

Workflow

↓

Audit Log

↓

Lưu toàn bộ.

Search

Có thể tìm


```Bash
Review
```

↓

Tất cả bài chờ duyệt.

---

### Dashboard

Hiển thị


```Bash
12 bài chờ Review
8 bài chờ Publish
4 bài Reject
```

---

### API

```Bash
GET

/workflows
```

```Bash
POST

/workflow/transition
```

```Bash
GET

/workflow/history
```

```Bash
POST

/workflow/comment
```

---

### Backend Module

```Bash
modules/workflow/

controllers/

services/

repositories/

validators/

transitions/

events/

policies/
```

---

### Frontend

```Bash
components/workflow/

WorkflowTimeline.vue

WorkflowStateBadge.vue

WorkflowApprovalDialog.vue

WorkflowHistory.vue
```

---

### Tích hợp với các module trước

Workflow Engine sẽ liên kết trực tiếp với:

- News Manager
- Page Builder
- Menu Builder
- Theme Manager
- Media Manager
- Form Builder
- Widget Engine
- SEO Manager

Tất cả các module này không tự publish, mà phải thông qua Workflow Engine.

---

### Kiến trúc Enterprise nên bổ sung

Để hệ thống đạt mức Enterprise, mình khuyến nghị bổ sung thêm các bảng sau:

**workflow_definitions**

Lưu định nghĩa workflow theo từng loại đối tượng.

Ví dụ:

```Bash
News Workflow
Page Workflow
Media Workflow
```

---

**workflow_transition_permissions**

Không gán quyền trực tiếp vào state.

Mà gán theo transition.

Ví dụ

```Bash
Draft

↓

Review

Editor
```

khác với

```Bash
Review

↓

Approved

Reviewer
```

Điều này linh hoạt hơn rất nhiều.

---

**workflow_action_queue**

Mọi hành động Scheduled đều đưa vào Queue.

Ví dụ

```Bash
Publish

08:00 sáng mai
```

↓

Queue

↓

Worker xử lý.

Không để Cron xử lý trực tiếp.

---

**workflow_templates**

Cho phép tạo sẵn nhiều quy trình.

Ví dụ

- Simple Approval
- Two-level Approval
- Four-level Approval
- Government Approval
- ISO Workflow

Website mới chỉ việc chọn.

---

**workflow_sla**

Thiết lập SLA cho từng trạng thái.

Ví dụ

```Bash
Review

24h
```

↓

Quá hạn

↓

Escalation.

---

### Kết quả sau Bài 017

Sau bài này, kiến trúc CMS đã có:

- ✅ Workflow Engine
- ✅ State Machine
- ✅ Approval System
- ✅ Multi-level Approval
- ✅ Scheduled Publish
- ✅ Scheduled Archive
- ✅ Draft Versioning
- ✅ Rollback
- ✅ Transition Permissions
- ✅ Workflow Timeline
- ✅ Approval Comments
- ✅ Escalation
- ✅ Workflow Events
- ✅ Queue Integration
- ✅ Notification Integration
- ✅ Audit Integration

---


### Tham khảo

Đây không phải Logger.

Nó là lịch sử hoạt động của toàn hệ thống.

### Mục tiêu

Quản trị viên có thể xem:
```
08:01
Super Admin
Đăng nhập

08:04
Admin A
Thêm bài viết

08:05
Editor
Sửa bài viết "Du học Nhật"

08:06
Admin A
Xóa file abc.pdf

08:07
Customer
Đổi mật khẩu

08:08
Super Admin
Đổi role Editor

08:09
Scheduler
Backup Database

08:10
System
Cron gửi email
```

Tức là:
```
Ai?

Làm gì?

Khi nào?

IP?

Browser?

Trước khi sửa là gì?

Sau khi sửa là gì?
```

### Có mấy loại Log?

Nên tách thành 2 loại.

#### 1. Activity Log

Hoạt động bình thường.

Ví dụ
```
Đăng nhập

Đăng xuất

Tạo bài viết

Sửa bài viết

Upload file

Đăng ký

Like bài viết

Comment
```

Đây là Timeline.

#### 2. Audit Log

Log phục vụ bảo mật.

Ví dụ
```
Đổi Role

Reset password

Đổi Permission

Xóa User

Xóa Database

Import dữ liệu

Restore dữ liệu
```

Đây là Security Log.

Không được phép xóa.

#### Vì sao phải tách?

Ví dụ
```
Editor sửa 100 bài/ngày.
```

Nếu bỏ chung
```
Login

Logout

Upload

Comment

Sửa bài

Sửa bài

Sửa bài

Sửa bài

Đổi Role

Xóa User
```

Security bị chìm.

Audit phải riêng.

### Kiến trúc

```
Activity Log

Audit Log

↓

Log Service

↓

PostgreSQL
```

### CSDL

**activity_logs**

```
id BIGINT

user_type
(admin/public/system)

user_id

action

entity_type

entity_id

description

metadata JSONB

ip_address

user_agent

created_at
```

Ví dụ

```
id

15

user_type

admin

user_id

5

action

UPDATE

entity_type

news

entity_id

18

description

Cập nhật bài viết

metadata

{
   title:"Du học Nhật"
}
```

---

**audit_logs**


```
id BIGINT

admin_id

action

resource

resource_id

old_data JSONB

new_data JSONB

reason

ip_address

user_agent

created_at
```

Ví dụ

```
Admin

Xóa Role

Old

{
 name:"Editor"
}

New

null
```

---

**Action Enum**

Không dùng text lung tung.

Chuẩn hóa.

Ví dụ

```
LOGIN

LOGOUT

CREATE

UPDATE

DELETE

IMPORT

EXPORT

RESTORE

UPLOAD

DOWNLOAD

APPROVE

REJECT

PUBLISH

UNPUBLISH

CHANGE_PASSWORD

CHANGE_PERMISSION

CHANGE_ROLE

LOGIN_FAILED
```

Sau này filter rất dễ.

---

**Resource Enum**

```
news

pages

users

admins

roles

permissions

media

menus

widgets

themes

forms

settings

backup
```

---

### Metadata JSON

Không nên tạo quá nhiều cột.

Ví dụ

```JSON
{
 browser:"Chrome",

 version:"131",

 device:"Desktop",

 path:"/admin/news",

 method:"PUT"
}
```

---

### Old Data / New Data

Đây là phần cực quan trọng.

Ví dụ

```
Old

Title

Du học Nhật

↓

New

Du học Nhật Bản
```

Lưu:

```
old_data

{
 title:"Du học Nhật"
}
```

```
new_data

{
 title:"Du học Nhật Bản"
}
```

Sau này có thể Diff.

---

### Soft Delete Log

Không bao giờ xóa Log.

Chỉ:

```
Archive

↓

Cold Storage

↓

Backup
```

---

### Timeline UI

Ví dụ

```
●

09:00

Admin

Đăng nhập

IP

1.2.3.4

Chrome

Windows
```

```
●

09:03

Editor

Sửa bài viết

"Du học Hàn"
```

```
●

09:05

System

Backup DB
```

Giống Github Timeline.

---

### Bộ lọc

```
Ngày

↓

User

↓

Module

↓

Action

↓

IP

↓

Browser

↓

Success

↓

Failed
```

---

### Tìm kiếm

```
Editor

↓

Tất cả hoạt động của Editor
```

---

```
news

↓

Tất cả log của News
```

---


```
DELETE

↓

Toàn bộ thao tác xóa
```

---

### So sánh thay đổi (Diff Viewer)

Đây là tính năng của CMS lớn.

Ví dụ

```
Title

- Du học Nhật

+ Du học Nhật Bản
```


```
Status

- Draft

+ Published
```

Có thể dùng thư viện diff sau này.

---

### Export

Cho phép xuất:

```
CSV

Excel

PDF

JSON
```

---

### Dashboard Widget

```
Hoạt động gần đây

09:05

Editor sửa bài viết

------

09:10

Admin thêm User

------

09:15

Backup Database
```

---

### Notification

Audit mức cao có thể gửi:

```
Email

Telegram

Discord

Slack
```

Ví dụ

```
Admin bị login thất bại 10 lần

↓

Telegram
```

---

### Không ghi Log các thao tác nào?

Không cần log mọi request HTTP.

Ví dụ:

```
GET /news

GET /about

GET /contact
```

Không có giá trị.

Chỉ log các hành động có ý nghĩa:

- Đăng nhập/đăng xuất.
- CRUD dữ liệu.
- Upload/download tệp.
- Thay đổi quyền, vai trò, cấu hình.
- Backup/restore.
- Các sự kiện bảo mật (đăng nhập thất bại, tài khoản bị khóa, token hết hạn bất thường...).

---

### Cấu trúc thư mục đề xuất

```Bash
backend/
└── src/
    ├── services/
    │   ├── activityLog.service.js
    │   └── auditLog.service.js
    │
    ├── repositories/
    │   ├── activityLog.repository.js
    │   └── auditLog.repository.js
    │
    ├── controllers/
    │   ├── activityLog.controller.js
    │   └── auditLog.controller.js
    │
    ├── routes/
    │   ├── activityLogs.routes.js
    │   └── auditLogs.routes.js
    │
    └── utils/
        └── diff.util.js

```

---

### Kết quả sau Bài 017

Sau bài này, kiến trúc CMS của bạn đã có các nền tảng quan trọng:

- ✅ Authentication (Admin/Public tách biệt)
- ✅ RBAC (Role & Permission)
- ✅ Theme Engine
- ✅ Design System
- ✅ Page Builder
- ✅ Widget Engine
- ✅ Menu Builder
- ✅ SEO Manager
- ✅ Form Builder
- ✅ Media Manager
- ✅ Audit Log & Activity Timeline
