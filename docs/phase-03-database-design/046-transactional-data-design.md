## Bài 046 — Transactional Data Design

---

### I. Mục tiêu

Sau bài này chúng ta thống nhất:

Transaction Data là gì.
Đặc điểm của Transaction Table.
Chuẩn thiết kế.
Mối quan hệ với Master Data.
Chuẩn áp dụng cho toàn bộ CMS.

---

### II. Transaction Data là gì?

Transaction Data là dữ liệu phát sinh trong quá trình hệ thống hoạt động.

Ví dụ

Admin tạo bài viết

↓

news

---

User đăng ký

↓

users

---

User upload tài liệu

↓

user_documents

---

Khách gửi liên hệ

↓

contacts

Khác với Master Data.

Transaction Data:

- phát sinh liên tục
- tăng dần theo thời gian
- thường xuyên INSERT

---

### III. Đặc điểm

Transaction Table thường có:

BIGINT ID
nhiều Foreign Key
Audit Columns
Soft Delete
Workflow
Localization (nếu cần)

---

### IV. Các Transaction Table của dự án

Ví dụ

pages

news

services

contacts

users

user_documents

media

popup_campaigns

notifications

---

### V. Không Hard-code

Sai

Trang giới thiệu

↓

ghi trong source code

Đúng

pages

---

### VI. Transaction Data luôn tham chiếu Master

Ví dụ

news

↓

category_id

↓

news_categories

---

pages

↓

language_id

↓

languages

---

media

↓

folder_id

↓

media_folders

---

### VII. Không lưu dữ liệu lặp

Sai

news

category_name

Đúng

category_id

---

### VIII. Không lưu giá trị tính toán

Sai

order

total_price

nếu luôn có thể tính lại.

Chỉ lưu khi:

- cần hiệu năng
- cần lưu snapshot lịch sử

---

### IX. Transaction phải độc lập

Ví dụ

Sai

news

↓

service_id

↓

pages

↓

category

Quan hệ chồng chéo.

Luôn thiết kế rõ ràng.

---

### X. Một Transaction chỉ có một trách nhiệm

Ví dụ

Sai

pages

↓

lưu luôn banner

↓

lưu luôn menu

↓

lưu luôn footer

Đúng

pages

menus

widgets

banners

---

### XI. Có Soft Delete?

Thông thường

Có.

Ví dụ

pages

news

services

media

---

### XII. Có Workflow?

Nếu có quy trình duyệt.

Ví dụ

news

↓

Draft

↓

Review

↓

Published

---

### XIII. Có Version?

Nếu CMS hỗ trợ Revision.

Ví dụ

pages

↓

Version History

---

### XIV. Có Translation?

Nếu hiển thị Website.

Ví dụ

pages

↓

page_translations

---

### XV. Có Audit?

Có.

Ví dụ

created_by

updated_by

---

### XVI. Có Status?

Thông thường:

Có.

Ví dụ

draft

published

archived

---

### XVII. Có Sort Order?

Nếu hiển thị theo thứ tự.

Ví dụ

menus

widgets

services

---

### XVIII. Có Slug?

Nếu Public URL.

Ví dụ

news

↓

/news/abc

---

### XIX. Có Metadata?

Có thể.

Ví dụ

metadata

JSONB

Nhưng chỉ dùng cho dữ liệu thực sự linh hoạt, không thay thế các cột có cấu trúc rõ ràng.

---

### XX. Không lưu HTML khi không cần

Ví dụ

news

content_html

Không nên.

Chỉ lưu

content

HTML được sinh ở Editor hoặc Frontend nếu kiến trúc cho phép.

---

### XXI. Transaction và Media

Không lưu:

image_url

Khuyến nghị:

thumbnail_media_id

↓

FK

↓

media

Điều này giúp thay đổi nhà cung cấp lưu trữ (Cloudinary, S3...) mà không phải sửa dữ liệu nghiệp vụ.

---

