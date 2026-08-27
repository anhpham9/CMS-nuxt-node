## Bài 077 — Module Architecture

---

### I. Mục tiêu

Sau bài này bạn phải hiểu:

Module là gì?
Vì sao phải chia Module?
Module khác Layer như thế nào?
Module nên độc lập đến mức nào?
Backend của chúng ta sẽ tổ chức Module ra sao?
II. Module là gì?

Module là:

Một nhóm chức năng hoàn chỉnh phục vụ một Business Domain.

Ví dụ:

News

bao gồm:

tạo bài viết
sửa bài viết
xóa
publish
translation
SEO
category
tag

Tất cả thuộc Module News.

III. Module ≠ Layer

Đây là điểm nhiều người nhầm nhất.

Layer:

Presentation

Application

Domain

Infrastructure

Module:

News

Contact

Member

Media

Settings

Layer và Module là hai chiều khác nhau.

IV. Hình dung trực quan

Thay vì:

controllers/

services/

repositories/

Chúng ta sẽ có:

News
    Presentation
    Application
    Domain
    Infrastructure

Contact
    Presentation
    Application
    Domain
    Infrastructure
V. Vì sao không tổ chức theo Layer trước?

Nhiều dự án:

src/

controllers/

services/

repositories/

Sau vài năm:

controllers/

news.controller

member.controller

seo.controller

contact.controller

settings.controller

...

Một thư mục chứa hàng trăm file.

Rất khó quản lý.

VI. Chúng ta chọn Module-first

Khuyến nghị:

src/

news/

contact/

member/

settings/

Mỗi Module tự chứa Layer của mình.

VII. Module có gì?

Ví dụ:

News

Không chỉ có:

Controller

Mà có đầy đủ:

Presentation

Application

Domain

Infrastructure
VIII. Ví dụ News Module
News

Presentation

Application

Domain

Infrastructure

Đây là một hệ thống nhỏ hoàn chỉnh.

IX. Contact Module

Tương tự.

Contact

Presentation

Application

Domain

Infrastructure

Không phụ thuộc News.

X. Member Module
Member

Presentation

Application

Domain

Infrastructure

Mỗi Module độc lập.

XI. Vì sao phải độc lập?

Ví dụ.

Mai bỏ:

Contact

Module khác vẫn chạy.

Hoặc.

Mai thêm:

Scholarship

Không phải sửa:

News
XII. Một Module nên chứa gì?

Ví dụ.

News.

Controller

Service

Repository

Entity

Mapper

DTO

Không chứa:

Member Controller
XIII. Module có Database riêng không?

Không.

Database dùng chung.

Nhưng.

Business được tách.

Ví dụ.

news

↓

chỉ News quản lý.

Không để:

Member

tự UPDATE.

XIV. Giao tiếp giữa Module

Sai.

News Repository

↓

Member Repository

Đúng.

News Application

↓

Member Application

Hoặc.

Event
XV. Không truy cập chéo Repository

Ví dụ.

Sai.

Contact Repository

↓

News Repository

Không.

Repository chỉ làm việc với dữ liệu của Module mình.

XVI. Shared Module

Một số Module được phép dùng chung.

Ví dụ.

Media

Localization

Settings

Nhiều Module gọi.

Không sao.

XVII. Module và Domain

Module thường tương ứng với:

Business Domain.

Ví dụ.

News Domain

↓

News Module

Member Domain

↓

Member Module

XVIII. Module và Table

Thông thường.

Một Module quản lý:

một nhóm Table.

Ví dụ.

News.

news

news_translations

news_categories

news_tags

Member.

members

member_profiles

member_sessions
XIX. Module và API

News.

/api/admin/news

↓

News Module.

Contact.

/api/admin/contact

↓

Contact Module.

XX. Module và Permission

Permission cũng theo Module.

Ví dụ.

NEWS_VIEW

NEWS_CREATE

NEWS_EDIT

NEWS_DELETE

Không trộn:

CONTACT_EDIT
XXI. Module và Event

Ví dụ.

News.

News Published

↓

Notification Module.

↓

Search Module.

↓

Cache Module.

Thông qua Event.

Không gọi trực tiếp.

