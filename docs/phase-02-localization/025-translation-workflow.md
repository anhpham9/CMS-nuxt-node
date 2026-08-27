## Bài 025 - Translation Workflow & CMS UI

### I. Mục tiêu

Sau bài này chúng ta sẽ thống nhất:

Translation được tạo như thế nào
Editor làm việc ra sao
Người dịch làm việc ra sao
Review
Publish
CMS hiển thị thế nào

---

### II. Một Page không đồng nghĩa với một Translation

Ví dụ

About Company

↓

Có

Japanese

Vietnamese

English

Ba Translation.

Không phải ba Page.

CMS luôn quản lý

Page

↓

Translations

---

### III. Không tạo Translation tự động

Ví dụ

Admin tạo

Page

↓

About Company

Không nên

↓

tự tạo

VI

JA

EN

KO

4 bản dịch rỗng.

Chỉ tạo khi cần.

Ví dụ

Page

↓

Japanese

↓

Sau này

↓

Add Translation

↓

Vietnamese

↓

Add Translation

↓

English

↓

Add Translation

↓

Chinese


Đây là cách CMS Enterprise hoạt động.

---

### IV. Translation Lifecycle

Một Translation luôn đi qua các bước


Draft

↓

In Review

↓

Approved

↓

Published

↓

Archived


Không publish ngay.

---

### V. Workflow của dự án

Mình đề xuất


Draft

↓

Review

↓

Published

↓

Archived


Không cần quá nhiều bước.

Sau này nếu cần

Approval

Legal Review

QA

thì bổ sung.

---

### VI. Translation Status

Status thuộc Translation.

Không thuộc Page.

Ví dụ


Page

↓

About


Japanese

↓

Published

Vietnamese

↓

Review

English

↓

Draft

Hoàn toàn bình thường.

---

### VII. CMS Page List

CMS


Pages


Hiển thị

|Title|Languages|
|-------|----------|
|About|JA ✅ VI 🟡 EN ⚪|

Không tạo


About JA

About EN

About VI


---

### VIII. Page Detail

Khi mở


About


CMS


General
SEO
Permissions
History
Translations


↓

Translations


Japanese

Published

Vietnamese

Review

English

Draft


---

### IX. Translation List

Ví dụ


Translations

Japanese

Vietnamese

English


Mỗi Translation


Edit

Publish

Archive

Delete


---

### X. Add Translation

Admin

↓

Click


Add Translation


↓

Popup


Language

▼

Vietnamese


↓

Create.

---

Không được tạo

Japanese lần hai.

---

### XI. Chỉ hiển thị Language chưa tồn tại

Ví dụ

Page

đã có


JA

VI


↓

Popup


English

Chinese


Không hiển thị

Japanese.

---

### XII. Copy From

Một tính năng rất hay.

Ví dụ

Tạo

English

↓

CMS hỏi


Copy From

Japanese

Vietnamese


↓

Chọn

Japanese

↓

Copy toàn bộ.

↓

Người dịch sửa.

---

Không cần nhập từ đầu.

---

### XIII. Empty Translation

Có thể tạo

Translation

↓

rỗng.

Ví dụ


Title

(blank)

Content

(blank)


↓

Save Draft.

---

Không bắt buộc nhập ngay.

---

### XIV. Publish độc lập

Ví dụ

Japanese

↓

Publish

Website

↓

Có.

---

Vietnamese

↓

Draft

↓

Website

↓

Không có.

---

Không ảnh hưởng nhau.

---

### XV. Translation History

Mỗi Translation

↓

History riêng.

Ví dụ


Japanese

↓

v1

↓

v2

↓

v3


---

Vietnamese

↓


v1

↓

v2


Không dùng chung.

---

### XVI. Người dịch

Permission

Ví dụ


Translator


↓

Được


Edit Translation


Không được


Delete Page


---

### XVII. Reviewer

Permission


Review Translation


↓

Approve

↓

Publish.

---

### XVIII. Notification

Ví dụ

Translator

↓

Save

↓

Review

↓

Reviewer nhận

Notification.

---

