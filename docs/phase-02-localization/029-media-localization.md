## Bài 029 - Media Localization

### I. Mục tiêu

Sau bài này sẽ thống nhất:

Media có cần dịch không
File dùng chung hay riêng
Database thiết kế thế nào
API
Cloudinary
SEO Image
CMS
II. Media có phải Translation không?

Câu trả lời là

Có và Không.

Có 2 loại media.

Loại 1

Media dùng chung

Ví dụ

Logo trường

Ảnh trường

Ảnh giáo viên

Ảnh ký túc xá

Không phụ thuộc ngôn ngữ.

Loại 2

Media theo ngôn ngữ

Ví dụ

Banner có chữ Nhật

Banner có chữ Việt

PDF hướng dẫn

Brochure

Catalogue

Video phụ đề

Phụ thuộc ngôn ngữ.

III. Không duplicate File

Sai

ja/

logo.png

vi/

logo.png

en/

logo.png

Ba file giống hệt nhau.

Không nên.

Đúng

Một file.

↓

Được nhiều Translation sử dụng.

IV. Media Database

Chúng ta đã có

media

Ví dụ

| id  | file_name  |
| --- | ---------- |
| 100 | school.jpg |

Đây là file vật lý.

Không biết ngôn ngữ.

---

### V. Translation

Nếu media cần dịch

↓

không tạo

media_vi

media_en

Nên tạo

media_translations
VI. Cấu trúc
media

↓

File.

media_translations

↓

Tên

↓

Alt

↓

Caption

↓

Description

↓

Language.

Ví dụ

| id | media_id | language_id | alt |
| -- | -------- | ----------- | --- |
| 1  | 100      | 1           | 学校  |
| 2  | 100      |2            | Trường học  |

---

### VII. Không dịch File

Sai

school-ja.jpg

school-vi.jpg

nếu chỉ khác ALT.

Đúng

Một file.

↓

Alt khác.

VIII. Khi nào tạo File mới?

Ví dụ

Banner

Japanese

↓

Có chữ Nhật.

Vietnamese

↓

Có chữ Việt.

↓

Đây là

hai file khác nhau.

IX. Database

Lúc này

media

sẽ có

hai record.

Ví dụ

| id  | file          |
| --- | ------------- |
| 100 | banner-ja.png |
|101  | banner-vi.png |

Không dùng Translation.

---

### X. Quy tắc

Nếu

Pixel khác

↓

File khác.

Nếu

Pixel giống

↓

Translation.

Đây là quy tắc của dự án.

XI. Cloudinary

Cloudinary

chỉ lưu

File.

Không lưu

Translation.

Translation

↓

PostgreSQL.

XII. SEO Image

Image

↓

ALT

↓

Translation.

Ví dụ

Japanese

日本語学校

Vietnamese

Trường Nhật ngữ
XIII. Caption

Caption

↓

Translation.

Description

↓

Translation.

Không dùng chung.

XIV. Filename

Không cần đổi.

Ví dụ

school.jpg

↓

mọi Language.

Filename

không ảnh hưởng SEO.

XV. Video

Video

↓

Không dịch.

Subtitle

↓

Translation.

XVI. PDF

PDF

↓

Có hai trường hợp.

Trường hợp 1

PDF giống nhau.

↓

Một file.

Trường hợp 2

PDF tiếng Nhật

↓

PDF tiếng Việt.

↓

Hai file.

XVII. Download

CMS

↓

Language

↓

File.

Ví dụ

Japanese PDF

Vietnamese PDF
XVIII. Gallery

Gallery

↓

Ảnh dùng chung.

Caption

↓

Translation.

XIX. Thumbnail

Thumbnail

Nếu

không có chữ

↓

dùng chung.

Nếu

có chữ

↓

tách File.

XX. Icon

SVG

↓

không dịch.

Label

↓

Translation.

XXI. CMS

Media Detail

File

Information

Translations

Usage

Tab

Translation

↓

Alt

↓

Caption

↓

Description.

XXII. Usage

CMS phải biết

