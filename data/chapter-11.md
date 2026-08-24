# فصل یازده: توسعه‌ی سرویس‌های آماده‌ی Production

<!-- source-pdf-page: 378 -->

## در این فصل می‌خوانید

- توسعه‌ی سرویس‌های امن
- به‌کارگیری الگوی Externalized configuration
- به‌کارگیری الگوهای observability:
  - Health check API
  - Log aggregation
  - Distributed tracing
  - Exception tracking
  - Application metrics
  - Audit logging
- ساده‌تر کردن توسعه‌ی سرویس‌ها با الگوی Microservice chassis

مری و تیمش احساس می‌کردند بر تجزیه‌ی سرویس‌ها، ارتباط بین سرویس‌ها، مدیریت تراکنش، query و طراحی منطق کسب‌وکار و همین‌طور تست مسلط شده‌اند. آن‌ها مطمئن بودند که می‌توانند سرویس‌هایی بسازند که نیازمندی‌های functional را برآورده کنند. اما برای اینکه سرویسی آماده‌ی استقرار در Production باشد، باید مطمئن می‌شدند سه ویژگی کیفی بسیار مهم دیگر را هم دارد: امنیت، configurability و observability.

<!-- source-pdf-page: 379 -->

اولین ویژگی کیفی، امنیت اپلیکیشن است. مگر اینکه بخواهید نام شرکتتان به‌خاطر نشت دیتا سرخط خبرها شود، توسعه‌ی اپلیکیشن امن ضروری است. خوشبختانه بیشتر جنبه‌های امنیت در معماری میکروسرویس با اپلیکیشن مونولیتی تفاوتی ندارند. تیم FTGO می‌دانست بخش بزرگی از چیزهایی که طی سال‌ها توسعه‌ی مونولیت یاد گرفته، درباره‌ی میکروسرویس‌ها هم صدق می‌کند. بااین‌حال، معماری میکروسرویس شما را مجبور می‌کند بعضی جنبه‌های امنیت در سطح اپلیکیشن را به‌شکل متفاوتی پیاده کنید. مثلاً به سازوکاری نیاز دارید که هویت کاربر را از یک سرویس به سرویس دیگر منتقل کند.

دومین ویژگی کیفی‌ای که باید به آن بپردازید، configurability سرویس است. یک سرویس معمولاً از یک یا چند سرویس خارجی مثل message brokerها و دیتابیس‌ها استفاده می‌کند. محل شبکه‌ای و credentialهای هر سرویس خارجی اغلب به محیط اجرای سرویس بستگی دارد. نمی‌توانید propertyهای پیکربندی را داخل سرویس hard-code کنید. در عوض باید از سازوکار externalized configuration استفاده کنید که propertyهای پیکربندی را هنگام اجرا در اختیار سرویس می‌گذارد.

سومین ویژگی کیفی observability است. تیم FTGO برای اپلیکیشن فعلی monitoring و logging را پیاده کرده بود. اما معماری میکروسرویس یک distributed system است و چالش‌های دیگری هم به‌وجود می‌آورد. هر درخواست را API gateway و دست‌کم یک سرویس رسیدگی می‌کنند. مثلاً تصور کنید می‌خواهید بفهمید کدام‌یک از شش سرویس باعث مشکل latency شده است؛ یا وقتی log entryها در پنج سرویس مختلف پراکنده‌اند، می‌خواهید بفهمید یک درخواست چطور رسیدگی شده است. برای اینکه درک رفتار اپلیکیشن و عیب‌یابی مشکل‌ها آسان‌تر شود، باید چند الگوی observability را پیاده کنید.

این فصل را با توضیح نحوه‌ی پیاده‌سازی امنیت در معماری میکروسرویس شروع می‌کنم. سپس درباره‌ی طراحی سرویس‌های configurable و چند سازوکار متفاوت پیکربندی سرویس حرف می‌زنم. بعد می‌بینیم چطور با الگوهای observability فهم و عیب‌یابی سرویس‌ها را آسان‌تر کنیم. در پایان هم نشان می‌دهم چطور با ساخت سرویس‌ها روی یک framework از نوع microservice chassis، پیاده‌سازی این concernها و concernهای دیگر را ساده‌تر کنیم.

اول از امنیت شروع کنیم.

## ۱۱.۱ توسعه‌ی سرویس‌های امن

امنیت سایبری به مسئله‌ای حیاتی برای همه‌ی سازمان‌ها تبدیل شده است. تقریباً هر روز خبری می‌بینیم که هکرها دیتای شرکتی را دزدیده‌اند. یک سازمان برای توسعه‌ی نرم‌افزار امن و دور ماندن از چنین خبرهایی باید با طیف متنوعی از مسائل امنیتی روبه‌رو شود: امنیت فیزیکی سخت‌افزار، رمزنگاری دیتای در حال انتقال و دیتای ذخیره‌شده، authentication و authorization و سیاست‌های patch کردن آسیب‌پذیری‌های نرم‌افزار. بیشتر این مسائل، چه از معماری مونولیتی استفاده کنید و چه از معماری میکروسرویس، یکسان‌اند. تمرکز این بخش روی تأثیر معماری میکروسرویس بر امنیت در سطح اپلیکیشن است.

<!-- source-pdf-page: 380 -->

توسعه‌دهنده‌ی اپلیکیشن عمدتاً مسئول پیاده‌سازی چهار جنبه‌ی متفاوت امنیت است:

- **Authentication:** بررسی هویت اپلیکیشن یا انسانی که می‌خواهد به اپلیکیشن دسترسی پیدا کند؛ همان موجودیتی که principal نامیده می‌شود. مثلاً اپلیکیشن معمولاً credentialهای principal را بررسی می‌کند؛ چیزهایی مثل شناسه‌ی کاربری و رمز عبور، یا API key و secret یک اپلیکیشن.
- **Authorization:** بررسی اینکه آیا principal اجازه دارد operation درخواستی را روی دیتای مشخص‌شده انجام دهد یا نه. اپلیکیشن‌ها اغلب ترکیبی از امنیت مبتنی بر role و access control listها یا ACLها را به‌کار می‌گیرند. در امنیت مبتنی بر role، به هر کاربر یک یا چند role داده می‌شود که اجازه‌ی فراخوانی operationهای مشخصی را به او می‌دهند. ACLها به کاربر یا role اجازه می‌دهند operationی را روی یک business object یا aggregate مشخص انجام دهد.
- **Auditing:** ردگیری operationهایی که principal انجام می‌دهد تا مسائل امنیتی شناسایی شوند، پشتیبانی مشتری بهتر انجام شود و compliance رعایت شود.
- **ارتباط بین‌پردازشی امن:** در حالت ایدئال تمام ارتباط‌های ورودی و خروجی سرویس باید روی Transport Layer Security یا TLS انجام شوند. حتی ممکن است ارتباط بین سرویس‌ها هم به authentication نیاز داشته باشد.

در بخش ۱۱.۳ auditing را با جزئیات توضیح می‌دهم و هنگام بحث درباره‌ی service meshها در بخش ۱۱.۴.۱ هم به امن‌سازی ارتباط بین سرویس‌ها اشاره می‌کنم. تمرکز این بخش روی پیاده‌سازی authentication و authorization است.

ابتدا توضیح می‌دهم امنیت در اپلیکیشن مونولیتی FTGO چطور پیاده شده است. سپس چالش‌های پیاده‌سازی امنیت در معماری میکروسرویس را بررسی می‌کنم و می‌بینیم چرا تکنیک‌هایی که در معماری مونولیتی خوب جواب می‌دهند، در معماری میکروسرویس قابل استفاده نیستند. بعد از آن به نحوه‌ی پیاده‌سازی امنیت در معماری میکروسرویس می‌پردازم.

بیایید اول ببینیم اپلیکیشن مونولیتی FTGO امنیت را چطور مدیریت می‌کند.

### ۱۱.۱.۱ مروری بر امنیت در یک اپلیکیشن مونولیتی سنتی

اپلیکیشن FTGO چند نوع کاربر انسانی دارد: مشتری‌ها، پیک‌ها و کارکنان رستوران. آن‌ها با اپلیکیشن‌های وب مبتنی بر مرورگر و اپلیکیشن‌های موبایل به سیستم دسترسی پیدا می‌کنند. همه‌ی کاربران FTGO برای دسترسی به اپلیکیشن باید login کنند. شکل ۱۱.۱ نشان می‌دهد clientهای اپلیکیشن مونولیتی FTGO چطور authentication می‌شوند و درخواست می‌فرستند.

وقتی کاربر با شناسه‌ی کاربری و رمز عبورش login می‌کند، client یک درخواست `POST` حاوی credentialهای کاربر به اپلیکیشن FTGO می‌فرستد. اپلیکیشن FTGO credentialها را بررسی می‌کند و یک session token به client برمی‌گرداند. client این session token را در تمام درخواست‌های بعدی‌اش به اپلیکیشن FTGO می‌فرستد.

شکل ۱۱.۲ نمایی سطح‌بالا از نحوه‌ی پیاده‌سازی امنیت در اپلیکیشن FTGO را نشان می‌دهد. این اپلیکیشن با Java نوشته شده و از framework مربوط به Spring Security استفاده می‌کند، اما من طراحی را با اصطلاح‌های عمومی توضیح می‌دهم تا برای frameworkهای دیگری مثل Passport در NodeJS هم کاربرد داشته باشد.

<!-- source-pdf-page: 381 -->

![شکل ۱۱.۱](images/chapter-11/figure-11-1.png)

**شکل ۱۱.۱ — یک client اپلیکیشن FTGO ابتدا login می‌کند تا session token بگیرد که اغلب یک cookie است. client این session token را در هر درخواست بعدی‌اش به اپلیکیشن می‌فرستد.**

