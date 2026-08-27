## Workflow Engine ở Phase 01 ≠ Workflow Domain ở Phase 04

Ở Phase 01, chúng ta đã thiết kế:

Workflow Engine & Approval System

Đó là kiến trúc (Architecture):

- Workflow Engine
- Approval Engine
- State Machine
- Runtime

Còn bài này là:

Workflow Domain

Đây là Business Domain.

Nó quản lý:

- Workflow Definition
- Workflow Instance
- Workflow History
- Approval Record

Không quản lý:

- Contact
- News
- Form
- Page

Workflow chỉ biết:

Có một Entity nào đó đang chạy Workflow.

Nó không cần biết Entity đó là gì.

Đây chính là kiến trúc Enterprise.

## Bài 065 - Workflow Domain

---

### I. Mục tiêu

Workflow Domain quản lý:

Workflow Definition
Workflow Step
Workflow Transition
Workflow Instance
Approval
Assignment
History

Không quản lý:

Contact
News
Page
Form
Member
II. Trách nhiệm
Workflow Definition

↓

Workflow Instance

↓

Approval

↓

History
III. Kiến trúc
workflows
      │
      ├──────────────┐
      │              │
      ▼              ▼
workflow_steps   workflow_transitions
      │
      ▼
workflow_instances
      │
      ▼
workflow_instance_steps
      │
      ▼
workflow_histories
IV. Các bảng
workflows

workflow_steps

workflow_transitions

workflow_instances

workflow_instance_steps

workflow_histories

Có thể mở rộng

workflow_comments

workflow_attachments

workflow_permissions

---

### V. workflows

Đây là Aggregate Root.

| Column      |
| ----------- |
| id          |
| code        |
| name        |
| description |
| version     |
| status      |
| created_at  |
| updated_at  |

---

### VI. code

Ví dụ

news_publish

page_publish

contact_process

school_review

visa_application

Không đổi.

VII. version

Ví dụ

1

2

3

Cho phép thay đổi Workflow mà không ảnh hưởng Instance cũ.

---

### VIII. status
draft

published

archived

---

### IX. workflow_steps

Định nghĩa các bước.

| Column      |
| ----------- |
| id          |
| workflow_id |
| code        |
| name        |
| step_type   |
| sort_order  |

Ví dụ

draft

↓

review

↓

approved

↓

published

---

### X. step_type

Ví dụ

start

normal

approval

end

---

### XI. workflow_transitions

Định nghĩa đường đi.

| Column       |
| ------------ |
| id           |
| workflow_id  |
| from_step_id |
| to_step_id   |
| action_code  |

Ví dụ

review

↓

approve

↓

published

Hoặc

review

↓

reject

↓

draft

---

### XII. action_code

Ví dụ

approve

reject

submit

cancel

rollback

Không hard-code trong Service.

---

### XIII. workflow_instances

Đây là Workflow đang chạy.

| Column          |
| --------------- |
| id              |
| workflow_id     |
| entity_type     |
| entity_id       |
| current_step_id |
| status          |
| started_by      |
| started_at      |
| completed_at    |

---

### XIV. entity_type

Ví dụ

news

page

contact

form

school

Workflow không cần biết chi tiết Domain.

XV. entity_id

Ví dụ

news

↓

125
XVI. status
running

completed

cancelled

rejected

---

### XVII. workflow_instance_steps

Lưu từng bước đã đi qua.

| Column               |
| -------------------- |
| id                   |
| workflow_instance_id |
| step_id              |
| assigned_admin_id    |
| started_at           |
| completed_at         |
| result               |

Ví dụ

Review

↓

Approved

---

### XVIII. workflow_histories

Lưu toàn bộ lịch sử.

| Column               |
| -------------------- |
| id                   |
| workflow_instance_id |
| action               |
| performed_by         |
| comment              |
| created_at           |

Ví dụ

Approve

↓

Nguyễn Văn A

---

### XIX. workflow_comments

Nếu cần trao đổi.

| Column               |
| -------------------- |
| id                   |
| workflow_instance_id |
| admin_id             |
| comment              |
| created_at           |

Không lưu trong History.

---

### XX. workflow_attachments

Nếu bước duyệt cần File.

| Column               |
| -------------------- |
| id                   |
| workflow_instance_id |
| media_file_id        |

Tham chiếu

media_files

---

### XXI. Quan hệ với News
news

↓

workflow_instances
XXII. Quan hệ với Page
pages

↓

workflow_instances
XXIII. Quan hệ với Contact
contacts

↓

workflow_instances
XXIV. Quan hệ với Notification

Mỗi Transition có thể sinh:

workflow_histories

↓

notification_events

Workflow không gửi Email trực tiếp.

XXV. Quan hệ với RBAC

Transition chỉ được thực hiện nếu:

admin

↓

permission

Được phép.

Workflow không tự kiểm tra quyền.

RBAC Service chịu trách nhiệm.

---

### XXVI. API
GET /workflows

GET /workflow-instances

POST /workflow-instances

POST /workflow-instances/{id}/transition

