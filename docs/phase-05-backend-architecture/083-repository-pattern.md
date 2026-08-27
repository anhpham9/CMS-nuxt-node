## Bài 083 - Repository Pattern

---

### I. Mục tiêu

Sau bài này bạn phải hiểu:

Repository là gì?
Vì sao cần Repository?
Repository khác ORM như thế nào?
Repository khác DAO như thế nào?
Repository nên viết đến mức nào?
Dự án của chúng ta sẽ áp dụng Repository Pattern ra sao?
II. Repository là gì?

Repository là:

Lớp chịu trách nhiệm truy cập và lưu trữ dữ liệu cho Domain.

Nó giống như một "kho dữ liệu".

Application không quan tâm dữ liệu đến từ đâu.

Có thể là:

PostgreSQL
MySQL
Redis
API khác

Application chỉ gọi:

NewsRepository
III. Repository không phải ORM

Đây là điều rất nhiều người nhầm.

Ví dụ.

Bạn dùng Sequelize.

Sai.

Application

↓

Sequelize Model

Đúng.

Application

↓

Repository

↓

Sequelize

ORM chỉ là công cụ.

Repository là abstraction.

IV. Repository nằm ở đâu?

Trong kiến trúc của chúng ta.

Application

↓

Repository Interface

↓

Infrastructure

↓

Postgres Repository

↓

PostgreSQL
V. Repository làm gì?

Repository chịu trách nhiệm:

Load Entity
Save Entity
Delete Entity
Query dữ liệu

Không xử lý Business Rule.

VI. Repository không được làm gì?

Không được:

Publish News
Approve Contact
Tính học phí
Kiểm tra Workflow
Kiểm tra Permission

Đó là Business.

VII. Repository không biết HTTP

Sai.

req.body

Không.

Sai.

res.json()

Không.

Repository chỉ làm việc với dữ liệu.

VIII. Repository không biết Controller

Sai.

Repository

↓

Controller

Không bao giờ.

Repository chỉ phục vụ Application.

IX. Repository Interface

Ví dụ.

interface NewsRepository {

    findById(id)

    findBySlug(slug)

    save(news)

    delete(news)

}

Application chỉ biết Interface.

X. Repository Implementation

Ví dụ.

PostgresNewsRepository

hay.

MemoryNewsRepository

Đều implement cùng Interface.

XI. Một Repository cho một Aggregate

Thông thường.

News

↓

NewsRepository
School

↓

SchoolRepository

Không tạo.

Repository

chung cho toàn hệ thống.

XII. Repository trả về gì?

Repository nên trả về:

Entity

Không trả:

Sequelize Model

Ví dụ.

NewsEntity

Không phải.

NewsModel
XIII. Save hoạt động thế nào?

Application.

↓

repository.save(news)

Repository tự quyết định:

INSERT
UPDATE

Application không cần biết.

XIV. Query

Ví dụ.

findBySlug()

↓

Repository.

↓

SQL.

↓

Entity.

XV. Repository và Transaction

Repository.

Không tự mở Transaction.

Transaction nằm ở:

Application

(Unit of Work sẽ nói chi tiết ở bài sau.)

XVI. Repository và Cache

Repository không tự clear Cache.

Ví dụ.

Sai.

Repository

↓

Redis.del()

Đúng.

Application

↓

Repository

↓

Cache
XVII. Repository và Event

Repository không Publish Event.

Sai.

Repository

↓

NewsPublishedEvent

Đúng.

Application

↓

Repository

↓

Publish Event
XVIII. Repository và Validation

Repository không Validate Business.

Ví dụ.

Sai.

Không cho Publish

Không thuộc Repository.

XIX. Query phức tạp

Ví dụ.

Search.

keyword

status

locale

region

page

sort

Repository có thể nhận một object.

Ví dụ.

NewsSearchCriteria

Không truyền 15 tham số riêng lẻ.

XX. Repository và Pagination

Repository có thể trả.

items

total

page

limit

Không trả mỗi List.

XXI. Repository và Soft Delete

Application.

↓

delete(news)

Repository quyết định.

UPDATE deleted_at

Application không cần biết.

XXII. Repository và Localization

Ví dụ.

findBySlug()

locale = ja

Repository tự join Translation.

Application không cần biết SQL.

XXIII. Repository và Specification

Sau này.

Có thể.

findBySpecification(specification)

Nếu Business đủ lớn.

