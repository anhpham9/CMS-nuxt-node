## Bài 053 - RBAC Domain

--- 

### I. Mục tiêu

Sau bài này chúng ta sẽ thiết kế hoàn chỉnh:

Roles
Permissions
Admin Roles
Role Permissions
Permission Groups

để toàn bộ CMS dùng chung.

--- 

### II. RBAC là gì?

RBAC

↓

Role Based Access Control

Không cấp quyền trực tiếp cho Admin.

Mà:

Admin

↓

Role

↓

Permission

--- 

### III. Kiến trúc

admins

    │

    ▼

admin_roles

    │

    ▼

roles

    │

    ▼

role_permissions

    │

    ▼

permissions

    │

    ▼

permission_groups

Đây sẽ là kiến trúc chuẩn cho toàn bộ dự án.

--- 

### IV. Các bảng

RBAC Domain gồm:

roles

permissions

permission_groups

admin_roles

role_permissions

--- 

### V. permission_groups

Đây là bảng nhiều hệ thống bỏ qua.

Nhưng mình khuyến nghị nên có.

Ví dụ:

Pages

News

Media

Forms

Members

Dashboard

| Column      |
| ----------- |
| id          |
| code        |
| name        |
| description |
| sort_order  |
| created_at  |
| updated_at  |

---

Ví dụ dữ liệu:

| code      |
| --------- |
| dashboard |
| pages     |
| news      |
| media     |
| users     |
| settings  |

--- 

### VI. permissions

Ví dụ

| Column              |
| ------------------- |
| id                  |
| permission_group_id |
| code                |
| name                |
| description         |
| created_at          |
| updated_at          |

---

Ví dụ

pages.view

pages.create

pages.update

pages.delete

Hoặc

media.upload

media.delete

--- 

### VII. Quy tắc đặt code

Khuyến nghị:

resource.action

Ví dụ

news.publish

pages.update

widgets.sort

media.upload

users.reset_password

Không dùng:

EDIT_PAGE

--- 

### VIII. roles

| Column      |
| ----------- |
| id          |
| code        |
| name        |
| description |
| is_system   |
| created_at  |
| updated_at  |

---

Ví dụ

super_admin

editor

seo_manager

translator

reviewer

--- 

### IX. is_system

Nếu

true

↓

Không cho phép xóa.

Ví dụ

super_admin

--- 

### X. admin_roles

Đây là bảng nối.

Không lưu:

admins.role_id

Thay vào đó:

admin_roles

| Column      |
| ----------- |
| id          |
| admin_id    |
| role_id     |
| assigned_by |
| assigned_at |

---

Quan hệ:

admins

1

↓

N

admin_roles

N

↓

1

roles

Một Admin có thể mang nhiều Role.

--- 

### XI. role_permissions

Bảng nối.

| Column        |
| ------------- |
| id            |
| role_id       |
| permission_id |
| created_at    |

---

Quan hệ:

roles

1

↓

N

role_permissions

N

↓

1

permissions

--- 

### XII. Vì sao dùng bảng nối?

Ví dụ:

Editor

Có:

30 permission

Không thể lưu trong một cột.

--- 

### XIII. Không cấp Permission trực tiếp

Không tạo:

admin_permissions

ở giai đoạn đầu.

Tất cả quyền đi qua Role.

Nếu sau này có nhu cầu đặc biệt, mới bổ sung lớp override.

--- 

### XIV. Có Translation?

Có.

Tên hiển thị của:

- Role
- Permission
- Permission Group

có thể dịch.

Ví dụ:

roles
↓

role_translations

--- 

permissions

↓

permission_translations

--- 

### XV. Index

roles

Unique

code

--- 

permissions

Unique

code

--- 

permission_groups

Unique

code

--- 

admin_roles

Index

admin_id
role_id

Unique:

UNIQUE(admin_id, role_id)

--- 

role_permissions

Unique:

UNIQUE(role_id, permission_id)

--- 

### XVI. Soft Delete

Thông thường:

roles

Có Soft Delete.

permissions

Không nên xóa.

Chỉ thêm mới.

--- 

### XVII. Quan hệ với Admin Domain
admins

↓

admin_roles

↓

