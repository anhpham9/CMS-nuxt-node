## Bài 045 — Master Data Design

---

### I. Mục tiêu

Sau bài này chúng ta thống nhất:

Master Data là gì.
Phân biệt Master Data và Transaction Data.
Khi nào tạo bảng Master.
Khi nào không nên tạo.
Chuẩn thiết kế Master Data cho toàn bộ CMS.

---

### II. Master Data là gì?

Master Data là dữ liệu:

ít thay đổi
được nhiều module sử dụng
làm dữ liệu tham chiếu
có vòng đời rất dài

Ví dụ:

Languages

Countries

Roles

Permissions

Themes

Currencies

---

### III. Transaction Data là gì?

Là dữ liệu phát sinh hằng ngày.

Ví dụ:

News

Pages

Contacts

Users

Documents

Audit Logs

Số lượng bản ghi tăng liên tục.

---

### IV. So sánh

| Master Data     | Transaction Data          |
| --------------- | ------------------------- |
| Ít thay đổi     | Thay đổi liên tục         |
| Ít bản ghi      | Có thể hàng triệu bản ghi |
| Được tham chiếu | Phát sinh nghiệp vụ       |
| Có thể Seed     | Người dùng tạo            |


---

### V. Các Master Data của dự án

Ngay từ đầu, hệ thống nên có:

languages

roles

permissions

themes

countries

provinces

currencies

timezones

---

### VI. Master Data phải có code

Ví dụ:

languages

| id | code | name       |
| -- | ---- | ---------- |
| 1  | vi   | Tiếng Việt |
| 2  | ja   | 日本語        |


Không dùng name để tham chiếu.

Luôn dùng:

code

---

### VII. Vì sao dùng code?

Ví dụ:

Japanese

sau này đổi thành

日本語

Nếu hệ thống tham chiếu theo name sẽ hỏng.

code phải ổn định.

---

### VIII. Chuẩn của code

Khuyến nghị:

lower_snake_case

Ví dụ:

vi

ja

super_admin

content_editor

dark_theme

---

### IX. Master Data nên có Soft Delete?

Thông thường:

Không.

Ví dụ:

languages

Không nên xóa.

Chỉ:

is_active

---

### X. Master Data nên có is_active

Ví dụ:

languages

| code | active |
| ---- | ------ |
| vi   | true   |
| ja   | true   |
| en   | false  |

Không cần xóa.

---

### XI. Master Data có cần sort_order?

Có.

Ví dụ:

languages
Tiếng Việt

日本語

English

Thứ tự hiển thị nên quản lý được.

---

### XII. Master Data có Translation?

Có.

Ví dụ:

countries

Tên quốc gia cần đa ngôn ngữ.

---

### XIII. Master Data có Workflow?

Không.

Ví dụ:

roles

Không cần quy trình duyệt.

---

### XIV. Master Data có Audit?

Có.

Nếu CMS cho phép chỉnh sửa.

---

### XV. Master Data có Version?

Thông thường:

Không.

---

### XVI. Có nên dùng ENUM thay Master Table?

Không.

Ví dụ:

Sai:

status ENUM(...)

Đúng:

status

↓

VARCHAR

+

Backend Validation

hoặc

Dictionary Table

---

### XVII. Có nên tạo bảng cho mọi danh mục?

Không.

Ví dụ:

Gender

Chỉ có:

Male

Female

Other

Không cần tạo:

genders

Có thể:

Backend Constant.

---

### XVIII. Khi nào nên tạo Master Table?

Nếu:

nhiều module dùng
Admin cần chỉnh
có Translation
có thể mở rộng

↓

Tạo bảng.

---

### XIX. Ví dụ

Nên tạo:

languages

countries

themes

roles

Không nên:

yes_no

gender

boolean_values

---

### XX. Master Data có FK không?

Có.

Ví dụ:

users.language_id

↓

languages.id

---

### XXI. Master Data có UNIQUE?

Có.

Ví dụ:

code

↓

UNIQUE

---

### XXII. Master Data có Index?

Có.

Index:

code

sort_order

is_active

Theo nhu cầu truy vấn.

---

### XXIII. Master Data có Seed?

Có.

Ví dụ:

languages

↓

vi

ja

Được seed ngay sau Migration.

---

### XXIV. Có cho phép Admin sửa code?

Không.

Sau khi tạo:

code

nên xem như bất biến.

Admin chỉ sửa:

name
sort_order
is_active

---

### XXV. Thiết kế chuẩn

Ví dụ:

languages

| Cột         |
| ----------- |
| id          |
| code        |
| name        |
| native_name |
| is_default  |
| is_active   |
| sort_order  |
| created_at  |
| updated_at  |


---

### XXVI. Master Data và Localization

Ví dụ:

countries

Không lưu:

Japan

trực tiếp.

Nên:

countries

↓

country_translations

---

### XXVII. Master Data và Cache

Master Data thay đổi rất ít.

Khuyến nghị:

Cache:

Redis (sau này nếu có)
Memory Cache
HTTP Cache

---

### XXVIII. Không Hard-code

Sai:

if(role==="admin")

Đúng:

role.code

Hoặc dùng hằng số tập trung nếu đó là giá trị hệ thống bất biến (ví dụ SUPER_ADMIN).

---

### XXIX. Checklist

Sau bài này thống nhất:

✅ Master Data ít thay đổi.
✅ Có code duy nhất.
✅ code không được sửa.
✅ Có is_active.
✅ Có sort_order khi cần hiển thị.
✅ Có Seed.
✅ Không dùng ENUM thay thế.
✅ Chỉ tạo Master Table khi thực sự cần.

---

### XXX. Điều chỉnh quan trọng cho dự án của bạn

Sau khi xem toàn bộ kiến trúc CMS, mình đề xuất chia Master Data thành 3 cấp, thay vì chỉ một loại.

### Level 1 – System Master

Ít thay đổi, ảnh hưởng toàn hệ thống.

Ví dụ:

languages
roles
permissions
themes

Đặc điểm:

Seed ngay từ đầu.
Chỉ Super Admin quản lý.
code bất biến.


### Level 2 – Business Master

Phục vụ nghiệp vụ của website.

Ví dụ:

service_categories
news_categories
document_types
contact_types

Đặc điểm:

Có thể được Admin thêm mới.
Có Translation.
Có sort_order.
Có is_active.


### Level 3 – Reference Master

Dữ liệu tham chiếu từ bên ngoài hoặc chuẩn quốc tế.

Ví dụ:

countries
currencies
timezones

Đặc điểm:

Chủ yếu được seed.
Rất ít thay đổi.
Có thể cập nhật theo chuẩn quốc tế khi cần.

---

### Tổng kết

Sau 45 bài đầu tiên của Phase 03, chúng ta đã hoàn thiện gần như toàn bộ Database Foundation:

Quy tắc thiết kế Database.
Naming Convention.
BIGINT Strategy.
Common Columns.
Audit & Soft Delete.
Foreign Key.
Migration.
Index.
Constraint.
Data Types.
Table Classification.
Master Data.

Đây là nền móng để bước sang các bài tiếp theo, nơi chúng ta sẽ bắt đầu thiết kế chi tiết các Domain Database (Admin, Member, CMS Content, Media, Theme, Workflow...) dựa trên cùng một bộ tiêu chuẩn thống nhất.

---