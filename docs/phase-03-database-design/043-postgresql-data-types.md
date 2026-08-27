## Bài 043 — PostgreSQL Data Types Standard

---

### I. Mục tiêu

Sau bài này chúng ta thống nhất:

Chuẩn kiểu dữ liệu cho toàn bộ dự án.
Khi nào dùng từng kiểu.
Khi nào không nên dùng.
Mapping giữa PostgreSQL và Node.js.

---

### II. Nguyên tắc

Không chọn Data Type theo cảm tính.

Luôn ưu tiên:

đúng nghiệp vụ
tiết kiệm dung lượng
dễ mở rộng
đúng chuẩn PostgreSQL

---

### III. ID

Toàn bộ hệ thống:

BIGINT

Không dùng:

INTEGER

Không dùng:

UUID

Chúng ta đã thống nhất điều này ở các bài trước.

---

### IV. Chuẩn Data Type của dự án

| Mục đích      | Kiểu dữ liệu |
| ------------- | ------------ |
| ID            | BIGINT       |
| Text ngắn     | VARCHAR      |
| Text dài      | TEXT         |
| Số nguyên nhỏ | SMALLINT     |
| Số nguyên     | INTEGER      |
| ID/FK         | BIGINT       |
| Boolean       | BOOLEAN      |
| Ngày giờ      | TIMESTAMPTZ  |
| JSON          | JSONB        |
| Tiền          | NUMERIC      |
| File size     | BIGINT       |
| Tỷ lệ         | NUMERIC      |


---

### V. VARCHAR

Dùng cho:

tên
slug
code
email
username
phone

Ví dụ:

name VARCHAR(255)

slug VARCHAR(255)

code VARCHAR(100)
VI. Không dùng VARCHAR(255) cho mọi cột

Sai:

country_code VARCHAR(255)

Đúng:

country_code VARCHAR(10)

Ví dụ:

language_code VARCHAR(10)

locale VARCHAR(20)

currency_code VARCHAR(10)

---

### VII. TEXT

Dùng khi:

không xác định được độ dài.

Ví dụ:

content TEXT

description TEXT

meta_description TEXT

notes TEXT

Không dùng:

content VARCHAR(50000)

---

### VIII. CHAR

Không dùng.

Ví dụ:

Sai:

CHAR(255)

Chỉ dùng khi:

độ dài cố định.

Ví dụ:

ISO Country Code

Tuy nhiên dự án này vẫn dùng:

VARCHAR

để đơn giản.

---

### IX. SMALLINT

Dùng cho:

sort_order

rating

level

Ví dụ:

rating SMALLINT
X. INTEGER

Dùng cho:

view_count

download_count

login_fail_count

Không dùng cho ID.

---

### XI. BIGINT

Dùng:

ID
Foreign Key
File Size
Byte

Ví dụ:

file_size BIGINT
XII. BOOLEAN

Dùng:

is_active BOOLEAN

is_public BOOLEAN

is_default BOOLEAN

Không dùng:

status INTEGER

để biểu diễn true/false.

---

### XIII. NUMERIC

Tiền.

Ví dụ:

price NUMERIC(15,2)

Không dùng:

FLOAT
XIV. FLOAT

Không dùng cho:

tiền
tỷ lệ
điểm

Vì có sai số.

---

### XV. DECIMAL

Trong PostgreSQL:

DECIMAL

=

NUMERIC

Dự án thống nhất:

NUMERIC

---

### XVI. TIMESTAMPTZ

Toàn bộ hệ thống dùng:

TIMESTAMPTZ

Không dùng:

TIMESTAMP

Lý do:

Hệ thống có:

Việt Nam
Nhật Bản

Khác múi giờ.

---

### XVII. DATE

Dùng:

birthday DATE

Không dùng TIMESTAMP cho ngày sinh.

XVIII. TIME

Ít dùng.

Ví dụ:

opening_time TIME
XIX. JSONB

PostgreSQL hỗ trợ:

JSONB

Dùng cho:

cấu hình
metadata
settings

Ví dụ:

extra_data JSONB

Không dùng TEXT để lưu JSON.

---

### XX. BYTEA

Lưu Binary.

Dự án này:

Không dùng.

Ảnh:

↓

Cloudinary.

XXI. UUID

Không dùng.

Toàn bộ hệ thống dùng:

BIGINT
XXII. ENUM

PostgreSQL hỗ trợ.

Ví dụ:

CREATE TYPE ...

Khuyến nghị:

Không dùng.

Lý do:

Khó thay đổi.

Thay vào đó:

VARCHAR
Dictionary Table
Backend Validation

---

### XXIII. ARRAY

PostgreSQL hỗ trợ.

Ví dụ:

TEXT[]

Khuyến nghị:

Không dùng.

