# پیاده‌سازی سیستم احراز هویت کاربران (Authentication)

## ۱. مقدمه

احراز هویت (Authentication) یکی از بخش‌های مهم در اکثر نرم‌افزارهای تحت وب است. با استفاده از این قابلیت می‌توانیم هویت کاربران را بررسی کنیم و مشخص کنیم چه کسی اجازه ورود به بخش‌های مختلف برنامه را دارد.

در این بخش قصد داریم امکانات زیر را به پروژه اضافه کنیم:

- ثبت‌نام کاربران
- ورود کاربران به سیستم
- خروج از حساب کاربری
- نگهداری اطلاعات کاربر واردشده در Session
- جلوگیری از دسترسی کاربران مهمان به صفحات مدیریت
- جلوگیری از مشاهده صفحات ورود و ثبت‌نام توسط کاربران واردشده

برای پیاده‌سازی این قابلیت‌ها ابتدا به یک جدول برای نگهداری اطلاعات کاربران نیاز داریم.

## ۲. ایجاد جدول users

ابتدا جدول `users` را در دیتابیس ایجاد می‌کنیم.

ساختار این جدول به شکل زیر است:

| ستون | نوع داده | توضیحات |
|---|---|---|
| id | INT | شناسه کاربر و کلید اصلی |
| name | VARCHAR | نام و نام خانوادگی |
| mobile | VARCHAR | شماره موبایل |
| password | VARCHAR | رمز عبور هش‌شده |

در این جدول شماره موبایل را به‌عنوان شناسه ورود کاربر در نظر گرفته‌ایم.

نکته مهم: بهتر است ستون `mobile` دارای محدودیت `UNIQUE` باشد تا از ثبت شماره موبایل تکراری در دیتابیس جلوگیری شود.

همچنین ستون `password` باید ظرفیت کافی برای نگهداری خروجی تابع هش را داشته باشد. استفاده از `VARCHAR(255)` انتخاب مناسبی است.

## ۳. ایجاد مدل User

بعد از ایجاد جدول، مدل `User` را در مسیر زیر ایجاد می‌کنیم:

`app/Models/User.php`

این مدل وظیفه ارتباط با جدول کاربران و انجام عملیات مربوط به آن را بر عهده دارد.

```php
<?php

namespace App\Models;

use Core\Libraries\Model;

class User extends Model
{
    protected string $table = 'users';

    public function query(string $sql)
    {
        return $this->db->query($sql);
    }

    public function getAll()
    {
        $query = $this->query("SELECT * FROM `{$this->table}`");

        return $query->fetchAll(\PDO::FETCH_OBJ);
    }

    public function create(array $data): bool
    {
        return $this->db->insert($this->table, $data);
    }

    public function getUserByMobile(string $mobile)
    {
        $stmt = $this->db->prepare(
            "SELECT * FROM `{$this->table}` WHERE `mobile` = :mobile"
        );

        $stmt->execute(['mobile' => $mobile]);

        return $stmt->fetch(\PDO::FETCH_OBJ);
    }
}
```

در این مدل چند متد داریم:

### متد getAll

```php
public function getAll()
{
    $query = $this->query("SELECT * FROM `{$this->table}`");

    return $query->fetchAll(\PDO::FETCH_OBJ);
}
```

این متد تمام کاربران موجود در جدول را دریافت می‌کند.

### متد create

```php
public function create(array $data): bool
{
    return $this->db->insert($this->table, $data);
}
```

برای ثبت یک کاربر جدید در دیتابیس از این متد استفاده می‌کنیم.

اطلاعات کاربر به‌صورت آرایه به متد ارسال می‌شود.

### متد getUserByMobile

```php
public function getUserByMobile(string $mobile)
{
    $stmt = $this->db->prepare(
        "SELECT * FROM `{$this->table}` WHERE `mobile` = :mobile"
    );

    $stmt->execute(['mobile' => $mobile]);

    return $stmt->fetch(\PDO::FETCH_OBJ);
}
```

این متد با دریافت شماره موبایل، کاربر موردنظر را از دیتابیس پیدا می‌کند.

در اینجا از `prepare` و پارامتر نام‌گذاری‌شده `:mobile` استفاده کرده‌ایم.

