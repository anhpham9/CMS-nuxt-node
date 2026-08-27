## Bài 067 — SEO Domain

---

### I. Mục tiêu

SEO Domain quản lý

Meta
Canonical
Robots
Open Graph
Twitter Card
Structured Data
Sitemap
Redirect
hreflang

Không quản lý

News
Page
School
Widget
II. Trách nhiệm
Entity

↓

SEO Configuration

↓

Metadata

↓

Search Engine
III. Kiến trúc
seo_records
      │
      ├─────────────┐
      │             │
      ▼             ▼
seo_translations seo_hreflangs
      │
      ▼
seo_redirects
      │
      ▼
seo_sitemaps
IV. Các bảng
seo_records

seo_translations

seo_hreflangs

seo_redirects

seo_sitemaps

Có thể mở rộng

seo_schema_templates

seo_audit_logs

seo_crawl_logs

---

### V. seo_records

Đây là Aggregate Root.

| Column           |
| ---------------- |
| id               |
| entity_type      |
| entity_id        |
| canonical_url    |
| robots           |
| priority         |
| change_frequency |
| created_at       |
| updated_at       |

---

### VI. entity_type

Ví dụ

page

news

school

category
VII. entity_id

Ví dụ

page

↓

15
VIII. canonical_url

Ví dụ

https://example.com/vi/news/abc

Không lưu nhiều Canonical.

IX. robots

Ví dụ

index,follow

hoặc

noindex,nofollow
X. priority

Cho Sitemap

1.0

0.8

0.5

0.3
XI. change_frequency

Ví dụ

always

daily

weekly

monthly

yearly

---

### XII. seo_translations

SEO phải hỗ trợ đa ngôn ngữ.

| Column              |
| ------------------- |
| id                  |
| seo_record_id       |
| language_id         |
| meta_title          |
| meta_description    |
| og_title            |
| og_description      |
| twitter_title       |
| twitter_description |

Không tạo

meta_title_vi

meta_title_ja

---

### XIII. Không lưu keywords

Google đã không sử dụng:

meta keywords

Không cần bảng

seo_keywords

trừ khi phục vụ tìm kiếm nội bộ.

XIV. Open Graph

Lưu riêng.

Ví dụ

og_title

og_description

og_image_media_id

Ảnh tham chiếu

media_files
XV. Twitter Card

Ví dụ

twitter_title

twitter_description

twitter_card

---

### XVI. seo_hreflangs

Quan trọng với Website đa ngôn ngữ.

| Column        |
| ------------- |
| id            |
| seo_record_id |
| language_id   |
| url           |

Ví dụ

vi

↓

/vi/news/abc

---

ja

↓

/ja/news/abc

---

### XVII. seo_redirects

Quản lý Redirect.

| Column        |
| ------------- |
| id            |
| source_path   |
| target_path   |
| redirect_type |
| enabled       |

---

### XVIII. redirect_type

Ví dụ

301

302

307

308

---

### XIX. seo_sitemaps

Quản lý Sitemap.

| Column       |
| ------------ |
| id           |
| sitemap_type |
| generated_at |
| file_path    |

Ví dụ

news

↓

news.xml

---

### XX. Quan hệ với Page
pages

↓

seo_records
XXI. Quan hệ với News
news

↓

seo_records
XXII. Quan hệ với School
schools

↓

seo_records
XXIII. Quan hệ với Media

OG Image

↓

media_files
XXIV. Quan hệ với Localization
seo_translations

↓

language_id
XXV. Quan hệ với Search

Sau khi

meta_title

thay đổi

↓

Rebuild Search Index

---

### XXVI. API
GET /seo/{entity}/{id}

PUT /seo/{entity}/{id}

GET /seo/sitemap

POST /seo/sitemap/rebuild

GET /seo/redirects

---

### XXVII. CMS

SEO Manager

Meta
Open Graph
Twitter Card
Canonical
Redirect
Sitemap
hreflang

---

### XXVIII. Index

seo_records

INDEX(entity_type, entity_id)

---

seo_translations

UNIQUE(seo_record_id, language_id)

---

seo_redirects

UNIQUE(source_path)

---

### XXIX. Soft Delete

Không.

SEO là cấu hình.

Nếu không dùng

↓

Disable.

---

### XXX. Checklist

Sau bài này thống nhất

- ✅ SEO là Aggregate Root.
- ✅ Translation riêng.
- ✅ Canonical riêng.
- ✅ Robots riêng.
- ✅ Redirect riêng.
- ✅ Sitemap riêng.
- ✅ hreflang riêng.
- ✅ OG Image dùng Media Domain.

---

### XXXI. Điều chỉnh quan trọng