Thiết kế quan hệ bằng bảng riêng.

XXIV. MONEY

Không dùng.

Luôn dùng:

NUMERIC

---

### XXV. INET

Nếu lưu IP:

INET

Ví dụ:

login_ip INET

---

### XXVI. CIDR

Không dùng.

XXVII. TSVECTOR

Cho Full Text Search.

Ví dụ:

search_vector TSVECTOR

Sau này sẽ dùng:

GIN Index.

---

### XXVIII. Mapping Node.js

| PostgreSQL  | JavaScript           |
| ----------- | -------------------- |
| BIGINT      | string hoặc BigInt   |
| INTEGER     | number               |
| BOOLEAN     | boolean              |
| NUMERIC     | string (khuyến nghị) |
| TEXT        | string               |
| JSONB       | object               |
| TIMESTAMPTZ | Date                 |

Lưu ý quan trọng: Thư viện pg mặc định trả về BIGINT (int8) và NUMERIC dưới dạng string để tránh mất chính xác. Đây là hành vi nên giữ nguyên trong hầu hết các trường hợp.

---

### XXIX. Chuẩn Data Type

| Cột         | Data Type     |
| ----------- | ------------- |
| id          | BIGINT        |
| code        | VARCHAR(100)  |
| slug        | VARCHAR(255)  |
| title       | VARCHAR(255)  |
| email       | VARCHAR(255)  |
| username    | VARCHAR(100)  |
| phone       | VARCHAR(30)   |
| content     | TEXT          |
| description | TEXT          |
| status      | VARCHAR(50)   |
| is_active   | BOOLEAN       |
| sort_order  | SMALLINT      |
| price       | NUMERIC(15,2) |
| created_at  | TIMESTAMPTZ   |
| updated_at  | TIMESTAMPTZ   |
| deleted_at  | TIMESTAMPTZ   |
| metadata    | JSONB         |


---

### XXX. Checklist

Sau bài này chúng ta thống nhất:

- ✅ ID dùng BIGINT.
- ✅ FK dùng BIGINT.
- ✅ Text ngắn dùng VARCHAR.
- ✅ Text dài dùng TEXT.
- ✅ Tiền dùng NUMERIC.
- ✅ Không dùng FLOAT cho dữ liệu tài chính.
- ✅ Ngày giờ dùng TIMESTAMPTZ.
- ✅ JSON dùng JSONB.
- ✅ Không dùng UUID.
- ✅ Không dùng ENUM.
- ✅ Không dùng ARRAY cho dữ liệu quan hệ.

---

### XXXI. Điều chỉnh quan trọng cho dự án

Sau khi xem toàn bộ kiến trúc CMS của bạn, mình đề xuất thêm một Data Type Matrix để các phase sau không phải quyết định lại.

**Data Type Matrix**

| Module         | Cột                  | Kiểu dữ liệu                                |
| -------------- | -------------------- | ------------------------------------------- |
| Pages          | id                   | BIGINT                                      |
| Pages          | slug                 | VARCHAR(255)                                |
| Pages          | content              | TEXT                                        |
| Pages          | metadata             | JSONB                                       |
| News           | title                | VARCHAR(255)                                |
| News           | summary              | TEXT                                        |
| News           | published_at         | TIMESTAMPTZ                                 |
| Media          | file_size            | BIGINT                                      |
| Media          | mime_type            | VARCHAR(100)                                |
| Media          | cloudinary_public_id | VARCHAR(255)                                |
| Users          | email                | VARCHAR(255)                                |
| Users          | birthday             | DATE                                        |
| Admins         | username             | VARCHAR(100)                                |
| Settings       | value                | TEXT                                        |
| Theme Settings | value                | TEXT *(hoặc JSONB nếu giá trị có cấu trúc)* |

---

### XXXII. Một điều chỉnh so với các bài trước

Ở Bài 014 – Theme Engine chúng ta đã thống nhất sử dụng mô hình Key–Value:

theme_settings
---------------
theme_id
key
value

Trong nhiều CMS, value thường được khai báo là JSONB. Tuy nhiên, với kiến trúc của bạn, mình khuyến nghị:

value TEXT

Lý do:

Khoảng 90% giá trị chỉ là chuỗi đơn giản:
#1976d2
16px
Inter
1200px
Không phải trả chi phí lưu trữ và xử lý của JSONB.
Frontend chỉ cần đọc chuỗi để sinh CSS Variables.

Chỉ khi một khóa thực sự cần lưu cấu trúc phức tạp (ví dụ một object hoặc mảng), mới cân nhắc bổ sung một cột value_json JSONB hoặc tạo bảng/module riêng.

Như vậy hệ thống đơn giản hơn, nhanh hơn và đúng với mô hình Theme Engine mà chúng ta đã thống nhất từ đầu.

---