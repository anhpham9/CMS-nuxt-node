## Bài 048 - Media Relations Design

---

### I. Mục tiêu

Sau bài này chúng ta thống nhất:

Kiến trúc Media.
Quan hệ giữa Media và các bảng khác.
Không lưu URL trong bảng nghiệp vụ.
Chuẩn thiết kế Media cho toàn bộ CMS.

---

### II. Nguyên tắc lớn nhất

Media là một Domain riêng.

Không phải thuộc:

Pages
News
Services
Users

Mọi module đều dùng chung.

---

### III. Kiến trúc chuẩn

            media
              ▲
              │
 ┌────────────┼────────────┐
 │            │            │
 │            │            │
pages       news      services
 │
users
 │
widgets
 │
menus

Media là trung tâm.

---

### IV. Không lưu URL

Sai

news

thumbnail_url

Sai

users

avatar_url

Sai

pages

banner_url

---

### V. Chuẩn

Luôn dùng FK.

Ví dụ

thumbnail_media_id

↓

media.id

---

### VI. Media Table

Ví dụ

media

id

folder_id

disk_name

original_name

mime_type

extension

file_size

width

height

cloudinary_public_id

created_by

created_at

---

### VII. Pages

pages

thumbnail_media_id

↓

FK

↓

media

---

### VIII. News

news

thumbnail_media_id

↓

media

---

### IX. Services

services

thumbnail_media_id

↓

media

---

### X. Users

users

avatar_media_id

↓

media

---

### XI. Admins

admins

avatar_media_id

↓

media

---

### XII. Categories

Nếu Category có icon.

↓

icon_media_id

---

### XIII. Widgets

Ví dụ

Hero Banner.

↓

background_media_id

---

### XIV. Menu

Nếu Menu có icon.

↓

icon_media_id

---

### XV. Theme

Logo Website.

↓

logo_media_id

Không lưu URL.

---

### XVI. Popup
popup_campaigns

image_media_id

↓

media

---

### XVII. Documents

User Upload.

user_documents

media_id

↓

media

---

### XVIII. Gallery

Một News

↓

nhiều ảnh.

Không tạo:

news.image1

image2

image3

---

### XIX. Chuẩn

news_media

id

news_id

media_id

sort_order

---

### XX. Gallery nhiều ảnh

news

1

↓

N

news_media

↓

media

---

### XXI. Pages Gallery

page_media

↓

nối.

---

### XXII. Widget Gallery

widget_media

↓

nối.

---

### XXIII. Một ảnh dùng nhiều nơi

Ví dụ

Logo.

↓

Header

↓

Footer

↓

Login

↓

Email

↓

Chỉ:

1 media

---

### XXIV. Không copy ảnh

Sai

logo1

logo2

logo3

↓

3 file.

---

Đúng

↓

1 file.

---

### XXV. Có lưu URL không?

Không.

Cloudinary URL có thể thay đổi theo transformation.

Luôn lưu:

cloudinary_public_id

---

### XXVI. Frontend sinh URL

Backend trả:

public_id

Frontend:

↓

Cloudinary SDK

↓

URL.

Hoặc Backend sinh URL nếu bạn muốn che giấu quy tắc transform.

---

### XXVII. Có lưu Width Height?

Có.

Ví dụ

width

height

Không cần đọc Cloudinary mỗi lần.

---

### XXVIII. Có lưu MIME?

Có.

Ví dụ

image/png

---

### XXIX. Có lưu Extension?

Có.

Ví dụ

png

---

### XXX. Có lưu File Size?

Có.

BIGINT

---

### XXXI. Có lưu Folder?

Có.

media_folders

↓

FK.

---

### XXXII. Có Soft Delete?

Có.

Media rất ít khi xóa cứng ngay.

---

### XXXIII. Có Audit?

Có.

created_by

updated_by

---

### XXXIV. Có Translation?

Không.

Media không phụ thuộc ngôn ngữ.

