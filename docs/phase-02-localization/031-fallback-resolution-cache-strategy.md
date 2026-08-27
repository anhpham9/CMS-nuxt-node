## Bài 031 - Fallback Resolution & Cache Strategy

### I. Mục tiêu

Sau bài này thống nhất:

Translation Resolution
Fallback
Cache
Cache Key
Cache Invalidation
API
Service
Repository
II. Translation Resolution là gì?

Ví dụ

Website

Japanese

Vietnamese

English

User mở

/vi/about

Backend phải tìm

About

↓

Vietnamese Translation

Đó gọi là

Translation Resolution
III. Không query ngẫu nhiên

Sai

Controller

↓

Query Translation

↓

Nếu không có

↓

Query lại

↓

Query tiếp

Đúng

Controller

↓

Translation Resolver

↓

Return
IV. Translation Resolver

Sau này Backend sẽ có

TranslationResolver

Nhiệm vụ

nhận language
tìm translation
fallback
cache
V. Flow
Request

↓

Resolver

↓

Cache

↓

Repository

↓

Translation

Không để Controller xử lý.

VI. Fallback

Ví dụ

Request

EN

↓

Không có

↓

Resolver

↓

Default Language

↓

JA

↓

Return.

VII. Default Language

Không hardcode

ja

↓

Đọc từ

system_settings

Ví dụ

default_language
VIII. Không fallback nhiều tầng

Sai

EN

↓

VI

↓

KO

↓

JA

Đúng

Requested

↓

Default

↓

End
IX. Không đổi URL

Request

/vi/about

↓

Fallback

↓

Japanese

↓

URL vẫn

/vi/about

---

### X. API Response
{
    "success": true,

    "data": {

    },

    "meta": {

        "requestedLanguage":"vi",

        "servedLanguage":"ja",

        "fallback":true
    }
}
XI. Repository

Repository chỉ làm

findTranslation()

findDefaultTranslation()

Không quyết định fallback.

XII. Service
TranslationService

↓

TranslationResolver

↓

Repository

Service

không viết SQL.

XIII. Resolver

Pseudo

Request

↓

Translation

↓

Found?

↓

YES

↓

Return

↓

NO

↓

Default

↓

Found?

↓

YES

↓

Fallback

↓

NO

↓

404
XIV. Cache

Resolver

↓

Cache trước.

Không query DB ngay.

XV. Cache Key

Sai

page_15

Đúng

page_15_ja

page_15_vi

page_15_en
XVI. Không cache chung

Sai

about

Đúng

about_ja

about_vi
XVII. Cache theo Module

Ví dụ

page

news

service

school

↓

Cache riêng.

XVIII. Cache Object

Ví dụ

page

translation

seo

slug

↓

Cache cùng.

Không cache rời.

XIX. Cache ở đâu?

Giai đoạn đầu

↓

Memory Cache

Sau này

↓

Redis.

Kiến trúc không đổi.

---

### XX. TTL

Public

↓

30 phút

Settings

↓

5 phút

Menu

↓

60 phút

Theme

↓

60 phút

Có thể thay đổi qua cấu hình.

XXI. Không cache Draft

Chỉ cache

Published

Draft

↓

Không.

XXII. Invalidate

Ví dụ

Editor

↓

Publish

↓

Xóa

page_15_ja

Không xóa

toàn bộ cache.

XXIII. Update Translation

Editor

↓

Update

↓

Invalidate

page_15_ja

↓

Không xóa

English.

XXIV. Publish

Draft

↓

Published

↓

Invalidate

mọi cache

của Page.

XXV. Menu

Menu

↓

Update

↓

Invalidate

menu_ja

Không ảnh hưởng

News.

XXVI. Theme

Theme

↓

Update

↓

Invalidate

theme_default
XXVII. Settings

Ví dụ

default_language

↓

Thay đổi

↓

Clear

Localization Cache.

XXVIII. Resolver Flow
Request
      │
      ▼