### XXII. Transaction và User

Ví dụ

created_by

↓

admins

---

Không lưu

created_name

---

### XXIII. Transaction và Localization

Ví dụ

pages

↓

page_translations

---

Không:

title_ja

title_vi

---

### XXIV. Transaction và Cache

Transaction thay đổi thường xuyên.

Không cache quá lâu.

---

### XXV. Transaction và Search

Các bảng như:

pages

news

services

sẽ có:

search_vector

trong tương lai.

---

### XXVI. Transaction và Permission

Permission không nằm trong Transaction.

Permission ở:

roles

permissions

---

### XXVII. Transaction và Theme

Theme không lưu trong:

pages

Mà:

theme_settings

quản lý riêng.

---

### XXVIII. Chuẩn thiết kế Transaction

Ví dụ

news
-----

id

category_id

status

slug

published_at

created_by

updated_by

created_at

updated_at

deleted_at

---

### XXIX. Checklist

Sau bài này thống nhất:

✅ Transaction phát sinh liên tục.
✅ Luôn tham chiếu Master Data.
✅ Không lưu dữ liệu lặp.
✅ Không nhồi nhiều nghiệp vụ vào một bảng.
✅ Có Audit.
✅ Có Soft Delete khi phù hợp.
✅ Có Workflow nếu cần.
✅ Có Translation cho nội dung public.
✅ Media tham chiếu bằng FK.
✅ Permission tách khỏi Transaction.

---

### XXX. Điều chỉnh quan trọng cho dự án

Sau khi xem toàn bộ CMS của bạn, mình đề xuất chia Transaction Data thành 4 nhóm, thay vì coi tất cả đều giống nhau.


---

####  1. Content Transaction

Hiển thị ra Website.

Ví dụ

pages
news
services
faqs

Đặc điểm:

Có Translation.
Có SEO.
Có Workflow.
Có Slug.

---

#### 2. User Transaction

Phát sinh từ Member.

Ví dụ

user_documents
user_services
contacts

Đặc điểm:

Có trạng thái xử lý.
Có lịch sử thao tác.
Có thể liên kết Media.

---

#### 3. System Transaction

Phát sinh từ hệ thống.

Ví dụ

notifications
jobs
scheduled_tasks

Đặc điểm:

Không hiển thị Public.
Thường không cần Translation.
Có thể tự động tạo.

---

#### 4. Relationship Transaction

Dùng để biểu diễn quan hệ nghiệp vụ.

Ví dụ

user_services
news_tags
page_widgets

Đây không phải Master Data, cũng không phải Junction Table thuần túy. Chúng lưu cả quan hệ và thông tin nghiệp vụ, ví dụ:

user_services

id
user_id
service_id
start_date
end_date
status
created_at

Khác với bảng nối đơn giản:

role_permissions

role_id
permission_id

---

### XXXI. Một nguyên tắc bổ sung

Sau bài 044 (Table Classification), 045 (Master Data) và 046 (Transaction Data), chúng ta có thể áp dụng quy tắc phân loại sau cho mọi bảng mới:

| Loại bảng    | Ví dụ                           | Đặc điểm                             |
| ------------ | ------------------------------- | ------------------------------------ |
| Master       | `languages`, `themes`           | Ít thay đổi, được tham chiếu         |
| Transaction  | `news`, `pages`                 | Dữ liệu nghiệp vụ chính              |
| Relationship | `user_services`, `page_widgets` | Quan hệ có thêm thuộc tính nghiệp vụ |
| Junction     | `role_permissions`              | Chỉ nối N-N, gần như chỉ có FK       |
| Log/History  | `audit_logs`, `login_logs`      | Chỉ ghi nhận lịch sử                 |

Quy tắc này sẽ được sử dụng xuyên suốt các phase sau để khi thiết kế một bảng mới, bạn luôn xác định được ngay nó thuộc loại nào và nên tuân theo bộ quy tắc nào.

---