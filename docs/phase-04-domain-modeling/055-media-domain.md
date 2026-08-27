## Bài 055 - Media Domain

---

### I. Mục tiêu

Thiết kế toàn bộ hệ thống quản lý tài nguyên số (Digital Asset Management - DAM).

Media Domain sẽ quản lý:

- Upload
- Storage
- Folder
- Metadata
- Image
- Video
- File
- Document
- Reuse
- Alt Text
- Crop
- Thumbnail
- Version

Không quản lý:

- News
- Pages
- Widgets

Các Domain khác chỉ tham chiếu Media.

---

### II. Trách nhiệm của Domain

Media Domain chịu trách nhiệm:

Upload

↓

Metadata

↓

Storage

↓

Folder

↓

Optimization

---

### III. Kiến trúc

Cloudinary

▲

media_files

▲

media_folders

▲

media_usages

Tương lai có thể thêm:

media_versions

media_tags

---

### IV. Các bảng

Media Domain gồm:

media_folders

media_files

media_usages

Tương lai:

media_versions

media_tags

media_tag_relations

---

### V. media_folders

Đây là Folder logic.

Không phụ thuộc Cloudinary Folder.

| Column      |
| ----------- |
| id          |
| parent_id   |
| name        |
| slug        |
| description |
| sort_order  |
| created_by  |
| updated_by  |
| created_at  |
| updated_at  |
| deleted_at  |

---

### VI. Folder Tree

Self FK

media_folders

id

↓

parent_id

Ví dụ

Images

    |

    |---- News

    |

    |---- Pages

    |

    |---- Schools

---

### VII. media_files

Đây là bảng quan trọng nhất.

| Column            |
| ----------------- |
| id                |
| folder_id         |
| storage_provider  |
| storage_key       |
| original_filename |
| mime_type         |
| extension         |
| size_bytes        |
| width             |
| height            |
| duration_seconds  |
| checksum          |
| uploaded_by       |
| created_at        |
| updated_at        |
| deleted_at        |

---

### VIII. Không lưu

Không lưu:

url

Không lưu:

cloudinary_url

Không lưu:

secure_url

---

### IX. Storage Provider

Ví dụ

cloudinary

Sau này:

s3

minio

gcs

Không hard-code.

---

### X. Storage Key

Ví dụ

news/2026/abc123.jpg

Hoặc

Cloudinary Public ID.

Đây là định danh của file trong Storage Provider.

---

### XI. URL

Không lưu URL đầy đủ.

URL được tạo bởi Service.

Ví dụ

storage_provider

+

storage_key

↓

URL

Điều này giúp đổi Storage mà không cần cập nhật Database.

---

### XII. MIME Type

Ví dụ

image/jpeg

image/png

video/mp4

application/pdf

---

### XIII. Extension

jpg

png

pdf

mp4

---

### XIV. Size

BIGINT

Đơn vị:

Bytes.

---

### XV. Width Height

Chỉ có với:

Image.

---

### XVI. Duration

Chỉ có:

Video.

Audio.

---

### XVII. Checksum

Ví dụ

SHA256.

Dùng:

- Detect Duplicate
- Verify Integrity

---

### XVIII. uploaded_by

↓

admins

---

### XIX. media_usages

Đây là bảng rất nhiều CMS không có.

Nhưng cực kỳ quan trọng.

| Column      |
| ----------- |
| id          |
| media_id    |
| entity_type |
| entity_id   |
| usage_type  |
| created_at  |

---

### XX. Ví dụ

media_id

15

↓

Được dùng bởi

Page

id=20

thumbnail

---

Hoặc

News

id=35

cover

---

### XXI. Không tạo

Không tạo:

page_images

news_images

widget_images

Dùng chung:

media_usages

---

### XXII. Entity Type

Ví dụ

page

news

widget

theme

member

---

### XXIII. Usage Type

Ví dụ

thumbnail

banner

gallery

avatar

cover

---

### XXIV. Translation

Alt Text

Caption

Description

↓

media_file_translations

Không lưu trực tiếp trong media_files.

---

### XXV. media_file_translations

| Column        |
| ------------- |
| id            |
| media_file_id |
| language_id   |
| alt_text      |
| caption       |
| description   |

---

### XXVI. Index

media_files

Index

folder_id

---

storage_key

Unique.

Checksum

Index.

---

media_usages

Index

entity_type

entity_id

---

### XXVII. Soft Delete

Có.

Không xóa cứng ngay.

---

### XXVIII. Quan hệ với Admin

uploaded_by

↓

admins

---

### XXIX. Quan hệ với Pages