این روش باعث می‌شود مقدار ورودی کاربر به‌صورت امن به کوئری SQL متصل شود و از SQL Injection جلوگیری شود.

اگر کاربری با شماره موبایل موردنظر وجود داشته باشد، اطلاعات او به‌صورت یک شیء برگردانده می‌شود؛ در غیر این صورت مقدار `false` برگردانده خواهد شد.

## ۴. ایجاد Helper Function برای بررسی وضعیت ورود کاربر

در قسمت‌های مختلف برنامه نیاز داریم بدانیم آیا کاربر وارد سیستم شده است یا خیر.

برای مثال:

- هنگام نمایش منوی سایت
- هنگام ورود به صفحات مدیریت
- هنگام نمایش لینک ورود و ثبت‌نام

می‌توانیم در تمام این قسمت‌ها مستقیماً Session را بررسی کنیم، اما بهتر است یک تابع عمومی برای این کار بسازیم.

به همین دلیل یک فایل به نام `helper.php` در پوشه `helpers` ایجاد می‌کنیم.

ساختار پروژه:

```text
project/
├── app/
├── core/
├── helpers/
│   └── helper.php
├── public/
├── vendor/
└── composer.json
```

محتوای فایل `helper.php`:

```php
<?php

function isLoggedIn(): bool
{
    return isset($_SESSION['user']);
}
```

این تابع بررسی می‌کند که آیا اطلاعات کاربر در Session ذخیره شده است یا خیر.

اگر اطلاعات کاربر وجود داشته باشد، مقدار `true` و در غیر این صورت مقدار `false` برگردانده می‌شود.

### بارگذاری خودکار Helper با Composer

برای اینکه بتوانیم در تمام قسمت‌های پروژه بدون نیاز به `require` کردن فایل Helper از تابع `isLoggedIn()` استفاده کنیم، از قابلیت Autoload در Composer استفاده می‌کنیم.

فایل `composer.json` را باز کرده و بخش `autoload` را به شکل زیر تنظیم می‌کنیم:

```json
{
    "autoload": {
        "psr-4": {
            "App\\": "app/",
            "Core\\": "core/"
        },
        "files": [
            "helpers/helper.php"
        ]
    }
}
```

تفاوت بخش `files` با `psr-4` این است که در قسمت `files` می‌توانیم فایل‌هایی را معرفی کنیم که باید به‌صورت خودکار بارگذاری شوند؛ مانند فایل‌هایی که توابع عمومی پروژه را در خود نگهداری می‌کنند.

بعد از ذخیره تغییرات، دستور زیر را در ترمینال اجرا می‌کنیم:

```bash
composer dump-autoload
```

از این پس تابع `isLoggedIn()` در تمام قسمت‌های پروژه قابل استفاده خواهد بود.

## ۵. ایجاد کنترلر AuthController

اکنون نوبت به پیاده‌سازی منطق ثبت‌نام، ورود و خروج کاربران می‌رسد.

برای این کار یک کنترلر به نام `AuthController` در مسیر زیر ایجاد می‌کنیم:

`app/Controllers/AuthController.php`

این کنترلر وظیفه مدیریت عملیات احراز هویت را بر عهده دارد.

```php
<?php

namespace App\Controllers;

use App\Models\User;
use Core\Libraries\Controller;

class AuthController extends Controller
{
    private User $user;

    public function __construct()
    {
        if (isLoggedIn()) {
            $this->redirect('/dashboard');
        }

        $this->user = new User();
    }
}
```

در سازنده کنترلر ابتدا بررسی می‌کنیم که آیا کاربر وارد سیستم شده است یا خیر.

اگر کاربر قبلاً وارد شده باشد، نیازی به مشاهده صفحات ورود و ثبت‌نام ندارد؛ بنابراین او را به صفحه داشبورد منتقل می‌کنیم.

در غیر این صورت یک نمونه از مدل `User` می‌سازیم تا بتوانیم عملیات مربوط به کاربران را انجام دهیم.

### ۵.۱. نمایش فرم ثبت‌نام

برای نمایش صفحه ثبت‌نام، متد `registerForm` را ایجاد می‌کنیم:

