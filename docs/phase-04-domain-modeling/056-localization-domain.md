## Bài 056 - Localization Domain

### I. Mục tiêu

Localization Domain quản lý:

Ngôn ngữ
Locale
Quốc gia
Tiền tệ (tương lai)
Timezone (tương lai)
Fallback
Language Status

Không quản lý

Nội dung dịch (Pages, News...)
Media
SEO

Localization chỉ cung cấp hạ tầng.

II. Trách nhiệm của Domain

Localization chịu trách nhiệm:

Language

↓

Locale

↓

Fallback

↓

Language Configuration

Không chịu trách nhiệm:

Pages

News

Widgets

Media

Forms
III. Các bảng

Khuyến nghị Domain gồm:

languages

locales

language_fallbacks

Tương lai có thể mở rộng:

countries

currencies

timezones

language_domains
IV. ERD
languages
     │
     ├──────────────┐
     │              │
     ▼              ▼
locales      language_fallbacks
V. languages

Đây là bảng quan trọng nhất.

| Column      |
| ----------- |
| id          |
| code        |
| name        |
| native_name |
| is_default  |
| is_active   |
| sort_order  |
| created_at  |
| updated_at  |

---

### VI. code

Theo chuẩn ISO 639-1.

Ví dụ

vi

ja

en

Không dùng

VN

JP

---

### VII. native_name

Ví dụ

| code | native_name |
| ---- | ----------- |
| vi   | Tiếng Việt  |
| ja   | 日本語         |
| en   | English     |

---

### VIII. is_default

Chỉ có một bản ghi.

Ví dụ

ja

↓

Default.

IX. is_active

Nếu:

false

↓

Website không cho chọn.

Không cần xóa.

X. locales

Một Language có thể có nhiều Locale.

| Column        |
| ------------- |
| id            |
| language_id   |
| code          |
| country_code  |
| timezone      |
| date_format   |
| number_format |
| created_at    |
| updated_at    |

---

Ví dụ

| code  |
| ----- |
| vi-VN |
| ja-JP |
| en-US |
| en-GB |

---

### XI. Vì sao tách Locale?

Ví dụ

English

↓

Có:

en-US

en-GB

en-AU

Language và Locale không phải là một.

---

### XII. language_fallbacks

Đây là bảng rất quan trọng.

| Column               |
| -------------------- |
| id                   |
| language_id          |
| fallback_language_id |

---

Ví dụ

vi

↓

ja

Nghĩa là:

Nếu tiếng Việt chưa có bản dịch thì lấy tiếng Nhật.

---

### XIII. Không hard-code

Không viết:

if(lang=="vi")

Toàn bộ lấy từ Database.

XIV. Translation

Localization không lưu translation.

Ví dụ

Không có:

page_translations

ở Domain này.

Mỗi Domain tự có bảng translation của riêng mình.

XV. Quan hệ

Pages

↓

page_translations

↓

language_id

↓

languages

---

News

↓

news_translations

↓

language_id

↓

languages

---

Media

↓

media_file_translations

↓

language_id

↓

languages

---

### XVI. Index

languages

Unique

code

locales

Unique

code

language_fallbacks

Unique

(language_id,fallback_language_id)
XVII. Soft Delete

Không.

Chỉ dùng:

is_active

Ngôn ngữ không nên bị xóa.

XVIII. Quan hệ với Member

Member

↓

preferred_language_id

↓

languages

XIX. Quan hệ với Admin

Admin cũng có thể có:

preferred_language_id

để giao diện CMS hiển thị theo ngôn ngữ mong muốn.

XX. Quan hệ với SEO

SEO Translation

↓

language_id

↓

languages

---

### XXI. Quan hệ với Search

Search Index

↓

language_id

↓

languages

XXII. API
GET /languages

GET /locales

GET /languages/default

GET /languages/active

---

### XXIII. CMS

Localization Manager

↓

- Language
- Locale
- Default Language
- Active Language
- Fallback

---

### XXIV. Checklist

Sau bài này thống nhất:

- ✅ Language tách khỏi Locale.
- ✅ Không hard-code mã ngôn ngữ.
- ✅ Translation nằm trong từng Domain.
- ✅ Có Fallback.
- ✅ Có Default Language.
- ✅ Có Active Language.
- ✅ Dùng ISO Code.

---

### XXV. Điều chỉnh quan trọng cho dự án

Sau khi xem toàn bộ kiến trúc Website du học (Việt Nam ⇄ Nhật Bản), mình đề xuất không chỉ hỗ trợ ngôn ngữ, mà xây Localization Domain theo hướng quốc tế hóa (Internationalization - i18n).

Ngoài languages và locales, nên chuẩn bị sẵn khả năng mở rộng:

languages
    │
    ├── locales
    ├── countries
    ├── currencies
    ├── timezones
    └── language_fallbacks

Trong giai đoạn hiện tại, chỉ cần triển khai 3 bảng đầu (languages, locales, language_fallbacks).

Các bảng còn lại chỉ thiết kế trong tài liệu, chưa cần tạo Migration.

---

### XXVI. Điều chỉnh quan trọng số 2: Chuẩn hóa bảng languages

Mình đề xuất bổ sung thêm một số cột để hỗ trợ giao diện và mở rộng trong tương lai.

| Column         | Mục đích                           |
| -------------- | ---------------------------------- |
| id             | BIGINT PK                          |
| code           | ISO 639-1 (`vi`, `ja`)             |
| locale_code    | Locale mặc định (`vi-VN`, `ja-JP`) |
| name           | Tên tiếng Anh (`Vietnamese`)       |
| native_name    | Tên bản địa (`Tiếng Việt`, `日本語`)  |
| flag_icon      | Biểu tượng cờ (tùy chọn)           |
| text_direction | `ltr` / `rtl`                      |
| is_default     | Ngôn ngữ mặc định                  |
| is_active      | Có cho phép sử dụng hay không      |
| sort_order     | Thứ tự hiển thị                    |

text_direction sẽ rất hữu ích nếu sau này bạn bổ sung các ngôn ngữ như tiếng Ả Rập (rtl), dù hiện tại với tiếng Việt và tiếng Nhật đều là ltr trong giao diện web.

---

### XXVII. Quy tắc chuẩn cho toàn bộ CMS

Sau bài này, mọi Domain hỗ trợ đa ngôn ngữ sẽ tuân theo quy tắc sau:

Localization Domain chỉ quản lý ngôn ngữ và cấu hình.
Mỗi Domain tự quản lý bảng *_translations của mình (page_translations, news_translations, media_file_translations...).
Tất cả các bảng translation đều tham chiếu đến languages.id.
Mọi quyết định về ngôn ngữ mặc định, ngôn ngữ đang hoạt động và fallback đều lấy từ Localization Domain.

Nhờ đó, toàn bộ hệ thống sẽ có một nguồn dữ liệu duy nhất (Single Source of Truth) cho cấu hình đa ngôn ngữ, đồng thời vẫn giữ được tính độc lập của từng Business Domain.

---