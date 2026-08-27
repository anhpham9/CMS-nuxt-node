## Bài 024 - URL & Routing Strategy

### I. Mục tiêu

Sau bài này chúng ta sẽ thống nhất:

URL đa ngôn ngữ
Slug
Locale
Routing
Canonical URL
Redirect
SEO URL

---

### II. Một Website có nhiều URL

Ví dụ

Website

↓

Trang giới thiệu

↓

Có nhiều ngôn ngữ

↓

Có nhiều URL

Ví dụ

Vietnamese

/gioi-thieu

↓

Japanese

/kaisha-shokai

↓

English

/about-us

Đây là ba URL.

Nhưng chỉ là

một Page.

---

### III. Có những kiểu URL nào?

Có 4 cách phổ biến.

Cách 1

Không có locale

/about

Không phù hợp.

Không biết ngôn ngữ nào.

Cách 2

Subdomain

vi.example.com

ja.example.com

SEO tốt.

Nhưng quản lý phức tạp.

Cách 3

Query String

/about?lang=ja

Không đẹp.

SEO không tốt.

Không nên.

Cách 4

Path Prefix

/vi/about

/ja/about

/en/about

Đây là cách Google khuyến nghị.

Đồng thời cũng là cách Nuxt i18n hỗ trợ rất tốt.

---

### IV. Kiến trúc của dự án

Chúng ta thống nhất dùng

Path Prefix

Ví dụ

/vi

↓

/ja

↓

/en

Website

https://example.com

↓

https://example.com/vi

↓

https://example.com/ja

↓

https://example.com/en

---

### V. URL Structure

Trang chủ

/vi
/ja
/en

Trang giới thiệu

/vi/gioi-thieu
/ja/kaisha-shokai
/en/about-us

Tin tức

/vi/tin-tuc
/ja/news

Tin chi tiết

/vi/tin-tuc/du-hoc-nhat-ban
/ja/news/study-in-japan

---

### VI. Slug

Slug thuộc Translation.

Ví dụ

Page

About

↓

VI

gioi-thieu

↓

JA

kaisha-shokai

↓

EN

about-us

Không dùng

/about

cho tất cả.

---

### VII. Slug phải Unique

Ví dụ

Trong

Japanese

/about

chỉ có

Nhưng

Vietnamese

cũng có thể có

/about

không sao.

Vì khác Language.

Sau này Database sẽ dùng:

UNIQUE(language_id, slug)

---

### VIII. URL và Database

Page

id = 20

↓

Translation

VI

↓

slug

gioi-thieu

↓

Translation

JA

↓

slug

kaisha-shokai

Không bao giờ lưu slug trong Parent Table.

---

### IX. Locale Detection

Website mở

/

↓

Hệ thống phải quyết định

đi đâu.

Có nhiều cách.

---

### X. Cách xác định ngôn ngữ

Có nhiều nguồn.

Cookie

Ví dụ

language=ja

↓

Redirect

↓

/ja

---

### Browser Language

Ví dụ

Accept-Language

ja-JP

↓

/ja

---

### User Profile

Nếu Member

↓

đã chọn

Japanese

↓

luôn mở

/ja

---

### Default Language

Nếu không xác định được

↓

/ja

---

### XI. Không redirect liên tục

Sai

/

↓

/ja

↓

/vi

↓

/ja

Không được.

Chỉ redirect

một lần.

---

### XII. URL của Admin

Không nên có Locale.

Ví dụ

/vi/admin

Không cần.

Admin CMS

↓

/admin

Member

↓

cũng vậy.

/member

Không cần locale trong URL, vì giao diện sẽ đổi ngôn ngữ theo lựa chọn của người dùng sau khi đăng nhập.

---

### XIII. URL của API

API

Không nên

/api/ja/pages

Nên

/api/public/pages?lang=ja

hoặc

Header

Accept-Language

ja

Đối với REST API của dự án, mình khuyến nghị dùng query parameter (?lang=ja) vì dễ debug và nhất quán với frontend.

---

### XIV. Dynamic Routing

Nuxt

Sau này sẽ có

/[locale]/

↓

/[...slug]

Nhưng

CMS

không cần biết.

CMS chỉ quản lý

slug.

---

### XV. Breadcrumb

Ví dụ

/vi/services/web-design

↓

Trang chủ

↓

Dịch vụ

↓

Thiết kế Web

Japanese

↓

ホーム

↓

サービス

↓

Web制作

Breadcrumb cũng dịch.

---

### XVI. Canonical URL

Mỗi Language

có

Canonical

riêng.

Ví dụ

