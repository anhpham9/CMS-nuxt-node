## Search ≠ PostgreSQL Full Text Search

Search Domain không phải là:

SELECT ...

WHERE title LIKE '%abc%'

cũng không phải chỉ là:

tsvector

Search Domain là toàn bộ hệ thống chịu trách nhiệm:

Indexing
Search
Ranking
Suggestion
Autocomplete
Faceted Search
Filtering
Multi-language Search

Sau này backend có thể đổi từ:

PostgreSQL Full Text Search

sang

Elasticsearch
OpenSearch
Meilisearch
Typesense

mà Business Domain không thay đổi.

Đó mới là Enterprise Architecture.

---

## Bài 066 - Search Domain

---

### I. Mục tiêu

Search Domain quản lý:

Search Index
Search Document
Search Query
Suggestion
Keyword
Ranking
Search Analytics

Không quản lý:

News
School
Page
PostgreSQL
Elasticsearch
II. Trách nhiệm
Content

↓

Index

↓

Search

↓

Ranking

↓

Analytics
III. Kiến trúc
search_indexes
       │
       ├──────────────┐
       │              │
       ▼              ▼
search_documents   search_keywords
       │
       ▼
search_logs
       │
       ▼
search_popular_queries
IV. Các bảng
search_indexes

search_documents

search_keywords

search_logs

search_popular_queries

Có thể mở rộng

search_synonyms

search_filters

search_click_logs

---

### V. search_indexes

Aggregate Root.

| Column      |
| ----------- |
| id          |
| code        |
| name        |
| entity_type |
| language_id |
| status      |
| updated_at  |

---

### VI. code

Ví dụ

news

pages

schools

faq
VII. entity_type

Ví dụ

news

page

school

faq

Một Index chỉ phục vụ một loại dữ liệu.

VIII. status
building

ready

disabled

---

### IX. search_documents

Đây là dữ liệu đã được Index.

| Column          |
| --------------- |
| id              |
| search_index_id |
| entity_id       |
| title           |
| content         |
| metadata        |
| indexed_at      |

---

### X. entity_id

Ví dụ

news

↓

125
XI. metadata

Khuyến nghị dùng:

JSONB

Ví dụ

{
  "category":"visa",
  "country":"Japan",
  "published_at":"2026-01-01"
}

Đây là ngoại lệ hợp lý để dùng JSONB vì metadata thay đổi theo từng loại tài liệu.

XII. Không lưu HTML

Sai

<h1>...</h1>

Đúng

Plain Text

Search chỉ Index nội dung.

---

### XIII. search_keywords

| Column      |
| ----------- |
| id          |
| keyword     |
| language_id |
| weight      |

Ví dụ

du học nhật

↓

Weight

10

---

### XIV. search_logs

Lưu lịch sử tìm kiếm.

| Column       |
| ------------ |
| id           |
| keyword      |
| language_id  |
| member_id    |
| result_count |
| searched_at  |

Không lưu IP nếu không thật sự cần.

---

### XV. search_popular_queries

Có thể sinh từ Batch Job.

| Column       |
| ------------ |
| id           |
| keyword      |
| total_search |
| updated_at   |

Không tính trực tiếp từ Log mỗi lần.

---

### XVI. search_synonyms

Rất quan trọng.

| Column      |
| ----------- |
| id          |
| language_id |
| keyword     |
| synonym     |

Ví dụ

留学

↓

日本留学

---

Hoặc

du học

↓

du học nhật

---

### XVII. search_filters

Định nghĩa Filter.

| Column      |
| ----------- |
| id          |
| entity_type |
| filter_code |
| filter_type |

Ví dụ

region

↓

select
tuition

↓

range

---

### XVIII. search_click_logs

Không chỉ biết người dùng tìm gì.

Mà còn biết:

Họ click kết quả nào.

| Column        |
| ------------- |
| id            |
| search_log_id |
| entity_type   |
| entity_id     |
| clicked_at    |

---

### XIX. Quan hệ với News
news

↓

search_documents
XX. Quan hệ với School
schools

↓

search_documents
XXI. Quan hệ với Localization

Mỗi ngôn ngữ có:

search_index

riêng.

Ví dụ

news

↓

ja

---

news

↓

vi

Không trộn dữ liệu.

XXII. Quan hệ với Workflow

Sau khi Publish

↓

Workflow

↓

Index Job

↓

Search Document

Không Index Draft.

XXIII. Quan hệ với Notification

Nếu Rebuild Index thất bại

↓

Notification Event

---

### XXIV. API
GET /search

GET /search/suggest

GET /search/popular

POST /search/reindex

---

### XXV. CMS

Search Manager

Rebuild Index
Search Analytics
Popular Keyword
Synonym
Filter Manager

---

### XXVI. Index

search_indexes

UNIQUE(code, language_id)

---

search_documents

INDEX(search_index_id)

INDEX(entity_id)

---

search_logs

INDEX(keyword)

INDEX(searched_at)

---

### XXVII. Soft Delete

Không.

