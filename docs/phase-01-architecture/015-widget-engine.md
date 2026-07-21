## Bài 015 - Widget Engine & Dynamic Component System

**Mục tiêu**

Đây là một trong những module quan trọng nhất của CMS.

Sau bài này, website sẽ có khả năng:

- kéo thả từng khối nội dung
- tạo Landing Page không cần code
- Hero Banner
- Slider
- Gallery
- News List
- FAQ
- Form
- Google Map
- Video
- HTML Block
- CTA
- Pricing
- Testimonials
- Team Members
- Counter
- Timeline
- Accordion
- Tabs

...

Toàn bộ được dựng từ Widget.

---

### Tư tưởng

Thay vì Page chỉ là HTML

```Bash
Home

↓

HTML
```

thì sẽ là

```Bash
Home

↓

Layout

↓

Rows

↓

Columns

↓

Widgets
```

Đây chính là kiến trúc của

- Elementor
- Webflow
- Gutenberg
- Wix
- Shopify Sections
- Oxygen Builder

---

### Page

Một page

```Bash
Trang chủ
```

không chứa HTML.

Mà chứa

```Bash
Sections
```

Ví dụ

```Bash
Home

↓

Hero

↓

Services

↓

Testimonials

↓

FAQ

↓

Contact
```

---

### Widget là gì?

Ví dụ

```Bash
Hero Banner
```

là 1 Widget.

```Bash
News List
```

là Widget.

```Bash
Button
```

là Widget.

```Bash
Gallery
```

là Widget.


---

### Database

**widgets**

Đây là danh mục Widget.

| field     | type    |
| --------- | ------- |
| id        | BIGINT  |
| code      | varchar |
| name      | varchar |
| icon      | varchar |
| category  | varchar |
| component | varchar |
| is_active | boolean |

---

Ví dụ

| code         |
| ------------ |
| hero         |
| news         |
| gallery      |
| faq          |
| contact_form |

---

**page_sections**

Một Page có nhiều Section.

| field            | type    |
| ---------------- | ------- |
| id               | BIGINT  |
| page_id          | BIGINT  |
| title            | varchar |
| sort_order       | int     |
| container_type   | varchar |
| background_type  | varchar |
| background_value | text    |
| padding_top      | int     |
| padding_bottom   | int     |
| margin_top       | int     |
| margin_bottom    | int     |
| is_visible       | boolean |

---

Ví dụ

```Bash
Section

↓

Hero
```

```Bash
Section

↓

Tin tức
```

```Bash
Section

↓

Đối tác
```

---

**page_widgets**

Đây là bảng quan trọng nhất.

| field        | type    |
| ------------ | ------- |
| id           | BIGINT  |
| section_id   | BIGINT  |
| widget_id    | BIGINT  |
| sort_order   | int     |
| column_width | int     |
| config_json  | jsonb   |
| is_visible   | boolean |

---

Ví dụ


```Bash
Section Hero

↓

Widget Hero Banner

↓

config_json
```

---

**config_json**

Ví dụ

```JSON
{
  "title":"Du học Nhật",
  "subtitle":"ABC Education",
  "image":15,
  "buttonText":"Đăng ký",
  "buttonLink":"/contact"
}
```

Không cần thêm cột.

---

**Widget Renderer**

Nuxt sẽ có

```Bash
WidgetRenderer.vue
```

Nó nhận

```Bash
Widget

↓

type

↓

component
```

↓

Render.

---

Ví dụ


```Bash
hero

↓

HeroWidget.vue
```


```Bash
faq

↓

FaqWidget.vue
```


```Bash
news

↓

NewsWidget.vue
```

---

**Dynamic Component**

Nuxt

```Bash
resolveComponent()

↓

defineAsyncComponent()

↓

import()
```

Ví dụ

```Bash
HeroWidget

↓

import()
```

Không import toàn bộ Widget.

Chỉ import Widget đang dùng.

Giảm bundle.

---

### Thư mục

```Bash
components/widgets/

Hero/

Gallery/

News/

FAQ/

Form/

Pricing/

Map/

Video/

Timeline/

Tabs/

Accordion/

Counter/

CTA/

Testimonials/

...
```

---

### Mỗi Widget

Ví dụ

```Bash

Hero
```

sẽ có


```Bash
Hero/

HeroWidget.vue

HeroEditor.vue

HeroPreview.vue

schema.ts

defaults.ts

validator.ts
```

---

### Schema

Ví dụ


```Bash
title

string
```

```Bash
subtitle

string
```

```Bash
button

string
```

Schema giúp CMS tự sinh Form.

---

### Default

```Bash
Hero

↓

Default Config
```

Ví dụ


```Bash
{
 "title":"Hero",
 "buttonText":"Read More"
}
```

---

### Validator

Kiểm tra


```Bash
Title

required
```

