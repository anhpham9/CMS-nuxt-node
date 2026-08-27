## Bài 058 - News Domain

---

### I. Mục tiêu

News Domain quản lý:

Tin tức
Blog
Thông báo
Sự kiện
Danh mục
Tag
SEO
Workflow
Phiên bản
Thống kê lượt xem

Không quản lý:

Media
Localization
Workflow Engine
SEO Engine

Các Domain này chỉ được liên kết.

II. Trách nhiệm

News Domain

News

↓

Category

↓

Tag

↓

Publish

Không chịu trách nhiệm:

Media

SEO

Workflow

Translation
III. Kiến trúc
news
     │
     ├──────────────┐
     │              │
     ▼              ▼
news_translations   news_categories
     │              │
     ▼              ▼
languages     news_category_relations

     │
     ▼

news_tags
     │
     ▼

news_tag_relations

     │
     ▼

news_versions

     │
     ▼

news_statistics
IV. Các bảng

News Domain gồm:

news

news_translations

news_categories

news_category_relations

news_tags

news_tag_relations

news_versions

news_statistics

Liên kết với:

news_seo

workflow_instances

media_files

---

### V. news

Đây là Aggregate Root.

| Column             |
| ------------------ |
| id                 |
| news_type          |
| thumbnail_media_id |
| author_admin_id    |
| status             |
| published_at       |
| created_by         |
| updated_by         |
| created_at         |
| updated_at         |
| deleted_at         |

---

### VI. news_type

Khuyến nghị

news

blog

announcement

event

Không hard-code trong Backend.

VII. Status

Workflow điều khiển.

draft

review

approved

published

archived
VIII. Thumbnail

Không lưu:

thumbnail_url

Đúng:

thumbnail_media_id

↓

media_files.id
IX. Author

Không lưu:

author_name

Đúng:

author_admin_id

↓

admins

Nếu sau này hỗ trợ cộng tác viên ngoài hệ thống, có thể bổ sung news_authors như một Domain riêng.

---

### X. news_translations

Không lưu:

title_vi

title_ja

Đúng:

| Column      |
| ----------- |
| id          |
| news_id     |
| language_id |
| slug        |
| title       |
| summary     |
| content     |
| created_at  |
| updated_at  |

---

### XI. Slug

Slug theo từng ngôn ngữ.

Ví dụ

| Language | Slug         |
| -------- | ------------ |
| ja       | visa-news    |
| vi       | tin-tuc-visa |

Unique:

(language_id, slug)

---

### XII. Nội dung

content

Lưu HTML hoặc JSON (tùy Editor).

Không lưu Markdown nếu CMS sử dụng WYSIWYG.

---

### XIII. news_categories

Không dùng Category chung cho toàn hệ thống.

Bảng riêng.

| Column     |
| ---------- |
| id         |
| parent_id  |
| code       |
| sort_order |
| created_at |
| updated_at |

Tên Category sẽ nằm ở bảng translation.

---

### XIV. news_category_translations

| Column           |
| ---------------- |
| id               |
| news_category_id |
| language_id      |
| name             |
| slug             |
| description      |

---

### XV. Category Tree

Self FK.

news_categories

↓

parent_id

Ví dụ

Tin tức

├── Du học

├── Visa

├── Học bổng

└── Nhật Bản

---

### XVI. news_category_relations

Một News có thể thuộc nhiều Category.

| Column           |
| ---------------- |
| id               |
| news_id          |
| news_category_id |

Unique:

(news_id, news_category_id)

---

### XVII. news_tags

| Column     |
| ---------- |
| id         |
| code       |
| created_at |
| updated_at |

Tên hiển thị:

↓

news_tag_translations

---

### XVIII. news_tag_translations

| Column      |
| ----------- |
| id          |
| news_tag_id |
| language_id |
| name        |

---

### XIX. news_tag_relations

| Column      |
| ----------- |
| id          |
| news_id     |
| news_tag_id |

---

### XX. news_versions

| Column        |
| ------------- |
| id            |
| news_id       |
| version_no    |
| snapshot_json |
| created_by    |
| created_at    |

---

### XXI. news_statistics

Đây là bảng thống kê.

| Column         |
| -------------- |
| news_id        |
| total_views    |
| unique_views   |
| last_viewed_at |
| updated_at     |

