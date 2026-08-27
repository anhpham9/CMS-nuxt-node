## Bài 049 — Settings Key-Value Design

---

### I. Mục tiêu

Sau bài này chúng ta sẽ thống nhất:

Khi nào dùng Key-Value.
Khi nào KHÔNG dùng Key-Value.
Thiết kế bảng settings chuẩn.
Chuẩn áp dụng cho toàn bộ CMS.

---

### II. Vì sao cần Key-Value?

Giả sử Website có:

Tên Website

Logo

Favicon

Facebook

Instagram

Hotline

Email

Copyright

Google Analytics

Google Tag Manager

...

Nếu thiết kế như sau:

settings

website_name
website_logo
website_email
website_phone
facebook
youtube
instagram
twitter
...

Sau vài năm:

↓

250 cột

Đây là thiết kế không tốt.

---

### III. Kiến trúc chuẩn

Chỉ có:

settings

| id | key | value |
| -- | --- | ----- |


---

### IV. Ví dụ

| key       | value            |
| --------- | ---------------- |
| site_name | TGG Study Abroad |
| hotline   | 0901234567       |
| email     | contact@...      |
| timezone  | Asia/Tokyo       |


---

### V. Chuẩn

settings

id

group_code

key

value

type

description

sort_order

is_public

created_at

updated_at

---

### VI. Ý nghĩa

**group_code**

Ví dụ

general

seo

contact

theme

homepage

---

**key**

Ví dụ

site_name

logo

favicon

hotline

---

**value**

Giá trị.

Ví dụ

TGG Study Abroad

---

**type**

Ví dụ

text

number

boolean

json

color

media

email

url

Giúp CMS biết nên render control nào.

---

**description**

Hiển thị cho Admin.

---

**sort_order**

Thứ tự.

---

**is_public**

Có cho Public API đọc hay không.


---

### VII. Không tạo bảng riêng

Sai

seo_settings

contact_settings

homepage_settings

Đúng

↓

settings

group_code

---

### VIII. Ví dụ Group

General

SEO

Theme

Homepage

Footer

Email

System

---

### IX. Theme

Không tạo:

theme_settings

background

primary

secondary

↓

Theo chuẩn đã thống nhất.

theme_settings

vẫn là Key-Value.

---

### X. Website Information

Ví dụ

site_name

company_name

company_address

phone

email

↓

settings.

---

### XI. Contact

contact.phone

contact.email

contact.line

↓

settings.

---

### XII. SEO

seo.default_title

seo.default_description

↓

settings.

---

### XIII. Homepage

homepage.hero_title

homepage.hero_button

↓

settings.

---

### XIV. Social

social.facebook

social.youtube

social.instagram

↓

settings.

---

### XV. Email

smtp.host

smtp.port

smtp.username

↓

settings.

---

### XVI. Có Translation?

Có hai trường hợp.

**Trường hợp 1**

Không cần dịch.

Ví dụ

SMTP

Timezone

Logo

↓

settings.

---

**Trường hợp 2**

Có dịch.

Ví dụ

Footer Copyright

Homepage Hero

Company Introduction

↓

setting_translations

---

### XVIII. Có Media?

Nếu type:

media

Thì:

Không lưu URL.

Khuyến nghị:

value = media.id

Hoặc tách riêng:

media_id

**Khuyến nghị cho dự án**

Để đảm bảo đúng kiểu dữ liệu và có FK, nên dùng:

settings

id
group_code
key
value
type
media_id
...

- Nếu type = media ⇒ dùng media_id.
- value để NULL.

Không nên lưu media.id dưới dạng chuỗi trong value.

---

### XIX. Có JSON?

Có.

Ví dụ

homepage.statistics

↓

[
    ...
]

Lúc này:

type=json

và value lưu chuỗi JSON hoặc dùng value_json JSONB nếu giá trị thường xuyên là object/mảng.

---

### XX. Có FK?

