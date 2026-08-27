## Bài 069 — Dashboard Domain

---

### I. Mục tiêu

Dashboard Domain quản lý:

Dashboard
Widget Layout
Dashboard Configuration
Dashboard Widget Instance
Dashboard Filter
Dashboard Preference

Không quản lý:

Widget Definition
News
Contact
Member
Report

Dashboard chỉ chịu trách nhiệm:

Hiển thị dữ liệu.

Không sinh dữ liệu.

II. Trách nhiệm
Dashboard

↓

Layout

↓

Widgets

↓

Filters

↓

Preferences
III. Dashboard ≠ Widget

Đây là điểm rất nhiều CMS thiết kế sai.

Sai

Dashboard

↓

Widget

↓

Widget tự truy vấn Database.

---

Đúng

Dashboard

↓

Dashboard Widget

↓

Widget Definition

↓

Data Provider

Dashboard chỉ chứa:

widget nào
vị trí
kích thước

---

### IV. Kiến trúc
dashboards
      │
      ├──────────────┐
      │              │
      ▼              ▼
dashboard_widgets dashboard_preferences
      │
      ▼
dashboard_filters

---

### V. Các bảng
dashboards

dashboard_widgets

dashboard_filters

dashboard_preferences

Có thể mở rộng

dashboard_shares

dashboard_snapshots

dashboard_favorites

---

### VI. dashboards

Aggregate Root.

| Column         |
| -------------- |
| id             |
| code           |
| name           |
| description    |
| dashboard_type |
| is_default     |
| created_at     |
| updated_at     |

---

### VII. dashboard_type

Ví dụ

system

admin

member

public
VIII. code

Ví dụ

admin-home

editor-home

member-home

analytics

Không thay đổi.

IX. is_default

Dashboard mặc định.

Ví dụ

Admin Login

↓

Admin Dashboard

---

### X. dashboard_widgets

Một Dashboard gồm nhiều Widget.

| Column       |
| ------------ |
| id           |
| dashboard_id |
| widget_id    |
| pos_x        |
| pos_y        |
| width        |
| height       |
| config_json  |

Không lưu HTML.

---

### XI. widget_id

Tham chiếu

widgets

Widget Definition.

XII. config_json

Ví dụ

{
  "chart":"line",
  "days":30,
  "color":"blue"
}

Đây là Runtime Configuration.

Không phải Widget Definition.

XIII. Layout

Khuyến nghị Grid.

12 Columns

Ví dụ

┌───────┬───────┐
│       │       │
│  A    │   B   │
│       │       │
├───────┴───────┤
│       C       │
└───────────────┘

---

### XIV. dashboard_preferences

Lưu theo User.

| Column       |
| ------------ |
| id           |
| dashboard_id |
| admin_id     |
| layout_json  |
| updated_at   |

Ví dụ

Admin A

↓

Ẩn Widget

↓

Lưu Preference.

---

### XV. dashboard_filters

Filter toàn Dashboard.

| Column        |
| ------------- |
| id            |
| dashboard_id  |
| filter_code   |
| default_value |

Ví dụ

Date Range

↓

30 ngày.

---

Hoặc

Country

↓

Japan

---

### XVI. Không lưu dữ liệu thống kê

Sai

dashboard

↓

total_member

Dashboard chỉ đọc dữ liệu.

Không lưu dữ liệu.

---

### XVII. Dashboard Share

Khuyến nghị

dashboard_shares

| Column       |
| ------------ |
| id           |
| dashboard_id |
| admin_id     |
| permission   |

Ví dụ

view
edit

---

### XVIII. Dashboard Snapshot

Khuyến nghị.

dashboard_snapshots

Lưu ảnh Dashboard.

Hoặc Export.

XIX. Dashboard Favorite

Nếu nhiều Dashboard.

dashboard_favorites

↓

Dashboard thường dùng.

XX. Quan hệ với Widget
dashboard_widgets

↓

widgets

Không copy Widget.

XXI. Quan hệ với RBAC

Dashboard không kiểm tra quyền.

RBAC quyết định

Admin nào

↓

được xem Dashboard nào.

XXII. Quan hệ với Notification

Widget

↓

Unread Notification

↓

Notification Domain.

XXIII. Quan hệ với Contact

Widget

↓

Today's Contacts

↓

Contact Domain.

XXIV. Quan hệ với Workflow

Widget

↓

Pending Approval

↓

Workflow Domain.

XXV. Quan hệ với Search

Widget

↓

Popular Keyword

↓

Search Domain.

---

### XXVI. API
GET /dashboards

GET /dashboards/{id}

PUT /dashboards/{id}/layout

GET /dashboards/default

POST /dashboards/{id}/widgets