roles

Admin Domain không biết Permission.

Chỉ biết Role.

--- 

### XVIII. Quan hệ với Menu

Sau này Menu có thể hiển thị theo Permission.

Ví dụ:

Media Menu

↓

media.view

--- 

### XIX. Quan hệ với API

Middleware:

Require Permission

Ví dụ

pages.update

--- 

### XX. Quan hệ với Frontend

Nuxt Admin

↓

Ẩn hiện nút:

Delete

Publish

Export

theo Permission.

--- 

### XXI. Không dùng Permission Name để kiểm tra

Sai

if(permission.name=="Delete")

Đúng

permission.code

--- 

### XXII. Permission không phụ thuộc UI

Ví dụ:

pages.publish

Không phải:

publish_button

Permission mô tả nghiệp vụ, không mô tả giao diện.

--- 

### XXIII. Seed

Permission

↓

Seed.

--- 

Role

↓

Seed.

--- 

Permission Group

↓

Seed.

Không tạo bằng tay trong Production.

--- 

### XXIV. Quy tắc mở rộng

Nếu thêm Module mới.

Ví dụ:

Scholarships

Chỉ cần:

permission_group

↓

scholarships

và các permission:

scholarships.view
scholarships.create
scholarships.update
scholarships.delete

Không cần sửa cấu trúc Database.

--- 

### XXV. Checklist

Sau bài này thống nhất:

- ✅ Admin và Permission không nối trực tiếp.
- ✅ Permission Group tồn tại độc lập.
- ✅ Role và Permission dùng bảng nối.
- ✅ Một Admin có nhiều Role.
- ✅ Một Role có nhiều Permission.
- ✅ Permission dùng resource.action.
- ✅ Dùng code để kiểm tra quyền.
- ✅ Seed cho Role và Permission.
- ✅ RBAC tách hoàn toàn khỏi Admin Domain.

--- 

### XXVI. Điều chỉnh quan trọng cho dự án

Sau khi xem toàn bộ kiến trúc CMS (Workflow, Menu Builder, Widget Engine, Theme Engine...), mình đề xuất Permission không chỉ có CRUD.

Nên chia thành 4 nhóm quyền.

--- 

#### 1. Read

view

list

export

--- 

#### 2. Write

create

update

delete

--- 

#### 3. Workflow

submit

approve

reject

publish

unpublish

--- 

#### 4. System

assign_role

reset_password

backup

restore

Điều này rất quan trọng vì sau này Workflow Engine sẽ dựa vào các quyền này thay vì chỉ có CRUD.

--- 

### XXVII. Bổ sung một lớp quan trọng: Permission Scope

Đây là phần nhiều hệ thống bỏ qua.

Thay vì chỉ có:

pages.update

nên chuẩn hóa theo phạm vi (scope):

| Permission           | Ý nghĩa                      |
| -------------------- | ---------------------------- |
| `pages.view`         | Xem danh sách/trang          |
| `pages.create`       | Tạo mới                      |
| `pages.update`       | Sửa                          |
| `pages.delete`       | Xóa                          |
| `pages.publish`      | Xuất bản                     |
| `pages.approve`      | Duyệt                        |
| `pages.restore`      | Khôi phục bản ghi đã xóa mềm |
| `pages.force_delete` | Xóa vĩnh viễn                |

Điều này sẽ giúp phân quyền rất chi tiết mà không cần thay đổi Database.

--- 

### XXVIII. Chuẩn phân quyền theo tầng

Từ bài này trở đi, mọi Domain trong CMS sẽ áp dụng cùng một quy tắc:

| Tầng            | Ví dụ          |
| --------------- | -------------- |
| Module          | `pages`        |
| Action          | `update`       |
| Permission Code | `pages.update` |
| Role            | `editor`       |
| Admin           | `Nguyễn Văn A` |

Luồng kiểm tra quyền sẽ luôn là:

Admin
    ↓
Role
    ↓
Permission
    ↓
Module Action

Đây là mô hình RBAC chuẩn, nhất quán với kiến trúc Enterprise và đủ linh hoạt để sau này mở rộng sang các cơ chế phân quyền nâng cao nếu dự án phát triển lớn hơn.

---