## Bài 023 - Translation Data Modeling (Translation Pattern)

### I. Mục tiêu

Sau bài này chúng ta sẽ thống nhất:

- Cách lưu dữ liệu đa ngôn ngữ.
- Khi nào cần Translation Table.
- Những bảng nào không cần Translation.
- Quan hệ giữa dữ liệu gốc và dữ liệu dịch.
- Kiến trúc chuẩn cho toàn bộ CMS.

---

### II. Sai lầm phổ biến nhất

Rất nhiều người mới sẽ thiết kế như sau:

**pages**

| id         |
| ---------- |
| title_vi   |
| title_ja   |
| title_en   |
| content_vi |
| content_ja |
| content_en |

---

### III. Sai lầm thứ hai

Tạo nhiều bảng riêng.

```Bash
pages_vi

pages_ja

pages_en
```

Điều này còn tệ hơn.

Ví dụ

Tin tức

↓

Muốn lấy đủ

3 ngôn ngữ

↓

UNION

3 bảng.

Không nên.

---

### IV. Translation Pattern

Chúng ta dùng mô hình

```Bash
Parent

↓

Children
```

Ví dụ

```Bash
Page
```

↓

```Bash
Translations
```

Một Page

↓

Nhiều bản dịch.

---

### V. Kiến trúc

```Bash
pages

↓

page_translations
```

**Page**

```Bash
id

code

status

created_at
```

---

**Translation**

```Bash
id

page_id

language_id

title

slug

content

seo_title

seo_description
```

---

**Quan hệ**

```Bash
Page

1

↓

N

Translation
```

---

### VI. Điều gì nằm trong Parent?

Parent chỉ chứa

dữ liệu KHÔNG PHỤ THUỘC NGÔN NGỮ.

Ví dụ

```Bash
status

created_at

created_by

published_at

template

page_type
```

Không chứa

```Bash
title

content

slug
```

---

### VII. Điều gì nằm trong Translation?

Translation chứa

mọi thứ phụ thuộc ngôn ngữ.

Ví dụ

```Bash
title

slug

summary

content

seo

meta

excerpt
```

---

### VIII. Ví dụ

Page

```Bash
id = 15
```

---

Translation

```Bash
page_id=15

language=ja

title

会社紹介
```

---

Translation

```Bash
page_id=15

language=vi

title

Giới thiệu
```

---

Đó là một Page.

Không phải 2 Page.

---

### IX. Translation không chỉ dùng cho Page

Nó áp dụng cho rất nhiều module.

Ví dụ

```Bash
news

↓

news_translations
```

---

```Bash
services

↓

service_translations
```

---

```Bash
faqs

↓

faq_translations
```

---

```Bash
widgets

↓

widget_translations
```

---

```Bash
forms

↓

form_translations
```

---

```Bash
menus

↓

menu_item_translations
```

---

```Bash
categories

↓

category_translations
```

---

```Bash
tags

↓

tag_translations
```

---

### X. Một Translation thuộc đúng một Language

Quan hệ

```Bash
Language

1

↓

N

Translations
```

Ví dụ

Japanese

↓

```Bash
Page A

Page B

Page C

News A

News B
```

Không bao giờ

Translation

↓

nhiều Language.

---

### XI. Translation có trạng thái riêng không?

Có.

Ví dụ

Page

↓

Published

---

Translation

Japanese

↓

Published

---

Translation

English

↓

Draft

---

Translation

Vietnamese

↓

Review

Điều này cho phép xuất bản từng ngôn ngữ độc lập.

---

### XII. Slug cũng phải dịch

Đây là điều nhiều hệ thống bỏ qua.

Sai

```Bash
/about
```

mọi ngôn ngữ.

Đúng

```Bash
/vi/gioi-thieu

/ja/kaisha-shokai

/en/about-us
```

Slug là một phần của Translation.

---

### XIII. SEO cũng thuộc Translation

Sai

```Bash
seo_title

ở bảng pages
```

Đúng

```Bash
page_translations

↓

seo_title

seo_description

seo_keywords
```

Mỗi ngôn ngữ có SEO riêng.

---

### XIV. Một Translation có thể chưa tồn tại

Ví dụ

Page

↓

Japanese

↓

Có

---

Vietnamese

↓

Có

---

English

↓

Chưa dịch.

Website vẫn hoạt động.

Không lỗi.

---

### XV. Translation không chứa gì?

Không chứa

```Bash
created_by

updated_by

status chung

page_type
```

Những dữ liệu này thuộc Parent.

---

### XVI. Parent không chứa gì?

Không chứa

```Bash
title

content

slug

seo

excerpt
```

