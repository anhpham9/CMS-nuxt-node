## Bài 057 - Page Domain

### I. Mục tiêu

Page Domain quản lý:

Static Pages
Landing Pages
Dynamic Pages
Layout
Publish
Version
SEO
Translation
Widget Placement

Không quản lý:

Media
Widget
Theme
Workflow
Localization
II. Trách nhiệm

Page Domain

Page

↓

Layout

↓

Publish

↓

Version

Không chịu trách nhiệm:

Media

SEO

Widget

Translation

Workflow

Các Domain này chỉ được liên kết.

III. Kiến trúc
pages
     │
     ├──────────────┐
     │              │
     ▼              ▼
page_translations   page_widgets
     │              │
     ▼              ▼
 languages        widgets

     │
     ▼

page_seo

     │
     ▼

page_workflows
IV. Các bảng

Page Domain gồm:

pages

page_translations

page_widgets

page_versions

Liên kết với:

page_seo

workflow_instances

media_files

---

### V. pages

Đây là Aggregate Root.

| Column             |
| ------------------ |
| id                 |
| page_type          |
| slug               |
| layout_code        |
| thumbnail_media_id |
| status             |
| published_at       |
| created_by         |
| updated_by         |
| created_at         |
| updated_at         |
| deleted_at         |

---

### VI. page_type

Khuyến nghị

static

landing

campaign

system

Không hard-code trong code.

VII. slug

Ví dụ

/about

/visa

/process

/japanese-schools

Không lưu URL đầy đủ.

Chỉ lưu slug.

VIII. layout_code

Ví dụ

default

landing

full-width

sidebar-left

sidebar-right

Không lưu JSON Layout trong bảng pages.

IX. Status

Khuyến nghị

draft

review

approved

published

archived

Workflow sẽ điều khiển trạng thái này.

X. Thumbnail

Không lưu:

thumbnail_url

Chuẩn:

thumbnail_media_id

↓

media_files.id

---

### XI. page_translations

Không lưu:

title_ja

title_vi

Thay vào đó:

| Column      |
| ----------- |
| id          |
| page_id     |
| language_id |
| title       |
| summary     |
| content     |
| created_at  |
| updated_at  |

---

### XII. Vì sao Content nằm ở Translation?

Ví dụ

Giới thiệu

↓

日本語

↓

Tiếng Việt

Nội dung hoàn toàn khác nhau.

Cho nên phải nằm trong Translation.

---

### XIII. Slug đa ngôn ngữ?

Khuyến nghị: Có.

Đưa slug vào page_translations thay vì pages.

Khi đó:

| page_id | language | slug       |
| ------- | -------- | ---------- |
| 1       | ja       | about      |
| 1       | vi       | gioi-thieu |

Điều này phù hợp với kiến trúc đa ngôn ngữ đã xây dựng ở Phase 02.

=> Khi đó bảng pages không cần cột slug nữa.

---

### XIV. page_widgets

Page Builder sẽ dùng bảng này.

| Column     |
| ---------- |
| id         |
| page_id    |
| widget_id  |
| zone       |
| sort_order |
| created_at |

---

Ví dụ

Hero

↓

Introduction

↓

School List

↓

FAQ

↓

Contact

---

### XV. Zone

Ví dụ

header

hero

main

sidebar

footer

Không hard-code trong Nuxt.

---

### XVI. page_versions

Dùng cho Versioning.

| Column        |
| ------------- |
| id            |
| page_id       |
| version_no    |
| snapshot_json |
| created_by    |
| created_at    |

Snapshot lưu toàn bộ cấu trúc của Page tại thời điểm đó.

---

### XVII. Không lưu SEO

Sai

pages

meta_title

meta_description

Đúng

page_seo
XVIII. Không lưu Workflow

Sai

pages

approved_by

Đúng

workflow_instances
XIX. Không lưu Widget JSON

Sai

layout_json

Đúng

page_widgets
XX. Không lưu URL

Sai

https://abc.com/about

Đúng

about

Router sẽ sinh URL.

XXI. Quan hệ với Localization
pages

↓

