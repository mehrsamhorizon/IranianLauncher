# Iranian Launcher

لانچر متن‌باز برای اجرای بازی‌های ایکس‌باکس روی ویندوز: runnerها را نصب و build می‌کند، آپدیتشان را می‌گیرد و وضعیت پورت را زنده نشان می‌دهد.

Iranian Launcher یک فورک از [Americas Launcher](https://github.com/isaac-btw/AmericasLauncher) اثر **isaac-btw** است. کد پایه، معماری و بخش بزرگی از امکانات را او نوشته؛ اعتبار اصلی مال اوست و این پروژه زیر GPL-3.0 ادامه پیدا می‌کند.

> این پروژه فقط برای بازی‌هایی است که قانونی مالکشان هستی و روی سیستم خودت از حالت فشرده خارج شده‌اند. Iranian Launcher هیچ بازی، key یا فایل SDK کنسول را همراه ندارد، دانلود نمی‌کند و توزیع نمی‌کند.

## این لانچر چه می‌کند

- **راه‌اندازی و build یک‌کلیکی:** Git، Visual Studio C++ Build Tools و Rust را چک می‌کند، هر کدام نبود با `winget` نصب می‌کند، بعد سورس runner را clone و روی همین سیستم build می‌کند. Darner و Leila نسخه آماده می‌گیرند و چیزی build نمی‌شود.
- **لاگ زنده داخل برنامه:** خروجی build و آپدیت در همان پنجره لانچر می‌آید، بدون CMD جدا. لاگ بازی در فایل نوشته و دسته‌ای نمایش داده می‌شود تا لانچر هیچ‌وقت جلوی بازی را نگیرد.
- **مدیریت runner:** Darner، FoxHound، XCL، CGBJ، ReVIctory، Leila و VIctory از یک صفحه؛ به‌علاوه تا سه runner سفارشی از مخزن GitHub خودت.
- **تنظیمات GPU برای هر runner:** پروفایل پیشنهادی خود پروژه برای AMD و Nvidia با متغیرهای محیطی آماده اعمال می‌شود. هر گزینه‌ای که خودت در Launch Options بگذاری اولویت دارد.
- **سیو و mod:** پوشه سیو و mod بازی با یک کلیک باز می‌شود و zip سیوهای اشتراکی با Auto Save نصب می‌شود.
- **Port Status با گزارش کاربران:** وضعیت پورت از PortWatch VI می‌آید، همراه با ۱۰ بازی برتر و درصد نزدیکی هر کدام به اجرا؛ با دکمه Report a test می‌توانی نتیجه تست خودت را ثبت کنی.
- **اعلان آپدیت و تخمین FPS:** نسخه لانچر و نسخه Darner و FoxHound از GitHub چک می‌شود و اعلان با دکمه Update داخل برنامه می‌آید. در صفحه Launch هم تخمین FPS را بر اساس CPU و GPU شناسایی‌شده و نتایج مرجع 1080p کاربران می‌بینی.

## نصب و اجرا

### پیش‌نیازها

- ویندوز 10 یا 11، 64 بیت.
- GPU با Direct3D 12 و Shader Model 6.6. XCL به DXC از Windows SDK و XGameRuntime سیستم هم نیاز دارد.
- `winget` (App Installer) برای نصب خودکار پیش‌نیازها.
- چند GB فضای خالی و اینترنت برای اولین setup.

### مراحل

1. آخرین `IranianLauncher-v*-win-x64.zip` را از بخش Releases همین مخزن بگیر. فایل `.sha256` هم کنارش منتشر می‌شود.
2. هر جایی خواستی extract کن؛ installer ندارد.
3. `IranianLauncher.exe` را اجرا کن.
4. اولین setup ممکن است چند دقیقه طول بکشد، چون لانچر ممکن است Build Tools و Rust را نصب کند.

### هشدار SmartScreen

buildهای فعلی امضا نشده‌اند، پس ویندوز ممکن است اول هشدار بدهد:

1. روی **More info** بزن.
2. بعد **Run anyway** را انتخاب کن.

هنوز گواهی code-signing نداریم و تا وقتی نداشته باشیم این هشدار می‌ماند. برای همین فقط از Releases همین مخزن دانلود کن و اگر خواستی hash فایل را با `.sha256` چک کن.

## اولین اجرا

1. **Settings → Game Folder:** پوشه بازی را انتخاب کن.
2. **Settings → Game Executable:** فایل exe بازی را انتخاب کن.
3. **Launch:** runner را انتخاب کن. XCL و ReVIctory روی AMD و Nvidia هر دو کار می‌کنند؛ Darner و CGBJ بیشتر برای Nvidia تنظیم شده‌اند.
4. **Update Source:** سورس را با git می‌گیرد. هیچ‌چیز build یا اجرا نمی‌شود، پس می‌توانی کد تازه را قبل از build ببینی.
5. **Build:** سورس دانلودشده را build می‌کند، بدون اینکه دوباره آپدیت کند.
6. **Launch:** بازی بالا می‌آید. بعد از اجرا همان دکمه Stop Game می‌شود و بازی و هر پروسه runner را می‌بندد.

Darner و FoxHound صفحه اختصاصی خودشان را دارند و Leila با نسخه آماده نصب می‌شود، بدون build.

## امکانات

| صفحه | کاری که می‌کند |
| --- | --- |
| **Home** | نمای کلی و Quick Play: runner را یک‌بار تنظیم می‌کنی و بعد از همان صفحه آپدیت، build و اجرا می‌کنی. |
| **Launch** | انتخاب runner، Series X/S، تنظیمات GPU، Install/Update، Build و Launch. |
| **Darner** | صفحه اختصاصی Darner: نصب نسخه آخر یا قدیمی، framegen و تنظیمات خودش. |
| **FoxHound** | نصب و اجرای FoxHound با تنظیمات مخصوص به خودش. |
| **Save** | پوشه سیو بازی و نصب zip سیو با Auto Save. |
| **Mods** | پوشه mod و مدیریت فایل‌های آن. |
| **Port Status** | وضعیت زنده پورت از PortWatch VI، ۱۰ بازی برتر و ثبت گزارش تست. |
| **Runners** | فهرست runnerها، وضعیت نصب و build، مصرف فضا و کش shader/pipeline. |
| **Settings** | مسیر بازی، Custom Runners، آپدیت لانچر، زبان و فضای ذخیره‌سازی. |

## تخمین FPS

عددی که در صفحه Launch می‌بینی تخمین است، نه بنچمارک. لانچر CPU و GPU شناسایی‌شده را می‌خواند و با نتایج مرجع 1080p که کاربران ثبت کرده‌اند مقایسه می‌کند. FPS واقعی به driver، تنظیمات گرافیکی، رزولوشن و build بازی بستگی دارد و می‌تواند کاملاً با این عدد فرق کند. خود برنامه هم زیر همان عدد نوشته: «این عدد فقط تخمین است؛ FPS واقعی به driver، تنظیمات و build بازی بستگی دارد.» اگر عدد با تجربه‌ات جور نبود، به آن به‌عنوان یک حدس نگاه کن، نه وعده.

## به‌روزرسانی

لانچر روی GitHub چک می‌کند که نسخه تازه‌ای از خودش آمده یا نه، و همین کار را برای Darner و FoxHound هم می‌کند. اگر نسخه تازه‌تری باشد، داخل برنامه اعلان می‌آید و دکمه Update کار را انجام می‌دهد؛ لازم نیست چیزی را دستی دانلود کنی. یک سوییچ Auto Update هم هست که موقع اجرا نسخه تازه را نصب می‌کند.

این مسیر به انتشار مخزن روی GitHub وابسته است. تا وقتی مخزن منتشر نشده، آپدیت خودکار چیزی برای چک کردن ندارد.

## ساخت از سورس

به [.NET 8 SDK](https://dotnet.microsoft.com/download) نیاز داری. از ریشه مخزن:

```powershell
git clone https://github.com/OWNER_PLACEHOLDER/IranianLauncher.git
cd IranianLauncher/src/AmericasLauncher
dotnet build
dotnet run
```

برای build مستقل و تک‌فایل:

```powershell
dotnet publish -c Release -r win-x64 --self-contained true `
  -p:PublishSingleFile=true `
  -p:IncludeNativeLibrariesForSelfExtract=true `
  -o publish
```

خروجی `publish\IranianLauncher.exe` است. اسکریپت‌های `.\build.ps1` و `.\publish.ps1` همین کار را با نسخه‌گذاری و ساخت zip انجام می‌دهند. جزئیات کامل در [docs/BUILD.md](docs/BUILD.md).

## اعتبار و لایسنس

Iranian Launcher زیر [GNU GPL v3.0 only](LICENSE) منتشر می‌شود (`GPL-3.0-only`). متن کامل در [LICENSE](LICENSE) و جزئیات اعتبار در [NOTICE](NOTICE) است.

**پایه: Americas Launcher از isaac-btw، زیر GPL-3.0.**

- مخزن اصلی: [github.com/isaac-btw/AmericasLauncher](https://github.com/isaac-btw/AmericasLauncher)
- Iranian Launcher یک فورک مستقل است و وابسته به Americas Launcher نیست.
- اعلان‌های کپی‌رایت و شناسه‌های SPDX اصلی در فایل‌های سورس باقی مانده‌اند.

این پروژه هیچ ارتباطی با Rockstar Games، Take-Two، GTA، XCL، VIctory، Darner، FoxHound، Leila یا PortWatch VI ندارد؛ هر کدام از این‌ها پروژه‌ای جدا با لایسنس خودش است. فقط با فایل‌های بازی‌ای کار کن که قانونی مالکشان هستی.

## مشارکت

Issue و PR خوش‌آمد است. برای تغییرات بزرگ بهتر است اول یک issue باز کنی تا مسیر کار هماهنگ شود. اگر runner تازه‌ای اضافه می‌کنی یا چیزی را درست می‌کنی، اعتبار Americas Launcher و isaac-btw را در کد و مستندات نگه دار؛ این فورک باید قابل ردیابی بماند.
