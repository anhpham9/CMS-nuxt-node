## Bài 059 - Menu Domain

---

### I. Mục tiêu

Menu Domain quản lý:

Menu
Menu Item
Menu Tree
Navigation
Mega Menu
Internal Link
External Link
Menu Translation

Không quản lý:

Pages
News
Widgets
Theme
II. Trách nhiệm
Menu

↓

Menu Item

↓

Navigation

↓

Hierarchy
III. Kiến trúc
menus
    │
    ├──────────────┐
    │              │
    ▼              ▼
menu_items    menu_translations
    │
    ▼
menu_item_translations

    │
    ▼
page/news/custom links
IV. Các bảng

Menu Domain gồm

menus

menu_translations

menu_items

menu_item_translations

Tương lai

menu_item_permissions

menu_item_icons

---

### V. menus

Đây là Aggregate Root.

| Column     |
| ---------- |
| id         |
| code       |
| menu_type  |
| status     |
| created_at |
| updated_at |
| deleted_at |

---

### VI. code

Ví dụ

main

footer

mobile

admin-sidebar

Không dùng:

Header Menu

Code phải ổn định.

VII. menu_type

Ví dụ

website

member

admin

Một CMS có thể có nhiều hệ menu.

---

### VIII. menu_translations

Tên menu cũng hỗ trợ đa ngôn ngữ.

| Column      |
| ----------- |
| id          |
| menu_id     |
| language_id |
| name        |

Ví dụ

Main Menu

↓

メインメニュー

---

### IX. menu_items

Đây là bảng quan trọng nhất.

| Column       |
| ------------ |
| id           |
| menu_id      |
| parent_id    |
| item_type    |
| target_type  |
| target_id    |
| external_url |
| icon         |
| css_class    |
| badge        |
| target       |
| sort_order   |
| is_visible   |
| created_at   |
| updated_at   |

---

### X. parent_id

Self FK.

Ví dụ

Du học Nhật

    |

    |---- Điều kiện

    |

    |---- Visa

    |

    |---- Học phí
XI. item_type

Khuyến nghị

internal

external

separator

heading
XII. target_type

Quan trọng.

Ví dụ

page

news_category

news

school

faq

contact

custom

Không chỉ Page.

XIII. target_id

Ví dụ

page

↓

57

Không cần nhiều FK.

Dùng kết hợp

target_type

+

target_id

Đây là một dạng polymorphic association, rất phù hợp cho Menu vì một mục menu có thể trỏ đến nhiều loại tài nguyên khác nhau.

XIV. external_url

Chỉ dùng khi:

item_type

↓

external

Ví dụ

https://mext.go.jp
XV. icon

Không lưu HTML.

Ví dụ

fa-home

mdi-school

heroicons-user

Frontend quyết định cách render.

---

### XVI. badge

Ví dụ

NEW

HOT

2026
XVII. target

HTML Target

Ví dụ

_self

_blank
XVIII. is_visible

Cho phép:

Ẩn menu

Không cần xóa.

---

### XIX. menu_item_translations

| Column       |
| ------------ |
| id           |
| menu_item_id |
| language_id  |
| title        |

Không lưu:

title_vi

title_ja

---

### XX. Không lưu URL

Sai

/about

/visa

Nếu là Internal Link.

Đúng

page

↓

id

Router sẽ sinh URL theo ngôn ngữ.

XXI. Quan hệ với Pages
menu_items

↓

target_type

↓

page

↓

target_id
XXII. Quan hệ với News

Giống.

news

news_category
XXIII. Quan hệ với Localization
menu_item_translations

↓

languages
XXIV. Quan hệ với Theme

Theme chỉ quyết định:

Style
Animation
Dropdown

Không quản lý dữ liệu Menu.

XXV. API
GET /menus

GET /menus/{code}

POST /menus

PUT /menus

DELETE /menus

POST /menu-items

PUT /menu-items

DELETE /menu-items
XXVI. CMS

Menu Builder gồm:

Menu List
Drag & Drop
Tree View
Internal Link Picker
External Link
Translation
Preview
XXVII. Index

menus

Unique

code

menu_items

Index

menu_id

parent_id

sort_order

menu_item_translations