```Bash
Image

required
```

```Bash
Button

optional
```

---

### Widget Categories

```Bash
Basic
Content
Marketing
Media
Commerce
Forms
Social
Advanced
```

---

### Hero Widget

Config


```Bash
Title
Subtitle
Image
Overlay
Alignment
Height
Buttons
```

---

### News Widget

Không nhập bài viết.

Chỉ nhập


```Bash
Category
Limit
Sort
```

↓

API

↓

Load News.

---

### Gallery Widget

```Bash
Album

↓

Media Manager
```

---

### Form Widget

```Bash
Contact Form

↓

Form Builder
```

---

### Video Widget

```Bash
Youtube

↓

ID
```

---

### Google Map

```Bash
Latitude
Longitude
```

---

### CTA Widget

```Bash
Title
Button
Background
```

---

### HTML Widget

Cho phép


```Bash
HTML
CSS
JS
```

Có sandbox.

---

### Markdown Widget

```Bash
Markdown

↓

Render
```

---

### Widget Version

```Bash
Hero v1
```

↓


```Bash
Hero v2
```

Có Migration.

---

### Widget Registry

Backend


```Bash
Widget Registry
```

↓

Frontend


```Bash
Widget Registry
```

Cùng code.

Ví dụ


```Bash
hero

↓

HeroWidget.vue
```

---

### Widget API

```Bash
GET

/widgets
```

↓

Trả về


```Bash
Hero

Gallery

FAQ

News
```

---

### Admin Builder

Admin


```Bash
Widgets

↓

Drag

↓

Section
```

↓

Lưu


```Bash
page_widgets
```

---

### Runtime

```Bash
Open Page

↓

Load Sections

↓

Load Widgets

↓

Load Config

↓

Render
```

---

### Preview

Admin sửa


```Bash
Title
```

↓

Preview ngay.

Không Save.

---

### Lazy Loading

Widget dưới màn hình

↓

Không render.

Intersection Observer.

---

### Cache


```Bash
Widget

↓

Memory

↓

Redis

↓

Database
```

---

### Permission

Có Widget chỉ Admin dùng.

Ví dụ


```Bash
Raw HTML
```

Chỉ Super Admin.

---

### Reusable Widget

Widget có thể


```Bash
Save as Template
```

Ví dụ


```Bash
Hero Nhật Bản
```

↓

Page khác dùng lại.

---

### Widget Template

```Bash
Hero

↓

Export JSON
```

↓

Website khác Import.

---

### Widget Events

Ví dụ


```Bash
Hero Loaded
Button Click
Form Submitted
```

↓

Analytics.

---

### Widget Lifecycle

```Bash
beforeLoad
```

↓


```Bash
loadData
```

↓


```Bash
render
```

↓


```Bash
mounted
```

↓


```Bash
destroy
```

---

### Backend Module

```Bash
backend/modules/widgets/

controllers/

services/

repositories/

validators/

schemas/

registry/

routes/

widget.module.ts
```

---

### Frontend

```Bash
components/

widgets/

renderer/

WidgetRenderer.vue

WidgetEditor.vue

WidgetPreview.vue
```

---

### Page Builder

Sau bài này

Page Builder sẽ hoạt động như:


```Bash
Page

↓

Sections

↓

Rows

↓

Columns

↓

Widgets

↓

Theme

↓

Components

↓

HTML
```

---

### Kiến trúc nên nâng cấp thêm

Để hệ thống đạt mức enterprise và dễ mở rộng trong tương lai, mình khuyến nghị không lưu config_json trực tiếp trong page_widgets.

Thay vào đó:


```Bash
widget_definitions
```

Chứa định nghĩa của từng loại Widget (Hero, FAQ, Gallery...).

↓


```Bash
widget_instances
```

Mỗi widget được đặt trên một trang sẽ là một instance riêng.

↓


```Bash
widget_instance_data
```

Lưu dữ liệu (JSONB hoặc các trường động).

↓


```Bash
page_widget_instances
```

Chỉ lưu vị trí của widget trên trang (section nào, cột nào, thứ tự bao nhiêu).

Kiến trúc này giúp:

- tái sử dụng widget giữa nhiều trang
- clone widget rất dễ
- version widget
- publish/unpublish từng widget
- audit lịch sử chỉnh sửa
- hỗ trợ cache theo widget
- mở đường cho Widget Marketplace sau này

---

### Kết quả sau Bài 015

Sau bài này, kiến trúc CMS đã có thêm một mảnh ghép rất quan trọng:

✅ Widget Engine
✅ Dynamic Component System
✅ Widget Registry
✅ Widget Renderer
✅ Widget Editor
✅ Widget Preview
✅ Widget Templates
✅ Widget Reuse
✅ Lazy Loading
✅ Widget Lifecycle
✅ Widget Permissions
✅ Widget Events

---