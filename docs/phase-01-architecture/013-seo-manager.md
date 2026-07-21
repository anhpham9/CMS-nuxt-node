## Bài 013 - SEO Manager & Dynamic Metadata

**Mục tiêu**

Sau bài này, website sẽ có khả năng:

- Admin sửa SEO cho từng trang
- Tự sinh Title
- Meta Description
- Canonical
- OpenGraph
- Twitter Card
- Robots
- JSON-LD
- Sitemap
- Robots.txt
- Breadcrumb Schema
- Organization Schema
- Website Schema
- Dynamic SEO cho News
- Dynamic SEO cho Services
- Dynamic SEO cho Categories

Toàn bộ không cần sửa code.

Đây là cách Wordpress, Shopify, Magento, Strapi, Directus, Ghost... đều làm.

---

### Kiến trúc tổng thể

```Bash
CMS Admin

↓

SEO Module

↓

PostgreSQL

↓

SEO API

↓

Nuxt SSR

↓

Head()

↓

Google Bot
```

Đúng

```Bash
CMS

↓

SEO API

↓

Nuxt render
```

---

### Kiến trúc Database

Không lưu SEO chung với Page.

Tách module riêng.

```Bash
seo_metadata
```

| field               | type      |
| ------------------- | --------- |
| id                  | BIGINT    |
| entity_type         | varchar   |
| entity_id           | BIGINT    |
| title               | varchar   |
| description         | text      |
| keywords            | text      |
| canonical_url       | varchar   |
| robots              | varchar   |
| og_title            | varchar   |
| og_description      | text      |
| og_image            | varchar   |
| twitter_title       | varchar   |
| twitter_description | text      |
| twitter_image       | varchar   |
| schema_type         | varchar   |
| created_at          | timestamp |

---

**entity_type**

Ví dụ

```Bash
PAGE
NEWS
SERVICE
CATEGORY
HOME
ABOUT
CONTACT
```

---

**entity_id**

Ví dụ

```Bash
NEWS

id=25
```

SEO sẽ biết

```Bash
news id 25
```

---

**Một bài News**

Tin:

```Bash
Du học Nhật 2027
```

SEO

```Bash
Title

Du học Nhật 2027 | ABC Education
```

Description

```Bash
Thông tin tuyển sinh...
```

Không cần thêm cột SEO trong bảng news.

---

**Home Page SEO**

```Bash
entity_type

HOME
```

```Bash
entity_id

NULL
```

---

**Global SEO**

Thêm bảng

```Bash
seo_settings
```

Ví dụ

| key             | value |
| --------------- | ----- |
| site_name       | ABC   |
| title_separator | |     |
| default_image   | ...   |
| robots          | index |
| twitter_site    | ...   |
| facebook_app    | ...   |

---

**Dynamic Title**

Admin cấu hình

```Bash
{{title}}

|

{{site_name}}
```

Ví dụ

```Bash
Tin tức

↓

Du học Nhật

↓

Du học Nhật | ABC Education
```

Template Engine

```Bash
{{title}}
{{category}}
{{site_name}}
{{year}}
{{city}}
```

---

**Meta Description**

Có thể

```Bash
Nhập tay
```

hoặc

```Bash
Auto Generate
```

Ví dụ

```Bash
substr(content)
```

150 ký tự.

---

**Keywords**

Không còn quá quan trọng.

Nhưng vẫn lưu.

```Bash
du học

nhật

visa
```

---

**Canonical**

Ví dụ

```Bash
/news/du-hoc

?page=2
```

Canonical

```Bash
/news/du-hoc
```

---

**Robots**

Ví dụ

```Bash
index,follow

noindex,nofollow

index,nofollow
```

---

**OpenGraph**

Facebook

```Bash
og:title
og:image
og:url
og:type
article
```

---

**Twitter Card**

```Bash
summary_large_image
twitter:title
twitter:image
```

---

**Schema.org**

Không hard-code.

Admin chọn.

Ví dụ

```Bash
Article
FAQ
Organization
Website
LocalBusiness
```

---

Nuxt render JSON-LD.

Ví dụ

```Bash
{
 "@context":"https://schema.org",
 "@type":"Article"
}
```

---

**Sitemap**

Không lưu.

Sinh động.
```Bash
GET

/sitemap.xml
```

↓

Lấy

```Bash
Pages

News

Services

Categories
```

↓

XML.

---

**robots.txt**

```Bash
User-agent: *

Allow: /

Sitemap:

https://abc.com/sitemap.xml
```

CMS có thể sửa.

