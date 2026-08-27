# Phase 05 — Backend Architecture

Đây là Phase quan trọng nhất của Backend.

Sau Phase này bạn sẽ biết:

- Project phải chia thư mục như thế nào
- Controller làm gì
- Service làm gì
- Repository làm gì
- DTO ở đâu
- Mapper ở đâu
- Validation ở đâu
- Middleware ở đâu
- Dependency Injection hoạt động ra sao
- Transaction xử lý thế nào
- Dependency Rule
- Clean Architecture trong Node.js

**Đặc biệt**:

Sau Phase này mới bắt đầu viết code.

---

## Cấu trúc Phase 05

Mình đề xuất 35 bài.

```Bash
phase-05-backend-architecture/

071-backend-architecture-overview.md

072-clean-architecture-nodejs.md

073-project-folder-structure.md

074-layered-architecture.md

075-dependency-rule.md

076-request-lifecycle.md

077-domain-layer.md

078-application-layer.md

079-infrastructure-layer.md

080-presentation-layer.md

081-controller-design.md

082-service-design.md

083-repository-pattern.md

084-unit-of-work.md

085-dependency-injection.md

086-dto-design.md

087-mapper-design.md

088-validation-architecture.md

089-error-handling-architecture.md

090-response-standard.md

091-pagination-filter-sort.md

092-transaction-management.md

093-configuration-management.md

094-environment-management.md

095-file-structure-by-domain.md

096-module-boundary.md

097-shared-kernel.md

098-cross-cutting-concerns.md

099-event-driven-backend.md

100-background-job-architecture.md

101-code-first-vs-db-first.md

102-api-versioning-architecture.md

103-monolith-modular-monolith.md

104-scalability-preparation.md

105-backend-best-practices.md
```

---

## Tại sao bắt đầu bằng Backend Architecture?

Hiện tại bạn đã có:

- System Architecture
- Database
- Domain

Nhưng bạn vẫn chưa biết:

```Bash
Controller

↓

Service

↓

Repository

↓

PostgreSQL
```

nên đi như thế nào.

Đây chính là nhiệm vụ của Phase này.

---

## Mình muốn điều chỉnh thêm một điểm

Lúc đầu mình định dạy:

```Bash
Clean Architecture

↓

Folder Structure

↓

Controller

↓

Service
```

Nhưng sau khi hoàn thành 70 bài đầu tiên, mình thấy nên đổi.

Sẽ dễ hiểu hơn nếu đi theo thứ tự:

```Bash
1. Backend Overview

↓

2. Project Structure

↓

3. Clean Architecture

↓

4. Layer

↓

5. Dependency Rule

↓

6. Request Lifecycle

↓

...
```

Tức là:

**Từ tổng thể → chi tiết**

Thay vì:

**Lý thuyết → tổng thể**

Người đọc sẽ dễ hình dung hơn.

---

## Vì vậy mình đề xuất đổi lại thứ tự Phase 05

```Bash
phase-05-backend-architecture/

071-backend-architecture-overview.md

072-project-folder-structure.md

073-clean-architecture-nodejs.md

074-layered-architecture.md

075-dependency-rule.md

076-request-lifecycle.md

077-module-architecture.md

078-domain-layer.md

079-application-layer.md

080-infrastructure-layer.md

081-presentation-layer.md

082-dependency-injection.md

083-repository-pattern.md

084-unit-of-work.md

085-controller-design.md

086-service-design.md

087-dto-design.md

088-entity-vs-model-vs-dto.md

089-mapper-design.md

090-validation-architecture.md

091-error-handling-architecture.md

092-response-standard.md

093-pagination-filter-sort-standard.md

094-transaction-management.md

095-configuration-management.md

096-environment-management.md

097-module-folder-structure.md

098-shared-kernel.md

099-cross-cutting-concerns.md

100-event-driven-architecture.md

101-background-job-architecture.md

102-api-versioning-architecture.md

103-modular-monolith-architecture.md

104-scalability-preparation.md

105-backend-best-practices.md
```

Mình tin đây là thứ tự hợp lý hơn.

---

## Cấu trúc thư mục

```Bash
docs/
└── phase-05-backend-architecture/
        071-backend-architecture-overview.md
        072-project-folder-structure.md
        073-clean-architecture-nodejs.md
        ...
```

Đây sẽ là format thống nhất từ đây đến hết tài liệu.

---