```php
public function registerForm(): void
{
    $this->view('auth.register', [], 'auth');
}
```

در این متد از تابع `view` برای نمایش قالب ثبت‌نام استفاده کرده‌ایم.

آرگومان سوم، نام Layout مورد استفاده است. در اینجا از Layout جدیدی به نام `auth` استفاده می‌کنیم.

### ۵.۲. پردازش اطلاعات ثبت‌نام

بعد از ارسال فرم ثبت‌نام، اطلاعات کاربر به متد `register` ارسال می‌شود.

```php
public function register(array $inputs): void
{
    $name = trim($inputs['name'] ?? '');
    $mobile = trim($inputs['mobile'] ?? '');
    $password = trim($inputs['password'] ?? '');
    $passwordConfirmation = trim($inputs['password_confirmation'] ?? '');

    $errors = [];

    if ($name === '') {
        $errors['errors']['name'] = 'نام خود را وارد کنید!';
    }

    if ($mobile === '' || strlen($mobile) !== 11) {
        $errors['errors']['mobile'] = 'شماره موبایل را درست وارد کنید!';
    }

    if ($password === '' || strlen($password) < 6) {
        $errors['errors']['password'] = 'کلمه عبور را درست وارد کنید!';
    }

    if ($password !== $passwordConfirmation) {
        $errors['errors']['password_confirmation'] =
            'تکرار کلمه عبور با کلمه عبور وارد شده متفاوت است!';
    }

    $user = $this->user->getUserByMobile($mobile);

    if ($user) {
        $errors['errors']['mobile'] =
            'کاربر قبلاً با این شماره موبایل ثبت‌نام کرده است!';
    }

    if (count($errors) > 0) {
        $this->redirect('/register', $errors);
        return;
    }

    $this->user->create([
        'name' => $name,
        'mobile' => $mobile,
        'password' => password_hash($password, PASSWORD_DEFAULT)
    ]);

    $this->redirect('/login', [
        'success' => 'کاربر با موفقیت ثبت‌نام شد. لطفاً با اطلاعات خود وارد شوید.'
    ]);
}
```

در این متد چند مرحله انجام می‌شود:

**مرحله اول: دریافت اطلاعات فرم**

اطلاعات ارسال‌شده از فرم را از آرایه `$inputs` دریافت می‌کنیم.

از عملگر `??` استفاده کرده‌ایم تا در صورت وجود نداشتن یک کلید، مقدار خالی در نظر گرفته شود.

همچنین با استفاده از تابع `trim` فاصله‌های ابتدا و انتهای مقادیر متنی را حذف می‌کنیم.

**مرحله دوم: اعتبارسنجی اطلاعات**

اطلاعات واردشده را بررسی می‌کنیم:

- نام کاربر نباید خالی باشد.
- شماره موبایل باید دارای ۱۱ کاراکتر باشد.
- رمز عبور باید حداقل ۶ کاراکتر داشته باشد.
- تکرار رمز عبور باید با رمز عبور اصلی یکسان باشد.

اگر هرکدام از این شرایط برقرار نباشد، پیام خطای مربوط به آن را در آرایه `$errors` قرار می‌دهیم.

**مرحله سوم: بررسی شماره موبایل تکراری**

با استفاده از متد `getUserByMobile` بررسی می‌کنیم که آیا قبلاً کاربری با این شماره موبایل ثبت‌نام کرده است یا خیر.

اگر چنین کاربری وجود داشته باشد، پیام خطا به آرایه `$errors` اضافه می‌شود.

**مرحله چهارم: بازگرداندن خطاها**

```php
if (count($errors) > 0) {
    $this->redirect('/register', $errors);
    return;
}
```

اگر آرایه خطاها خالی نباشد، کاربر را به صفحه ثبت‌نام بازمی‌گردانیم و پیام‌های خطا را از طریق مکانیزم Session پروژه در اختیار View قرار می‌دهیم.

دستور `return` باعث می‌شود ادامه متد اجرا نشود.

**مرحله پنجم: هش کردن رمز عبور**

یکی از نکات بسیار مهم در سیستم احراز هویت، نحوه نگهداری رمز عبور کاربران است.

