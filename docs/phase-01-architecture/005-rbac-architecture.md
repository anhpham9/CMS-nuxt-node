## Bài 005 - Thiết kế RBAC (Role Based Access Control)

**Mục tiêu**

Sau bài này framework của bạn sẽ hỗ trợ

✅ Phân quyền theo module

✅ Phân quyền CRUD

✅ Phân quyền menu

✅ Phân quyền API

✅ Phân quyền Component

✅ Phân quyền Button

và sau này có thể mở rộng ABAC (Attribute Based Access Control).

---

### 1. Kiến trúc

```Bash
Admin

↓

Role

↓

Permission

↓

Menu

↓

API

↓

Page

↓

Button
```

---

### 2. CRUD

Mỗi module luôn có

```Bash
view

create

update

delete

```

Ví dụ

School

```Bash
schools.view

schools.create

schools.update

schools.delete
```

Settings

```Bash
settings.view

settings.update
```

Không cần delete.

---

### 3. Super Admin

Không cần lưu hết permission.

Chỉ cần

```Bash
roles

code

super_admin
```

Middleware

```JavaScript
if(role.code==="super_admin")

return next();
```

Không cần query.

---

### 4. Chia module

Ví dụ

```Bash
Dashboard

Users

Roles

Permissions

News

Categories

Services

Media

Files

Contacts

FAQs

Settings

Theme

Menu

Notification

Audit

Backup

```

---

**Permission của từng module**

Ví dụ News

```Bash
news.view

news.create

news.update

news.delete

news.publish

news.unpublish

news.export
```

Không chỉ CRUD.

---

Media

```Bash
media.view

media.upload

media.delete

media.download
```

---

**Menu Permission**

Sau này

menu

không hardcode.

Ví dụ

```Bash
Sidebar

↓

News
```

chỉ hiện nếu có

```Bash
news.view
```

Ví dụ

```Bash
if(can("news.view"))

show Menu
```

---

**Button Permission**

Ví dụ

Editor

không được delete.

Nút

```Bash
Delete
```

không hiện.

Vue

```Vue
<Button

v-if="can('news.delete')"

>
Delete
</Button>
```

---

**API Permission**

Express

```JavaScript
router.post(

"/news",

checkPermission("news.create"),

createNews
)
```

Delete

```JavaScript
router.delete(

"/news/:id",

checkPermission("news.delete"),

deleteNews
)
```

---

### 5. Middleware

```Bash
Admin Login

↓

JWT

↓

Role

↓

Permissions

↓

Cache

↓

req.permissions
```

Controller

```Bash
if(req.permissions.includes("news.create"))

```

---

### 6. Permission Cache

Login

↓

query

```Bash
role_permissions
```

↓

cache vào JWT hoặc Redis.

Không query DB mỗi request.

Ví dụ

```Bash
[
"news.view",

"news.create",

"users.view"
]
```

---

### 7. Pinia

```Bash
adminStore

↓

permissions

↓

[
news.view,

news.create
]
```

Component

```Bash
const {can}=usePermission();
can("news.delete")
```

↓

true

↓

hiện nút.

---

### 8. usePermission()

```Bash
can(permission)

cannot(permission)

hasRole(role)

isSuperAdmin()

```

---

### 9. Sidebar

```Bash
Dashboard

News

Users

Settings

Media
```

↓

lọc

↓

render.

---

**Cấu trúc cuối cùng**

```Bash
admins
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

Middleware

        │

        ▼

Sidebar

Page

API

Button

Component

```

**Những điểm đề xuất cải tiến so với nhiều CMS hiện nay**

bổ sung thêm một lớp nữa là resources.

```Bash
resource = news
action = create
scope = all

```

Ví dụ:

|resource	|action	|scope	|code|
|--|--|--|--|
|news	|view	|all	|news.view|
|news	|update	|own	|news.update.own|
|news	|update	|all	|news.update.all|
|users	|delete	|all	|users.delete|