## Bài 032 - Localization Best Practices

### I. Mục tiêu

Sau bài này toàn bộ dự án sẽ thống nhất:

Quy tắc thiết kế đa ngôn ngữ
Coding Convention
Database Convention
API Convention
SEO Convention
CMS Convention
Performance
Khả năng mở rộng
II. Nguyên tắc số 1

UI Translation và Content Translation là hai hệ thống hoàn toàn khác nhau.

UI

Login

Save

Delete

Cancel

↓

Nuxt i18n

Content

About

News

Service

Widget

↓

Database

↓

REST API

Không bao giờ trộn hai hệ thống này.

III. Không hardcode

Sai

<h1>会社紹介</h1>

Đúng

<h1>{{ page.title }}</h1>
IV. Không lưu nhiều ngôn ngữ trong một cột

Sai

{
    "ja":"会社紹介",
    "vi":"Giới thiệu"
}

Đúng

page_translations

Mỗi record

↓

Một ngôn ngữ.

V. Không tạo nhiều bảng theo ngôn ngữ

Sai

pages_ja

pages_vi

pages_en

Đúng

pages

page_translations
VI. Không duplicate dữ liệu

Sai

pages

↓

title_ja

title_vi

title_en

Đúng

Translation Table.

VII. Không hardcode Language ID

Sai

if(languageId===1)

Đúng

language.code

hoặc

Resolver.

VIII. Language luôn lấy từ Store

Frontend

↓

Không đọc trực tiếp Cookie.

↓

Dùng

Language Store
IX. Không query Translation trong Controller

Sai

Controller

↓

Repository

↓

Repository

↓

Repository

Đúng

Controller

↓

Service

↓

TranslationResolver

↓

Repository

---

### X. Không query nhiều lần

Sai

Page

↓

Translation

↓

SEO

↓

Slug

4 query.

Đúng

JOIN

↓

1 query.

XI. Không để Component biết Language

Sai

if(lang==="ja")

Đúng

<Card
    :title="..."
/>

Component chỉ render.

XII. Không đổi URL

Sai

/vi/about

↓

Redirect

↓

/ja/about

Đúng

URL giữ nguyên.

Fallback ở dữ liệu.

XIII. Không dùng Query cho Public SEO

Sai

/about?lang=ja

Đúng

/ja/about
XIV. Slug luôn theo Translation

Không dùng

/about

cho mọi Language.

XV. Không index Draft

Draft

↓

Noindex.

Published

↓

Index.

XVI. Không sinh hreflang sai

Chỉ sinh

Translation

↓

Published.

XVII. Không cache Draft

Cache

↓

Published.

Draft

↓

Không.

XVIII. Không cache theo Page ID

Sai

page_15

Đúng

page:15:ja
XIX. Không xóa toàn bộ Cache

Sai

FLUSHALL

Đúng

page:15:ja

Invalidate.

---

### XX. Không lưu Language trong Session

Language Preference

↓

Cookie

↓

Database

↓

Store.

Không Session.

XXI. Không để Cloudinary quản lý Translation

Cloudinary

↓

Asset.

Translation

↓

PostgreSQL.

XXII. Không lưu Business Data trong Media

Sai

ALT

Caption

SEO

↓

Cloudinary.

Đúng

↓

Database.

XXIII. Không hardcode Default Language

Sai

const defaultLanguage="ja"

Đúng

↓

System Settings.

XXIV. Không để API trả mọi Translation

Sai

{
    "ja":{},
    "vi":{},
    "en":{}
}

Đúng

{
    "title":"..."
}

Chỉ ngôn ngữ hiện tại.

XXV. Không tạo nhiều API

Sai

/news-ja

/news-vi

/news-en

Đúng

/news

?lang=ja
XXVI. Không tạo Repository theo Language

Sai

JapaneseRepository

VietnameseRepository

Đúng

PageRepository

↓

Language Parameter.

---

### XXVII. Không tạo Theme theo Language

Theme

↓

độc lập.

Language

↓

độc lập.

XXVIII. Không tạo Menu theo Language

Sai

menu_ja

menu_vi

Đúng

menus

↓

menu_translations
XXIX. Không dùng Language Code trong Business Logic

Sai

if(lang==="ja")

Đúng

Language Service.

XXX. Luôn thiết kế mở

