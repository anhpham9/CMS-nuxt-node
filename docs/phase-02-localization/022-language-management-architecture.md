## Bài 022 - Language Management Architecture

### I. Mục tiêu

Sau bài này chúng ta sẽ xác định được:

- Hệ thống quản lý ngôn ngữ như thế nào.
- Admin thêm/xóa ngôn ngữ ra sao.
- Locale hoạt động thế nào.
- Default Language.
- Fallback Language.
- Cấu trúc quản lý Language trong CMS.

---

### II. Mục tiêu của Language Manager

Language Manager là trung tâm của toàn bộ hệ thống đa ngôn ngữ.

```Bash
Language Manager

↓

Vietnamese

Japanese

English

Korean

Chinese
```

Mọi module đều sử dụng chung.

Ví dụ

- Pages
- News
- Services
- Widgets
- Menu
- SEO
- Email Template
- Notification Template

đều lấy danh sách Language từ đây.

---

### III. Một Website có thể có nhiều Language

Ví dụ

```Bash
Website

↓

Vietnamese

Japanese
```

sau này

↓

```Bash
Website

↓

Vietnamese

Japanese

English
```

↓

```Bash
Website

↓

Vietnamese

Japanese

English

Chinese
```

Không phải sửa code.

---

### IV. Khái niệm Language

Một Language không chỉ là

```Bash
Japanese
```

Nó bao gồm nhiều thông tin.

Ví dụ

```Bash
Name

Native Name

Code

Locale

Direction

Status

Default

Sort Order
```

---

### V. Các thuộc tính của Language

Sau này bảng languages sẽ có các trường sau:

| Thuộc tính     | Ý nghĩa      |
| -------------- | ------------ |
| id             | BIGINT       |
| code           | vi, ja, en   |
| locale         | vi-VN, ja-JP |
| name           | Vietnamese   |
| native_name    | Tiếng Việt   |
| is_default     | mặc định     |
| is_active      | bật/tắt      |
| sort_order     | thứ tự       |
| text_direction | ltr / rtl    |

Trong Phase Database chúng ta sẽ thiết kế bảng chi tiết.

---

### VI. Language Code

Không dùng

```Bash
VN

JP

ENG
```

Chuẩn ISO 639-1:

| Language   | Code |
| ---------- | ---- |
| Vietnamese | vi   |
| Japanese   | ja   |
| English    | en   |
| Korean     | ko   |
| Chinese    | zh   |

Đây là chuẩn quốc tế.

---

### VII. Locale

Locale khác Language.

Ví dụ

Language

```Bash
ja
```

Locale

```Bash
ja-JP
```

Language

```Bash
en
```

Locale

```Bash
en-US

en-GB
```

Có thể cùng Language nhưng khác Locale.

---

### VIII. Native Name

Tên hiển thị nên lưu theo ngôn ngữ gốc.

Ví dụ

| Name       | Native Name |
| ---------- | ----------- |
| Japanese   | 日本語         |
| Vietnamese | Tiếng Việt  |
| English    | English     |

Admin sẽ dễ chọn hơn.

---

### IX. Default Language

Website luôn có đúng

```Bash
1
```

Default Language.

Ví dụ

```Bash
Japanese
```

Trang

```Bash
/
```

↓

```Bash
Japanese
```

Không được

```Bash
2 default
```

---

### X. Active Language

Có Language

```Bash
French
```

nhưng

```Bash
Inactive
```

↓

không hiển thị trên Website.

Admin vẫn có thể dịch trước.

Sau này

↓

Active

↓

Website xuất hiện.

---

### XI. Sort Order

Admin muốn

```Bash
Japanese

Vietnamese

English
```

hay

```Bash
English

Japanese

Vietnamese
```

chỉ cần đổi

```Bash
sort_order
```

Không sửa code.

---

### XII. Text Direction

Hiện tại

```Bash
Vietnamese

Japanese

English
```

đều

```Bash
LTR
```

(left to right)

Nhưng

Arabic

↓

```Bash
RTL
```

(right to left)

Nếu sau này mở rộng thị trường Trung Đông thì hệ thống vẫn hỗ trợ.

---

### XIII. Flag

Nhiều website dùng cờ quốc gia.

Mình khuyên

**Không dùng Flag làm đại diện cho Language.**

Ví dụ

Tiếng Anh

Không nên dùng

```Bash
🇺🇸
```

vì còn

- Anh
- Úc
- Canada
- New Zealand

Nên hiển thị

```Bash
English
```

hoặc

```Bash
EN
```

---

### XIV. Language Switcher

Frontend sẽ có

```Bash
日本語

Tiếng Việt

English
```

Khi đổi

↓

Nuxt đổi locale

↓

API truyền

