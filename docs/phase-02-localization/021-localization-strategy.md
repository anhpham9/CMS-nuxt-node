# Phase 02 - Localization Architecture

| Bài | Nội dung                                        |
| --- | ----------------------------------------------- |
| 021 | Localization Strategy & Multi-language Concepts |
| 022 | Language Management Architecture                |
| 023 | Translation Data Modeling (Translation Pattern) |
| 024 | URL & Routing Strategy                          |
| 025 | Translation Workflow & CMS UI                   |
| 026 | Localization API Design                         |
| 027 | Frontend Localization (Nuxt i18n)               |
| 028 | SEO Localization & hreflang                     |
| 029 | Media Localization (alt, caption, documents...) |
| 030 | Search & Filtering Across Languages             |
| 031 | Fallback & Cache Strategy                       |
| 032 | Localization Best Practices & Future Expansion  |


```Bash
phase-02-localization/
    021-localization-strategy.md
    022-language-management-architecture.md
    023-translation-data-modeling.md
    024-url-routing-strategy.md
    025-translation-workflow.md
    026-localization-api-design.md
    027-frontend-localization.md
    028-seo-localization.md
    029-media-localization.md
    030-search-localization.md
    031-fallback-cache-strategy.md
    031-fallback-resolution-cache-strategy.md
    032-localization-best-practices.md

```

---

## Bài 021 — Localization Strategy & Multi-language Concepts

### I. Mục tiêu

Sau bài này toàn bộ dự án sẽ thống nhất:

- Thế nào là Localization
- Thế nào là Internationalization (i18n)
- Phạm vi đa ngôn ngữ của dự án
- Những gì cần dịch
- Những gì không nên dịch
- Kiến trúc tổng thể của một CMS đa ngôn ngữ

Đây là bài định hướng cho toàn bộ 11 bài còn lại.

---

### II. Vì sao phải thiết kế đa ngôn ngữ ngay từ đầu?

Giả sử bạn làm website chỉ có tiếng Việt.

Database:

```Bash
pages
-----

id
title
content
slug
```

Sau 2 năm.

Khách hàng nói

```Bash
"Anh muốn thêm tiếng Nhật."
```

Nếu thiết kế ban đầu không tính đến điều này thì gần như phải sửa:

- Database
- API
- Frontend
- CMS
- SEO
- Menu
- Widget
- Search

Đó là lý do kiến trúc đa ngôn ngữ phải được quyết định trước Database.

---

### III. Internationalization (i18n) và Localization (l10n)

Hai khái niệm thường bị nhầm lẫn.

**Internationalization (i18n)**

Là việc thiết kế hệ thống để có khả năng hỗ trợ nhiều ngôn ngữ.

Ví dụ:

- Database cho phép lưu nhiều bản dịch.
- API nhận tham số lang.
- URL có locale.
- Frontend có thể đổi ngôn ngữ.

Đây là công việc của lập trình viên.

---

**Localization (l10n)**

Là việc tạo nội dung cho từng ngôn ngữ.

Ví dụ:

Tiếng Việt:

```Bash
Giới thiệu
```

Tiếng Nhật:

```Bash
会社紹介
```

Tiếng Anh:

```Bash
About Us
```

Đây là công việc của biên dịch viên hoặc Content Editor.

---

### IV. Phạm vi đa ngôn ngữ của dự án

Hệ thống của bạn gồm:

```Bash
Website

↓

Public

↓

Member

↓

Admin CMS
```

Không phải tất cả đều cần dịch giống nhau.

---

#### Public Website

Cần hỗ trợ đa ngôn ngữ đầy đủ.

Ví dụ:

- Trang chủ
- Giới thiệu
- Dịch vụ
- Tin tức
- Liên hệ
- SEO
- Menu
- Footer

---

#### Member

Cần dịch giao diện.

Ví dụ:

```Bash
Đăng nhập

↓

ログイン
```

Nhưng dữ liệu cá nhân:

```Bash
Nguyễn Văn A
```

không dịch.

---

#### Admin CMS

Thông thường có hai lựa chọn:

**Cách 1**

CMS chỉ dùng tiếng Việt.

Đây là cách đa số doanh nghiệp Việt Nam sử dụng.

---

**Cách 2**

CMS cũng đa ngôn ngữ.

Ví dụ:

```Bash
VI

JA

EN
```

Đây là lựa chọn nếu nhiều quốc gia cùng quản trị.

---

Mình khuyến nghị giai đoạn đầu chỉ dịch Public và Member.

Admin CMS có thể bổ sung sau.

---

### V. Những gì cần dịch?

Đây là quy tắc quan trọng nhất.

Không phải dữ liệu nào cũng cần dịch.

---

#### Nhóm 1 — Nội dung

Luôn dịch.

Ví dụ:

- Page
- News
- Service
- FAQ
- Widget
- Banner
- Popup
- Menu
- SEO
- Form Label