Japanese

https://example.com/ja/about

Vietnamese

https://example.com/vi/gioi-thieu

Không dùng chung.

---

### XVII. hreflang

Google cần biết

các phiên bản ngôn ngữ.

Ví dụ

<link rel="alternate" hreflang="vi" href="https://example.com/vi/gioi-thieu">

<link rel="alternate" hreflang="ja" href="https://example.com/ja/kaisha-shokai">

<link rel="alternate" hreflang="en" href="https://example.com/en/about-us">

Điều này sẽ được sinh tự động từ dữ liệu Translation.

---

### XVIII. Nếu chưa có bản dịch

Ví dụ

English

↓

Chưa có.

Có hai cách.

---

**Redirect**

↓

Japanese

---

**Hiển thị**

This page has not been translated.

Dự án này sẽ dùng

Fallback.

Chi tiết

Bài 031.

---

### XIX. Sitemap

Không phải

1 sitemap.

Mà là

sitemap.xml

↓

sitemap-vi.xml

sitemap-ja.xml

sitemap-en.xml

↓

index.

Google sẽ index tốt hơn.

---

### XX. URL sau khi đổi Language

Ví dụ

Đang ở

/vi/gioi-thieu

↓

Chọn

Japanese

↓

Không quay về

/ja

Mà phải đến

/ja/kaisha-shokai

Đó là lý do Translation phải biết Page gốc.

---

### XXI. URL của dự án

Public

/

↓

/vi

/ja

/en

---

Member

/login

/register

/member

Không locale.

---

Admin

/admin

Không locale.

---

API

/api

Không locale.

---

### XXII. Kiến trúc Routing tổng thể

```Bash
Public
│
├── /vi
├── /ja
├── /en
│
├── /vi/news
├── /ja/news
├── /en/news
│
└── /vi/services
```

```Bash
Member
│
├── /login
├── /register
├── /forgot-password
├── /member/profile
├── /member/documents
└── /member/services
```

```Bash
Admin
│
├── /admin
├── /admin/pages
├── /admin/news
├── /admin/settings
└── /admin/themes
```

```Bash
API
│
├── /api/public
├── /api/member
└── /api/admin
```

---

### XXIII. Checklist

Sau bài này, toàn bộ dự án thống nhất:

- ✅ Public Website dùng Path Prefix (/vi, /ja, /en).
- ✅ Slug thuộc bảng Translation.
- ✅ Slug chỉ cần duy nhất trong từng Language.
- ✅ Admin và Member không dùng locale trong URL.
- ✅ REST API không có locale trong path, dùng ?lang= hoặc Accept-Language.
- ✅ Canonical và hreflang được tạo theo từng bản dịch.
- ✅ Chuyển đổi ngôn ngữ phải giữ nguyên nội dung đang xem, chỉ đổi sang slug tương ứng.
- ✅ Sitemap được tách theo từng ngôn ngữ.

---

### Điều chỉnh cho phù hợp với dự án của bạn

Có một điểm mình muốn điều chỉnh riêng cho hệ thống của bạn.

Hiện tại bạn xây dựng website giới thiệu dịch vụ du học Nhật và sử dụng:

- Nuxt 4
- Node.js (Express)
- PostgreSQL
- REST API
- Public + Member + Admin

Thay vì để URL của Public luôn có tiền tố /vi, mình đề xuất:

- Ngôn ngữ mặc định (ví dụ tiếng Nhật): không có prefix.
- Các ngôn ngữ khác: có prefix.

Ví dụ nếu mặc định là tiếng Nhật:

```Bash
/                      → Trang chủ (JA)
/about                 → Giới thiệu (JA)
/news                  → Tin tức (JA)

/vi                    → Trang chủ (VI)
/vi/gioi-thieu         → Giới thiệu (VI)
/vi/tin-tuc            → Tin tức (VI)

/en                    → Trang chủ (EN)
/en/about-us           → Giới thiệu (EN)
```

Ưu điểm:

- URL của ngôn ngữ chính ngắn gọn và đẹp hơn.
- Phù hợp với nhiều website doanh nghiệp quốc tế.
- Vẫn tương thích hoàn toàn với Nuxt i18n và SEO (hreflang, canonical, sitemap).

Đây là cấu hình mà Nuxt i18n cũng hỗ trợ thông qua chiến lược prefix_except_default. Mình đề xuất dùng chiến lược này cho toàn bộ dự án ngay từ đầu. Sau này khi sang Phase Frontend, chúng ta sẽ cấu hình Nuxt theo đúng kiến trúc đã thống nhất ở đây.

---