Thông thường:

Không.

Ngoại trừ:

media_id

---

### XXI. Có UNIQUE?

Có.

group_code

+

key

↓

Unique.

UNIQUE(group_code, key)

---

### XXII. Có Index?

Index:

group_code

↓

Có.

---

key

↓

Có.

---

### XXIII. Có Workflow?

Không.

---

### XXIV. Có Audit?

Có.

---

### XXV. Có Soft Delete?

Không.

Setting không nên xóa.

Chỉ:

is_active

nếu cần.

---

### XXVI. Chuẩn đặt tên Key

Khuyến nghị:

snake_case

Ví dụ

site_name

hero_title

facebook_url

---

### XXVII. Không dùng

Sai

SiteName

siteName

SITE_NAME

---

### XXVIII. Ví dụ

general.site_name

general.logo

seo.default_title

seo.default_description

contact.email

Trong Database:

| group_code | key           |
| ---------- | ------------- |
| general    | site_name     |
| general    | logo          |
| seo        | default_title |

Không đưa dấu . vào key vì group_code đã thể hiện nhóm.

---

### XXIX. Checklist

Sau bài này thống nhất:

- ✅ Settings dùng Key-Value.
- ✅ Không tạo bảng có hàng trăm cột.
- ✅ Có group_code.
- ✅ Có type.
- ✅ Có description.
- ✅ Có sort_order.
- ✅ UNIQUE(group_code, key).
- ✅ Có Translation khi cần.
- ✅ Media dùng FK media_id.

---

### XXX. Điều chỉnh quan trọng cho dự án

Sau khi xem toàn bộ kiến trúc CMS của bạn (Theme Engine, SEO Manager, Localization, Menu Builder, Widget Engine...), mình đề xuất không dùng duy nhất một bảng settings cho mọi loại cấu hình.

Thay vào đó chia thành 3 tầng Key-Value.

---

#### Level 1 — System Settings

settings

Chứa cấu hình toàn hệ thống.

Ví dụ:

site_name

timezone

default_language_id

contact_email

contact_phone

maintenance_mode

Đây là các cấu hình dùng chung.

---

#### Level 2 — Theme Settings

theme_settings

Đã thống nhất ở Bài 014.

Ví dụ:

primary_color

font_family

container_width

border_radius

Đây là cấu hình giao diện.

Không trộn vào settings.

---

#### Level 3 — Module Settings

Một số module có cấu hình riêng.

Ví dụ:

email_settings

search_settings

media_settings

Hoặc nếu số lượng cấu hình rất ít, vẫn có thể dùng settings với group_code.

Ví dụ:

group_code = email

key = smtp_host

---

### XXXI. Quy tắc lựa chọn

| Loại cấu hình                    | Nơi lưu                               |
| -------------------------------- | ------------------------------------- |
| Cấu hình toàn Website            | `settings`                            |
| Giao diện (Theme)                | `theme_settings`                      |
| Cấu hình theo Theme              | `theme_settings`                      |
| Nội dung đa ngôn ngữ của Setting | `setting_translations`                |
| Giá trị là Media                 | `media_id`                            |
| Giá trị đơn giản                 | `value`                               |
| Giá trị có cấu trúc lớn          | `value_json` (JSONB, nếu thực sự cần) |

---

### Kết luận

Sau bài 049, chúng ta đã hoàn thiện toàn bộ các mẫu bảng (table patterns) quan trọng nhất của hệ thống:

- Master Tables
- Transaction Tables
- Translation Tables
- Media Relations
- Settings (Key-Value)

Đây là những "khối xây dựng" sẽ được tái sử dụng xuyên suốt khi thiết kế các module như Pages, News, Services, Members, Media, Theme, Workflow... ở các phase tiếp theo. Nhờ vậy, toàn bộ Database sẽ có một kiến trúc thống nhất và dễ mở rộng trong nhiều năm.

---