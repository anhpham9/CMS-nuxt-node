## Bài 038 — Foreign Key Design Standard

---

### I. Mục tiêu

Sau bài này chúng ta sẽ thống nhất:

- Cách thiết kế Foreign Key.
- Khi nào bắt buộc dùng FK.
- Khi nào không nên dùng FK.
- Quy tắc ON DELETE.
- Quy tắc ON UPDATE.
- Chuẩn đặt tên.
- Chuẩn Index.

---

### II. Foreign Key là gì?

Foreign Key (FK) đảm bảo rằng giá trị tham chiếu luôn tồn tại.

Ví dụ:

news

category_id

↓

tham chiếu

categories

id

Database sẽ đảm bảo:

news.category_id

↓

luôn tồn tại trong

categories.id
III. Không lưu quan hệ bằng text

Sai:

news

category_name

=

"Du học Nhật"

Đúng:

news

category_id = 15
IV. Kiểu dữ liệu phải giống nhau

Primary Key:

id BIGINT

Foreign Key:

category_id BIGINT

Không được:

id BIGINT

category_id INTEGER

---

### V. FK luôn tham chiếu Primary Key

Chuẩn:

pages.id

Không tham chiếu:

pages.slug

pages.code

pages.title

trừ trường hợp đặc biệt.

VI. Tên Foreign Key

Theo chuẩn đã thống nhất:

page_id

category_id

language_id

media_id

theme_id

Không dùng:

fk_page

page

id_page

pageId
VII. Mỗi Foreign Key có một ý nghĩa

Ví dụ:

pages

thumbnail_media_id

banner_media_id

Hai FK khác nhau.

Không dùng:

media_id

cho cả hai mục đích.

VIII. FK phải được Index

Ví dụ:

news.category_id

↓

luôn có:

INDEX

Nếu không:

JOIN sẽ chậm.

Ví dụ:

CREATE INDEX idx_news_category_id
ON news(category_id);
IX. Quy tắc ON UPDATE

Chuẩn của dự án:

ON UPDATE RESTRICT

Hoặc:

NO ACTION

Không cập nhật Primary Key.

Thực tế:

ID không bao giờ thay đổi.

X. Quy tắc ON DELETE

Đây là phần quan trọng nhất.

Có nhiều lựa chọn:

CASCADE

SET NULL

RESTRICT

NO ACTION

Không dùng mặc định một kiểu cho mọi bảng.

---

### XI. CASCADE

Ví dụ:

page

↓

page_translations

Nếu xóa:

page

↓

Translation cũng phải xóa.

Đây là quan hệ phụ thuộc hoàn toàn.

CASCADE

là hợp lý.

XII. SET NULL

Ví dụ:

pages

created_by_admin_id

Nếu Admin nghỉ việc.

Không muốn xóa:

pages

Chỉ cần:

created_by_admin_id = NULL

↓

Dùng:

ON DELETE SET NULL
XIII. RESTRICT

Ví dụ:

categories

↓

đang có:

news

Không cho phép xóa Category.

↓

Dùng:

RESTRICT
XIV. Không dùng CASCADE bừa bãi

Sai:

users

↓

orders

↓

payments

↓

logs

Xóa User.

↓

Toàn bộ dữ liệu mất.

Đây là lỗi rất nguy hiểm.

---

### XV. Quan hệ Translation

Ví dụ:

pages

↓

page_translations

Chuẩn:

ON DELETE CASCADE

Translation không có ý nghĩa nếu Page bị xóa.

XVI. Quan hệ Media

Ví dụ:

news

↓

thumbnail_media_id

Nếu Media bị xóa?

Không nên.

↓

Dùng:

RESTRICT

Hoặc:

SET NULL

Tùy nghiệp vụ.

Thông thường:

SET NULL

là phù hợp hơn.

XVII. Quan hệ Theme
theme_settings

↓

theme_id

Nếu xóa Theme.

↓

Settings cũng mất.

↓

CASCADE.

XVIII. Quan hệ Workflow
workflow_steps

↓

workflow_id

↓

CASCADE.

XIX. Quan hệ Audit

Ví dụ:

created_by_admin_id

Nếu Admin bị xóa.

↓

Không được mất dữ liệu.

↓

SET NULL.

XX. Quan hệ Member

Ví dụ:

user_profiles

↓

user_id

Nếu User bị xóa mềm.

Không ảnh hưởng.

Nếu xóa thật:

Thông thường:

RESTRICT

hoặc theo chính sách nghiệp vụ.

---

### XXI. Quan hệ Menu
menus

↓

parent_id

Self Reference.

Nếu Parent bị xóa.

Thông thường:

SET NULL

để Menu con trở thành menu gốc.

XXII. Self Reference

Ví dụ:

categories

parent_id

↓

tham chiếu:

categories.id

Đây là Foreign Key hợp lệ.

XXIII. Junction Table

Ví dụ:

admin_roles
admin_id

