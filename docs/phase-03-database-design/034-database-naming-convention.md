## Bài 034 - Database Naming Convention

### I. Mục tiêu

Sau bài này sẽ thống nhất cách đặt tên cho:

- Database
- Schema
- Table
- Column
- Primary Key
- Foreign Key
- Index
- Constraint
- Sequence
- View
- Function
- Trigger

Toàn bộ hệ thống sẽ dùng chung một quy chuẩn.

---

### II. Nguyên tắc chung

Database phải có tên:

- ngắn
- dễ đọc
- không viết tắt khó hiểu
- nhất quán

Ưu tiên:

```Bash
snake_case
```

Không dùng:

```Bash
camelCase
PascalCase
UPPER_CASE
```

Ví dụ:

✅

```Bash
page_translations
```

❌

```Bash
PageTranslations
pageTranslations
PAGE_TRANSLATIONS
```

---

#### III. Database Name

Tên Database:

```Bash
duhoctgg
```

Production:

```Bash
duhoctgg_prod
```

Staging:

```Bash
duhoctgg_staging
```

Development:

```Bash
duhoctgg_dev
```

Không nên:

```Bash
website
cms
test
project
```

---

### IV. Schema Name

Giai đoạn đầu chỉ dùng:

```Bash
public
```

Sau này nếu mở rộng Multi-schema:

```Bash
public
audit
report
archive
```

Không tạo schema theo module (news, users, services) nếu chưa có nhu cầu rõ ràng.

---

### V. Table Name

Luôn dùng:

danh từ số nhiều (plural).

Ví dụ:

```Bash
users
admins
roles
permissions
pages
news
services
menus
widgets
themes
media
languages
```

Không dùng:

```Bash
user
page
tbl_users
tb_news
```

---

### VI. Translation Table

Luôn theo mẫu:

```Bash
{table}_translations
```

Ví dụ:

```Bash
page_translations
service_translations
news_translations
menu_translations
theme_translations
```

Không dùng:

```Bash
translations_pages
page_translation
```

---

### VII. Junction Table (Many-to-Many)

Quy tắc:

```Bash
{table_a}_{table_b}
```

Sắp xếp theo nghiệp vụ, không cần theo alphabet.

Ví dụ:

```Bash
admin_roles
role_permissions
user_favorite_news
service_categories
page_widgets
```

Không dùng:

```Bash
roles_admins
permission_role_map
```

---

### VIII. Primary Key

Mọi bảng:

```Bash
id BIGINT
```

Tên luôn là:

```Bash
id
```

Không dùng:

```Bash
user_id
page_id
news_id
```

cho Primary Key.

---

### IX. Foreign Key

Tên FK luôn là:

```Bash
{table_singular}_id
```

Ví dụ:

```Bash
user_id
admin_id
page_id
news_id
language_id
theme_id
media_id
```

Không dùng:

```Bash
userid
id_user
fkUser
```

---

### X. Boolean

Luôn bắt đầu bằng:

```Bash
is_

has_

can_
```

Ví dụ:

```Bash
is_active
is_deleted
is_default
is_public

has_children
has_thumbnail

can_publish
```

Không dùng:

```Bash
active
deleted
default
public
```

---

### XI. DateTime

Chuẩn:

```Bash
created_at

updated_at

deleted_at

published_at

approved_at

expired_at

last_login_at

verified_at
```

Luôn kết thúc bằng:

```Bash
_at
```

---

### XII. Date

Nếu chỉ có ngày:

```Bash
birth_date

start_date

end_date
```

Không dùng _at.

---

### XIII. Time

Nếu chỉ lưu giờ:

```Bash
start_time

end_time
```

---

### XIV. Count

Tên:

```Bash
view_count

comment_count

download_count

member_count
```

Không dùng:

```Bash
views
comments
```

---

### XV. Sort

Luôn:

```Bash
sort_order
```

Không dùng:

```Bash
order
position
sort
```

order là từ khóa SQL.

---

### XVI. Status

Tên:

```Bash
status
```

Giá trị:

```Bash
draft

pending

approved

published

archived
```

Không dùng:

```Bash
state

flag
```

trừ khi ý nghĩa khác.

---

### XVII. Slug

Luôn:

```Bash
slug
```

Không:

```Bash
url

page_url

seo_url
```

---

### XVIII. SEO

Tên chuẩn:

```Bash
seo_title

seo_description

seo_keywords

canonical_url
```

---

### XIX. Media

Tên FK:

```Bash
thumbnail_media_id

banner_media_id

cover_media_id

favicon_media_id
```

Thêm hậu tố _media_id để rõ đây là quan hệ với bảng media, tránh nhầm với URL hoặc chuỗi.

---

### XX. Language

FK:

```Bash
language_id
```

Không:

```Bash
lang_id

locale_id
```

locale sẽ dùng ở tầng cấu hình, không thay thế language.

---

### XXI. Theme

```Bash
theme_id
```

Tên theme:

```Bash
code
```

Ví dụ:

```Bash
default

corporate

dark
```

Không dùng tên hiển thị làm khóa.

---

### XXII. Settings

Chuẩn Key-Value:

```Bash
settings

id

group_name

key

value

value_type
```

key phải duy nhất trong cùng group_name.

---

### XXIII. Index

