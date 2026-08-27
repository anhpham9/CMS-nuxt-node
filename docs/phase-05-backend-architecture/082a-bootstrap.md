# 1. Bootstrap là gì?

Bootstrap là:

```Bash
Quá trình khởi tạo (initialize) toàn bộ ứng dụng trước khi ứng dụng bắt đầu nhận Request.
```

Nó diễn ra **một lần duy nhất** khi server khởi động.

Ví dụ:

```Bash
node src/main.ts
```

Server chưa nhận Request ngay.

Nó sẽ làm:

```Bash
Load Config

↓

Load Environment

↓

Connect Database

↓

Create Repository

↓

Create Service

↓

Create Controller

↓

Register Router

↓

Start Express

↓

Listening Port
```

Toàn bộ quá trình này gọi là:

```Bash
Application Bootstrap
```

---

## 2. Bootstrap không phải là một thư viện

Nhiều người nghe Bootstrap sẽ nghĩ đến:

```Bash
Bootstrap CSS
```

Hoàn toàn không liên quan.

Trong Backend,

Bootstrap chỉ có nghĩa là:

```Bash
Khởi động ứng dụng.
```

---

## 3. Nếu không có Bootstrap thì sao?

Giả sử bạn viết theo cách phổ biến.

```Bash
// news.controller.js

const service = new NewsService();
```

Trong NewsService

```Bash
const repository = new NewsRepository();
```

Trong Repository

```Bash
const pool = new Pool();
```

Mỗi class tự tạo object mà mình cần.

---

Nhìn thì đơn giản.

Nhưng sau vài tháng.

Hệ thống sẽ như thế này.

```Bash
Controller

↓

Service

↓

Repository

↓

Database

↓

Logger

↓

Redis

↓

Mail

↓

Cloudinary

↓

Search

↓

Queue
```

Object tự tạo object.

Object lại tạo object khác.

Không ai quản lý.

---

Đó gọi là

```Bash
Object Graph bị phân tán.
```

---

## 4. Bootstrap giải quyết chuyện gì?

Bootstrap gom toàn bộ việc tạo object về một chỗ.

Ví dụ.

Thay vì

Controller

```Bash
new Service()
```

Service

```Bash
new Repository()
```

Repository

```Bash
new Pool()
```

Bootstrap sẽ làm.

```Bash
Pool

↓

Repository

↓

Service

↓

Controller
```

Sau đó.

```Bash
Controller

↓

Router
```

Xong.

---

## 5. Tại sao lại phải gom về một chỗ?

Có rất nhiều lợi ích.

---

### Lý do số 1

**Dễ nhìn toàn bộ hệ thống**

Ví dụ.

News Module.

Bootstrap.

```Bash
PostgresNewsRepository

↓

NewsService

↓

NewsController
```

Nhìn một file là hiểu.

---

Nếu không.

Bạn phải mở:

```Bash
Controller

↓

Service

↓

Repository

↓

Database
```

rất nhiều file.

---

### Lý do số 2

Dễ thay thế.

Ví dụ.

Hôm nay.

```Bash
Cloudinary
```

Mai.

```Bash
AWS S3
```

Nếu Bootstrap.

Chỉ sửa.

```Bash
const storage =
    new S3Storage();
```

Toàn bộ Application không biết.

---

### Lý do số 3

Test.

Ví dụ.

Thay.

```Bash
PostgresRepository
```

bằng.

```Bash
MemoryRepository
```

Bootstrap.

```Bash
const repo =
    new MemoryRepository();
```

Là chạy.

Không sửa Controller.

Không sửa Service.

---

## Lý do số 4

Không bị Coupling.

Nếu Service tự tạo Repository.

Service luôn phụ thuộc.

```Bash
PostgreSQL
```

Nhưng nếu Bootstrap inject.

Service chỉ biết.

```Bash
NewsRepository
```

---

### 6. Bootstrap thực sự làm gì?

Ví dụ.

```Bash
News Module
```

Bootstrap sẽ làm.

```Bash
Create Repository

↓

Create Service

↓

Create Controller

↓

Export Router
```

Không có Business.

Không có SQL.

Không có HTTP.

Chỉ tạo object.

---

### 7. Bootstrap diễn ra lúc nào?

Chỉ một lần.

Ví dụ.

Server start.

```Bash
npm run dev
```

↓

Bootstrap.

↓

Listening.

↓

Xong.

Sau đó.

100.000 Request tới.

Bootstrap không chạy lại.

---

### 8. Bootstrap khác Request Lifecycle

Đây là điểm rất nhiều người nhầm.

Bootstrap.

```Bash
Server Start

↓

Create Object
```

Request.

