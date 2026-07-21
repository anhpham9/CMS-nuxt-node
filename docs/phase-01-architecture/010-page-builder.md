## Bài 010 – Page Builder CMS (Layout Builder)

**Mục tiêu**

Admin có thể tạo trang như sau:

```Bash
Trang chủ

↓

Hero

↓

Giới thiệu

↓

Thống kê

↓

Video

↓

Danh sách dịch vụ

↓

Tin tức

↓

FAQ

↓

Footer

```

mà không cần lập trình.

---

Homepage.vue chỉ có

```Vue
<PageRenderer page="home"/>
```

Toàn bộ layout lấy từ database.

---

### 1. Kiến trúc

```Bash
Nuxt

↓

PageRenderer

↓

API

↓

PostgreSQL

↓

Sections

↓

Components

```

---

### 2. Các bảng

**pages**

| field           | type            |
| --------------- | --------------- |
| id              | bigint          |
| slug            | varchar         |
| title           | varchar         |
| seo_title       | varchar         |
| seo_description | text            |
| status          | draft/published |
| created_at      |                 |

---

**page_sections**

Một trang có nhiều section.

| field        | type    |
| ------------ | ------- |
| id           | bigint  |
| page_id      | bigint  |
| section_type | varchar |
| sort_order   | int     |
| is_visible   | bool    |
| settings     | jsonb   |

---

### 3. Kiến trúc Section


```Bash
Hero

↓

HeroRenderer
```

```Bash
News

↓

NewsRenderer
```

```Bash
FAQ

↓

FaqRenderer
```

---

Frontend

```Bash
components/page-builder/

HeroSection.vue

NewsSection.vue

FaqSection.vue

GallerySection.vue

CTASection.vue

VideoSection.vue
```

---

### 4. PageRenderer

```Bash
pages/index.vue

↓

<PageRenderer slug="home"/>

```

---

PageRenderer

```Bash
GET

/api/public/pages/home
```

↓


```Bash
{

sections:[

...

]

}
```

↓

Render

---


Pseudo code


```Bash
for(section){

renderComponent()

}

```

---

Ví dụ

```Bash
Hero
```

↓

Render

```Bash
HeroSection
```

---

News

↓

```Bash
NewsSection
```

---

FAQ

↓

```Bash
FaqSection
```

---

Mapping

```TypeScript
const map={

hero:HeroSection,

faq:FaqSection,

news:NewsSection

}
```

---

Sau đó

```Html
<component

:is="map[type]"

```

Đây chính là Dynamic Component.

---

### 5. Hero Settings


```Bash
{

title,

subtitle,

button,

image,

background,

align,

height

}

```

Frontend

HeroSection.vue

```Bash
props.settings
```

↓

```Html
<h1>

{{settings.title}}

</h1>

```

---

### 6. News Section


```Bash
{

category,

limit,

style

}
```

↓

API

↓

lấy đúng category.

---

### 7. Gallery


```Bash
{

layout:"grid",

columns:4,

gap:20

}
```

---

### 7. Video


```Bash
{

youtube,

autoplay,

ratio

}
```

---

### 8. CTA


```Bash
{

title,

button,

background

}
```

---

### 9.Form


```Bash
{

fields:[...]

}
```

---

### 10. Tabs


```Bash
{

tabs:[...]

}
```

---

### 11. Accordion


```Bash
{

items:[...]

}
```

---

### 12. Slider


```Bash
{

autoplay,

speed,

loop

}
```

---

### 13. Counter


```Bash
{

start,

end,

duration

}
```

---

### 14. Timeline


```Bash
{

items:[...]

}
```

---

### 15. Team


```Bash
{

style,

columns

}
```

---

### 16. Testimonials


```Bash
{

style,

autoplay

}
```

---

### 17. Logo Cloud


```Bash
{

logos:[...]

}
```

---

### 18. CMS

Admin

```Bash
Pages

↓

Home

```

↓

Sections

---

Hiển thị

```Bash
☰ Hero

☰ Features

☰ News

☰ FAQ

☰ CTA
```

Có thể kéo.

---

Drag & Drop

```Bash
Hero

↓

News

↓

FAQ
```

↓

Thành

```Bash
News

↓

Hero

↓

FAQ
```

Chỉ update

```Bash
sort_order
```

---

Ẩn section

```Bash
Visible

☑
```

↓

false

↓

Frontend không render.

---

### 19. Duplicate

```Bash
Hero

↓

Duplicate
```

↓

Hero Copy

---

### 20. Delete


```Bash
DELETE
```

---

### 21. Add Section


```Bash
+

↓

Hero

↓

Gallery

↓

News

↓

FAQ
```

---

### 22. Section Library

Có sẵn

```Bash
Hero 01

Hero 02

Hero 03

Hero 04
```


Ví dụ

```Bash
Corporate Hero

Education Hero

University Hero

Landing Hero
```

Admin chọn

↓

Insert

↓

Xong.

---

### 23. Preview

Không Save

↓

Render

↓

Preview.

---

### 24. Publish

```Bash
Draft

↓

Published
```

--- 

### 25. Version


```Bash
Version

1

2

3

4
```

Có thể rollback.

--- 

### 26. Responsive Settings

Desktop

Tablet

Mobile

```Bash
{

paddingDesktop,

paddingMobile,

columnsMobile

}
```

--- 

### 27. Animation


```Bash
Fade

Zoom

Slide

Rotate
```

--- 

### 28. Visibility


```Bash
Desktop

Tablet

Mobile
```

Ví dụ

```Bash
Hero Desktop

↓

ẩn trên Mobile
```

--- 

### 29. Permission

Marketing

được sửa

```Bash
News

Banner
```

Không được sửa

```Bash
Header

Footer
```

--- 

### Page Builder Folder

```Bash
components/
└── page-builder/
    ├── PageRenderer.vue
    ├── SectionRenderer.vue
    ├── Hero/
    │   ├── HeroSection.vue
    │   ├── HeroEditor.vue
    │   └── HeroSchema.ts
    ├── News/
    │   ├── NewsSection.vue
    │   ├── NewsEditor.vue
    │   └── NewsSchema.ts
    ├── FAQ/
    ├── Gallery/
    ├── CTA/
    ├── Video/
    └── ...

```

Mỗi section nên được đóng gói thành một "module" gồm:

- Section.vue: giao diện hiển thị ngoài public.
- Editor.vue: giao diện chỉnh sửa trong CMS.
- Schema.ts: định nghĩa các trường cấu hình (field, kiểu dữ liệu, giá trị mặc định, validation). Từ schema này bạn có thể tự động sinh form trong CMS thay vì viết tay mỗi lần thêm section mới.

---

### Database tối ưu hơn

Thay vì chỉ có page_sections, mình khuyên bạn tách thêm:

```Bash
pages
```

↓

```Bash
page_sections
```

↓

```Bash
section_templates
```

↓

```Bash
section_versions
```

↓

```Bash
section_assets
```

Điều này cho phép:

- tái sử dụng section giữa nhiều trang,
- lưu lịch sử chỉnh sửa,
- rollback từng section,
- clone section giữa các website.

---

### Luồng render hoàn chỉnh

```Bash
User truy cập

/services
      │
      ▼
Nuxt Page
      │
      ▼
<PageRenderer slug="services"/>
      │
      ▼
GET /api/public/pages/services
      │
      ▼
Express
      │
      ▼
PostgreSQL
      │
      ▼
pages
page_sections
section data
      │
      ▼
JSON
      │
      ▼
SectionRenderer
      │
      ▼
Hero
Service
Pricing
FAQ
Contact
```

---