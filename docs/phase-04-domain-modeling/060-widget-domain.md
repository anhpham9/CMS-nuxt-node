## Bài 060 - Widget Domain

---

### I. Mục tiêu

Widget Domain quản lý:

Widget Definition
Widget Instance
Widget Content
Widget Configuration
Widget Version
Widget Translation

Không quản lý:

Pages
Theme
SEO
Workflow
II. Trách nhiệm
Widget

↓

Configuration

↓

Content

↓

Rendering
III. Kiến trúc
widgets
      │
      ├──────────────┐
      │              │
      ▼              ▼
widget_contents   widget_configs
      │
      ▼
widget_translations

      │
      ▼
widget_versions

Page sẽ liên kết bằng:

page_widgets

↓

widgets
IV. Các bảng

Widget Domain gồm:

widgets

widget_contents

widget_translations

widget_configs

widget_versions

---

### V. widgets

Aggregate Root.

| Column      |
| ----------- |
| id          |
| widget_type |
| code        |
| status      |
| created_by  |
| updated_by  |
| created_at  |
| updated_at  |
| deleted_at  |

---

### VI. widget_type

Ví dụ

hero

banner

rich-text

gallery

faq

contact-form

school-list

news-list

button

video

Đây là loại Widget.

Không phải tên Component.

VII. code

Ví dụ

homepage-hero

footer-contact

visa-banner

Code duy nhất.

Không đổi.

VIII. Status
draft

published

archived

---

### IX. widget_contents

Đây là bảng chứa dữ liệu.

| Column      |
| ----------- |
| id          |
| widget_id   |
| language_id |
| title       |
| subtitle    |
| body        |
| created_at  |
| updated_at  |

Ví dụ Hero

Tiêu đề

↓

Giới thiệu

↓

Nút

---

### X. Không lưu title_vi

Sai

title_vi

title_ja

Đúng

widget_contents

↓

language_id
XI. body

Body có thể là:

HTML
JSON
Markdown

Khuyến nghị:

JSONB

đối với Widget phức tạp.

Ví dụ Gallery

[
 image1,
 image2,
 image3
]

---

### XII. widget_configs

Đây là bảng cấu hình.

Không phải nội dung.

| Column       |
| ------------ |
| id           |
| widget_id    |
| config_key   |
| config_value |

Ví dụ

columns

↓

3

---

autoplay

↓

true

---

background_color

↓

#ffffff

Áp dụng đúng chuẩn Key-Value mà chúng ta đã thống nhất từ các bài trước.

---

### XIII. Không tạo

Sai

widgets

columns

background_color

padding

margin

animation

Sau vài năm sẽ có hơn 100 cột.

---

### XIV. widget_versions

| Column        |
| ------------- |
| id            |
| widget_id     |
| version_no    |
| snapshot_json |
| created_by    |
| created_at    |

Dùng để Rollback.

---

### XV. Media

Widget không lưu:

image_url

Đúng

widget_media_relations

---

### XVI. widget_media_relations

Một Widget có nhiều Media.

| Column        |
| ------------- |
| id            |
| widget_id     |
| media_file_id |
| usage_type    |
| sort_order    |

Ví dụ

Hero

↓

Background

---

Gallery

↓

Image

---

### XVII. usage_type

Ví dụ

background

thumbnail

gallery

icon

video
XVIII. Quan hệ với Pages
pages

↓

page_widgets

↓

widgets

Widget không biết Page.

Page biết Widget.

XIX. Quan hệ với Media
widgets

↓

widget_media_relations

↓

media_files
XX. Quan hệ với Localization
widget_contents

↓

languages
XXI. Quan hệ với Theme

Widget chỉ nhận Theme Token.

Ví dụ

primary

secondary

surface

Không lưu CSS.

XXII. Quan hệ với Form Builder

Widget

↓

Form Widget

↓

form_id

↓

forms

XXIII. Quan hệ với News

Ví dụ

Widget

↓

News List

↓

news_category_id

↓

news_categories

Không copy dữ liệu.

XXIV. Quan hệ với School

Ví dụ

School List Widget

↓

school_category_id

---

### XXV. API

GET /widgets

GET /widgets/{id}

POST /widgets