```Bash
Request

↓

Controller

↓

Application

↓

Repository
```

Hai cái hoàn toàn khác nhau.

---

### 9. Bootstrap có tạo Database không?

Không.

Bootstrap chỉ tạo.

```Bash
Pool
```

Ví dụ.

```Bash
const pool =
    new Pool(...)
```

Sau đó inject.

Repository.

---

### 10. Bootstrap có tạo Express không?

Có.

Ví dụ.

```Bash
const app = express();
```

Đó cũng là Bootstrap.

---

Tiếp.

```Bash
app.use(...)
```

↓

Bootstrap.

---

```Bash
app.listen(...)
```

↓

Bootstrap.

---

### 11. Bootstrap có phải Dependency Injection không?

Không.

Bootstrap không phải DI.

Bootstrap là nơi thực hiện DI.

Ví dụ.

Bootstrap.

```Bash
const repo =
    new Repository();
```

```Bash
const service =
    new Service(repo);
```

```Bash
const controller =
    new Controller(service);
```

Đây chính là Injection.

---

### 12. Bootstrap có phải Composition Root không?

Đây là phần rất quan trọng.

Trong Clean Architecture.

Có khái niệm.

```Bash
Composition Root
```

Nghĩa là.

```Bash
Nơi tất cả object được ghép lại với nhau.
```

Trong dự án.

Composition Root chính là:

Bootstrap.

---

### 13. Bootstrap trong dự án của chúng ta

Sau này rất có thể sẽ có.

```Bash
src/

bootstrap/

app.bootstrap.ts

database.bootstrap.ts

modules.bootstrap.ts

router.bootstrap.ts
```

Ví dụ.

Modules.

```Bash
News Bootstrap

Member Bootstrap

Contact Bootstrap

School Bootstrap
```

Sau đó.

```Bash
App Bootstrap

↓

Module Bootstrap

↓

Express
```

---

### 14. Hay mỗi module một bootstrap?

Đây là phần mình muốn điều chỉnh cho phù hợp với dự án của chúng ta.

Thay vì chỉ có một Bootstrap khổng lồ.

Mỗi Module nên có.

```Bash
news/

news.bootstrap.ts
```

Ví dụ.

```Bash
News Bootstrap

↓

News Repository

↓

News Service

↓

News Controller
```

Member.

```Bash
Member Bootstrap

↓

Repository

↓

Service

↓

Controller
```

Cuối cùng.

```Bash
modules.bootstrap.ts

↓

News Bootstrap

Member Bootstrap

Contact Bootstrap
```

↓

```Bash
router.bootstrap.ts
```

↓

```Bash
app.bootstrap.ts
```

Đây là cách tổ chức thường thấy ở các **Modular Monolith** lớn.

---

### 15. Sơ đồ hoàn chỉnh

```Bash
                app.bootstrap.ts
                        │
                        ▼
             modules.bootstrap.ts
         ┌──────────────┼──────────────┐
         ▼              ▼              ▼
 news.bootstrap   member.bootstrap  contact.bootstrap
         │              │              │
         ▼              ▼              ▼
 Repository      Repository      Repository
         │              │              │
         ▼              ▼              ▼
 Application     Application     Application
         │              │              │
         ▼              ▼              ▼
 Controller      Controller      Controller
         └──────────────┼──────────────┘
                        ▼
                router.bootstrap.ts
                        │
                        ▼
                    Express App
                        │
                        ▼
                  app.listen(3000)

```

---

### Đây là điều mình muốn thống nhất

Đây là một điểm mà mình muốn điều chỉnh so với nhiều tutorial trên Internet.

Rất nhiều tutorial Express chỉ có:

```Bash
server.js
```

dài 500–1000 dòng, vừa tạo Express, vừa kết nối Database, vừa khởi tạo Service, vừa đăng ký Route.

Đối với dự án CMS Enterprise của chúng ta, mình đề xuất tách Bootstrap thành nhiều lớp:

```Bash
app.bootstrap.ts
        │
        ▼
modules.bootstrap.ts
        │
        ▼
<module>.bootstrap.ts
        │
        ▼
router.bootstrap.ts
```

Cách này có ưu điểm:

- Mỗi Module tự quản lý Dependency của mình.
- Dễ thêm/xóa Module.
- Dễ test từng Module độc lập.
- Khi hệ thống lớn lên (20–30 Module), Bootstrap vẫn rất gọn gàng.

Theo mình, đây là cấu trúc phù hợp nhất với Modular Monolith + Clean Architecture mà chúng ta đang xây dựng. Nó cũng sẽ giúp các bài tiếp theo như Repository Pattern, Unit of Work và Controller Design kết nối với nhau rất tự nhiên.