GET /workflow-instances/{id}/history

---

### XXVII. CMS

Workflow Manager

Workflow List
Step Designer
Transition Designer
Workflow Monitor
Pending Approval
History

---

### XXVIII. Index

workflows

UNIQUE(code)

---

workflow_steps

UNIQUE(workflow_id, code)

---

workflow_instances

INDEX(entity_type, entity_id)

---

workflow_histories

INDEX(workflow_instance_id)

---

### XXIX. Soft Delete

Chỉ áp dụng:

workflows

Không Soft Delete:

workflow_instances
workflow_histories
workflow_instance_steps

Đây là dữ liệu nghiệp vụ cần được bảo toàn.

---

### XXX. Checklist

Sau bài này thống nhất:

- ✅ Workflow là Aggregate Root.
- ✅ Workflow Definition tách khỏi Instance.
- ✅ Step và Transition tách riêng.
- ✅ Instance chỉ tham chiếu Entity.
- ✅ Có History.
- ✅ Có Version.
- ✅ Có Approval.
- ✅ Không phụ thuộc Contact/Page/News.

---

### XXXI. Điều chỉnh quan trọng

Đây là điểm mà nhiều hệ thống thiết kế sai.

**Không lưu trạng thái Workflow trong Entity**

Ví dụ:

news

status = review

Sau này rất khó:

biết ai duyệt,
biết lúc nào,
rollback,
nhiều Workflow khác nhau.

Khuyến nghị:

news

↓

workflow_instances

↓

current_step

Entity chỉ cần lưu trạng thái nghiệp vụ tối thiểu (ví dụ published), còn toàn bộ quy trình nằm trong Workflow Domain.

---

### XXXII. Điều chỉnh Transition

Không nên lưu điều kiện bằng code.

Thêm bảng:

workflow_transition_conditions

| Column          |
| --------------- |
| id              |
| transition_id   |
| condition_type  |
| condition_value |

Ví dụ

permission

↓

news.publish

Hoặc

role

↓

editor

Điều này giúp thay đổi quy trình mà không cần sửa code.

---

### XXXIII. Workflow Assignment

Một Step thường cần người xử lý.

Khuyến nghị bổ sung:

workflow_assignments

| Column                    |
| ------------------------- |
| id                        |
| workflow_instance_step_id |
| admin_id                  |
| assigned_at               |
| accepted_at               |
| completed_at              |

Điều này cho phép:

giao việc,
nhận việc,
theo dõi SLA,
thống kê hiệu suất.

---

### XXXIV. Kiến trúc cuối cùng
workflows
│
├── workflow_steps
│
├── workflow_transitions
│      └── workflow_transition_conditions
│
├── workflow_instances
│      │
│      ├── workflow_instance_steps
│      │       └── workflow_assignments
│      │
│      ├── workflow_histories
│      ├── workflow_comments
│      └── workflow_attachments
│
└── notification_events

---

### XXXV. Điều chỉnh cuối cùng (khuyến nghị)

Để thống nhất với toàn bộ các Domain trước (Widget, Form, Contact, Notification...), mình khuyến nghị không sử dụng cặp entity_type + entity_id trực tiếp.

Thay vào đó, tạo một bảng trung gian:

workflow_targets

| Column               | Ý nghĩa                               |
| -------------------- | ------------------------------------- |
| id                   | PK                                    |
| workflow_instance_id | FK                                    |
| target_type          | news / page / contact / form / school |
| target_id            | ID của bản ghi nghiệp vụ              |

Ưu điểm:

Một Workflow có thể quản lý nhiều đối tượng nếu cần.
Dễ mở rộng sang các nghiệp vụ phức tạp.
Tránh sửa cấu trúc workflow_instances trong tương lai.

Nếu hiện tại mỗi Workflow chỉ áp dụng cho một đối tượng thì bạn vẫn có thể giữ entity_type + entity_id để đơn giản. Tuy nhiên, nếu mục tiêu là CMS Enterprise có khả năng mở rộng nhiều năm, mô hình workflow_targets sẽ linh hoạt hơn.

---

### XXXVI. Kiến trúc hoàn chỉnh
workflows
│
├── workflow_steps
│
├── workflow_transitions
│      └── workflow_transition_conditions
│
├── workflow_instances
│      ├── workflow_targets
│      ├── workflow_instance_steps
│      │      └── workflow_assignments
│      ├── workflow_histories
│      ├── workflow_comments
│      └── workflow_attachments
│
└── notification_events

Sau bài này, Phase 04 – Domain Modeling đã hoàn thiện một tập các Domain cốt lõi theo hướng Enterprise:

Mỗi Domain chỉ chịu trách nhiệm cho nghiệp vụ của chính nó.
Các Domain liên kết với nhau thông qua ID và Event, không phụ thuộc chặt vào nhau.
Kiến trúc sẵn sàng mở rộng theo hướng DDD, CQRS hoặc Event-Driven nếu sau này dự án phát triển lớn hơn mà không phải thay đổi mô hình dữ liệu nền tảng.

---