Đây là điểm rất nhiều CMS Enterprise làm chưa tốt.

**Không lưu SEO trong bảng Page**

Sai

pages

meta_title

meta_description

Sai tiếp

news

meta_title

Mỗi bảng một bộ SEO.

---

Đúng

pages

↓

seo_records
news

↓

seo_records
schools

↓

seo_records

Một mô hình dùng chung.

---

### XXXII. Structured Data (Schema.org)

Khuyến nghị bổ sung

seo_schema_templates

| Column        |
| ------------- |
| id            |
| schema_type   |
| template_json |

Ví dụ

Article

Organization

BreadcrumbList

FAQPage

NewsArticle

WebSite

LocalBusiness

Template sử dụng placeholder:

{
  "@type":"Article",
  "headline":"{{title}}",
  "datePublished":"{{published_at}}"
}

SEO Service sẽ render theo từng Entity.

---

### XXXIII. SEO Audit

Khuyến nghị thêm

seo_audit_logs

| Column      |
| ----------- |
| id          |
| entity_type |
| entity_id   |
| audit_type  |
| result      |
| created_at  |

Ví dụ

Missing Meta Description

↓

Warning

hoặc

Missing OG Image

↓

Error

CMS có thể hiển thị điểm SEO cho từng bài viết.

---

### XXXIV. Crawl Logs

Khuyến nghị

seo_crawl_logs

| Column      |
| ----------- |
| id          |
| crawler     |
| url         |
| crawled_at  |
| status_code |

Ví dụ

Googlebot

↓

200

Giúp kiểm tra tình trạng Index của website.

---

### XXXV. Sitemap Strategy

Không nên chỉ có:

sitemap.xml

Khuyến nghị:

sitemap-index.xml

↓

news.xml

↓

pages.xml

↓

schools.xml

↓

categories.xml

Điều này giúp:

Website lớn vẫn hoạt động tốt.
Chỉ rebuild Sitemap cần thiết.
Dễ mở rộng.

---

### XXXVI. Quan hệ với Localization

Đây là điểm quan trọng nhất.

Mỗi ngôn ngữ có:

Meta Title
Meta Description
Canonical
hreflang
Structured Data

riêng.

Ví dụ

Trang tiếng Việt

↓

/vi/news/du-hoc-nhat
Trang tiếng Nhật

↓

/ja/news/nihon-ryugaku

Hai URL khác nhau nhưng cùng tham chiếu đến một seo_record.

---

### XXXVII. Kiến trúc cuối cùng
seo_records
│
├── seo_translations
│
├── seo_hreflangs
│
├── seo_redirects
│
├── seo_sitemaps
│
├── seo_schema_templates
│
├── seo_audit_logs
│
└── seo_crawl_logs

---

### XXXVIII. Điều chỉnh cuối cùng (khuyến nghị)

Để đồng bộ với toàn bộ kiến trúc mà chúng ta đã xây dựng từ đầu, mình đề xuất không để seo_records tham chiếu trực tiếp bằng entity_type + entity_id nếu dự án hướng tới Enterprise lâu dài.

Thay vào đó có thể tạo:

seo_targets

| Column        | Ý nghĩa              |
| ------------- | -------------------- |
| id            | PK                   |
| seo_record_id | FK                   |
| target_type   | page/news/school/... |
| target_id     | ID của đối tượng     |

Cách này giống định hướng đã đề cập ở Workflow Domain và giúp SEO có thể áp dụng cho nhiều đối tượng hoặc nhiều URL trong tương lai.

Nếu muốn giữ hệ thống đơn giản trong giai đoạn đầu, bạn hoàn toàn có thể giữ entity_type + entity_id. Khi quy mô tăng lên, việc chuyển sang seo_targets sẽ dễ dàng hơn vì Aggregate Root (seo_records) không thay đổi.

---

### XXXIX. Kiến trúc hoàn chỉnh
seo_records
│
├── seo_targets (khuyến nghị khi mở rộng)
│
├── seo_translations
│
├── seo_hreflangs
│
├── seo_redirects
│
├── seo_sitemaps
│
├── seo_schema_templates
│
├── seo_audit_logs
│
└── seo_crawl_logs

Sau bài này, Phase 04 – Domain Modeling đã có đầy đủ các Domain cốt lõi của hệ thống:

- Admin
- RBAC
- Member
- Media
- Localization
- Page
- News
- Menu
- Widget
- Theme
- Form
- Contact
- Notification
- Workflow
- Search
- SEO

Đây là tập Domain nền tảng đủ để triển khai một hệ thống CMS đa ngôn ngữ, tối ưu SEO, hỗ trợ quy trình nghiệp vụ và có khả năng mở rộng theo kiến trúc Enterprise trong dài hạn.