هرگز نباید رمز عبور را به‌صورت متن ساده (Plain Text) در دیتابیس ذخیره کنیم.

برای این کار از تابع `password_hash` استفاده می‌کنیم:

```php
password_hash($password, PASSWORD_DEFAULT)
```

این تابع رمز عبور را با الگوریتم مناسب و به‌صورت یک Hash امن تبدیل می‌کند.

پارامتر `PASSWORD_DEFAULT` به PHP اجازه می‌دهد از الگوریتم پیش‌فرض مناسب استفاده کند.

نکته مهم: خروجی این تابع قابل رمزگشایی نیست. بنابراین در زمان ورود کاربر نمی‌توانیم رمز عبور ذخیره‌شده را مستقیماً با رمز واردشده مقایسه کنیم.

برای بررسی رمز عبور از تابع دیگری به نام `password_verify` استفاده خواهیم کرد.

**مرحله ششم: ذخیره اطلاعات کاربر**

بعد از اعتبارسنجی اطلاعات، کاربر را در دیتابیس ثبت می‌کنیم:

```php
$this->user->create([
    'name' => $name,
    'mobile' => $mobile,
    'password' => password_hash($password, PASSWORD_DEFAULT)
]);
```

در نهایت کاربر را به صفحه ورود منتقل می‌کنیم و پیام موفقیت را نمایش می‌دهیم.

## ۶. ایجاد صفحه ثبت‌نام

برای نمایش فرم ثبت‌نام، فایل زیر را ایجاد می‌کنیم:

`app/Views/auth/register.php`

محتوای این فایل شامل فرم دریافت نام، شماره موبایل، رمز عبور و تکرار رمز عبور است.

```php
<section class="login-card">
    <div class="login-logo">م</div>
    <h4>ثبت نام کاربر</h4>

    <form action="<?= BASE_URL ?>/register" method="post">
        <div class="form-group">
            <label for="name">نام و نام خانوادگی</label>
            <input type="text" name="name" id="name"
                   class="form-control" required>

            <?php if (isset($_SESSION['errors']['name'])): ?>
                <div class="form-text text-danger">
                    <?= $_SESSION['errors']['name']; ?>
                </div>
            <?php endif; ?>
        </div>

        <div class="form-group">
            <label for="mobile">شماره موبایل</label>
            <input type="text" name="mobile" id="mobile"
                   class="form-control" required>

            <?php if (isset($_SESSION['errors']['mobile'])): ?>
                <div class="form-text text-danger">
                    <?= $_SESSION['errors']['mobile']; ?>
                </div>
            <?php endif; ?>
        </div>

        <div class="form-group">
            <label for="password">کلمه عبور</label>
            <input type="password" name="password" id="password"
                   class="form-control" required>

            <?php if (isset($_SESSION['errors']['password'])): ?>
                <div class="form-text text-danger">
                    <?= $_SESSION['errors']['password']; ?>
                </div>
            <?php endif; ?>
        </div>

        <div class="form-group">
            <label for="password_confirmation">تکرار کلمه عبور</label>
            <input type="password" name="password_confirmation"
                   id="password_confirmation" class="form-control" required>

            <?php if (isset($_SESSION['errors']['password_confirmation'])): ?>
                <div class="form-text text-danger">
                    <?= $_SESSION['errors']['password_confirmation']; ?>
                </div>
            <?php endif; ?>
        </div>

        <button type="submit" class="btn btn-primary">
            ثبت نام
        </button>
    </form>
</section>
```

در این فرم از ویژگی `required` استفاده کرده‌ایم تا مرورگر از ارسال فرم با فیلدهای خالی جلوگیری کند.

البته این بررسی به‌تنهایی کافی نیست و اعتبارسنجی سمت سرور نیز ضروری است؛ زیرا اعتبارسنجی سمت مرورگر قابل دور زدن است.

همچنین با بررسی `$_SESSION['errors']` می‌توانیم پیام خطای مربوط به هر فیلد را در زیر همان فیلد نمایش دهیم.

## ۷. ایجاد Layout مخصوص احراز هویت

صفحات ورود و ثبت‌نام از نظر ظاهری با صفحات اصلی سایت و پنل مدیریت متفاوت هستند.

