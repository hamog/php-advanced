# توسعه بخش مقالات و نمایش آن‌ها در وب‌سایت

## ۱. دریافت مقالات همراه با نام دسته‌بندی (JOIN)

در بخش مدیریت مقالات، هنگام نمایش فهرست مقالات، علاوه بر اطلاعات هر مقاله، به نام دسته‌بندی آن نیز نیاز داریم.

از آنجا که اطلاعات مقالات و دسته‌بندی‌ها در دو جدول مجزا ذخیره شده‌اند، برای دریافت اطلاعات موردنیاز باید از دستور `JOIN` در SQL استفاده کنیم.

فرض کنیم ساختار جداول به این صورت باشد:

**جدول posts**

| id | title | category_id |
|---|---|---|
| 1 | آموزش PHP | 1 |
| 2 | آموزش Laravel | 2 |
| 3 | آموزش SQL | 1 |

**جدول categories**

| id | name |
|---|---|
| 1 | برنامه‌نویسی |
| 2 | آموزش فریم‌ورک |

ارتباط بین این دو جدول از طریق ستون `category_id` در جدول `posts` و ستون `id` در جدول `categories` برقرار می‌شود.

### استفاده از LEFT JOIN

در مدل Post متد `getAll` را به شکل زیر پیاده‌سازی کردیم:

```php
public function getAll(): array
{
    return $this->db->select(
        "SELECT posts.*, categories.name AS category_name
                FROM `{$this->table}`
                LEFT JOIN categories ON categories.id = posts.category_id
                ORDER BY `created_at` DESC",
        []
    );
}
```

در این کوئری چند نکته جدید وجود دارد:

**۱. استفاده از LEFT JOIN**

با استفاده از `LEFT JOIN` تمام مقالات نمایش داده می‌شوند؛ حتی اگر مقاله‌ای دسته‌بندی نداشته باشد.

اگر از `INNER JOIN` استفاده می‌کردیم، فقط مقالاتی نمایش داده می‌شدند که دسته‌بندی متناظر داشته باشند.

**۲. استفاده از نام جدول قبل از نام ستون**

در عبارت زیر:

```sql
categories.id = posts.category_id
```

نام جدول را قبل از نام ستون قرار داده‌ایم تا مشخص باشد هر ستون متعلق به کدام جدول است.

این کار به‌خصوص زمانی اهمیت دارد که دو جدول دارای ستون‌هایی با نام یکسان باشند؛ مثلاً هر دو جدول ستون `id` داشته باشند.

**۳. استفاده از AS**

```sql
categories.name AS category_name
```

با استفاده از `AS` برای ستون `name` یک نام مستعار به نام `category_name` تعریف کرده‌ایم.

به این ترتیب در خروجی کوئری می‌توانیم به‌جای `name` از `category_name` استفاده کنیم:

```php
$post['category_name'];
```

**۴. استفاده از ORDER BY**

```sql
ORDER BY created_at DESC
```

با استفاده از `ORDER BY` ترتیب نمایش مقالات را مشخص کرده‌ایم.

کلمه `DESC` به معنی مرتب‌سازی نزولی است؛ بنابراین جدیدترین مقالات ابتدا نمایش داده می‌شوند.

---

## ۲. دریافت دسته‌بندی‌ها در فرم ایجاد و ویرایش مقاله

هنگام ایجاد یا ویرایش مقاله، باید امکان انتخاب دسته‌بندی را نیز در اختیار کاربر قرار دهیم.

برای این کار در PostController یک متد خصوصی به نام `getAllCategories` ایجاد کردیم:

```php
private function getAllCategories(): array
{
    $category = new Category();

    return $category->getAll();
}
```

این متد یک نمونه از مدل Category ایجاد کرده و با استفاده از متد `getAll`، تمام دسته‌بندی‌ها را دریافت می‌کند.

استفاده از این متد در اکشن `create` به شکل زیر است:

```php
public function create(): void
{
    $categories = $this->getAllCategories();

    $this->view(
        'admin.post.create',
        ['categories' => $categories],
        'admin'
    );
}
```

در اینجا ابتدا دسته‌بندی‌ها را دریافت کرده و سپس آن‌ها را به View ارسال می‌کنیم تا در فرم ایجاد مقاله، داخل یک فهرست انتخابی (Select) نمایش داده شوند.

### استفاده مجدد از متد در بخش‌های مختلف

یکی از مزایای ایجاد متد `getAllCategories` این است که دیگر نیازی نیست کد دریافت دسته‌بندی‌ها را در چند قسمت مختلف تکرار کنیم.

