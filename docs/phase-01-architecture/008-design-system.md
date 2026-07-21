## Bài 008 - Design System & UI Component Library

**Mục tiêu bài này**

Xây dựng toàn bộ UI theo kiểu của:

Ant Design

Vuetify

Chakra UI

Shadcn

nhưng là Design System của riêng bạn.

---

**Kiến trúc**

```Bash
frontend/

components/

    ui/
        Button/
        Input/
        Card/
        Modal/
        Badge/
        Table/
        Select/
        Checkbox/
        Radio/
        Alert/
        Toast/
        Avatar/
        Tabs/
        Pagination/

assets/

    css/

        tokens.css
        colors.css
        dark.css
        components.css

composables/

    useTheme.ts
    useColor.ts

stores/

    theme.ts

plugins/

    theme.client.ts
```

---

### 1. Triết lý

Không viết CSS kiểu

```Bash
.btn-red

.btn-blue

.btn-green

.btn-black
```

mà chỉ dùng

```Bash

Button

variant

size

color
```

giống Tailwind.

---

### 2. Thiết kế Token

Không dùng màu trực tiếp.

Sai

```CSS
background:#ff0000;
```

Đúng

```CSS
background:var(--primary);
```

---

### 3. tokens.css

```CSS
:root{

--primary:#1976d2;
--primary-hover:#1565c0;

--secondary:#f5f5f5;

--success:#2e7d32;
--warning:#f9a825;
--danger:#d32f2f;

--text:#222;

--border:#ddd;

--radius:8px;

--shadow-sm:0 2px 4px rgba(0,0,0,.1);

--shadow-md:0 8px 20px rgba(0,0,0,.12);

}
```

Sau này Admin chỉ cần đổi DB.

---

### 4. Dark Token

```CSS
.dark{

--primary:#5ea8ff;

--secondary:#2b2b2b;

--text:#ffffff;

--border:#555;

--background:#1b1b1b;

}
```

Không sửa component.

---

### 5. Button Design

Button chỉ có 1 component.

Không có

```Bash
PrimaryButton

DangerButton

BlueButton

RedButton
```

Chỉ có

```Bash
Button.vue
```

---

Props

```Bash
variant

size

color

loading

disabled

icon

block

rounded
```

Ví dụ

```Bash
<Button>

<Button
variant="solid">

<Button
variant="outline">

<Button
variant="ghost">

<Button
variant="text">
```

---

Color

```Bash
primary

secondary

success

warning

danger

info
```

---

Size

```Bash

xs

sm

md

lg

xl
```

---

HTML

```HTML
<button
class="btn"
:class="[

`btn-${variant}`,

`btn-${size}`,

`btn-${color}`,

{

loading,

disabled,

block,

rounded

}

]"
>

<slot/>

</button>

```

---

CSS

```CSS
.btn{

display:flex;

align-items:center;

justify-content:center;

gap:.5rem;

cursor:pointer;

transition:.2s;

}
```

---

Solid

```CSS
.btn-solid{

background:var(--primary);

color:white;

}
```

---

Outline

```CSS
.btn-outline{

border:1px solid var(--primary);

background:white;

color:var(--primary);

}
```

---

Ghost

```CSS
.btn-ghost{

background:transparent;

}
```

---

Text

```CSS
.btn-text{

background:none;

}
```

---

Size

```CSS
.btn-xs{

height:28px;

padding:0 10px;

font-size:12px;

}

.btn-sm{

height:34px;

}

.btn-md{

height:40px;

}

.btn-lg{

height:48px;

}

.btn-xl{

height:56px;

}
```

---

Color

```CSS
.btn-danger{

--primary:#d32f2f;

}

.btn-success{

--primary:#43a047;

}
```

---

Loading

```Bash
<Button loading>

↓

spinner

Loading...

```

---

Block

```
<Button block>

↓

width:100%;
```

---

Rounded

```
<Button rounded>

↓

border-radius:999px;
```

---

### 6. Input Component

```Bash
Input.vue
```

Props

```Bash
modelValue

label

placeholder

type

error

disabled

readonly

prefix

suffix

clearable
```

Ví dụ

```HTML
<Input

v-model="email"

label="Email"

placeholder="Nhập email"

/>
```

---

### 7. Card

```HTML
<Card>

<CardHeader/>

<CardBody/>

<CardFooter/>

</Card>
```

---

### 8. Badge

```HTML
<Badge>

<Badge color="success">

<Badge color="danger">
```

---

### 9. Alert

```HTML
<Alert>

<Alert type="success">

<Alert type="danger">

<Alert type="warning">
```

---

### 10. Modal

```HTML
<Modal

v-model="show">

...
```

Props

```
width

fullscreen

persistent

loading
```

---

### 11. Table

```HTML
DataTable.vue
```

Props

```HTML
rows

columns

loading

pagination

striped

hover

bordered
```

Ví dụ

```HTML
<DataTable

:columns="columns"

:rows="users"

/>
```

Sau này chỉ thay component.

---

### 12. Avatar

```HTML
<Avatar/>

<Avatar size="lg"/>

<Avatar rounded/>

<Avatar square/>
```

---

### 13. Tabs

```HTML
<Tabs>

<Tab/>

<Tab/>

</Tabs>
```

---

### 14. Pagination

```HTML
<Pagination

:page="1"

:total="100"

/>
```

---

### 15. Empty State

```HTML
<Empty>

Không có dữ liệu

</Empty>
```

---

### 16. Loading

```HTML
<Loading/>

<PageLoading/>

<TableLoading/>

<ButtonLoading/>
```

---

### 17. Skeleton

```HTML
<Skeleton/>

<SkeletonAvatar/>

<SkeletonCard/>
```

---

### 18. Toast

```HTML
useToast().success()

useToast().error()

useToast().warning()
```

---

### 19. Icon Wrapper

Không import FontAwesome ở khắp nơi.

```HTML
<Icon

name="user"

/>
```

Sau này muốn đổi Heroicons chỉ sửa một chỗ.

---

### 20. Form

```HTML
<Form>

<FormItem>

<Input/>

</FormItem>

</Form>
```

---

### Folder hoàn chỉnh

```Bash
components/

ui/

    Button/
        Button.vue
        ButtonGroup.vue

    Input/
        Input.vue
        Textarea.vue
        PasswordInput.vue

    Select/

    Checkbox/

    Radio/

    Switch/

    Badge/

    Avatar/

    Alert/

    Modal/

    Drawer/

    Card/

    Table/

    Pagination/

    Tabs/

    Tooltip/

    Popover/

    Dropdown/

    Breadcrumb/

    Empty/

    Skeleton/

    Loading/

    Toast/

    Icon/
```

---