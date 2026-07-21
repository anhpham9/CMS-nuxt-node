## Bài 011 - Media Manager (File Manager)

**Mục tiêu**

Không upload ảnh kiểu

```Bash
<input type=file>

```

rồi lưu path.

Mà phải có Media Library.

Giống WordPress.

Giống Shopify.

Giống Strapi.

---

### Kiến trúc

```Bash
Nuxt CMS

↓

Media Manager

↓

Express API

↓

Cloudinary / S3

↓

PostgreSQL
```

---

### Database

**media_folders**

| field      | type      |
| ---------- | --------- |
| id         | BIGINT PK |
| parent_id  | BIGINT    |
| name       | varchar   |
| slug       | varchar   |
| sort_order | int       |
| created_by | BIGINT    |
| created_at | timestamp |

---

Ví dụ

```Bash
Images

Videos

Documents

Banners

Schools

News

Users
```

---

Có thể lồng nhau

```Bash
Images

└── News

└── Schools

└── Services
```

---

**media_files**

| field          | type      |
| -------------- | --------- |
| id             | BIGINT PK |
| folder_id      | BIGINT    |
| filename       | varchar   |
| original_name  | varchar   |
| mime_type      | varchar   |
| extension      | varchar   |
| size           | bigint    |
| width          | int       |
| height         | int       |
| duration       | int       |
| storage_driver | varchar   |
| storage_path   | text      |
| public_url     | text      |
| checksum       | varchar   |
| alt_text       | varchar   |
| title          | varchar   |
| description    | text      |
| is_public      | boolean   |
| created_by     | BIGINT    |
| created_at     | timestamp |

---

Đây là bảng quan trọng nhất.

```Bash
news

featured_image_id
```

↓

FK

↓

media_files.id

---

Tương tự

```Bash
admins.avatar_id

↓

media_files.id
```

Toàn hệ thống dùng chung.

---

**Storage Driver**

Một bảng có thể dùng nhiều nơi lưu.

```Bash
LOCAL
Cloudinary
AWS S3
MinIO
Azure Blob
Google Cloud Storage
```

Sau này chỉ đổi driver.

Không sửa code business.

---

**Media Service**

```Bash
Upload

↓

Validate

↓

Resize

↓

Compress

↓

Virus Scan (tuỳ chọn)

↓

Upload

↓

Save DB

↓

Return JSON
```

---

**Upload Flow**

```Bash
Nuxt

↓

POST

/api/media

↓

Express

↓

multer

↓

MediaService

↓

Cloudinary

↓

PostgreSQL
```

---

**Thumbnail**

Cloudinary tự sinh.

Ví dụ

```Bash
image/upload/w_300
```

---

**Metadata**

Mỗi ảnh nên có

```Bash
Title

Alt

Description

Copyright

Photographer

Keywords
```

Điều này cực kỳ tốt cho SEO và khả năng tái sử dụng.


---

**Version**

Có thể thay ảnh

```Bash
Logo.png
```

↓

```Bash
Logo_v2.png
```

↓

Rollback.

---

**Duplicate DetectionR**

Tính

```Bash
SHA256
```

Nếu checksum giống nhau

↓

Không upload.

↓

Reuse.

Tiết kiệm dung lượng.

---

**Tag**

Ví dụ

```Bash
banner

homepage

news

japan

school

marketing
```

Sau này tìm rất nhanh.

---

**Search**

Theo

```Bash
Tên

Tag

Loại file

Người upload

Ngày upload

Kích thước

Folder
```

---

**Trash**

Không xóa ngay.

```Bash
Delete

↓

Trash

↓

30 ngày

↓

Cron

↓

Delete thật

```

---

**Permission**

Marketing

```Bash
Upload

Delete

Rename
```

Editor

```Bash
Upload

Không delete
```

Viewer

```Bash
Read only
```

---

**Admin UI**

Media

```Bash
+ Upload

+ Folder

Search

Sort

Filter
```

Hiển thị

```Bash
□ □ □ □

□ □ □ □

□ □ □ □
```

Click

↓

Preview

---

**Preview**

Ảnh

↓

Zoom

---

Video

↓

Play

---

PDF

↓

Embed Viewer

---

Word

↓

Download

---

**Bulk Action**

```Bash
Delete

Move

Copy

Download

Compress

Tag
```

---

### Folder Structure

```Bash
backend/
├── modules/
│   └── media/
│       ├── controllers/
│       ├── services/
│       ├── repositories/
│       ├── validators/
│       ├── routes/
│       ├── storage/
│       │   ├── cloudinary.driver.ts
│       │   ├── s3.driver.ts
│       │   ├── local.driver.ts
│       │   └── storage.factory.ts
│       └── media.module.ts
```

Điểm mình bổ sung so với nhiều hướng dẫn là tách lớp Storage Driver. Business logic chỉ gọi StorageService, còn việc lưu lên Cloudinary, S3 hay Local sẽ do driver tương ứng đảm nhiệm. Khi đổi nhà cung cấp lưu trữ, gần như không phải sửa các controller hay service khác.

---