```Bash
lang=ja
```

↓

Backend trả dữ liệu tiếng Nhật.

---

### XV. Language trong CMS

Admin CMS nên có

```Bash
Localization

↓

Languages
```

Ví dụ

```Bash
Languages

--------------------

Japanese

Vietnamese

English
```

Có thể

- thêm
- sửa
- disable
- đổi mặc định

---

### XVI. Không cho xóa Language mặc định

Ví dụ

Default

↓

Japanese

---

Admin

↓

Delete

↓

Không được.

Phải đổi Default trước.

---

### XVII. Không cho xóa Language đang có dữ liệu

Ví dụ

Japanese

↓

2000 bài viết

↓

Delete

↓

Không được.

Chỉ

Inactive

hoặc

Archive.

---

### XVIII. Language và Translation

Language chỉ là

```Bash
Japanese
```

Translation là

```Bash
Page

↓

Japanese

↓

会社紹介
```

Hai khái niệm khác nhau.

Language không chứa nội dung.

---

### XIX. Language Lifecycle

Một Language có vòng đời:

```Bash
Create

↓

Inactive

↓

Translate

↓

Review

↓

Active

↓

Archive
```

Ví dụ:

1. Thêm tiếng Hàn.
2. Chưa dịch xong → Inactive.
3. Dịch đầy đủ.
4. Kiểm tra.
5. Active.
6. Sau nhiều năm không dùng → Archive.

Website luôn ổn định.

---

### XX. Multi-site

Nếu sau này hỗ trợ nhiều Website.

Ví dụ

```Bash
Website A

↓

Japanese

English
```

Website B

↓

```Bash
Vietnamese

Japanese
```

Language Manager vẫn dùng được.

Đây là lý do không hardcode.

---

### XXI. Quan hệ với các Module

```Bash
Languages

↓

Pages

↓

News

↓

Menus

↓

Widgets

↓

Forms

↓

SEO

↓

Media Metadata
```

Language là trung tâm.

Không module nào tự quản lý Language riêng.

---

### XXII. Quyền trong CMS

Có thể bổ sung Permission:

```Bash
language.view

language.create

language.update

language.activate

language.deactivate
```

Giúp chỉ Super Admin mới được thay đổi cấu hình ngôn ngữ.

---

### XXIII. Checklist

Sau bài này hệ thống thống nhất:

- ✅ Mọi ngôn ngữ được quản lý tập trung.
- ✅ Dùng chuẩn ISO 639-1 (vi, ja, en...).
- ✅ Locale tách riêng (vi-VN, ja-JP...).
- ✅ Chỉ có một ngôn ngữ mặc định.
- ✅ Có trạng thái Active/Inactive.
- ✅ Không xóa ngôn ngữ đã có dữ liệu.
- ✅ Không dùng cờ quốc gia làm đại diện ngôn ngữ.
- ✅ Language là cấu hình hệ thống, không chứa nội dung dịch.
- ✅ Mọi module dùng chung Language Manager.

---

### XXIV. Đề xuất kiến trúc cho dự án của bạn

Với hệ thống:

- Public Website
- Member Portal
- Admin CMS
- REST API
- PostgreSQL
- Nuxt 4
- Node.js

mình đề xuất chỉ hỗ trợ một bảng languages duy nhất cho toàn hệ thống.

Tất cả các module (Pages, News, Services, Menus, Widgets, Forms...) sẽ tham chiếu đến bảng này thông qua các bảng *_translations.

Không nên tạo:

```Bash
page_languages
news_languages
menu_languages
```

vì sẽ làm dữ liệu bị phân mảnh và khó mở rộng.

---

### Có một điểm mình muốn điều chỉnh so với nhiều CMS phổ biến

Mình không khuyến khích cho Admin tự tạo mã ngôn ngữ (code) hoặc locale.

Thay vào đó, CMS nên có một Language Catalog (danh mục ngôn ngữ chuẩn) tích hợp sẵn, ví dụ:

| Code | Locale mặc định | Name       |
| ---- | --------------- | ---------- |
| vi   | vi-VN           | Tiếng Việt |
| ja   | ja-JP           | 日本語        |
| en   | en-US           | English    |
| ko   | ko-KR           | 한국어        |
| zh   | zh-CN           | 中文         |

Khi thêm ngôn ngữ, Admin chỉ việc chọn từ danh sách này, còn hệ thống tự điền code, locale, text_direction... Điều này tránh được lỗi nhập sai như jp thay vì ja, hoặc vn thay vì vi, đồng thời giúp API, SEO và Nuxt i18n luôn tuân thủ chuẩn quốc tế.

Đây cũng là hướng mà nhiều CMS Enterprise áp dụng thay vì để người dùng nhập tự do.

---