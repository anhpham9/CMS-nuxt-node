## Bài 026 - Localization API Design

### I. Mục tiêu

Sau bài này chúng ta sẽ thống nhất:

REST API truyền language như thế nào
API trả dữ liệu ra sao
API của Public
API của Member
API của Admin
Translation API
SEO API
II. Có bao nhiêu loại API?

Dự án của bạn có

Public API

Member API

Admin API

Mỗi loại xử lý language khác nhau.

III. Public API

Ví dụ

GET /api/public/pages/about

Website đang ở

Japanese

↓

API phải trả

Japanese Translation

Website đổi sang

Vietnamese

↓

API phải trả

Vietnamese Translation.

IV. Có bao nhiêu cách truyền Language?

Có nhiều cách.

Cách 1

Query

GET

/api/public/pages/about?lang=ja
Cách 2

Header

Accept-Language

ja
Cách 3

Cookie

language=ja
Cách 4

JWT

Member

↓

language=ja

Cách 5

URL

/api/ja/pages

Không dùng.

V. Chuẩn của dự án

Chúng ta thống nhất:

Public

Dùng

Query Parameter

Ví dụ

GET

/api/public/pages/about?lang=ja
Member

Ưu tiên

User Preference

Nếu không có

↓

lang query.

Admin

Không cần.

Admin CMS sẽ lấy toàn bộ Translation.

VI. Vì sao chọn Query?

Ví dụ

GET

/api/public/news

?lang=ja

Ưu điểm

✔ Debug dễ

✔ Postman dễ

✔ Browser dễ

✔ Cache dễ

✔ CDN hỗ trợ

---

### VII. Không hardcode Language

Sai

SELECT *

FROM page_translations

WHERE language='ja'

Đúng

Language

↓

Middleware

↓

lang

↓

Database
VIII. API Response

Sai

{
    "title_ja":"会社紹介",
    "title_vi":"Giới thiệu"
}

Đúng

{
    "id":1,
    "title":"会社紹介",
    "content":"..."
}

API chỉ trả

một Language.

IX. Public API

Ví dụ

GET

/api/public/pages/about

?lang=ja

↓

Response

{
    "id":15,
    "title":"会社紹介",
    "slug":"kaisha-shokai",
    "content":"..."
}
X. Danh sách

Ví dụ

GET

/api/public/news

?lang=vi

↓

Response

[
    {
        "id":1,
        "title":"Du học Nhật"
    },
    {
        "id":2,
        "title":"Visa"
    }
]

Không trả

JA

EN.

---

### XI. Detail API

Ví dụ

GET

/api/public/news/study-japan

?lang=ja

↓

{
    "id":10,
    "title":"日本留学",
    "slug":"study-japan"
}
XII. Admin API

Admin cần khác.

Ví dụ

GET

/api/admin/pages/15

↓

{
    "page":{

    },

    "translations":[

    ]
}

Admin phải thấy

tất cả.

XIII. Translation API

Ví dụ

GET

/api/admin/pages/15/translations

↓

[
    {
        "language":"ja",
        "status":"Published"
    },
    {
        "language":"vi",
        "status":"Draft"
    }
]
XIV. Update Translation

Ví dụ

PUT

/api/admin/page-translations/55

↓

{
    "title":"..."
}

Không update

Page.

Chỉ update

Translation.

XV. Create Translation

Ví dụ

POST

/api/admin/page-translations

↓

{
    "pageId":15,
    "language":"en"
}

↓

Draft.

XVI. Delete Translation

Không xóa thật.

↓

Archive.

API

DELETE

/api/admin/page-translations/55

↓

Archive.

XVII. Bulk Translation
POST

/api/admin/translations/bulk-create

↓

{
    "language":"en",

    "pageIds":[
        15,
        20,
        30
    ]
}

↓

Tạo

3 Draft.

---

### XVIII. Machine Translation
POST

/api/admin/translations/ai

↓

{
    "pageId":15,

    "target":"en"
}

↓

AI

↓

Draft.

XIX. Publish Translation
POST

/api/admin/page-translations/15/publish

↓

Published.

XX. API trả Metadata

Ví dụ

{
    "language":"ja",

    "locale":"ja-JP",

    "isDefault":true,

    "translation":{

    }
}

Frontend rất dễ dùng.

XXI. API trả Progress

Ví dụ