به همین دلیل یک Layout جداگانه به نام `auth` ایجاد می‌کنیم.

ساختار فایل‌ها:

```text
app/Views/
├── layouts/
│   ├── site/
│   ├── admin/
│   └── auth/
│       ├── header.php
│       └── footer.php
└── auth/
    ├── login.php
    └── register.php
```

### فایل header.php

در این فایل ساختار HTML، فایل‌های CSS و بخش ابتدایی صفحه قرار می‌گیرد.

```php
<!doctype html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="utf-8">
    <meta name="viewport"
          content="width=device-width, initial-scale=1">

    <title>ورود به پنل مدیریت</title>

    <link rel="stylesheet"
          href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">

    <link rel="stylesheet"
          href="<?= BASE_URL ?>/public/assets/css/admin/style.css">
</head>
<body class="login-body">
<main class="login-wrapper">
```

### فایل footer.php

در این فایل اسکریپت AlertifyJS را قرار داده‌ایم تا بتوانیم پیام‌های موفقیت و خطا را به کاربر نمایش دهیم.

```php
<script src="<?= BASE_URL ?>/public/assets/plugins/alertifyjs/alertify.min.js"></script>

<script>
    alertify.set('notifier', 'position', 'top-right');

    <?php if (isset($_SESSION['success'])): ?>
        alertify.success('<?= $_SESSION['success'] ?>');
        <?php unset($_SESSION['success']); ?>
    <?php endif; ?>

    <?php if (isset($_SESSION['error'])): ?>
        alertify.error('<?= $_SESSION['error'] ?>');
        <?php unset($_SESSION['error']); ?>
    <?php endif; ?>
</script>

</main>
</body>
</html>
```

با استفاده از `unset` پیام نمایش‌داده‌شده را از Session حذف می‌کنیم تا در درخواست‌های بعدی دوباره نمایش داده نشود.

این الگو را اصطلاحاً Flash Message می‌نامیم؛ یعنی پیامی که فقط برای مدت کوتاهی و معمولاً در درخواست بعدی نمایش داده می‌شود.

## ۸. پیاده‌سازی ورود کاربران

بعد از ثبت‌نام، کاربر باید بتواند با شماره موبایل و رمز عبور خود وارد سیستم شود.

ابتدا متد نمایش فرم ورود را در `AuthController` ایجاد می‌کنیم:

```php
public function loginForm(): void
{
    $this->view('auth.login', [], 'auth');
}
```

این متد View مربوط به ورود را با Layout احراز هویت نمایش می‌دهد.

### ۸.۱. پردازش اطلاعات ورود

متد `login` وظیفه بررسی اطلاعات واردشده و ورود کاربر به سیستم را بر عهده دارد.

```php
public function login(array $inputs)
{
    $mobile = trim($inputs['mobile'] ?? '');
    $password = trim($inputs['password'] ?? '');

    $errors = [];

    if ($mobile === '' || strlen($mobile) !== 11) {
        $errors['errors']['mobile'] =
            'شماره موبایل را درست وارد کنید!';
    }

    if ($password === '' || strlen($password) < 6) {
        $errors['errors']['password'] =
            'کلمه عبور را درست وارد کنید!';
    }

    $user = $this->user->getUserByMobile($mobile);

    if (!$user || !password_verify($password, $user->password)) {
        $errors['errors']['mobile'] =
            'نام کاربری یا کلمه عبور اشتباه است!';
    }

    if (count($errors) > 0) {
        $this->redirect('/login', $errors);
        return;
    }

    // ذخیره اطلاعات کاربر در Session
    $_SESSION['user'] = [
        'id' => $user->id,
        'name' => $user->name,
        'mobile' => $user->mobile
    ];

    $this->redirect('/dashboard', [
        'success' => 'به پنل مدیریت خوش آمدید.'
    ]);
}
```

مراحل اجرای این متد به ترتیب زیر است:

**۱. دریافت اطلاعات فرم**

شماره موبایل و رمز عبور را از آرایه ورودی دریافت می‌کنیم.

**۲. اعتبارسنجی اطلاعات**

اطمینان حاصل می‌کنیم که شماره موبایل و رمز عبور دارای شرایط اولیه موردنیاز باشند.