---

#### Nhóm 2 — Dữ liệu hệ thống

Không dịch.

Ví dụ:

```Bash
id

status

created_at

updated_at

role_id

permission_id
```

---

#### Nhóm 3 — Dữ liệu người dùng

Không dịch.

Ví dụ:

```Bash
username

email

phone

password
```

---

#### Nhóm 4 — Theme

Không dịch.

Ví dụ:

```Bash
primary_color

secondary_color

border_radius
```

---

#### Nhóm 5 — Media

File không dịch.

Nhưng Metadata thì dịch.

Ví dụ:

```Bash
Ảnh

↓

logo.png
```

Không đổi.

Nhưng

```Bash
alt

caption

description
```

cần dịch.

---

### VI. Thiết kế cho N ngôn ngữ

Đây là nguyên tắc bắt buộc.

Không bao giờ thiết kế:

```Bash
title_vi

title_ja

title_en
```

Hoặc

```Bash
content_vi

content_ja
```

Hệ thống phải luôn nghĩ rằng:

```Bash
Language

↓

N
```

Không giới hạn.

Ví dụ:

```Bash
vi

ja

en

ko

zh

fr

de

es
```

Thêm ngôn ngữ mới không cần sửa Database.

---

### VII. Một nội dung sẽ có nhiều bản dịch

Ví dụ:

```Bash
Page

↓

About
```

Không phải:

```Bash
About VI

About JA

About EN
```

Mà là:

```Bash
Page

↓

Translation

↓

VI

JA

EN
```

Đây gọi là ***Translation Pattern.**

Chúng ta sẽ học chi tiết ở Bài 023.

---

### VIII. Ngôn ngữ mặc định

Hệ thống phải có đúng một ngôn ngữ mặc định.

Ví dụ:

```Bash
Japanese
```

Hoặc

```Bash
Vietnamese
```

Không được có hai default.

---

### IX. Trạng thái bản dịch

Một nội dung có thể:

```Bash
Tiếng Việt

↓

Published
```

Nhưng

```Bash
Tiếng Nhật

↓

Draft
```

Điều này có nghĩa:

Trạng thái xuất bản cũng thuộc về từng bản dịch, không phải toàn bộ nội dung.

Đây là điểm rất nhiều CMS đơn giản làm sai.

---

### X. Một nội dung có thể thiếu bản dịch

Ví dụ:

```Bash
About

↓

VI

JA
```

Chưa có:

```Bash
EN
```

Website vẫn phải hoạt động.

Không được lỗi.

Đây gọi là **Fallback**.

Sẽ học ở Bài 031.

---

### XI. Những thành phần chịu ảnh hưởng bởi Localization

Đa ngôn ngữ không chỉ là nội dung.

Nó ảnh hưởng đến:

| Thành phần            | Có bị ảnh hưởng? |
| --------------------- | ---------------- |
| Database              | ✅                |
| REST API              | ✅                |
| Nuxt Routing          | ✅                |
| SEO                   | ✅                |
| Sitemap               | ✅                |
| Menu                  | ✅                |
| Widget                | ✅                |
| Search                | ✅                |
| Form                  | ✅                |
| Media Metadata        | ✅                |
| Email Template        | ✅                |
| Notification Template | ✅                |
| Cache                 | ✅                |

Đây là lý do Localization được tách thành một Phase riêng.

---

### XII. Vai trò của các Phase tiếp theo

Sau bài này:

- Bài 022 sẽ thiết kế bảng languages và cơ chế quản lý ngôn ngữ.
- Bài 023 sẽ thiết kế mô hình Translation Pattern.
- Bài 024 sẽ thiết kế URL đa ngôn ngữ.
- Bài 026 sẽ thiết kế REST API hỗ trợ đa ngôn ngữ.
- Bài 027 sẽ thiết kế Frontend với Nuxt i18n.
- Bài 028 sẽ thiết kế SEO đa ngôn ngữ.
- Bài 031 sẽ thiết kế Fallback và Cache.

---

### XIII. Nguyên tắc áp dụng cho dự án của bạn

Với hệ thống:

- Public Website
- Member Portal
- Admin CMS
- Node.js + Express
- Nuxt 4
- PostgreSQL
- REST API
- Cloudinary

chúng ta sẽ áp dụng các nguyên tắc sau xuyên suốt dự án:

- 1. Thiết kế cho N ngôn ngữ, không cố định Việt - Nhật.
- 2. Tách dữ liệu gốc và dữ liệu dịch bằng Translation Pattern.
- 3. UI tĩnh (button, menu hệ thống...) dùng Nuxt i18n.
- 4. Nội dung động (Page, News, Service...) lấy từ Database.
- 5. Mỗi bản dịch có vòng đời riêng (Draft → Review → Published).
- 6. Mọi quyết định về Database, API và Frontend từ Phase sau đều phải tuân theo kiến trúc Localization này.

---