Hiện tại chưa cần.

XXIV. Repository Folder

Ví dụ.

news/

application/
    repositories/
        NewsRepository.ts

infrastructure/
    repositories/
        PostgresNewsRepository.ts

Đây là cấu trúc chúng ta sẽ áp dụng.

---

### XXV. Repository không nên quá lớn

Sai.

NewsRepository

150 method

Đúng.

Chỉ chứa các thao tác liên quan tới Aggregate.

XXVI. Query Repository

Nếu Search quá phức tạp.

Có thể tách.

Ví dụ.

NewsSearchRepository

Nhưng chỉ khi thật cần.

XXVII. Không Generic Repository

Đây là điểm mình muốn nhấn mạnh.

Sai.

BaseRepository<T>

rồi:

insert()

update()

delete()

findAll()

cho mọi bảng.

Lý do:

Business mỗi Aggregate khác nhau.

XXVIII. Ví dụ

News.

Có.

findPublished()

findBySlug()

findForPreview()

School.

Có.

findPartnerSchools()

findByRegion()

findByLanguage()

Không thể Generic.

XXIX. Repository và ORM

Sequelize.

↓

Repository.

↓

Application.

Không bao giờ.

Application.

↓

Sequelize.

XXX. Điều chỉnh cho dự án

Chúng ta sẽ không sử dụng Generic Repository.

Thay vào đó.

Mỗi Module có Repository riêng.

Ví dụ.

NewsRepository

SchoolRepository

MemberRepository

ContactRepository

Mỗi Repository sẽ có:

Interface trong Application
Implementation trong Infrastructure

Điều này giúp Business luôn rõ ràng.

XXXI. Query Object

Đối với các truy vấn có nhiều điều kiện, chúng ta thống nhất không truyền nhiều tham số.

Thay vì:

findAll(
    keyword,
    status,
    locale,
    page,
    limit,
    region,
    sort
)

chúng ta dùng:

NewsSearchCriteria

Ví dụ.

{
    keyword,
    status,
    locale,
    page,
    limit,
    sort
}

Dễ mở rộng hơn rất nhiều.

XXXII. Repository trong kiến trúc
Presentation
        │
        ▼
Application
        │
        ▼
NewsRepository (Interface)
        │
        ▼
PostgresNewsRepository
        │
        ▼
PostgreSQL

---

### XXXIII. Checklist

Sau bài này chúng ta đã thống nhất:

✅ Repository là abstraction của Data Access.
✅ Repository không phải ORM.
✅ Repository không chứa Business Rule.
✅ Repository trả về Entity, không trả ORM Model.
✅ Repository Interface thuộc Application.
✅ Repository Implementation thuộc Infrastructure.
✅ Không dùng Generic Repository.
✅ Query nhiều điều kiện dùng Criteria Object.

---

### XXXIV. Một điều chỉnh nhỏ cho Repository

Có một điểm mình muốn thống nhất ngay để tránh nhầm lẫn sau này.

Trong nhiều dự án, Repository thường có các hàm như:

create()

update()

insert()

Tuy nhiên, trong dự án của chúng ta, Repository sẽ ưu tiên các hành động theo ngôn ngữ Domain hơn là ngôn ngữ SQL.

Ví dụ:

save(news)

delete(news)

findById(id)

findBySlug(slug)

Thay vì:

insert(news)

update(news)

Lý do là Application không nên quan tâm đây là bản ghi mới hay đã tồn tại. Repository sẽ quyết định:

Entity mới → INSERT
Entity đã tồn tại → UPDATE

Điều này giúp Application chỉ tập trung vào Use Case, không phải chi tiết lưu trữ.

XXXV. Chuẩn bị cho bài tiếp theo

Đến đây chúng ta đã biết:

Repository truy cập dữ liệu như thế nào.
Repository không tự quản lý Transaction.

Nhưng còn một câu hỏi rất quan trọng:

Nếu một Use Case phải cập nhật nhiều Repository cùng lúc thì sao?

Ví dụ:

Publish News

↓

NewsRepository.save()

↓

NotificationRepository.save()

↓

AuditRepository.save()

Làm thế nào để đảm bảo hoặc tất cả cùng thành công, hoặc tất cả cùng rollback?

Đó chính là nội dung của 084 – Unit of Work, nơi chúng ta sẽ thiết kế chiến lược quản lý Transaction cho toàn bộ hệ thống.

---

### 

---

### 