برای مثال در اکشن `edit` نیز از همین متد استفاده می‌کنیم.

---

## ۳. بررسی وجود مقاله در هنگام ویرایش

در اکشن `edit` علاوه بر دریافت اطلاعات مقاله، باید بررسی کنیم که آیا مقاله موردنظر واقعاً در دیتابیس وجود دارد یا خیر.

```php
public function edit(int $id): void
{
    $query = $this->post->query(
        'SELECT posts.*, categories.name AS category_name
         FROM posts
         LEFT JOIN categories ON categories.id = posts.category_id
         WHERE posts.id = ' . $id
    );

    $post = $query->fetch();

    if (!$post) {
        $this->redirect('/posts', [
            'error' => 'مقاله انتخاب شده پیدا نشد!'
        ]);

        return;
    }

    $categories = $this->getAllCategories();

    $this->view(
        'admin.post.edit',
        [
            'post' => $post,
            'categories' => $categories
        ],
        'admin'
    );
}
```

در این متد از دستور `WHERE` برای دریافت مقاله‌ای با شناسه مشخص استفاده کرده‌ایم.

سپس با استفاده از متد `fetch` اطلاعات یک رکورد را دریافت می‌کنیم.

اگر مقاله‌ای با شناسه موردنظر وجود نداشته باشد، خروجی `fetch` برابر `false` خواهد بود.

بنابراین با استفاده از شرط زیر وجود مقاله را بررسی می‌کنیم:

```php
if (!$post) {
    // مقاله پیدا نشد
}
```

در صورت پیدا نشدن مقاله، کاربر را به صفحه فهرست مقالات هدایت کرده و پیام خطا نمایش می‌دهیم.

**نکته:** در این مثال، پارامتر `$id` از نوع `int` تعریف شده است. با این حال بهتر است برای اجرای کوئری از پارامترهای قابل‌اتصال (Prepared Statements) استفاده کنیم تا روش اجرای کوئری در برابر SQL Injection نیز ایمن باشد.

نسخه پیشنهادی:

```php
$query = $this->post->query(
    'SELECT posts.*, categories.name AS category_name
     FROM posts
     LEFT JOIN categories ON categories.id = posts.category_id
     WHERE posts.id = ?',
    [$id]
);
```

---

## ۴. تفکیک Routeهای مربوط به سایت و پنل مدیریت

با اضافه شدن بخش مقالات، تعداد Routeهای پروژه بیشتر شده است. برای مدیریت بهتر آن‌ها، Routeها را بر اساس نوع درخواست HTTP و بخش مربوطه دسته‌بندی کرده‌ایم.

ساختار فایل `routes/web.php` به شکل زیر است:

```php
<?php

use App\Controllers\Admin\CategoryController;
use App\Controllers\Admin\DashboardController;
use App\Controllers\Admin\PostController;
use App\Controllers\HomeController;

return [
    'GET' => [
        /******** site get routes ********/
        '/' => [HomeController::class, 'index'],

        /******** admin get routes ********/
        '/dashboard' => [DashboardController::class, 'index'],

        // categories
        '/categories' => [CategoryController::class, 'index'],
        '/categories/create' => [CategoryController::class, 'create'],
        '/categories/edit/([0-9]+)' => [CategoryController::class, 'edit'],

        // posts
        '/posts' => [PostController::class, 'index'],
        '/posts/create' => [PostController::class, 'create'],
        '/posts/edit/([0-9]+)' => [PostController::class, 'edit'],
    ],

    'POST' => [
        /******** site post routes ********/

        /******** admin post routes ********/

        // categories
        '/categories/store' => [CategoryController::class, 'store'],
        '/categories/update/([0-9]+)' => [CategoryController::class, 'update'],
        '/categories/delete/([0-9]+)' => [CategoryController::class, 'delete'],

        // posts
        '/posts/store' => [PostController::class, 'store'],
        '/posts/update/([0-9]+)' => [PostController::class, 'update'],
        '/posts/delete/([0-9]+)' => [PostController::class, 'delete'],
    ]
];
```

در این ساختار، Routeها بر اساس دو معیار دسته‌بندی شده‌اند:

- نوع درخواست HTTP: شامل GET و POST
- بخش مربوطه: شامل سایت و پنل مدیریت

### تفاوت GET و POST در Routeها

به‌طور کلی:

- از GET برای دریافت اطلاعات و نمایش صفحات استفاده می‌کنیم.
- از POST برای ارسال اطلاعات و انجام عملیات‌هایی مانند ایجاد، ویرایش و حذف استفاده می‌کنیم.

برای مثال:

| آدرس | نوع درخواست | عملکرد |
|---|---|---|
| `/posts` | GET | نمایش فهرست مقالات |
| `/posts/create` | GET | نمایش فرم ایجاد مقاله |
| `/posts/store` | POST | ذخیره مقاله جدید |
| `/posts/edit/5` | GET | نمایش فرم ویرایش مقاله شماره ۵ |
| `/posts/update/5` | POST | ویرایش مقاله شماره ۵ |
| `/posts/delete/5` | POST | حذف مقاله شماره ۵ |

### استفاده از Regular Expression در Routeها

در آدرس زیر:

```php
'/posts/edit/([0-9]+)' => [PostController::class, 'edit']
```

از عبارت منظم (Regular Expression) برای دریافت شناسه مقاله استفاده کرده‌ایم.

قسمت `([0-9]+)` به این معنی است که در این بخش از آدرس، یک یا چند رقم عددی قرار می‌گیرد.

برای مثال آدرس‌های زیر با این الگو مطابقت دارند:

```text
/posts/edit/1
/posts/edit/25
/posts/edit/150
```

مقدار شناسه از طریق Router استخراج شده و به‌عنوان آرگومان به متد `edit` ارسال می‌شود.

---

## ۵. پیاده‌سازی صفحه اصلی وب‌سایت و نمایش آخرین مقالات

پس از تکمیل بخش مدیریت مقالات، به سراغ پیاده‌سازی صفحه اصلی وب‌سایت رفتیم.

برای این کار در HomeController متد `index` را توسعه دادیم تا آخرین مقالات را از دیتابیس دریافت کرده و نمایش دهد.

همچنین قابلیت جستجو بر اساس عنوان مقاله را نیز به این صفحه اضافه کردیم.

کد HomeController:

```php
<?php

namespace App\Controllers;

use App\Models\Post;
use Core\Libraries\Controller;

class HomeController extends Controller
{
    public function index(): void
    {
        $search = $_GET['q'] ?? null;

        $post = new Post();

        $sql = "SELECT posts.*, categories.name AS category_name
                FROM posts
                LEFT JOIN categories ON categories.id = posts.category_id";

        if ($search) {
            $sql .= " WHERE posts.title LIKE '%{$search}%'";
        }

        $sql .= " ORDER BY posts.created_at DESC LIMIT 3";

        $query = $post->query($sql);

        $posts = $query->fetchAll();

        $this->view('home.index', ['posts' => $posts]);
    }
}
```

در این متد چند مفهوم جدید وجود دارد که آن‌ها را بررسی می‌کنیم.

### دریافت اطلاعات از طریق GET

```php
$search = $_GET['q'] ?? null;
```

با استفاده از آرایه سراسری `$_GET` می‌توانیم اطلاعات ارسال‌شده از طریق Query String آدرس را دریافت کنیم.

برای مثال اگر کاربر آدرس زیر را باز کند:

```text
http://localhost/?q=php
```

مقدار `php` در متغیر `$search` قرار می‌گیرد.

عملگر `??` نیز عملگر Null Coalescing نام دارد.

این عملگر بررسی می‌کند که آیا کلید موردنظر وجود دارد و مقدار آن `null` نیست یا خیر. اگر وجود نداشته باشد، مقدار سمت راست یعنی `null` برگردانده می‌شود.

### استفاده از LIKE برای جستجو

```sql
WHERE posts.title LIKE '%php%'
```

از دستور `LIKE` در SQL برای جستجوی متنی استفاده می‌کنیم.

در این مثال، تمام مقالاتی که عبارت `php` در عنوان آن‌ها وجود داشته باشد، انتخاب می‌شوند.

علامت `%` در SQL یک Wildcard است و می‌تواند جایگزین صفر یا چند کاراکتر شود.

برای مثال:

| عبارت جستجو | نتیجه احتمالی |
|---|---|
| `%php%` | مقالاتی که php در هر قسمتی از عنوان آن‌ها وجود دارد |
| `php%` | مقالاتی که عنوان آن‌ها با php شروع می‌شود |
| `%php` | مقالاتی که عنوان آن‌ها با php تمام می‌شود |

### محدود کردن تعداد نتایج با LIMIT

```sql
ORDER BY posts.created_at DESC LIMIT 3
```

