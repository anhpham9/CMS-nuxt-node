## Bài 027 - Frontend Localization

### I. Mục tiêu

Sau bài này chúng ta sẽ thống nhất toàn bộ kiến trúc đa ngôn ngữ phía Frontend (Nuxt 4):

Routing
State
API
UI
Components
Theme
SEO
Member
Admin
II. Kiến trúc Frontend

Frontend gồm ba khu vực độc lập:

Public Site

Member Portal

Admin CMS

Trong đó

Public

↓

đa ngôn ngữ.

Member

↓

đa ngôn ngữ.

Admin

↓

có thể chỉ cần một ngôn ngữ (ví dụ tiếng Nhật) ở giai đoạn đầu.

Sau này nếu cần có thể dịch Admin CMS.

III. Cấu trúc thư mục
frontend/

app/

components/

composables/

layouts/

middleware/

pages/

plugins/

stores/

utils/

i18n/

Trong Phase này chỉ thiết kế kiến trúc.

IV. i18n Folder

Đề xuất

i18n/

languages.ts

messages/

vi.ts

ja.ts

en.ts

Lưu ý:

Đây chỉ chứa các chuỗi giao diện cố định (UI Text).

Không chứa nội dung CMS.

Ví dụ

Login

Save

Delete

Cancel

Search
V. Không dùng i18n cho Content

Sai

About

News

Service

đưa vào

vi.json
ja.json

Không.

Nội dung này phải lấy từ API.

VI. Phân biệt hai loại Translation
UI Translation

Ví dụ

Login

Save

Delete

↓

Nuxt i18n

Content Translation

Ví dụ

About Company

News

Service

Contact

↓

Database

↓

REST API

Đây là nguyên tắc rất quan trọng.

---

### VII. Language Store

Pinia

Language Store

Quản lý

Current Language

Available Languages

Default Language

Không lưu Content.

VIII. Store chỉ lưu trạng thái

Ví dụ

currentLanguage

↓

ja

Không lưu

About Content

Content lấy từ API.

IX. Composable

Tạo

useLanguage()

Nhiệm vụ

đổi ngôn ngữ
đọc ngôn ngữ
lấy locale
lưu cookie
X. API

Mọi API Public

đều truyền

?lang=ja

Ví dụ

/api/public/news

?lang=ja

Không hardcode.

XI. Nuxt Plugin

Tạo

plugins/language.client.ts

Plugin sẽ

đọc cookie
đọc localStorage
khởi tạo Language Store
XII. Cookie

Ví dụ

language=ja

Lưu

365 ngày.

XIII. Member

Nếu Member login

↓

Có

preferred_language

↓

Ưu tiên

Database.

Nếu chưa login

↓

Cookie.

XIV. Layout

Public Layout

↓

Language Switcher.

Admin Layout

↓

Không cần.

Member Layout

↓

Language Switcher.

XV. Language Switcher

Ví dụ

日本語

Tiếng Việt

English

↓

Click

↓

Store

↓

API

↓

Reload Content.

Không reload toàn bộ website.

XVI. Không reload Page

Sai

window.location.reload()

Đúng

changeLanguage()

↓

call API

↓

render

---

### XVII. Components

Ví dụ

News Card

↓

không biết

JA

VI

EN.

↓

Chỉ nhận

title

content

Component không xử lý Translation.

XVIII. Theme

Theme

↓

không phụ thuộc

Language.

Hai hệ thống tách biệt.

XIX. Menu

Menu

↓

API

↓

Translation.

Không hardcode.

XX. Breadcrumb

Breadcrumb

↓

API.

XXI. Dynamic Pages

Ví dụ

/about

/news

/service

↓

slug

↓

API.

Không hardcode tiêu đề.

XXII. Loading

Khi đổi ngôn ngữ

↓

Skeleton.

Không để màn hình trắng.

XXIII. Error

Nếu API lỗi

↓

Hiện

Không tải được nội dung.

Không crash.

XXIV. Cache

Có thể cache

page + language

Ví dụ

about_ja

about_vi

Không cache chung.

XXV. Pinia

Không lưu

toàn bộ website.

Chỉ lưu

currentLanguage
availableLanguages

Content dùng useAsyncData().

---

### XXVI. SSR

Nuxt SSR

↓

Server đọc

Cookie.

↓

Render đúng Language.

Không nhấp nháy (Flash).

XXVII. SEO

Frontend

không tự tạo

SEO.

↓

API trả về

seo_title

seo_description

seo_keywords

↓

useSeoMeta()

XXVIII. Routing

Kiến trúc đã thống nhất ở bài 024.

Frontend chỉ đọc

currentLanguage

↓

Tạo URL.

XXIX. Tổng thể
Language Store
        │
        ▼
Language Plugin
        │
        ▼
API (?lang=ja)
        │
        ▼
Database Translation
        │
        ▼
Vue Components

---

### XXX. Checklist

Sau bài này chúng ta thống nhất:

✅ UI Translation và Content Translation là hai hệ thống riêng biệt.

✅ Pinia chỉ quản lý trạng thái ngôn ngữ.

✅ Nội dung luôn lấy từ REST API.

✅ Component không biết đang dùng ngôn ngữ nào.

✅ Language Switcher chỉ đổi Store và gọi lại API.

✅ Không reload toàn bộ trang khi đổi ngôn ngữ.

✅ SSR render đúng ngôn ngữ ngay từ đầu.

---

### Có một điểm mình muốn điều chỉnh so với roadmap ban đầu

Qua quá trình thiết kế, mình thấy Bài 031 nên đổi tên một chút để phản ánh đúng nội dung hơn.

Thay vì:

031-fallback-cache-strategy.md

mình đề xuất:

031-fallback-resolution-cache-strategy.md

vì bài đó sẽ bao gồm 3 phần liên quan chặt chẽ với nhau:

- Fallback Strategy
- Translation Resolution
- Cache Strategy

Ba nội dung này thực tế luôn đi cùng nhau trong các CMS lớn (Drupal, Sitecore, Adobe Experience Manager...), nên gộp thành một bài sẽ logic và tránh lặp lại. Đây là thay đổi duy nhất mình đề xuất so với roadmap ban đầu, còn các bài 027–030 vẫn giữ nguyên như đã thống nhất.

---