Chỉ khi cần Caption.

---

### XXXV. Caption

Nếu cần:

media_translations

---

Không lưu:

caption_vi

caption_ja

---

### XXXVI. Có Workflow?

Thông thường

Không.

---

### XXXVII. Media Relation Naming

Một ảnh

↓

thumbnail_media_id

Không:

image_id

photo

file

Tên FK phải thể hiện đúng vai trò của ảnh.

---

### XXXVIII. Junction Table Naming

Ví dụ

news_media

page_media

widget_media

---

### XXXIX. Checklist

Sau bài này thống nhất:

- ✅ Media là Domain độc lập.
- ✅ Không lưu URL trong bảng nghiệp vụ.
- ✅ Luôn tham chiếu bằng *_media_id.
- ✅ Gallery dùng Junction Table.
- ✅ Một Media có thể dùng nhiều nơi.
- ✅ Lưu cloudinary_public_id, không lưu URL cố định.
- ✅ Lưu metadata (width, height, mime, file_size...).
- ✅ Media có Soft Delete.
- ✅ Caption đa ngôn ngữ dùng Translation Table riêng nếu cần.

---

### XL. Điều chỉnh quan trọng cho dự án

Sau khi xem toàn bộ CMS của bạn (Page Builder, Widget Engine, Theme Engine, Menu Builder, Cloudinary...), mình đề xuất không chỉ dùng *_media_id, mà chuẩn hóa thành 3 loại quan hệ Media.

#### Loại 1 — Single Media

Một bản ghi chỉ có một file.

Ví dụ:

users.avatar_media_id

admins.avatar_media_id

pages.thumbnail_media_id

news.thumbnail_media_id

themes.logo_media_id

Quan hệ:

1 → 1

---

#### Loại 2 — Media Collection

Một bản ghi có nhiều file.

Ví dụ:

news_media

page_media

widget_media

service_media

Quan hệ:

1 → N

Thông thường bảng nối sẽ có:

id
news_id
media_id
role
sort_order
created_at

Trong đó:

role: gallery, attachment, cover, download...
sort_order: sắp xếp ảnh.

---

#### Loại 3 — Rich Content Media

Đây là loại rất quan trọng cho Page Builder.

Ví dụ:

Một bài viết có nội dung:

Đoạn văn

↓

Ảnh

↓

Video

↓

Banner

↓

PDF

Thay vì tạo thêm nhiều bảng nối, Editor (TipTap, Editor.js...) sẽ lưu JSONB trong content_json, trong đó mỗi block chỉ tham chiếu đến media.id.

Ví dụ:

{
  "type": "image",
  "mediaId": 125
}

Điều này mang lại nhiều lợi ích:

- Không phụ thuộc Cloudinary hay S3.
- Dễ đổi nhà cung cấp lưu trữ.
- Một Media có thể tái sử dụng ở nhiều block.
- Dễ thống kê "ảnh này đang được sử dụng ở đâu".

---

### XLI. Bổ sung một bảng rất nên có: media_usages

Đây là bảng mà nhiều CMS không có, nhưng rất hữu ích.

media_usages
-----

id
media_id
module
record_id
field_name
created_at

Ví dụ:

| media_id | module  | record_id | field_name |
| -------: | ------- | --------: | ---------- |
|       15 | pages   |         8 | thumbnail  |
|       15 | themes  |         1 | logo       |
|       15 | widgets |        32 | background |

Lợi ích:

- Biết chính xác một file đang được sử dụng ở đâu.
- Không cho phép xóa file vẫn còn được tham chiếu.
- Hiển thị trong Media Manager: "Được sử dụng ở 3 vị trí".
- Hỗ trợ dọn dẹp các file "mồ côi" (orphan files).

Đối với một CMS Enterprise, mình khuyến nghị bổ sung media_usages ngay từ đầu vì nó sẽ giúp việc quản lý tài nguyên và bảo trì hệ thống dễ dàng hơn rất nhiều.

---