با استفاده از `LIMIT 3` تعداد رکوردهای خروجی را به سه مورد محدود کرده‌ایم.

در نتیجه فقط سه مقاله آخر نمایش داده می‌شوند.

این کار برای صفحه اصلی وب‌سایت مناسب است؛ زیرا معمولاً نیازی نیست تمام مقالات در صفحه اصلی نمایش داده شوند.

### نکته مهم: جلوگیری از SQL Injection

در کد فعلی، مقدار `$search` مستقیماً داخل دستور SQL قرار گرفته است:

```php
$sql .= " WHERE posts.title LIKE '%{$search}%'";
```

این روش امن نیست؛ زیرا کاربر می‌تواند به‌جای عبارت جستجو، ورودی مخربی ارسال کند و ساختار کوئری را تغییر دهد.

برای جلوگیری از SQL Injection باید از Prepared Statements استفاده کنیم.

نسخه پیشنهادی متد:

```php
public function index(): void
{
    $search = $_GET['q'] ?? null;

    $post = new Post();

    $sql = "SELECT posts.*, categories.name AS category_name
            FROM posts
            LEFT JOIN categories ON categories.id = posts.category_id";

    $params = [];

    if ($search !== null && $search !== '') {
        $sql .= " WHERE posts.title LIKE ?";
        $params[] = '%' . $search . '%';
    }

    $sql .= " ORDER BY posts.created_at DESC LIMIT 3";

    $query = $post->query($sql, $params);

    $posts = $query->fetchAll();

    $this->view('home.index', ['posts' => $posts]);
}
```

در این روش، مقدار جستجو از طریق آرایه `$params` به کوئری ارسال می‌شود و PDO آن را به‌عنوان مقدار پارامتر در نظر می‌گیرد، نه بخشی از دستور SQL.

---

## ۶. نمایش مقالات در View صفحه اصلی

پس از دریافت مقالات در HomeController، آن‌ها را به View ارسال می‌کنیم:

```php
$this->view('home.index', ['posts' => $posts]);
```

در فایل View مربوط به صفحه اصلی، ابتدا یک اسلایدر با استفاده از Carousel بوت‌استرپ ایجاد کردیم.

اسلایدر شامل سه تصویر است که هرکدام می‌توانند به صفحه دلخواهی لینک شوند.

سپس بخش نمایش آخرین مقالات را پیاده‌سازی کردیم.

قسمت مهم این بخش:

```php
<?php foreach ($posts as $post): ?>

    <div class="col-12 col-md-6 col-lg-4 mb-4">

        <div class="card post-card h-100">

            <a href="article.html?id=1">
                <img
                    src="https://picsum.photos/id/1015/900/500"
                    class="card-img-top"
                    alt="<?= htmlspecialchars($post['title']) ?>"
                >
            </a>

            <div class="card-body">

                <h3 class="card-title h5">
                    <a href="article.html?id=1">
                        <?= htmlspecialchars($post['title']) ?>
                    </a>
                </h3>

                <p class="card-text">
                    <?= htmlspecialchars($post['body']) ?>
                </p>

            </div>

            <div class="card-footer bg-white border-0 post-date">
                تاریخ انتشار:
                <?= htmlspecialchars($post['created_at']) ?>
            </div>

        </div>

    </div>

<?php endforeach; ?>
```

### استفاده از foreach برای نمایش مقالات

از آنجا که چند مقاله از دیتابیس دریافت کرده‌ایم، با استفاده از حلقه `foreach` روی آرایه `$posts` حرکت می‌کنیم و اطلاعات هر مقاله را داخل یک کارت بوت‌استرپ نمایش می‌دهیم.

### استفاده از htmlspecialchars

در هنگام نمایش اطلاعات دریافت‌شده از دیتابیس، از تابع `htmlspecialchars` استفاده کرده‌ایم.

این تابع کاراکترهای خاص HTML را به معادل امن آن‌ها تبدیل می‌کند.

برای مثال اگر عنوان مقاله شامل کد HTML یا JavaScript باشد، به‌جای اجرای آن، به‌صورت متن نمایش داده می‌شود.

این کار یکی از روش‌های مهم جلوگیری از حملات XSS است.

**نکته:** در کد اولیه پروژه، عنوان و متن مقاله مستقیماً چاپ شده بودند. بهتر است برای تمام اطلاعات متنی که از دیتابیس دریافت می‌شوند و قرار است به‌صورت متن نمایش داده شوند، از `htmlspecialchars` استفاده کنیم.

