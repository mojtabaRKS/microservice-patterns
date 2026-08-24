# فصل چهار: مدیریت تراکنش‌ها با Saga

<!-- source-pdf-page: 140 -->

## در این فصل می‌خوانید

- چرا distributed transactionها انتخاب مناسبی برای اپلیکیشن‌های مدرن نیستند
- چطور با الگوی Saga سازگاری دیتا را در معماری میکروسرویس حفظ کنیم
- چطور Sagaها را با choreography و orchestration هماهنگ کنیم
- چطور با countermeasureها با نبود isolation کنار بیاییم

وقتی مری بررسی معماری میکروسرویس را شروع کرد، یکی از بزرگ‌ترین نگرانی‌هایش این بود که تراکنش‌هایی را که چند سرویس را در بر می‌گیرند چطور پیاده کند. تراکنش‌ها جزء ضروری هر اپلیکیشن سازمانی‌اند. بدون آن‌ها حفظ سازگاری دیتا ممکن نیست.

تراکنش‌های ACID ــ سرواژه‌ی Atomicity، Consistency، Isolation و Durability ــ با ایجاد این تصور که هر تراکنش به‌تنهایی به دیتا دسترسی دارد، کار توسعه‌دهنده را خیلی ساده‌تر می‌کنند. در معماری میکروسرویس هنوز هم می‌شود برای تراکنش‌های داخل یک سرویس از تراکنش‌های ACID استفاده کرد. چالش اصلی پیاده‌سازی تراکنش برای operationهایی است که دیتای متعلق به چند سرویس را به‌روز می‌کنند.

<!-- source-pdf-page: 141 -->

مثلاً همان‌طور که در فصل ۲ گفتیم، operation مربوط به `createOrder()` چندین سرویس از جمله Order Service، Kitchen Service و Accounting Service را در بر می‌گیرد. چنین operationهایی به سازوکاری برای مدیریت تراکنش نیاز دارند که میان سرویس‌ها کار کند.

مری متوجه شد رویکرد سنتی مدیریت distributed transaction، همان‌طور که فصل ۲ هم اشاره کرد، برای اپلیکیشن‌های مدرن انتخاب خوبی نیست. operationی که چند سرویس را در بر می‌گیرد، به‌جای یک تراکنش ACID باید برای حفظ سازگاری دیتا از چیزی به نام Saga استفاده کند: دنباله‌ای پیام‌محور از local transactionها. یکی از چالش‌های Saga این است که ACD، یعنی دارای Atomicity، Consistency و Durability است، اما ویژگی Isolation تراکنش‌های سنتی ACID را ندارد. در نتیجه اپلیکیشن باید از countermeasureها استفاده کند؛ تکنیک‌های طراحی‌ای که anomalyهای هم‌زمانی ناشی از نبود isolation را رفع می‌کنند یا اثرشان را کاهش می‌دهند.

از خیلی جهات، بزرگ‌ترین مانعی که مری و توسعه‌دهندگان FTGO هنگام پذیرش میکروسرویس با آن روبه‌رو می‌شوند، مهاجرت از یک دیتابیس با تراکنش‌های ACID به معماری چنددیتابیسی با Sagaهای ACD است. آن‌ها به سادگی مدل تراکنش ACID عادت کرده‌اند. اما در واقعیت حتی اپلیکیشن‌های مونولیتی مثل FTGO هم معمولاً از تراکنش‌های ACID کتابی استفاده نمی‌کنند. برای نمونه، خیلی از اپلیکیشن‌ها برای بهبود کارایی از سطح پایین‌تری از transaction isolation استفاده می‌کنند. بسیاری از فرایندهای مهم کسب‌وکار، مثل انتقال پول میان حساب‌های دو بانک متفاوت، هم eventually consistent هستند. حتی استارباکس هم از two-phase commit استفاده نمی‌کند.

این فصل را با بررسی چالش‌های مدیریت تراکنش در معماری میکروسرویس شروع می‌کنم و توضیح می‌دهم چرا رویکرد سنتی مدیریت distributed transaction دیگر گزینه‌ی مناسبی نیست. بعد می‌بینیم چطور با Saga سازگاری دیتا را حفظ کنیم. سپس دو روش متفاوت هماهنگی Sagaها را بررسی می‌کنم: choreography که در آن participantها بدون یک نقطه‌ی کنترل مرکزی event ردوبدل می‌کنند، و orchestration که در آن controller مرکزی به participantهای Saga می‌گوید چه operationی انجام دهند. توضیح می‌دهم چطور با countermeasureها anomalyهای هم‌زمانی ناشی از نبود isolation میان Sagaها را برطرف کنیم یا اثرشان را کاهش دهیم. در پایان هم پیاده‌سازی یک Sagaی نمونه را شرح می‌دهم.

بیایید اول چالش مدیریت تراکنش‌ها در معماری میکروسرویس را بررسی کنیم.

## ۴.۱ مدیریت تراکنش در معماری میکروسرویس

تقریباً هر درخواستی که یک اپلیکیشن سازمانی رسیدگی می‌کند، داخل یک database transaction اجرا می‌شود. توسعه‌دهندگان اپلیکیشن‌های سازمانی از frameworkها و libraryهایی استفاده می‌کنند که مدیریت تراکنش را ساده‌تر می‌کنند. بعضی از آن‌ها API برنامه‌نویسی‌شده‌ای برای begin، commit و rollback صریح تراکنش فراهم می‌کنند. بقیه، مثل Spring Framework، سازوکاری declarative دارند. Spring annotationای به نام `@Transactional` فراهم می‌کند که باعث می‌شود فراخوانی متدها

<!-- source-pdf-page: 142 -->

به‌طور خودکار داخل یک تراکنش اجرا شود. بنابراین نوشتن منطق کسب‌وکار transactional سرراست است.

یا دقیق‌تر بگوییم، مدیریت تراکنش در اپلیکیشن مونولیتی که به یک دیتابیس دسترسی دارد سرراست است. در اپلیکیشن مونولیت پیچیده‌ای که چند دیتابیس و message broker دارد، این کار دشوارتر می‌شود. در معماری میکروسرویس هم تراکنش چند سرویس را در بر می‌گیرد که هرکدام دیتابیس خودشان را دارند. در این وضعیت اپلیکیشن برای مدیریت تراکنش‌ها به سازوکاری پیچیده‌تر نیاز دارد. همان‌طور که خواهید دید، رویکرد سنتی distributed transaction برای اپلیکیشن‌های مدرن عملی نیست و اپلیکیشن مبتنی بر میکروسرویس باید از Saga استفاده کند.

پیش از توضیح Saga، اول ببینیم چرا مدیریت تراکنش در معماری میکروسرویس دشوار است.

### ۴.۱.۱ نیاز به distributed transaction در معماری میکروسرویس

فرض کنید توسعه‌دهنده‌ی FTGO هستید و مسئولیت پیاده‌سازی system operation مربوط به `createOrder()` را دارید. همان‌طور که در فصل ۲ گفتیم، این operation باید بررسی کند که مشتری اجازه‌ی ثبت سفارش دارد، جزئیات سفارش را اعتبارسنجی کند، کارت اعتباری مشتری را authorize کند و یک `Order` در دیتابیس بسازد. پیاده‌سازی این operation در اپلیکیشن مونولیت FTGO نسبتاً سرراست است. همه‌ی دیتای لازم برای اعتبارسنجی سفارش به‌راحتی در دسترس است و می‌توانید برای تضمین سازگاری دیتا از تراکنش ACID استفاده کنید؛ مثلاً annotation مربوط به `@Transactional` در Spring را روی متد `createOrder()` سرویس بگذارید.

اما پیاده‌سازی همان operation در معماری میکروسرویس خیلی پیچیده‌تر است. همان‌طور که شکل ۴.۱ نشان می‌دهد، دیتای لازم بین چند سرویس پخش شده است. operation مربوط به `createOrder()` به دیتای چندین سرویس دسترسی پیدا می‌کند: دیتا را از Consumer Service می‌خواند و دیتای Order Service، Kitchen Service و Accounting Service را به‌روز می‌کند.

چون هر سرویس دیتابیس خودش را دارد، به سازوکاری نیاز دارید که سازگاری دیتا را میان این دیتابیس‌ها حفظ کند.

### ۴.۱.۲ دردسر distributed transactionها

رویکرد سنتی حفظ سازگاری دیتا میان چند سرویس، دیتابیس یا message broker، استفاده از distributed transaction است. استاندارد عملی مدیریت distributed transaction، مدل X/Open Distributed Transaction Processing یا DTP است. XA برای اطمینان از اینکه همه‌ی participantهای یک تراکنش یا commit می‌کنند یا rollback، از two-phase commit یا 2PC استفاده می‌کند. technology stack سازگار با XA از دیتابیس‌ها و message brokerهای سازگار با XA، driverهای دیتابیس، APIهای messaging و یک سازوکار ارتباط بین‌پردازشی برای انتشار شناسه‌ی global transaction مربوط به XA تشکیل می‌شود. بیشتر دیتابیس‌های SQL و بعضی message brokerها با XA سازگارند. مثلاً اپلیکیشن‌های Java EE می‌توانند برای اجرای distributed transaction از JTA استفاده کنند.

<!-- source-pdf-page: 143 -->

![شکل ۴.۱](images/chapter-4/figure-4-1.png)

**شکل ۴.۱ — operation مربوط به `createOrder()` دیتای چند سرویس را به‌روز می‌کند:** باید از سازوکاری برای حفظ سازگاری دیتا میان این سرویس‌ها استفاده کند.

با وجود ظاهر ساده‌ی این راه‌حل، distributed transactionها چندین مشکل دارند. یکی اینکه خیلی از تکنولوژی‌های مدرن، از جمله دیتابیس‌های NoSQL مثل MongoDB و Cassandra، از آن‌ها پشتیبانی نمی‌کنند. message brokerهای مدرنی مثل RabbitMQ و Apache Kafka هم distributed transaction را پشتیبانی نمی‌کنند. بنابراین اگر بر استفاده از distributed transaction پافشاری کنید، خیلی از تکنولوژی‌های مدرن را از دست می‌دهید.

مشکل دیگر این است که distributed transaction شکلی از IPC هم‌زمان است و availability را کاهش می‌دهد. برای commit شدن distributed transaction باید همه‌ی سرویس‌های participant در دسترس باشند. همان‌طور که در فصل ۳ گفتیم، availability حاصل‌ضرب availability همه‌ی participantهای تراکنش است. اگر distributed transaction شامل دو سرویس با availability برابر ۹۹٫۵٪ باشد، availability کلی ۹۹٪ می‌شود که به‌مراتب کمتر است. هر سرویس اضافه‌ای که وارد distributed transaction شود availability را باز هم پایین‌تر می‌آورد. قضیه‌ی CAP اریک برور هم می‌گوید یک سیستم فقط می‌تواند دو ویژگی از این سه مورد را داشته باشد:

<!-- source-pdf-page: 144 -->

consistency، availability و partition tolerance. امروزه معمارها سیستمی را ترجیح می‌دهند که available باشد، نه سیستمی که consistent است.

