## Bài 030 - Search Localization

### I. Mục tiêu

Sau bài này sẽ thống nhất:

Search theo ngôn ngữ
Search Database
Search API
Search SEO
Search Index
Search Engine
CMS Search
II. Search là gì?

Ví dụ

Website

日本語学校

↓

User gõ

東京

↓

Tìm đúng

Japanese Translation.

Nếu website đang ở

Vietnamese

↓

User gõ

Tokyo

↓

Không được tìm

Japanese.

III. Nguyên tắc số 1

Search

luôn theo

Language hiện tại.

Không search tất cả.

IV. Ví dụ

Website

/ja

↓

Search

学校

↓

Search

page_translations

WHERE language_id=JA
V. Không Search Parent

Sai

pages

title

Đúng

page_translations

title

content
VI. Search Fields

Ví dụ

Search

↓

title

↓

summary

↓

content

↓

keywords

↓

slug

Không search

created_at

id

updated_at

VII. Search API

Ví dụ

GET

/api/public/search

?q=visa

&lang=ja

↓

Language

↓

Filter.

VIII. API Response
{
    "success":true,

    "data":[

        {

            "type":"page",

            "title":"..."

        }

    ]
}

Không trả

mọi Translation.

IX. Search nhiều Module

Ví dụ

Search

↓

Pages

↓

News

↓

Services

↓

Schools

↓

FAQs

↓

Documents

↓

Một API.

X. Search Result

Ví dụ

Title

Summary

Thumbnail

URL

Type

↓

Không cần trả

toàn bộ Content.

XI. Search Weight

Ví dụ

Title

↓

100

Summary

↓

60

Keywords

↓

40

Content

↓

20

Title

quan trọng nhất.

XII. Search Slug

Slug

cũng nên search.

Ví dụ

study-japan

↓

Search được.

XIII. Search SEO Keywords

Nếu có

seo_keywords

↓

Search.

XIV. Search Attachment

PDF

↓

Tên File.

Không search Binary.

XV. Search Media

Search

↓

ALT

↓

Caption

↓

Description

Không search URL.

XVI. Search Draft

Public

↓

Không.

CMS

↓

Có.

XVII. Search Published

Public

↓

Published.

Member

↓

Published.

CMS

↓

mọi trạng thái.

XVIII. Search Permission

CMS

↓

Role.

Ví dụ

Editor

↓

Không search

User.

XIX. Search Deleted

Soft Delete

↓

Không search.

Archived

↓

Không.

---

### XX. Search History

Member

↓

Lưu.

Public

↓

Không cần.

XXI. Search Suggestion

Ví dụ

User gõ

stu

↓

Suggestion

Study

Student

Study Visa

Theo Language.

XXII. Search Highlight

Ví dụ

Study Abroad

↓

Study

Highlight.

XXIII. Search Index

Sau này

↓

OpenSearch

↓

Elasticsearch

↓

Meilisearch

↓

Typesense

↓

đều dùng được.

XXIV. Search Repository
Search Repository

↓

không query

Controller.

XXV. Search Service
Search Service

↓

Page Repository

↓

News Repository

↓

Service Repository

↓

School Repository
XXVI. Search Strategy

Không query

10 bảng

ở Controller.

↓

Service.

XXVII. Search Cache

Search

↓

Cache theo

language

+

keyword

Ví dụ

ja_tokyo

vi_tokyo
XXVIII. Search URL

Ví dụ

/search?q=visa

↓

Language

↓

Router.

Không dùng

?q=visa&lang=...

cho Public Website.

API mới dùng

lang.

XXIX. CMS Search

CMS

↓

Có Filter

Language

Status

Author

Category

Date

---

### XXX. Kiến trúc
Browser
      │
      ▼
Search API
      │
      ▼
Search Service
      │
      ▼
Repositories
      │
      ▼
Translation Tables
XXXI. Search với PostgreSQL

Giai đoạn đầu không cần Elasticsearch.

Đề xuất:

PostgreSQL Full Text Search

Sử dụng:

tsvector
tsquery
GIN Index

Ví dụ:

to_tsvector('simple', title || ' ' || summary || ' ' || content)

Sau này khi dữ liệu lớn (trên vài trăm nghìn bản ghi) mới chuyển sang OpenSearch hoặc Elasticsearch.

XXXII. Search theo từng ngôn ngữ

Không nên tạo một cột search_vector dùng chung.

Mỗi Translation sẽ có:

page_translations

search_vector

Ví dụ

| language | search_vector |
| -------- | ------------- |
| ja       | tsvector      |
| vi       | tsvector      |
| en       | tsvector      |

Như vậy việc tìm kiếm luôn đúng theo ngôn ngữ.


---

### XXXIII. Search Index Update

Mỗi khi:

Publish Translation
Update Translation
Restore Translation

↓

Update lại search_vector.

Không rebuild toàn bộ.

XXXIV. Future Search Engine

Kiến trúc của dự án sẽ cho phép thay Repository:

SearchService
        │
        ├── PostgreSQLSearchRepository
        │
        └── ElasticSearchRepository

Controller không cần sửa.

---

### XXXV. Checklist

Sau bài này toàn bộ dự án thống nhất:

- ✅ Search luôn theo ngôn ngữ hiện tại.
- ✅ Chỉ tìm trong bảng *_translations.
- ✅ Public chỉ tìm nội dung Published.
- ✅ CMS có thể tìm mọi trạng thái.
- ✅ Search hỗ trợ nhiều module qua một API.
- ✅ Title có trọng số cao nhất.
- ✅ Hỗ trợ tìm theo slug và SEO keywords.
- ✅ Giai đoạn đầu dùng PostgreSQL Full Text Search.
- ✅ Mỗi Translation có search_vector riêng.
- ✅ Thiết kế sẵn để sau này thay bằng OpenSearch/Elasticsearch.

---

### Điều chỉnh để phù hợp với kiến trúc BIGINT + PostgreSQL của dự án

Có một điểm mình muốn bổ sung để đồng bộ với các Phase trước.

Thay vì tạo search_vector trong mọi bảng *_translations, mình khuyến nghị chuẩn hóa theo một quy ước:

- Mỗi bảng có nội dung tìm kiếm (page_translations, news_translations, service_translations, school_translations...) đều có:
    - search_document (tsvector)
    - GIN Index trên search_document

Điều này giúp toàn bộ migration, trigger và repository dùng chung một tên cột, giảm rất nhiều mã lặp. Sau này nếu chuyển sang OpenSearch hoặc Elasticsearch, SearchService chỉ cần thay đổi implementation mà không ảnh hưởng Controller hay API. Đây là hướng mình đề xuất áp dụng thống nhất cho toàn bộ hệ thống.

---