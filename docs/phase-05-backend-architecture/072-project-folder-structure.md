## Bài 072 — Project Folder Structure

---

### I. Mục tiêu

Sau bài này bạn phải biết:

Repository nên có những thư mục nào.
Thư mục nào dành cho Backend.
Thư mục nào dành cho Frontend.
Database nên để ở đâu.
Script nên để ở đâu.
Tài liệu nên để ở đâu.
Thư mục nào được commit lên Git.
Thư mục nào không nên commit.
II. Vì sao phải thiết kế Repository trước?

Rất nhiều dự án Express bắt đầu như sau:

server/
    app.js
    routes/
    controllers/
    models/

6 tháng sau:

controllers/
    120 files

services/
    200 files

helpers/
    180 files

utils/
    250 files

Không ai biết file nào nằm ở đâu.

Đó là điều chúng ta sẽ tránh.

III. Repository là gì?

Repository ở đây không phải Repository Pattern.

Repository là:

Git Repository

Toàn bộ mã nguồn của dự án.

Ví dụ:

duhoctgg/

Đây là thư mục gốc.

IV. Kiến trúc Repository

Khuyến nghị:

duhoctgg/
│
├── backend/
├── frontend/
├── database/
├── docs/
├── scripts/
├── deploy/
├── shared/
│
├── .gitignore
├── README.md
├── LICENSE
└── docker-compose.yml

Đây sẽ là cấu trúc chuẩn cho toàn bộ dự án.

V. backend/

Chứa toàn bộ Backend.

Ví dụ:

backend/

package.json

src/

tests/

Không chứa:

Frontend
SQL Script
Tài liệu
VI. frontend/

Chứa Nuxt.

Ví dụ:

frontend/

package.json

app.vue

pages/

components/

Frontend độc lập.

VII. database/

Không đặt SQL trong Backend.

Khuyến nghị:

database/

migrations/

seeds/

functions/

views/

backup/

erd/

Sau này:

DBA
DevOps

rất dễ làm việc.

VIII. docs/

Đây là nơi bạn đang xây dựng.

Ví dụ:

docs/

phase-01

phase-02

phase-03

...

Không để Documentation lẫn trong Backend.

IX. scripts/

Các Script dùng chung.

Ví dụ:

scripts/

backup-db.sh

restore-db.sh

deploy.sh

lint.sh

build.sh

generate-api.js

Không đặt trong:

backend/scripts

nếu Script phục vụ toàn bộ dự án.

X. deploy/

Chứa tài nguyên triển khai.

Ví dụ:

deploy/

nginx/

pm2/

systemd/

docker/

ssl/

Đây là nơi lưu:

Nginx config
PM2 ecosystem
Dockerfile
Docker Compose mở rộng
SSL Template
XI. shared/

Chứa tài nguyên dùng chung.

Ví dụ:

shared/

uploads/

logs/

temp/

cache/

Nếu sau này:

Backend

↓

Worker

↓

Scheduler

cùng dùng.

XII. README.md

Không chỉ có:

How to install

Mà nên gồm:

Giới thiệu
Công nghệ
Cấu trúc
Cách chạy
Cách Build
Quy tắc Branch
Link tài liệu
XIII. .gitignore

Không commit:

node_modules/

.env

logs/

temp/

coverage/

dist/
XIV. docker-compose.yml

Đặt ở Root.

Ví dụ:

backend

frontend

postgres

redis

Không để:

backend/docker-compose.yml
XV. Cấu trúc hoàn chỉnh
duhoctgg/
│
├── backend/
│
├── frontend/
│
├── database/
│
├── docs/
│
├── scripts/
│
├── deploy/
│
├── shared/
│
├── .gitignore
│
├── README.md
│
└── docker-compose.yml
XVI. Cấu trúc backend/

Tạm thời chỉ nhìn tổng quan.

backend/

src/

tests/

package.json

package-lock.json

Chưa học

src/

vì sẽ học từ bài 073 trở đi.

XVII. Cấu trúc database/

Khuyến nghị

database/

migrations/

seeds/

functions/

views/

procedures/

triggers/