**۳. پیدا کردن کاربر**

با استفاده از متد `getUserByMobile` کاربر موردنظر را از دیتابیس دریافت می‌کنیم.

**۴. بررسی رمز عبور**

برای مقایسه رمز عبور واردشده با رمز عبور هش‌شده ذخیره‌شده از تابع `password_verify` استفاده می‌کنیم:

```php
password_verify($password, $user->password)
```

این تابع رمز عبور اصلی را دریافت کرده و آن را با Hash ذخیره‌شده مقایسه می‌کند.

اگر رمز عبور صحیح باشد مقدار `true` و در غیر این صورت مقدار `false` برمی‌گرداند.

**۵. ذخیره اطلاعات کاربر در Session**

اگر اطلاعات ورود صحیح باشند، اطلاعات موردنیاز کاربر را در Session ذخیره می‌کنیم:

```php
$_SESSION['user'] = [
    'id' => $user->id,
    'name' => $user->name,
    'mobile' => $user->mobile
];
```

از آنجا که اطلاعات Session در درخواست‌های بعدی نیز در دسترس هستند، می‌توانیم وضعیت ورود کاربر را در صفحات مختلف بررسی کنیم.

نکته: رمز عبور را در Session ذخیره نمی‌کنیم؛ فقط اطلاعات موردنیاز برنامه را نگهداری می‌کنیم.

در نهایت کاربر را به داشبورد منتقل کرده و پیام خوشامدگویی نمایش می‌دهیم.

### ۸.۲. ایجاد View ورود

فایل زیر را ایجاد می‌کنیم:

`app/Views/auth/login.php`

این فایل شامل فرم دریافت شماره موبایل و رمز عبور است.

```php
<section class="login-card">
    <div class="login-logo">م</div>

    <h4>ورود به پنل مدیریت</h4>

    <p class="text-muted mb-4">
        برای ادامه، اطلاعات حساب کاربری خود را وارد کنید.
    </p>

    <form action="<?= BASE_URL ?>/login" method="post">

        <div class="form-group text-right">
            <label for="mobile">شماره موبایل</label>

            <input type="text"
                   class="form-control form-control-lg"
                   id="mobile"
                   name="mobile"
                   placeholder="شماره موبایل خود را وارد کنید"
                   autocomplete="tel"
                   required>

            <?php if (isset($_SESSION['errors']['mobile'])): ?>
                <div class="form-text text-danger">
                    <?= $_SESSION['errors']['mobile']; ?>
                </div>
            <?php endif; ?>
        </div>

        <div class="form-group text-right">
            <label for="password">رمز عبور</label>

            <input type="password"
                   class="form-control form-control-lg"
                   id="password"
                   name="password"
                   placeholder="رمز عبور خود را وارد کنید"
                   autocomplete="current-password"
                   required>

            <?php if (isset($_SESSION['errors']['password'])): ?>
                <div class="form-text text-danger">
                    <?= $_SESSION['errors']['password']; ?>
                </div>
            <?php endif; ?>
        </div>

        <button type="submit"
                class="btn btn-primary btn-lg btn-block">
            ورود به حساب
        </button>
    </form>
</section>
```

در این فرم نیز پیام‌های خطا را از Session دریافت کرده و در زیر فیلدهای مربوطه نمایش می‌دهیم.

## ۹. محافظت از صفحات مدیریت (Authorization)

تا این مرحله امکان ثبت‌نام و ورود کاربران را پیاده‌سازی کرده‌ایم.

اما هنوز یک مشکل وجود دارد!

کاربر مهمان می‌تواند مستقیماً آدرس صفحاتی مانند `/dashboard` یا `/admin/categories` را در مرورگر وارد کند.

بنابراین باید قبل از نمایش صفحات مدیریت، وضعیت ورود کاربر را بررسی کنیم.

به این فرآیند Authorization یا کنترل دسترسی گفته می‌شود.

تفاوت دو مفهوم مهم:

- **Authentication:** بررسی هویت کاربر و اطمینان از اینکه چه کسی وارد سیستم شده است.
- **Authorization:** بررسی اینکه کاربر اجازه دسترسی به یک بخش یا عملیات خاص را دارد یا خیر.