همچنین در این مرحله لینک مقالات و تصاویر به‌صورت نمونه و ثابت قرار گرفته‌اند. در مراحل بعدی می‌توانیم لینک هر مقاله را بر اساس شناسه واقعی آن تولید کنیم.

---

## ۷. جلوگیری از دسترسی مستقیم به پوشه‌های داخلی پروژه با htaccess

یکی دیگر از کارهایی که در این مرحله انجام دادیم، افزایش امنیت ساختار فایل‌های پروژه بود.

در پروژه MVC، پوشه‌هایی مانند موارد زیر وجود دارند:

```text
app/
config/
core/
routes/
vendor/
```

این پوشه‌ها حاوی فایل‌های داخلی برنامه هستند و کاربران نباید بتوانند از طریق مرورگر به‌صورت مستقیم به فایل‌های آن‌ها دسترسی داشته باشند.

برای مثال نباید امکان باز کردن مستقیم فایل‌های زیر وجود داشته باشد:

```text
example.com/app/Models/Post.php
example.com/config/app.php
example.com/core/bootstrap.php
```

برای جلوگیری از این موضوع، داخل پوشه‌های داخلی پروژه یک فایل با نام `.htaccess` ایجاد می‌کنیم.

محتوای پیشنهادی برای سرورهای Apache 2.4:

```apache
Require all denied
```

این دستور تمام درخواست‌های HTTP مستقیم به فایل‌ها و پوشه‌های موردنظر را مسدود می‌کند.

در نسخه‌های قدیمی‌تر Apache (مانند Apache 2.2) از دستورات زیر استفاده می‌شد:

```apache
Order Deny,Allow
Deny from all
```

بنابراین باید با توجه به نسخه و تنظیمات وب‌سرور، دستور مناسب را انتخاب کنیم.

**نکته مهم:** این محدودیت را نباید روی پوشه `public` اعمال کنیم؛ زیرا فایل‌های CSS، JavaScript، تصاویر و سایر فایل‌های عمومی وب‌سایت باید از طریق مرورگر قابل دسترسی باشند.

همچنین برای امنیت بیشتر، بهتر است تنظیمات وب‌سرور به‌گونه‌ای باشد که Document Root مستقیماً روی پوشه `public` پروژه قرار بگیرد. در این حالت کاربران از طریق وب فقط به فایل‌های عمومی پروژه دسترسی خواهند داشت.

توجه داشته باشید که `.htaccess` فقط در صورتی مؤثر است که وب‌سرور Apache باشد و اجازه استفاده از تنظیمات این فایل را داده باشد. در سرورهایی مانند Nginx باید محدودیت دسترسی از طریق تنظیمات خود وب‌سرور اعمال شود.

---

## جمع‌بندی این مرحله

در این مرحله قابلیت‌های جدیدی به پروژه MVC اضافه کردیم:

1. پیاده‌سازی بخش مدیریت مقالات با ساختار مشابه مدیریت دسته‌بندی‌ها.
2. استفاده از `LEFT JOIN` برای دریافت اطلاعات مقالات همراه با نام دسته‌بندی.
3. ایجاد متد خصوصی `getAllCategories` برای استفاده مجدد از کد دریافت دسته‌بندی‌ها.
4. بررسی وجود مقاله هنگام ورود به صفحه ویرایش.
5. تفکیک Routeهای سایت و پنل مدیریت و دسته‌بندی آن‌ها بر اساس متدهای GET و POST.
6. پیاده‌سازی صفحه اصلی وب‌سایت.
7. دریافت و نمایش سه مقاله آخر با استفاده از `ORDER BY` و `LIMIT`.
8. پیاده‌سازی جستجو روی عنوان مقالات با استفاده از `$_GET` و دستور `LIKE`.
9. آشنایی با `htmlspecialchars` برای جلوگیری از اجرای کدهای HTML و JavaScript هنگام نمایش اطلاعات.
10. محدود کردن دسترسی مستقیم به پوشه‌های داخلی پروژه با استفاده از `.htaccess`.

در این مرحله پروژه ما علاوه بر پنل مدیریت، دارای یک صفحه اصلی برای وب‌سایت نیز شده است که می‌تواند آخرین مقالات را نمایش دهد و امکان جستجو در عنوان آن‌ها را فراهم کند.

---
[صفحه قبلی: multi-layout  ➡️](27-multi-layout.md)
|
[فهرست مطالب](README.md)
|
[صفحه بعدی: pagination  ➡️](29-pagination.md)