Translation Resolver
      │
      ▼
Cache?
      │
 ┌────┴─────┐
 │          │
YES        NO
 │          │
 ▼          ▼
Return   Repository
              │
              ▼
      Requested Translation
              │
       ┌──────┴──────┐
       │             │
      Có           Không
       │             │
       ▼             ▼
    Cache        Default Language
                      │
                ┌─────┴─────┐
                │           │
               Có         Không
                │           │
                ▼           ▼
             Cache        404

---

### XXIX. Interface
ITranslationResolver

Ví dụ

resolve()

invalidate()

warm()

clear()

Sau này

Redis

↓

không đổi code.

XXX. Warm Cache

Deploy

↓

Có thể chạy

warm cache

↓

Load

Menu

Theme

Settings

Homepage.

Không cần đợi User đầu tiên.

XXXI. Cache Layer
Controller
      │
      ▼
Translation Service
      │
      ▼
Translation Resolver
      │
      ▼
Cache Provider
      │
      ▼
Repository
      │
      ▼
PostgreSQL
XXXII. Cache Provider

Không gọi trực tiếp

Redis.

Tạo interface:

ICacheProvider

Có thể có:

MemoryCacheProvider

RedisCacheProvider

TranslationResolver không biết đang dùng loại nào.

XXXIII. Cache Naming Convention

Đề xuất chuẩn:

page:{id}:{lang}

news:{id}:{lang}

service:{id}:{lang}

school:{id}:{lang}

menu:{menuCode}:{lang}

theme:{themeCode}

settings:{group}

Ví dụ

page:15:ja

news:88:vi

menu:main:ja

Không dùng key khó đọc như

p15j

---

### XXXIV. Cache Version

Để tránh phải xóa toàn bộ cache khi đổi cấu trúc dữ liệu:

v1:page:15:ja

Sau này nếu thay đổi format cache:

v2:page:15:ja

Có thể chuyển phiên bản mà không cần flush toàn bộ Redis.

---

### XXXV. Checklist

Sau bài này toàn bộ hệ thống thống nhất:

- ✅ Translation Resolution được tách thành một lớp riêng (TranslationResolver).
- ✅ Chỉ fallback một lần từ ngôn ngữ yêu cầu sang ngôn ngữ mặc định.
- ✅ Ngôn ngữ mặc định lấy từ system_settings, không hardcode.
- ✅ Cache theo module + ID + language.
- ✅ Chỉ cache dữ liệu Published.
- ✅ Cache được invalidate theo từng bản ghi, không xóa toàn bộ.
- ✅ Có ICacheProvider để thay Memory Cache bằng Redis sau này.
- ✅ Có TranslationResolver độc lập với Controller và Repository.
- ✅ Hỗ trợ Warm Cache khi deploy.
- ✅ Chuẩn hóa quy tắc đặt tên Cache Key.

---

### Điều chỉnh để phù hợp với kiến trúc của bạn

Với kiến trúc mà chúng ta đã xây dựng từ đầu:

Routes
    ↓
Controllers
    ↓
Services
    ↓
Repositories
    ↓
PostgreSQL

mình đề xuất bổ sung thêm một tầng Infrastructure để chứa các thành phần kỹ thuật như Cache, Storage, Mail, Queue...

Kiến trúc sẽ trở thành:

Routes
    ↓
Controllers
    ↓
Services
    ↓
TranslationResolver
    ↓
Repositories
    ↓
Infrastructure
    ├── CacheProvider
    ├── CloudinaryProvider
    ├── MailProvider
    └── QueueProvider
    ↓
PostgreSQL / Redis / Cloudinary

Điều này giúp toàn bộ các phần kỹ thuật (Redis, Cloudinary, SMTP...) không bị rải rác trong Service và rất dễ thay thế hoặc mở rộng sau này. Đây cũng là kiến trúc mình khuyến nghị áp dụng xuyên suốt các giai đoạn tiếp theo của dự án.

---