در پروژه فعلی، چون هنوز سیستم نقش‌ها و سطح دسترسی کاربران را پیاده‌سازی نکرده‌ایم، فقط بررسی می‌کنیم که کاربر وارد سیستم شده باشد.

### ۹.۱. ایجاد متد authorizeUser در Controller

برای جلوگیری از تکرار کد در تمام کنترلرهای مدیریت، یک متد عمومی در کلاس انتزاعی `Controller` ایجاد می‌کنیم.

```php
public function authorizeUser(): void
{
    if (!isLoggedIn()) {
        $this->redirect('/login', [
            'error' => 'ابتدا باید وارد پنل مدیریت شوید!'
        ]);

        return;
    }
}
```

این متد ابتدا وضعیت ورود کاربر را با استفاده از تابع `isLoggedIn` بررسی می‌کند.

اگر کاربر وارد سیستم نشده باشد، او را به صفحه ورود منتقل می‌کنیم و پیام مناسبی نمایش می‌دهیم.

### ۹.۲. استفاده از authorizeUser در کنترلرها

اکنون در سازنده کنترلرهایی که مربوط به بخش مدیریت هستند، این متد را فراخوانی می‌کنیم.

برای مثال در `CategoryController`:

```php
public function __construct()
{
    $this->authorizeUser();

    $this->category = new Category();
}
```

با این کار قبل از اجرای متدهای کنترلر، وضعیت ورود کاربر بررسی می‌شود.

بنابراین اگر کاربر وارد سیستم نشده باشد، به صفحه ورود هدایت خواهد شد.

این روش باعث می‌شود نیازی نباشد در تک‌تک متدهای کنترلر بررسی ورود کاربر را تکرار کنیم.

نکته مهم: این روش زمانی درست عمل می‌کند که متد `redirect` اجرای درخواست را متوقف کند؛ یعنی پس از ارسال هدر انتقال، اجرای برنامه نیز با `exit` متوقف شود. صرفاً اجرای `return` داخل `authorizeUser` به‌تنهایی اجرای متد سازنده یا متد کنترلر را متوقف نمی‌کند.

## ۱۰. جلوگیری از نمایش صفحات ورود و ثبت‌نام به کاربران واردشده

در بخش قبل دسترسی کاربران مهمان به صفحات مدیریت را محدود کردیم.

اکنون باید حالت معکوس را نیز در نظر بگیریم.

کاربری که قبلاً وارد سیستم شده است، نیازی به مشاهده صفحات ورود و ثبت‌نام ندارد.

به همین دلیل در سازنده `AuthController` این شرط را قرار می‌دهیم:

```php
public function __construct()
{
    if (isLoggedIn()) {
        $this->redirect('/dashboard');
    }

    $this->user = new User();
}
```

در این حالت اگر کاربر وارد سیستم شده باشد، به‌جای نمایش صفحات ورود و ثبت‌نام به داشبورد منتقل می‌شود.

## ۱۱. مدیریت منوی سایت بر اساس وضعیت ورود کاربر

بهتر است منوی سایت نیز متناسب با وضعیت ورود کاربر تغییر کند.

برای این کار فایل زیر را ویرایش می‌کنیم:

`app/Views/layouts/site/header.php`

کد مربوط به منو:

```php
<?php if (isLoggedIn()): ?>

    <li class="nav-item">
        <a class="nav-link"
           href="<?= BASE_URL ?>/dashboard">
            پنل مدیریت
        </a>
    </li>

<?php else: ?>

    <li class="nav-item">
        <a class="nav-link"
           href="<?= BASE_URL ?>/register">
            ثبت نام
        </a>
    </li>

    <li class="nav-item">
        <a class="nav-link"
           href="<?= BASE_URL ?>/login">
            ورود
        </a>
    </li>

<?php endif; ?>
```

در اینجا با استفاده از تابع `isLoggedIn` وضعیت کاربر را بررسی می‌کنیم.

اگر کاربر وارد سیستم شده باشد، لینک پنل مدیریت نمایش داده می‌شود.

در غیر این صورت لینک‌های ورود و ثبت‌نام در اختیار کاربر قرار می‌گیرند.