{
    "languages":4,

    "translated":3,

    "percent":75
}

Dashboard dùng luôn.

XXII. Error

Ví dụ

English

↓

Không có.

↓

API

{
    "error":"TRANSLATION_NOT_FOUND"
}

Frontend

↓

Fallback.

XXIII. API Version

Không tạo

/api/vi/pages

Language

không thuộc Version.

XXIV. Kiến trúc API
Public

↓

Translation Middleware

↓

Language

↓

Translation Repository

↓

Database
XXV. Repository

Ví dụ

Page Repository

↓

Translation Repository

↓

Language Repository

Tách riêng.

Không viết SQL trong Controller.

XXVI. Response Structure

Mọi API đều dùng

{
    "success":true,

    "data":{

    },

    "meta":{

    }
}

Meta

↓

language

↓

locale

↓

fallback

↓

version.

---

### XXVII. API của dự án

Public

GET

/api/public/pages

GET

/api/public/news

GET

/api/public/services

GET

/api/public/menu

↓

lang

↓

Query.

Admin

GET

/api/admin/pages

GET

/api/admin/pages/{id}

GET

/api/admin/page-translations

Member

GET

/api/member/profile

↓

Language

↓

User Preference.

XXVIII. Middleware

Sau này Express sẽ có

Language Middleware

↓

Đọc

lang

↓

Validate

↓

Attach

req.language

↓

Controller chỉ việc dùng

req.language.id

req.language.code

Không phải parse nhiều lần.

XXIX. Không để Controller xử lý Localization

Sai:

if(lang==="ja"){
...
}

Đúng:

Controller
    ↓
Translation Service
    ↓
Repository

Controller không chứa logic đa ngôn ngữ.

XXX. Chuẩn API Response của toàn dự án

Đối với hệ thống của bạn, mình đề xuất mọi API trả về theo cấu trúc:

{
    "success": true,
    "data": {
        "...": "..."
    },
    "meta": {
        "language": {
            "code": "ja",
            "locale": "ja-JP",
            "isDefault": true,
            "isFallback": false
        }
    }
}

Nếu xảy ra fallback:

{
    "success": true,
    "data": {
        "...": "..."
    },
    "meta": {
        "language": {
            "requested": "en",
            "served": "ja",
            "isFallback": true
        }
    }
}

Frontend sẽ biết ngay:

Người dùng yêu cầu tiếng Anh.
Nội dung hiện tại là tiếng Nhật.
Có cần hiển thị cảnh báo "Nội dung này chưa được dịch sang tiếng Anh" hay không.

---

### XXXI. Checklist

Sau bài này, toàn bộ dự án thống nhất:

- ✅ Public API nhận ngôn ngữ qua ?lang=.
- ✅ Member ưu tiên ngôn ngữ đã lưu trong hồ sơ, có thể ghi đè bằng ?lang=.
- ✅ Admin API luôn trả đầy đủ các Translation.
- ✅ Mỗi API chỉ trả một bản dịch cho Public.
- ✅ Translation CRUD tách riêng khỏi Parent CRUD.
- ✅ Express dùng Language Middleware để chuẩn hóa req.language.
- ✅ Controller không chứa logic xử lý ngôn ngữ.
- ✅ Response có meta.language để Frontend xử lý fallback và hiển thị chính xác.

---

### Điều chỉnh để phù hợp với kiến trúc Backend của bạn

Bạn đang xây dựng Backend theo mô hình:

```Bash
Routes
    ↓
Controller
    ↓
Service
    ↓
Repository
    ↓
PostgreSQL
```

Mình đề xuất Localization chỉ xuất hiện từ tầng Service trở xuống:

```Bash
Request
    ↓
Language Middleware
    ↓
Controller
    ↓
Service
        ↓
TranslationService
        ↓
Repository
        ↓
Database
```

Như vậy:

- Controller chỉ nhận req.language và gọi Service.
- Service quyết định lấy Translation nào, có fallback hay không.
- Repository chỉ thực hiện truy vấn dữ liệu.

Đây là cách phân tầng sạch (Clean Architecture) và sẽ giúp toàn bộ API của bạn (Pages, News, Services, Menus, Widgets...) sử dụng chung một cơ chế Localization mà không lặp lại logic trong từng Controller. Đây cũng là kiến trúc mình khuyến nghị áp dụng xuyên suốt dự án.

---