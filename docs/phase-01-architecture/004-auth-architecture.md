## Bài 004 - Thiết kế Authentication cho 2 hệ thống độc lập

**Frontend**

```Bash
Public
├── Trang chủ
├── Giới thiệu
├── Dịch vụ
├── Tin tức
├── Liên hệ
├── Login
├── Register
├── User Profile
└── User Dashboard


Admin

/admin/login
/admin
/admin/users
/admin/news
/admin/settings
...

```

Backend
```Bash
Auth Public

/api/auth/login
/api/auth/register
/api/auth/logout
/api/auth/me


Auth Admin

/api/admin/auth/login
/api/admin/auth/logout
/api/admin/auth/me

```

---

### 1. Backend Folder

Tách auth.

```Bash
backend/src

controllers/

    auth/
        userAuth.controller.js
        adminAuth.controller.js

middlewares/

    auth/

        userAuth.js
        adminAuth.js

routes/

    auth.routes.js
    adminAuth.routes.js

services/

    auth/

        userAuth.service.js
        adminAuth.service.js

```

---

### 2. JWT

Nên tách luôn.

```Bash
JWT_PUBLIC_SECRET

JWT_ADMIN_SECRET

```

.env

```Bash
JWT_PUBLIC_SECRET=xxxxxxxx

JWT_ADMIN_SECRET=yyyyyyyy

```

utils

```Bash
jwt.public.js

generateUserToken()

verifyUserToken()

```

jwt.admin.js

```Bash
generateAdminToken()

verifyAdminToken()

```

---

### 3. Middleware

User

```Bash
userAuth.js

↓

cookie user_token

↓

verify

↓

req.user

```

Admin

```Bash
adminAuth.js

↓

cookie admin_token

↓

verify

↓

req.admin

```

---

### 4. Cookie

User

```Bash
user_token
```

Admin

```Bash
admin_token
```

Ví dụ

User

```Bash
Set-Cookie

user_token=xxxxx
```

Admin

```Bash
Set-Cookie

admin_token=yyyy
```

Như vậy hoàn toàn không xung đột.

Có thể login cả User và Admin cùng lúc.

---

### 5. API

Public


```Bash
POST /api/auth/register

POST /api/auth/login

POST /api/auth/logout

GET /api/auth/me

PUT /api/auth/profile

PUT /api/auth/change-password

```

Admin

```Bash
POST /api/admin/auth/login

POST /api/admin/auth/logout

GET /api/admin/auth/me

PUT /api/admin/auth/profile

PUT /api/admin/auth/change-password

```

---

### 6. Frontend

Tách composable.

```Bash
composables/

useUserAuth.ts

useAdminAuth.ts

```

---

User

```Bash
login()

logout()

me()

register()

```

---

Admin

```Bash
login()

logout()

me()

```

---

### 7. Middleware Nuxt

Không dùng middleware auth chung.

```Bash
middleware/

user.ts

admin.ts

guest.ts

```

---

**user.ts**

```Bash
Nếu chưa login

↓

vẫn xem public

↓

chỉ chặn

/profile

/orders

/documents

```

---

**admin.ts**

```Bash
Nếu chưa login

↓

/admin/login

```

---

**guest.ts**

Nếu đã login User

```Bash
/login

/register

↓

redirect

/profile

```

---

Nếu đã login Admin

```Bash
/admin/login

↓

/admin

```

---

### 8. Pinia

Tách Store.

```Bash
stores/

user.ts

admin.ts

```

---

### 9. Layout

```Bash
layouts/

public.vue

user.vue

admin.vue

empty.vue

```

Public

```Bash
Header

Menu

Footer
```

---

User

```Bash
Header

Sidebar user

Content

```

---

Admin

```Bash
Sidebar

Navbar

Content

```

---

### 10. Pages


```Bash
pages/

index.vue

about.vue

services.vue

news/

contact.vue
```

---


User

```Bash
pages/

login.vue

register.vue

profile/

dashboard/

documents/
```

---


Admin

```Bash
pages/admin/

login.vue

index.vue

users/

news/

settings/

roles/

permissions/
```

---

### 11. Phân quyền

```Bash
Admin

admin

↓

role

↓

permissions

```

---


Ví dụ

```Bash
News.Create

News.Edit

News.Delete

```

---

### 12. Sau khi Login

User

```Bash
Cookie

↓

user_token

↓

Profile
```

---


Admin

```Bash
Cookie

↓

admin_token

↓

Role

↓

Permissions

↓

CMS
```

---

### 13. Luồng hoàn chỉnh

```Bash
Visitor

↓

Trang public

↓

Register

↓

users

↓

Login

↓

user_token

↓

Trang cá nhân

────────────────────────────

Admin

↓

/admin/login

↓

admins

↓

admin_token

↓

Role

↓

Permission

↓

CMS

```

---

Chúng ta đã có kiến trúc xác thực tách biệt hoàn toàn:

```Bash

Backend
├── User Auth
├── Admin Auth
├── User JWT
├── Admin JWT
├── User Cookie
├── Admin Cookie
├── User Middleware
├── Admin Middleware
└── User/Admin Session

Frontend
├── Public Layout
├── User Layout
├── Admin Layout
├── User Store
├── Admin Store
├── User Middleware
└── Admin Middleware

```