File đang được dùng ở đâu.

Ví dụ

News

About

Services

Widgets

Không được xóa nếu đang dùng.

---

### XXIII. API

Ví dụ

{
    "url":"...",

    "alt":"...",

    "caption":"...",

    "description":"..."
}

Frontend

không cần biết Translation.

XXIV. Frontend

Image Component

↓

chỉ nhận

url

alt

Không query Translation.

XXV. Repository
Media Repository

↓

Media Translation Repository

Không gộp.

XXVI. Kiến trúc
Cloudinary
      │
      ▼
media
      │
      ▼
media_translations
      │
      ▼
Public API
      │
      ▼
Nuxt
XXVII. Không lưu Caption trong Cloudinary

Cloudinary

↓

Asset.

Database

↓

Business Data.

Tách biệt.

XXVIII. Không nhúng Translation vào JSON

Sai

{
    "alt":{

        "ja":"学校",

        "vi":"Trường"
    }
}

Đúng

API chỉ trả

{
    "alt":"Trường"
}

---

### XXIX. Media Folder

Cloudinary nên tổ chức như sau:

public/

    news/

    pages/

    services/

    schools/

member/

    avatars/

    uploads/

admin/

system/

theme/

Không cần tạo thư mục theo ngôn ngữ (ja, vi, en) vì việc phân biệt ngôn ngữ được xử lý ở Database hoặc bằng asset riêng khi thực sự cần.

---

### XXX. Checklist

Sau bài này toàn bộ hệ thống thống nhất:

- ✅ File vật lý và Translation là hai khái niệm khác nhau.
- ✅ Chỉ tạo file mới khi nội dung hình ảnh (pixel) khác nhau.
- ✅ Nếu chỉ khác ALT, Caption, Description thì dùng media_translations.
- ✅ Cloudinary chỉ quản lý asset, không lưu dữ liệu dịch.
- ✅ ALT, Caption, Description được lưu trong PostgreSQL.
- ✅ API chỉ trả dữ liệu của ngôn ngữ đang yêu cầu.
- ✅ CMS có tab Translation riêng cho Media.
- ✅ Media Manager hiển thị nơi sử dụng (Usage) trước khi cho phép xóa.
- ✅ Cấu trúc thư mục Cloudinary không phụ thuộc vào ngôn ngữ.

---

### Điều chỉnh để phù hợp với kiến trúc CMS của bạn

Sau khi xem lại toàn bộ các bài từ Theme Engine, Media Manager, Widget Engine và Localization, mình đề xuất không tạo bảng media_translations ngay từ đầu.

Thay vào đó:

Các trường ALT, Caption, Description nên được đặt trực tiếp trong từng bảng *_translations đang sử dụng media, ví dụ:
page_translations.hero_image_alt
news_translations.thumbnail_alt
service_translations.banner_alt

Lý do:

ALT và Caption thường phụ thuộc vào ngữ cảnh sử dụng, không phải bản thân file.
Một ảnh school.jpg có thể được dùng:
ở trang Giới thiệu với ALT là "Toàn cảnh trường ABC",
ở bài Tin tức với ALT là "Lễ khai giảng năm 2027".

Nếu ALT nằm trong media_translations thì một file chỉ có một ALT cho mỗi ngôn ngữ, điều này không phản ánh đúng ngữ cảnh và làm giảm chất lượng SEO.

Vì vậy, với kiến trúc CMS mà bạn đang xây dựng, mình khuyến nghị:

Media chỉ lưu thông tin asset (Cloudinary ID, URL, MIME type, kích thước...).
Translation của nội dung (bao gồm ALT, Caption nếu mang tính ngữ cảnh) nằm trong các bảng *_translations.
Chỉ cân nhắc media_translations nếu sau này bạn có yêu cầu quản lý thư viện media độc lập với metadata cố định cho từng ngôn ngữ (ví dụ thư viện ảnh stock dùng lại trên nhiều website). Đây là kiến trúc linh hoạt và gần với cách các Enterprise CMS hiện đại triển khai.

---