Tên Index:

```Bash
idx_{table}_{column}
```

Ví dụ:

```Bash
idx_pages_slug

idx_news_status

idx_news_published_at

idx_page_translations_language_id
```

Index nhiều cột:

```Bash
idx_news_status_published_at
```

---

### XXIV. Unique Constraint

Tên:

```Bash
uk_{table}_{column}
```

Ví dụ:

```Bash
uk_languages_code

uk_pages_code
```

Composite:

```Bash
uk_page_translations_page_language
```

---

### XXV. Foreign Key Constraint

Tên:

```Bash
fk_{table}_{referenced_table}
```

Ví dụ:

```Bash
fk_news_categories

fk_news_media

fk_page_translations_pages
```

Không cần đưa tên cột vào nếu mỗi quan hệ chỉ có một FK.

---

### XXVI. Check Constraint

Tên:

```Bash
chk_{table}_{rule}
```

Ví dụ:

```Bash
chk_rating_range

chk_price_positive
```

---

### XXVII. Trigger

Tên:

```Bash
trg_{table}_{event}
```

Ví dụ:

```Bash
trg_news_updated_at

trg_page_search_vector
```

---

### XXVIII. Function

Tên:

```Bash
fn_{action}_{target}
```

Ví dụ:

```Bash
fn_update_updated_at

fn_generate_slug

fn_update_search_vector
```

---

### XXIX. View

Tên:

```Bash
vw_{name}
```

Ví dụ:

```Bash
vw_public_news

vw_dashboard_statistics
```

---

### XXX. Sequence

Nếu cần sequence riêng:

```Bash
seq_{table}
```

Ví dụ:

```Bash
seq_orders
```

Với PostgreSQL IDENTITY, thường không cần đặt tên sequence thủ công.

---

### XXXI. Không dùng tiền tố

Không dùng:

```Bash
tbl_

tb_

t_

m_
```


Ví dụ:

❌

```Bash
tbl_users
tb_news
```

✅

```Bash
users
news
```

---

### XXXII. Không viết tắt

Sai:

```Bash
usr

adm

cfg

svc

perm
```

Đúng:

```Bash
users

admins

settings

services

permissions
```

Chỉ chấp nhận một số viết tắt phổ biến như:

```Bash
id

url

seo

api

ip
```

---

### XXXIII. Quy tắc cho dự án

| Thành phần             | Quy chuẩn             |
| ---------------------- | --------------------- |
| Database               | `snake_case`          |
| Table                  | plural                |
| Translation            | `*_translations`      |
| Primary Key            | `id`                  |
| Foreign Key            | `{table}_id`          |
| Boolean                | `is_`, `has_`, `can_` |
| Datetime               | `_at`                 |
| Date                   | `_date`               |
| Time                   | `_time`               |
| Count                  | `_count`              |
| Media FK               | `_media_id`           |
| Index                  | `idx_*`               |
| Unique                 | `uk_*`                |
| Foreign Key Constraint | `fk_*`                |
| Check                  | `chk_*`               |
| Trigger                | `trg_*`               |
| Function               | `fn_*`                |
| View                   | `vw_*`                |


---

### XXXIV. Checklist

Sau bài này chúng ta thống nhất:

- ✅ Toàn bộ Database dùng snake_case.
- ✅ Table luôn ở dạng số nhiều.
- ✅ Primary Key luôn là id.
- ✅ Foreign Key luôn là {table}_id.
- ✅ Translation luôn là *_translations.
- ✅ Boolean có tiền tố is_, has_, can_.
- ✅ Datetime kết thúc bằng _at.
- ✅ Không dùng tiền tố tbl_, tb_.
- ✅ Không viết tắt tên bảng và cột.
- ✅ Constraint, Index, Trigger, Function đều có quy tắc đặt tên thống nhất.

---

### XXXV. Ảnh hưởng tới các bài sau

Toàn bộ các bảng từ Phase 04 – Module Database Design trở đi sẽ tuân thủ tuyệt đối quy ước này.

Ví dụ:

```Bash
admins
admin_roles
roles
permissions
role_permissions
pages
page_translations
media
settings
languages
```

sẽ được thiết kế theo đúng Naming Convention đã thống nhất ở bài này.

---

### Điều chỉnh nhỏ mình đề xuất

Sau khi cân nhắc với quy mô Enterprise CMS của bạn, mình đề xuất một thay đổi so với nhiều tài liệu phổ thông:

Không dùng tiền tố tên bảng trong tên cột nếu không cần thiết.

Ví dụ, trong bảng news:

Thay vì:

```Bash
news_title
news_slug
news_status
```

hãy dùng:

```Bash
title
slug
status
```

Lý do:

Khi truy vấn SQL, tên bảng đã thể hiện ngữ cảnh:

```SQL
SELECT
    n.title,
    n.slug,
    n.status
FROM news AS n;
```

Tên cột ngắn gọn hơn, dễ đọc hơn và giảm lặp. Chỉ những cột là Foreign Key mới cần mang tên bảng tham chiếu (category_id, media_id, language_id...), còn các thuộc tính nội tại của bảng nên giữ tên đơn giản. Đây cũng là quy ước được sử dụng rộng rãi trong nhiều hệ thống PostgreSQL và Enterprise CMS hiện đại.

---