> **استفاده از یک security framework**
>
> پیاده‌سازی درست authentication و authorization دشوار است. بهتر است از یک security framework امتحان‌پس‌داده استفاده کنید. انتخاب framework به technology stack اپلیکیشن بستگی دارد. چند framework محبوب عبارت‌اند از:
>
> - [Spring Security](https://projects.spring.io/spring-security/): framework محبوبی برای اپلیکیشن‌های Java که authentication و authorization را مدیریت می‌کند و قابلیت‌های پیشرفته‌ای دارد.
> - [Apache Shiro](https://shiro.apache.org): framework دیگری برای Java.
> - [Passport](http://www.passportjs.org): security framework محبوبی برای اپلیکیشن‌های NodeJS که تمرکزش روی authentication است.

یکی از بخش‌های کلیدی معماری امنیت، session است که شناسه و roleهای principal را نگه می‌دارد. FTGO یک اپلیکیشن سنتی Java EE است؛ بنابراین session آن یک session درون‌حافظه‌ای از نوع `HttpSession` است. هر session با یک session token شناخته می‌شود که client آن را در هر درخواست می‌فرستد. این token معمولاً opaque است؛ مثلاً یک عدد تصادفی با قدرت رمزنگاری بالا. session token اپلیکیشن FTGO یک HTTP cookie به نام `JSESSIONID` است.

بخش کلیدی دیگر پیاده‌سازی امنیت، security context است که اطلاعات کاربرِ درخواست جاری را نگه می‌دارد. framework مربوط به Spring Security از رویکرد استاندارد Java EE استفاده می‌کند و security context را در یک متغیر static و thread-local نگه می‌دارد؛ بنابراین هر کدی که برای رسیدگی به درخواست فراخوانی شود به‌راحتی به آن دسترسی دارد.

<!-- source-pdf-page: 382 -->

یک request handler می‌تواند `SecurityContextHolder.getContext().getAuthentication()` را فراخوانی کند تا اطلاعاتی مثل هویت و roleهای کاربر جاری را به‌دست آورد. در مقابل، framework مربوط به Passport، security context را در attribute مربوط به `user` درخواست نگه می‌دارد.

![شکل ۱۱.۲](images/chapter-11/figure-11-2.png)

**شکل ۱۱.۲ — وقتی client اپلیکیشن FTGO درخواست login می‌فرستد، `LoginHandler` کاربر را authentication می‌کند، اطلاعات کاربر را در session مقداردهی اولیه می‌کند و session tokenای به‌شکل cookie برمی‌گرداند که session را به‌صورت امن مشخص می‌کند. سپس وقتی client درخواستی حاوی session token می‌فرستد، `SessionBasedSecurityInterceptor` اطلاعات کاربر را از session مشخص‌شده می‌گیرد و security context را می‌سازد. request handlerهایی مثل `OrderDetailsRequestHandler` اطلاعات کاربر را از security context می‌گیرند.**

ترتیب رخدادهای شکل ۱۱.۲ این است:

1. client یک درخواست login به اپلیکیشن FTGO می‌فرستد.
2. `LoginHandler` درخواست login را رسیدگی می‌کند، credentialها را بررسی می‌کند، session را می‌سازد و اطلاعات principal را در آن نگه می‌دارد.
3. `LoginHandler` یک session token به client برمی‌گرداند.
4. client، session token را در درخواست‌هایی می‌فرستد که operationها را فراخوانی می‌کنند.
5. ابتدا `SessionBasedSecurityInterceptor` این درخواست‌ها را پردازش می‌کند. interceptor با بررسی session token هر درخواست را authentication می‌کند و یک security context می‌سازد. security context، principal و roleهایش را توصیف می‌کند.

<!-- source-pdf-page: 383 -->

6. request handler از security context استفاده می‌کند تا مشخص کند آیا کاربر اجازه‌ی انجام operation درخواستی را دارد یا نه و هویت او را به‌دست آورد.

اپلیکیشن FTGO از authorization مبتنی بر role استفاده می‌کند. چند role متناظر با انواع مختلف کاربران تعریف شده‌اند؛ از جمله `CONSUMER`، `RESTAURANT`، `COURIER` و `ADMIN`. اپ با سازوکار declarative security در Spring Security دسترسی به URLها و متدهای سرویس را به roleهای مشخصی محدود می‌کند. roleها در منطق کسب‌وکار هم تنیده شده‌اند. مثلاً یک مشتری فقط می‌تواند به سفارش‌های خودش دسترسی داشته باشد، اما administrator می‌تواند همه‌ی سفارش‌ها را ببیند.

طراحی امنیت اپلیکیشن مونولیتی FTGO تنها یکی از روش‌های ممکن برای پیاده‌سازی امنیت است. مثلاً یکی از ایرادهای session درون‌حافظه‌ای این است که همه‌ی درخواست‌های مربوط به یک session باید به همان instance اپلیکیشن route شوند. این الزام، load balancing و عملیات را پیچیده می‌کند. مثلاً باید یک سازوکار session draining پیاده کنید که پیش از خاموش کردن instance اپلیکیشن صبر کند تا همه‌ی sessionها منقضی شوند. راه دیگری که این مشکلات را ندارد، ذخیره‌ی session در دیتابیس است.

گاهی می‌توانید session سمت سرور را به‌طور کامل حذف کنید. مثلاً بسیاری از اپلیکیشن‌ها API clientهایی دارند که credentialهایی مثل API key و secret را در هر درخواست می‌فرستند. در نتیجه نیازی به نگهداری session سمت سرور نیست. روش دیگر این است که اپلیکیشن state مربوط به session را در خود session token نگه دارد. کمی بعد در همین بخش یکی از روش‌های استفاده از session token برای نگهداری state مربوط به session را توضیح می‌دهم. اما اول سراغ چالش‌های پیاده‌سازی امنیت در معماری میکروسرویس برویم.

### ۱۱.۱.۲ پیاده‌سازی امنیت در معماری میکروسرویس

معماری میکروسرویس یک معماری توزیع‌شده است. هر درخواست خارجی را API gateway و دست‌کم یک سرویس رسیدگی می‌کنند. برای نمونه query مربوط به `getOrderDetails()` را در نظر بگیرید که در فصل ۸ گفتیم. API gateway این query را با فراخوانی چند سرویس از جمله Order Service، Kitchen Service و Accounting Service رسیدگی می‌کند. هر سرویس باید بعضی جنبه‌های امنیت را پیاده کند. مثلاً Order Service فقط باید اجازه دهد هر مشتری سفارش‌های خودش را ببیند و این کار به ترکیبی از authentication و authorization نیاز دارد. برای پیاده‌سازی امنیت در معماری میکروسرویس باید مشخص کنیم چه بخشی مسئول authentication کاربر است و چه بخشی مسئول authorization.

یکی از چالش‌ها این است که نمی‌توانیم طراحی اپلیکیشن مونولیتی را عیناً کپی کنیم. دو جنبه از معماری امنیت اپلیکیشن مونولیتی در معماری میکروسرویس اصلاً قابل استفاده نیستند:

- **security context درون‌حافظه‌ای:** نمی‌شود برای انتقال هویت کاربر از security context درون‌حافظه‌ای مثل thread-local استفاده کرد. سرویس‌ها حافظه‌ی مشترک ندارند؛ بنابراین نمی‌توانند هویت کاربر را با چنین security contextای منتقل کنند. در معماری میکروسرویس به سازوکار دیگری برای انتقال هویت کاربر از یک سرویس به سرویس دیگر نیاز داریم.

<!-- source-pdf-page: 384 -->

- **session متمرکز:** وقتی security context درون‌حافظه‌ای منطقی نیست، session درون‌حافظه‌ای هم منطقی نخواهد بود. از نظر تئوری چند سرویس می‌توانند به یک session مبتنی بر دیتابیس دسترسی داشته باشند، اما این کار اصل loose coupling را نقض می‌کند. در معماری میکروسرویس به سازوکار دیگری برای session نیاز داریم.

بررسی امنیت در معماری میکروسرویس را با authentication شروع کنیم.

#### مدیریت authentication در API gateway

چند روش مختلف برای مدیریت authentication وجود دارد. یک گزینه این است که هر سرویس کاربر را authentication کند. مشکل این روش آن است که درخواست‌های authenticationنشده را وارد شبکه‌ی داخلی می‌کند و متکی به این است که همه‌ی تیم‌های توسعه امنیت را در تمام سرویس‌هایشان به‌درستی پیاده کنند. در نتیجه خطر وجود آسیب‌پذیری امنیتی در اپلیکیشن قابل‌توجه است.

مشکل دیگرِ پیاده‌سازی authentication در سرویس‌ها این است که clientهای مختلف به روش‌های متفاوت authentication می‌شوند. API clientهای خالص مثلاً با basic authentication در هر درخواست credentialهایشان را می‌فرستند. clientهای دیگر ممکن است ابتدا login کنند و بعد در هر درخواست session token بفرستند. نمی‌خواهیم سرویس‌ها مجبور باشند مجموعه‌ی متنوعی از سازوکارهای authentication را مدیریت کنند.

روش بهتر این است که API gateway پیش از فرستادن درخواست به سرویس‌ها، آن را authentication کند. متمرکز کردن authentication مربوط به API در API gateway این مزیت را دارد که فقط یک نقطه باید درست پیاده شود و احتمال آسیب‌پذیری امنیتی بسیار کمتر است. مزیت دیگر این است که فقط API gateway باید با سازوکارهای مختلف authentication سروکار داشته باشد و این پیچیدگی را از سرویس‌ها پنهان می‌کند.

شکل ۱۱.۳ نحوه‌ی کار این رویکرد را نشان می‌دهد. clientها نزد API gateway authentication می‌شوند. API clientها در هر درخواست credential می‌فرستند. clientهای مبتنی بر login، credentialهای کاربر را با `POST` به بخش authentication در API gateway می‌فرستند و session token می‌گیرند. وقتی API gateway درخواستی را authentication کرد، یک یا چند سرویس را فراخوانی می‌کند.

> **Pattern: Access token**
>
> API gateway در فراخوانی سرویس‌ها tokenای شامل اطلاعات کاربر، مثل هویت و roleهای او، به آن‌ها می‌فرستد. [شرح الگو](http://microservices.io/patterns/security/access-token.html)

سرویسی که API gateway فراخوانی می‌کند باید بداند principal درخواست چه کسی است. همچنین باید مطمئن شود درخواست authentication شده است. راه‌حل این است که API gateway در هر درخواست سرویس یک token قرار دهد. سرویس با token درخواست را اعتبارسنجی می‌کند و اطلاعات principal را به‌دست می‌آورد. API gateway می‌تواند همین token را به clientهای session-oriented بدهد تا به‌عنوان session token استفاده کنند.

<!-- source-pdf-page: 385 -->

![شکل ۱۱.۳](images/chapter-11/figure-11-3.png)

**شکل ۱۱.۳ — API gateway درخواست‌های clientها را authentication می‌کند و در درخواست‌هایی که به سرویس‌ها می‌فرستد یک security token قرار می‌دهد. سرویس‌ها با این token اطلاعات principal را به‌دست می‌آورند. API gateway می‌تواند از security token به‌عنوان session token هم استفاده کند.**

ترتیب رخدادها برای API clientها این است:

1. client درخواستی حاوی credentialها می‌فرستد.
2. API gateway credentialها را authentication می‌کند، یک security token می‌سازد و آن را به سرویس یا سرویس‌ها می‌فرستد.

ترتیب رخدادها برای clientهای مبتنی بر login این است:

1. client یک درخواست login حاوی credentialها می‌فرستد.
2. API gateway یک security token برمی‌گرداند.
3. client، security token را در درخواست‌هایی می‌فرستد که operationها را فراخوانی می‌کنند.
4. API gateway، security token را اعتبارسنجی و به سرویس یا سرویس‌ها forward می‌کند.

کمی بعد در همین فصل نحوه‌ی پیاده‌سازی tokenها را توضیح می‌دهم؛ اما اول سراغ جنبه‌ی اصلی دیگر امنیت، یعنی authorization، برویم.

<!-- source-pdf-page: 386 -->

#### مدیریت authorization

authentication کردن credentialهای client مهم است، اما کافی نیست. اپلیکیشن باید سازوکار authorization هم داشته باشد تا بررسی کند آیا client اجازه‌ی انجام operation درخواستی را دارد یا نه. مثلاً در اپلیکیشن FTGO فقط مشتری‌ای که `Order` را ثبت کرده ــ نمونه‌ای از امنیت مبتنی بر instance ــ و کارشناس خدمات مشتری که به او کمک می‌کند می‌توانند query مربوط به `getOrderDetails()` را فراخوانی کنند.

یکی از محل‌های پیاده‌سازی authorization، API gateway است. مثلاً می‌تواند دسترسی به `GET /orders/{orderId}` را فقط به کاربران دارای نقش مشتری یا کارشناس خدمات مشتری محدود کند. اگر کاربری اجازه‌ی دسترسی به path مشخصی را نداشته باشد، API gateway می‌تواند پیش از forward کردن درخواست به سرویس، آن را رد کند. متمرکز کردن authorization در API gateway هم مثل authentication خطر آسیب‌پذیری‌های امنیتی را کاهش می‌دهد. می‌توانید authorization را در API gateway با security frameworkای مثل Spring Security پیاده کنید.

یکی از ایرادهای پیاده‌سازی authorization در API gateway این است که خطر coupling میان API gateway و سرویس‌ها را به‌وجود می‌آورد و باعث می‌شود مجبور شوید آن‌ها را هماهنگ با هم به‌روز کنید. علاوه بر این، API gateway معمولاً فقط می‌تواند دسترسی مبتنی بر role را برای URL pathها پیاده کند. در عمل معمولاً نمی‌تواند ACLهایی را پیاده کند که دسترسی به تک‌تک domain objectها را کنترل می‌کنند، چون این کار به شناخت دقیق منطق domain سرویس نیاز دارد.

محل دیگر پیاده‌سازی authorization خود سرویس‌ها هستند. یک سرویس می‌تواند authorization مبتنی بر role را برای URLها و متدهای سرویس پیاده کند. همچنین می‌تواند برای مدیریت دسترسی به aggregateها ACL داشته باشد. مثلاً Order Service می‌تواند سازوکار authorization مبتنی بر role و ACL را برای کنترل دسترسی به سفارش‌ها پیاده کند. سرویس‌های دیگر FTGO هم منطق authorization مشابهی دارند.

#### استفاده از JWT برای انتقال هویت و roleهای کاربر

هنگام پیاده‌سازی امنیت در معماری میکروسرویس باید تصمیم بگیرید API gateway برای انتقال اطلاعات کاربر به سرویس‌ها از چه نوع tokenای استفاده کند. دو نوع token پیش رو دارید. یکی opaque token است که معمولاً یک UUID است. ایراد opaque tokenها این است که کارایی و availability را کاهش و latency را افزایش می‌دهند؛ چون گیرنده‌ی چنین tokenای باید برای اعتبارسنجی آن و دریافت اطلاعات کاربر، یک فراخوانی هم‌زمان RPC به security service انجام دهد.

روش جایگزین که فراخوانی security service را حذف می‌کند، استفاده از transparent token حاوی اطلاعات کاربر است. JSON Web Token یا JWT یکی از استانداردهای محبوب برای transparent token است. JWT روشی استاندارد برای نمایش امن claimهایی مثل هویت و roleهای کاربر میان دو طرف است. JWT یک payload دارد که JSON objectای حاوی اطلاعات کاربر مثل هویت و roleها و metadataهای دیگری مثل تاریخ انقضاست. JWT با secretای امضا می‌شود که فقط سازنده‌ی آن، مثل API gateway، و گیرنده‌اش، مثل سرویس، آن را می‌دانند. این secret اجازه نمی‌دهد شخص ثالث خرابکار JWT را جعل یا دست‌کاری کند.

<!-- source-pdf-page: 387 -->

یکی از مسائل JWT این است که چون token خودبسنده است، نمی‌توان آن را revoke کرد. طبق طراحی، سرویس پس از بررسی امضای JWT و تاریخ انقضایش operation درخواستی را اجرا می‌کند. بنابراین راه عملی‌ای برای revoke کردن یک JWT مشخص که به دست شخص ثالث خرابکار افتاده وجود ندارد. راه‌حل این است که JWTهایی با زمان انقضای کوتاه صادر شوند تا کارهایی که شخص خرابکار می‌تواند انجام دهد محدود بماند. البته JWTهای کوتاه‌عمر هم یک ایراد دارند: اپلیکیشن برای فعال نگه داشتن session باید پیوسته JWT تازه صادر کند. خوشبختانه این یکی از پروتکل‌های متعددی است که استاندارد امنیتی OAuth 2.0 حل می‌کند. ببینیم چطور.

#### استفاده از OAuth 2.0 در معماری میکروسرویس

فرض کنید می‌خواهید برای FTGO یک User Service پیاده کنید که دیتابیس کاربران شامل credentialها و roleها را مدیریت می‌کند. API gateway برای authentication درخواست client و دریافت JWT، User Service را فراخوانی می‌کند. می‌توانید API مربوط به User Service را طراحی و با web framework دلخواهتان پیاده کنید. اما این قابلیتی عمومی است و مخصوص FTGO نیست؛ بنابراین توسعه‌ی چنین سرویسی استفاده‌ی بهینه‌ای از منابع توسعه نخواهد بود.

خوشبختانه لازم نیست این زیرساخت امنیتی را خودتان بسازید. می‌توانید از سرویس یا framework آماده‌ای استفاده کنید که استاندارد OAuth 2.0 را پیاده کرده است. OAuth 2.0 یک پروتکل authorization است که در اصل برای این طراحی شد که کاربر یک سرویس cloud عمومی مثل GitHub یا Google بتواند بدون افشای رمز عبورش، به اپلیکیشن شخص ثالث اجازه‌ی دسترسی به اطلاعاتش را بدهد. مثلاً OAuth 2.0 همان سازوکاری است که با آن می‌توانید به یک سرویس Continuous Integration یا CI مبتنی بر cloud اجازه دهید به repository شما در GitHub دسترسی پیدا کند.

با اینکه تمرکز اولیه‌ی OAuth 2.0 روی authorize کردن دسترسی به سرویس‌های cloud عمومی بود، می‌توانید از آن برای authentication و authorization در اپلیکیشن خودتان هم استفاده کنید. بیایید خیلی سریع ببینیم معماری میکروسرویس چطور می‌تواند OAuth 2.0 را به‌کار بگیرد.

> **درباره‌ی OAuth 2.0**
>
> OAuth 2.0 موضوع پیچیده‌ای است. در این فصل فقط می‌توانم مروری کوتاه ارائه کنم و توضیح دهم چطور می‌شود آن را در معماری میکروسرویس به‌کار گرفت. برای اطلاعات بیشتر کتاب آنلاین [OAuth 2.0 Servers](https://www.oauth.com) نوشته‌ی Aaron Parecki را ببینید. فصل ۷ کتاب [Spring Microservices in Action](https://livebook.manning.com/#!/book/spring-microservices-in-action/chapter-7/) هم این موضوع را پوشش می‌دهد.

مفهوم‌های کلیدی OAuth 2.0 عبارت‌اند از:

- **Authorization Server:** APIای برای authentication کاربران و دریافت access token و refresh token فراهم می‌کند. Spring OAuth نمونه‌ای عالی از framework ساخت authorization server مبتنی بر OAuth 2.0 است.
- **Access Token:** tokenای که اجازه‌ی دسترسی به Resource Server را می‌دهد. قالب access token به پیاده‌سازی بستگی دارد، اما بعضی پیاده‌سازی‌ها مثل Spring OAuth از JWT استفاده می‌کنند.

<!-- source-pdf-page: 388 -->

- **Refresh Token:** tokenای با عمر طولانی ولی قابل revoke که Client با آن AccessToken تازه می‌گیرد.
- **Resource Server:** سرویسی که با access token دسترسی را authorize می‌کند. در معماری میکروسرویس، سرویس‌ها همان resource serverها هستند.
- **Client:** clientای که می‌خواهد به Resource Server دسترسی پیدا کند. در معماری میکروسرویس، API Gateway همان client مربوط به OAuth 2.0 است.

کمی بعد در همین بخش نحوه‌ی پشتیبانی از clientهای مبتنی بر login را توضیح می‌دهم. اما اول ببینیم API clientها چطور authentication می‌شوند.

شکل ۱۱.۴ نشان می‌دهد API gateway چطور درخواست یک API client را authentication می‌کند. API gateway با فرستادن درخواست به authorization server مربوط به OAuth 2.0، API client را authentication می‌کند و سرور یک access token برمی‌گرداند. سپس API gateway یک یا چند درخواست حاوی access token به سرویس‌ها می‌فرستد.

ترتیب رخدادهای شکل ۱۱.۴ این است:

1. client درخواستی می‌فرستد و credentialهایش را با basic authentication ارائه می‌کند.
2. API gateway یک درخواست Password Grant در OAuth 2.0 به authentication server مربوط به OAuth 2.0 می‌فرستد.

![شکل ۱۱.۴](images/chapter-11/figure-11-4.png)

**شکل ۱۱.۴ — API gateway با فرستادن درخواست Password Grant به authentication server مربوط به OAuth 2.0، یک API client را authentication می‌کند. سرور access token برمی‌گرداند و API gateway آن را به سرویس‌ها می‌فرستد. سرویس امضای token را بررسی می‌کند و اطلاعاتی مثل هویت و roleهای کاربر را از آن بیرون می‌کشد.**

<!-- source-pdf-page: 389 -->

3. authentication server، credentialهای API client را اعتبارسنجی می‌کند و access token و refresh token برمی‌گرداند.
4. API gateway در درخواست‌هایی که به سرویس‌ها می‌فرستد access token را قرار می‌دهد. هر سرویس access token را اعتبارسنجی و با آن درخواست را authorize می‌کند.

یک API gateway مبتنی بر OAuth 2.0 می‌تواند با استفاده از access token به‌عنوان session token، clientهای session-oriented را authentication کند. علاوه بر این، وقتی access token منقضی شود، API gateway می‌تواند با refresh token یک access token تازه بگیرد. شکل ۱۱.۵ نشان می‌دهد API gateway چطور می‌تواند با OAuth 2.0 clientهای session-oriented را مدیریت کند. API client با فرستادن credentialهایش به endpoint مربوط به `/login` در API gateway، یک session را آغاز می‌کند. API gateway یک access token و یک refresh token به client برمی‌گرداند. سپس API client در درخواست‌هایش به API gateway هر دو token را می‌فرستد.

![شکل ۱۱.۵](images/chapter-11/figure-11-5.png)

**شکل ۱۱.۵ — client با فرستادن credentialهایش از طریق `POST` به API gateway، login می‌کند. API gateway با authorization server مربوط به OAuth 2.0 credentialها را authentication می‌کند و access token و refresh token را به‌شکل cookie برمی‌گرداند. client این tokenها را در درخواست‌هایش به API gateway می‌فرستد.**

ترتیب رخدادها این است:

1. client مبتنی بر login، credentialهایش را با `POST` به API gateway می‌فرستد.
2. `LoginHandler` در API gateway یک درخواست Password Grant در OAuth 2.0 به authentication server مربوط به OAuth 2.0 می‌فرستد.

<!-- source-pdf-page: 390 -->

3. authentication server، credentialهای client را اعتبارسنجی می‌کند و یک access token و یک refresh token برمی‌گرداند.
4. API gateway، access token و refresh token را مثلاً به‌شکل cookie به client برمی‌گرداند.
5. client در درخواست‌هایی که به API gateway می‌فرستد access token و refresh token را قرار می‌دهد.
6. `SessionAuthenticationInterceptor` در API gateway، access token را اعتبارسنجی می‌کند و آن را در درخواست‌هایی قرار می‌دهد که به سرویس‌ها می‌فرستد.

اگر access token منقضی شده یا در آستانه‌ی انقضا باشد، API gateway با یک درخواست Refresh Grant در OAuth 2.0 که refresh token را در خود دارد، access token تازه‌ای از authorization server می‌گیرد. اگر refresh token منقضی یا revoke نشده باشد، authorization server یک access token تازه برمی‌گرداند. API Gateway این access token تازه را هم به سرویس‌ها می‌فرستد و هم به client برمی‌گرداند.

یکی از مزیت‌های مهم OAuth 2.0 این است که استاندارد امنیتی امتحان‌پس‌داده‌ای است. با استفاده از یک OAuth 2.0 Authentication Server آماده، نه وقتتان را صرف اختراع دوباره‌ی چرخ می‌کنید و نه خطر طراحی سیستمی ناامن را می‌پذیرید. البته OAuth 2.0 تنها روش پیاده‌سازی امنیت در معماری میکروسرویس نیست. هر رویکردی که انتخاب کنید، سه ایده‌ی کلیدی این‌ها هستند:

- API gateway مسئول authentication کردن clientهاست.
- API gateway و سرویس‌ها برای جابه‌جایی اطلاعات principal از transparent tokenای مثل JWT استفاده می‌کنند.
- سرویس از token برای به‌دست آوردن هویت و roleهای principal استفاده می‌کند.

حالا که دیدیم چطور سرویس‌ها را امن کنیم، ببینیم چطور می‌شود آن‌ها را configurable کرد.

## ۱۱.۲ طراحی سرویس‌های configurable

تصور کنید مسئول Order History Service هستید. همان‌طور که شکل ۱۱.۶ نشان می‌دهد، این سرویس eventها را از Apache Kafka مصرف می‌کند و itemهای جدول AWS DynamoDB را می‌خواند و می‌نویسد. برای اجرای این سرویس به propertyهای پیکربندی مختلفی نیاز دارید؛ از جمله محل شبکه‌ای Apache Kafka و credentialها و محل شبکه‌ای AWS DynamoDB.

مقدار این propertyها به محیط اجرای سرویس بستگی دارد. مثلاً محیط توسعه و Production از brokerهای متفاوت Apache Kafka و credentialهای متفاوت AWS استفاده می‌کنند. hard-code کردن propertyهای یک محیط مشخص در سرویس deployable منطقی نیست، چون در آن صورت باید سرویس را برای هر محیط دوباره build کنید. در عوض، deployment pipeline باید سرویس را یک‌بار build کند و همان artifact در چند محیط مستقر شود.

hard-code کردن چند مجموعه property متفاوت در source code و انتخاب مجموعه‌ی مناسب هنگام اجرا، مثلاً با سازوکار profile در Spring Framework، هم منطقی نیست؛

<!-- source-pdf-page: 391 -->

![شکل ۱۱.۶](images/chapter-11/figure-11-6.png)

**شکل ۱۱.۶ — Order History Service از Apache Kafka و AWS DynamoDB استفاده می‌کند و باید با محل شبکه‌ای، credentialها و اطلاعات دیگر هر سرویس پیکربندی شود.**

چون این کار یک آسیب‌پذیری امنیتی ایجاد می‌کند و محل‌های قابل استقرار سرویس را محدود می‌سازد. علاوه بر این، دیتای حساس مثل credentialها باید به‌صورت امن در سازوکاری برای نگهداری secret ذخیره شوند؛ مثلاً [Hashicorp Vault](https://www.vaultproject.io) یا [AWS Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-paramstore.html). راه درست این است که با الگوی Externalized configuration، propertyهای مناسب را هنگام اجرا در اختیار سرویس قرار دهید.

> **Pattern: Externalized configuration**
>
> مقدار propertyهای پیکربندی مثل credentialهای دیتابیس و محل شبکه‌ای را هنگام اجرا در اختیار سرویس بگذارید. [شرح الگو](http://microservices.io/patterns/externalized-configuration.html)

سازوکار externalized configuration مقدار propertyهای پیکربندی را هنگام اجرا در اختیار instance سرویس می‌گذارد. دو رویکرد اصلی وجود دارد:

- **Push model:** زیرساخت استقرار، propertyهای پیکربندی را مثلاً به‌شکل environment variableهای سیستم‌عامل یا فایل پیکربندی به instance سرویس می‌دهد.
- **Pull model:** instance سرویس propertyهای پیکربندی‌اش را از configuration server می‌خواند.

هر دو رویکرد را بررسی می‌کنیم و با push model شروع می‌کنیم.

<!-- source-pdf-page: 392 -->

### ۱۱.۲.۱ استفاده از externalized configuration مبتنی بر push

push model به همکاری محیط استقرار و سرویس متکی است. محیط استقرار هنگام ساخت instance سرویس، propertyهای پیکربندی را در اختیارش قرار می‌دهد. همان‌طور که شکل ۱۱.۷ نشان می‌دهد، ممکن است این propertyها را به‌شکل environment variable بفرستد. روش دیگر این است که محیط استقرار propertyها را با یک فایل پیکربندی فراهم کند. سپس instance سرویس هنگام startup آن‌ها را می‌خواند.

![شکل ۱۱.۷](images/chapter-11/figure-11-7.png)

**شکل ۱۱.۷ — وقتی زیرساخت استقرار یک instance از Order History Service می‌سازد، environment variableهای حاوی externalized configuration را تنظیم می‌کند. Order History Service این environment variableها را می‌خواند.**

محیط استقرار و سرویس باید درباره‌ی روش ارائه‌ی propertyها توافق داشته باشند. سازوکار دقیق به محیط استقرار مشخص بستگی دارد. مثلاً فصل ۱۲ توضیح می‌دهد چطور می‌توانید environment variableهای یک container از نوع Docker را مشخص کنید.

فرض کنید تصمیم گرفته‌اید مقدار propertyهای externalized configuration را با environment variable ارائه کنید. اپلیکیشن می‌تواند برای دریافت مقدارها `System.getenv()` را فراخوانی کند. اما اگر توسعه‌دهنده‌ی Java باشید، احتمالاً از frameworkای استفاده می‌کنید که سازوکار راحت‌تری دارد. سرویس‌های FTGO با Spring Boot ساخته شده‌اند که سازوکار بسیار منعطفی برای externalized configuration دارد. این سازوکار propertyها را با قواعد اولویت‌بندی مشخص از منابع گوناگون می‌گیرد. ببینیم چطور کار می‌کند.

Spring Boot propertyها را از منابع مختلف می‌خواند. منابع زیر را برای معماری میکروسرویس مفید می‌دانم:

<!-- source-pdf-page: 393 -->

1. آرگومان‌های command line
2. `SPRING_APPLICATION_JSON`؛ یک environment variable سیستم‌عامل یا system property مربوط به JVM که حاوی JSON است
3. system propertyهای JVM
4. environment variableهای سیستم‌عامل
5. یک فایل پیکربندی در directory جاری

مقدار یک property از منبعی که در این فهرست بالاتر آمده، مقدار همان property از منبع پایین‌تر را override می‌کند. مثلاً environment variableهای سیستم‌عامل بر propertyهایی که از فایل پیکربندی خوانده شده‌اند اولویت دارند.

Spring Boot این propertyها را در اختیار `ApplicationContext` مربوط به Spring Framework می‌گذارد. مثلاً سرویس می‌تواند با annotation مربوط به `@Value` مقدار یک property را بگیرد:

```java
public class OrderHistoryDynamoDBConfiguration {

  @Value("${aws.region}")
  private String awsRegion;
```

Spring Framework فیلد `awsRegion` را با مقدار property مربوط به `aws.region` مقداردهی اولیه می‌کند. این property از یکی از منابع پیش‌گفته خوانده می‌شود؛ مثلاً فایل پیکربندی یا environment variable مربوط به `AWS_REGION`.

push model سازوکاری مؤثر و پرکاربرد برای پیکربندی سرویس است. بااین‌حال یک محدودیتش این است که پیکربندی دوباره‌ی سرویس در حال اجرا ممکن است دشوار یا حتی ناممکن باشد. شاید زیرساخت استقرار اجازه ندهد externalized configuration یک سرویس در حال اجرا را بدون restart تغییر دهید. مثلاً نمی‌توانید environment variableهای یک process در حال اجرا را تغییر دهید. محدودیت دیگر این است که ممکن است مقدار propertyها در تعریف تعداد زیادی سرویس پراکنده شود. به همین دلیل شاید بهتر باشد pull model را هم در نظر بگیرید. ببینیم چطور کار می‌کند.

### ۱۱.۲.۲ استفاده از externalized configuration مبتنی بر pull

در pull model، instance سرویس propertyهای پیکربندی‌اش را از configuration server می‌خواند. شکل ۱۱.۸ نحوه‌ی کار را نشان می‌دهد. هنگام startup، instance سرویس پیکربندی‌اش را از configuration service می‌گیرد. propertyهای لازم برای دسترسی به configuration server، مثل محل شبکه‌ای آن، از طریق سازوکار پیکربندی مبتنی بر push مثل environment variableها در اختیار instance سرویس قرار می‌گیرند.

روش‌های مختلفی برای پیاده‌سازی configuration server وجود دارند، از جمله:

- version control systemهایی مثل Git
- دیتابیس‌های SQL و NoSQL
- configuration serverهای تخصصی مثل Spring Cloud Config Server، ‏Hashicorp Vault که محل نگهداری دیتای حساسی مثل credentialهاست، و AWS Parameter Store

<!-- source-pdf-page: 394 -->

![شکل ۱۱.۸](images/chapter-11/figure-11-8.png)

**شکل ۱۱.۸ — هنگام startup، instance سرویس propertyهای پیکربندی‌اش را از configuration server می‌گیرد. زیرساخت استقرار propertyهای لازم برای دسترسی به configuration server را فراهم می‌کند.**

پروژه‌ی Spring Cloud Config نمونه‌ی خوبی از framework مبتنی بر configuration server است. این پروژه از یک server و یک client تشکیل می‌شود. server برای ذخیره‌ی propertyهای پیکربندی از backendهای مختلفی پشتیبانی می‌کند؛ از جمله version control systemها، دیتابیس‌ها و Hashicorp Vault. client، propertyها را از server می‌گیرد و آن‌ها را به Spring `ApplicationContext` تزریق می‌کند.

استفاده از configuration server چند مزیت دارد:

- **پیکربندی متمرکز:** همه‌ی propertyها در یک محل نگه‌داری می‌شوند و مدیریتشان آسان‌تر است. علاوه بر این، بعضی پیاده‌سازی‌ها برای حذف propertyهای تکراری اجازه می‌دهند مقدارهای پیش‌فرض سراسری تعریف کنید و هر سرویس در صورت نیاز آن‌ها را override کند.
- **رمزگشایی شفاف دیتای حساس:** رمزنگاری دیتای حساسی مثل credentialهای دیتابیس یک best practice امنیتی است. یکی از چالش‌های رمزنگاری این است که معمولاً instance سرویس باید دیتا را رمزگشایی کند و در نتیجه به keyهای رمزنگاری نیاز دارد. بعضی پیاده‌سازی‌های configuration server پیش از برگرداندن propertyها به سرویس، آن‌ها را خودکار رمزگشایی می‌کنند.
- **پیکربندی دوباره‌ی پویا:** سرویس می‌تواند مثلاً با polling، مقدارهای به‌روز propertyها را تشخیص دهد و خودش را دوباره پیکربندی کند.

ایراد اصلی configuration server این است که اگر زیرساخت آن را فراهم نکند، به جزء زیرساختی دیگری تبدیل می‌شود که باید راه‌اندازی و نگه‌داری شود. خوشبختانه frameworkهای اوپن‌سورس مختلفی مثل Spring Cloud Config اجرای configuration server را آسان‌تر می‌کنند.

حالا که طراحی سرویس‌های configurable را بررسی کردیم، سراغ طراحی سرویس‌های observable برویم.

## ۱۱.۳ طراحی سرویس‌های observable

فرض کنید اپلیکیشن FTGO را در Production مستقر کرده‌اید. احتمالاً می‌خواهید بدانید اپلیکیشن چه می‌کند: تعداد درخواست در ثانیه، میزان استفاده از منابع و موارد دیگر.

<!-- source-pdf-page: 395 -->

همچنین باید هنگام بروز مشکل، مثل از کار افتادن یک instance سرویس یا پر شدن دیسک، هشدار بگیرید؛ در حالت ایدئال پیش از آنکه کاربر تحت تأثیر قرار بگیرد. اگر هم مشکلی پیش آمد، باید بتوانید آن را عیب‌یابی و root cause را پیدا کنید.

بسیاری از جنبه‌های مدیریت اپلیکیشن در Production خارج از حوزه‌ی مسئولیت توسعه‌دهنده‌اند؛ مثلاً monitoring کردن availability و میزان استفاده از سخت‌افزار. این‌ها آشکارا مسئولیت تیم operations هستند. اما چند الگو وجود دارد که شما به‌عنوان توسعه‌دهنده‌ی سرویس باید پیاده کنید تا مدیریت و عیب‌یابی سرویس آسان‌تر شود. این الگوها که در شکل ۱۱.۹ آمده‌اند، رفتار و سلامت instance سرویس را آشکار می‌کنند. آن‌ها به monitoring system اجازه می‌دهند state سرویس را ردگیری و visualize کند و هنگام بروز مشکل هشدار بسازد. این الگوها عیب‌یابی مشکل‌ها را هم آسان‌تر می‌کنند.

برای طراحی سرویس‌های observable می‌توانید از الگوهای زیر استفاده کنید:

- **Health check API:** endpointای ارائه کنید که سلامت سرویس را برمی‌گرداند.
- **Log aggregation:** فعالیت سرویس را log کنید و logها را در logging server متمرکزی بنویسید که قابلیت جست‌وجو و هشدار دارد.

![شکل ۱۱.۹](images/chapter-11/figure-11-9.png)

**شکل ۱۱.۹ — الگوهای observability به توسعه‌دهندگان و تیم operations کمک می‌کنند رفتار اپلیکیشن را بفهمند و مشکل‌ها را عیب‌یابی کنند. توسعه‌دهندگان مسئول observable بودن سرویس‌هایشان هستند و تیم operations مسئول زیرساختی است که اطلاعات ارائه‌شده‌ی سرویس‌ها را جمع‌آوری می‌کند.**

<!-- source-pdf-page: 396 -->

- **Distributed tracing:** به هر درخواست خارجی یک شناسه‌ی یکتا اختصاص دهید و جریان آن میان سرویس‌ها را trace کنید.
- **Exception tracking:** exceptionها را به exception tracking service گزارش دهید؛ سرویسی که exceptionهای تکراری را یکی می‌کند، به توسعه‌دهندگان هشدار می‌دهد و روند رفع هر exception را پیگیری می‌کند.
- **Application metrics:** سرویس‌ها metricهایی مثل counter و gauge نگه می‌دارند و آن‌ها را در اختیار metrics server می‌گذارند.
- **Audit logging:** کارهای کاربران را log کنید.

ویژگی متمایز بیشتر این الگوها این است که هرکدام یک جزء مربوط به توسعه‌دهنده و یک جزء مربوط به operations دارند. مثلاً الگوی Health check API را در نظر بگیرید. توسعه‌دهنده مسئول است مطمئن شود سرویسش یک health check endpoint پیاده کرده و operations مسئول monitoring systemای است که دوره‌ای Health check API را فراخوانی می‌کند. در الگوی Log aggregation هم توسعه‌دهنده باید مطمئن شود سرویس‌هایش اطلاعات مفید را log می‌کنند، درحالی‌که operations مسئول log aggregation است.

بیایید تک‌تک این الگوها را بررسی کنیم و با Health check API شروع کنیم.

### ۱۱.۳.۱ استفاده از الگوی Health check API

گاهی یک سرویس در حال اجراست اما نمی‌تواند درخواست‌ها را رسیدگی کند. مثلاً ممکن است instance تازه‌راه‌اندازی‌شده هنوز آماده‌ی پذیرش درخواست نباشد. Consumer Service در FTGO حدود ۱۰ ثانیه زمان نیاز دارد تا adapterهای messaging و دیتابیس را مقداردهی اولیه کند. تا زمانی که instance سرویس آماده‌ی پردازش نیست، route کردن درخواست‌های HTTP به آن از طرف زیرساخت استقرار بی‌فایده است.

همچنین ممکن است instance سرویس بدون terminate شدن دچار failure شود. مثلاً یک باگ می‌تواند همه‌ی connectionهای دیتابیس یک instance از Consumer Service را مصرف کند و آن instance دیگر نتواند به دیتابیس دسترسی داشته باشد. زیرساخت استقرار نباید درخواست‌ها را به instanceای route کند که با وجود ادامه‌ی اجرا دچار failure شده است. اگر instance هم recover نشود، زیرساخت استقرار باید آن را terminate کند و instance تازه‌ای بسازد.

> **Pattern: Health check API**
>
> سرویس یک endpoint مربوط به Health check API مثل `GET /health` ارائه می‌کند که سلامت سرویس را برمی‌گرداند. [شرح الگو](http://microservices.io/patterns/observability/health-check-api.html)

instance سرویس باید بتواند به زیرساخت استقرار اعلام کند آیا توان رسیدگی به درخواست‌ها را دارد یا نه. راه‌حل خوب، پیاده‌سازی health check endpoint است که در شکل ۱۱.۱۰ می‌بینید. مثلاً کتابخانه‌ی Java مربوط به Spring Boot Actuator endpointای به نام `GET /actuator/health` پیاده می‌کند که فقط اگر سرویس سالم باشد status code برابر ۲۰۰ و در غیر این صورت ۵۰۳ برمی‌گرداند. کتابخانه‌ی HealthChecks در .NET هم

<!-- source-pdf-page: 397 -->

endpointای به نام `GET /hc` پیاده می‌کند. زیرساخت استقرار این endpoint را دوره‌ای فراخوانی می‌کند تا سلامت instance سرویس را تشخیص دهد و اگر ناسالم بود اقدام مناسب را انجام دهد.

![شکل ۱۱.۱۰](images/chapter-11/figure-11-10.png)

**شکل ۱۱.۱۰ — سرویس یک health check endpoint پیاده می‌کند که زیرساخت استقرار به‌صورت دوره‌ای آن را فراخوانی می‌کند تا سلامت instance سرویس را تشخیص دهد.**

`HealthCheckRequestHandler` معمولاً connectionهای instance سرویس با سرویس‌های خارجی را آزمایش می‌کند. مثلاً ممکن است یک test query روی دیتابیس اجرا کند. اگر همه‌ی تست‌ها موفق شوند، پاسخ سالمی مثل HTTP status code برابر ۲۰۰ برمی‌گرداند. اگر هرکدام دچار failure شود، پاسخ ناسالمی مثل HTTP status code برابر ۵۰۰ برمی‌گرداند.

ممکن است `HealthCheckRequestHandler` فقط یک پاسخ خالی HTTP با status code مناسب برگرداند. یا شاید شرح دقیقی از سلامت هر adapter ارائه کند. اطلاعات دقیق برای عیب‌یابی مفیدند، اما چون احتمال دارد حاوی اطلاعات حساس باشند، بعضی frameworkها مثل Spring Boot Actuator اجازه می‌دهند سطح جزئیات پاسخ health endpoint را پیکربندی کنید.

هنگام استفاده از health checkها باید دو مسئله را در نظر بگیرید. اول پیاده‌سازی endpoint است که باید سلامت instance سرویس را گزارش کند. دوم نحوه‌ی پیکربندی زیرساخت استقرار برای فراخوانی health check endpoint است. ابتدا پیاده‌سازی endpoint را بررسی کنیم.

#### پیاده‌سازی health check endpoint

کدی که health check endpoint را پیاده می‌کند باید به روشی سلامت instance سرویس را تشخیص دهد. یک رویکرد ساده این است که بررسی کند instance سرویس می‌تواند به سرویس‌های زیرساختی خارجی‌اش دسترسی داشته باشد یا نه. نحوه‌ی این بررسی به سرویس زیرساختی بستگی دارد.

<!-- source-pdf-page: 398 -->

مثلاً کد health check می‌تواند برای بررسی اتصال به RDBMS، connection دیتابیس بگیرد و یک test query اجرا کند. رویکرد پیشرفته‌تر اجرای یک synthetic transaction است که فراخوانی API سرویس از طرف client را شبیه‌سازی می‌کند. این نوع health check کامل‌تر است، اما احتمالاً پیاده‌سازی‌اش زمان بیشتری می‌برد و اجرای آن هم طولانی‌تر است.

Spring Boot Actuator نمونه‌ی عالی یک کتابخانه‌ی health check است. همان‌طور که گفتیم، endpoint مربوط به `/actuator/health` را پیاده می‌کند. کد این endpoint نتیجه‌ی اجرای مجموعه‌ای از health checkها را برمی‌گرداند. Spring Boot Actuator با تکیه بر convention over configuration، متناسب با سرویس‌های زیرساختی مورد استفاده‌ی سرویس، مجموعه‌ی معقولی از health checkها را پیاده می‌کند. مثلاً اگر سرویس از JDBC `DataSource` استفاده کند، Spring Boot Actuator یک health check تنظیم می‌کند که test query اجرا می‌کند. به همین ترتیب، اگر سرویس از message broker مربوط به RabbitMQ استفاده کند، health checkای خودکار تنظیم می‌شود که بالا بودن RabbitMQ server را بررسی می‌کند.

می‌توانید با پیاده‌سازی health checkهای بیشتر برای سرویس، این رفتار را customize کنید. برای ساخت health check سفارشی، classای تعریف می‌کنید که interface مربوط به `HealthIndicator` را پیاده می‌کند. این interface متد `health()` را تعریف می‌کند که پیاده‌سازی endpoint مربوط به `/actuator/health` آن را فراخوانی می‌کند. متد نتیجه‌ی health check را برمی‌گرداند.

#### فراخوانی health check endpoint

اگر کسی health check endpoint را فراخوانی نکند، فایده‌ی چندانی ندارد. هنگام استقرار سرویس باید زیرساخت استقرار را طوری پیکربندی کنید که این endpoint را فراخوانی کند. روش انجام کار به جزئیات زیرساخت استقرار بستگی دارد. مثلاً همان‌طور که در فصل ۳ گفتیم، می‌توانید بعضی service registryها مثل Netflix Eureka را طوری تنظیم کنید که برای تشخیص امکان route کردن ترافیک به instance سرویس، health check endpoint را فراخوانی کنند. فصل ۱۲ توضیح می‌دهد Docker و Kubernetes را چطور برای فراخوانی health check endpoint پیکربندی کنید.

### ۱۱.۳.۲ به‌کارگیری الگوی Log aggregation

logها ابزار ارزشمندی برای عیب‌یابی‌اند. اگر می‌خواهید بفهمید مشکل اپلیکیشن چیست، log fileها نقطه‌ی شروع خوبی‌اند. اما استفاده از log در معماری میکروسرویس دشوار است. مثلاً تصور کنید مشکلی در query مربوط به `getOrderDetails()` را debug می‌کنید. همان‌طور که در فصل ۸ گفتیم، اپلیکیشن FTGO این query را با API composition پیاده می‌کند. در نتیجه log entryهای موردنیاز شما در log fileهای API gateway و چند سرویس از جمله Order Service و Kitchen Service پراکنده‌اند.

> **Pattern: Log aggregation**
>
> logهای همه‌ی سرویس‌ها را در دیتابیس متمرکزی جمع کنید که قابلیت جست‌وجو و هشدار دارد. [شرح الگو](http://microservices.io/patterns/observability/application-logging.html)

<!-- source-pdf-page: 399 -->

راه‌حل، استفاده از log aggregation است. همان‌طور که شکل ۱۱.۱۱ نشان می‌دهد، pipeline مربوط به log aggregation، logهای همه‌ی instanceهای سرویس را به logging server متمرکزی می‌فرستد. وقتی logging server آن‌ها را ذخیره کرد، می‌توانید logها را ببینید، جست‌وجو و تحلیل کنید. همچنین می‌توانید هشدارهایی تعریف کنید که با ظاهر شدن پیام‌های مشخصی در logها فعال شوند.

![شکل ۱۱.۱۱](images/chapter-11/figure-11-11.png)

**شکل ۱۱.۱۱ — زیرساخت log aggregation، logهای هر instance سرویس را به logging server متمرکزی می‌فرستد. کاربران می‌توانند logها را ببینند و جست‌وجو کنند. همچنین می‌توانند هشدارهایی بسازند که وقتی log entryها با معیارهای جست‌وجو match شدند فعال شوند.**

logging pipeline و server معمولاً مسئولیت تیم operations هستند. اما توسعه‌دهندگان سرویس باید سرویس‌هایی بنویسند که logهای مفید تولید کنند. اول ببینیم یک سرویس چطور log می‌سازد.

#### سرویس چطور log تولید می‌کند

به‌عنوان توسعه‌دهنده‌ی سرویس باید دو مسئله را در نظر بگیرید. اول باید logging library را انتخاب کنید و بعد تصمیم بگیرید log entryها کجا نوشته شوند. ابتدا سراغ logging library برویم.

بیشتر زبان‌های برنامه‌نویسی یک یا چند logging library دارند که تولید log entryهای ساخت‌یافته را آسان می‌کنند. مثلاً سه logging library محبوب Java عبارت‌اند از Logback، ‏log4j و JUL یا `java.util.logging`. علاوه بر آن‌ها SLF4J را داریم که facade APIای برای frameworkهای مختلف logging است. در NodeJS هم Log4JS یک logging framework محبوب است. یکی از روش‌های معقول این است که در بخش‌های مختلف کد سرویس فراخوانی‌های یکی از این libraryها را قرار دهید. اما اگر نیازمندی‌های سخت‌گیرانه‌ای برای logging دارید که library نمی‌تواند enforce کند، شاید لازم باشد logging API خودتان را تعریف کنید که یک logging library را wrap می‌کند.

همچنین باید تصمیم بگیرید log را کجا بنویسید. در روش سنتی، logging framework را طوری تنظیم می‌کردید که در مسیر مشخصی از filesystem یک log file بنویسد. اما با تکنولوژی‌های استقرار مدرن‌تر مثل containerها و serverless،

<!-- source-pdf-page: 400 -->

که در فصل ۱۲ توضیح داده می‌شوند، این روش اغلب بهترین گزینه نیست. در بعضی محیط‌ها مثل AWS Lambda حتی filesystem «دائمی» برای نوشتن log وجود ندارد! در عوض سرویس باید log را در `stdout` بنویسد و زیرساخت استقرار تصمیم بگیرد با خروجی سرویس چه کند.

#### زیرساخت log aggregation

زیرساخت logging مسئول جمع‌آوری و ذخیره‌ی logها و فراهم کردن امکان جست‌وجوی آن‌هاست. ELK stack یکی از زیرساخت‌های محبوب logging است. ELK از سه محصول اوپن‌سورس تشکیل شده است:

- **Elasticsearch:** دیتابیس NoSQL مبتنی بر جست‌وجوی متن که به‌عنوان logging server استفاده می‌شود.
- **Logstash:** یک log pipeline که logهای سرویس‌ها را جمع می‌کند و در Elasticsearch می‌نویسد.
- **Kibana:** ابزار visualization برای Elasticsearch.

Fluentd و Apache Flume نمونه‌های دیگری از log pipelineهای اوپن‌سورس هستند. logging serverها هم شامل سرویس‌های cloud مثل AWS CloudWatch Logs و انواع محصولات تجاری می‌شوند. log aggregation ابزار debug مفیدی در معماری میکروسرویس است.

حالا distributed tracing را بررسی کنیم؛ راه دیگری برای درک رفتار اپلیکیشن مبتنی بر میکروسرویس.

### ۱۱.۳.۳ استفاده از الگوی Distributed tracing

تصور کنید توسعه‌دهنده‌ی FTGO هستید و بررسی می‌کنید چرا query مربوط به `getOrderDetails()` کند شده است. مطمئن شده‌اید مشکل از شبکه‌ی خارجی نیست. افزایش latency باید از API gateway یا یکی از سرویس‌هایی باشد که فراخوانی کرده است. یک گزینه بررسی میانگین زمان پاسخ هر سرویس است. مشکل این گزینه آن است که میانگین چند درخواست را نشان می‌دهد، نه breakdown زمانی یک درخواست مشخص را. سناریوهای پیچیده‌تر هم ممکن است شامل تعداد زیادی فراخوانی تو‌در‌توی سرویس‌ها باشند. حتی شاید با همه‌ی سرویس‌ها آشنا نباشید. در نتیجه عیب‌یابی و تشخیص این نوع مشکل‌های کارایی در معماری میکروسرویس دشوار می‌شود.

> **Pattern: Distributed tracing**
>
> به هر درخواست خارجی یک شناسه‌ی یکتا بدهید و جریان آن را از یک سرویس به سرویس دیگر در server متمرکزی ثبت کنید که امکان visualization و تحلیل را فراهم می‌کند. [شرح الگو](http://microservices.io/patterns/observability/distributed-tracing.html)

distributed tracing راه خوبی برای فهمیدن کارهایی است که اپلیکیشن انجام می‌دهد. distributed tracing شبیه performance profiler در یک اپلیکیشن مونولیتی است. اطلاعاتی مثل زمان شروع و پایان را درباره‌ی درخت فراخوانی‌های سرویس ثبت می‌کند که هنگام رسیدگی به یک درخواست انجام می‌شوند. بعد می‌توانید ببینید سرویس‌ها

<!-- source-pdf-page: 401 -->

هنگام رسیدگی به درخواست‌های خارجی چطور با هم تعامل دارند و زمان دقیقاً در کجا صرف می‌شود.

شکل ۱۱.۱۲ نمونه‌ای از نمایش اتفاق‌های هنگام رسیدگی API gateway به یک درخواست در distributed tracing server را نشان می‌دهد. هم درخواست ورودی به API gateway دیده می‌شود و هم درخواستی که gateway به Order Service می‌فرستد. distributed tracing server برای هر درخواست، operation انجام‌شده و زمان‌بندی درخواست را نمایش می‌دهد.

![شکل ۱۱.۱۲](images/chapter-11/figure-11-12.png)

**شکل ۱۱.۱۲ — server مربوط به Zipkin نشان می‌دهد اپلیکیشن FTGO درخواستی را که API gateway به Order Service route کرده چطور رسیدگی می‌کند. هر درخواست با یک trace نمایش داده می‌شود. trace مجموعه‌ای از spanهاست. هر span که می‌تواند child span داشته باشد، فراخوانی یک سرویس را نمایش می‌دهد. بسته به میزان جزئیات جمع‌آوری‌شده، span می‌تواند فراخوانی یک operation داخل سرویس را هم نمایش دهد.**

شکل ۱۱.۱۲ چیزی را نشان می‌دهد که در اصطلاح distributed tracing به آن trace می‌گویند. trace نماینده‌ی یک درخواست خارجی است و از یک یا چند span تشکیل می‌شود. span نماینده‌ی یک operation است و attributeهای کلیدی آن عبارت‌اند از نام operation، timestamp شروع و زمان پایان. هر span می‌تواند یک یا چند child span داشته باشد که operationهای تو‌در‌تو را نمایش می‌دهند. مثلاً همان‌طور که در شکل ۱۱.۱۲ می‌بینید، span سطح بالا می‌تواند فراخوانی API gateway باشد و child spanهایش فراخوانی سرویس‌ها از طرف API gateway را نمایش دهند.

یکی از اثرهای جانبی ارزشمند distributed tracing این است که به هر درخواست خارجی یک شناسه‌ی یکتا می‌دهد. سرویس می‌تواند request ID را در log entryهایش قرار دهد. وقتی این قابلیت با log aggregation ترکیب شود، request ID کمک می‌کند همه‌ی log entryهای مربوط به یک درخواست خارجی مشخص را به‌سادگی پیدا کنید. مثلاً این یک log entry نمونه از Order Service است:

```text
2018-03-04 17:38:12.032 DEBUG [ftgo-order-
     service,8d8fdc37be104cc6,8d8fdc37be104cc6,false]
  7 --- [nio-8080-exec-6] org.hibernate.SQL                        :
  select order0_.id as id1_3_0_, order0_.consumer_id as consumer2_3_0_, order
     0_.city as city3_3_0_,
  order0_.delivery_state as delivery4_3_0_, order0_.street1 as street5_3_0_,
  order0_.street2 as street6_3_0_, order0_.zip as zip7_3_0_,
order0_.delivery_time as delivery8_3_0_, order0_.a
```

<!-- source-pdf-page: 402 -->

بخش `[ftgo-order-service,8d8fdc37be104cc6,8d8fdc37be104cc6,false]` در log entry ــ همان SLF4J Mapped Diagnostic Context ــ حاوی اطلاعات زیرساخت distributed tracing است و از چهار مقدار تشکیل می‌شود:

- `ftgo-order-service`: نام اپلیکیشن
- `8d8fdc37be104cc6`: مقدار `traceId`
- `8d8fdc37be104cc6`: مقدار `spanId`
- `false`: نشان می‌دهد این span به distributed tracing server صادر نشده است

اگر در logها دنبال `8d8fdc37be104cc6` بگردید، تمام log entryهای آن درخواست را پیدا می‌کنید.

شکل ۱۱.۱۳ نحوه‌ی کار distributed tracing را نشان می‌دهد. distributed tracing دو بخش دارد: instrumentation library که هر سرویس از آن استفاده می‌کند و distributed tracing server. instrumentation library، traceها و spanها را مدیریت می‌کند. همین library اطلاعات tracing مثل trace ID جاری و parent span ID را هم به درخواست‌های خروجی اضافه می‌کند.

![شکل ۱۱.۱۳](images/chapter-11/figure-11-13.png)

**شکل ۱۱.۱۳ — هر سرویس، از جمله API gateway، از instrumentation library استفاده می‌کند. این library به هر درخواست خارجی یک شناسه می‌دهد، state مربوط به tracing را میان سرویس‌ها منتقل می‌کند و spanها را به distributed tracing server گزارش می‌دهد.**

<!-- source-pdf-page: 403 -->

مثلاً استاندارد B3 یکی از استانداردهای رایج برای انتقال اطلاعات trace است و از headerهایی مثل `X-B3-TraceId` و `X-B3-ParentSpanId` استفاده می‌کند. instrumentation library، traceها را هم به distributed tracing server گزارش می‌دهد. distributed tracing server آن‌ها را ذخیره می‌کند و UIای برای visualize کردنشان دارد.

بیایید instrumentation library و distributed tracing server را بررسی کنیم و با library شروع کنیم.

#### استفاده از instrumentation library

instrumentation library درخت spanها را می‌سازد و به distributed tracing server می‌فرستد. کد سرویس می‌تواند مستقیم library را فراخوانی کند، اما در آن صورت منطق instrumentation با منطق کسب‌وکار و منطق‌های دیگر درهم می‌آمیزد. روش تمیزتر، استفاده از interceptorها یا aspect-oriented programming یا AOP است.

Spring Cloud Sleuth نمونه‌ی عالی یک framework مبتنی بر AOP است. این framework با سازوکار AOP در Spring Framework، ‏distributed tracing را خودکار در سرویس ادغام می‌کند. در نتیجه فقط باید Spring Cloud Sleuth را به dependencyهای پروژه اضافه کنید. سرویس جز در مواردی که Spring Cloud Sleuth پوشش نمی‌دهد، نیازی به فراخوانی API مربوط به distributed tracing ندارد.

#### درباره‌ی distributed tracing server

instrumentation library، spanها را به distributed tracing server می‌فرستد. server آن‌ها را به هم متصل می‌کند تا traceهای کامل شکل بگیرند و بعد در دیتابیس ذخیره‌شان می‌کند. Open Zipkin یکی از distributed tracing serverهای محبوب است که ابتدا Twitter آن را توسعه داد. سرویس‌ها می‌توانند spanها را با HTTP یا message broker به Zipkin تحویل دهند. Zipkin، traceها را در storage backendای نگه می‌دارد که می‌تواند دیتابیس SQL یا NoSQL باشد. UI آن هم traceها را مثل شکل ۱۱.۱۲ نمایش می‌دهد. AWS X-Ray نمونه‌ی دیگری از distributed tracing server است.

### ۱۱.۳.۴ به‌کارگیری الگوی Application metrics

monitoring و alerting از بخش‌های کلیدی محیط Production هستند. همان‌طور که شکل ۱۱.۱۴ نشان می‌دهد، monitoring system از تمام بخش‌های technology stack metric جمع می‌کند؛ metricهایی که اطلاعات حیاتی درباره‌ی سلامت اپلیکیشن فراهم می‌کنند. دامنه‌ی آن‌ها از metricهای سطح زیرساخت مثل میزان استفاده از CPU، حافظه و دیسک تا metricهای سطح اپلیکیشن مثل latency درخواست سرویس و تعداد درخواست‌های اجراشده را در بر می‌گیرد. مثلاً Order Service درباره‌ی تعداد سفارش‌های ثبت‌شده، تأییدشده و ردشده metric جمع می‌کند. metrics service این metricها را جمع‌آوری می‌کند و قابلیت visualization و alerting را فراهم می‌سازد.

> **Pattern: Application metrics**
>
> سرویس‌ها metricها را به server متمرکزی گزارش می‌کنند که aggregation، ‏visualization و alerting را فراهم می‌کند.

<!-- source-pdf-page: 404 -->

![شکل ۱۱.۱۴](images/chapter-11/figure-11-14.png)

**شکل ۱۱.۱۴ — metricهای همه‌ی لایه‌های stack جمع‌آوری و در metrics service ذخیره می‌شوند و این سرویس قابلیت visualization و alerting را فراهم می‌کند.**

metricها به‌صورت دوره‌ای sample می‌شوند. هر metric sample سه property دارد:

- **Name:** نام metric، مثل `jvm_memory_max_bytes` یا `placed_orders`
- **Value:** یک مقدار عددی
- **Timestamp:** زمان sample

علاوه بر این‌ها، بعضی monitoring systemها از مفهوم dimension پشتیبانی می‌کنند که یک جفت دلخواه name-value است. مثلاً `jvm_memory_max_bytes` با dimensionهایی مثل `area="heap",id="PS Eden Space"` و `area="heap",id="PS Old Gen"` گزارش می‌شود. dimensionها اغلب اطلاعات دیگری مثل نام machine، نام سرویس یا شناسه‌ی instance سرویس را فراهم می‌کنند. monitoring system معمولاً metric sampleها را روی یک یا چند dimension aggregate می‌کند؛ مثلاً جمع یا میانگین می‌گیرد.

بسیاری از جنبه‌های monitoring مسئولیت operations هستند، اما توسعه‌دهنده‌ی سرویس در قبال دو جنبه از metricها مسئول است. اول باید سرویس را instrument کند تا درباره‌ی رفتارش metric جمع کند. دوم باید metricهای سرویس را همراه با metricهای JVM و application framework در اختیار metrics server بگذارد.

اول ببینیم سرویس چطور metric جمع می‌کند.

#### جمع‌آوری metricهای سطح سرویس

میزان کاری که برای جمع‌آوری metricها لازم است، به frameworkهای اپلیکیشن و metricهای موردنظر بستگی دارد. مثلاً یک سرویس مبتنی بر Spring Boot می‌تواند فقط با اضافه کردن Micrometer Metrics به dependencyها و چند خط پیکربندی، metricهای پایه مثل metricهای JVM را جمع‌آوری و ارائه کند.

<!-- source-pdf-page: 405 -->

autoconfiguration در Spring Boot، پیکربندی metrics library و ارائه‌ی metricها را انجام می‌دهد. سرویس فقط وقتی به استفاده‌ی مستقیم از Micrometer Metrics API نیاز دارد که metricهای مخصوص اپلیکیشن را جمع کند.

کد زیر نشان می‌دهد `OrderService` چطور تعداد سفارش‌های ثبت‌شده، تأییدشده و ردشده را جمع‌آوری می‌کند. از `MeterRegistry`، یعنی interface ارائه‌شده‌ی Micrometer Metrics، برای جمع‌آوری metricهای سفارشی استفاده می‌کند. هر متد counter دارای نام مناسب را افزایش می‌دهد.

**کد ۱۱.۱ — `OrderService` تعداد سفارش‌های ثبت‌شده، تأییدشده و ردشده را دنبال می‌کند.**

```java
public class OrderService {

  @Autowired
  private MeterRegistry meterRegistry;

  public Order createOrder(...) {
    ...
    meterRegistry.counter("placed_orders").increment();
    return order;
  }

  public void approveOrder(long orderId) {
    ...
    meterRegistry.counter("approved_orders").increment();
  }

  public void rejectOrder(long orderId) {
    ...
    meterRegistry.counter("rejected_orders").increment();
  }
}
```

در این کد `MeterRegistry` همان API مربوط به Micrometer Metrics برای مدیریت meterهای مخصوص اپلیکیشن است. وقتی سفارشی با موفقیت ثبت می‌شود، counter مربوط به `placedOrders` افزایش می‌یابد؛ هنگام تأیید سفارش، counter مربوط به `approvedOrders` و هنگام رد سفارش، counter مربوط به `rejectedOrders` افزایش پیدا می‌کند.

#### تحویل metricها به Metrics Service

سرویس metricها را به یکی از دو روش push یا pull به Metrics Service تحویل می‌دهد. در push model، instance سرویس با فراخوانی یک API، metricها را به Metrics Service می‌فرستد. مثلاً metricهای AWS CloudWatch از push model استفاده می‌کنند.

در pull model، ‏Metrics Service یا agent محلی آن API سرویس را فراخوانی می‌کند تا metricها را از instance سرویس بگیرد. Prometheus، سیستم اوپن‌سورس محبوب monitoring و alerting، از pull model استفاده می‌کند.

Order Service در FTGO برای ادغام با Prometheus از کتابخانه‌ی `micrometer-registry-prometheus` استفاده می‌کند. چون این library در classpath وجود دارد، Spring Boot endpoint مربوط به `GET /actuator/prometheus` را ارائه می‌کند که metricها را در قالب موردانتظار Prometheus برمی‌گرداند. metricهای سفارشی `OrderService` به‌شکل زیر گزارش می‌شوند:

```console
$ curl -v http://localhost:8080/actuator/prometheus | grep _orders
# HELP placed_orders_total
# TYPE placed_orders_total counter
```

<!-- source-pdf-page: 406 -->

```text
placed_orders_total{service="ftgo-order-service",} 1.0
# HELP approved_orders_total
# TYPE approved_orders_total counter
approved_orders_total{service="ftgo-order-service",} 1.0
```

مثلاً counter مربوط به `placed_orders` به‌صورت metricای از نوع `counter` گزارش می‌شود.

Prometheus server این endpoint را دوره‌ای poll می‌کند تا metricها را بگیرد. وقتی metricها وارد Prometheus شدند، می‌توانید با Grafana، ابزار visualization دیتا، آن‌ها را ببینید. همچنین می‌توانید برای metricها هشدار تعریف کنید؛ مثلاً وقتی نرخ تغییر `placed_orders_total` از threshold مشخصی کمتر شد.

Application metrics اطلاعات ارزشمندی از رفتار اپلیکیشن ارائه می‌کنند. هشدارهای فعال‌شده با metricها کمک می‌کنند سریع به مشکلات Production واکنش نشان دهید؛ شاید حتی پیش از آنکه کاربران تحت تأثیر قرار بگیرند. حالا ببینیم چطور منبع دیگری از هشدارها، یعنی exceptionها، را مشاهده کنیم و به آن‌ها واکنش نشان دهیم.

### ۱۱.۳.۵ استفاده از الگوی Exception tracking

سرویس به‌ندرت باید exception را log کند و هر وقت این اتفاق افتاد، پیدا کردن root cause مهم است. exception ممکن است نشانه‌ی یک failure یا باگ برنامه‌نویسی باشد. روش سنتی مشاهده‌ی exceptionها، بررسی logهاست. حتی می‌توانید logging server را طوری تنظیم کنید که وقتی exception در log file ظاهر شد هشدار بدهد. اما این رویکرد چند مشکل دارد:

- log fileها حول log entryهای تک‌خطی ساخته شده‌اند، درحالی‌که exceptionها چندخطی‌اند.
- سازوکاری برای پیگیری رفع exceptionهای موجود در log fileها وجود ندارد. باید exception را دستی در issue tracker کپی کنید.
- احتمالاً exceptionهای تکراری وجود دارند، اما سازوکار خودکاری برای یکی در نظر گرفتنشان نیست.

> **Pattern: Exception tracking**
>
> سرویس‌ها exceptionها را به سرویس متمرکزی گزارش می‌کنند که exceptionهای تکراری را یکی می‌کند، هشدار می‌سازد و رفع exceptionها را مدیریت می‌کند. [شرح الگو](http://microservices.io/patterns/observability/audit-logging.html)

رویکرد بهتر استفاده از exception tracking service است. همان‌طور که شکل ۱۱.۱۵ نشان می‌دهد، سرویس را طوری پیکربندی می‌کنید که exceptionها را مثلاً با یک REST API به exception tracking service گزارش دهد. exception tracking service، exceptionهای تکراری را یکی می‌کند، هشدار می‌سازد و رفع exceptionها را مدیریت می‌کند.

دو روش برای ادغام exception tracking service با اپلیکیشن وجود دارد. سرویس می‌تواند API آن را مستقیم فراخوانی کند. روش بهتر استفاده از client libraryای است که exception tracking service فراهم می‌کند. مثلاً client library مربوط به Honeybadger چند سازوکار integration ساده دارد؛ از جمله Servlet Filterای که exceptionها را می‌گیرد و گزارش می‌کند.

<!-- source-pdf-page: 407 -->

![شکل ۱۱.۱۵](images/chapter-11/figure-11-15.png)

**شکل ۱۱.۱۵ — سرویس exceptionها را به exception tracking service گزارش می‌کند؛ سرویسی که exceptionهای تکراری را یکی می‌کند و به توسعه‌دهندگان هشدار می‌دهد. UI این سرویس برای مشاهده و مدیریت exceptionها استفاده می‌شود.**

> **سرویس‌های exception tracking**
>
> چندین exception tracking service وجود دارند. بعضی مثل [Honeybadger](https://www.honeybadger.io) کاملاً مبتنی بر cloud هستند. بعضی دیگر مثل [Sentry.io](https://sentry.io/welcome/) نسخه‌ی اوپن‌سورسی هم دارند که می‌توانید روی زیرساخت خودتان مستقر کنید. این سرویس‌ها exceptionها را از اپلیکیشن می‌گیرند و هشدار می‌سازند. همچنین consoleای برای مشاهده‌ی exceptionها و مدیریت رفعشان دارند. exception tracking service معمولاً برای زبان‌های گوناگون client library ارائه می‌کند.

الگوی Exception tracking راه مفیدی برای شناسایی سریع مشکلات Production و واکنش به آن‌هاست.

ردگیری رفتار کاربر هم مهم است. ببینیم چطور این کار را انجام دهیم.

### ۱۱.۳.۶ به‌کارگیری الگوی Audit logging

هدف audit logging ثبت کارهای هر کاربر است. audit log معمولاً برای کمک به پشتیبانی مشتری، تضمین compliance و شناسایی رفتار مشکوک استفاده می‌شود. هر audit log entry هویت کاربر، action انجام‌شده و business object یا objectهای مربوط را ثبت می‌کند. اپلیکیشن معمولاً audit log را در یک جدول دیتابیس نگه می‌دارد.

> **Pattern: Audit logging**
>
> کارهای کاربران را در دیتابیس ثبت کنید تا به پشتیبانی مشتری کمک شود، compliance تضمین و رفتار مشکوک شناسایی شود. [شرح الگو](http://microservices.io/patterns/observability/audit-logging.html)

<!-- source-pdf-page: 408 -->

چند روش متفاوت برای پیاده‌سازی audit logging وجود دارد:

- اضافه کردن کد audit logging به منطق کسب‌وکار
- استفاده از aspect-oriented programming یا AOP
- استفاده از event sourcing

هر گزینه را بررسی کنیم.

#### اضافه کردن کد audit logging به منطق کسب‌وکار

اولین و سرراست‌ترین گزینه این است که کد audit logging را در سراسر منطق کسب‌وکار سرویس پخش کنید. مثلاً هر متد سرویس می‌تواند یک audit log entry بسازد و آن را در دیتابیس ذخیره کند. ایراد این روش آن است که کد audit logging و منطق کسب‌وکار درهم می‌آمیزند و maintainability کاهش پیدا می‌کند. ایراد دیگر هم error-prone بودن آن است، چون به توسعه‌دهنده متکی است که کد audit logging را بنویسد.

#### استفاده از aspect-oriented programming

گزینه‌ی دوم استفاده از AOP است. می‌توانید با frameworkای مثل Spring AOP یک advice تعریف کنید که هر فراخوانی متد سرویس را خودکار intercept کند و audit log entry را persist کند. این روش بسیار قابل‌اعتمادتر است، چون تمام فراخوانی‌های متد سرویس را خودکار ثبت می‌کند. ایراد اصلی AOP این است که advice فقط به نام متد و آرگومان‌هایش دسترسی دارد؛ بنابراین تشخیص business objectای که action روی آن انجام شده و تولید audit log entry مبتنی بر کسب‌وکار ممکن است دشوار باشد.

#### استفاده از event sourcing

سومین و آخرین گزینه این است که منطق کسب‌وکار را با event sourcing پیاده کنید. همان‌طور که در فصل ۶ گفتیم، event sourcing برای operationهای ساخت و update به‌صورت خودکار audit log فراهم می‌کند. باید هویت کاربر را در هر event ثبت کنید. البته یک محدودیت event sourcing این است که queryها را ثبت نمی‌کند. اگر سرویس باید برای queryها هم log entry بسازد، باید یکی از گزینه‌های دیگر را هم به‌کار بگیرید.

## ۱۱.۴ توسعه‌ی سرویس‌ها با الگوی Microservice chassis

این فصل concernهای متعددی را توضیح داد که سرویس باید پیاده کند؛ از جمله metricها، گزارش exception به exception tracker، ‏logging و health check، ‏externalized configuration و امنیت. علاوه بر این، همان‌طور که در فصل ۳ گفتیم، سرویس ممکن است service discovery را هم مدیریت کند و circuit breakerها را پیاده کند. نمی‌خواهید هر بار که سرویس تازه‌ای می‌سازید همه‌ی این‌ها را از صفر راه‌اندازی کنید؛ وگرنه شاید چند روز یا حتی چند هفته طول بکشد تا اولین خط منطق کسب‌وکار را بنویسید.

<!-- source-pdf-page: 409 -->

> **Pattern: Microservice chassis**
>
> سرویس‌ها را روی یک framework یا مجموعه‌ای از frameworkها بسازید که cross-cutting concernهایی مثل exception tracking، ‏logging، ‏health check، ‏externalized configuration و distributed tracing را مدیریت می‌کنند. [شرح الگو](http://microservices.io/patterns/microservice-chassis.html)

راه بسیار سریع‌تر برای توسعه‌ی سرویس‌ها این است که آن‌ها را روی یک microservice chassis بسازید. همان‌طور که شکل ۱۱.۱۶ نشان می‌دهد، microservice chassis یک framework یا مجموعه‌ای از frameworkهاست که این concernها را مدیریت می‌کند. هنگام استفاده از microservice chassis برای رسیدگی به این concernها کد بسیار کمی می‌نویسید یا حتی اصلاً کدی نمی‌نویسید.

![شکل ۱۱.۱۶](images/chapter-11/figure-11-16.png)

**شکل ۱۱.۱۶ — microservice chassis یک framework است که concernهای متعددی مثل exception tracking، ‏logging، ‏health check، ‏externalized configuration و distributed tracing را مدیریت می‌کند.**

در این بخش ابتدا مفهوم microservice chassis را توضیح می‌دهم و چند framework عالی برای آن معرفی می‌کنم. سپس مفهوم service mesh را معرفی می‌کنم که هنگام نگارش کتاب، به‌عنوان جایگزینی جذاب برای frameworkها و libraryها در حال ظهور بود.

اول خود ایده‌ی microservice chassis را بررسی کنیم.

### ۱۱.۴.۱ استفاده از microservice chassis

microservice chassis یک framework یا مجموعه‌ای از frameworkهاست که concernهای متعددی را مدیریت می‌کند، از جمله:

- Externalized configuration
- Health check
- Application metrics
- Service discovery

<!-- source-pdf-page: 410 -->

- Circuit breaker
- Distributed tracing

microservice chassis مقدار کدی را که باید بنویسید به‌طور چشمگیری کاهش می‌دهد. شاید حتی اصلاً به نوشتن کد نیاز نداشته باشید و فقط آن را متناسب با نیازمندی‌هایتان پیکربندی کنید. به این ترتیب می‌توانید روی توسعه‌ی منطق کسب‌وکار سرویس تمرکز کنید.

اپلیکیشن FTGO از Spring Boot و Spring Cloud به‌عنوان microservice chassis استفاده می‌کند. Spring Boot قابلیت‌هایی مثل externalized configuration را فراهم می‌کند و Spring Cloud قابلیت‌هایی مثل circuit breaker را. Spring Cloud همچنین service discovery سمت client را پیاده می‌کند، هرچند FTGO برای service discovery به زیرساخت متکی است. Spring Boot و Spring Cloud تنها frameworkهای microservice chassis نیستند. مثلاً اگر سرویس‌ها را با GoLang می‌نویسید می‌توانید از [Go Kit](https://github.com/go-kit/kit) یا [Micro](https://github.com/micro/micro) استفاده کنید.

یکی از ایرادهای microservice chassis این است که برای هر ترکیب زبان و platform مورد استفاده در توسعه‌ی سرویس‌ها به یک chassis جداگانه نیاز دارید. خوشبختانه احتمالاً بسیاری از قابلیت‌هایی که microservice chassis پیاده می‌کند به زیرساخت منتقل خواهند شد. مثلاً همان‌طور که فصل ۳ گفت، بسیاری از محیط‌های استقرار service discovery را مدیریت می‌کنند. افزون بر این، بسیاری از قابلیت‌های شبکه‌ای microservice chassis را چیزی به نام service mesh بر عهده خواهد گرفت؛ یک لایه‌ی زیرساختی که بیرون سرویس‌ها اجرا می‌شود.

### ۱۱.۴.۲ از microservice chassis تا service mesh

microservice chassis راه خوبی برای پیاده‌سازی cross-cutting concernهایی مثل circuit breaker است. اما یکی از موانع استفاده از آن این است که برای هر زبان برنامه‌نویسی به یک chassis نیاز دارید. مثلاً Spring Boot و Spring Cloud برای توسعه‌دهنده‌ی Java/Spring مفیدند، اما برای نوشتن سرویس مبتنی بر NodeJS کمکی نمی‌کنند.

> **Pattern: Service mesh**
>
> تمام ترافیک شبکه‌ی ورودی و خروجی سرویس‌ها را از لایه‌ای شبکه‌ای route کنید که concernهای مختلفی مثل circuit breaker، ‏distributed tracing، ‏service discovery، ‏load balancing و route کردن ترافیک بر اساس rule را پیاده می‌کند. [شرح الگو](http://microservices.io/patterns/deployment/service-mesh.html)

گزینه‌ی نوظهوری که این مشکل را برطرف می‌کند، پیاده‌سازی بخشی از این قابلیت‌ها بیرون سرویس در چیزی به نام service mesh است. service mesh زیرساختی شبکه‌ای است که ارتباط میان سرویس و سرویس‌ها یا اپلیکیشن‌های خارجی دیگر را واسطه‌گری می‌کند. همان‌طور که شکل ۱۱.۱۷ نشان می‌دهد، تمام ترافیک شبکه‌ی ورودی و خروجی سرویس از service mesh عبور می‌کند. service mesh concernهای گوناگونی مثل circuit breaker، ‏distributed tracing، ‏service discovery، ‏load balancing و route کردن ترافیک بر اساس rule را پیاده می‌کند. service mesh می‌تواند با استفاده از

<!-- source-pdf-page: 411 -->

![شکل ۱۱.۱۷](images/chapter-11/figure-11-17.png)

**شکل ۱۱.۱۷ — تمام ترافیک شبکه‌ی ورودی و خروجی سرویس از service mesh عبور می‌کند. service mesh قابلیت‌های مختلفی مثل circuit breaker، ‏distributed tracing، ‏service discovery و load balancing را پیاده می‌کند. در نتیجه قابلیت‌های کمتری در microservice chassis پیاده می‌شوند. service mesh با IPC مبتنی بر TLS میان سرویس‌ها، ارتباط بین‌پردازشی را هم امن می‌کند.**

IPC مبتنی بر TLS میان سرویس‌ها، ارتباط بین‌پردازشی را هم امن کند. در نتیجه دیگر لازم نیست این concernهای مشخص را داخل سرویس‌ها پیاده کنید.

هنگام استفاده از service mesh، ‏microservice chassis بسیار ساده‌تر می‌شود. فقط باید concernهایی را پیاده کند که ارتباط نزدیکی با کد اپلیکیشن دارند؛ مثل externalized configuration و health check. microservice chassis باید با انتقال اطلاعات distributed tracing، مثل headerهای استاندارد B3 که در بخش ۱۱.۳.۳ گفتیم، از distributed tracing پشتیبانی کند.

> **وضعیت پیاده‌سازی‌های service mesh هنگام نگارش کتاب**
>
> چند پیاده‌سازی service mesh وجود داشتند:
>
> - [Istio](https://istio.io)
> - [Linkerd](https://linkerd.io)
> - [Conduit](https://conduit.io)
>
> هنگام نگارش کتاب، Linkerd از همه matureتر بود و Istio و Conduit همچنان فعالانه توسعه پیدا می‌کردند. برای اطلاعات بیشتر درباره‌ی این تکنولوژی هیجان‌انگیز، مستندات هر محصول را ببینید.

مفهوم service mesh ایده‌ای بسیار نویدبخش است. توسعه‌دهنده را از سروکله زدن با انواع cross-cutting concernها آزاد می‌کند. همچنین توانایی service mesh برای route کردن ترافیک

<!-- source-pdf-page: 412 -->

به شما اجازه می‌دهد deployment را از release جدا کنید. می‌توانید نسخه‌ی تازه‌ی سرویس را در Production مستقر کنید، اما فقط برای گروه مشخصی از کاربران مثل کاربران داخلی تست release کنید. فصل ۱۲ هنگام توضیح استقرار سرویس‌ها با Kubernetes این مفهوم را بیشتر بررسی می‌کند.

## خلاصه

- ضروری است که سرویس نیازمندی‌های functional خود را پیاده کند، اما باید امن، configurable و observable هم باشد.
- بسیاری از جنبه‌های امنیت در معماری میکروسرویس با معماری مونولیتی فرقی ندارند. اما بعضی جنبه‌های امنیت اپلیکیشن ناگزیر متفاوت‌اند؛ از جمله نحوه‌ی انتقال هویت کاربر میان API gateway و سرویس‌ها و اینکه چه بخشی مسئول authentication و authorization است. یک رویکرد رایج این است که API gateway، ‏clientها را authentication کند. API gateway در هر درخواست به سرویس یک transparent token مثل JWT قرار می‌دهد. token شامل هویت و roleهای principal است و سرویس‌ها از اطلاعات آن برای authorize کردن دسترسی به resourceها استفاده می‌کنند. OAuth 2.0 پایه‌ی خوبی برای امنیت در معماری میکروسرویس است.
- سرویس معمولاً از یک یا چند سرویس خارجی مثل message brokerها و دیتابیس‌ها استفاده می‌کند. محل شبکه‌ای و credentialهای هر سرویس خارجی اغلب به محیط اجرای سرویس بستگی دارد. باید الگوی Externalized configuration را به‌کار بگیرید و سازوکاری پیاده کنید که propertyهای پیکربندی را هنگام اجرا در اختیار سرویس بگذارد. یک روش رایج این است که زیرساخت استقرار هنگام ساخت instance سرویس، propertyها را با environment variableهای سیستم‌عامل یا properties file در اختیارش قرار دهد. گزینه‌ی دیگر این است که instance سرویس پیکربندی‌اش را از configuration properties server بگیرد.
- تیم operations و توسعه‌دهندگان در پیاده‌سازی الگوهای observability مسئولیت مشترک دارند. operations مسئول زیرساخت observability است؛ مثل serverهایی که log aggregation، ‏metricها، ‏exception tracking و distributed tracing را مدیریت می‌کنند. توسعه‌دهندگان باید مطمئن شوند سرویس‌هایشان observable هستند. سرویس‌ها باید Health check API endpoint داشته باشند، log entry تولید کنند، metric جمع کنند و در اختیار دیگران بگذارند، exceptionها را به exception tracking service گزارش دهند و distributed tracing را پیاده کنند.
- برای ساده‌تر و سریع‌تر کردن توسعه باید سرویس‌ها را روی microservice chassis بسازید. microservice chassis یک framework یا مجموعه‌ای از frameworkهاست که cross-cutting concernهای گوناگون، از جمله concernهای این فصل، را مدیریت می‌کند. با گذشت زمان احتمالاً بسیاری از قابلیت‌های شبکه‌ای microservice chassis به service mesh منتقل می‌شوند؛ لایه‌ای از نرم‌افزار زیرساختی که تمام ترافیک شبکه‌ی سرویس از آن عبور می‌کند.
