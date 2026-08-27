## Bài 061 - Theme Domain

---

### I. Mục tiêu

Theme Domain quản lý:

Theme
Design Token
Runtime Theme
Color Palette
Typography
Spacing
Radius
Shadow
Layout Preset

Không quản lý:

Widget
Page
CSS
HTML
II. Trách nhiệm
Theme

↓

Token

↓

Preset

↓

Runtime Variables
III. Kiến trúc
themes
      │
      ├─────────────┐
      │             │
      ▼             ▼
theme_settings   theme_presets
      │
      ▼
theme_variables
IV. Các bảng

Theme Domain gồm

themes

theme_settings

theme_presets

theme_variables

---

### V. themes

Aggregate Root.

| Column     |
| ---------- |
| id         |
| code       |
| name       |
| version    |
| is_default |
| status     |
| created_at |
| updated_at |


---

### VI. code

Ví dụ

default

corporate

dark

student

Không dùng:

Theme 1
VII. version

Ví dụ

1.0.0

1.2.0

Giúp rollback.

VIII. Status
draft

published

archived
IX. is_default

Chỉ có:

true

cho một Theme.

---

### X. theme_settings

Đây là bảng quan trọng nhất.

Áp dụng đúng chuẩn Key-Value.

| Column   |
| -------- |
| id       |
| theme_id |
| key      |
| value    |

Ví dụ

primary-color

↓

#0066CC
font-family

↓

Noto Sans JP
container-width

↓

1320

Không tạo:

primary_color

secondary_color

border_radius

spacing

font_size

...

---

### XI. theme_presets

Một Theme có thể có nhiều Preset.

| Column     |
| ---------- |
| id         |
| theme_id   |
| code       |
| name       |
| created_at |

Ví dụ

default

compact

comfortable

large

---

### XII. theme_variables

Cho phép override theo Preset.

| Column    |
| --------- |
| id        |
| preset_id |
| key       |
| value     |

Ví dụ

border-radius

↓

12px

---

### XIII. Design Token

Không lưu:

.btn {

color:red;

}

Đúng:

color-primary

↓

#0066cc

Frontend sẽ sinh CSS.

XIV. Color

Ví dụ

color-primary

color-secondary

color-success

color-warning

color-error

color-surface

color-background
XV. Typography

Ví dụ

font-family

font-size-base

font-size-xl

font-weight-bold

line-height
XVI. Spacing

Ví dụ

spacing-xs

spacing-sm

spacing-md

spacing-lg
XVII. Radius

Ví dụ

radius-sm

radius-md

radius-lg
XVIII. Shadow

Ví dụ

shadow-sm

shadow-md

shadow-lg
XIX. Layout

Ví dụ

container-width

sidebar-width

header-height
XX. Quan hệ với Widget

Widget chỉ sử dụng:

Token

Ví dụ

color-primary

Không lưu mã màu.

XXI. Quan hệ với Page

Page

↓

layout_code

↓

Theme quyết định cách render.

XXII. Quan hệ với Media

Theme

↓

logo_media_id

↓

media_files

Tương tự:

favicon
og_image mặc định
background mặc định

đều dùng media_files.

---

### XXIII. Quan hệ với Localization

Nếu cần logo khác theo ngôn ngữ hoặc thị trường, có thể mở rộng bằng:

theme_assets

tham chiếu đến language_id.

Không nên thêm nhiều cột vào themes.

---

### XXIV. API

GET /themes

GET /themes/default

PUT /themes/{id}

POST /themes

POST /themes/{id}/publish

---

### XXV. CMS

Theme Manager

↓

- Theme List
- Theme Editor
- Color Picker
- Typography
- Layout
- Preview
- Publish

---

### XXVI. Index

themes

Unique

code

---

theme_settings

Unique

(theme_id,key)

---

theme_variables

Unique

(preset_id,key)

---

### XXVII. Soft Delete

Không.

Dùng:

status

để quản lý.

---

### XXVIII. Checklist

Sau bài này thống nhất:

- ✅ Theme là Aggregate Root.
- ✅ Theme theo Key-Value.
- ✅ Design Token.
- ✅ Không lưu CSS.
- ✅ Runtime Styling.
- ✅ Có Preset.
- ✅ Có Version.
- ✅ Có Theme mặc định.

---

### XXIX. Điều chỉnh quan trọng

Trong Phase 01, chúng ta đã thống nhất:

theme_settings

theo mô hình Key-Value.

Đến đây mình muốn bổ sung một nguyên tắc nữa.

**Không nên để tất cả trong theme_settings**

Ví dụ

primary-color

font-size

container-width

button-radius

hero-padding

sidebar-width

...

Sau vài năm sẽ có hàng trăm key.

Khó quản lý.

Khuyến nghị

Phân nhóm key bằng namespace.

Ví dụ

color.primary

color.secondary

color.background

font.family

font.size.base

font.size.h1

spacing.md

spacing.lg

layout.container

layout.sidebar

radius.md

shadow.lg

Điều này giúp:

- dễ tìm kiếm,
- dễ validate,
- dễ export/import,
- dễ sinh CSS Variables.

---

### XXX. Runtime CSS Variables

Nuxt sẽ sinh:

:root {
  --color-primary: #0066cc;
  --color-background: #ffffff;

  --font-family: "Noto Sans JP";

  --spacing-md:16px;

  --radius-md:8px;
}

Toàn bộ dữ liệu lấy từ:

theme_settings

Không có giá trị nào bị hard-code trong CSS.

---

### XXXI. Theme Asset

Ngoài Design Token, Theme thường cần quản lý tài nguyên chung.

Khuyến nghị thêm:

theme_assets

| Column        |
| ------------- |
| id            |
| theme_id      |
| asset_type    |
| media_file_id |

Ví dụ:

| asset_type       |
| ---------------- |
| logo             |
| favicon          |
| og_image         |
| login_background |

Điều này tốt hơn việc thêm các cột:

logo_media_id

favicon_media_id

vào bảng themes.

---

### XXXII. Theme Preset và Theme

Cần phân biệt rõ:

**Theme**

Ví dụ

Corporate

**Preset**

Light

Dark

Compact

Như vậy:

Corporate
        │
        ├── Light
        ├── Dark
        └── Compact

Một Theme có thể có nhiều Preset.

---

### XXXIII. Kiến trúc cuối cùng

themes
│
├── theme_settings
│
├── theme_presets
│       │
│       └── theme_variables
│
├── theme_assets
│
└── Runtime CSS Variables
          │
          ▼
      Nuxt Theme Engine

---

### XXXIV. Điều chỉnh cuối cùng cho toàn bộ kiến trúc

Sau khi hoàn thành Theme Domain, kiến trúc của Theme Engine sẽ thống nhất như sau:

- themes là Aggregate Root.
- theme_settings lưu Design Token theo mô hình Key-Value + Namespace.
- theme_presets cho phép tạo nhiều biến thể của cùng một Theme.
- theme_variables ghi đè (override) các Token theo từng Preset.
- theme_assets quản lý logo, favicon, ảnh mặc định... thông qua media_files.
- Frontend (Nuxt) chịu trách nhiệm chuyển các Token thành CSS Variables và render giao diện.

Nhờ cách thiết kế này, hệ thống của bạn sẽ:

- hỗ trợ nhiều Theme,
- hỗ trợ Dark/Light Mode,
- thay đổi giao diện mà không cần sửa code,
- dễ export/import Theme,
- và vẫn giữ đúng nguyên tắc xuyên suốt từ Phase 01: Database chỉ lưu dữ liệu, Frontend chịu trách nhiệm render.

---