Unique

(menu_item_id, language_id)

---

### XXVIII. Soft Delete

Chỉ

menus

Menu Item không cần Soft Delete.

Xóa Menu sẽ xóa toàn bộ Item theo giao dịch (transaction) hoặc đánh dấu xóa theo nghiệp vụ.

---

### XXIX. Checklist

Sau bài này thống nhất:

- ✅ Menu là Aggregate Root.
- ✅ Tree dùng parent_id.
- ✅ Translation riêng.
- ✅ Internal Link không lưu URL.
- ✅ Hỗ trợ External Link.
- ✅ Hỗ trợ Mega Menu.
- ✅ Hỗ trợ nhiều Menu.
- ✅ Dùng target_type + target_id.
- ✅ Drag & Drop bằng sort_order.

---

### XXX. Điều chỉnh quan trọng cho dự án

Đối với website du học Nhật của bạn, mình khuyến nghị không chỉ có một loại Menu.

Nên phân chia rõ:

| Menu Code       | Mục đích       |
| --------------- | -------------- |
| `main`          | Header Desktop |
| `mobile`        | Menu Mobile    |
| `footer`        | Footer         |
| `member`        | Member Portal  |
| `admin-sidebar` | Sidebar CMS    |
| `admin-topbar`  | Thanh trên CMS |

Tất cả đều dùng chung Domain, chỉ khác code.

---

### XXXI. Bổ sung hỗ trợ Mega Menu

Thay vì chỉ có:

parent_id

nên bổ sung:

| Column       | Ý nghĩa                 |
| ------------ | ----------------------- |
| menu_layout  | `normal`, `mega`        |
| column_count | Số cột                  |
| group_title  | Tiêu đề nhóm (tùy chọn) |

Ví dụ:

Du học Nhật
│
├── Học tập
│      ├── Trường Nhật ngữ
│      ├── Đại học
│
├── Hồ sơ
│      ├── Visa
│      ├── Chi phí

Điều này sẽ giúp frontend render Mega Menu mà không cần hard-code.

---

### XXXII. Kiến trúc hoàn chỉnh

menus
│
├── menu_translations
│
└── menu_items
        │
        ├── menu_item_translations
        │
        ├── target_type
        ├── target_id
        │
        ├── page
        ├── news
        ├── news_category
        ├── school
        ├── faq
        └── external_url

---

### XXXIII. Điều chỉnh kiến trúc (khuyến nghị)

Có một điểm mình khuyến nghị thay đổi để phù hợp với các nguyên tắc chúng ta đã thống nhất ở các bài trước.

Không lưu icon, badge, css_class trực tiếp trong menu_items

Các thuộc tính này mang tính trình bày (presentation) hơn là dữ liệu nghiệp vụ.

Thay vào đó, nên tạo một bảng cấu hình giao diện:

menu_item_styles

Ví dụ:

| Column                    |
| ------------------------- |
| id                        |
| menu_item_id              |
| icon                      |
| badge                     |
| css_class                 |
| css_id                    |
| custom_attributes (JSONB) |

Lợi ích:

- Tách dữ liệu nghiệp vụ khỏi dữ liệu giao diện.
- Dễ thay đổi Theme mà không ảnh hưởng cấu trúc Menu.
- Có thể mở rộng thêm animation, icon library, màu sắc... mà không phải sửa bảng menu_items.

---

### XXXIV. Kiến trúc cuối cùng của Menu Domain

Sau khi kết hợp với các Phase trước, Menu Domain sẽ có cấu trúc:

menus
│
├── menu_translations
│
├── menu_items
│       │
│       ├── menu_item_translations
│       ├── menu_item_styles
│       │
│       └── target_type + target_id
│
├── pages
├── news
├── news_categories
├── schools
└── faqs

Kiến trúc này đáp ứng tốt các yêu cầu của dự án:

Website đa ngôn ngữ (Việt / Nhật).
Header, Footer, Mobile Menu.
Admin Sidebar riêng.
Mega Menu.
Internal Link và External Link.
Kéo thả sắp xếp.
Dễ mở rộng thêm các loại nội dung mới mà không cần thay đổi thiết kế cơ sở dữ liệu.

---