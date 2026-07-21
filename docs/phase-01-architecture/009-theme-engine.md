## Bài 009 - Theme Engine & CMS quản lý giao diện

**Mục tiêu**

Admin có thể thay đổi:

- Logo
- Favicon
- Màu chủ đạo
- Màu nền
- Font
- Border Radius
- Shadow
- Header style
- Footer style
- Button style
- Light / Dark
- Hero Banner
- Layout Boxed / Full Width
- ...

không cần deploy.

---

### 1. Kiến trúc


```Bash
PostgreSQL

↓

Express API

↓

Pinia Theme Store

↓

CSS Variables

↓

UI Components

```

---

### 2. Luồng hoạt động

```Bash
Admin

↓

Đổi màu Primary

↓

POST /admin/theme

↓

Database

↓

Frontend load theme

↓

update CSS Variables

↓

Toàn bộ website đổi màu
```

Không rebuild.

Không restart.

---

### 3. Database

**Bảng themes**

themes

| field      | type      |
| ---------- | --------- |
| id         | uuid      |
| name       | varchar   |
| is_default | boolean   |
| created_at | timestamp |

Ví dụ

| id | name       |
| -- | ---------- |
| 1  | Default    |
| 2  | Christmas  |
| 3  | Blue       |
| 4  | University |

---

**Theme Variables**

theme_variables

| field    | type    |
| -------- | ------- |
| id       | uuid    |
| theme_id | uuid    |
| key      | varchar |
| value    | text    |

Ví dụ

| key       | value                |
| --------- | -------------------- |
| primary   | #1976d2              |
| secondary | #f5f5f5              |
| radius    | 12px                 |
| shadow    | 0 8px 20px rgba(...) |

---

### 4. Theme API

```Bash
GET

/api/public/theme
```

↓

```CSS
{

primary:"#1976d2",

radius:"8px",

shadow:"..."

}
```

Admin

```Bash
PUT

/api/admin/theme

```

---

### 5. Pinia Store

stores/theme.ts

```Bash
state

theme

variables

mode
```

Ví dụ


```CSS
{

mode:"light",

variables:{

primary:"#1976d2",

radius:"8px"

}

}
```

---

### 6. Composable

```Bash
useTheme()

loadTheme()

setTheme()

toggleDark()

updateVariable()
```

---

### 7. Plugin

plugins/theme.client.ts

```Bash
load

↓

call API

↓

set CSS Variables
```

---

### 8. CSS Variables

```CSS
background:var(--primary);
```

Ví dụ

Plugin
```
document.documentElement.style.setProperty(

"--primary",

"#1976d2"

)
```

Sau đó

Button
```
background:

var(--primary)
```

Đổi màu

↓

Toàn site đổi.

---

### 9. Dark Mode

```HTML
<html class="dark">
```

Plugin

```JavaScript
document.documentElement.classList.add("dark")
```

Dark Variables

```CSS
.dark{

--primary:#5ea8ff;

--background:#1b1b1b;

--text:#fff;

}
```

---

### 10. Theme Manager

CMS

```Bash
Appearance

↓

Theme
```

Có các tab

```Bash
General

Colors

Typography

Buttons

Header

Footer

Dark Mode

Advanced
```

---

### 11. General

```Bash
Site Name

Logo

Favicon

Loading

```

---

### 12. Colors

```Bash
Primary

Secondary

Danger

Warning

Success

Info

Text

Border

Background

```

Dùng
```
Color Picker
```

---

### 13. Typography

```Bash
Body Font

Heading Font

Base Font Size

Line Height
```


Ví dụ

```Bash
Inter

Roboto

Be Vietnam Pro

Open Sans
```


---

### 14. Radius

Slider

```Bash

0

4

8

12

16

20

```


---

### 15. Shadow

```Bash
None

Small

Medium

Large

```


---

### 16. Button Style

```Bash
Rounded

Square

Pill

```


---

### 17. Layout

```Bash
Boxed

Full Width

```


---

### 18. Container Width

```Bash
1140

1200

1280

1440

```


---

### 19. Header

```Bash
Transparent

Sticky

Fixed

Normal

```


---

### 20. Footer

```Bash
Light

Dark

Minimal

Corporate

```


---

### 21. Menu

```Bash
Left

Center

Right

```


---

### 22. Animation

```Bash
Enable Animation

Duration

Ease

```


---

### 23. Theme Import

```Bash
Import JSON

```

Ví dụ

```CSS

{

primary:"#1976d2",

radius:"8px"

}

```


---

### 24. Export

```Bash
theme.json

```

Khách A

↓

Export

↓

Khách B

↓

Import

↓

Xong.


---

### 25. Live Preview

Admin đổi


```Bash
Primary

↓

Color Picker

↓

Button đổi màu ngay


```

không Save.

---

### 26. Save

```Bash
PUT

/theme

```


---

### 27. Reset

```Bash
Restore Default

```


---

### 28. Theme Presets

CMS

```Bash

Default

Blue

Green

Corporate

Education

Dark

Christmas

Tet

```


---

### 29. Theme Scheduler (nâng cao)

```Bash
25/12

↓

Theme Noel

↓

01/01

↓

Default


```

Tự động.

---

### 30. White Label

Một hệ thống

```Bash
schoolA.com

↓

Theme A

Logo A
```

```Bash
schoolB.com

↓

Theme B

Logo B
```

Chung code.

---