PUT /widgets/{id}

DELETE /widgets/{id}

POST /widgets/{id}/duplicate

---

### XXVI. CMS

Widget Builder

↓

Widget List

↓

Editor

↓

Preview

↓

Version History

↓

Media Picker

↓

Translation

XXVII. Index

widgets

Unique

code

widget_contents

Unique

(widget_id, language_id)

widget_configs

Unique

(widget_id, config_key)

widget_media_relations

Index

widget_id

media_file_id

---

### XXVIII. Soft Delete

Chỉ

widgets

Không Soft Delete

- widget_configs
- widget_contents
- widget_versions

---

### XXIX. Checklist

Sau bài này thống nhất:

- ✅ Widget là Aggregate Root.
- ✅ Nội dung tách riêng.
- ✅ Config theo Key-Value.
- ✅ Translation riêng.
- ✅ Media quan hệ riêng.
- ✅ Version riêng.
- ✅ Widget không biết Page.
- ✅ Page biết Widget.
- ✅ Widget tái sử dụng được.

---

### XXX. Điều chỉnh quan trọng cho dự án

Với CMS của bạn (Nuxt + Node + PostgreSQL + Widget Engine), mình khuyến nghị tách Widget thành 2 tầng:

#### 1. Widget Definition (định nghĩa)

widgets

Ví dụ:

Hero

Gallery

FAQ

News List

Đây là "khuôn mẫu" (template) của Widget.

---

#### 2. Widget Instance (thực thể sử dụng)

page_widgets

Ví dụ:

Homepage Hero

↓

Widget Hero

↓

Có config riêng

Trang khác:

Visa Hero

↓

Cũng Widget Hero

↓

Nhưng nội dung khác

Điều này tương tự cách React/Vue hoạt động:

Component

↓

<Props>

↓

Instance

---

### XXXI. Điều chỉnh kiến trúc quan trọng

Ở các bài trước, chúng ta đã thống nhất không lạm dụng JSON khi dữ liệu có cấu trúc rõ ràng.

Vì vậy:

**Không nên**

widget_contents.body (JSONB)

chứa toàn bộ dữ liệu của Widget.

Ví dụ:

{
  "title": "...",
  "button": "...",
  "image": "...",
  "cards": [...]
}

Cách này khiến:

khó tìm kiếm,
khó dịch,
khó kiểm tra ràng buộc dữ liệu,
khó mở rộng API.

---

**Khuyến nghị**

Chỉ dùng JSONB cho cấu hình động hoặc dữ liệu không cố định.

Ví dụ:

widget_configs

config_key

↓

layout

↓

{
  "columns":4,
  "gap":24
}

Trong khi các nội dung có cấu trúc rõ ràng nên tách thành bảng riêng.

Ví dụ:

hero_widget_contents

faq_widget_items

gallery_widget_items

news_list_widget_settings

Điều này dẫn đến một nguyên tắc rất quan trọng:

Widget Domain chỉ định nghĩa hạ tầng chung. Mỗi Widget phức tạp có thể có các bảng nghiệp vụ riêng của chính nó.

---

### XXXII. Kiến trúc cuối cùng của Widget Domain

Sau khi kết hợp với toàn bộ các Phase trước, Widget Domain sẽ có kiến trúc:

widgets
│
├── widget_contents
│
├── widget_configs
│
├── widget_versions
│
├── widget_media_relations
│
├── hero_widget_contents
├── gallery_widget_items
├── faq_widget_items
├── news_list_widget_settings
├── form_widget_settings
└── ...

Trong đó:

widgets là Aggregate Root.
Các bảng widget_* cung cấp hạ tầng chung.
Các Widget nghiệp vụ phức tạp có bảng riêng để đảm bảo dữ liệu chuẩn hóa, dễ mở rộng và dễ truy vấn.

Đây là kiến trúc thường thấy ở các CMS Enterprise, nơi vừa giữ được khả năng mở rộng của Widget Engine, vừa tránh việc biến một cột JSONB thành "cơ sở dữ liệu bên trong cơ sở dữ liệu". Điều này cũng phù hợp với định hướng xuyên suốt mà chúng ta đã xây dựng từ Phase 01 đến nay.

---