backup/

erd/

Sau này có thể thêm:

benchmark/

fixtures/
XVIII. Cấu trúc deploy/
deploy/

docker/

nginx/

pm2/

ssl/

systemd/

Không để:

config/

vì dễ nhầm với Config của Backend.

XIX. Cấu trúc scripts/
scripts/

backup/

restore/

build/

deploy/

maintenance/

Script càng nhiều càng nên chia thư mục.

XX. Cấu trúc docs/

Khuyến nghị:

docs/

architecture/

api/

database/

deployment/

development/

phase-01/

phase-02/

...

Ngoài bộ tài liệu học tập, sau này có thể thêm:

ADR (Architecture Decision Records)
API Guide
Coding Convention

---

### XXI. Repository Standards

Một Repository chỉ nên chứa:

Source Code
Documentation
Deployment
Database
Script

Không nên chứa:

movie/

music/

zip/

backup_old/

test123/

---

### XXII. Monorepo hay Multi-repo?

Dự án của bạn nên dùng:

Monorepo

Lý do:

Frontend luôn đi cùng Backend.
Database Migration cùng Version.
Documentation cùng Version.
Deploy cùng Version.

Điều này rất phù hợp với quy mô hiện tại.

XXIII. Git Branch

Khuyến nghị:

main

develop

feature/*

hotfix/*

release/*

Đây sẽ được học kỹ ở Phase CI/CD.

XXIV. Version

Khuyến nghị dùng Semantic Versioning:

1.0.0

Không dùng:

Final

Final2

Final_new
XXV. Không đặt tài liệu trong Backend

Sai

backend/docs

Đúng

docs/

Tài liệu là tài sản của toàn bộ dự án, không chỉ Backend.

XXVI. Không đặt Script trong Backend nếu dùng chung

Sai

backend/scripts

Đúng

scripts/

Ví dụ:

deploy.sh

có thể dùng cho:

Backend
Frontend
Database
XXVII. Không đặt Upload trong Repository

Nếu dùng Cloudinary:

Sai

uploads/

chứa ảnh thật.

Đúng:

Cloudinary lưu ảnh.

Repository chỉ có:

shared/temp

cho file tạm trong quá trình xử lý.

---

### XXVIII. Cấu trúc Repository hoàn chỉnh
duhoctgg/
│
├── backend/
├── frontend/
├── database/
│   ├── migrations/
│   ├── seeds/
│   ├── functions/
│   ├── views/
│   ├── procedures/
│   ├── triggers/
│   ├── backup/
│   └── erd/
│
├── docs/
│
├── scripts/
│
├── deploy/
│
├── shared/
│
├── README.md
├── .gitignore
└── docker-compose.yml

---

### XXIX. Điều chỉnh theo dự án của bạn

Ở các cuộc trao đổi trước, chúng ta từng dùng cấu trúc triển khai trên VPS:

/home/deploy/apps/duhoctgg/
├── repo/
├── deploy/
└── shared/

Điều này không mâu thuẫn với bài học hôm nay.

Cần phân biệt:

#### Cấu trúc Repository (Git)

duhoctgg/
├── backend/
├── frontend/
├── database/
├── docs/
...

Đây là những gì được quản lý bằng Git.

#### Cấu trúc trên Server (Deployment)

/home/deploy/apps/duhoctgg/
├── repo/      ← clone Git repository
├── deploy/    ← bản build đang chạy
└── shared/    ← .env, logs, uploads tạm...

Đây là kiến trúc triển khai (Deployment Architecture), sẽ được học chi tiết ở Phase 11 – Infrastructure & Deployment.

---

### XXX. Checklist

Sau bài này, chúng ta đã thống nhất:

✅ Dự án sử dụng Monorepo.
✅ Repository có cấu trúc ổn định ngay từ đầu.
✅ Backend, Frontend, Database, Docs, Scripts, Deploy được tách riêng.
✅ Chưa đi vào cấu trúc src/ của Backend.
✅ Cấu trúc Git Repository và cấu trúc triển khai trên VPS là hai khái niệm khác nhau.

---

### 

---

### 