## Bài 012 - Menu Builder & Navigation Manager

**Mục tiêu**

Thay vì trong Nuxt viết

```Bash
<ul>
  <li><NuxtLink to="/">Trang chủ</NuxtLink></li>
  <li><NuxtLink to="/about">Giới thiệu</NuxtLink></li>
  <li><NuxtLink to="/services">Dịch vụ</NuxtLink></li>
</ul>
```

thì Header chỉ gọi

```Bash
GET /api/public/menus/header
```

và render.

Toàn bộ menu sửa trong CMS.

---

### Kiến trúc

```Bash
Nuxt

↓

Menu API

↓

Express

↓

PostgreSQL
```

---

### Database

**menus**

Một website có nhiều menu.

Ví dụ

```Bash
Header

Footer

Sidebar

Mobile

User Menu

Admin Menu
```

---

Bảng menus

| field       | type           |
| ----------- | -------------- |
| id          | BIGINT PK      |
| name        | varchar        |
| code        | varchar UNIQUE |
| description | text           |
| is_active   | boolean        |
| created_at  | timestamp      |

---

**menu_items**

Đây mới là bảng chính.

| field           | type             |
| --------------- | ---------------- |
| id              | BIGINT           |
| menu_id         | BIGINT FK        |
| parent_id       | BIGINT           |
| title           | varchar          |
| url             | varchar          |
| page_id         | BIGINT nullable  |
| icon            | varchar          |
| target          | varchar          |
| sort_order      | int              |
| visible         | boolean          |
| permission_code | varchar nullable |
| created_at      | timestamp        |

---

**parent_id**

Cho phép menu nhiều cấp.

Ví dụ

```Bash
Giới thiệu
```

↓

```Bash
Lịch sử

↓

Đội ngũ

↓

Sứ mệnh
```


```Bash
Giới thiệu

├── Đội ngũ

├── Sứ mệnh

└── Lịch sử
```

---

Có thể lồng tiếp

```Bash
Dịch vụ

├── Du học

│    ├── Nhật

│    ├── Hàn

│    └── Úc

├── Visa

└── Dịch thuật

```

---

**Không hard-code URL**

Nếu menu trỏ tới page.

```Bash
page_id
```

↓

```Bash
pages.id
```

Lúc render

↓

lấy slug.

Nếu page đổi slug

```Bash
/about

↓

/gioi-thieu
```

menu không phải sửa.

---

**Internal / External Link**

url

Có thể là

```Bash
/news
```

hoặc

```Bash
https://facebook.com
```

---

**target**

```Bash
_self

_blank
```

---

**icon**

Ví dụ

```Bash
fa-home
hero-home
mdi-home
```

---

**permission_code**

Admin menu

Ví dụ

```Bash
USER_VIEW
```

Chỉ hiện nếu admin có quyền.

Public menu

```Bash
NULL
```

---

**Header**

Nuxt

```Bash
Header.vue

↓

useMenu("HEADER")
```

---

**Footer**

Nuxt

```Bash
Footer.vue

↓

useMenu("FOOTER")
```

---

**Mega Menu**

Có thêm trường

```Bash
menu_type

NORMAL

MEGA

COLUMN

CATEGORY
```

Ví dụ

```Bash
Du học

▼

------------------------

Nhật

Hàn

Úc

Canada

Mỹ

------------------------

Tin tức

Học bổng

Visa
```

---

**Menu Types**

Có thể định nghĩa:

```Bash
LINK
PAGE
CATEGORY
NEWS
CUSTOM
DROPDOWN
MEGA
```

---

**Drag & Drop**

CMS

```Bash
Header

☰ Trang chủ

☰ Giới thiệu

☰ Tin tức

☰ Dịch vụ

☰ Liên hệ
```

Kéo

↓

Đổi vị trí

↓

Lưu

↓

Update

```Bash
sort_order
```

---

**Multi Language (giai đoạn sau)**

Không lưu

```Bash
title
```

mà

```Bash
menu_item_translations
```

Ví dụ

```Bash
Trang chủ

Home

ホーム
```

---

**Cache**

Menu gần như không thay đổi.

Nên

```Bash
Express

↓

Memory Cache

↓

Redis

↓

DB
```

Sau khi admin sửa menu

↓

Clear cache.

---

**API**

GET

```Bash
/api/public/menus/header
```

↓

```Bash
[
 {
   title:"Trang chủ",
   url:"/"
 },
 {
   title:"Tin tức",
   url:"/news"
 }
]
```

---

Admin

```Bash
GET

/api/admin/menus
```

```Bash
POST

/api/admin/menus
```

```Bash
PUT

/api/admin/menu-items
```

```Bash
DELETE

/api/admin/menu-items
```

---

**Nuxt**

Composables

```Bash
useMenu.ts
-----

const { menu } = await useMenu("HEADER")
```


```Bash
Header.vue
-----


<li v-for="item in menu">
```

Không cần hard-code.

---

**Folder**


```Bash
backend/modules/menu/

├── controllers/
├── services/
├── repositories/
├── routes/
├── validators/
├── cache/
└── menu.module.ts
```

Frontend

```Bash
composables/

useMenu.ts
```


```Bash
components/navigation/

Header.vue

Footer.vue

Sidebar.vue

MegaMenu.vue

Breadcrumb.vue

MobileMenu.vue
```

---