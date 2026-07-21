## Bài 014 - Theme Engine & Runtime Styling Architecture

**Mục tiêu**

Sau bài này, website sẽ có khả năng:

- đổi toàn bộ màu website trong CMS
- đổi Font
- đổi Border Radius
- đổi Shadow
- đổi Button Style
- đổi Header Style
- đổi Footer Style
- đổi Dark Mode
- đổi Light Mode
- đổi Layout Width
- đổi Spacing
- đổi Animation

mà không cần build lại Nuxt.

---

### Ý tưởng

Thay vì CSS viết kiểu

```CSS
.btn-primary{
    background:#0d6efd;
}
```

thì sẽ là

```CSS
.btn-primary{
    background:var(--color-primary);
}
```

Toàn bộ website chỉ dùng CSS Variables.

---

### Kiến trúc

```Bash
Admin CMS

↓

Theme API

↓

Database

↓

Nuxt

↓

CSS Variables

↓

UI Components
```

---

Đúng

```Bash
color_primary=#ff0000
```

Theme chỉ lưu token.

---

### Design Tokens

Theme không lưu

```Bash
button đỏ
```

mà lưu

```Bash
Primary

Secondary

Danger

Success
```

Ví dụ

```Bash
Primary

↓

#d32f2f
```

Button sẽ lấy

```CSS
var(--color-primary)
```

---

### Theme Database

Không tạo một bảng có 200 cột.

Nên dùng Key Value.

```Bash
theme_settings
```

| id       | BIGINT  |
| -------- | ------- |
| theme_id | BIGINT  |
| key      | varchar |
| value    | text    |

---

Ví dụ

```Bash

color.primary=#d32f2f

color.secondary=#003366

font.family=Inter

radius.md=8px

shadow.md=0 4px 12px rgba(...)

layout.maxWidth=1280px
```

---

**themes**

Một website có nhiều theme.

| field      | type    |
| ---------- | ------- |
| id         | BIGINT  |
| name       | varchar |
| code       | varchar |
| is_default | boolean |
| is_active  | boolean |

---

Ví dụ

```Bash
Default
Dark
Christmas
Summer
Corporate
```

Admin chỉ cần

```Bash
Active Theme

↓

Corporate
```

---

### Theme Categories

Token nên chia nhóm.


```Bash
Colors
Typography
Spacing
Border Radius
Shadow
Animation
Header
Footer
Buttons
Forms
Cards

```

---

### Color Tokens


```Bash
color.primary
color.secondary
color.success
color.warning
color.error
color.text
color.background
color.surface
color.border
color.link

```

---

### Typography


```Bash
font.family
font.size.base
font.weight.bold
line.height
```

---

### Radius


```Bash
radius.sm
radius.md
radius.lg
```

---

### Shadow


```Bash
shadow.sm
shadow.md
shadow.lg
```

Spacing

```Bash
space.xs
space.sm
space.md
space.lg
```

Breakpoints

```Bash
screen.sm

640
```

```Bash
screen.md

768
```

```Bash
screen.lg

1024
```

---

### Layout

```Bash
layout.container

1280px
```

```Bash
layout.sidebar

280px
```

---

### Header

```Bash
header.height
header.background
header.shadow
```

---

### Footer

```Bash
footer.background
footer.text
footer.padding
```

---

### Button Tokens

```Bash
button.primary.background
button.primary.text
button.primary.radius
button.primary.shadow

```

---

### Form

```Bash
input.border
input.focus
input.background

```

---

### Card

```Bash
card.background
card.padding
card.radius

```

---

### Animation

```Bash
animation.duration
animation.easing
animation.scale

```

---

### Dark Mode

Theme sẽ có

```Bash
Light

↓

Token
```

và

```Bash
Dark

↓

Token khác
```

Ví dụ

Light

```Bash
background

↓

white
```

Dark

```Bash
background

↓

#161616
```

Nuxt chỉ cần

```HTML
<html class="dark">
```

là đổi.

---

### Runtime

Nuxt startup

↓

gọi

```Bash
GET

/api/public/theme
```

↓

trả về

```JSON
{
 "color.primary":"#d32f2f",
 "radius.md":"8px",
 "font.family":"Inter"
}
```

↓

inject

```CSS
:root{

--color-primary:#d32f2f;

--radius-md:8px;

--font-family:Inter;

}
```

Không cần build.

---

### Tailwind

Tailwind không nên chứa màu.

Đúng

```TypeScript
colors:{
 primary:"rgb(var(--color-primary))"
}
```

Hoặc

```CSS
background:var(--color-primary)
```

Tailwind chỉ để layout.

---

### Admin CMS

```Bash
Theme

├── Colors
├── Typography
├── Buttons
├── Header
├── Footer
├── Forms
├── Cards
├── Radius
├── Shadows
├── Layout
├── Animations
├── Dark Mode
└── Export

```

---

### Theme Preview

Admin sửa

```Bash
Primary

↓

Blue
```

Preview

↓

Header

↓

Button

↓

Card

↓

Footer

đổi ngay.

Không cần Save.

---

### Theme Import / Export

Xuất

```Bash
Corporate.json
```

Import

```Bash
Corporate.json
```

Website khác

↓

Import

↓

Có theme ngay.

---

### Versioning

```Bash
Theme v1

↓

Theme v2

↓

Theme v3
```

Có thể rollback.

---

### Cache

Theme gần như không đổi.


```Bash
Memory

↓

Redis

↓

Database

```

---

### API

Public

```Bash
GET

/api/public/theme
```

Admin

```Bash
GET

/api/admin/themes
```

```Bash
POST

/api/admin/themes
```

```Bash
PUT

/api/admin/themes/{id}
```

```Bash
PUT

/api/admin/theme-settings
```

---

### Backend Module

```Bash
backend/modules/theme/

├── controllers
├── services
├── repositories
├── validators
├── cache
├── routes
└── theme.module.ts
```

---

### Frontend

```Bash
composables/

useTheme.ts
```

```Bash
plugins/

theme.client.ts
```

```Bash
utils/

themeTokens.ts
```

---

### Quy trình khởi động

```Bash
Nuxt Start

↓

Load Theme

↓

Inject CSS Variables

↓

Render Components

```

Component không biết màu gì.

Component chỉ biết

```Bash
background:var(--color-primary)
```

---

### Tương lai

Kiến trúc này cho phép sau này phát triển thêm:

- White Label (mỗi khách hàng một giao diện)
- Theme Marketplace
- Theme Clone
- Theme Scheduler (Noel, Tết tự đổi giao diện)
- Theo người dùng (mỗi user chọn Light/Dark)
- Theo tenant (SaaS nhiều khách hàng dùng chung hệ thống)

---