Reviewer

↓

Publish.

↓

Editor nhận

Notification.

---

Workflow rõ ràng.

---

### XIX. Translation Completion

CMS nên hiển thị


About

75%


↓

Ví dụ

JA

✅

VI

✅

EN

❌

KO

❌

↓

2/4

=

50%

---

### XX. Dashboard

Dashboard


Need Translation

42


↓


Review

18


↓


Published

152


Rất hữu ích.

---

### XXI. Không xóa Translation

Nếu đã Publish.

↓

Không Delete.

↓

Archive.

Để giữ History.

---

### XXII. Duplicate Translation

Ví dụ


About

↓

Copy

↓

English

↓

Copy từ Japanese.


Không phải tạo mới.

---

### XXIII. Translation Matrix

CMS đẹp thường hiển thị

|Language|Status|
|-----------|---------|
|Japanese|🟢|
|Vietnamese|🟢|
|English|🟡|
|Chinese|⚪|

Nhìn một lần biết ngay.

---

### XXIV. Bulk Translation

Admin

↓

Chọn


20 Pages


↓


Create English Translation


↓

CMS tạo Draft.

Rất hữu ích.

---

### XXV. Machine Translation

Sau này

AI

↓

Google Translate

↓

OpenAI

↓

DeepL

↓

Create Draft.

Không Publish.

Editor vẫn phải kiểm tra.

---

### XXVI. CMS Navigation


Pages


↓


About


↓


Translations


↓


Japanese
Vietnamese
English


Không tạo


About JA

About EN

About VI


---

### XXVII. Translation Lock

Ví dụ

Editor A

↓

Edit

Japanese.

↓

Editor B

↓

Mở.

↓

CMS báo


Locked by

Nguyễn Văn A


Tránh ghi đè.

---

### XXVIII. Versioning

Một Translation

↓

Version riêng.


JA

v1

v2

v3

EN

v1

v2


Không dùng Version chung.

---

### XXIX. Kiến trúc tổng thể

Pages
│
▼
Translations
│
├── Japanese
├── Vietnamese
├── English
│
▼
Workflow
│
├── Draft
├── Review
├── Published
└── Archived


---

### XXX. Checklist

Sau bài này chúng ta thống nhất:

✅ Translation được tạo khi cần.

✅ Không tạo Translation rỗng cho tất cả Language.

✅ Translation có Workflow riêng.

✅ Translation có Version riêng.

✅ Translation có History riêng.

✅ Translation có Permission riêng.

✅ Translation có Notification riêng.

✅ Translation có Lock riêng.

✅ Translation được Publish độc lập.

✅ Dashboard hiển thị tiến độ dịch.

---

### XXXI. Điều chỉnh cho phù hợp với hệ thống của bạn

Dựa trên toàn bộ kiến trúc CMS mà chúng ta đã xây dựng (Public, Member, Admin, Workflow Engine, Media Manager...), mình đề xuất **một chuẩn workflow thống nhất cho tất cả các module**, không chỉ Translation.

Thay vì chỉ có `translation_workflow`, toàn bộ hệ thống sẽ dùng chung một trạng thái chuẩn:

Draft
↓
In Review
↓
Approved
↓
Published
↓
Archived


Tuy nhiên:

- **Đối với các module đơn giản** (Pages, News, Services...) bạn có thể cấu hình bỏ qua bước `Approved`, tức là `Review → Published`.
- **Đối với Translation**, trạng thái luôn áp dụng **trên từng bản dịch**, không phải trên Page gốc.
- Sau này khi đến **Phase Workflow Engine**, chúng ta sẽ thiết kế một engine dùng chung để Page, News, Translation, Form, Media... đều sử dụng cùng cơ chế workflow thay vì mỗi module tự xây dựng riêng.

Như vậy, Translation Workflow ở bài này chính là một trường hợp áp dụng (use case) của Workflow Engine tổng thể mà chúng ta đã lên kế hoạch ở Giai đoạn 1. Điều này giúp toàn bộ kiến trúc đồng nhất và tránh trùng lặp logic giữa các module.

---