---

### XXVII. CMS

Dashboard Builder

Grid Editor
Drag & Drop
Widget Picker
Save Layout
Share Dashboard
Restore Layout

---

### XXVIII. Index

dashboards

UNIQUE(code)

---

dashboard_widgets

INDEX(dashboard_id)

---

dashboard_preferences

UNIQUE(dashboard_id, admin_id)

---

### XXIX. Soft Delete

Có thể áp dụng cho:

dashboards

Không áp dụng cho

dashboard_preferences

Preference có thể xóa cứng khi người dùng reset giao diện.

---

### XXX. Checklist

Sau bài này thống nhất:

- ✅ Dashboard là Aggregate Root.
- ✅ Dashboard khác Widget.
- ✅ Layout riêng.
- ✅ Preference riêng.
- ✅ Filter riêng.
- ✅ Widget Definition dùng lại từ Widget Domain.
- ✅ Dashboard chỉ hiển thị dữ liệu, không lưu dữ liệu nghiệp vụ.

---

### XXXI. Điều chỉnh quan trọng

Đây là điểm mà nhiều hệ thống Enterprise thiết kế rất tốt.

**Dashboard không truy cập Database trực tiếp**

Sai

Dashboard Widget

↓

SELECT ...

Đúng

Dashboard Widget

↓

Dashboard Service

↓

Data Provider

↓

Domain Service

Ví dụ

Pending Contacts Widget

↓

Contact Statistics Provider

↓

Contact Repository

Nhờ vậy Widget có thể tái sử dụng ở:

Dashboard
Trang báo cáo
Trang chủ Admin
API

---

### XXXII. Dashboard Widget Runtime

Không lưu trạng thái Widget trong bảng widgets.

Mỗi Dashboard Widget có cấu hình riêng.

Ví dụ cùng Widget:

Top News

Dashboard A

7 ngày

Dashboard B

30 ngày

Dashboard C

90 ngày

Tất cả đều dùng cùng một Widget Definition.

Khác nhau ở:

config_json

---

### XXXII. Dashboard Widget Runtime

Không lưu trạng thái Widget trong bảng widgets.

Mỗi Dashboard Widget có cấu hình riêng.

Ví dụ cùng Widget:

Top News

Dashboard A

7 ngày

Dashboard B

30 ngày

Dashboard C

90 ngày

Tất cả đều dùng cùng một Widget Definition.

Khác nhau ở:

config_json

---

### XXXIV. Dashboard Preset

Khuyến nghị thêm:

dashboard_presets

Ví dụ

Super Admin

Editor

Marketing

Consultant

Mỗi Preset là một Dashboard mặc định.

Khi tạo Admin mới:

Role

↓

Dashboard Preset

↓

Dashboard Layout

---

### XXXV. Dashboard Refresh Strategy

Không phải Widget nào cũng Refresh giống nhau.

Ví dụ

| Widget          | Refresh |
| --------------- | ------- |
| Pending Contact | 30 giây |
| Visitor Today   | 1 phút  |
| Revenue         | 5 phút  |
| News Statistics | 10 phút |

Khuyến nghị thêm vào dashboard_widgets

| Column           |
| ---------------- |
| refresh_interval |

---

### XXXVI. Dashboard Export

Khuyến nghị hỗ trợ

PDF

Excel

PNG

Không thực hiện trong Dashboard Domain.

Dashboard chỉ tạo Snapshot.

Export Domain xử lý.

---

### XXXVII. Kiến trúc cuối cùng
dashboards
│
├── dashboard_widgets
│      ├── widget_id
│      ├── config_json
│      └── refresh_interval
│
├── dashboard_filters
│
├── dashboard_preferences
│
├── dashboard_presets
│
├── dashboard_shares
│
└── dashboard_snapshots

---

### XXXVIII. Điều chỉnh cuối cùng cho dự án

Với hệ thống du học của bạn, Dashboard nên được thiết kế theo Role + Domain thay vì chỉ theo Role.

Ví dụ:

**Super Admin**

Tổng số Member
Contact mới
Workflow chờ duyệt
CPU/RAM Server
Backup gần nhất
Thông báo hệ thống

**Content Editor**

Bài viết chờ duyệt
Tin đã xuất bản
SEO Audit
Bài viết cần cập nhật

**Tư vấn viên**

Contact mới
Follow-up hôm nay
Hồ sơ đang xử lý
Lịch hẹn

**Marketing**

Lượt truy cập
Từ khóa tìm kiếm
Form đăng ký
Hiệu quả Landing Page

Điều này giúp Dashboard thực sự phản ánh nghiệp vụ của từng nhóm người dùng thay vì chỉ là một giao diện thống kê chung.

---