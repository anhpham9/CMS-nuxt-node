## Bài 007 - Thiết kế Frontend Architecture (Nuxt 4 CMS)

**Mục tiêu**

Frontend sẽ gồm 3 ứng dụng nằm chung một project

```Bash
Nuxt 4
│
├── Public Website
│
├── User Portal
│
└── Admin CMS
```

Mỗi phần hoàn toàn độc lập.

---

**Cấu trúc thư mục**

```Bash
frontend
│
├── app.vue
│
├── assets
│
├── components
│
├── composables
│
├── layouts
│
├── middleware
│
├── pages
│
├── plugins
│
├── stores
│
├── utils
│
└── types
```

---

### 1. assets

```Bash
assets
│
├── css
│
│   ├── tailwind.css
│   ├── variables.css
│   ├── public.css
│   ├── admin.css
│   └── user.css
│
├── images
│
├── icons
│
└── fonts
```

---

### 2. components

Tách theo module.

```Bash
components
│
├── common
│
├── ui
│
├── forms
│
├── public
│
├── admin
│
└── user
```

Ví dụ

```Bash
components
-----
Button.vue

↓

components/ui/Button.vue
```

---

```Bash
Header

↓

components/public/Header.vue
```

---

### 3. composables

```Bash
composables
-----

useApi.ts

useToast.ts

useDialog.ts

useTheme.ts

usePermission.ts

useAuth.ts

usePagination.ts

useUpload.ts
```

---

### 4. layouts

```Bash
layouts
-----

public.vue

admin.vue

user.vue

auth.vue
```

---

### 5. middleware

```Bash

middleware
-----

admin.ts

user.ts

guest.ts

permission.ts
```

---

### 6. pages

```Bash
pages
│
├── public
│
├── user
│
└── admin
```

---

Public

```Bash
pages/public
-----

index.vue

about.vue

contact.vue

news

service
```

---

User

```Bash
pages/user
-----

dashboard.vue

profile.vue

documents.vue

orders.vue

services.vue
```

---

Admin

```Bash
pages/admin
-----

dashboard.vue

users

admins

roles

permissions

settings

themes

media

news

services

contacts

pages

menus
```

---

### 7. plugins

```Bash
plugins
-----

axios.ts

dayjs.ts

theme.ts

toast.ts

permission.ts
```

---

### 8. stores

Pinia

```Bash
stores
-----

auth.ts

theme.ts

user.ts

admin.ts

setting.ts

notification.ts
```

---

### 9. utils

```Bash
utils
-----

date.ts

number.ts

slug.ts

upload.ts

color.ts

cookie.ts
```

---

### 10. types

```Bash
types
-----

user.ts

admin.ts

role.ts

permission.ts

theme.ts

news.ts
```

---

**Chia component**

Ví dụ

Button.

```Bash
ui

Button

↓

Button.vue
ButtonGroup.vue
ButtonIcon.vue
ButtonLoading.vue
```

Input

```Bash
Input.vue

InputPassword.vue

InputDate.vue

InputPhone.vue

InputMoney.vue
```

Select

```Bash
Select.vue

SelectRole.vue

SelectProvince.vue

SelectCountry.vue
```

Modal

```Bash
Modal.vue

ConfirmModal.vue

DeleteModal.vue

PreviewModal.vue
```

Table

```Bash
Table.vue

TablePagination.vue

TableToolbar.vue

TableEmpty.vue

TableLoading.vue
```

Card

```Bash
Card.vue

CardHeader.vue

CardBody.vue

CardFooter.vue
```

Toast

```Bash
Toast.vue

ToastSuccess.vue

ToastError.vue
```



---

### 11. API

Không fetch trực tiếp.

```Bash
services

admin

user

public
```

Ví dụ

```Bash
services

admin/news.ts

admin/user.ts

admin/setting.ts

public/news.ts

public/contact.ts

user/profile.ts

user/document.ts
```

Ví dụ

```TypeScript
export const NewsService = {

    list() {},

    create() {},

    update() {},

    remove() {}

}
```

Page chỉ gọi

```TypeScript
await NewsService.list()
```

không viết

```TypeScript
fetch(...)
```

ở page.

```Bash

```

---

### 12. Theme

```Bash
stores/theme.ts

↓

Theme API

↓

CSS Variables

↓

Tailwind
```

Sơ đồ:

```Bash
Database
      │
      ▼
Express API
      │
      ▼
Pinia Theme Store
      │
      ▼
CSS Variables
      │
      ▼
Components
```

Ví dụ

```Bash
Button

↓

var(--color-primary)

↓

Database

↓

Admin đổi màu

↓

Button đổi màu
```

Không sửa code.

---

### 13. Route

```Bash
/

Public

------------------

/login

/register

User Auth

------------------

/me

/dashboard

/profile

User Portal

------------------

/admin/login

Admin Login

------------------

/admin

Admin CMS
```

---

### Kiến trúc tổng thể

```Bash
Nuxt 4
│
├── layouts
│      ├── public.vue
│      ├── user.vue
│      ├── admin.vue
│      └── auth.vue
│
├── pages
│      ├── public
│      ├── user
│      └── admin
│
├── components
│      ├── ui
│      ├── public
│      ├── user
│      └── admin
│
├── services
│      ├── public
│      ├── user
│      └── admin
│
├── stores
│      ├── auth
│      ├── theme
│      ├── setting
│      └── notification
│
├── middleware
│      ├── admin.ts
│      ├── user.ts
│      ├── guest.ts
│      └── permission.ts
│
└── types
```

---