page_translations

↓

languages
XXII. Quan hệ với Media
pages

↓

thumbnail_media_id

↓

media_files

Các ảnh trong nội dung sẽ do Editor hoặc Widget tham chiếu tới media_files, không lưu URL trực tiếp.

XXIII. Quan hệ với Widget
pages

↓

page_widgets

↓

widgets
XXIV. Quan hệ với SEO
pages

↓

page_seo

Một Page chỉ có một bản ghi SEO, còn nội dung SEO theo từng ngôn ngữ sẽ nằm ở page_seo_translations.

XXV. Quan hệ với Workflow
pages

↓

workflow_instances

Workflow quyết định trạng thái Publish.

XXVI. Quan hệ với Admin
created_by

↓

admins

---

### XXVII. API

GET /pages

GET /pages/{id}

POST /pages

PUT /pages/{id}

DELETE /pages/{id}

POST /pages/{id}/publish

POST /pages/{id}/restore
XXVIII. CMS

Page Builder gồm:

Danh sách Page
Editor
Widget Builder
Preview
Version History
Workflow
SEO
Translation
XXIX. Index

pages

page_type
status
published_at

page_translations

Unique:

(page_id, language_id)

Index:

slug

Nếu slug chỉ cần unique trong từng ngôn ngữ:

UNIQUE(language_id, slug)

Đây là lựa chọn phù hợp cho website đa ngôn ngữ.

---

### XXX. Soft Delete

Có.

Chỉ áp dụng:

pages

Không Soft Delete:

- page_versions
- page_widgets

---

### XXXI. Checklist

Sau bài này thống nhất:

- ✅ pages là Aggregate Root.
- ✅ Nội dung nằm trong page_translations.
- ✅ Slug đa ngôn ngữ nằm trong page_translations.
- ✅ Thumbnail dùng media_files.
- ✅ Widget dùng page_widgets.
- ✅ SEO tách Domain.
- ✅ Workflow tách Domain.
- ✅ Có Versioning.
- ✅ Không lưu URL đầy đủ.
- ✅ Không lưu JSON Layout trong pages.

---

### XXXII. Điều chỉnh quan trọng cho dự án

Vì dự án của bạn đã có Page Builder, mình đề xuất không để content trong page_translations là nguồn dữ liệu chính.

Thay vào đó:

page_translations

Chỉ lưu nội dung cơ bản:

title

summary

slug

**Nội dung thực tế của trang**

Được tạo bởi:

pages
        │
        ▼
page_widgets
        │
        ▼
widgets
        │
        ▼
widget_contents

Tức là toàn bộ nội dung hiển thị sẽ được xây dựng từ các Widget.

Điều này giúp:

- kéo-thả giao diện (drag & drop),
- tái sử dụng Widget,
- thay đổi bố cục mà không phải sửa HTML,
- phù hợp với kiến trúc Page Builder đã thiết kế ở Phase 01.

Nếu vẫn cần một số trang dạng HTML đơn giản (ví dụ điều khoản sử dụng), có thể tạo một Widget loại RichText và đặt toàn bộ nội dung vào Widget đó, thay vì lưu trực tiếp trong page_translations.

---

### XXXIII. Kiến trúc cuối cùng của Page Domain

Sau khi kết hợp tất cả các Phase trước, kiến trúc hoàn chỉnh sẽ là:

pages
│
├── page_translations
│
├── page_widgets
│        │
│        └── widgets
│                │
│                └── widget_contents
│
├── page_versions
│
├── page_seo
│        │
│        └── page_seo_translations
│
├── workflow_instances
│
└── thumbnail_media_id
         │
         ▼
    media_files


Đây là kiến trúc phù hợp với một CMS hiện đại, hỗ trợ:

- Website đa ngôn ngữ (Việt / Nhật và mở rộng thêm ngôn ngữ khác),
- Page Builder,
- SEO động,
- Workflow phê duyệt,
- Version History,
- Widget tái sử dụng,
- Media dùng chung,
- và vẫn đảm bảo tính mở rộng khi hệ thống phát triển lớn hơn.

---