---

**Breadcrumb Schema**

Ví dụ

```Bash
Trang chủ

↓

Tin tức

↓

Du học Nhật
```

Nuxt render

```Bash
BreadcrumbList
```

---

**Organization Schema**

```Bash
Tên công ty

Logo

Điện thoại

Email

Địa chỉ

Facebook

Youtube
```

↓

JSON-LD.

---

**Website Schema**

```Bash
SearchAction
```

Google Search Box.

---

**LocalBusiness**

Cho doanh nghiệp.

```Bash
Opening Hours

Address

Latitude

Longitude
```

---

**FAQ Schema**

Nếu Page

```Bash
FAQ
```

↓

Sinh JSON-LD.

---

**News Schema**

Nếu

```Bash
entity

NEWS
```

↓

Sinh

```Bash
Article
```

---

**Image SEO**

Media Manager sẽ có

```Bash
Alt

Caption

Description

Copyright
```

Không chỉ URL.

---

**Redirect Manager**

Một module SEO rất quan trọng.

redirects

| from   | to          |
| ------ | ----------- |
| /about | /gioi-thieu |

↓
301

---

**Broken Link Checker**

CMS kiểm tra

```
404
```

↓

Hiển thị.

---

**Slug Manager**

Nếu đổi

```
du-hoc-nhat

```
↓

```
du-hoc-nhat-ban
```

↓

tự sinh

301 Redirect.

---

**Preview SEO**

CMS

```Bash
Google Preview

-------------------

ABC Education

www.abc.com

Lorem ipsum...

```

Facebook Preview

```Bash
Ảnh

Title

Description
```

---

**SEO Score**

Ví dụ

```Bash
Title

✓

Description

✓

Canonical

✓

Schema

✓

Image Alt

×

Keyword Density

90%
```

---

### API

Public

```Bash
GET

/api/public/seo/home
```

```Bash
GET

/api/public/seo/news/25
```

Admin

```Bash
GET

/api/admin/seo
```

```Bash
PUT

/api/admin/seo
```

---

### Nuxt

Composable

useSeo()

Ví dụ

```TypeScript
const { seo } = await useSeo('NEWS', news.id)

useHead({
  title: seo.title,
  meta: [
    {
      name: 'description',
      content: seo.description
    },
    {
      property: 'og:title',
      content: seo.og_title
    },
    {
      property: 'og:image',
      content: seo.og_image
    }
  ],
  link: [
    {
      rel: 'canonical',
      href: seo.canonical_url
    }
  ]
})
```

---

### Backend Module

```Bash
backend/modules/seo/

├── controllers/
├── services/
├── repositories/
├── validators/
├── schema/
├── generators/
├── cache/
├── routes/
└── seo.module.ts

```

---

### Frontend

```Bash
composables/

useSeo.ts
```


```Bash
components/seo/

SeoPreview.vue

MetaEditor.vue

SchemaEditor.vue

RobotsEditor.vue

CanonicalEditor.vue

SeoScore.vue

```

---

### Admin CMS


```Bash
SEO

├── Global Settings
├── Meta Templates
├── Redirect Manager
├── Robots.txt
├── Sitemap
├── Schema
├── OpenGraph
├── Twitter
├── Broken Links
└── SEO Analyzer
```

---

### Quan trọng: tách "SEO dữ liệu" và "SEO sinh tự động"

Mình khuyến nghị thiết kế thành 2 lớp thay vì chỉ một bảng seo_metadata:

```Bash
seo_settings
```

Cấu hình toàn hệ thống:

Site Name
Title Separator
Default OG Image
Default Robots
Default Schema
Twitter Account
Facebook App ID

↓

```Bash
seo_templates
```

Template cho từng loại nội dung:

```Bash
NEWS → {{title}} | {{site_name}}
SERVICE → {{title}} - {{site_name}}
PAGE → {{title}}
```

↓

```Bash
seo_metadata
```

Chỉ lưu các giá trị ghi đè (override) nếu admin muốn chỉnh riêng cho một bản ghi.

Khi render SEO:

- Lấy template theo entity_type.
- Sinh title/description mặc định.
- Nếu có dữ liệu trong seo_metadata thì ghi đè lên.
- Nếu thiếu ảnh OG thì dùng ảnh mặc định trong seo_settings.

Thiết kế này giúp hệ thống rất linh hoạt: khi đổi tên thương hiệu hoặc quy tắc đặt tiêu đề, hàng nghìn trang sẽ tự cập nhật mà không cần sửa từng bản ghi.

---