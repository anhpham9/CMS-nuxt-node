## Bài 082 - Dependency Injection (DI)

---

### I. Mục tiêu

Sau bài này bạn phải hiểu:

Dependency là gì?
Dependency Injection là gì?
Vì sao phải dùng DI?
DI khác new như thế nào?
Dự án của chúng ta sẽ áp dụng DI theo cách nào?
II. Dependency là gì?

Dependency nghĩa là:

Một đối tượng cần một đối tượng khác để hoạt động.

Ví dụ:

CreateNewsController

↓

CreateNewsService

Controller phụ thuộc vào Service.

↓

Service là Dependency.

Ví dụ khác.

CreateNewsService

↓

NewsRepository

Repository là Dependency.

III. Ví dụ không dùng DI
class CreateNewsController {

    constructor() {
        this.service = new CreateNewsService();
    }

}

Controller tự tạo Service.

Service.

class CreateNewsService {

    constructor() {
        this.repository = new PostgresNewsRepository();
    }

}

Repository cũng tự tạo.

Repository.

class PostgresNewsRepository {

    constructor() {
        this.pool = new Pool();
    }

}

Đây gọi là:

Hard Dependency
IV. Vấn đề

Nếu sau này đổi:

PostgreSQL

↓

MySQL

Phải sửa:

Repository

↓

Service

↓

Controller

Toàn bộ hệ thống bị ảnh hưởng.

V. Dependency Injection là gì?

Thay vì:

Object

↓

tự tạo Dependency

thì:

Dependency

↓

được truyền vào

Đó gọi là:

Dependency Injection.

VI. Ví dụ

Thay vì:

this.service = new CreateNewsService();

Ta làm:

constructor(service) {

    this.service = service;

}

Controller không tạo Service nữa.

VII. Tiếp tục

Service.

Không làm.

this.repository =
    new PostgresNewsRepository();

Mà:

constructor(repository){

    this.repository = repository;

}
VIII. Toàn bộ hệ thống
Bootstrap

↓

Repository

↓

Service

↓

Controller

Chỉ Bootstrap tạo object.

IX. Ai tạo Dependency?

Không phải:

Controller.

Không phải:

Service.

Mà là:

Composition Root

Hay còn gọi:

Bootstrap
X. Composition Root

Ví dụ.

main.ts

hoặc.

bootstrap/

Sẽ tạo.

Repository

↓

Service

↓

Controller

Sau đó đăng ký Router.

XI. Lợi ích

Controller không biết:

Repository

Service không biết:

PostgreSQL

Application chỉ biết abstraction.

XII. Coupling

Không DI.

Controller

↓

new Service

↓

new Repository

↓

new Database

Coupling rất cao.

Có DI.

Controller

↓

Service

↓

Repository

Các object chỉ biết Interface hoặc Contract.

XIII. Testing

Không DI.

Muốn test.

↓

Phải tạo Database thật.

Có DI.

Chỉ cần.

Fake Repository

Ví dụ.

FakeNewsRepository

Là test được.

XIV. Mock

Ví dụ.

NewsRepository

Có thể thay bằng.

MockNewsRepository

Không sửa Service.

XV. Fake

Hoặc.

MemoryRepository

Dùng trong Test.

Không cần PostgreSQL.

---

### XVI. Stub

Ví dụ.

MailService

Trong Test.

↓

Stub.

↓

Không gửi Mail thật.

XVII. Interface

Application biết.

NewsRepository

Không biết.

PostgresNewsRepository

Đó là Dependency Inversion.

XVIII. Repository Implementation

Bootstrap.

↓

Inject.

PostgresNewsRepository

Hoặc.

MemoryRepository

Application không đổi.

XIX. Storage

Tương tự.

StorageService

Có thể inject.

Cloudinary

Hoặc.

AWS S3
XX. Mail

Tương tự.

MailService

↓

SMTP.

↓

SES.

↓

Mailgun.

Application không biết.

XXI. Logger

Logger cũng inject.

Không.

new Winston()

ở khắp nơi.

XXII. DI Container

Có hai cách.

Manual DI

Tự inject.

DI Container

Framework tự inject.