Index có thể Build lại.

---

### XXVIII. Checklist

Sau bài này thống nhất:

- ✅ Search là Aggregate Root.
- ✅ Document riêng.
- ✅ Keyword riêng.
- ✅ Analytics riêng.
- ✅ Synonym riêng.
- ✅ Popular Query riêng.
- ✅ Multi-language Index.
- ✅ Search độc lập với DB Engine.

---

### XXIX. Điều chỉnh quan trọng

Đây là điểm rất nhiều hệ thống thiết kế sai.

**Không Search trực tiếp trên bảng nghiệp vụ**

Sai

news

↓

LIKE

Hoặc

schools

↓

ILIKE

Đúng

news

↓

Search Index

↓

Search Document

↓

Search Result

Search luôn chạy trên dữ liệu đã được Index.

---

### XXX. Indexing Pipeline

Khuyến nghị Pipeline:

News Published
        │
        ▼
Workflow Completed
        │
        ▼
Index Job
        │
        ▼
search_documents
        │
        ▼
Search Ready

Điều này giúp:

Search nhanh.
Không ảnh hưởng Transaction.
Có thể Rebuild toàn bộ Index.

---

### XXXI. Ranking Strategy

Không nên chỉ dùng:

ORDER BY created_at DESC

Khuyến nghị có bảng:

search_ranking_rules

| Column      |
| ----------- |
| id          |
| entity_type |
| rule_code   |
| weight      |

Ví dụ:

| rule_code     | weight |
| ------------- | ------ |
| title_match   | 100    |
| exact_match   | 90     |
| keyword_match | 80     |
| recent        | 20     |
| popularity    | 10     |

Search Service sẽ tính điểm tổng hợp thay vì chỉ dựa vào thời gian.

---

### XXXII. Autocomplete

Khuyến nghị tách riêng.

search_suggestions

| Column      |
| ----------- |
| id          |
| language_id |
| keyword     |
| popularity  |

Ví dụ

du học...

↓

du học nhật

↓

du học tokyo

Không sinh Suggestion trực tiếp từ Search Log mỗi Request.

---

### XXXIII. Search Adapter

Để chuẩn bị cho tương lai, Search Domain không nên gọi PostgreSQL Full Text Search trực tiếp.

Kiến trúc nên là:

SearchService
       │
       ▼
SearchProvider
       │
 ┌─────┴───────────────┐
 │                     │
 ▼                     ▼
PostgreSQL      Elasticsearch
                       │
                       ▼
                  Meilisearch

Nhờ đó, khi dữ liệu tăng lên hàng triệu bản ghi, bạn chỉ cần thay Adapter mà không phải thay đổi Domain hay API.

---

### XXXIV. Kiến trúc cuối cùng
search_indexes
│
├── search_documents
│
├── search_keywords
│
├── search_synonyms
│
├── search_filters
│
├── search_ranking_rules
│
├── search_suggestions
│
├── search_logs
│
├── search_click_logs
│
└── search_popular_queries

---

### XXXV. Điều chỉnh cuối cùng (khuyến nghị)

Có một điểm mình muốn điều chỉnh để phù hợp hơn với các Phase trước.

Ở bài 047 – Translation Table Design, chúng ta đã thống nhất rằng mọi nội dung đa ngôn ngữ đều được lưu trong các bảng *_translations.

Vì vậy, không nên lưu title và content trực tiếp trong search_documents.

Thay vào đó:

| Column          | Ý nghĩa                           |
| --------------- | --------------------------------- |
| entity_type     | news/page/school/...              |
| entity_id       | ID bản ghi                        |
| language_id     | Ngôn ngữ được index               |
| searchable_text | Nội dung đã chuẩn hóa để tìm kiếm |
| metadata        | JSONB                             |

searchable_text được tạo từ:

news_translations
page_translations
school_translations
...

thông qua quá trình Indexing.

Nhờ đó:

Search luôn nhất quán với Localization.
Không trùng lặp cấu trúc dữ liệu.
Có thể Rebuild toàn bộ Index bất cứ lúc nào.
Hỗ trợ tìm kiếm tiếng Nhật và tiếng Việt độc lập.

---

### XXXVI. Kiến trúc hoàn chỉnh
search_indexes
│
├── search_documents
│      ├── language_id
│      ├── searchable_text
│      └── metadata
│
├── search_keywords
├── search_synonyms
├── search_filters
├── search_ranking_rules
├── search_suggestions
├── search_logs
├── search_click_logs
└── search_popular_queries

Sau bài này, Phase 04 – Domain Modeling đã đầy đủ các Domain nền tảng của hệ thống CMS:

- Admin
- RBAC
- Member
- Media
- Localization
- Page
- News
- Menu
- Widget
- Theme
- Form
- Contact
- Notification
- Workflow
- Search

Đây là bộ Domain đủ để xây dựng một CMS Enterprise có khả năng mở rộng trong nhiều năm mà vẫn giữ được sự phân tách trách nhiệm rõ ràng giữa các Domain.

---