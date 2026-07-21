## Bài 020 - Scheduler, Queue & Automation Engine

Đây là module mà gần như tất cả CMS Enterprise đều có.

Ví dụ

WordPress

Cron

Drupal

Cron

Strapi

Cron Jobs

Payload CMS

Jobs Queue

Laravel

Queue + Scheduler

**Mục tiêu**

CMS có khả năng

- tự backup
- tự publish
- tự archive
- tự gửi email
- tự gửi notification
- tự clear cache
- tự resize ảnh
- tự generate sitemap
- tự xóa file tạm

---

### Kiến trúc

```Bash
Admin

↓

Automation

↓

Scheduler

↓

Queue

↓

Worker

↓

Execute Job

```

---

### Scheduler

Scheduler quyết định

"Khi nào chạy"

Ví dụ

```Bash
00:00

Backup
```

```Bash
02:00

Delete temp files
```

```Bash
05:00

Publish News
```

Scheduler không làm việc.

Nó chỉ tạo Job.

---

### Queue

Queue là nơi xếp hàng.


```Bash
Backup

↓

Email

↓

Resize Image

↓

Generate Sitemap

```

↓

Worker lấy từng Job.

---

### Worker

Worker là tiến trình chạy nền.


```Bash
Queue

↓

Worker

↓

Execute

```

Có thể có nhiều Worker.

---

### Job

Mỗi công việc gọi là Job.

Ví dụ


```Bash
BackupJob

EmailJob

ResizeJob

ImportJob

ExportJob

PublishJob

ClearCacheJob

NotificationJob

```

---

### Database

#### scheduled_jobs

```SQL
id BIGINT

name

type

cron_expression

enabled

last_run

next_run

created_at

```

---

#### job_queue

```Bash
id BIGINT

job_name

payload JSONB

status

priority

attempt

run_at

started_at

finished_at

error_message

created_at

```

---

#### Job Status

```Bash
Pending

Running

Completed

Failed

Cancelled

```

---

#### Priority

```Bash
Critical

High

Normal

Low
```

Ví dụ

```Bash
Backup

↓

High
```

```Bash
Resize Image

↓

Low

```

---

#### Retry

Nếu Job lỗi


```Bash
Attempt

1

↓

2

↓

3

```

Nếu quá số lần

↓

Failed.

---

### Automation Rule

Ví dụ


```Bash
News

Publish At

08:00

↓

08:00

↓

Publish
```

```Bash
Popup

End Time

↓

Disable
```

```Bash
Workflow

Approved

↓

Email

```

---

### Scheduler UI

```Bash
Automation

├── Scheduler

├── Queue

├── History

├── Failed Jobs

```

---

### Queue Monitor

```Bash
Running

2

Pending

8

Failed

1

```

---

### Failed Job

Ví dụ

```Bash

Backup

×

Disk Full

```

↓

Retry

↓

Success

---

### Dashboard

Widget


```Bash
Jobs

Pending

3

Running

1

Failed

0

```

---

### Notification

Job thất bại

↓

Notification

---

Backup thành công

↓

Notification

---

Import hoàn thành

↓

Notification

---

### Audit

Job chạy

↓

Audit


```Bash
Backup

Started

↓

Completed

```

---

### Workflow

Workflow

↓

Approve

↓

Automation

↓

Publish

↓

Notification

↓

Audit

---

### Event

Automation phát Event.

Ví dụ


```Bash
JOB_COMPLETED

JOB_FAILED

BACKUP_FINISHED

CACHE_CLEARED

IMPORT_FINISHED

```

↓

Notification Center.

---

### Kiến trúc tổng thể

```Bash
             Admin
               │
               ▼
         Scheduler Engine
               │
               ▼
          Queue Manager
               │
        ┌──────┴──────┐
        ▼             ▼
   Worker #1     Worker #2
        │             │
        └──────┬──────┘
               ▼
        Execute Jobs
               │
     ┌─────────┼─────────┐
     ▼         ▼         ▼
 Notification  Audit   Workflow

```

---

### Cấu trúc thư mục

```Bash
backend/
└── src/
    ├── scheduler/
    │   ├── scheduler.service.js
    │   ├── cron.service.js
    │   └── scheduler.repository.js
    │
    ├── queue/
    │   ├── queue.service.js
    │   ├── worker.service.js
    │   ├── job.repository.js
    │   └── jobs/
    │       ├── backup.job.js
    │       ├── publish.job.js
    │       ├── email.job.js
    │       ├── sitemap.job.js
    │       └── image.job.js
    │
    ├── controllers/
    │   └── automation.controller.js
    │
    └── routes/
        └── automation.routes.js

```

---

### Kết quả sau Bài 020

Đến đây Giai đoạn 1 – Thiết kế kiến trúc đã hoàn thành với 20 bài, tạo nên một nền tảng CMS Enterprise đầy đủ:

- Kiến trúc phân tách Public/Admin.
- Authentication và RBAC.
- Database chuẩn BIGINT và thiết kế module.
- Backend/Frontend Architecture.
- Design System và Theme Engine.
- Page Builder, Widget Engine, Form Builder.
- Media Manager, Menu Builder, SEO Manager.
- Workflow, Notification, Audit Log.
- Scheduler, Queue và Automation.

Toàn bộ các module này được thiết kế để liên kết với nhau nhưng vẫn tách biệt trách nhiệm (separation of concerns), giúp hệ thống dễ mở rộng và bảo trì.

---