در نگاه اول distributed transaction جذاب است. از دید توسعه‌دهنده، همان programming model مربوط به local transaction را دارد. اما با توجه به مشکلاتی که گفتیم، تکنولوژی عملی‌ای برای اپلیکیشن‌های مدرن نیست. فصل ۳ توضیح داد چطور بدون distributed transaction، در قالب یک database transaction پیام بفرستیم. برای حل مسئله‌ی پیچیده‌تر حفظ سازگاری دیتا در معماری میکروسرویس، اپلیکیشن باید از سازوکار دیگری بر پایه‌ی سرویس‌های loosely coupled و asynchronous استفاده کند. اینجا Saga وارد صحنه می‌شود.

### ۴.۱.۳ استفاده از الگوی Saga برای حفظ سازگاری دیتا

Saga سازوکاری برای حفظ سازگاری دیتا در معماری میکروسرویس است که به distributed transaction نیاز ندارد. برای هر system command که باید دیتای چند سرویس را به‌روز کند، یک Saga تعریف می‌کنید. Saga دنباله‌ای از local transactionهاست و هر local transaction با frameworkها و libraryهای آشنای ACID که پیش‌تر گفتیم، دیتای یک سرویس را به‌روز می‌کند.

> **Pattern: Saga**
>
> سازگاری دیتا میان سرویس‌ها را با دنباله‌ای از local transactionها حفظ کنید که از طریق asynchronous messaging هماهنگ می‌شوند. [شرح الگو](http://microservices.io/patterns/data/saga.html)

system operation اولین گام Saga را آغاز می‌کند. تمام شدن یک local transaction باعث اجرای local transaction بعدی می‌شود. در بخش ۴.۲ می‌بینید هماهنگی این گام‌ها چطور با asynchronous messaging پیاده می‌شود. یکی از مزایای مهم asynchronous messaging این است که حتی اگر یک یا چند participant در Saga موقتاً unavailable باشند، اجرای همه‌ی گام‌ها را تضمین می‌کند.

Saga از چند جهت مهم با تراکنش ACID فرق دارد. همان‌طور که در بخش ۴.۳ با جزئیات توضیح می‌دهم، ویژگی isolation تراکنش ACID را ندارد. علاوه بر این، چون هر local transaction تغییرهایش را commit می‌کند، برای rollback کردن Saga باید از compensating transaction استفاده شود. در ادامه‌ی همین بخش بیشتر درباره‌ی آن‌ها حرف می‌زنیم. اول یک Sagaی نمونه را ببینیم.

#### یک Sagaی نمونه: Create Order Saga

نمونه‌ای که در سراسر این فصل استفاده می‌کنیم Create Order Saga است که شکل ۴.۲ آن را نشان می‌دهد. Order Service با این Saga operation مربوط به `createOrder()` را پیاده می‌کند. درخواست خارجی ساخت سفارش، اولین local transaction در Saga را آغاز می‌کند. هرکدام از پنج local transaction بعدی با تمام شدن قبلی شروع می‌شوند.

<!-- source-pdf-page: 145 -->

![شکل ۴.۲](images/chapter-4/figure-4-2.png)

**شکل ۴.۲ — ساخت `Order` با Saga:** operation مربوط به `createOrder()` با Sagaای پیاده می‌شود که از local transactionهایی در چند سرویس تشکیل شده است.

این Saga از local transactionهای زیر تشکیل می‌شود:

1. **Order Service:** ساخت `Order` در وضعیت `APPROVAL_PENDING`.
2. **Consumer Service:** بررسی اینکه مشتری اجازه‌ی ثبت سفارش دارد.
3. **Kitchen Service:** اعتبارسنجی جزئیات سفارش و ساخت `Ticket` در وضعیت `CREATE_PENDING`.
4. **Accounting Service:** authorize کردن کارت اعتباری مشتری.
5. **Kitchen Service:** تغییر وضعیت `Ticket` به `AWAITING_ACCEPTANCE`.
6. **Order Service:** تغییر وضعیت `Order` به `APPROVED`.

بعدتر در بخش ۴.۲ توضیح می‌دهم سرویس‌های participant در Saga چطور با asynchronous messaging ارتباط برقرار می‌کنند. سرویس پس از پایان local transaction پیامی منتشر می‌کند و این پیام گام بعدی Saga را راه می‌اندازد. استفاده از messaging علاوه بر loosely coupled نگه داشتن participantهای Saga، تمام شدن Saga را هم تضمین می‌کند؛ چون اگر گیرنده‌ی پیام موقتاً unavailable باشد، message broker پیام را تا زمان تحویل buffer می‌کند.

Saga در نگاه اول سرراست به نظر می‌رسد، اما استفاده از آن چالش‌هایی دارد. یکی نبود isolation میان Sagaهاست که بخش ۴.۳ راه برخورد با آن را توضیح می‌دهد. چالش دیگر rollback کردن تغییرها هنگام وقوع failure است. ببینیم این کار چطور انجام می‌شود.

#### Saga برای rollback کردن تغییرها از compensating transaction استفاده می‌کند

یکی از ویژگی‌های عالی تراکنش‌های سنتی ACID این است که اگر منطق کسب‌وکار نقض یک قانون کسب‌وکار را تشخیص دهد، به‌آسانی می‌تواند تراکنش را rollback کند. یک دستور `ROLLBACK` اجرا می‌کند و دیتابیس همه‌ی تغییرهای تا آن لحظه را برمی‌گرداند. متأسفانه Saga را نمی‌شود خودکار rollback کرد، چون هر گام تغییرهایش را در دیتابیس محلی commit می‌کند. یعنی اگر در گام چهارم Create Order Saga، authorize کردن کارت اعتباری دچار failure شود، اپلیکیشن FTGO باید صریحاً

<!-- source-pdf-page: 146 -->

تغییرهای سه گام اول را برگرداند. برای این کار باید چیزی بنویسید که compensating transaction نام دارد.

فرض کنید تراکنش `(n + 1)`ام Saga دچار failure می‌شود. اثر `n` تراکنش قبلی باید خنثی شود. از نظر مفهومی هر گام `Ti` یک compensating transaction متناظر به نام `Ci` دارد که اثر `Ti` را خنثی می‌کند. Saga برای برگرداندن اثر آن `n` گام اول باید هر `Ci` را به‌ترتیب معکوس اجرا کند. همان‌طور که شکل ۴.۳ نشان می‌دهد، ترتیب گام‌ها `T1 … Tn, Cn … C1` است. در این مثال `Tn+1` دچار failure می‌شود و به همین دلیل گام‌های `T1 … Tn` باید برگردانده شوند.

![شکل ۴.۳](images/chapter-4/figure-4-3.png)

**شکل ۴.۳ — وقتی گامی از Saga به‌دلیل نقض یک قانون کسب‌وکار دچار failure می‌شود:** Saga باید با اجرای compensating transactionها، updateهای گام‌های قبلی را صریحاً خنثی کند.

Saga تراکنش‌های جبرانی را با ترتیب معکوس تراکنش‌های رو‌به‌جلو، یعنی `Cn … C1`، اجرا می‌کند. سازوکار ترتیب‌دهی `Ci`ها هیچ تفاوتی با ترتیب‌دهی `Ti`ها ندارد؛ پایان `Ci` باید اجرای `Ci-1` را آغاز کند.

برای نمونه Create Order Saga را در نظر بگیرید. این Saga به دلایل مختلفی ممکن است دچار failure شود:

- اطلاعات مشتری نامعتبر است یا مشتری اجازه‌ی ثبت سفارش ندارد.
- اطلاعات رستوران نامعتبر است یا رستوران نمی‌تواند سفارش بپذیرد.
- authorize کردن کارت اعتباری مشتری دچار failure می‌شود.

اگر local transaction دچار failure شود، سازوکار هماهنگی Saga باید compensating transactionهایی اجرا کند که `Order` و شاید `Ticket` را رد کنند. جدول ۴.۱ compensating transaction هر گام Create Order Saga را نشان می‌دهد. توجه کنید که همه‌ی گام‌ها به compensating transaction نیاز ندارند. گام‌های فقط‌خواندنی مثل `verifyConsumerDetails()` به آن نیاز ندارند. گام‌هایی مثل `authorizeCreditCard()` هم که بعد از آن‌ها فقط گام‌های همیشه‌موفق اجرا می‌شوند، نیازی به compensating transaction ندارند.

بخش ۴.۳ توضیح می‌دهد چرا سه گام اول Create Order Saga را compensatable transaction می‌نامیم، چون پس از آن‌ها گام‌هایی قرار دارند که ممکن است دچار failure شوند؛ چرا گام چهارم pivot transaction این Saga نامیده می‌شود، چون پس از آن فقط گام‌هایی می‌آیند که

<!-- source-pdf-page: 147 -->

**جدول ۴.۱ — compensating transactionهای Create Order Saga**

| گام | سرویس | تراکنش | compensating transaction |
|---:|---|---|---|
| ۱ | Order Service | `createOrder()` | `rejectOrder()` |
| ۲ | Consumer Service | `verifyConsumerDetails()` | — |
| ۳ | Kitchen Service | `createTicket()` | `rejectTicket()` |
| ۴ | Accounting Service | `authorizeCreditCard()` | — |
| ۵ | Kitchen Service | `approveTicket()` | — |
| ۶ | Order Service | `approveOrder()` | — |

هرگز دچار failure نمی‌شوند؛ و چرا دو گام آخر را retriable transaction می‌نامیم، چون همیشه موفق می‌شوند.

برای دیدن کاربرد compensating transactionها، سناریویی را تصور کنید که authorize کردن کارت اعتباری مشتری دچار failure می‌شود. در این سناریو Saga local transactionهای زیر را اجرا می‌کند:

1. **Order Service:** ساخت `Order` در وضعیت `APPROVAL_PENDING`.
2. **Consumer Service:** بررسی اینکه مشتری اجازه‌ی ثبت سفارش دارد.
3. **Kitchen Service:** اعتبارسنجی جزئیات سفارش و ساخت `Ticket` در وضعیت `CREATE_PENDING`.
4. **Accounting Service:** authorize کردن کارت اعتباری مشتری، که دچار failure می‌شود.
5. **Kitchen Service:** تغییر وضعیت `Ticket` به `CREATE_REJECTED`.
6. **Order Service:** تغییر وضعیت `Order` به `REJECTED`.

گام‌های پنجم و ششم compensating transactionهایی‌اند که updateهای Kitchen Service و Order Service را خنثی می‌کنند. منطق هماهنگی Saga مسئول ترتیب‌دهی اجرای تراکنش‌های رو‌به‌جلو و compensating transactionهاست. حالا ببینیم این کار چطور انجام می‌شود.

## ۴.۲ هماهنگ کردن Sagaها

پیاده‌سازی Saga از منطقی تشکیل شده که گام‌های Saga را هماهنگ می‌کند. وقتی یک system command، Saga را آغاز می‌کند، منطق هماهنگی باید اولین participant را انتخاب کند و از آن بخواهد یک local transaction اجرا کند. پس از پایان آن تراکنش، منطق ترتیب‌دهی Saga participant بعدی را انتخاب و فراخوانی می‌کند. این فرایند تا اجرای همه‌ی گام‌ها ادامه دارد. اگر یک local transaction دچار failure شود، Saga باید compensating transactionها را به‌ترتیب معکوس اجرا کند. منطق هماهنگی Saga را می‌شود به دو شکل ساختاربندی کرد:

- **Choreography:** تصمیم‌گیری و ترتیب‌دهی را میان participantهای Saga توزیع کنید. آن‌ها عمدتاً با ردوبدل کردن eventها ارتباط دارند.

<!-- source-pdf-page: 148 -->

- **Orchestration:** منطق هماهنگی Saga را در یک class مربوط به saga orchestrator متمرکز کنید. saga orchestrator برای participantها command message می‌فرستد و می‌گوید چه operationهایی انجام دهند.

بیایید هر دو گزینه را بررسی کنیم و از choreography شروع کنیم.

### ۴.۲.۱ Sagaهای مبتنی بر choreography

یکی از روش‌های پیاده‌سازی Saga استفاده از choreography است. در این روش coordinator مرکزی‌ای وجود ندارد که به participantهای Saga بگوید چه کار کنند. در عوض، participantها در eventهای یکدیگر subscribe می‌کنند و متناسب با آن‌ها واکنش نشان می‌دهند. برای نشان دادن طرز کار Sagaهای مبتنی بر choreography، اول یک نمونه را شرح می‌دهم؛ بعد چند مسئله‌ی طراحی را که باید حل کنید بررسی می‌کنم و در پایان مزایا و معایب این روش را می‌گویم.

#### پیاده‌سازی Create Order Saga با choreography

شکل ۴.۴ طراحی نسخه‌ی مبتنی بر choreography در Create Order Saga را نشان می‌دهد. participantها با ردوبدل کردن event ارتباط برقرار می‌کنند. هر participant، از Order Service شروع می‌کند، دیتابیسش را به‌روز می‌کند و eventی منتشر می‌کند که participant بعدی را راه می‌اندازد.

![شکل ۴.۴](images/chapter-4/figure-4-4.png)

**شکل ۴.۴ — پیاده‌سازی Create Order Saga با choreography:** participantهای Saga با ردوبدل کردن event با هم ارتباط برقرار می‌کنند.

<!-- source-pdf-page: 149 -->

happy path این Saga به این شکل است:

1. Order Service یک `Order` در وضعیت `APPROVAL_PENDING` می‌سازد و event مربوط به `OrderCreated` را منتشر می‌کند.
2. Consumer Service event مربوط به `OrderCreated` را مصرف می‌کند، بررسی می‌کند که مشتری اجازه‌ی ثبت سفارش دارد و event مربوط به `ConsumerVerified` را منتشر می‌کند.
3. Kitchen Service event مربوط به `OrderCreated` را مصرف می‌کند، `Order` را اعتبارسنجی می‌کند، `Ticket`ای در وضعیت `CREATE_PENDING` می‌سازد و event مربوط به `TicketCreated` را منتشر می‌کند.
4. Accounting Service event مربوط به `OrderCreated` را مصرف می‌کند و یک `CreditCardAuthorization` در وضعیت `PENDING` می‌سازد.
5. Accounting Service eventهای `TicketCreated` و `ConsumerVerified` را مصرف می‌کند، کارت اعتباری مشتری را شارژ می‌کند و event مربوط به `CreditCardAuthorized` را منتشر می‌کند.
6. Kitchen Service event مربوط به `CreditCardAuthorized` را مصرف می‌کند و وضعیت `Ticket` را به `AWAITING_ACCEPTANCE` تغییر می‌دهد.
7. Order Service event مربوط به `CreditCardAuthorized` را دریافت می‌کند، وضعیت `Order` را به `APPROVED` تغییر می‌دهد و event مربوط به `OrderApproved` را منتشر می‌کند.

Create Order Saga باید سناریویی را هم مدیریت کند که یکی از participantها `Order` را رد می‌کند و نوعی failure event منتشر می‌شود. مثلاً ممکن است authorize کردن کارت اعتباری مشتری دچار failure شود. Saga باید compensating transactionها را اجرا کند تا کارهای انجام‌شده را خنثی کند. شکل ۴.۵ جریان eventها را وقتی نشان می‌دهد که `AccountingService` نمی‌تواند کارت اعتباری مشتری را authorize کند.

ترتیب eventها این‌طور است:

1. Order Service یک `Order` در وضعیت `APPROVAL_PENDING` می‌سازد و event مربوط به `OrderCreated` را منتشر می‌کند.
2. Consumer Service event مربوط به `OrderCreated` را مصرف می‌کند، بررسی می‌کند که مشتری اجازه‌ی ثبت سفارش دارد و event مربوط به `ConsumerVerified` را منتشر می‌کند.
3. Kitchen Service event مربوط به `OrderCreated` را مصرف می‌کند، `Order` را اعتبارسنجی می‌کند، یک `Ticket` در وضعیت `CREATE_PENDING` می‌سازد و event مربوط به `TicketCreated` را منتشر می‌کند.
4. Accounting Service event مربوط به `OrderCreated` را مصرف می‌کند و یک `CreditCardAuthorization` در وضعیت `PENDING` می‌سازد.
5. Accounting Service eventهای `TicketCreated` و `ConsumerVerified` را مصرف می‌کند، تلاش می‌کند کارت اعتباری مشتری را شارژ کند و event مربوط به `Credit Card Authorization Failed` را منتشر می‌کند.
6. Kitchen Service event مربوط به `Credit Card Authorization Failed` را مصرف می‌کند و وضعیت `Ticket` را به `REJECTED` تغییر می‌دهد.
7. Order Service event مربوط به `Credit Card Authorization Failed` را مصرف می‌کند و وضعیت `Order` را به `REJECTED` تغییر می‌دهد.

همان‌طور که می‌بینید participantهای Saga مبتنی بر choreography با publish/subscribe تعامل دارند. بیایید چند نکته‌ی مهم در پیاده‌سازی ارتباط مبتنی بر publish/subscribe برای Sagaها را دقیق‌تر بررسی کنیم.

<!-- source-pdf-page: 150 -->

![شکل ۴.۵](images/chapter-4/figure-4-5.png)

**شکل ۴.۵ — ترتیب eventها در Create Order Saga وقتی authorize کردن کارت اعتباری مشتری دچار failure می‌شود:** Accounting Service event مربوط به `Credit Card Authorization Failed` را منتشر می‌کند و در نتیجه Kitchen Service، `Ticket` و Order Service، `Order` را رد می‌کنند.

#### ارتباط eventمحور قابل‌اعتماد

هنگام پیاده‌سازی Sagaهای مبتنی بر choreography باید دو مسئله‌ی مربوط به ارتباط میان سرویس‌ها را در نظر بگیرید. اول باید مطمئن شوید participant در قالب یک database transaction هم دیتابیسش را به‌روز می‌کند و هم event را منتشر می‌کند. هر گام از Saga مبتنی بر choreography دیتابیس را به‌روز و یک event منتشر می‌کند. مثلاً در Create Order Saga، سرویس Kitchen یک event مربوط به `Consumer Verified` دریافت می‌کند، `Ticket` را می‌سازد و event مربوط به `Ticket Created` را منتشر می‌کند. ضروری است که update دیتابیس و انتشار event به‌شکل atomic انجام شوند. بنابراین participantها برای ارتباط قابل‌اعتماد باید از transactional messaging فصل ۳ استفاده کنند.

مسئله‌ی دوم این است که participant باید بتواند هر event دریافتی را به دیتای خودش نگاشت کند. مثلاً وقتی Order Service event مربوط به `Credit Card Authorized` را دریافت می‌کند، باید بتواند `Order` متناظر را پیدا کند. راه‌حل این است که participantهای Saga eventهایی حاوی correlation ID منتشر کنند؛ دیتایی که به participantهای دیگر اجازه می‌دهد این نگاشت را انجام دهند.

<!-- source-pdf-page: 151 -->

مثلاً participantهای Create Order Saga می‌توانند `orderId` را به‌عنوان correlation ID از یک participant به participant بعدی منتقل کنند. Accounting Service event مربوط به `Credit Card Authorized` را با `orderId` برگرفته از event مربوط به `TicketCreated` منتشر می‌کند. وقتی Order Service این event را می‌گیرد، با `orderId`، `Order` متناظر را بازیابی می‌کند. Kitchen Service هم به همین شکل از `orderId` داخل این event برای بازیابی `Ticket` متناظر استفاده می‌کند.

#### مزایا و معایب Sagaهای مبتنی بر choreography

Sagaهای مبتنی بر choreography چند مزیت دارند:

- **سادگی:** سرویس‌ها هنگام ساخت، update یا حذف business objectها event منتشر می‌کنند.
- **loose coupling:** participantها در eventها subscribe می‌کنند و شناخت مستقیمی از یکدیگر ندارند.

این روش معایبی هم دارد:

- **درک دشوارتر:** برخلاف orchestration، جای واحدی در کد وجود ندارد که Saga را تعریف کند. choreography پیاده‌سازی Saga را میان سرویس‌ها توزیع می‌کند و به همین دلیل گاهی درک طرز کار یک Saga برای توسعه‌دهنده دشوار است.
- **وابستگی‌های حلقوی میان سرویس‌ها:** participantها در eventهای یکدیگر subscribe می‌کنند و این کار اغلب وابستگی‌های حلقوی می‌سازد. اگر شکل ۴.۴ را دقیق بررسی کنید، وابستگی‌هایی مثل `Order Service → Accounting Service → Order Service` را می‌بینید. این لزوماً مشکل نیست، اما وابستگی حلقوی design smell به حساب می‌آید.
- **ریسک tight coupling:** هر participant باید در همه‌ی eventهایی که بر آن اثر می‌گذارند subscribe کند. مثلاً Accounting Service باید در همه‌ی eventهایی subscribe کند که باعث شارژ یا refund کارت اعتباری مشتری می‌شوند. در نتیجه این خطر وجود دارد که Accounting Service مجبور شود هم‌زمان و قدم‌به‌قدم با چرخه‌ی عمر سفارش در Order Service به‌روز شود.

choreography برای Sagaهای ساده خوب جواب می‌دهد، اما به‌دلیل این معایب معمولاً برای Sagaهای پیچیده‌تر بهتر است از orchestration استفاده کنیم. حالا ببینیم orchestration چطور کار می‌کند.

### ۴.۲.۲ Sagaهای مبتنی بر orchestration

orchestration روش دیگری برای پیاده‌سازی Saga است. در این روش یک orchestrator class تعریف می‌کنید که تنها مسئولیتش گفتن کار لازم به participantهای Saga است. saga orchestrator با الگوی تعامل command/async reply با participantها ارتباط دارد. برای اجرای یک گام، command messageای به participant می‌فرستد و operation لازم را مشخص می‌کند. وقتی participant operation را انجام داد، reply messageای برای orchestrator می‌فرستد. orchestrator پیام را پردازش می‌کند و گام بعدی را تشخیص می‌دهد.

<!-- source-pdf-page: 152 -->

برای نشان دادن طرز کار این Sagaها، اول یک نمونه را شرح می‌دهم. سپس توضیح می‌دهم چطور آن‌ها را به شکل state machine مدل کنید. بعد می‌بینیم چطور با transactional messaging ارتباط قابل‌اعتماد بین saga orchestrator و participantها برقرار کنیم و در پایان مزایا و معایب این روش را بررسی می‌کنیم.

#### پیاده‌سازی Create Order Saga با orchestration

شکل ۴.۶ طراحی نسخه‌ی مبتنی بر orchestration در Create Order Saga را نشان می‌دهد. class مربوط به `CreateOrderSaga` با asynchronous request/response participantها را فرا می‌خواند و Saga را orchestrate می‌کند. این class روند کار را دنبال می‌کند و برای participantهایی مثل Kitchen Service و Consumer Service، command message می‌فرستد. `CreateOrderSaga` پیام‌های reply را از reply channel خودش می‌خواند و گام بعدی Saga، اگر وجود داشته باشد، را مشخص می‌کند.

![شکل ۴.۶](images/chapter-4/figure-4-6.png)

**شکل ۴.۶ — پیاده‌سازی Create Order Saga با orchestration:** Order Service یک saga orchestrator را پیاده می‌کند که participantها را با asynchronous request/response فرا می‌خواند.

<!-- source-pdf-page: 153 -->

Order Service ابتدا یک `Order` و یک orchestrator برای Create Order Saga می‌سازد. بعد از آن happy path به این شکل ادامه پیدا می‌کند:

1. saga orchestrator فرمان `Verify Consumer` را به Consumer Service می‌فرستد.
2. Consumer Service با پیام `Consumer Verified` پاسخ می‌دهد.
3. saga orchestrator فرمان `Create Ticket` را به Kitchen Service می‌فرستد.
4. Kitchen Service با پیام `Ticket Created` پاسخ می‌دهد.
5. saga orchestrator پیام `Authorize Card` را به Accounting Service می‌فرستد.
6. Accounting Service با پیام `Card Authorized` پاسخ می‌دهد.
7. saga orchestrator فرمان `Approve Ticket` را به Kitchen Service می‌فرستد.
8. saga orchestrator فرمان `Approve Order` را به Order Service می‌فرستد.

توجه کنید در گام آخر saga orchestrator با اینکه خودش یکی از componentهای Order Service است، باز هم برای Order Service یک command message می‌فرستد. در اصل Create Order Saga می‌توانست با update مستقیم `Order` آن را تأیید کند، اما برای حفظ یک‌دستی، با Order Service هم مثل یک participant دیگر رفتار می‌کند.

هر diagramی مثل شکل ۴.۶ تنها یک سناریوی Saga را نمایش می‌دهد، درحالی‌که Saga احتمالاً سناریوهای متعددی دارد. مثلاً Create Order Saga چهار سناریو دارد: علاوه بر happy path، ممکن است به‌دلیل failure در Consumer Service، Kitchen Service یا Accounting Service دچار failure شود. بنابراین مدل کردن Saga به شکل state machine مفید است، چون همه‌ی سناریوهای ممکن را توصیف می‌کند.

#### مدل کردن saga orchestrator به شکل state machine

یک راه خوب برای مدل کردن saga orchestrator استفاده از state machine است. state machine از مجموعه‌ای state و مجموعه‌ای transition میان stateها تشکیل می‌شود که eventها آن‌ها را فعال می‌کنند. هر transition می‌تواند action داشته باشد که در Saga همان فراخوانی یک participant است. پایان local transaction اجراشده به‌دست participant، transition میان stateها را فعال می‌کند. state فعلی و نتیجه‌ی مشخص local transaction تعیین می‌کنند چه transitionای رخ دهد و چه actionی، اگر لازم بود، انجام شود. برای state machineها استراتژی‌های تست مؤثری هم وجود دارد. در نتیجه استفاده از مدل state machine طراحی، پیاده‌سازی و تست Saga را آسان‌تر می‌کند.

شکل ۴.۷ مدل state machine مربوط به Create Order Saga را نشان می‌دهد. این state machine stateهای متعددی دارد، از جمله:

- **Verifying Consumer:** state ابتدایی. Saga در این وضعیت منتظر است Consumer Service بررسی کند که مشتری اجازه‌ی ثبت سفارش دارد.
- **Creating Ticket:** Saga منتظر پاسخ فرمان `Create Ticket` است.
- **Authorizing Card:** Saga منتظر است Accounting Service کارت اعتباری مشتری را authorize کند.
- **Order Approved:** state نهایی‌ای که موفقیت Saga را نشان می‌دهد.
- **Order Rejected:** state نهایی‌ای که نشان می‌دهد یکی از participantها `Order` را رد کرده است.

<!-- source-pdf-page: 154 -->

![شکل ۴.۷](images/chapter-4/figure-4-7.png)

**شکل ۴.۷ — مدل state machine مربوط به Create Order Saga**

state machine چندین state transition هم تعریف می‌کند. مثلاً از state مربوط به `Creating Ticket` به `Authorizing Card` یا `Rejected Order` می‌رود. وقتی پاسخ موفقی برای فرمان `Create Ticket` دریافت کند وارد `Authorizing Card` می‌شود. اگر Kitchen Service نتواند `Ticket` را بسازد، state machine به `Rejected Order` می‌رود.

action ابتدایی state machine فرستادن فرمان `VerifyConsumer` به Consumer Service است. پاسخ Consumer Service، state transition بعدی را فعال می‌کند. اگر مشتری با موفقیت verify شود، Saga `Ticket` را می‌سازد و وارد state مربوط به `Creating Ticket` می‌شود. اما اگر بررسی مشتری دچار failure شود، Saga سفارش را رد می‌کند و وارد `Rejecting Order` می‌شود. state machine بر اساس پاسخ participantها transitionهای متعدد دیگری را طی می‌کند تا سرانجام به یکی از stateهای نهایی `Order Approved` یا `Order Rejected` برسد.

<!-- source-pdf-page: 155 -->

#### orchestration در Saga و transactional messaging

هر گام از Saga مبتنی بر orchestration شامل سرویسی است که دیتابیس را به‌روز و پیامی منتشر می‌کند. مثلاً Order Service یک `Order` و orchestrator مربوط به Create Order Saga را persist می‌کند و برای اولین participant پیام می‌فرستد. participantی مثل Kitchen Service با update دیتابیسش و فرستادن reply message به command message رسیدگی می‌کند. Order Service هم reply message را با update وضعیت saga orchestrator و فرستادن command message برای participant بعدی پردازش می‌کند. همان‌طور که فصل ۳ توضیح داد، سرویس برای update اتمیک دیتابیس و انتشار پیام باید از transactional messaging استفاده کند. در بخش ۴.۴ پیاده‌سازی orchestrator مربوط به Create Order Saga و استفاده‌اش از transactional messaging را دقیق‌تر شرح می‌دهم.

حالا مزایا و معایب saga orchestration را بررسی کنیم.

#### مزایا و معایب Sagaهای مبتنی بر orchestration

Sagaهای مبتنی بر orchestration چند مزیت دارند:

- **وابستگی‌های ساده‌تر:** orchestration وابستگی حلقوی ایجاد نمی‌کند. saga orchestrator participantها را فرا می‌خواند، اما participantها orchestrator را فرا نمی‌خوانند. بنابراین orchestrator به participantها وابسته است، نه برعکس، و وابستگی حلقوی نداریم.
- **coupling کمتر:** هر سرویس APIای پیاده می‌کند که orchestrator آن را فرا می‌خواند، پس لازم نیست eventهای منتشرشده به‌دست participantهای دیگر را بشناسد.
- **بهبود separation of concerns و ساده‌سازی منطق کسب‌وکار:** منطق هماهنگی Saga در saga orchestrator متمرکز می‌شود. domain objectها ساده‌ترند و از Sagaهایی که در آن‌ها شرکت می‌کنند خبر ندارند. مثلاً با orchestration، class مربوط به `Order` هیچ شناختی از Sagaها ندارد و مدل state machine آن ساده‌تر است. در اجرای Create Order Saga مستقیماً از `APPROVAL_PENDING` به `APPROVED` می‌رود و state میانی متناظر با گام‌های Saga ندارد. در نتیجه منطق کسب‌وکار بسیار ساده‌تر می‌شود.

orchestration یک عیب هم دارد: خطر متمرکز شدن بیش از حد منطق کسب‌وکار در orchestrator. نتیجه می‌تواند طراحی‌ای باشد که orchestrator هوشمند به سرویس‌های نادان می‌گوید چه operationی انجام دهند. خوشبختانه با طراحی orchestratorهایی که فقط مسئول ترتیب‌دهی‌اند و هیچ منطق کسب‌وکار دیگری ندارند، می‌توانید جلوی این مشکل را بگیرید.

به‌جز ساده‌ترین Sagaها، برای همه‌ی موارد دیگر استفاده از orchestration را توصیه می‌کنم. پیاده‌سازی منطق هماهنگی Saga فقط یکی از مسائل طراحی است. مسئله‌ی دیگر، و شاید بزرگ‌ترین چالش استفاده از Saga، مدیریت نبود isolation است. بیایید این مشکل و راه‌حلش را بررسی کنیم.

<!-- source-pdf-page: 156 -->

## ۴.۳ مدیریت نبود isolation

حرف I در ACID مخفف isolation است. ویژگی isolation در تراکنش‌های ACID تضمین می‌کند نتیجه‌ی اجرای هم‌زمان چند تراکنش با نتیجه‌ی اجرای آن‌ها در یک ترتیب سریال یکسان باشد. دیتابیس این تصور را ایجاد می‌کند که هر تراکنش ACID به‌تنهایی به دیتا دسترسی دارد. isolation نوشتن منطق کسب‌وکاری را که هم‌زمان اجرا می‌شود خیلی آسان‌تر می‌کند.

چالش Saga این است که ویژگی isolation تراکنش‌های ACID را ندارد؛ چون به‌محض commit شدن هر local transaction، updateهای آن فوراً برای Sagaهای دیگر قابل‌مشاهده‌اند. این رفتار دو مشکل می‌سازد. اول اینکه Sagaهای دیگر می‌توانند حین اجرای Saga، دیتای مورد استفاده‌ی آن را تغییر دهند. دوم اینکه ممکن است پیش از کامل شدن updateها، دیتای آن را بخوانند و در معرض دیتای ناسازگار قرار بگیرند. در واقع می‌شود Saga را ACD در نظر گرفت:

- **Atomicity:** پیاده‌سازی Saga تضمین می‌کند یا همه‌ی تراکنش‌ها اجرا شوند یا همه‌ی تغییرها خنثی شوند.
- **Consistency:** دیتابیس‌های محلی referential integrity داخل سرویس را مدیریت می‌کنند و خود سرویس‌ها referential integrity میان سرویس‌ها را بر عهده دارند.
- **Durability:** دیتابیس‌های محلی آن را مدیریت می‌کنند.

نبود isolation می‌تواند چیزی را ایجاد کند که در ادبیات دیتابیس anomaly نام دارد. anomaly وقتی رخ می‌دهد که تراکنش دیتا را به شکلی بخواند یا بنویسد که در اجرای یک‌به‌یک تراکنش‌ها رخ نمی‌داد. هنگام anomaly، نتیجه‌ی اجرای هم‌زمان Sagaها با اجرای سریال آن‌ها فرق دارد.

در نگاه اول نبود isolation غیرعملی به نظر می‌رسد، اما توسعه‌دهندگان در عمل معمولاً در ازای کارایی بالاتر isolation کمتری را می‌پذیرند. RDBMS اجازه می‌دهد isolation level هر تراکنش را مشخص کنید و مقدار پیش‌فرض معمولاً ضعیف‌تر از isolation کامل، یا همان serializable transaction، است. تراکنش‌های واقعی دیتابیس اغلب با تعریف کتابی تراکنش ACID فرق دارند.

بخش بعدی مجموعه‌ای از استراتژی‌های طراحی Saga برای برخورد با نبود isolation را بررسی می‌کند. این استراتژی‌ها countermeasure نام دارند. بعضی isolation را در سطح اپلیکیشن پیاده می‌کنند و بعضی دیگر ریسک کسب‌وکار ناشی از نبود isolation را کاهش می‌دهند. با countermeasureها می‌توانید منطق کسب‌وکار مبتنی بر Saga را درست پیاده کنید.

ابتدا anomalyهای ناشی از نبود isolation را توضیح می‌دهم و بعد countermeasureهایی را بررسی می‌کنم که این anomalyها را حذف می‌کنند یا ریسک کسب‌وکارشان را کاهش می‌دهند.

<!-- source-pdf-page: 157 -->

### ۴.۳.۱ نمای کلی anomalyها

نبود isolation می‌تواند سه anomaly زیر را ایجاد کند:

- **Lost update:** یک Saga بدون خواندن تغییرهای Sagaی دیگر، آن‌ها را overwrite می‌کند.
- **Dirty read:** یک تراکنش یا Saga، updateهای Sagaای را می‌خواند که هنوز updateهایش را کامل نکرده است.
- **Fuzzy/nonrepeatable read:** دو گام متفاوت Saga دیتای یکسانی را می‌خوانند، اما چون Sagaی دیگری آن را update کرده، نتیجه‌های متفاوتی می‌گیرند.

هر سه anomaly ممکن است رخ دهند، اما دو مورد اول رایج‌تر و دشوارترند. اول lost update را بررسی کنیم.

#### Lost update

lost update وقتی رخ می‌دهد که یک Saga، update انجام‌شده به‌دست Sagaی دیگر را overwrite کند. مثلاً این سناریو را در نظر بگیرید:

1. گام اول Create Order Saga یک `Order` می‌سازد.
2. حین اجرای این Saga، Cancel Order Saga آن `Order` را لغو می‌کند.
3. گام آخر Create Order Saga، `Order` را تأیید می‌کند.

در این سناریو Create Order Saga، update مربوط به Cancel Order Saga را نادیده می‌گیرد و overwrite می‌کند. در نتیجه FTGO سفارشی را ارسال می‌کند که مشتری لغوش کرده است. در ادامه‌ی این بخش می‌بینید چطور جلوی lost update را بگیرید.

#### Dirty read

dirty read وقتی رخ می‌دهد که یک Saga، دیتایی را بخواند که Sagaی دیگری در میانه‌ی update کردنش است. نسخه‌ای از اپلیکیشن FTGO را تصور کنید که مشتری‌ها credit limit دارند. در این اپلیکیشن Sagaی لغو سفارش شامل تراکنش‌های زیر است:

- **Consumer Service:** افزایش اعتبار قابل‌استفاده.
- **Order Service:** تغییر وضعیت `Order` به لغوشده.
- **Delivery Service:** لغو تحویل.

حالا سناریویی را تصور کنید که اجرای Cancel Order Saga و Create Order Saga در هم تنیده می‌شود و Cancel Order Saga به‌دلیل دیر بودن برای لغو تحویل rollback می‌شود. ممکن است ترتیب تراکنش‌هایی که Consumer Service را فرا می‌خوانند این‌طور باشد:

1. **Cancel Order Saga:** افزایش اعتبار قابل‌استفاده.
2. **Create Order Saga:** کاهش اعتبار قابل‌استفاده.
3. **Cancel Order Saga:** compensating transactionای که اعتبار قابل‌استفاده را کاهش می‌دهد.

در این سناریو Create Order Saga یک dirty read از اعتبار قابل‌استفاده انجام می‌دهد و به مشتری اجازه می‌دهد سفارشی بیشتر از credit limit خودش ثبت کند. احتمالاً این ریسک برای کسب‌وکار پذیرفتنی نیست.

حالا ببینیم چطور جلوی اثرگذاری این anomaly و انواع دیگر را بر اپلیکیشن بگیریم.

<!-- source-pdf-page: 158 -->

### ۴.۳.۲ countermeasureهای مدیریت نبود isolation

مدل تراکنش Saga از نوع ACD است و نبود isolation می‌تواند anomalyهایی ایجاد کند که رفتار اپلیکیشن را به‌هم می‌ریزند. توسعه‌دهنده مسئول است Sagaها را طوری بنویسد که از anomalyها جلوگیری کنند یا اثرشان بر کسب‌وکار را به حداقل برسانند. شاید این کار ترسناک به نظر برسد، اما قبلاً نمونه‌ای از یک استراتژی جلوگیری از anomaly را دیده‌اید. استفاده‌ی `Order` از stateهایی با الگوی `*_PENDING`، مثل `APPROVAL_PENDING`، یکی از این استراتژی‌هاست. Sagaهایی مثل Create Order Saga که `Order` را update می‌کنند، کار را با تنظیم state آن به `*_PENDING` شروع می‌کنند. این state به تراکنش‌های دیگر می‌گوید Sagaای در حال update کردن `Order` است و باید متناسب با آن رفتار کنند.

استفاده‌ی `Order` از stateهای `*_PENDING` نمونه‌ای از countermeasure مربوط به semantic lock است که مقاله‌ی سال ۱۹۹۸ لارس فرانک و توربن یو. زاله با عنوان «Semantic ACID properties in multidatabases using remote procedure calls and update propagations» معرفی‌اش می‌کند. این مقاله روش برخورد با نبود transaction isolation را در معماری‌های چنددیتابیسی بدون distributed transaction توضیح می‌دهد و بسیاری از مفاهیمش در طراحی Saga کاربرد دارند. مجموعه‌ی countermeasureهایی که برای جلوگیری از یک یا چند anomaly یا کاهش اثرشان بر کسب‌وکار توصیف شده‌اند، عبارت‌اند از:

- **Semantic lock:** یک lock در سطح اپلیکیشن.
- **Commutative update:** طراحی operationهای update طوری که با هر ترتیبی قابل‌اجرا باشند.
- **Pessimistic view:** تغییر ترتیب گام‌های Saga برای به حداقل رساندن ریسک کسب‌وکار.
- **Reread value:** جلوگیری از dirty write با دوباره‌خواندن دیتا و اطمینان از تغییر نکردن آن پیش از overwrite.
- **Version file:** ثبت updateهای یک رکورد تا بتوان آن‌ها را دوباره مرتب کرد.
- **By value:** انتخاب پویای سازوکار هم‌زمانی بر اساس ریسک کسب‌وکار هر درخواست.

در ادامه هرکدام را توضیح می‌دهم، اما اول اصطلاحاتی را برای توصیف ساختار Saga معرفی می‌کنم که در بحث countermeasureها مفیدند.

#### ساختار Saga

مدل مفیدی برای ساختار Saga وجود دارد که شکل ۴.۸ آن را نشان می‌دهد. در این مدل Saga از سه نوع تراکنش تشکیل می‌شود:

- **Compensatable transaction:** تراکنشی که احتمالاً می‌شود با compensating transaction آن را rollback کرد.
- **Pivot transaction:** نقطه‌ی تصمیم نهایی Saga. اگر pivot transaction، commit شود، Saga تا پایان پیش می‌رود. pivot transaction می‌تواند تراکنشی باشد که نه compensatable است و نه retriable؛ یا آخرین compensatable transaction یا اولین retriable transaction باشد.

<!-- source-pdf-page: 159 -->

- **Retriable transaction:** تراکنشی پس از pivot transaction که موفقیتش تضمین شده است.

![شکل ۴.۸](images/chapter-4/figure-4-8.png)

**شکل ۴.۸ — Saga از سه نوع تراکنش تشکیل می‌شود:** compensatable transactionهایی که قابل rollback هستند و compensating transaction دارند؛ pivot transaction که نقطه‌ی تصمیم نهایی Saga است؛ و retriable transactionهایی که نیازی به rollback ندارند و کامل شدنشان تضمین شده است.

در Create Order Saga، گام‌های `createOrder()`، `verifyConsumerDetails()` و `createTicket()` از نوع compensatable transaction هستند. تراکنش‌های `createOrder()` و `createTicket()`، compensating transactionهایی دارند که updateهایشان را خنثی می‌کند. `verifyConsumerDetails()` فقط خواندنی است، پس به compensating transaction نیاز ندارد. `authorizeCreditCard()`، pivot transaction این Saga است. اگر کارت اعتباری مشتری authorize شود، کامل شدن Saga تضمین‌شده است. گام‌های `approveTicket()` و `approveOrder()` هم retriable transactionهایی هستند که پس از pivot transaction می‌آیند.

تفاوت compensatable transaction و retriable transaction اهمیت ویژه‌ای دارد. همان‌طور که خواهید دید، هر نوع در countermeasureها نقش متفاوتی بازی می‌کند. فصل ۱۳ می‌گوید هنگام مهاجرت به میکروسرویس، گاهی مونولیت باید در Saga شرکت کند و اگر فقط لازم باشد retriable transaction اجرا کند، کار به‌شکل محسوسی ساده‌تر می‌شود.

حالا هر countermeasure را جداگانه بررسی کنیم و از semantic lock شروع کنیم.

#### Countermeasure: semantic lock

در countermeasure مربوط به semantic lock، compensatable transaction یک Saga روی هر رکوردی که می‌سازد یا update می‌کند flag می‌گذارد. این flag نشان می‌دهد رکورد هنوز commit نشده و ممکن است تغییر کند. flag می‌تواند lockای باشد که جلوی دسترسی تراکنش‌های دیگر به رکورد را می‌گیرد یا هشداری باشد که می‌گوید تراکنش‌های دیگر باید با احتیاط با رکورد رفتار کنند. این flag یا به‌دست یک retriable transaction ــ وقتی Saga با موفقیت کامل می‌شود ــ پاک می‌شود یا به‌دست compensating transaction، وقتی Saga در حال rollback است.

<!-- source-pdf-page: 160 -->

field مربوط به `Order.state` نمونه‌ی عالی semantic lock است. stateهای `*_PENDING` مثل `APPROVAL_PENDING` و `REVISION_PENDING` یک semantic lock پیاده می‌کنند. آن‌ها به Sagaهای دیگری که به `Order` دسترسی دارند می‌گویند Sagaای مشغول update کردن آن است. مثلاً گام اول Create Order Saga که compensatable transaction است، یک `Order` با وضعیت `APPROVAL_PENDING` می‌سازد. گام آخر که retriable transaction است، field را به `APPROVED` تغییر می‌دهد و compensating transaction آن را به `REJECTED` تغییر می‌دهد.

مدیریت lock فقط نیمی از مسئله است. باید موردبه‌مورد تصمیم بگیرید Saga با رکورد lockشده چطور برخورد کند. مثلاً system command مربوط به `cancelOrder()` را در نظر بگیرید. ممکن است client این operation را برای لغو `Order`ای در state مربوط به `APPROVAL_PENDING` فرا بخواند.

چند راه برای مدیریت این سناریو وجود دارد. یک راه این است که system command مربوط به `cancelOrder()` دچار failure شود و از client بخواهد بعداً دوباره تلاش کند. مزیت اصلی سادگی پیاده‌سازی است، اما عیبش پیچیده‌تر شدن client است، چون باید retry logic داشته باشد.

راه دیگر این است که `cancelOrder()` تا آزاد شدن lock، block شود. یکی از مزایای semantic lock این است که عملاً isolation تراکنش ACID را بازسازی می‌کند. Sagaهایی که یک رکورد مشترک را update می‌کنند سریال می‌شوند و این موضوع تلاش برنامه‌نویسی را به‌طور چشمگیری کاهش می‌دهد. مزیت دیگر، برداشتن بار retry از دوش client است. عیبش این است که اپلیکیشن باید lockها را مدیریت کند. همچنین باید الگوریتم تشخیص deadlockای داشته باشد که برای شکستن deadlock یک Saga را rollback و دوباره اجرا کند.

#### Countermeasure: commutative update

یک countermeasure سرراست این است که operationهای update را commutative طراحی کنید. operation وقتی commutative است که بتوان آن را با هر ترتیبی اجرا کرد. operationهای `debit()` و `credit()` یک `Account` ــ اگر بررسی overdraft را نادیده بگیریم ــ commutative هستند. این countermeasure مفید است چون lost update را حذف می‌کند.

مثلاً سناریویی را در نظر بگیرید که پس از debit یا credit شدن حساب به‌دست compensatable transaction، Saga باید rollback شود. compensating transaction کافی است با credit یا debit کردن حساب، update را خنثی کند و احتمال overwrite کردن updateهای Sagaهای دیگر وجود ندارد.

#### Countermeasure: pessimistic view

راه دیگر مدیریت نبود isolation استفاده از countermeasure مربوط به pessimistic view است. این راه گام‌های Saga را طوری دوباره مرتب می‌کند که ریسک کسب‌وکار ناشی از dirty read به حداقل برسد. سناریوی قبلی dirty read را در نظر بگیرید که Create Order Saga با dirty read اعتبار قابل‌استفاده، سفارشی بیشتر از credit limit مشتری ساخت.

<!-- source-pdf-page: 161 -->

برای کاهش احتمال آن رخداد، این countermeasure ترتیب Cancel Order Saga را چنین تغییر می‌دهد:

1. **Order Service:** تغییر وضعیت `Order` به لغوشده.
2. **Delivery Service:** لغو تحویل.
3. **Customer Service:** افزایش اعتبار قابل‌استفاده.

در نسخه‌ی دوباره‌مرتب‌شده‌ی Saga، اعتبار قابل‌استفاده در یک retriable transaction افزایش می‌یابد و احتمال dirty read حذف می‌شود.

#### Countermeasure: reread value

countermeasure مربوط به reread value جلوی lost update را می‌گیرد. Saga پیش از update کردن رکورد آن را دوباره می‌خواند، بررسی می‌کند که تغییر نکرده باشد و سپس آن را update می‌کند. اگر رکورد تغییر کرده باشد، Saga abort و شاید دوباره اجرا می‌شود. این countermeasure شکلی از الگوی Optimistic Offline Lock است.

Create Order Saga می‌تواند با این countermeasure سناریوی لغو شدن `Order` حین تأیید را مدیریت کند. تراکنشی که `Order` را تأیید می‌کند بررسی می‌کند که از زمان ساخت آن در ابتدای Saga تغییری نکرده باشد. اگر بدون تغییر باشد، آن را تأیید می‌کند؛ اما اگر لغو شده باشد، تراکنش Saga را abort می‌کند و compensating transactionها اجرا می‌شوند.

#### Countermeasure: version file

نام countermeasure مربوط به version file از اینجا می‌آید که operationهای انجام‌شده روی رکورد را ثبت می‌کند تا بتواند ترتیبشان را تغییر دهد. این راهی برای تبدیل operationهای noncommutative به commutative است. سناریویی را در نظر بگیرید که Create Order Saga هم‌زمان با Cancel Order Saga اجرا می‌شود. اگر Sagaها از semantic lock استفاده نکنند، ممکن است Cancel Order Saga پیش از authorize شدن کارت به‌دست Create Order Saga، authorization کارت اعتباری مشتری را لغو کند.

Accounting Service می‌تواند requestهای خارج از ترتیب را هنگام رسیدن ثبت و بعد با ترتیب درست اجرا کند. در این سناریو ابتدا request مربوط به `Cancel Authorization` را ثبت می‌کند. وقتی بعداً request مربوط به `Authorize Card` می‌رسد، متوجه می‌شود پیش‌تر `Cancel Authorization` را گرفته و از authorize کردن کارت صرف‌نظر می‌کند.

#### Countermeasure: by value

countermeasure آخر، by value است؛ استراتژی‌ای برای انتخاب سازوکار هم‌زمانی بر اساس ریسک کسب‌وکار. اپلیکیشن با ویژگی‌های هر request تصمیم می‌گیرد از Saga استفاده کند یا distributed transaction. requestهای کم‌ریسک را با Saga و شاید countermeasureهای قبلی اجرا می‌کند، اما requestهای پرریسک، مثلاً با مبالغ زیاد، را با distributed transaction انجام می‌دهد.

<!-- source-pdf-page: 162 -->

این استراتژی به اپلیکیشن اجازه می‌دهد به‌صورت پویا میان ریسک کسب‌وکار، availability و scalability trade-off برقرار کند.

احتمالاً هنگام پیاده‌سازی Saga در اپلیکیشن باید از یک یا چند countermeasure استفاده کنید. حالا طراحی و پیاده‌سازی دقیق Create Order Saga را بررسی کنیم که از semantic lock استفاده می‌کند.

## ۴.۴ طراحی Order Service و Create Order Saga

حالا که مسائل مختلف طراحی و پیاده‌سازی Saga را بررسی کردیم، بیایید یک نمونه ببینیم. شکل ۴.۹ طراحی Order Service را نشان می‌دهد. منطق کسب‌وکار سرویس از classهای سنتی منطق کسب‌وکار، مثل Order Service و entity مربوط به `Order`، تشکیل شده است.

![شکل ۴.۹](images/chapter-4/figure-4-9.png)

**شکل ۴.۹ — طراحی Order Service و Sagaهای آن**

<!-- source-pdf-page: 163 -->

saga orchestrator classهایی مثل `CreateOrderSaga` هم وجود دارند که Create Order Saga را orchestrate می‌کند. چون Order Service خودش در Sagaهایش participant است، adapter classای به نام `OrderCommandHandlers` دارد که با فراخوانی `OrderService` به command messageها رسیدگی می‌کند.

بعضی بخش‌های Order Service باید آشنا باشند. مثل اپلیکیشن سنتی، هسته‌ی منطق کسب‌وکار با classهای `OrderService`، `Order` و `OrderRepository` پیاده شده است. در این فصل به‌اختصار آن‌ها را توضیح می‌دهم و در فصل ۵ با جزئیات بیشتر بررسی‌شان می‌کنم.

بخش‌های کمتر آشنا، classهای مربوط به Saga هستند. این سرویس هم saga orchestrator است و هم saga participant. Order Service چندین saga orchestrator مثل `CreateOrderSaga` دارد. saga orchestrator با saga participant proxy classهایی مثل `KitchenServiceProxy` و `OrderServiceProxy` برای participantها command message می‌فرستد. این proxy، messaging API مربوط به participant را تعریف می‌کند. Order Service همچنین classای به نام `OrderCommandHandlers` دارد که command messageهای ارسالی Sagaها به Order Service را مدیریت می‌کند.

بیایید طراحی را از `OrderService` دقیق‌تر بررسی کنیم.

### ۴.۴.۱ class مربوط به OrderService

class مربوط به `OrderService` یک domain service است که API layer سرویس آن را فرا می‌خواند و مسئول ساخت و مدیریت سفارش‌هاست. شکل ۴.۱۰، `OrderService` و بعضی collaboratorهایش را نشان می‌دهد. `OrderService`، `Order`ها را می‌سازد و update می‌کند، برای persist کردنشان `OrderRepository` را فرا می‌خواند و با `SagaManager`، Sagaهایی مثل `CreateOrderSaga` می‌سازد. class مربوط به `SagaManager` یکی از classهای framework مربوط به Eventuate Tram Saga است؛ frameworkای برای نوشتن saga orchestratorها و participantها که کمی بعد در همین بخش توضیح می‌دهم.

![شکل ۴.۱۰](images/chapter-4/figure-4-10.png)

**شکل ۴.۱۰ — `OrderService`، `Order`ها را می‌سازد و update می‌کند، برای persist کردن آن‌ها `OrderRepository` را فرا می‌خواند و Sagaهایی از جمله `CreateOrderSaga` می‌سازد.**

<!-- source-pdf-page: 164 -->

در فصل ۵ این class را دقیق‌تر بررسی می‌کنم. فعلاً روی متد `createOrder()` تمرکز کنیم. listing بعدی متد `createOrder()` در `OrderService` را نشان می‌دهد. این متد اول یک `Order` و بعد یک `CreateOrderSaga` برای اعتبارسنجی سفارش می‌سازد.

**Listing ۴.۱ — class مربوط به `OrderService` و متد `createOrder()` آن**

```java
@Transactional
public class OrderService {
  @Autowired
  private SagaManager<CreateOrderSagaState> createOrderSagaManager;

  @Autowired
  private OrderRepository orderRepository;

  @Autowired
  private DomainEventPublisher eventPublisher;

  public Order createOrder(OrderDetails orderDetails) {
    ...
    ResultWithEvents<Order> orderAndEvents = Order.createOrder(...);
    Order order = orderAndEvents.result;
    orderRepository.save(order);

    eventPublisher.publish(Order.class,
                           Long.toString(order.getId()),
                           orderAndEvents.events);

    CreateOrderSagaState data =
        new CreateOrderSagaState(order.getId(), orderDetails);
    createOrderSagaManager.create(data, Order.class, order.getId());

    return order;
  }

  ...
}
```

annotation مربوط به `@Transactional` تضمین می‌کند متدهای سرویس transactional باشند. متد `createOrder()` با factory method مربوط به `Order.createOrder()` یک `Order` می‌سازد. سپس با `OrderRepository` که یک repository مبتنی بر JPA است، آن را در دیتابیس persist می‌کند و domain eventها را منتشر می‌کند. بعد با فراخوانی `SagaManager.create()` و دادن یک `CreateOrderSagaState` شامل شناسه‌ی `Order` تازه ذخیره‌شده و `OrderDetails`، `CreateOrderSaga` را می‌سازد. `SagaManager`، saga orchestrator را instantiate می‌کند؛ در نتیجه orchestrator برای اولین participant یک command message می‌فرستد و خودش در دیتابیس persist می‌شود.

حالا `CreateOrderSaga` و classهای مرتبط با آن را بررسی کنیم.

<!-- source-pdf-page: 165 -->

![شکل ۴.۱۱](images/chapter-4/figure-4-11.png)

**شکل ۴.۱۱ — Sagaهای `OrderService` مثل Create Order Saga با framework مربوط به Eventuate Tram Saga پیاده شده‌اند.**

### ۴.۴.۲ پیاده‌سازی Create Order Saga

شکل ۴.۱۱ classهایی را نشان می‌دهد که Create Order Saga را پیاده می‌کنند. مسئولیت هر class چنین است:

- **`CreateOrderSaga`:** یک singleton class که state machine مربوط به Saga را تعریف می‌کند. برای ساخت command messageها `CreateOrderSagaState` را فرا می‌خواند و آن‌ها را با message channelهای تعریف‌شده در saga participant proxy classهایی مثل `KitchenServiceProxy` برای participantها می‌فرستد.

<!-- source-pdf-page: 166 -->

- **`CreateOrderSagaState`:** state ماندگار Saga که command messageها را می‌سازد.
- **saga participant proxy classها، مثل `KitchenServiceProxy`:** هر proxy class، messaging API مربوط به یک participant را تعریف می‌کند که شامل command channel، نوع command messageها و نوع replyهاست.

این classها با framework مربوط به Eventuate Tram Saga نوشته شده‌اند.

Eventuate Tram Saga یک Domain-Specific Language یا DSL برای تعریف state machine مربوط به Saga فراهم می‌کند. این framework با استفاده از Eventuate Tram، state machine مربوط به Saga را اجرا و با participantها پیام ردوبدل می‌کند. state مربوط به Saga را هم در دیتابیس persist می‌کند.

بیایید پیاده‌سازی Create Order Saga را از class مربوط به `CreateOrderSaga` دقیق‌تر بررسی کنیم.

#### orchestrator مربوط به CreateOrderSaga

class مربوط به `CreateOrderSaga`، state machine شکل ۴.۷ را پیاده می‌کند. این class، interface پایه‌ی Sagaها یعنی `SimpleSaga` را پیاده می‌کند. هسته‌ی `CreateOrderSaga`، تعریف Saga در listing بعدی است که با DSL فراهم‌شده به‌دست Eventuate Tram Saga گام‌های Create Order Saga را تعریف می‌کند.

**Listing ۴.۲ — تعریف `CreateOrderSaga`**

```java
public class CreateOrderSaga implements SimpleSaga<CreateOrderSagaState> {

  private SagaDefinition<CreateOrderSagaState> sagaDefinition;

  public CreateOrderSaga(OrderServiceProxy orderService,
                         ConsumerServiceProxy consumerService,
                         KitchenServiceProxy kitchenService,
                         AccountingServiceProxy accountingService) {
    this.sagaDefinition =
             step()
              .withCompensation(orderService.reject,
                                CreateOrderSagaState::makeRejectOrderCommand)
            .step()
              .invokeParticipant(consumerService.validateOrder,
                      CreateOrderSagaState::makeValidateOrderByConsumerCommand)
            .step()
              .invokeParticipant(kitchenService.create,
                      CreateOrderSagaState::makeCreateTicketCommand)
              .onReply(CreateTicketReply.class,
                      CreateOrderSagaState::handleCreateTicketReply)
              .withCompensation(kitchenService.cancel,
                  CreateOrderSagaState::makeCancelCreateTicketCommand)
            .step()
              .invokeParticipant(accountingService.authorize,
                      CreateOrderSagaState::makeAuthorizeCommand)
            .step()
              .invokeParticipant(kitchenService.confirmCreate,
                  CreateOrderSagaState::makeConfirmCreateTicketCommand)
```

<!-- source-pdf-page: 167 -->

```java
            .step()
              .invokeParticipant(orderService.approve,
                                 CreateOrderSagaState::makeApproveOrderCommand)
            .build();
  }

  @Override
  public SagaDefinition<CreateOrderSagaState> getSagaDefinition() {
    return sagaDefinition;
  }
}
```

constructor مربوط به `CreateOrderSaga`، تعریف Saga را می‌سازد و در field مربوط به `sagaDefinition` نگه می‌دارد. متد `getSagaDefinition()` هم آن را برمی‌گرداند.

برای درک طرز کار `CreateOrderSaga`، تعریف گام سوم Saga را در listing بعدی ببینیم. این گام Kitchen Service را برای ساخت `Ticket` فرا می‌خواند و compensating transaction آن، `Ticket` را لغو می‌کند. متدهای `step()`، `invokeParticipant()`، `onReply()` و `withCompensation()` بخشی از DSL مربوط به Eventuate Tram Saga هستند.

**Listing ۴.۳ — تعریف گام سوم Saga**

```java
public class CreateOrderSaga ...

public CreateOrderSaga(..., KitchenServiceProxy kitchenService,
                       ...) {
  ...
  .step()
    .invokeParticipant(kitchenService.create,
                CreateOrderSagaState::makeCreateTicketCommand)
    .onReply(CreateTicketReply.class,
             CreateOrderSagaState::handleCreateTicketReply)
    .withCompensation(kitchenService.cancel,
              CreateOrderSagaState::makeCancelCreateTicketCommand)

  ...
;
```

فراخوانی `invokeParticipant()` تراکنش رو‌به‌جلو را تعریف می‌کند. با فراخوانی `CreateOrderSagaState.makeCreateTicketCommand()`، command message مربوط به `CreateTicket` را می‌سازد و آن را به channel مشخص‌شده در `kitchenService.create` می‌فرستد. فراخوانی `onReply()` تعیین می‌کند هنگام دریافت reply موفق از Kitchen Service، متد `CreateOrderSagaState.handleCreateTicketReply()` فراخوانی شود. این متد `ticketId` برگشتی را در `CreateOrderSagaState` ذخیره می‌کند. فراخوانی `withCompensation()` هم compensating transaction را تعریف می‌کند. با فراخوانی `CreateOrderSagaState.makeCancelCreateTicket()`، command message مربوط به `RejectTicketCommand` ساخته و به channel مشخص‌شده در `kitchenService.create` فرستاده می‌شود.

گام‌های دیگر Saga هم به همین شکل تعریف می‌شوند. `CreateOrderSagaState` هر پیام را می‌سازد و Saga آن را به messaging endpoint تعریف‌شده در `KitchenServiceProxy` می‌فرستد. حالا اول `CreateOrderSagaState` و بعد این proxy را بررسی کنیم.

<!-- source-pdf-page: 168 -->

#### class مربوط به CreateOrderSagaState

class مربوط به `CreateOrderSagaState` در listing بعدی، state یک instance از Saga را نمایش می‌دهد. `OrderService` یک instance از این class می‌سازد و framework مربوط به Eventuate Tram Saga آن را در دیتابیس persist می‌کند. مسئولیت اصلی‌اش ساخت پیام‌هایی است که برای participantها فرستاده می‌شوند.

**Listing ۴.۴ — `CreateOrderSagaState`، state یک instance از Saga را نگه می‌دارد**

```java
public class CreateOrderSagaState {

  private Long orderId;

  private OrderDetails orderDetails;
  private long ticketId;

  public Long getOrderId() {
    return orderId;
  }

  private CreateOrderSagaState() {
  }

  public CreateOrderSagaState(Long orderId, OrderDetails orderDetails) {
    this.orderId = orderId;
    this.orderDetails = orderDetails;
  }

  CreateTicket makeCreateTicketCommand() {
    return new CreateTicket(getOrderDetails().getRestaurantId(),
                  getOrderId(), makeTicketDetails(getOrderDetails()));
  }

  void handleCreateTicketReply(CreateTicketReply reply) {
    logger.debug("getTicketId {}", reply.getTicketId());
    setTicketId(reply.getTicketId());
  }

  CancelCreateTicket makeCancelCreateTicketCommand() {
    return new CancelCreateTicket(getOrderId());
  }
  ...
```

`OrderService`، constructor را برای ساخت `CreateOrderSagaState` فرا می‌خواند. `makeCreateTicketCommand()` یک command message مربوط به `CreateTicket` می‌سازد، `handleCreateTicketReply()` شناسه‌ی `Ticket` تازه‌ساخته‌شده را ذخیره می‌کند و `makeCancelCreateTicketCommand()` یک command message مربوط به `CancelCreateTicket` می‌سازد.

`CreateOrderSaga` برای ساخت command messageها، `CreateOrderSagaState` را فرا می‌خواند. بعد این پیام‌ها را به endpointهای تعریف‌شده در `SagaParticipantProxy` می‌فرستد. بیایید یکی از این classها، یعنی `KitchenServiceProxy`، را ببینیم.

<!-- source-pdf-page: 169 -->

#### class مربوط به KitchenServiceProxy

class مربوط به `KitchenServiceProxy` در listing ۴.۵، endpointهای command message مربوط به Kitchen Service را تعریف می‌کند. سه endpoint وجود دارد:

- **`create`:** ساخت `Ticket`
- **`confirmCreate`:** تأیید ساخت
- **`cancel`:** لغو `Ticket`

هر `CommandEndpoint` نوع command، destination channel مربوط به command message و نوع reply موردانتظار را مشخص می‌کند.

**Listing ۴.۵ — `KitchenServiceProxy`، endpointهای command message مربوط به Kitchen Service را تعریف می‌کند**

```java
public class KitchenServiceProxy {

  public final CommandEndpoint<CreateTicket> create =
        CommandEndpointBuilder
          .forCommand(CreateTicket.class)
          .withChannel(
               KitchenServiceChannels.kitchenServiceChannel)
          .withReply(CreateTicketReply.class)
          .build();

  public final CommandEndpoint<ConfirmCreateTicket> confirmCreate =
        CommandEndpointBuilder
          .forCommand(ConfirmCreateTicket.class)
          .withChannel(
               KitchenServiceChannels.kitchenServiceChannel)
          .withReply(Success.class)
          .build();

  public final CommandEndpoint<CancelCreateTicket> cancel =
        CommandEndpointBuilder
          .forCommand(CancelCreateTicket.class)
          .withChannel(
               KitchenServiceChannels.kitchenServiceChannel)
          .withReply(Success.class)
          .build();

}
```

proxy classهایی مثل `KitchenServiceProxy` الزاماً ضروری نیستند و Saga می‌تواند command message را مستقیم برای participant بفرستد. اما proxy class دو مزیت مهم دارد. اول، endpointهای statically typed تعریف می‌کند و احتمال فرستادن پیام اشتباه به سرویس را کاهش می‌دهد. دوم، API مشخصی برای فراخوانی سرویس است و درک و تست کد را آسان‌تر می‌کند. مثلاً فصل ۱۰ نحوه‌ی نوشتن تست برای `KitchenServiceProxy` را توضیح می‌دهد تا بررسی شود Order Service، Kitchen Service را درست فرا می‌خواند. بدون این proxy نوشتن چنین تست محدودی ممکن نبود.

<!-- source-pdf-page: 170 -->

#### framework مربوط به Eventuate Tram Saga

Eventuate Tram Saga که شکل ۴.۱۲ نشانش می‌دهد، frameworkای برای نوشتن saga orchestratorها و saga participantهاست. این framework از قابلیت‌های transactional messaging در Eventuate Tram استفاده می‌کند که فصل ۳ توضیح داد.

![شکل ۴.۱۲](images/chapter-4/figure-4-12.png)

**شکل ۴.۱۲ — Eventuate Tram Saga، frameworkای برای نوشتن saga orchestratorها و saga participantهاست.**

بخش saga orchestration پیچیده‌ترین قسمت framework است. `SimpleSaga` را به‌عنوان interface پایه‌ی Sagaها و class مربوط به `SagaManager` را برای ساخت و مدیریت instanceهای Saga فراهم می‌کند. `SagaManager`، persist کردن Saga، فرستادن command messageهای تولیدشده، subscribe شدن در reply messageها و فراخوانی Saga برای رسیدگی به replyها را مدیریت می‌کند. شکل ۴.۱۳ ترتیب eventها را هنگام ساخت Saga به‌دست `OrderService` نشان می‌دهد:

1. `OrderService`، `CreateOrderSagaState` را می‌سازد.
2. با فراخوانی `SagaManager` یک instance از Saga می‌سازد.
3. `SagaManager` اولین گام تعریف Saga را اجرا می‌کند.
4. `CreateOrderSagaState` برای تولید command message فراخوانی می‌شود.

<!-- source-pdf-page: 171 -->

![شکل ۴.۱۳](images/chapter-4/figure-4-13.png)

**شکل ۴.۱۳ — ترتیب eventها وقتی `OrderService` یک instance از Create Order Saga می‌سازد**

5. `SagaManager`، command message را برای saga participant یعنی Consumer Service می‌فرستد.
6. `SagaManager`، instance مربوط به Saga را در دیتابیس ذخیره می‌کند.

شکل ۴.۱۴ ترتیب eventها را وقتی نشان می‌دهد که `SagaManager` از Consumer Service یک reply دریافت می‌کند.

![شکل ۴.۱۴](images/chapter-4/figure-4-14.png)

**شکل ۴.۱۴ — ترتیب eventها وقتی `SagaManager` از یک saga participant، reply message دریافت می‌کند**

ترتیب eventها چنین است:

1. Eventuate Tram، `SagaManager` را با reply مربوط به Consumer Service فرا می‌خواند.
2. `SagaManager`، instance مربوط به Saga را از دیتابیس بازیابی می‌کند.
3. `SagaManager`، گام بعدی تعریف Saga را اجرا می‌کند.

<!-- source-pdf-page: 172 -->

4. `CreateOrderSagaState` برای تولید command message فراخوانی می‌شود.
5. `SagaManager`، command message را برای saga participant مشخص‌شده یعنی Kitchen Service می‌فرستد.
6. `SagaManager`، instance به‌روزشده‌ی Saga را در دیتابیس ذخیره می‌کند.

اگر saga participant دچار failure شود، `SagaManager`، compensating transactionها را به‌ترتیب معکوس اجرا می‌کند.

بخش دیگر framework مربوط به Eventuate Tram Saga، package مربوط به saga participant است. این package، classهای `SagaCommandHandlersBuilder` و `SagaCommandDispatcher` را برای نوشتن participantها فراهم می‌کند. این classها command messageها را به handler methodهایی هدایت می‌کنند که منطق کسب‌وکار participant را فرا می‌خوانند و reply message می‌سازند. حالا ببینیم Order Service چطور از این classها استفاده می‌کند.

### ۴.۴.۳ class مربوط به OrderCommandHandlers

Order Service در Sagaهای خودش participant است. مثلاً `CreateOrderSaga`، Order Service را فرا می‌خواند تا یک `Order` را تأیید یا رد کند. class مربوط به `OrderCommandHandlers` که شکل ۴.۱۵ نشان می‌دهد، handler methodهای command messageهای ارسالی این Sagaها را تعریف می‌کند.

هر handler method برای update کردن `Order`، `OrderService` را فرا می‌خواند و یک reply message می‌سازد. class مربوط به `SagaCommandDispatcher`، command messageها را به handler method مناسب هدایت می‌کند و reply را می‌فرستد.

![شکل ۴.۱۵](images/chapter-4/figure-4-15.png)

**شکل ۴.۱۵ — `OrderCommandHandlers`، command handlerهای فرمان‌هایی را پیاده می‌کند که Sagaهای مختلف Order Service می‌فرستند.**

<!-- source-pdf-page: 173 -->

listing بعدی class مربوط به `OrderCommandHandlers` را نشان می‌دهد. متد `commandHandlers()`، نوع command messageها را به handler methodها نگاشت می‌کند. هر handler method یک command message را به‌عنوان پارامتر می‌گیرد، `OrderService` را فرا می‌خواند و یک reply message برمی‌گرداند.

**Listing ۴.۶ — command handlerهای Order Service**

```java
public class OrderCommandHandlers {

  @Autowired
  private OrderService orderService;

  public CommandHandlers commandHandlers() {
    return SagaCommandHandlersBuilder
         .fromChannel("orderService")
         .onMessage(ApproveOrderCommand.class, this::approveOrder)
         .onMessage(RejectOrderCommand.class, this::rejectOrder)
         ...
         .build();
  }

  public Message approveOrder(CommandMessage<ApproveOrderCommand> cm) {
    long orderId = cm.getCommand().getOrderId();
    orderService.approveOrder(orderId);

    return withSuccess();
  }

  public Message rejectOrder(CommandMessage<RejectOrderCommand> cm) {
    long orderId = cm.getCommand().getOrderId();
    orderService.rejectOrder(orderId);

    return withSuccess();
  }
```

`commandHandlers()` هر command message را به handler method مناسب هدایت می‌کند. متد `approveOrder()` وضعیت `Order` را به authorizeشده و `rejectOrder()` وضعیت آن را به ردشده تغییر می‌دهد. هر دو یک پیام موفقیت عمومی برمی‌گردانند. متدهای `approveOrder()` و `rejectOrder()` با فراخوانی `OrderService`، `Order` مشخص‌شده را update می‌کنند. سرویس‌های participant دیگر هم command handler classهای مشابهی دارند که domain objectهایشان را update می‌کنند.

### ۴.۴.۴ class مربوط به OrderServiceConfiguration

Order Service از Spring Framework استفاده می‌کند. listing بعدی بخشی از class مربوط به `OrderServiceConfiguration` است؛ یک class با annotation مربوط به `@Configuration` که Spring beanها را instantiate و به هم متصل می‌کند.

**Listing ۴.۷ — `OrderServiceConfiguration` یک class با annotation مربوط به `@Configuration` است که Spring beanهای Order Service را تعریف می‌کند**

```java
@Configuration
public class OrderServiceConfiguration {

  @Bean
  public OrderService orderService(RestaurantRepository restaurantRepository,
```

<!-- source-pdf-page: 174 -->

```java
                                   ...
                                   SagaManager<CreateOrderSagaState>
                                           createOrderSagaManager,
                                   ...) {
    return new OrderService(restaurantRepository,
                            ...
                            createOrderSagaManager
                            ...);
  }

  @Bean
  public SagaManager<CreateOrderSagaState> createOrderSagaManager(
                                      CreateOrderSaga saga) {
    return new SagaManagerImpl<>(saga);
  }

  @Bean
  public CreateOrderSaga createOrderSaga(OrderServiceProxy orderService,
                                         ConsumerServiceProxy consumerService,
                                         ...) {
    return new CreateOrderSaga(orderService, consumerService, ...);
  }

  @Bean
  public OrderCommandHandlers orderCommandHandlers() {
    return new OrderCommandHandlers();
  }

  @Bean
  public SagaCommandDispatcher orderCommandHandlersDispatcher(
                                  OrderCommandHandlers orderCommandHandlers) {
    return new SagaCommandDispatcher("orderService",
                                     orderCommandHandlers.commandHandlers());
  }

  @Bean
  public KitchenServiceProxy kitchenServiceProxy() {
    return new KitchenServiceProxy();
  }

  @Bean
  public OrderServiceProxy orderServiceProxy() {
    return new OrderServiceProxy();
  }

  ...
}
```

این class چندین Spring bean از جمله `orderService`، `createOrderSagaManager`، `createOrderSaga`، `orderCommandHandlers` و `orderCommandHandlersDispatcher` را تعریف می‌کند. Spring beanهای proxy classهای مختلف از جمله `kitchenServiceProxy` و `orderServiceProxy` را هم تعریف می‌کند.

<!-- source-pdf-page: 175 -->

`CreateOrderSaga` فقط یکی از Sagaهای متعدد Order Service است. خیلی از system operationهای دیگرش هم از Saga استفاده می‌کنند. مثلاً operation مربوط به `cancelOrder()` از Cancel Order Saga و operation مربوط به `reviseOrder()` از Revise Order Saga استفاده می‌کند. در نتیجه با اینکه خیلی از سرویس‌ها API خارجی با protocol هم‌زمانی مثل REST یا gRPC دارند، بخش بزرگی از ارتباط میان سرویس‌ها با asynchronous messaging انجام می‌شود.

همان‌طور که می‌بینید مدیریت تراکنش و بعضی جنبه‌های طراحی منطق کسب‌وکار در معماری میکروسرویس کاملاً متفاوت است. خوشبختانه saga orchestratorها معمولاً state machineهای نسبتاً ساده‌ای‌اند و می‌توانید با یک saga framework کد را ساده‌تر کنید. بااین‌حال مدیریت تراکنش قطعاً از معماری مونولیت پیچیده‌تر است، اما معمولاً این هزینه در برابر مزایای چشمگیر میکروسرویس ناچیز است.

## خلاصه

- بعضی system operationها باید دیتایی را update کنند که میان چند سرویس پخش شده است. distributed transactionهای سنتی مبتنی بر XA/2PC برای اپلیکیشن‌های مدرن مناسب نیستند. راه بهتر استفاده از الگوی Saga است. Saga دنباله‌ای از local transactionهاست که با messaging هماهنگ می‌شوند. هر local transaction دیتای یک سرویس را update می‌کند. چون هرکدام تغییرهایش را commit می‌کند، اگر Saga به‌دلیل نقض یک قانون کسب‌وکار مجبور به rollback شود، باید compensating transactionهایی اجرا کند که تغییرها را صریحاً خنثی کنند.
- برای هماهنگ کردن گام‌های Saga می‌توانید از choreography یا orchestration استفاده کنید. در Saga مبتنی بر choreography، local transaction eventهایی منتشر می‌کند که participantهای دیگر را برای اجرای local transaction راه می‌اندازند. در Saga مبتنی بر orchestration، saga orchestrator مرکزی برای participantها command message می‌فرستد و از آن‌ها می‌خواهد local transaction اجرا کنند. مدل کردن saga orchestrator به شکل state machine، توسعه و تست را ساده‌تر می‌کند. Sagaهای ساده می‌توانند از choreography استفاده کنند، اما orchestration معمولاً برای Sagaهای پیچیده بهتر است.
- طراحی منطق کسب‌وکار مبتنی بر Saga می‌تواند دشوار باشد، چون برخلاف تراکنش‌های ACID، Sagaها از هم isolated نیستند. اغلب باید از countermeasureها استفاده کنید؛ استراتژی‌های طراحی‌ای که جلوی anomalyهای هم‌زمانی ناشی از مدل تراکنش ACD را می‌گیرند. حتی ممکن است اپلیکیشن برای ساده‌سازی منطق کسب‌وکار به locking نیاز پیدا کند، هرچند این کار خطر deadlock را به همراه دارد.