↓

admins.id
role_id

↓

roles.id

Thông thường:

ON DELETE CASCADE

Nếu Admin bị xóa.

↓

Bản ghi Junction cũng mất.

XXIV. Foreign Key cho Translation
page_translations

↓

page_id

↓

pages.id

CASCADE.

language_id

↓

languages.id

RESTRICT.

Không cho xóa Language đang được sử dụng.

---

### XXV. Có nên bỏ FK để tăng tốc?

Không.

Một số hệ thống lớn bỏ FK.

Nhưng CMS của bạn:

dữ liệu không đến mức hàng tỷ bản ghi
yêu cầu toàn vẹn dữ liệu cao

→ Luôn dùng FK.

XXVI. FK và Soft Delete

Soft Delete:

deleted_at

↓

không kích hoạt:

ON DELETE

Đây là hai cơ chế hoàn toàn khác nhau.

---

### XXVII. Chuẩn của dự án

| Quan hệ        | ON DELETE |
| -------------- | --------- |
| Translation    | CASCADE   |
| Junction       | CASCADE   |
| Audit          | SET NULL  |
| Media          | SET NULL  |
| Category       | RESTRICT  |
| Language       | RESTRICT  |
| Theme Settings | CASCADE   |
| Workflow Steps | CASCADE   |
| Self Reference | SET NULL  |


---

### XXVIII. Chuẩn Index

Mọi Foreign Key đều phải có Index.

Ví dụ:

page_id

language_id

media_id

category_id

theme_id

user_id

admin_id

---

### XXIX. Checklist

Sau bài này chúng ta thống nhất:

- ✅ Mọi FK dùng BIGINT.
- ✅ FK luôn tham chiếu Primary Key.
- ✅ Mọi FK đều có Index.
- ✅ Không dùng CASCADE mặc định.
- ✅ Translation dùng CASCADE.
- ✅ Audit dùng SET NULL.
- ✅ Category và Language dùng RESTRICT.
- ✅ Soft Delete không thay thế Foreign Key.
- ✅ Không bỏ FK để tối ưu sớm.

---

### XXX. Ảnh hưởng tới các bài sau

Toàn bộ các module:

- Users
- Admins
- Roles
- Pages
- News
- Services
- Menus
- Widgets
- Media
- Themes
- Workflow
- Localization

đều phải tuân thủ chuẩn Foreign Key này.

---

### Điều chỉnh quan trọng cho kiến trúc của dự án

Sau khi xem toàn bộ lộ trình của bạn, mình đề xuất một thay đổi so với tài liệu ban đầu để phù hợp hơn với PostgreSQL và thực tế vận hành.

#### Phân loại quan hệ theo "Ownership"

Thay vì nhớ từng bảng dùng CASCADE, SET NULL hay RESTRICT, hãy nhớ theo quyền sở hữu dữ liệu:

| Loại quan hệ                           | Ví dụ                                                                                | ON DELETE                                |
| -------------------------------------- | ------------------------------------------------------------------------------------ | ---------------------------------------- |
| **Owned (sở hữu hoàn toàn)**           | `page_translations → pages`, `theme_settings → themes`, `workflow_steps → workflows` | `CASCADE`                                |
| **Referenced (tham chiếu dùng chung)** | `news → categories`, `page → languages`, `news → media`                              | `RESTRICT` hoặc `SET NULL` tùy nghiệp vụ |
| **Audit (lưu lịch sử người thao tác)** | `created_by_admin_id`, `updated_by_admin_id`                                         | `SET NULL`                               |
| **Junction (bảng nối)**                | `admin_roles`, `role_permissions`                                                    | `CASCADE` từ cả hai phía                 |

Quy tắc này dễ ghi nhớ hơn rất nhiều và có thể áp dụng cho mọi module mà không cần học thuộc từng trường hợp riêng lẻ.

---

#### Một lưu ý quan trọng cần thống nhất

Ở Bài 037 chúng ta đã thống nhất Soft Delete là cơ chế mặc định cho hầu hết các bảng nghiệp vụ. Vì vậy trong thực tế:

- ON DELETE CASCADE, SET NULL, RESTRICT chỉ phát huy tác dụng khi thực hiện DELETE vật lý (physical delete).
- Với các bảng như pages, news, services, users, admins..., bạn gần như sẽ không gọi DELETE, mà chỉ cập nhật deleted_at.

Điều này có nghĩa là:

- page_translations sẽ không tự động bị xóa khi pages.deleted_at được cập nhật.
- Việc "xóa mềm" các bản ghi liên quan sẽ được xử lý ở tầng Service/Repository, không phải bởi Foreign Key.

Đây là một điểm rất quan trọng để tránh nhầm lẫn giữa ràng buộc toàn vẹn dữ liệu của Database và nghiệp vụ xóa mềm của ứng dụng. Các bài về Service Layer và Repository ở các phase sau sẽ dựa trên nguyên tắc này.

---