Hôm nay

JA

VI

Mai

EN

KO

CN

TH

Không cần sửa Database.

---

### XXXI. Coding Standard

Backend

Controller

↓

Service

↓

Resolver

↓

Repository

Không bỏ qua tầng.

Frontend

Page

↓

Composable

↓

API

↓

Store

Không gọi API trong Component con.

XXXII. Testing

Kiểm thử tối thiểu cho mỗi module:

Chuyển đổi ngôn ngữ.
Translation đầy đủ.
Translation bị thiếu.
Fallback.
URL.
SEO.
Sitemap.
Search.
Cache.
Publish.
XXXIII. Performance

Mục tiêu:

Không quá 1–2 query để lấy một trang.
Không query Translation lặp lại.
Có cache theo module.
Có GIN Index cho Search.
Hỗ trợ Redis sau này.
XXXIV. Security

Localization không được phép:

đọc Draft.
đọc Soft Delete.
bypass Permission.
truy cập Translation chưa Publish.
XXXV. Roadmap mở rộng

Kiến trúc hiện tại đủ để mở rộng:

2 ngôn ngữ
10 ngôn ngữ
100 website
Multi Tenant
Headless CMS
Mobile App
GraphQL API

mà không cần thay đổi cấu trúc Database.

---

### XXXVI. Kiến trúc tổng thể Localization
                Browser
                    │
                    ▼
             Nuxt Frontend
                    │
         ┌──────────┴──────────┐
         │                     │
         ▼                     ▼
   Nuxt i18n              REST API
 (UI Translation)             │
                              ▼
                        Translation Service
                              │
                              ▼
                     Translation Resolver
                              │
                ┌─────────────┴─────────────┐
                ▼                           ▼
          Cache Provider              Repository
                │                           │
                └─────────────┬─────────────┘
                              ▼
                        PostgreSQL

---

### XXXVII. Checklist

Sau khi hoàn thành Phase 02 – Localization, toàn bộ hệ thống đã thống nhất:

**Database**
- ✅ languages
- ✅ *_translations
- ✅ Không tạo bảng theo từng ngôn ngữ.
- ✅ Không lưu JSON đa ngôn ngữ.

**Backend**
- ✅ TranslationResolver.
- ✅ LanguageResolver.
- ✅ Repository độc lập.
- ✅ Cache Provider.
- ✅ API trả một ngôn ngữ.

**Frontend**
- ✅ UI Translation dùng Nuxt i18n.
- ✅ Content lấy từ API.
- ✅ Pinia quản lý trạng thái ngôn ngữ.
- ✅ Component không biết ngôn ngữ.

****SEO
- ✅ Slug theo từng Translation.
- ✅ hreflang.
- ✅ Canonical.
- ✅ Sitemap đa ngôn ngữ.
- ✅ Robots.
- ✅ Open Graph.

**Performance**
- ✅ Cache theo Language.
- ✅ PostgreSQL Full Text Search.
- ✅ Chuẩn bị sẵn cho Redis.
- ✅ Chuẩn bị sẵn cho OpenSearch.

**CMS**
- ✅ Translation Workflow.
- ✅ Publish Workflow.
- ✅ SEO riêng cho từng Translation.
- ✅ Media hỗ trợ đa ngôn ngữ theo ngữ cảnh.

---

### Tổng kết Phase 02

Sau 12 bài (021–032), bạn đã hoàn thành kiến trúc đa ngôn ngữ (Localization Architecture) ở mức Enterprise.

Điểm mạnh của kiến trúc này là:

Tách biệt rõ UI Translation và Content Translation.
Không bị khóa vào 2–3 ngôn ngữ, có thể mở rộng lên nhiều ngôn ngữ mà không đổi cấu trúc.
Tương thích với SEO quốc tế (URL, hreflang, sitemap, canonical...).
Tương thích với kiến trúc Repository + Service + Resolver mà bạn đã xây dựng từ đầu.
Sẵn sàng cho Headless CMS, Mobile App và Multi-site trong tương lai.

Đây là nền tảng rất vững để chuyển sang Phase 03 – Database Design, nơi chúng ta sẽ bắt đầu thiết kế chi tiết từng bảng dữ liệu theo chuẩn BIGINT và các nguyên tắc đã thống nhất ở các phase trước.



```Bash
```