## ۱۲. پیاده‌سازی خروج از حساب کاربری (Logout)

برای خروج کاربر از سیستم باید اطلاعات احراز هویت او را از Session حذف کنیم.

در `AuthController` متد زیر را ایجاد کرده‌ایم:

```php
public function logout(): void
{
    unset($_SESSION['user']);

    $this->redirect('/', [
        'success' => 'از پنل مدیریت خارج شدید.'
    ]);
}
```

با اجرای `unset` اطلاعات کاربر از Session حذف می‌شود.

در نتیجه تابع `isLoggedIn` مقدار `false` برمی‌گرداند و کاربر دیگر به‌عنوان یک کاربر واردشده شناخته نمی‌شود.

در نهایت او را به صفحه اصلی سایت منتقل می‌کنیم.

### ۱۲.۱. ایجاد لینک خروج در پنل مدیریت

در فایل زیر:

`app/Views/layouts/admin/header.php`

لینک خروج را اضافه می‌کنیم:

```php
<li class="nav-item">
    <a class="nav-link"
       href="#"
       onclick="event.preventDefault();
       document.getElementById('logout-form').submit();">
        خروج
    </a>
</li>

<form id="logout-form"
      action="<?= BASE_URL ?>/logout"
      method="POST"
      style="display: none;">
</form>
```

در اینجا از یک فرم مخفی استفاده کرده‌ایم.

با کلیک روی لینک خروج، به کمک JavaScript فرم مخفی ارسال می‌شود.

چرا از فرم POST استفاده می‌کنیم؟

عملیات خروج باعث تغییر وضعیت احراز هویت کاربر می‌شود؛ بنابراین بهتر است آن را با متد POST انجام دهیم، نه GET.

به این ترتیب کاربر با کلیک روی لینک خروج، درخواست POST به مسیر `/logout` ارسال می‌کند و متد `logout` اجرا می‌شود.

## ۱۳. تعریف Route های مربوط به احراز هویت

در نهایت باید مسیرهای مربوط به ورود، ثبت‌نام و خروج را در فایل Route پروژه تعریف کنیم.

در بخش GET:

```php
'/register' => [AuthController::class, 'registerForm'],
'/login' => [AuthController::class, 'loginForm'],
```

این مسیرها برای نمایش فرم‌ها استفاده می‌شوند.

در بخش POST:

```php
'/register' => [AuthController::class, 'register'],
'/login' => [AuthController::class, 'login'],
'/logout' => [AuthController::class, 'logout'],
```

این مسیرها وظیفه پردازش اطلاعات فرم‌ها و خروج کاربر را بر عهده دارند.

دقت کنید که مسیر `/logout` فقط باید با متد POST قابل دسترسی باشد.

## ۱۴. جمع‌بندی

در این آموزش یک سیستم احراز هویت ساده برای میکروفریم‌ورک MVC خود پیاده‌سازی کردیم.

امکاناتی که به پروژه اضافه کردیم:

1. ایجاد جدول کاربران در دیتابیس
2. ساخت مدل User برای ارتباط با جدول کاربران
3. ایجاد تابع عمومی `isLoggedIn` در فایل Helper
4. بارگذاری خودکار Helper با استفاده از Composer
5. ایجاد فرم ثبت‌نام کاربران
6. اعتبارسنجی اطلاعات ثبت‌نام
7. هش کردن رمز عبور با `password_hash`
8. ایجاد فرم ورود کاربران
9. بررسی رمز عبور با `password_verify`
10. ذخیره اطلاعات کاربر در Session
11. محافظت از صفحات مدیریت با متد `authorizeUser`
12. جلوگیری از مشاهده صفحات ورود و ثبت‌نام توسط کاربران واردشده
13. مدیریت منوی سایت بر اساس وضعیت ورود کاربر
14. پیاده‌سازی خروج از حساب کاربری

با پیاده‌سازی این قابلیت‌ها، پروژه ما اکنون می‌تواند کاربران را شناسایی کند و دسترسی به بخش مدیریت را به کاربران واردشده محدود کند.

---
[صفحه قبلی: pagination  ➡️](30-pagination.md)
|
[فهرست مطالب](README.md)