XXII. Module không nên biết quá nhiều

Ví dụ.

News.

Không nên biết:

SMTP
Redis
Cloudinary SDK
JWT

Module chỉ biết:

Business.

XXIII. Module và Folder

Sau này.

News sẽ có.

news/

presentation/

application/

domain/

infrastructure/

Đây là cấu trúc chuẩn.

XXIV. Module nhỏ hơn Project

Một Project.

Study Abroad CMS

↓

nhiều Module.

News

Page

Contact

SEO

Workflow

Dashboard

Settings

Localization
XXV. Module và Team

Nếu Team lớn.

Có thể.

Một Team phụ trách.

News

Team khác.

Member

Không ảnh hưởng nhau.

XXVI. Module và Testing

Testing cũng theo Module.

Ví dụ.

News Test

chỉ test:

News.

Không test.

Contact.

XXVII. Module và Deployment

Vì chúng ta dùng:

Modular Monolith

↓

Deploy.

Một lần.

Không Microservice.

XXVIII. Module Architecture của dự án

Tương lai.

Backend.

src/

news/

member/

contact/

settings/

media/

workflow/

notification/

dashboard/

Mỗi Module đều giống nhau.

XXIX. Sơ đồ tổng thể
Backend

├── News
│     ├── Presentation
│     ├── Application
│     ├── Domain
│     └── Infrastructure
│
├── Contact
│     ├── Presentation
│     ├── Application
│     ├── Domain
│     └── Infrastructure
│
├── Member
│     ├── Presentation
│     ├── Application
│     ├── Domain
│     └── Infrastructure
│
└── ...
XXX. Điều chỉnh để phù hợp với dự án

Đến đây mình muốn làm rõ một quyết định kiến trúc của dự án.

Chúng ta sẽ không tạo các thư mục kiểu:

src/
├── controllers/
├── services/
├── repositories/
├── entities/
├── dtos/

Mặc dù đây là cách rất phổ biến trong các dự án Express nhỏ.

Thay vào đó, toàn bộ dự án sẽ theo mô hình:

src/
├── modules/
│   ├── news/
│   ├── contact/
│   ├── member/
│   ├── settings/
│   └── ...
├── shared/
├── core/
└── bootstrap/

Trong đó:

modules/ chứa toàn bộ Business Domain.
shared/ chứa các thành phần dùng chung (không thuộc một Domain cụ thể).
core/ chứa những thành phần cốt lõi của framework nội bộ (DI, Base Classes, Errors, Contracts...).
bootstrap/ chịu trách nhiệm khởi động ứng dụng.

Việc tách thành modules, shared, core, bootstrap sẽ giúp dự án vẫn rõ ràng ngay cả khi sau này có hơn 50 Domain.

---

### XXXI. Checklist

Sau bài này chúng ta đã thống nhất:

✅ Backend được tổ chức theo Module-first.
✅ Mỗi Module đại diện cho một Business Domain.
✅ Mỗi Module chứa đầy đủ các Layer của riêng mình.
✅ Không tổ chức toàn bộ dự án theo controllers/, services/, repositories/.
✅ Module giao tiếp với nhau thông qua Application hoặc Event, không truy cập chéo Repository.
✅ Dự án sẽ có các thư mục gốc modules, shared, core, bootstrap.

---

### XXXII. Chuẩn bị cho bài tiếp theo

Đến đây chúng ta đã biết:

Toàn bộ Backend được chia thành các Module.
Mỗi Module có nhiều Layer.

Nhưng vẫn còn một câu hỏi rất quan trọng:

Bên trong một Module, Layer nào sẽ chứa những thư mục gì?

Ví dụ:

news/
├── presentation/
├── application/
├── domain/
└── infrastructure/

Mỗi Layer này sẽ còn được chia nhỏ như thế nào?

Đó chính là nội dung của 078 – Layer Folder Structure, nơi chúng ta sẽ bắt đầu thiết kế cấu trúc thư mục chi tiết của từng Layer trong một Module. Đây sẽ là nền tảng trước khi viết bất kỳ dòng code nào của Backend.

---

### 

---

### 

---

### 

---

### 

---

### 

---

### 

---

### 
