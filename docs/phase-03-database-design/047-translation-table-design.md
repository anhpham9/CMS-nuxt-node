## Bài 047 — Translation Table Design

---

### I. Mục tiêu

Sau bài này chúng ta thống nhất:

Cách thiết kế Translation Table.
Cách chia Base Table và Translation Table.
Khi nào cần Translation.
Khi nào không cần.
Chuẩn cho toàn bộ CMS.

---

### II. Nguyên tắc lớn nhất

Không bao giờ lưu:

title_vi

title_ja

title_en

content_vi

content_ja

content_en

trong cùng một bảng.

Đây là anti-pattern.

---

### III. Kiến trúc chuẩn

Luôn tách:

pages

↓

page_translations

Ví dụ

pages

id
status
published_at
created_by
...

↓

page_translations

id
page_id
language_id

title

slug

content

seo_title

seo_description

---

### IV. Base Table

Base Table chỉ chứa dữ liệu không phụ thuộc ngôn ngữ.

Ví dụ

pages

| Cột          |
| ------------ |
| id           |
| status       |
| published_at |
| created_by   |
| updated_by   |
| created_at   |
| updated_at   |
| deleted_at   |

---

### V. Translation Table

page_translations

| Cột             |
| --------------- |
| id              |
| page_id         |
| language_id     |
| title           |
| slug            |
| summary         |
| content         |
| seo_title       |
| seo_description |
| created_at      |
| updated_at      |


---

### VI. Quan hệ

pages

1

↓

N

page_translations

Một Page

↓

nhiều ngôn ngữ.

---

### VII. language_id

Không lưu:

language_code

Luôn:

language_id

↓

languages

---

### VIII. Composite Unique

Bắt buộc

UNIQUE

(page_id,language_id)

Không được có:

Page 5

↓

JP

↓

2 dòng

---

### IX. Slug

Slug thuộc Translation.

Không thuộc Base Table.

Ví dụ

Tiếng Việt

/gioi-thieu

Tiếng Nhật

/about

↓

Slug khác nhau.

---

### X. SEO

SEO cũng thuộc Translation.

Ví dụ

seo_title

seo_description

seo_keywords

Không nằm:

pages

---

### XI. Content

Content

↓

Translation.

Không:

pages.content

---

### XII. Summary

Summary

↓

Translation.

---

### XIII. Meta

Meta Description

↓

Translation.

---

### XIV. Canonical

Canonical URL

↓

Translation.

---

### XV. Open Graph
og_title

og_description

↓

Translation.

---

### XVI. Không Translation

Không dịch:

status

created_at

updated_at

created_by

sort_order

---

### XVII. Có Translation

Có:

title

subtitle

summary

content

button_text

seo

---

### XVIII. Ví dụ News
news

↓

news_translations

---

news
-----

id

category_id

status

published_at

↓

news_translations
-----

title

slug

summary

content

---

### XIX. Ví dụ Services

services

↓

service_translations

---

### XX. Ví dụ Categories

categories

↓

category_translations

---

### XXI. Ví dụ Menu

Không nên:

menus

title_vi

title_ja

↓

menus

↓

menu_translations

---

### XXII. Ví dụ Widget

widgets

↓

widget_translations

---

### XXIII. Có cần Translation cho Theme?

Thông thường:

Không.

Theme chủ yếu là cấu hình.

---

### XXIV. Translation và Soft Delete

Thông thường:

Không Soft Delete riêng.

Nếu Base bị xóa

↓

Translation cũng xóa mềm hoặc xóa theo (tùy chính sách).

Khuyến nghị của dự án:

Translation đi theo vòng đời của Base.

---

### XXV. Translation và Audit

Thông thường

Có:

created_at

updated_at

Nếu cần theo dõi người sửa:

created_by

updated_by

---

### XXVI. Translation và Workflow

Workflow

↓

Base Table.

Không đặt trong Translation.

---

### XXVII. Translation và Permission

Permission

↓

Base.

Không phải Translation.

---

### XXVIII. Translation Naming

Chuẩn

page_translations

news_translations

service_translations

category_translations

Không:

page_language

page_locale

page_i18n

---

### XXIX. Translation Table Standard
id

page_id

language_id

title

slug

summary

content

seo_title

seo_description

created_at

updated_at

---

### XXX. Index

Index

page_id

↓

Index.

---

language_id

↓

Index.

---

Composite

(page_id,language_id)

↓

Unique Index.

---

Slug

↓

Unique theo ngôn ngữ:

UNIQUE(language_id, slug)

Điều này cho phép:

VI
/about

JA
/about

cùng tồn tại nếu kiến trúc URL của bạn có prefix ngôn ngữ:

/vi/about
/ja/about

Nếu hệ thống không dùng prefix ngôn ngữ và slug phải duy nhất toàn website, thì dùng:

UNIQUE(slug)

Chúng ta đã thống nhất ở Phase 02 rằng website sẽ dùng locale prefix, nên chuẩn của dự án là UNIQUE(language_id, slug).

---

### XXXI. Checklist

Sau bài này thống nhất:

- ✅ Mọi nội dung đa ngôn ngữ đều tách Translation Table.
- ✅ Base Table không chứa cột theo ngôn ngữ.
- ✅ Translation dùng language_id.
- ✅ UNIQUE(base_id, language_id).
- ✅ Slug thuộc Translation.
- ✅ SEO thuộc Translation.
- ✅ Workflow thuộc Base.
- ✅ Translation đặt tên theo chuẩn *_translations.

---

### XXXII. Điều chỉnh quan trọng cho dự án

Sau khi xem toàn bộ lộ trình của bạn (Theme Engine, Widget Engine, Menu Builder, SEO Manager, Localization...), mình đề xuất chuẩn Translation Table thống nhất cho toàn bộ CMS.

#### 1. Base Table

Chỉ chứa dữ liệu nghiệp vụ và quan hệ:

pages

id
status
published_at
thumbnail_media_id
created_by
updated_by
created_at
updated_at
deleted_at

---

#### 2. Translation Table

Chỉ chứa dữ liệu hiển thị:

page_translations

id
page_id
language_id

title
slug

summary
content

seo_title
seo_description
seo_keywords

created_at
updated_at

---

#### 3. Không lưu HTML nếu không cần

Nếu Editor của bạn lưu HTML thì:

content_html

có thể nằm trong Translation.

Nếu sau này dùng Editor dạng JSON (ví dụ TipTap, Editor.js, Lexical...), hãy lưu:

content_json JSONB

thay vì HTML.

Như vậy:

Frontend có thể render nhiều giao diện khác nhau.
Dễ chuyển đổi sang Mobile App hoặc API.
Dễ tích hợp AI, tìm kiếm và Page Builder.

Đây là hướng mà các CMS hiện đại (Strapi, Payload CMS, Sanity, Directus...) đang dần áp dụng. Vì dự án của bạn có Page Builder và Widget Engine, mình khuyến nghị ngay từ đầu thiết kế Translation Table theo hướng lưu dữ liệu có cấu trúc (JSONB) khi phù hợp, thay vì mặc định mọi nội dung đều là HTML. Điều này sẽ giúp hệ thống linh hoạt hơn rất nhiều trong các phase sau.

---