Không có FK trực tiếp.

Pages chỉ lưu:

thumbnail_media_id

Hoặc Gallery dùng bảng quan hệ riêng nếu một Page có nhiều ảnh.

---

### XXX. Quan hệ với News

Giống Pages.

---

### XXXI. Quan hệ với Theme

Logo.

Favicon.

Background.

↓

Media.

---

### XXXII. Quan hệ với Members

Avatar.

↓

Media.

---

### XXXIII. API

POST /media/upload

GET /media

GET /media/{id}

DELETE /media/{id}

PUT /media/{id}

POST /media/move

---

### XXXIV. CMS

Media Manager

↓

Folder Tree

↓

Preview

↓

Search

↓

Upload

↓

Replace

↓

Crop

---

### XXXV. Checklist

Sau bài này thống nhất:

- ✅ Media là Domain độc lập.
- ✅ Không lưu URL đầy đủ.
- ✅ Dùng storage_provider + storage_key.
- ✅ Folder tách bảng.
- ✅ Metadata tách riêng.
- ✅ Translation cho Alt Text.
- ✅ Có media_usages.
- ✅ Có Checksum.
- ✅ Có Soft Delete.

---

### XXXVI. Điều chỉnh quan trọng cho dự án

Sau khi xem toàn bộ kiến trúc của bạn (Cloudinary, Widget Engine, Theme Engine, Localization...), mình đề xuất không dùng một bảng media_files cho tất cả mọi thông tin mà chia thành 3 lớp dữ liệu.

---

#### 1. Asset
media_files

Chỉ lưu:

id
folder_id
storage_provider
storage_key
mime_type
extension
size_bytes
checksum
...

---

#### 2. Metadata
media_file_translations

Lưu:

alt_text

caption

description

đa ngôn ngữ.

---

#### 3. Usage

media_usages

Lưu:

Media

↓

đang được ai sử dụng

Ví dụ:

Page

Thumbnail
News

Cover
Theme

Logo

Nhờ đó Media Manager có thể trả lời:

"Ảnh này đang được dùng ở đâu?"

và ngăn việc xóa nhầm.

---

### XXXVII. Điều chỉnh kiến trúc quan trọng (khuyến nghị)

Có một điểm mình muốn điều chỉnh so với phần trên để kiến trúc nhất quán hơn với các bài trước.

Không nên lạm dụng media_usages

Bảng:

media_usages

rất hữu ích cho thống kê và phân tích, nhưng không nên thay thế quan hệ dữ liệu chính.

Ví dụ:

**Đúng**

pages
----------
thumbnail_media_id  → media_files.id


news
----------
cover_media_id → media_files.id


members
----------
avatar_media_id → media_files.id

Đây là các FK rõ ràng, đảm bảo toàn vẹn dữ liệu và truy vấn hiệu quả.

media_usages dùng để làm gì?

Nó đóng vai trò như một bảng chỉ mục (index table) hoặc cache thống kê, ví dụ:

| media_id | entity_type | entity_id | usage_type |
| -------: | ----------- | --------: | ---------- |
|       15 | page        |        20 | thumbnail  |
|       15 | news        |        35 | cover      |
|       42 | member      |         8 | avatar     |

Bảng này có thể:

- được cập nhật tự động khi gán hoặc bỏ gán Media,
- giúp Media Manager hiển thị nhanh "ảnh này đang được sử dụng ở đâu",
- hỗ trợ kiểm tra trước khi xóa.

Không nên dựa hoàn toàn vào media_usages để xác định quan hệ giữa các Domain, vì lúc đó sẽ mất lợi thế của Foreign Key và khó đảm bảo tính nhất quán.

---

### XXXVIII. Chuẩn áp dụng cho toàn bộ hệ thống

Từ bài này trở đi, mọi Domain có sử dụng Media sẽ tuân theo quy tắc:

- Quan hệ chính: dùng Foreign Key trực tiếp (*_media_id hoặc bảng quan hệ nếu là nhiều-nhiều).
- Thông tin hiển thị: lấy từ media_files.
- Nội dung đa ngôn ngữ (alt, caption, description): lấy từ media_file_translations.
- Thống kê và tra cứu nơi sử dụng: dùng media_usages.

Kiến trúc này vừa đảm bảo toàn vẹn dữ liệu, vừa hỗ trợ tốt cho Media Manager, đồng thời vẫn đủ linh hoạt nếu sau này chuyển từ Cloudinary sang S3, MinIO hoặc một nhà cung cấp lưu trữ khác mà không phải thay đổi Database.

---

### 

---

### 