Không cập nhật trực tiếp bảng news.

---

### XXII. View History

Nếu cần thống kê chi tiết.

news_view_logs

| Column     |
| ---------- |
| id         |
| news_id    |
| ip_address |
| viewed_at  |

Có thể partition theo tháng nếu lượng truy cập lớn.

---

### XXIII. Quan hệ với Localization
news

↓

news_translations

↓

languages
XXIV. Quan hệ với Media
thumbnail_media_id

↓

media_files

Ảnh trong nội dung sẽ tham chiếu media_files thông qua Editor.

XXV. Quan hệ với SEO
news

↓

news_seo

↓

news_seo_translations

Không lưu Meta Title trong news_translations.

XXVI. Quan hệ với Workflow
news

↓

workflow_instances
XXVII. Quan hệ với Admin
author_admin_id

↓

admins
XXVIII. API
GET /news

GET /news/{id}

POST /news

PUT /news/{id}

DELETE /news/{id}

POST /news/{id}/publish

POST /news/{id}/restore
XXIX. CMS

News Manager gồm:

Danh sách
Category
Tag
Translation
SEO
Workflow
Preview
Version History
XXX. Index

news

status
news_type
published_at
author_admin_id

news_translations

Unique:

(news_id, language_id)

Unique:

(language_id, slug)

news_category_relations

Index:

news_id

news_category_id

news_tag_relations

Index:

news_id

news_tag_id

---

### XXXI. Soft Delete

Có.

Chỉ:

news

Không Soft Delete:

- news_statistics
- news_versions
- news_tag_relations
- news_category_relations

---

### XXXII. Checklist

Sau bài này thống nhất:

- ✅ News là Aggregate Root.
- ✅ Translation tách bảng.
- ✅ Slug theo ngôn ngữ.
- ✅ Category là cây (Tree).
- ✅ Tag là Many-to-Many.
- ✅ Thumbnail dùng media_files.
- ✅ SEO tách Domain.
- ✅ Workflow tách Domain.
- ✅ Có Versioning.
- ✅ Thống kê tách bảng.

---

### XXXIII. Điều chỉnh quan trọng cho dự án

Với website tư vấn du học Nhật, mình đề xuất bổ sung Featured News và Pinned News ngay từ đầu.

Không tạo bảng riêng.

Thêm vào news:

| Column        | Ý nghĩa                |
| ------------- | ---------------------- |
| is_featured   | Tin nổi bật            |
| is_pinned     | Ghim lên đầu danh sách |
| featured_from | Bắt đầu nổi bật        |
| featured_to   | Kết thúc nổi bật       |

Nhờ vậy có thể dễ dàng xây dựng:

- Tin nổi bật trên Trang chủ.
- Slider tin tức.
- Banner chiến dịch theo thời gian.

---

### XXXIV. Chuẩn hóa Category và Tag

Không nên dùng chung Category hoặc Tag cho nhiều Domain.

Ví dụ:

categories

dùng cho:

News
Pages
Schools
FAQ

Điều này làm nghiệp vụ trở nên phức tạp.

Khuyến nghị:

news_categories
page_categories      (nếu sau này cần)
school_categories
faq_categories

Tương tự với Tag.

Mỗi Domain sở hữu Category và Tag của riêng mình.

---

### XXXV. Kiến trúc cuối cùng của News Domain

news
│
├── news_translations
│
├── news_categories
│       │
│       ├── news_category_translations
│       └── news_category_relations
│
├── news_tags
│       │
│       ├── news_tag_translations
│       └── news_tag_relations
│
├── news_versions
│
├── news_statistics
│
├── news_seo
│       │
│       └── news_seo_translations
│
├── workflow_instances
│
└── thumbnail_media_id
         │
         ▼
    media_files


Kiến trúc này phù hợp với CMS Enterprise và đáp ứng tốt các yêu cầu của website du học:

- Tin tức đa ngôn ngữ.
- SEO theo từng ngôn ngữ.
- Workflow phê duyệt.
- Version History.
- Category dạng cây.
- Tag nhiều-nhiều.
- Media dùng chung.
- Thống kê lượt xem tách biệt.
- Dễ mở rộng thêm Blog, Sự kiện hoặc Thông báo mà không cần thay đổi cấu trúc cốt lõi.

---