Ví dụ.

NestJS

Có sẵn.

Express.

↓

Không có.

XXIII. Dự án của chúng ta

Chúng ta dùng:

Manual DI

Không dùng Container.

Lý do:

Dễ hiểu.
Ít magic.
Ít phụ thuộc framework.
Phù hợp Modular Monolith.
XXIV. Bootstrap

Ví dụ.

Bootstrap

↓

NewsRepository

↓

NewsService

↓

NewsController

Chỉ Bootstrap dùng new.

XXV. Những nơi được phép dùng new

Trong toàn bộ dự án.

Chỉ nên xuất hiện nhiều ở:

bootstrap/

Ngoài ra chỉ dùng new khi tạo các đối tượng giá trị (Value Object), Exception hoặc cấu trúc dữ liệu cục bộ.

Không nên:

Controller

↓

new Service

Không nên.

Service

↓

new Repository
XXVI. Không inject quá nhiều

Nếu constructor.

10 Dependency

↓

Có vấn đề.

Service quá lớn.

Nên tách.

XXVII. DI và Singleton

Một số object.

Có thể chỉ tạo.

Một lần.

Ví dụ.

Pool

Redis

Logger

Singleton.

Inject.

XXVIII. DI và Lifecycle

Ví dụ.

Application Start

↓

Create Pool

↓

Create Repository

↓

Create Service

↓

Create Controller

↓

Ready

Không tạo lại mỗi Request.

XXIX. Cấu trúc dự án

Ví dụ.

bootstrap/

registerRepositories.ts

registerServices.ts

registerControllers.ts

Hoặc.

bootstrap/

news.bootstrap.ts

member.bootstrap.ts

Đều được.

XXX. Sơ đồ DI
Bootstrap
     │
     ▼
Repository
     │
     ▼
Application Service
     │
     ▼
Controller
     │
     ▼
Router

Các mũi tên thể hiện việc inject dependency từ trên xuống trong lúc khởi động ứng dụng, không phải luồng xử lý Request.

---

### XXXI. Điều chỉnh cho dự án

Đây là điểm mình muốn thống nhất ngay.

Chúng ta không sử dụng thư viện DI Container như:

InversifyJS
TSyringe
Awilix
NestJS Container

Lý do:

Dự án là Modular Monolith, không cần Container quá phức tạp.
Manual DI giúp dễ debug.
Không dùng decorator hay reflection.
Dễ chuyển sang framework khác nếu cần.

Sau này, mỗi Module sẽ có một file bootstrap riêng, ví dụ:

modules/
└── news/
    └── news.bootstrap.ts

File này sẽ chịu trách nhiệm:

Create Repository
        │
        ▼
Create Services
        │
        ▼
Create Controllers
        │
        ▼
Export Router

Nhờ đó, toàn bộ việc khởi tạo của Module được gom về một nơi.

---

### XXXII. Checklist

Sau bài này chúng ta đã thống nhất:

✅ Dependency là đối tượng mà một đối tượng khác cần để hoạt động.
✅ Không tạo Dependency bằng new trong Controller hay Service.
✅ Chỉ Bootstrap chịu trách nhiệm khởi tạo object.
✅ Repository, Storage, Mail, Logger... được inject.
✅ Dự án sử dụng Manual DI thay vì DI Container.
✅ Mỗi Module có thể có bootstrap riêng để đăng ký các dependency.

---

### XXXIII. Chuẩn bị cho bài tiếp theo

Đến đây chúng ta đã biết:

Các object được tạo ra như thế nào.
Chúng được kết nối với nhau bằng Dependency Injection.

Nhưng vẫn còn một câu hỏi rất quan trọng:

Repository thực sự là gì?

Tại sao Application chỉ gọi Repository mà không gọi PostgreSQL trực tiếp?

Repository nên viết như thế nào để vừa đúng Clean Architecture, vừa dễ thay đổi Database?

Đó chính là nội dung của 083 – Repository Pattern, nơi chúng ta sẽ thiết kế lớp truy cập dữ liệu chuẩn cho toàn bộ hệ thống trước khi tìm hiểu về Unit of Work và quản lý Transaction.

---

### 