پروژه اندروید NOKTA 4.1
========================
این پروژه Android Studio است و رابط وب NOKTA را داخل WebView به اپلیکیشن اندروید تبدیل می‌کند.
حداقل اندروید: Android 6 (API 23)
Compile SDK: 35
Application ID: com.nokta.app

ساخت APK:
1) Android Studio را نصب کن.
2) پوشه NOKTA_Android_APK_Project را با Android Studio باز کن.
3) اجازه بده Gradle و Android SDK لازم دانلود شوند.
4) از منوی Build > Build Bundle(s) / APK(s) > Build APK(s) را انتخاب کن.
5) خروجی debug در app/build/outputs/apk/debug/app-debug.apk ساخته می‌شود.

برای انتشار عمومی، از Build > Generate Signed Bundle / APK استفاده کن و کلید امضای اختصاصی بساز.
این محیط فعلی Android SDK، Gradle و ابزار امضای APK ندارد؛ بنابراین APK باینری از اینجا کامپایل نشده است.
اطلاعات اپ در فضای محلی WebView ذخیره می‌شود. از داخل برنامه پشتیبان JSON بگیر.

ساخت APK بدون نصب Android Studio (روش آنلاین)
1) وارد https://github.com شو و یک حساب رایگان بساز یا وارد حساب خودت شو.
2) یک مخزن جدید (New repository) بساز؛ بهتر است نام آن NOKTA باشد و Public یا Private بودنش را خودت انتخاب کن.
3) فایل ZIP پروژه را از حالت فشرده خارج کن و تمام فایل‌ها و پوشه‌های داخل NOKTA_Android_APK_Project را در مخزن GitHub بارگذاری کن. پوشه مخفی .github را هم حتماً بارگذاری کن.
4) در مخزن، بخش Actions را باز کن. گردش‌کار «Build NOKTA APK» باید دیده شود. اگر خودکار اجرا نشده، روی آن بزن و Run workflow را انتخاب کن.
5) پس از پایان موفق، وارد اجرای سبزرنگ شو و از بخش Artifacts فایل NOKTA-Android-4.1-APK را دانلود کن.
6) ZIP دانلودشده را باز کن؛ فایل app-debug.apk داخل آن است. آن را به گوشی منتقل و نصب کن. ممکن است اندروید برای نصب از این منبع اجازه بخواهد.

نکته: این روش APK را روی سرورهای GitHub می‌سازد؛ در این محیط امکان کامپایل و تحویل مستقیم APK باینری وجود ندارد.
