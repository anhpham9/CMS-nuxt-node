## Bài 028 - SEO Localization

### I. Mục tiêu

Sau bài này sẽ thống nhất:

URL đa ngôn ngữ
Canonical
hreflang
Sitemap
Robots
Open Graph
Structured Data
Slug
Translation SEO
Index Strategy
II. Mỗi ngôn ngữ là một URL riêng

Ví dụ

/ja/about

/vi/gioi-thieu

/en/about

Không dùng

/about?lang=ja

cho SEO.

Query chỉ dùng cho API.

III. URL phải dịch

Sai

/ja/about

/vi/about

Đúng

/ja/kaisha-shokai

/vi/gioi-thieu

/en/about

Mỗi Translation có slug riêng.

IV. Database

Page

pages

↓

Translation

page_translations

↓

Có

slug

Ví dụ

| language | slug          |
| -------- | ------------- |
| ja       | kaisha-shokai |
| vi       | gioi-thieu    |
| en       | about         |

---

### V. Không dùng ID trong URL

Sai

/page/15

Đúng

/gioi-thieu
VI. SEO Fields cũng phải dịch

Ví dụ

seo_title

seo_description

seo_keywords

seo_image

canonical

Không lưu ở bảng page.

↓

Lưu ở Translation.

VII. Translation SEO

Ví dụ

Japanese

会社紹介

SEO Title

↓

Japanese.

Vietnamese

↓

SEO Title

↓

Vietnamese.

Không dùng chung.

VIII. Canonical

Ví dụ

https://abc.com/ja/kaisha-shokai

Canonical

↓

chính nó.

Vietnamese

↓

Canonical

↓

https://abc.com/vi/gioi-thieu

Không canonical sang ngôn ngữ khác.

IX. hreflang

Ví dụ

Trang

About

↓

Head

<link rel="alternate" hreflang="ja" href="https://abc.com/ja/kaisha-shokai">

<link rel="alternate" hreflang="vi" href="https://abc.com/vi/gioi-thieu">

<link rel="alternate" hreflang="en" href="https://abc.com/en/about">
X. x-default

Luôn có

<link rel="alternate"
      hreflang="x-default"
      href="https://abc.com/ja/kaisha-shokai">

hoặc trang mặc định của website.

XI. Không sinh hreflang nếu chưa Publish

Ví dụ

English

↓

Draft.

↓

Không sinh

hreflang=en
XII. Sitemap

Không dùng

1 sitemap.

Nên dùng

/sitemap.xml

↓

index

↓

sitemap-ja.xml

sitemap-vi.xml

sitemap-en.xml
XIII. Sitemap chỉ chứa Published

Ví dụ

News

English

↓

Draft.

↓

Không xuất hiện.

XIV. Sitemap Image

Nếu có ảnh

↓

Sinh

Image Sitemap.

XV. News Sitemap

Nếu website nhiều tin tức

↓

Sinh

news-sitemap.xml

---

### XVI. Robots

Không chặn

/ja/

/vi/

/en/

Chỉ chặn

/admin

/member

/api
XVII. Open Graph

OG cũng phải dịch.

Ví dụ

Japanese

↓

og:title

og:description

Japanese.

Vietnamese

↓

Vietnamese.

XVIII. Twitter Card

Giống Open Graph.

XIX. Structured Data

Ví dụ

Organization

↓

Tên

↓

theo Translation.

Article

↓

headline

↓

Translation.

Breadcrumb

↓

Translation.

XX. Language Meta

Head

<html lang="ja">

Không

lang="en"

nếu đang là Japanese.

XXI. Locale

OpenGraph

ja_JP

vi_VN

en_US

Không dùng

ja

vi

en
XXII. Slug Rule

Slug

không được trùng

trong cùng Language.

Ví dụ

Japanese

about

↓

OK.

English

about

↓

OK.

Japanese

about

lần nữa

↓

Không.

---

### XXIII. Redirect

Nếu đổi slug

↓

Database

page_slug_histories

để lưu slug cũ.

XXIV. SEO Preview

CMS

↓

Preview

Google

SEO Title

SEO Description

URL
XXV. Social Preview

CMS

↓

Preview

Facebook.

XXVI. Duplicate Content

Không bao giờ để

/ja/about

/en/about

cùng nội dung

và cùng Canonical.

XXVII. Index Strategy

Published

↓

Index.

Draft

↓

Noindex.

Archived

↓

404 hoặc 410.

XXVIII. API

Public API

trả

{
    "seo":{

        "title":"...",

        "description":"...",

        "canonical":"...",

        "robots":"index,follow",

        "og":{

        }

    }
}

Frontend

↓

useSeoMeta().

XXIX. Nuxt

Tạo composable

useSeo()

↓

Đọc

SEO object

↓

Tự động gọi

useSeoMeta()

useHead()

Toàn bộ project dùng chung.

XXX. CMS

Mỗi Translation có tab

Content

SEO

Publish

SEO tách riêng khỏi nội dung.

---

### XXXI. Database

Mỗi bảng Translation nên có:

seo_title

seo_description

seo_keywords

seo_image_id

canonical_url

robots

structured_data

social_title

social_description

social_image_id

Không đặt ở bảng gốc (pages, news, services).

XXXII. Kiến trúc SEO
Browser
      │
      ▼
Nuxt Page
      │
      ▼
Public API
      │
      ▼
Translation
      │
      ├── Content
      ├── SEO
      ├── Slug
      └── Metadata
      │
      ▼
useSeo()
      │
      ▼
Head

---

### XXXIII. Checklist

Sau bài này toàn bộ dự án thống nhất:

- ✅ URL Public sử dụng slug theo từng ngôn ngữ.
- ✅ API và Website tách biệt (?lang= chỉ dùng cho API).
- ✅ Mỗi Translation có bộ SEO riêng.
- ✅ Canonical luôn trỏ tới URL của chính ngôn ngữ đó.
- ✅ hreflang chỉ sinh cho các Translation đã Published.
- ✅ Có x-default.
- ✅ Sitemap tách theo ngôn ngữ.
- ✅ Robots chỉ chặn /admin, /member, /api.
- ✅ Open Graph, Twitter Card và Structured Data đều hỗ trợ đa ngôn ngữ.
- ✅ Mỗi Translation có tab SEO riêng trong CMS.

---

### Điều chỉnh để phù hợp với kiến trúc của bạn

Có một điểm mình khuyến nghị bổ sung để đồng bộ với các bài trước.

Thay vì để các cột SEO (seo_title, seo_description, canonical_url...) trực tiếp trong mọi bảng *_translations, nên chuẩn hóa bằng một nhóm cột dùng chung cho tất cả các bảng dịch (page_translations, news_translations, service_translations...). Điều này giúp mọi module trong CMS có giao diện SEO giống hệt nhau và giảm khác biệt giữa các loại nội dung.

Với kiến trúc CMS mà bạn đang hướng tới, mình không khuyến nghị tạo một bảng seo_metadata dùng chung vì sẽ làm truy vấn và migration phức tạp hơn. Giữ bộ cột SEO trực tiếp trong từng bảng *_translations sẽ đơn giản, hiệu năng tốt và dễ bảo trì hơn trong PostgreSQL. Đây cũng là hướng phù hợp với kiến trúc BIGINT + Repository mà chúng ta đang xây dựng.

---