---

### XVII. Các loại dữ liệu

#### Không dịch

```Bash
Role

Permission

Language

Theme

Media File

User

Admin

Workflow

Audit Log
```

---

#### Có dịch

```Bash
Page

News

Service

Category

Tag

FAQ

Widget

Popup

Banner

Menu

Email Template

Notification Template
```

---

### XVIII. Có nên tạo Translation cho User?

Không.

Ví dụ

Nguyễn Văn A

Không dịch.

---

Email

↓

Không dịch.

---

Phone

↓

Không dịch.

---

### XIX. Translation Tree

Một Website.

↓

```Bash
Page
```

↓

```Bash
Translation

↓

Language
```

Toàn bộ hệ thống đều giống nhau.

---

### XX. Quan hệ tổng quát

```Bash
Language

↓

Translation

↓

Parent Object
```

Ví dụ

```Bash
Languages

↓

Page Translation

↓

Pages
```

---

```Bash
Languages

↓

News Translation

↓

News
```

---

```Bash
Languages

↓

Widget Translation

↓

Widgets
```

Toàn bộ CMS dùng chung mô hình này.

---

### XXI. Translation Pattern của dự án

Đối với hệ thống của bạn, mình đề xuất chuẩn sau:

***Parent Table**

```Bash
pages
news
services
menus
widgets
forms
categories
tags
faq
popup_campaigns
email_templates
notification_templates
```

↓

Mỗi bảng đều có

```Bash
xxx_translations
```

Ví dụ

```Bash
page_translations

news_translations

service_translations

widget_translations

...
```

Không có ngoại lệ.

---

### XXII. Quy tắc đặt tên

Luôn dùng:

```Bash
<tên_bảng>_translations
```

Ví dụ:

- page_translations
- news_translations
- service_translations
- faq_translations
- menu_item_translations

Không dùng:

```Bash
page_i18n

page_lang

page_language

translations_page
```

Để toàn bộ dự án thống nhất.

---

### XXIII. Khóa và ràng buộc (định hướng)

Mặc dù Phase Database sẽ thiết kế chi tiết, nhưng ngay từ bây giờ chúng ta thống nhất:

Mỗi bản dịch phải là duy nhất theo cặp:

```Bash
(parent_id, language_id)
```

Ví dụ:

```Bash
(page_id = 15, language_id = JA)
```

chỉ được tồn tại một bản ghi.

Không được có hai bản dịch tiếng Nhật cho cùng một Page.

Sau này sẽ tạo:

```Bash
UNIQUE (page_id, language_id)
```

---

### XXIV. Quan hệ tổng quát của toàn CMS

```Bash
languages
      │
      │ 1
      ▼
page_translations ─────► pages
news_translations ─────► news
service_translations ─► services
faq_translations ─────► faqs
widget_translations ──► widgets
menu_item_translations► menu_items
category_translations► categories
```

Điểm quan trọng là:

- languages là trung tâm.
- Mỗi module có bảng Translation riêng.
- Không có một bảng translations dùng chung cho mọi module (generic table), vì sẽ rất khó đảm bảo ràng buộc dữ liệu và hiệu năng.

---

### XXV. Checklist

Sau bài này, toàn bộ dự án thống nhất:

- ✅ Mọi nội dung đa ngôn ngữ dùng Translation Pattern.
- ✅ Bảng gốc (Parent) chỉ chứa dữ liệu không phụ thuộc ngôn ngữ.
- ✅ Bảng Translation chỉ chứa dữ liệu phụ thuộc ngôn ngữ.
- ✅ Mỗi bảng nghiệp vụ có một bảng *_translations tương ứng.
- ✅ slug, SEO, title, content đều nằm trong Translation.
- ✅ Một cặp (parent_id, language_id) chỉ có một bản dịch.
- ✅ Thiết kế hỗ trợ N ngôn ngữ mà không cần thay đổi cấu trúc Database.

---

### Điều chỉnh nhỏ để chuẩn Enterprise hơn

Từ bài này trở đi, mình đề xuất không dùng tên bảng ở số ít.

Ví dụ:

- page_translations ❌
- news_translation ❌

Thay vào đó, thống nhất:

- pages
- page_translations
- services
- service_translations
- categories
- category_translations

Quy tắc là:

- Bảng chính: dùng danh từ số nhiều (pages, services, admins...).
- Bảng translation: lấy tên bảng chính ở dạng số ít + _translations (page_translations, service_translations...).

Điều này vừa dễ đọc, vừa đồng bộ với các framework ORM phổ biến và giúp toàn bộ dự án có một quy ước nhất quán trước khi bước sang Phase Database.

---