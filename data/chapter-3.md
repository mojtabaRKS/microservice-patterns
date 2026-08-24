# فصل سه: ارتباط بین‌پردازشی در معماری میکروسرویس

<!-- source-pdf-page: 95 -->

## در این فصل می‌خوانید

- به‌کارگیری الگوهای ارتباطی Remote procedure invocation، Circuit breaker، Client-side discovery، Self registration، Server-side discovery، Third party registration، Asynchronous messaging، Transactional outbox، Transaction log tailing و Polling publisher
- اهمیت ارتباط بین‌پردازشی در معماری میکروسرویس
- تعریف و تکامل APIها
- گزینه‌های مختلف ارتباط بین‌پردازشی و trade-offهایشان
- مزیت سرویس‌هایی که با asynchronous messaging ارتباط برقرار می‌کنند
- ارسال قابل‌اعتماد پیام در قالب بخشی از تراکنش دیتابیس

مری و تیمش، مثل بیشتر توسعه‌دهندگان، تا حدی با سازوکارهای ارتباط بین‌پردازشی یا IPC آشنا بودند. اپلیکیشن FTGO یک REST API دارد که اپ‌های موبایل و JavaScript سمت مرورگر از آن استفاده می‌کنند. این اپلیکیشن از سرویس‌های ابری مختلفی هم استفاده می‌کند؛

<!-- source-pdf-page: 96 -->

مثلاً سرویس پیام‌رسانی Twilio و سرویس پرداخت Stripe. اما در اپلیکیشن مونولیتی مثل FTGO، moduleها با فراخوانی method یا function در سطح زبان برنامه‌نویسی یکدیگر را صدا می‌زنند. توسعه‌دهندگان FTGO معمولاً لازم نیست به IPC فکر کنند، مگر وقتی روی REST API یا moduleهایی کار می‌کنند که با سرویس‌های ابری یکپارچه می‌شوند.

در مقابل، همان‌طور که در فصل ۲ دیدید، معماری میکروسرویس اپلیکیشن را به‌شکل مجموعه‌ای از سرویس‌ها سازمان می‌دهد. این سرویس‌ها اغلب برای رسیدگی به یک درخواست باید با هم همکاری کنند. چون instanceهای سرویس معمولاً processهایی هستند که روی چند ماشین اجرا می‌شوند، ناچارند با IPC تعامل کنند. نقش IPC در معماری میکروسرویس بسیار مهم‌تر از اپلیکیشن مونولیت است. در نتیجه، وقتی مری و بقیه‌ی توسعه‌دهندگان FTGO اپلیکیشنشان را به میکروسرویس‌ها مهاجرت می‌دهند، باید زمان بسیار بیشتری صرف فکر کردن به IPC کنند.

سازوکار IPC کم نداریم. امروز انتخاب مد روز REST با JSON است؛ اما باید یادتان باشد هیچ گلوله‌ی نقره‌ای وجود ندارد و باید گزینه‌ها را با دقت بسنجید. این فصل گزینه‌های مختلف IPC، از جمله REST و messaging، را بررسی می‌کند و درباره‌ی trade-offهایشان حرف می‌زند.

انتخاب سازوکار IPC تصمیم معماری مهمی است و می‌تواند روی availability اپلیکیشن اثر بگذارد. از آن مهم‌تر، همان‌طور که در این فصل و فصل بعد توضیح می‌دهم، IPC حتی با مدیریت تراکنش هم تلاقی دارد. من معماری‌ای را ترجیح می‌دهم که از سرویس‌های loosely coupled تشکیل شده و این سرویس‌ها با asynchronous messaging با هم ارتباط دارند. protocolهای synchronous مثل REST بیشتر برای ارتباط با اپلیکیشن‌های دیگر به کار می‌روند.

فصل را با نمایی کلی از ارتباط بین‌پردازشی در معماری میکروسرویس شروع می‌کنم. بعد IPC مبتنی بر remote procedure invocation را توضیح می‌دهم که REST محبوب‌ترین نمونه‌ی آن است. موضوعات مهمی مثل service discovery و نحوه‌ی رسیدگی به partial failure را پوشش می‌دهم. سپس سراغ IPC مبتنی بر asynchronous messaging می‌روم. درباره‌ی scale کردن consumerها با حفظ ترتیب پیام‌ها، مدیریت درست پیام‌های تکراری و transactional messaging هم حرف می‌زنم. در پایان، مفهوم سرویس‌های خودبسنده را بررسی می‌کنم؛ سرویس‌هایی که برای بهبود availability، درخواست‌های synchronous را بدون ارتباط با سرویس‌های دیگر رسیدگی می‌کنند.

## ۳.۱ نمای کلی ارتباط بین‌پردازشی در معماری میکروسرویس

تکنولوژی‌های IPC فراوانی برای انتخاب وجود دارند. سرویس‌ها می‌توانند از سازوکارهای ارتباط synchronous مبتنی بر request/response، مثل REST مبتنی بر HTTP یا gRPC، استفاده کنند. گزینه‌ی دیگر سازوکارهای ارتباط asynchronous و مبتنی بر پیام مثل AMQP یا STOMP است. formatهای پیام هم متنوع‌اند. سرویس‌ها می‌توانند از formatهای متنی و خوانا برای انسان مثل JSON یا XML استفاده کنند یا سراغ format باینری کارآمدتری مثل Avro یا Protocol Buffers بروند.

پیش از ورود به جزئیات تکنولوژی‌های خاص، می‌خواهم چند مسئله‌ی طراحی را مطرح کنم که باید در نظر بگیرید. این بخش را با interaction styleها شروع می‌کنم؛ روشی مستقل از تکنولوژی برای توصیف نحوه‌ی تعامل client و سرویس.

<!-- source-pdf-page: 97 -->

بعد درباره‌ی اهمیت تعریف دقیق APIها در معماری میکروسرویس، از جمله مفهوم طراحی API-first، حرف می‌زنم. سپس به موضوع مهم تکامل API و گزینه‌های مختلف format پیام می‌پردازم؛ انتخابی که می‌تواند آسانی تکامل API را تعیین کند. اول interaction styleها را بررسی کنیم.

### ۳.۱.۱ interaction styleها

بهتر است پیش از انتخاب سازوکار IPC برای API یک سرویس، ابتدا به سبک تعامل آن سرویس و clientهایش فکر کنید. این کار کمک می‌کند روی نیازمندی‌ها متمرکز بمانید و در جزئیات یک تکنولوژی خاص IPC گیر نکنید. همچنین همان‌طور که در بخش ۳.۴ می‌بینید، انتخاب interaction style روی availability اپلیکیشن اثر می‌گذارد و چنان‌که در فصل‌های ۹ و ۱۰ خواهید دید، به انتخاب استراتژی مناسب integration testing هم کمک می‌کند.

interaction styleهای client و سرویس متنوع‌اند و، همان‌طور که جدول ۳.۱ نشان می‌دهد، می‌توان آن‌ها را در دو بُعد دسته‌بندی کرد. بُعد اول one-to-one یا one-to-many بودن تعامل است:

- **one-to-one:** هر درخواست client را دقیقاً یک سرویس پردازش می‌کند.
- **one-to-many:** هر درخواست را چند سرویس پردازش می‌کنند.

بُعد دوم synchronous یا asynchronous بودن تعامل است:

- **Synchronous:** client انتظار دارد سرویس به‌موقع پاسخ دهد و شاید هنگام انتظار block شود.
- **Asynchronous:** client block نمی‌شود و پاسخ احتمالی لزوماً بلافاصله فرستاده نمی‌شود.

**جدول ۳.۱ — interaction styleهای مختلف را می‌توان در دو بُعد one-to-one در برابر one-to-many و synchronous در برابر asynchronous دسته‌بندی کرد.**

|  | one-to-one | one-to-many |
|---|---|---|
| **Synchronous** | Request/response | — |
| **Asynchronous** | Asynchronous request/response؛ One-way notifications | Publish/subscribe؛ Publish/async responses |

انواع تعامل one-to-one از این قرارند:

- **Request/response:** client سرویس درخواستی برای سرویس می‌فرستد و منتظر پاسخ می‌ماند. client انتظار دارد پاسخ به‌موقع برسد و شاید هنگام انتظار block شود. این interaction style معمولاً به tightly coupled شدن سرویس‌ها منجر می‌شود.
- **Asynchronous request/response:** client سرویس درخواستی می‌فرستد و سرویس به‌صورت asynchronous پاسخ می‌دهد. client هنگام انتظار block نمی‌شود، چون ممکن است سرویس تا مدت زیادی پاسخ را نفرستد.

<!-- source-pdf-page: 98 -->

- **One-way notifications:** client سرویس درخواستی برای سرویس می‌فرستد، اما نه انتظاری برای پاسخ وجود دارد و نه پاسخی ارسال می‌شود.

مهم است یادتان باشد interaction style از نوع synchronous request/response تا حد زیادی از تکنولوژی IPC مستقل است. مثلاً یک سرویس می‌تواند با REST یا messaging و به سبک request/response با سرویس دیگری تعامل کند. حتی اگر دو سرویس از طریق message broker ارتباط داشته باشند، ممکن است سرویس client تا رسیدن پاسخ block بماند؛ پس messaging لزوماً به این معنا نیست که آن‌ها loosely coupled هستند. هنگام بررسی اثر ارتباط بین سرویس‌ها بر availability دوباره به این موضوع برمی‌گردم.

انواع تعامل one-to-many عبارت‌اند از:

- **Publish/subscribe:** یک client پیام notificationای منتشر می‌کند که صفر یا چند سرویس علاقه‌مند آن را مصرف می‌کنند.
- **Publish/async responses:** یک client پیام requestای منتشر می‌کند و مدتی مشخص منتظر پاسخ سرویس‌های علاقه‌مند می‌ماند.

هر سرویس معمولاً ترکیبی از این interaction styleها را به کار می‌گیرد. بسیاری از سرویس‌های اپلیکیشن FTGO برای operationهایشان هم API synchronous دارند و هم asynchronous، و بسیاری از آن‌ها event هم منتشر می‌کنند.

حالا ببینیم API یک سرویس را چطور تعریف کنیم.

### ۳.۱.۲ تعریف APIها در معماری میکروسرویس

APIها یا interfaceها در مرکز توسعه‌ی نرم‌افزار قرار دارند. هر اپلیکیشن از moduleهایی تشکیل شده و هر module interfaceای دارد که مجموعه operationهای قابل فراخوانی توسط clientهایش را تعریف می‌کند. یک interface خوش‌طراحی، کارکرد مفید را در معرض استفاده می‌گذارد و پیاده‌سازی را پنهان می‌کند؛ در نتیجه پیاده‌سازی می‌تواند بدون اثر گذاشتن بر clientها تغییر کند.

در اپلیکیشن مونولیت، interface معمولاً با ساختاری در زبان برنامه‌نویسی، مثل Java interface، مشخص می‌شود. Java interface مجموعه‌ای از methodهای قابل فراخوانی توسط client را تعریف می‌کند و class پیاده‌ساز از client پنهان می‌ماند. علاوه بر این، چون Java زبانی statically typed است، اگر interface به‌شکلی ناسازگار با client تغییر کند، اپلیکیشن compile نمی‌شود.

API و interface در معماری میکروسرویس هم به همان اندازه مهم‌اند. API سرویس قراردادی میان سرویس و clientهایش است. همان‌طور که فصل ۲ توضیح داد، API سرویس از operationهایی که clientها می‌توانند فرا بخوانند و eventهایی که سرویس منتشر می‌کند تشکیل می‌شود. هر operation نام، parameter و return type دارد. هر event هم type و مجموعه‌ای field دارد و، چنان‌که در بخش ۳.۳ می‌بینید، روی یک message channel منتشر می‌شود.

چالش اینجاست که API سرویس با یک ساختار ساده در زبان برنامه‌نویسی تعریف نمی‌شود. بنا بر تعریف، سرویس و clientهایش با هم compile نمی‌شوند. اگر نسخه‌ی تازه‌ای از سرویس با API ناسازگار deploy شود، خطای compilation نمی‌گیرید؛ در عوض، در runtime با failure روبه‌رو می‌شوید.

<!-- source-pdf-page: 99 -->

هر سازوکار IPCای که انتخاب کنید، باید API سرویس را با نوعی interface definition language یا IDL به‌دقت تعریف کنید. دلایل خوبی هم برای استفاده از رویکرد API-first وجود دارد. ابتدا تعریف interface را می‌نویسید، سپس آن را با توسعه‌دهندگان client مرور می‌کنید و فقط بعد از چند دور اصلاح تعریف API، سرویس را پیاده می‌کنید. این طراحی از پیش، احتمال ساختن سرویسی را که واقعاً نیاز clientهایش را برآورده کند افزایش می‌دهد.

> **طراحی API-first ضروری است**
>
> حتی در پروژه‌های کوچک هم دیده‌ام که ناهماهنگی componentها روی API دردسر درست می‌کند. مثلاً در پروژه‌ای، هم توسعه‌دهنده‌ی backend با Java و هم توسعه‌دهنده‌ی frontend با AngularJS گفتند کارشان تمام شده است؛ اما اپلیکیشن کار نمی‌کرد. REST API و WebSocket API مورد استفاده‌ی frontend برای ارتباط با backend درست تعریف نشده بود و در نتیجه دو اپلیکیشن نمی‌توانستند با هم ارتباط برقرار کنند.

ماهیت تعریف API به سازوکار IPC بستگی دارد. در messaging، API از message channelها، typeهای پیام و format پیام‌ها تشکیل می‌شود. در HTTP، API شامل URLها، فعل‌های HTTP و format درخواست و پاسخ است. جلوتر در همین فصل روش تعریف APIها را توضیح می‌دهم.

API سرویس به‌ندرت برای همیشه ثابت می‌ماند و احتمالاً با گذشت زمان تکامل پیدا می‌کند. بیایید روش این کار و چالش‌هایش را بررسی کنیم.

### ۳.۱.۳ تکامل APIها

APIها با اضافه شدن featureهای جدید، تغییر featureهای فعلی و شاید حذف featureهای قدیمی، ناگزیر تغییر می‌کنند. در اپلیکیشن مونولیت، تغییر API و به‌روزرسانی همه‌ی callerها نسبتاً سرراست است. اگر از زبان statically typed استفاده کنید، compiler با ارائه‌ی فهرست خطاهای compilation به شما کمک می‌کند. تنها چالش شاید دامنه‌ی تغییر باشد؛ تغییر APIای که در جاهای زیادی استفاده شده می‌تواند زمان زیادی ببرد.

در اپلیکیشن مبتنی بر میکروسرویس، تغییر API سرویس بسیار دشوارتر است. clientهای یک سرویس، سرویس‌های دیگری هستند که اغلب تیم‌های دیگر توسعه‌شان می‌دهند. حتی ممکن است clientها اپلیکیشن‌هایی بیرون از سازمان باشند. معمولاً نمی‌توانید همه‌ی clientها را مجبور کنید هم‌زمان با سرویس upgrade شوند. از طرف دیگر، چون اپلیکیشن‌های مدرن معمولاً برای maintenance هیچ‌وقت خاموش نمی‌شوند، سرویس را به‌صورت rolling upgrade به‌روزرسانی می‌کنید و برای مدتی نسخه‌های قدیم و جدید آن هم‌زمان اجرا می‌شوند.

باید برای برخورد با این چالش‌ها استراتژی داشته باشید. نحوه‌ی مدیریت تغییر API به ماهیت آن تغییر بستگی دارد.

<!-- source-pdf-page: 100 -->

#### استفاده از Semantic Versioning

مشخصات [Semantic Versioning](http://semver.org) راهنمای مفیدی برای versioning کردن APIهاست. این مشخصات مجموعه‌ای از قواعد برای استفاده و افزایش شماره نسخه تعریف می‌کند. Semantic Versioning ابتدا برای versioning بسته‌های نرم‌افزاری طراحی شد، اما می‌توانید آن را برای APIهای یک سیستم توزیع‌شده هم به کار ببرید.

طبق Semantic Versioning یا Semver، شماره نسخه سه بخش دارد: `MAJOR.MINOR.PATCH`. هر بخش را در این شرایط افزایش می‌دهید:

- **MAJOR:** وقتی تغییری ناسازگار در API ایجاد می‌کنید.
- **MINOR:** وقتی بهبود backward-compatible به API اضافه می‌کنید.
- **PATCH:** وقتی bug fix سازگار با نسخه‌های قبلی انجام می‌دهید.

در API چند جا می‌توانید از شماره نسخه استفاده کنید. در REST API، همان‌طور که پایین‌تر می‌بینید، major version می‌تواند اولین بخش مسیر URL باشد. در سرویس مبتنی بر messaging هم می‌توانید شماره نسخه را داخل پیام‌های منتشرشده بگذارید. هدف این است که APIها درست version شوند و به‌شکلی کنترل‌شده تکامل پیدا کنند. حالا نحوه‌ی مدیریت تغییرهای minor و major را ببینیم.

#### ایجاد تغییرهای minor و backward-compatible

در حالت ایدئال باید فقط تغییرهای backward-compatible ایجاد کنید؛ یعنی تغییرهای افزایشی در API:

- اضافه کردن attributeهای optional به request
- اضافه کردن attribute به response
- اضافه کردن operationهای تازه

اگر فقط چنین تغییرهایی بدهید، clientهای قدیمی با سرویس‌های جدید کار می‌کنند؛ البته به شرط رعایت Robustness principle: «در کاری که انجام می‌دهی محافظه‌کار باش و در چیزی که از دیگران می‌پذیری انعطاف‌پذیر.» سرویس‌ها باید برای attributeهای حذف‌شده از request مقدار پیش‌فرض فراهم کنند و clientها هم attributeهای اضافه در response را نادیده بگیرند. برای بی‌دردسر بودن این فرایند، client و سرویس باید از format درخواست و پاسخی استفاده کنند که Robustness principle را پشتیبانی کند. کمی بعد توضیح می‌دهم چرا formatهای متنی مثل JSON و XML معمولاً تکامل API را آسان‌تر می‌کنند.

#### ایجاد تغییرهای major و ناسازگار

گاهی ناچارید تغییرهای major و ناسازگار در API بدهید. چون نمی‌توانید clientها را مجبور به upgrade فوری کنید، سرویس باید برای مدتی نسخه‌های قدیم و جدید API را هم‌زمان پشتیبانی کند. در سازوکار IPC مبتنی بر HTTP مثل REST، یک روش این است که major version را داخل URL بگذارید؛ مثلاً مسیرهای نسخه‌ی ۱ با `/v1/...` و مسیرهای نسخه‌ی ۲ با `/v2/...` شروع شوند.

<!-- source-pdf-page: 101 -->

گزینه‌ی دیگر استفاده از سازوکار content negotiation در HTTP و قرار دادن شماره نسخه در MIME type است. مثلاً client برای درخواست نسخه‌ی 1.x از یک Order چنین درخواستی می‌فرستد:

```http
GET /orders/xyz HTTP/1.1
Accept: application/vnd.example.resource+json; version=1
...
```

این request به Order Service می‌گوید client انتظار response از نسخه‌ی 1.x را دارد.

برای پشتیبانی از چند نسخه‌ی API، adapterهای سرویس که APIها را پیاده می‌کنند باید منطقی برای ترجمه میان نسخه‌های قدیم و جدید داشته باشند. همچنین چنان‌که در فصل ۸ می‌بینید، API gateway تقریباً حتماً از APIهای versioned استفاده می‌کند و شاید مجبور باشد نسخه‌های قدیمی متعددی را پشتیبانی کند.

حالا سراغ format پیام برویم؛ انتخابی که می‌تواند آسانی تکامل API را تحت تأثیر قرار دهد.

### ۳.۱.۴ format پیام‌ها

جوهره‌ی IPC تبادل پیام است. پیام‌ها معمولاً حاوی دیتا هستند، پس format آن دیتا تصمیم طراحی مهمی است. انتخاب format پیام می‌تواند روی کارایی IPC، کاربردپذیری API و قابلیت تکاملش اثر بگذارد. اگر از سیستم messaging یا protocolهایی مثل HTTP استفاده کنید، format پیام را خودتان انتخاب می‌کنید. بعضی سازوکارهای IPC، مثل gRPC که به‌زودی می‌بینید، format پیام را تعیین می‌کنند. در هر حالت، استفاده از format پیام cross-language ضروری است. حتی اگر امروز همه‌ی میکروسرویس‌ها را با یک زبان می‌نویسید، احتمالاً در آینده زبان‌های دیگری هم وارد می‌شوند؛ بنابراین مثلاً نباید از Java serialization استفاده کنید.

format پیام دو دسته‌ی اصلی دارد: متنی و باینری. هرکدام را جداگانه بررسی کنیم.

#### formatهای متنی پیام

دسته‌ی اول formatهای متنی مثل JSON و XML هستند. مزیتشان این است که هم برای انسان خوانا هستند و هم self-describing. پیام JSON مجموعه‌ای از propertyهای نام‌دار است و پیام XML عملاً مجموعه‌ای از elementها و valueهای نام‌دار. این ساختار به consumer اجازه می‌دهد valueهای موردنیازش را بردارد و بقیه را نادیده بگیرد. در نتیجه بسیاری از تغییرهای schema پیام می‌توانند به‌سادگی backward-compatible باشند.

ساختار documentهای XML با XML schema مشخص می‌شود. جامعه‌ی توسعه‌دهندگان به‌مرور متوجه شد JSON هم به سازوکاری مشابه نیاز دارد. یکی از گزینه‌های محبوب، استاندارد [JSON Schema](http://json-schema.org) است. JSON schema نام و type propertyهای پیام و optional یا required بودنشان را تعریف می‌کند. این schema علاوه بر مستندسازی مفید، می‌تواند برای validate کردن پیام‌های ورودی هم استفاده شود.

ضعف format متنی این است که پیام‌ها معمولاً، به‌خصوص در XML، پرحجم‌اند. هر پیام علاوه بر valueها باید نام attributeها را هم حمل کند.

<!-- source-pdf-page: 102 -->

مشکل دیگر سربار parse کردن متن است، مخصوصاً وقتی پیام‌ها بزرگ باشند. بنابراین اگر کارایی و performance مهم‌اند، شاید بهتر باشد format باینری را در نظر بگیرید.

#### formatهای باینری پیام

formatهای باینری مختلفی وجود دارند. Protocol Buffers و Avro از گزینه‌های محبوب‌اند. هردو یک IDL دارای type برای تعریف ساختار پیام ارائه می‌کنند و compiler کد serialize و deserialize کردن پیام‌ها را می‌سازد. به این ترتیب ناچار می‌شوید طراحی سرویس را با رویکرد API-first انجام دهید. اگر client را با زبانی statically typed بنویسید، compiler حتی درست استفاده کردنش از API را بررسی می‌کند.

یکی از تفاوت‌های این دو format آن است که Protocol Buffers از fieldهای tagشده استفاده می‌کند، درحالی‌که consumer در Avro برای تفسیر پیام باید schema را بداند. به همین دلیل مدیریت تکامل API با Protocol Buffers آسان‌تر از Avro است.

حالا که format پیام‌ها را دیدیم، سراغ سازوکارهای مشخص IPC برای جابه‌جایی آن‌ها می‌رویم و با الگوی Remote procedure invocation یا RPI شروع می‌کنیم.

## ۳.۲ ارتباط با الگوی synchronous Remote procedure invocation

در سازوکار IPC مبتنی بر remote procedure invocation، client درخواستی برای سرویس می‌فرستد، سرویس آن را پردازش می‌کند و پاسخ را برمی‌گرداند. بعضی clientها شاید در انتظار پاسخ block شوند و بعضی دیگر معماری reactive و non-blocking داشته باشند. اما برخلاف messaging، client فرض می‌کند پاسخ به‌موقع می‌رسد.

شکل ۳.۱ نحوه‌ی کار RPI را نشان می‌دهد. منطق کسب‌وکار client یک proxy interface را فرا می‌خواند که class مربوط به RPI proxy adapter آن را پیاده کرده است. RPI proxy درخواستی برای سرویس می‌فرستد. class مربوط به RPI server adapter درخواست را دریافت می‌کند، منطق کسب‌وکار سرویس را از راه interface فرا می‌خواند و پاسخ را به RPI proxy برمی‌گرداند. proxy هم نتیجه را به منطق کسب‌وکار client تحویل می‌دهد.

> **Pattern: Remote procedure invocation**
>
> client با یک protocol synchronous و مبتنی بر remote procedure invocation، مثل REST، سرویس را فرا می‌خواند. [شرح الگو](http://microservices.io/patterns/communication-style/messaging.html)

proxy interface معمولاً protocol ارتباطی زیرین را encapsulate می‌کند. protocolهای زیادی برای انتخاب وجود دارند. در این بخش REST و

<!-- source-pdf-page: 103 -->

![شکل ۳.۱](images/chapter-3/figure-3-1.png)

**شکل ۳.۱ —** منطق کسب‌وکار client، interfaceای را فرا می‌خواند که یک class از نوع RPI proxy adapter پیاده‌اش کرده است. class مربوط به RPI proxy درخواستی برای سرویس می‌فرستد و class مربوط به RPI server adapter با فراخوانی منطق کسب‌وکار سرویس به آن درخواست رسیدگی می‌کند.

gRPC را توضیح می‌دهم. همچنین می‌بینید با مدیریت درست partial failure چطور availability سرویس‌ها را بهتر کنید و چرا اپلیکیشن مبتنی بر میکروسرویس که از RPI استفاده می‌کند به سازوکار service discovery نیاز دارد.

اول REST را بررسی کنیم.

### ۳.۲.۱ استفاده از REST

امروز توسعه‌ی APIها به سبک RESTful رایج است. REST سازوکار IPCای است که تقریباً همیشه از HTTP استفاده می‌کند. Roy Fielding، سازنده‌ی REST، آن را چنین تعریف می‌کند:

> REST مجموعه‌ای از محدودیت‌های معماری ارائه می‌کند که وقتی در کنار هم اعمال شوند، بر scalability تعامل componentها، عمومی بودن interfaceها، استقرار مستقل componentها و استفاده از componentهای واسط برای کاهش latency تعامل، enforce کردن security و encapsulate کردن سیستم‌های قدیمی تأکید دارند.

مفهوم کلیدی REST، resource است که معمولاً یک business object مثل Customer یا Product، یا مجموعه‌ای از business objectها را نمایش می‌دهد. REST برای دست‌کاری resourceهایی که با URL مشخص شده‌اند از فعل‌های HTTP استفاده می‌کند. مثلاً request از نوع GET نمایش یک resource را برمی‌گرداند که اغلب documentای با XML یا objectای با JSON است، هرچند می‌توان از formatهای دیگری مثل باینری هم استفاده کرد. POST resource تازه می‌سازد و PUT آن را به‌روزرسانی می‌کند. مثلاً Order Service برای ساختن Order، endpoint به نام `POST /orders` و برای گرفتن Order، endpoint به نام `GET /orders/{orderId}` دارد.

<!-- source-pdf-page: 104 -->

توسعه‌دهندگان زیادی APIهای مبتنی بر HTTP خود را RESTful می‌نامند، اما آن‌طور که Roy Fielding توضیح داده، همه‌ی آن‌ها واقعاً RESTful نیستند. برای فهم دلیلش، مدل بلوغ REST را بررسی کنیم.

#### مدل بلوغ REST

Leonard Richardson ــ که نسبتی با نویسنده ندارد ــ مدل بلوغ مفیدی برای REST تعریف کرده است که این levelها را دارد:

- **Level 0:** clientهای سرویس level 0 با requestهای HTTP POST به تنها URL endpoint آن، سرویس را فرا می‌خوانند. هر request کار موردنظر، هدف آن کار مثل business object، و parameterهای لازم را مشخص می‌کند.
- **Level 1:** سرویس level 1 مفهوم resource را پشتیبانی می‌کند. client برای انجام کاری روی resource، request از نوع POST می‌فرستد که کار و parameterهایش را مشخص می‌کند.
- **Level 2:** سرویس level 2 برای انجام کارها از فعل‌های HTTP استفاده می‌کند: GET برای دریافت، POST برای ساختن و PUT برای به‌روزرسانی. query parameterها و body درخواست، در صورت وجود، parameterهای کار را مشخص می‌کنند. این روش اجازه می‌دهد سرویس از زیرساخت وب، مثلاً caching برای requestهای GET، استفاده کند.
- **Level 3:** طراحی سرویس level 3 بر اصل HATEOAS یا Hypertext As The Engine Of Application State استوار است که نام واقعاً بدی دارد. ایده‌ی اصلی این است که نمایش resource برگردانده‌شده از GET، linkهایی برای انجام کار روی آن resource داشته باشد. مثلاً client می‌تواند با link داخل representation دریافت‌شده از GET، یک order را cancel کند. از مزیت‌های HATEOAS این است که دیگر لازم نیست URLها را در کد client hard-code کنید.

پیشنهاد می‌کنم REST APIهای سازمانتان را مرور کنید و ببینید در کدام level قرار می‌گیرند.

#### مشخص کردن REST APIها

همان‌طور که در بخش ۳.۱ گفتیم، باید APIها را با یک IDL تعریف کنید. برخلاف protocolهای قدیمی‌تر مثل CORBA و SOAP، REST در ابتدا IDL نداشت. خوشبختانه جامعه‌ی توسعه‌دهندگان دوباره ارزش IDL برای RESTful APIها را کشف کرده است. محبوب‌ترین IDL برای REST، [OpenAPI Specification](https://www.openapis.org) است که از پروژه‌ی اوپن‌سورس Swagger تکامل پیدا کرد. Swagger مجموعه‌ای از ابزارها برای توسعه و مستندسازی REST APIهاست و ابزارهایی برای تولید client stub و server skeleton از تعریف interface دارد.

#### چالش دریافت چند resource در یک request

resourceهای REST معمولاً حول business objectهایی مثل Consumer و Order شکل می‌گیرند. بنابراین یکی از مشکلات رایج طراحی REST API این است که چطور client بتواند

<!-- source-pdf-page: 105 -->

چند object مرتبط را با یک request دریافت کند. فرض کنید client از نوع REST بخواهد Order و Consumer آن را بگیرد. REST API خالص دست‌کم به دو request نیاز دارد: یکی برای Order و دیگری برای Consumer. scenario پیچیده‌تر به رفت‌وبرگشت‌های بیشتری نیاز دارد و latency بیش‌ازحد ایجاد می‌کند.

یک راه این است که API اجازه دهد client هنگام گرفتن یک resource، resourceهای مرتبط را هم دریافت کند. مثلاً client می‌تواند Order و Consumer آن را با `GET /orders/order-id-1345?expand=consumer` بگیرد. query parameter، resourceهای مرتبطی را مشخص می‌کند که باید همراه Order برگردند. این رویکرد در بسیاری scenarioها خوب جواب می‌دهد، اما برای scenarioهای پیچیده‌تر اغلب کافی نیست و پیاده‌سازی‌اش هم ممکن است زمان‌بر باشد. همین مسئله محبوبیت تکنولوژی‌های جایگزین API مثل [GraphQL](http://graphql.org) و [Netflix Falcor](http://netflix.github.io/falcor/) را افزایش داده است که برای دریافت کارآمد دیتا طراحی شده‌اند.

#### چالش نگاشت operationها به فعل‌های HTTP

مشکل رایج دیگر در طراحی REST API این است که operation موردنظر روی business object را به کدام فعل HTTP نگاشت کنیم. REST API باید برای update از PUT استفاده کند، اما شاید چند راه برای update کردن order وجود داشته باشد؛ مثل cancel یا revise کردن آن. از طرفی ممکن است update از نوع idempotent نباشد، درحالی‌که استفاده از PUT چنین الزامی دارد. یک راه، تعریف sub-resource برای به‌روزرسانی جنبه‌ای خاص از resource است. مثلاً Order Service برای cancel کردن orderها endpoint به نام `POST /orders/{orderId}/cancel` و برای revise کردنشان endpoint به نام `POST /orders/{orderId}/revise` دارد. راه دیگر این است که فعل را در query parameter مربوط به URL مشخص کنیم. متأسفانه هیچ‌کدام چندان RESTful نیستند.

همین مشکل نگاشت operationها به فعل‌های HTTP باعث محبوبیت جایگزین‌هایی مثل gRPC شده که در بخش ۳.۲.۲ می‌بینیم. اما اول مزایا و معایب REST را بررسی کنیم.

#### مزایا و معایب REST

REST مزایای زیادی دارد:

- ساده و آشناست.
- می‌توانید HTTP API را داخل مرورگر با ابزاری مثل Postman، یا در command line با `curl` تست کنید؛ البته اگر JSON یا format متنی دیگری استفاده شده باشد.
- مستقیماً ارتباط به سبک request/response را پشتیبانی می‌کند.
- HTTP با firewall سازگار است.
- به broker واسط نیاز ندارد و معماری سیستم را ساده‌تر می‌کند.

REST معایبی هم دارد:

- فقط از ارتباط به سبک request/response پشتیبانی می‌کند.
- availability را کاهش می‌دهد. چون client و سرویس مستقیم و بدون واسطی برای buffer کردن پیام‌ها ارتباط دارند، هردو باید در تمام مدت تبادل در حال اجرا باشند.

<!-- source-pdf-page: 106 -->

- clientها باید location یا URL مربوط به instanceهای سرویس را بدانند. همان‌طور که در بخش ۳.۲.۴ می‌بینید، این کار در اپلیکیشن مدرن ساده نیست و client برای پیدا کردن instanceهای سرویس باید از سازوکار service discovery استفاده کند.
- دریافت چند resource در یک request دشوار است.
- گاهی نگاشت چند operation از نوع update به فعل‌های HTTP سخت است.

با وجود این معایب، REST عملاً استاندارد APIها شده است، هرچند چند جایگزین جالب هم وجود دارد. مثلاً GraphQL دریافت منعطف و کارآمد دیتا را پیاده می‌کند. فصل ۸ GraphQL و الگوی API gateway را بررسی می‌کند.

gRPC جایگزین دیگری برای REST است. ببینیم چطور کار می‌کند.

### ۳.۲.۲ استفاده از gRPC

همان‌طور که در بخش قبل گفتیم، یکی از چالش‌های REST این است که HTTP فعل‌های محدودی دارد و طراحی REST API برای چند operation از نوع update همیشه سرراست نیست. تکنولوژی IPCای که این مشکل را ندارد [gRPC](https://grpc.io) است؛ frameworkای برای نوشتن client و serverهای cross-language. gRPC protocolی مبتنی بر پیام باینری است و، همان‌طور که در بحث formatهای باینری گفتیم، شما را وادار می‌کند طراحی سرویس را با رویکرد API-first انجام دهید. APIهای gRPC را با IDL مبتنی بر Protocol Buffers تعریف می‌کنید؛ سازوکار مستقل از زبان گوگل برای serialize کردن دیتای ساخت‌یافته. سپس compiler مربوط به Protocol Buffers، stub سمت client و skeleton سمت server را تولید می‌کند. این compiler می‌تواند برای زبان‌های مختلفی مثل Java، C#، Node.js و Go کد بسازد. client و server با HTTP/2 پیام‌های باینری در format مربوط به Protocol Buffers ردوبدل می‌کنند.

API در gRPC از یک یا چند service و تعریف پیام‌های request/response تشکیل می‌شود. تعریف service شبیه Java interface و مجموعه‌ای از methodهای strongly typed است. gRPC علاوه بر RPC ساده‌ی request/response، streaming RPC را هم پشتیبانی می‌کند. server می‌تواند streamای از پیام‌ها را به client پاسخ دهد یا client streamای از پیام‌ها برای server بفرستد.

gRPC برای format پیام از Protocol Buffers استفاده می‌کند؛ format باینری، فشرده و کارآمدی که قبلاً دیدیم. این format tagشده است: هر field در پیام Protocol Buffers شماره و type code دارد. دریافت‌کننده‌ی پیام fieldهای لازم را استخراج می‌کند و از fieldهای ناشناخته می‌گذرد. بنابراین gRPC اجازه می‌دهد APIها در عین backward-compatible ماندن تکامل پیدا کنند.

Listing ۳.۱ بخشی از gRPC API مربوط به Order Service را نشان می‌دهد. این API چند method، از جمله `createOrder()`، تعریف می‌کند که `CreateOrderRequest` را به‌عنوان parameter می‌گیرد و `CreateOrderReply` برمی‌گرداند.

**Listing ۳.۱ — بخشی از gRPC API مربوط به Order Service**

```protobuf
service OrderService {
  rpc createOrder(CreateOrderRequest) returns (CreateOrderReply) {}
```

<!-- source-pdf-page: 107 -->

```protobuf
  rpc cancelOrder(CancelOrderRequest) returns (CancelOrderReply) {}
  rpc reviseOrder(ReviseOrderRequest) returns (ReviseOrderReply) {}
  ...
}

message CreateOrderRequest {
  int64 restaurantId = 1;
  int64 consumerId = 2;
  repeated LineItem lineItems = 3;
  ...
}

message LineItem {
  string menuItemId = 1;
  int32 quantity = 2;
}

message CreateOrderReply {
  int64 orderId = 1;
}
...
```

`CreateOrderRequest` و `CreateOrderReply` پیام‌های typed هستند. مثلاً پیام `CreateOrderRequest` یک field به نام `restaurantId` با type برابر `int64` دارد که tag آن ۱ است.

gRPC چند مزیت دارد:

- طراحی API با مجموعه‌ای غنی از operationهای update در آن سرراست است.
- سازوکار IPC فشرده و کارآمدی دارد، مخصوصاً هنگام تبادل پیام‌های بزرگ.
- streaming دوطرفه هم ارتباط به سبک RPI و هم به سبک messaging را ممکن می‌کند.
- interoperability میان clientها و سرویس‌هایی را فراهم می‌کند که با زبان‌های متنوع نوشته شده‌اند.

gRPC معایبی هم دارد:

- مصرف API مبتنی بر gRPC برای clientهای JavaScript نسبت به API مبتنی بر REST/JSON به کار بیشتری نیاز دارد.
- firewallهای قدیمی شاید HTTP/2 را پشتیبانی نکنند.

gRPC جایگزین جذابی برای REST است، اما مثل REST سازوکار ارتباط synchronous است و از مشکل partial failure رنج می‌برد. بیایید ببینیم این مشکل چیست و چطور باید مدیریتش کرد.

### ۳.۲.۳ مدیریت partial failure با الگوی Circuit breaker

در distributed systems، هر بار که سرویسی درخواستی synchronous به سرویس دیگری می‌فرستد، خطر همیشگی partial failure وجود دارد. چون client و سرویس processهای جداگانه‌اند، شاید سرویس نتواند به‌موقع پاسخ دهد. ممکن است به‌دلیل failure یا maintenance از دسترس خارج شده باشد، یا زیر بار زیاد به requestها بسیار کند پاسخ دهد.

<!-- source-pdf-page: 108 -->

چون client در انتظار response block شده، ممکن است failure به clientهای آن و همین‌طور زنجیروار به بقیه سرایت کند و outage به وجود بیاورد.

> **Pattern: Circuit breaker**
>
> RPI proxy پس از آنکه تعداد failureهای پیاپی از threshold مشخصی گذشت، برای مدتی معین فراخوانی‌ها را بی‌درنگ رد می‌کند. [شرح الگو](http://microservices.io/patterns/reliability/circuit-breaker.html)

scenario شکل ۳.۲ را در نظر بگیرید که Order Service پاسخ‌گو نیست. client موبایل یک REST request برای API gateway می‌فرستد؛ ورودی اپلیکیشن برای API clientها که در فصل ۸ بررسی می‌شود. API gateway درخواست را به Order Serviceای proxy می‌کند که پاسخ‌گو نیست.

![شکل ۳.۲](images/chapter-3/figure-3-2.png)

**شکل ۳.۲ —** API gateway باید از خودش در برابر سرویس‌هایی مثل Order Service که پاسخ‌گو نیستند محافظت کند.

یک پیاده‌سازی ساده‌لوحانه از `OrderServiceProxy` تا ابد در انتظار response block می‌شود. این کار نه‌تنها تجربه‌ی کاربری بدی می‌سازد، بلکه در بسیاری اپلیکیشن‌ها resource ارزشمندی مثل thread را مصرف می‌کند. در نهایت resourceهای API gateway تمام می‌شوند و دیگر نمی‌تواند به درخواست‌ها رسیدگی کند؛ یعنی کل API از دسترس خارج می‌شود.

باید سرویس‌ها را طوری طراحی کنید که partial failure در سراسر اپلیکیشن زنجیروار پخش نشود. راه‌حل دو بخش دارد:

- RPI proxyهایی مثل `OrderServiceProxy` باید بتوانند سرویس‌های راه‌دوری را که پاسخ‌گو نیستند مدیریت کنند.
- باید تصمیم بگیرید بعد از failure سرویس راه‌دور چطور recovery انجام شود.

اول ببینیم RPI proxy مقاوم را چطور می‌نویسند.

<!-- source-pdf-page: 109 -->

#### توسعه‌ی RPI proxyهای مقاوم

هرگاه سرویسی سرویس دیگری را به‌صورت synchronous فرا می‌خواند، باید با ترکیبی از این سازوکارها از خودش محافظت کند:

- **Network timeout:** هیچ‌وقت تا ابد block نمانید و همیشه هنگام انتظار response از timeout استفاده کنید. timeout تضمین می‌کند resourceها برای همیشه درگیر نشوند.
- **محدود کردن تعداد requestهای outstanding از یک client به سرویس:** برای تعداد requestهای outstanding که client می‌تواند به سرویسی خاص بفرستد سقف تعیین کنید. اگر به سقف رسیده‌اید، requestهای بیشتر احتمالاً بی‌فایده‌اند و باید فوراً failure شوند.
- **الگوی Circuit breaker:** تعداد requestهای موفق و ناموفق را دنبال کنید. اگر نرخ خطا از threshold گذشت، circuit breaker را باز کنید تا تلاش‌های بعدی بلافاصله failure شوند. تعداد زیاد failure نشانه‌ی unavailable بودن سرویس و بی‌فایده بودن requestهای بیشتر است. پس از مدت timeout، client دوباره امتحان می‌کند و در صورت موفقیت circuit breaker را می‌بندد.

Netflix Hystrix یک library اوپن‌سورس است که این الگوها و چند الگوی دیگر را پیاده می‌کند. اگر از JVM استفاده می‌کنید، هنگام پیاده‌سازی RPI proxyها حتماً library مشابهی را در نظر بگیرید. در محیط غیر JVM هم باید سراغ معادل آن بروید؛ مثلاً Polly در جامعه‌ی .NET محبوب است.

#### recovery از سرویس unavailable

استفاده از libraryای مثل Hystrix فقط بخشی از راه‌حل است. باید برای هر مورد جداگانه تصمیم بگیرید سرویس‌ها چطور از یک سرویس راه‌دور که پاسخ‌گو نیست recovery کنند. یک گزینه این است که سرویس صرفاً error به client برگرداند. این رویکرد برای scenario شکل ۳.۲ منطقی است، چون request ساخت Order با failure روبه‌رو شده و API gateway چاره‌ای جز برگرداندن error به client موبایل ندارد.

در scenarioهای دیگر شاید برگرداندن fallback value، مثل مقدار پیش‌فرض یا response ذخیره‌شده در cache، منطقی باشد. فصل ۷ توضیح می‌دهد API gateway چطور می‌تواند query operation به نام `findOrder()` را با الگوی API composition پیاده کند. شکل ۳.۳ نشان می‌دهد پیاده‌سازی endpoint به نام `GET /orders/{orderId}` چند سرویس، از جمله Order Service، Kitchen Service و Delivery Service، را فرا می‌خواند و نتایج را ترکیب می‌کند.

احتمالاً دیتای همه‌ی سرویس‌ها برای client به یک اندازه مهم نیست. دیتای Order Service ضروری است؛ اگر این سرویس unavailable باشد، API gateway باید نسخه‌ی cacheشده‌ی دیتا یا error برگرداند. دیتای سرویس‌های دیگر اهمیت کمتری دارد. مثلاً client حتی اگر وضعیت delivery در دسترس نباشد باز می‌تواند اطلاعات مفیدی به کاربر نشان دهد. اگر Delivery Service unavailable باشد،

<!-- source-pdf-page: 110 -->

![شکل ۳.۳](images/chapter-3/figure-3-3.png)

**شکل ۳.۳ —** API gateway با API composition، endpoint به نام `GET /orders/{orderId}` را پیاده می‌کند. چند سرویس را فرا می‌خواند، responseهایشان را aggregate می‌کند و response را به اپ موبایل می‌فرستد. کد endpoint باید برای failure هر سرویس فراخوانی‌شده استراتژی داشته باشد.

API gateway باید نسخه‌ی cacheشده‌ی دیتای آن را برگرداند یا کلاً آن دیتا را از response حذف کند.

طراحی سرویس‌ها برای مدیریت partial failure ضروری است، اما هنگام استفاده از RPI مشکل دیگری هم دارید: برای اینکه یک سرویس با RPI سرویس دیگری را فرا بخواند، باید network location یکی از instanceهای آن را بداند. در ظاهر ساده است، اما در عمل چالش‌برانگیز است و باید از سازوکار service discovery استفاده کنید. ببینیم چطور کار می‌کند.

### ۳.۲.۴ استفاده از service discovery

فرض کنید کدی می‌نویسید که سرویس دارای REST API را فرا می‌خواند. برای request فرستادن، کد باید network location یعنی IP address و port یکی از instanceهای سرویس را بداند. در اپلیکیشن سنتی روی سخت‌افزار فیزیکی، network location سرویس‌ها معمولاً ثابت است؛ مثلاً کد می‌تواند آن‌ها را از configuration fileای بخواند که گهگاه به‌روزرسانی می‌شود. اما اپلیکیشن میکروسرویس مدرن و مبتنی بر cloud معمولاً چنین وضعیت ساده‌ای ندارد. همان‌طور که شکل ۳.۴ نشان می‌دهد، اپلیکیشن مدرن بسیار پویاتر است.

instanceهای سرویس network locationهایی دارند که به‌صورت dynamic اختصاص پیدا می‌کنند. علاوه بر این، مجموعه instanceها بر اثر autoscaling، failure و upgrade دائماً تغییر می‌کند. بنابراین کد client باید از service discovery استفاده کند.

<!-- source-pdf-page: 111 -->

![شکل ۳.۴](images/chapter-3/figure-3-4.png)

**شکل ۳.۴ —** IP addressها به‌صورت dynamic به instanceهای سرویس اختصاص پیدا می‌کنند.

#### نمای کلی service discovery

همان‌طور که دیدید، نمی‌شود IP address سرویس‌ها را به‌شکل static در client پیکربندی کرد. اپلیکیشن باید از سازوکار dynamic service discovery استفاده کند. service discovery از نظر مفهومی ساده است: component اصلی آن service registry است؛ دیتابیسی از network locationهای instanceهای سرویس اپلیکیشن.

وقتی instanceهای سرویس start و stop می‌شوند، سازوکار service discovery، service registry را به‌روزرسانی می‌کند. هنگام فراخوانی سرویس توسط client هم همین سازوکار از service registry فهرست instanceهای available را می‌گیرد و request را به یکی از آن‌ها route می‌کند.

دو راه اصلی برای پیاده‌سازی service discovery وجود دارد:

- سرویس‌ها و clientهایشان مستقیماً با service registry تعامل کنند.
- زیرساخت deployment، service discovery را انجام دهد. در فصل ۱۲ بیشتر درباره‌اش حرف می‌زنم.

هردو گزینه را بررسی کنیم.

#### به‌کارگیری الگوهای service discovery در سطح اپلیکیشن

یک راه پیاده‌سازی service discovery این است که سرویس‌ها و clientهای اپلیکیشن با service registry تعامل کنند. شکل ۳.۵ نحوه‌ی کار را نشان می‌دهد. هر instance سرویس، network location خودش را در service registry ثبت می‌کند. client هم ابتدا service registry را query می‌کند تا فهرست instanceهای سرویس را به دست آورد، سپس request را به یکی از آن‌ها می‌فرستد.

<!-- source-pdf-page: 112 -->

![شکل ۳.۵](images/chapter-3/figure-3-5.png)

**شکل ۳.۵ —** service registry، instanceهای سرویس را دنبال می‌کند. clientها برای پیدا کردن network location مربوط به instanceهای available، service registry را query می‌کنند.

این روش service discovery ترکیبی از دو الگوست. اولی الگوی Self registration است. هر instance سرویس، registration API مربوط به service registry را فرا می‌خواند تا network location خودش را ثبت کند. شاید health check URL هم ارائه دهد که در فصل ۱۱ مفصل‌تر توضیح داده می‌شود. health check URL یک API endpoint است که service registry به‌صورت دوره‌ای آن را فرا می‌خواند تا از سالم و available بودن instance برای رسیدگی به requestها مطمئن شود. ممکن است service registry از instance بخواهد هرچند وقت یک بار API مربوط به heartbeat را فرا بخواند تا registration آن منقضی نشود.

> **Pattern: Self registration**
>
> هر instance سرویس خودش را در service registry ثبت می‌کند. [شرح الگو](http://microservices.io/patterns/self-registration.html)

الگوی دوم Client-side discovery است. وقتی client سرویس می‌خواهد سرویسی را فرا بخواند، service registry را query می‌کند تا فهرست instanceهای آن سرویس را بگیرد. client می‌تواند برای بهبود performance، instanceها را cache کند. بعد با الگوریتم load balancing مثل round-robin یا انتخاب تصادفی، یک instance را برمی‌گزیند و request را برای آن می‌فرستد.

<!-- source-pdf-page: 113 -->

> **Pattern: Client-side discovery**
>
> client سرویس، فهرست instanceهای available را از service registry می‌گیرد و load را میانشان balance می‌کند. [شرح الگو](http://microservices.io/patterns/client-side-discovery.html)

Netflix و Pivotal باعث محبوبیت service discovery در سطح اپلیکیشن شدند. Netflix چند component را توسعه داد و اوپن‌سورس کرد: Eureka به‌عنوان service registry از نوع highly available، client جاوای Eureka و Ribbon به‌عنوان HTTP client پیشرفته‌ای که Eureka client را پشتیبانی می‌کند. Pivotal هم Spring Cloud را ساخت؛ frameworkای مبتنی بر Spring که استفاده از componentهای Netflix را بسیار آسان می‌کند. سرویس‌های مبتنی بر Spring Cloud به‌طور خودکار در Eureka ثبت می‌شوند و clientهای مبتنی بر Spring Cloud هم به‌طور خودکار برای service discovery از Eureka استفاده می‌کنند.

یکی از مزیت‌های service discovery در سطح اپلیکیشن این است که scenario استقرار سرویس‌ها روی چند platform را مدیریت می‌کند. فرض کنید فقط بعضی سرویس‌ها را روی Kubernetes، که در فصل ۱۲ بررسی می‌شود، deploy کرده‌اید و بقیه در محیط legacy اجرا می‌شوند. service discovery در سطح اپلیکیشن با ابزاری مثل Eureka در هردو محیط کار می‌کند، درحالی‌که service discovery مبتنی بر Kubernetes فقط داخل Kubernetes کار می‌کند.

یکی از معایب این روش آن است که برای هر زبان و شاید هر framework مورد استفاده، به library مربوط به service discovery نیاز دارید. Spring Cloud فقط به توسعه‌دهندگان Spring کمک می‌کند. اگر framework دیگری در Java یا زبانی غیر JVM مثل Node.js یا Go استفاده کنید، باید framework دیگری برای service discovery پیدا کنید. مشکل دیگر این است که راه‌اندازی و مدیریت service registry بر عهده‌ی خودتان است و حواستان را از کار اصلی پرت می‌کند. بنابراین معمولاً بهتر است از سازوکار service discovery ارائه‌شده توسط زیرساخت deployment استفاده کنید.

#### به‌کارگیری الگوهای service discovery ارائه‌شده توسط platform

در فصل ۱۲ خواهید دید بسیاری از platformهای مدرن deployment مثل Docker و Kubernetes، service registry و سازوکار service discovery داخلی دارند. platform به هر سرویس یک DNS name و virtual IP address یا VIP می‌دهد و DNS name به VIP resolve می‌شود. client به DNS name یا VIP request می‌فرستد و platform آن را خودکار به یکی از instanceهای available route می‌کند. بنابراین registration، discovery و routing همگی به‌طور کامل بر عهده‌ی platform هستند. شکل ۳.۶ نحوه‌ی کار را نشان می‌دهد.

platform یک service registry دارد که IP address سرویس‌های deployشده را دنبال می‌کند. در این مثال، client با

<!-- source-pdf-page: 114 -->

![شکل ۳.۶](images/chapter-3/figure-3-6.png)

**شکل ۳.۶ —** platform مسئول service registration، discovery و request routing است. registrar، instanceها را در service registry ثبت می‌کند. هر سرویس یک network location و DNS name یا virtual IP address دارد. client به network location سرویس request می‌فرستد؛ router، service registry را query می‌کند و requestها را میان instanceهای available load balance می‌کند.

DNS name برابر `order-service` به Order Service دسترسی پیدا می‌کند؛ نامی که به virtual IP address برابر `10.1.3.4` resolve می‌شود. platform خودکار requestها را میان سه instance سرویس load balance می‌کند.

این رویکرد ترکیبی از دو الگوست:

- **3rd party registration pattern:** به‌جای اینکه سرویس خودش را در service registry ثبت کند، طرف سومی به نام registrar که معمولاً بخشی از platform است registration را انجام می‌دهد.
- **Server-side discovery pattern:** به‌جای query کردن service registry توسط client، client به DNS nameای request می‌فرستد که به request router resolve می‌شود. router، service registry را query می‌کند و requestها را load balance می‌کند.

<!-- source-pdf-page: 115 -->

> **Pattern: 3rd party registration**
>
> طرف سوم instanceهای سرویس را به‌طور خودکار در service registry ثبت می‌کند. [شرح الگو](http://microservices.io/patterns/3rd-party-registration.html)

> **Pattern: Server-side discovery**
>
> client به routerای request می‌فرستد که مسئول service discovery است. [شرح الگو](http://microservices.io/patterns/server-side-discovery.html)

مزیت کلیدی service discovery ارائه‌شده توسط platform این است که همه‌ی جنبه‌های آن را خود platform انجام می‌دهد. نه سرویس‌ها و نه clientها هیچ کدی برای service discovery ندارند. در نتیجه این سازوکار فارغ از زبان یا framework مورد استفاده در اختیار همه‌ی سرویس‌ها و clientهاست.

ضعف این روش آن است که فقط سرویس‌های deployشده با همان platform را پیدا می‌کند. مثلاً همان‌طور که گفتیم، discovery مبتنی بر Kubernetes فقط برای سرویس‌های در حال اجرا روی Kubernetes کار می‌کند. با وجود این محدودیت، پیشنهاد می‌کنم هرجا ممکن بود از service discovery ارائه‌شده توسط platform استفاده کنید.

حالا که IPC از نوع synchronous با REST یا gRPC را دیدیم، سراغ گزینه‌ی دیگر برویم: ارتباط asynchronous و مبتنی بر پیام.

## ۳.۳ ارتباط با الگوی Asynchronous messaging

در messaging، سرویس‌ها با تبادل asynchronous پیام ارتباط برقرار می‌کنند. اپلیکیشن مبتنی بر messaging معمولاً message brokerای دارد که واسط میان سرویس‌هاست. گزینه‌ی دیگر معماری brokerless است که سرویس‌ها مستقیم با هم ارتباط دارند. client سرویس با فرستادن پیام از سرویس request می‌کند. اگر قرار باشد instance سرویس پاسخ دهد، این کار را با ارسال پیام جداگانه‌ای به client انجام می‌دهد. چون ارتباط asynchronous است، client در انتظار پاسخ block نمی‌شود؛ در عوض با این فرض نوشته می‌شود که reply بلافاصله نمی‌رسد.

> **Pattern: Messaging**
>
> client با asynchronous messaging سرویس را فرا می‌خواند. [شرح الگو](http://microservices.io/patterns/communication-style/messaging.html)

این بخش را با نمایی کلی از messaging شروع می‌کنم و نشان می‌دهم معماری messaging را چطور مستقل از تکنولوژی توصیف کنید. سپس معماری brokerless و broker-based را مقایسه می‌کنم،

<!-- source-pdf-page: 116 -->

معیارهای انتخاب message broker را توضیح می‌دهم و به چند موضوع مهم می‌پردازم: scale کردن consumerها در عین حفظ ترتیب پیام، شناسایی و کنار گذاشتن پیام‌های تکراری، و فرستادن و دریافت پیام به‌عنوان بخشی از تراکنش دیتابیس. اول ببینیم messaging چطور کار می‌کند.

### ۳.۳.۱ نمای کلی messaging

کتاب *Enterprise Integration Patterns* نوشته‌ی Gregor Hohpe و Bobby Woolf مدل مفیدی برای messaging تعریف می‌کند. در این مدل پیام‌ها از راه message channel ردوبدل می‌شوند. sender، یعنی اپلیکیشن یا سرویس، پیام را در channel می‌نویسد و receiver، یعنی اپلیکیشن یا سرویس دیگر، پیام را از channel می‌خواند. ابتدا پیام و بعد channel را بررسی کنیم.

#### درباره‌ی پیام‌ها

هر پیام از header و body تشکیل می‌شود. header مجموعه‌ای از جفت‌های name-value و metadataای است که دیتای ارسالی را توصیف می‌کند. علاوه بر جفت‌های name-value تعیین‌شده توسط sender، header شامل مواردی مثل message id یکتا ــ تولیدشده توسط sender یا زیرساخت messaging ــ و return address اختیاری است که message channel محل نوشتن reply را مشخص می‌کند. body همان دیتای ارسالی در format متنی یا باینری است.

چند نوع پیام وجود دارد:

- **Document:** پیامی عمومی که فقط دیتا دارد و receiver تصمیم می‌گیرد چطور تفسیرش کند. reply مربوط به command نمونه‌ای از document message است.
- **Command:** معادل پیام RPC request؛ operation موردنظر و parameterهایش را مشخص می‌کند.
- **Event:** نشان می‌دهد اتفاق قابل‌توجهی در sender رخ داده است. event اغلب domain eventای است که تغییر state یک domain object مثل Order یا Customer را نمایش می‌دهد.

رویکرد معماری میکروسرویس در این کتاب استفاده‌ی گسترده‌ای از command و event دارد.

حالا channelها، یعنی سازوکار ارتباط سرویس‌ها، را بررسی کنیم.

#### درباره‌ی message channelها

همان‌طور که شکل ۳.۷ نشان می‌دهد، پیام‌ها روی channelها ردوبدل می‌شوند. منطق کسب‌وکار sender، sending port interfaceای را فرا می‌خواند که سازوکار ارتباطی زیرین را encapsulate می‌کند. class مربوط به message sender adapter این port را پیاده می‌کند و از راه message channel پیامی به receiver می‌فرستد. message channel انتزاعی از زیرساخت messaging است. برای مدیریت پیام، class مربوط به message handler adapter در receiver فراخوانی می‌شود و آن هم receiving port interfaceای را صدا می‌زند که منطق کسب‌وکار consumer پیاده کرده است.

<!-- source-pdf-page: 117 -->

![شکل ۳.۷](images/chapter-3/figure-3-7.png)

**شکل ۳.۷ —** منطق کسب‌وکار sender، sending port interfaceای را فرا می‌خواند که message sender adapter پیاده‌اش کرده است. sender از راه message channel پیامی برای receiver می‌فرستد. message channel انتزاعی از زیرساخت messaging است. message handler adapter در receiver، پیام را می‌گیرد و receiving port interface پیاده‌شده توسط منطق کسب‌وکار receiver را فرا می‌خواند.

هر تعداد sender می‌توانند به یک channel پیام بفرستند و هر تعداد receiver هم می‌توانند از آن پیام دریافت کنند.

دو نوع channel داریم: point-to-point و publish-subscribe:

- **point-to-point channel:** هر پیام را دقیقاً به یکی از consumerهایی تحویل می‌دهد که channel را می‌خوانند. سرویس‌ها برای interaction styleهای one-to-one از این channel استفاده می‌کنند. مثلاً command message اغلب روی point-to-point channel فرستاده می‌شود.
- **publish-subscribe channel:** هر پیام را به همه‌ی consumerهای متصل تحویل می‌دهد. سرویس‌ها برای interaction styleهای one-to-many از آن استفاده می‌کنند. event message معمولاً روی publish-subscribe channel فرستاده می‌شود.

### ۳.۳.۲ پیاده‌سازی interaction styleها با messaging

یکی از ویژگی‌های ارزشمند messaging انعطاف کافی برای پشتیبانی از همه‌ی interaction styleهای بخش ۳.۱.۱ است. بعضی styleها مستقیماً با messaging پیاده می‌شوند و بعضی دیگر باید روی آن ساخته شوند.

ببینیم هر interaction style چطور پیاده می‌شود؛ از request/response و asynchronous request/response شروع می‌کنیم.

#### پیاده‌سازی request/response و asynchronous request/response

وقتی client و سرویس با request/response یا asynchronous request/response تعامل می‌کنند، client request می‌فرستد و سرویس reply برمی‌گرداند.

<!-- source-pdf-page: 118 -->

تفاوت این دو style این است که در request/response، client انتظار پاسخ فوری دارد؛ اما در asynchronous request/response چنین انتظاری نیست. messaging ذاتاً asynchronous است و فقط asynchronous request/response را فراهم می‌کند، هرچند client می‌تواند تا رسیدن reply block شود.

client و سرویس با تبادل یک جفت پیام، asynchronous request/response را پیاده می‌کنند. همان‌طور که شکل ۳.۸ نشان می‌دهد، client یک command message شامل operation و parameterهایش را به point-to-point channel متعلق به سرویس می‌فرستد. سرویس request را پردازش می‌کند و reply message شامل نتیجه را به point-to-point channel متعلق به client می‌فرستد.

![شکل ۳.۸](images/chapter-3/figure-3-8.png)

**شکل ۳.۸ —** پیاده‌سازی asynchronous request/response با قرار دادن reply channel و message identifier داخل request message. receiver پیام را پردازش می‌کند و reply را به channel مشخص‌شده می‌فرستد.

client باید به سرویس بگوید reply message را کجا بفرستد و بعد replyها را با requestها match کند. حل این دو مشکل چندان دشوار نیست. client یک command message با header مربوط به reply channel می‌فرستد. server، reply message را روی reply channel می‌نویسد؛ پیامی که correlation id آن همان مقدار message identifier را دارد. client با correlation id، reply message را به request مربوط وصل می‌کند.

چون client و سرویس از طریق messaging ارتباط دارند، تعامل ذاتاً asynchronous است. در تئوری messaging client می‌تواند تا رسیدن reply block شود، اما در عمل replyها را به‌صورت asynchronous پردازش می‌کند. از این گذشته، معمولاً هرکدام از instanceهای client می‌تواند reply را پردازش کند.

<!-- source-pdf-page: 119 -->

#### پیاده‌سازی one-way notification

پیاده‌سازی one-way notification با asynchronous messaging ساده است. client یک پیام، معمولاً command message، به point-to-point channel متعلق به سرویس می‌فرستد. سرویس subscribe می‌کند و پیام را پردازش می‌کند، اما reply برنمی‌گرداند.

#### پیاده‌سازی publish/subscribe

messaging به‌صورت داخلی از تعامل publish/subscribe پشتیبانی می‌کند. client پیامی در publish-subscribe channel منتشر می‌کند و چند consumer آن را می‌خوانند. همان‌طور که در فصل‌های ۴ و ۵ می‌بینید، سرویس‌ها از publish/subscribe برای انتشار domain eventهایی استفاده می‌کنند که تغییر domain objectها را نمایش می‌دهند. سرویسی که domain event منتشر می‌کند مالک publish-subscribe channelای است که نامش از domain class می‌آید. مثلاً Order Service، eventهای Order را روی channel مربوط به Order منتشر می‌کند و Delivery Service هم eventهای Delivery را روی channel مربوط به Delivery. سرویسی که به eventهای domain object خاصی علاقه دارد فقط باید در channel مناسب subscribe کند.

#### پیاده‌سازی publish/async responses

publish/async responses یک interaction style سطح‌بالاتر است که با ترکیب اجزای publish/subscribe و request/response پیاده می‌شود. client پیامی با header مربوط به reply channel در publish-subscribe channel منتشر می‌کند. consumer، reply message شامل correlation id را روی reply channel می‌نویسد و client با correlation id، replyها را با request match می‌کند.

هر سرویس دارای asynchronous API از یک یا چند مورد از این روش‌ها استفاده می‌کند. سرویسی که برای فراخوانی operationها API از نوع asynchronous دارد، یک message channel برای requestها خواهد داشت. سرویسی هم که event منتشر می‌کند، آن‌ها را روی event message channel قرار می‌دهد.

طبق بخش ۳.۱.۲، نوشتن API specification برای سرویس مهم است. حالا ببینیم برای asynchronous API چطور انجام می‌شود.

### ۳.۳.۳ ساخت API specification برای API سرویس مبتنی بر messaging

همان‌طور که شکل ۳.۹ نشان می‌دهد، specification مربوط به asynchronous API سرویس باید نام message channelها، type پیام‌های ردوبدل‌شده روی هر channel و format آن‌ها را مشخص کند. همچنین باید format پیام‌ها را با استانداردی مثل JSON، XML یا Protobuf توصیف کنید. اما برخلاف REST و OpenAPI، استاندارد فراگیری برای مستندسازی channelها و type پیام‌ها وجود ندارد و باید documentای غیررسمی بنویسید.

asynchronous API یک سرویس از operationهایی که clientها فرا می‌خوانند و eventهایی که سرویس منتشر می‌کند تشکیل می‌شود. این دو به روش‌های متفاوت مستند می‌شوند. اول operationها را ببینیم.

<!-- source-pdf-page: 120 -->

![شکل ۳.۹](images/chapter-3/figure-3-9.png)

**شکل ۳.۹ —** asynchronous API یک سرویس از message channelها و typeهای command، reply و event تشکیل می‌شود.

#### مستندسازی asynchronous operationها

operationهای یک سرویس با یکی از دو interaction style فراخوانی می‌شوند:

- **API به سبک request/async response:** شامل command message channel سرویس، type و format پیام‌های command پذیرفته‌شده توسط سرویس، و type و format reply messageهای ارسالی سرویس است.
- **API به سبک one-way notification:** شامل command message channel سرویس و type و format command messageهایی است که سرویس می‌پذیرد.

سرویس می‌تواند برای asynchronous request/response و one-way notification از یک request channel مشترک استفاده کند.

#### مستندسازی eventهای منتشرشده

سرویس می‌تواند eventها را با interaction style از نوع publish/subscribe منتشر کند. specification این API شامل event channel و type و format event messageهایی است که سرویس روی channel منتشر می‌کند.

مدل پیام و channel در messaging انتزاعی عالی و راه خوبی برای طراحی asynchronous API سرویس است. اما برای پیاده‌سازی سرویس باید تکنولوژی messaging را انتخاب کنید و مشخص کنید قابلیت‌های آن چطور طراحی شما را پیاده می‌کنند. ببینیم این کار شامل چه چیزهایی است.

### ۳.۳.۴ استفاده از message broker

اپلیکیشن مبتنی بر messaging معمولاً از message broker استفاده می‌کند؛ سرویس زیرساختی‌ای که سرویس‌ها از راه آن ارتباط دارند. اما معماری broker-based تنها گزینه نیست. می‌توانید از معماری brokerless هم استفاده کنید که سرویس‌ها مستقیم با هم ارتباط دارند. این دو رویکرد، که شکل ۳.۱۰ نشان می‌دهد، trade-offهای متفاوتی دارند؛ اما معماری broker-based معمولاً انتخاب بهتری است.

<!-- source-pdf-page: 121 -->

![شکل ۳.۱۰](images/chapter-3/figure-3-10.png)

**شکل ۳.۱۰ —** سرویس‌ها در معماری brokerless مستقیم ارتباط دارند، اما در معماری broker-based از راه message broker با هم ارتباط برقرار می‌کنند.

تمرکز این کتاب روی معماری broker-based است، اما بد نیست نگاه کوتاهی هم به معماری brokerless بیندازیم، چون شاید در بعضی scenarioها مفید باشد.

#### messaging بدون broker

در معماری brokerless، سرویس‌ها می‌توانند مستقیم پیام ردوبدل کنند. ZeroMQ تکنولوژی محبوبی برای این نوع messaging است که هم specification و هم مجموعه‌ای library برای زبان‌های مختلف ارائه می‌کند. transportهای گوناگونی مثل TCP، domain socketهای سبک UNIX و multicast را هم پشتیبانی می‌کند.

معماری brokerless چند مزیت دارد:

- ترافیک سبک‌تر شبکه و latency بهتر، چون پیام مستقیم از sender به receiver می‌رود و لازم نیست ابتدا به message broker و سپس receiver برسد.
- حذف احتمال تبدیل شدن message broker به گلوگاه performance یا single point of failure.
- پیچیدگی عملیاتی کمتر، چون message brokerای برای راه‌اندازی و نگه‌داری وجود ندارد.

با وجود جذابیت این مزایا، messaging بدون broker معایب مهمی دارد:

- سرویس‌ها باید location یکدیگر را بدانند و از یکی از سازوکارهای discovery بخش ۳.۲.۴ استفاده کنند.
- availability کمتر است، چون هنگام تبادل پیام هم sender و هم receiver باید available باشند.
- پیاده‌سازی سازوکارهایی مثل تحویل تضمین‌شده دشوارتر است.

<!-- source-pdf-page: 122 -->

در واقع بعضی از این معایب، مثل availability کمتر و نیاز به service discovery، با استفاده از synchronous request/response یکسان‌اند.

به‌دلیل همین محدودیت‌ها، بیشتر اپلیکیشن‌های enterprise از معماری مبتنی بر message broker استفاده می‌کنند. ببینیم چطور کار می‌کند.

#### نمای کلی messaging مبتنی بر broker

message broker واسطی است که همه‌ی پیام‌ها از آن می‌گذرند. sender پیام را در broker می‌نویسد و broker آن را به receiver تحویل می‌دهد. مزیت مهمش این است که sender لازم نیست network location مربوط به consumer را بداند. مزیت دیگر این است که broker پیام‌ها را تا وقتی consumer بتواند پردازششان کند buffer می‌کند.

message brokerهای فراوانی برای انتخاب وجود دارند. نمونه‌های محبوب اوپن‌سورس عبارت‌اند از:

- ActiveMQ
- RabbitMQ
- Apache Kafka

سرویس‌های messaging ابری مثل AWS Kinesis و AWS SQS هم وجود دارند.

هنگام انتخاب message broker باید عوامل مختلفی را در نظر بگیرید:

- **زبان‌های برنامه‌نویسی پشتیبانی‌شده:** بهتر است broker از زبان‌های متنوع پشتیبانی کند.
- **استانداردهای messaging پشتیبانی‌شده:** آیا استانداردهایی مثل AMQP و STOMP را پشتیبانی می‌کند یا proprietary است؟
- **ترتیب پیام‌ها:** آیا ترتیب پیام‌ها حفظ می‌شود؟
- **تضمین‌های تحویل:** broker چه تضمین‌هایی برای delivery می‌دهد؟
- **Persistence:** آیا پیام‌ها روی disk ماندگار می‌شوند و از crash کردن broker جان سالم به در می‌برند؟
- **Durability:** اگر consumer دوباره به broker وصل شود، پیام‌های زمان قطع اتصال را دریافت می‌کند؟
- **Scalability:** broker تا چه حد scalable است؟
- **Latency:** latency سرتاسری چقدر است؟
- **Competing consumers:** آیا broker از consumerهای رقیب پشتیبانی می‌کند؟

هر broker trade-offهای متفاوتی دارد. مثلاً broker با latency بسیار کم شاید ترتیب را حفظ نکند، تحویل پیام را تضمین نکند و پیام‌ها را فقط در memory نگه دارد. brokerای که تحویل را تضمین و پیام‌ها را با اطمینان روی disk ذخیره می‌کند احتمالاً latency بیشتری دارد. مناسب‌ترین broker به نیازمندی‌های اپلیکیشن بستگی دارد و حتی ممکن است بخش‌های مختلف اپلیکیشن نیازهای متفاوتی در messaging داشته باشند.

بااین‌حال، احتمالاً ترتیب پیام و scalability برایتان ضروری‌اند. حالا ببینیم message channelها با message broker چطور پیاده می‌شوند.

<!-- source-pdf-page: 123 -->

#### پیاده‌سازی message channel با message broker

هر message broker مفهوم message channel را به‌شکل متفاوتی پیاده می‌کند. همان‌طور که جدول ۳.۲ نشان می‌دهد، brokerهای JMS مثل ActiveMQ، queue و topic دارند. brokerهای مبتنی بر AMQP مثل RabbitMQ، exchange و queue دارند. Apache Kafka از topic، AWS Kinesis از stream و AWS SQS از queue استفاده می‌کند. افزون بر این، بعضی brokerها امکاناتی منعطف‌تر از انتزاع پیام و channel توصیف‌شده در این فصل ارائه می‌دهند.

**جدول ۳.۲ — هر message broker مفهوم message channel را به‌شکل متفاوتی پیاده می‌کند.**

| Message broker | Point-to-point channel | Publish-subscribe channel |
|---|---|---|
| JMS | Queue | Topic |
| Apache Kafka | Topic | Topic |
| brokerهای مبتنی بر AMQP مثل RabbitMQ | Exchange + Queue | Fanout exchange و یک queue برای هر consumer |
| AWS Kinesis | Stream | Stream |
| AWS SQS | Queue | — |

تقریباً همه‌ی brokerهای این جدول هم point-to-point و هم publish-subscribe را پشتیبانی می‌کنند. تنها استثنا AWS SQS است که فقط point-to-point channel دارد.

حالا مزایا و معایب messaging مبتنی بر broker را ببینیم.

#### مزایا و معایب messaging مبتنی بر broker

این روش مزایای زیادی دارد:

- **Loose coupling:** client فقط با فرستادن پیام به channel مناسب request می‌کند و هیچ اطلاعی از instanceهای سرویس ندارد. پس برای تعیین location سرویس به سازوکار discovery نیاز ندارد.
- **Message buffering:** broker پیام‌ها را تا زمان امکان پردازش buffer می‌کند. در protocol synchronous request/response مثل HTTP، client و سرویس باید در تمام مدت تبادل available باشند. اما در messaging، پیام‌ها تا زمان پردازش توسط consumer در queue می‌مانند. مثلاً فروشگاه آنلاین حتی وقتی سیستم انجام سفارش کند یا unavailable است می‌تواند سفارش مشتریان را بپذیرد؛ پیام‌ها صرفاً در queue جمع می‌شوند تا قابل‌پردازش باشند.
- **ارتباط منعطف:** messaging همه‌ی interaction styleهای قبلی را پشتیبانی می‌کند.
- **ارتباط بین‌پردازشی آشکار:** سازوکارهای مبتنی بر RPC تلاش می‌کنند فراخوانی سرویس راه‌دور را شبیه صدا زدن سرویس local نشان دهند؛ اما قوانین فیزیک و احتمال partial failure باعث می‌شوند این دو در واقع بسیار متفاوت باشند.

<!-- source-pdf-page: 124 -->

messaging این تفاوت‌ها را آشکار می‌کند تا توسعه‌دهنده گرفتار حس امنیت کاذب نشود.

این روش معایبی هم دارد:

- **گلوگاه احتمالی performance:** ممکن است message broker گلوگاه performance شود. خوشبختانه بسیاری از brokerهای مدرن برای scalability بالا طراحی شده‌اند.
- **single point of failure احتمالی:** message broker باید highly available باشد، وگرنه reliability سیستم آسیب می‌بیند. خوشبختانه بیشتر brokerهای مدرن چنین طراحی‌ای دارند.
- **پیچیدگی عملیاتی بیشتر:** سیستم messaging یک component دیگر است که باید نصب، پیکربندی و اداره شود.

حالا چند مسئله‌ی طراحی احتمالی را بررسی کنیم.

### ۳.۳.۵ receiverهای رقیب و ترتیب پیام

یکی از چالش‌ها scale out کردن receiverها در عین حفظ ترتیب پیام‌هاست. معمولاً برای پردازش concurrent پیام‌ها به چند instance از یک سرویس نیاز دارید. حتی یک instance هم احتمالاً از threadها برای پردازش هم‌زمان چند پیام استفاده می‌کند. threadها و instanceهای متعدد، throughput اپلیکیشن را بالا می‌برند؛ اما هنگام پردازش concurrent باید مطمئن شوید هر پیام دقیقاً یک بار و به‌ترتیب پردازش می‌شود.

فرض کنید سه instance سرویس از یک point-to-point channel مشترک می‌خوانند و sender به‌ترتیب event messageهای `Order Created`، `Order Updated` و `Order Cancelled` را منتشر می‌کند. یک پیاده‌سازی ساده شاید هر پیام را هم‌زمان به receiver متفاوتی بدهد. delay ناشی از مشکل شبکه یا garbage collection می‌تواند ترتیب پردازش را به هم بزند و رفتار عجیبی ایجاد کند. در تئوری، ممکن است یک instance پیام `Order Cancelled` را پیش از پردازش `Order Created` توسط instance دیگر مدیریت کند.

راه‌حل رایج در brokerهای مدرن مثل Apache Kafka و AWS Kinesis استفاده از channelهای sharded یا partitioned است. شکل ۳.۱۱ نحوه‌ی کار را نشان می‌دهد. راه‌حل سه بخش دارد:

1. channel از نوع sharded شامل دو یا چند shard است که هرکدام مثل یک channel رفتار می‌کنند.
2. sender در header پیام shard key را مشخص می‌کند که معمولاً رشته یا توالی دلخواهی از byteهاست. broker با shard key پیام را به shard یا partition خاصی می‌فرستد؛ مثلاً hash مربوط به shard key را بر تعداد shardها modulo می‌کند.
3. broker چند instance یک receiver را کنار هم به‌عنوان یک receiver منطقی در نظر می‌گیرد. مثلاً Apache Kafka اصطلاح consumer group را به کار می‌برد. broker هر shard را به یک receiver اختصاص می‌دهد و هنگام start یا shutdown شدن receiverها، shardها را دوباره واگذار می‌کند.

<!-- source-pdf-page: 125 -->

![شکل ۳.۱۱](images/chapter-3/figure-3-11.png)

**شکل ۳.۱۱ —** scale کردن consumerها با حفظ ترتیب پیام از طریق message channel از نوع sharded یا partitioned. sender، shard key را در پیام می‌گذارد. broker پیام را در shard تعیین‌شده با shard key می‌نویسد و هر partition را به یکی از instanceهای receiver تکثیرشده اختصاص می‌دهد.

در این مثال، هر event message مربوط به Order، مقدار `orderId` را به‌عنوان shard key دارد. تمام eventهای یک order در shard مشترکی منتشر می‌شوند که یک instance از consumer آن را می‌خواند. در نتیجه پردازش ترتیبی این پیام‌ها تضمین می‌شود.

### ۳.۳.۶ مدیریت پیام‌های تکراری

چالش دیگر messaging، برخورد با پیام‌های duplicate است. در حالت ایدئال broker باید هر پیام را فقط یک بار تحویل دهد، اما تضمین exactly-once معمولاً بیش‌ازحد پرهزینه است. در عوض، بیشتر brokerها تحویل at-least-once را تضمین می‌کنند.

وقتی سیستم عادی کار می‌کند، broker دارای تضمین at-least-once هر پیام را فقط یک بار تحویل می‌دهد. اما failure در client، شبکه یا broker می‌تواند باعث چند بار تحویل شدن پیام شود. فرض کنید client پس از پردازش پیام و update کردن دیتابیس، اما قبل از acknowledge کردن پیام، crash کند. broker پیام acknowledgeنشده را دوباره تحویل می‌دهد؛ یا بعد از restart شدن همان client یا به replica دیگری از آن.

در حالت ایدئال broker باید هنگام redelivery ترتیب را حفظ کند. فرض کنید client ابتدا event مربوط به `Order Created` و سپس `Order Cancelled` همان Order را پردازش کرده، اما به هر دلیلی پیام اول acknowledge نشده است. broker باید هردو event را دوباره تحویل دهد. اگر فقط `Order Created` را دوباره بفرستد، client شاید cancel شدن Order را خنثی کند.

دو راه برای مدیریت duplicate message وجود دارد:

- نوشتن message handler از نوع idempotent
- دنبال کردن پیام‌ها و کنار گذاشتن duplicateها

هر گزینه را جداگانه بررسی کنیم.

<!-- source-pdf-page: 126 -->

#### نوشتن message handlerهای idempotent

اگر منطق اپلیکیشن برای پردازش پیام‌ها idempotent باشد، پیام‌های duplicate بی‌ضررند. منطق وقتی idempotent است که چند بار فراخوانی آن با inputهای یکسان اثر اضافه‌ای نداشته باشد. مثلاً cancel کردن orderی که قبلاً cancel شده، operation از نوع idempotent است؛ ساختن order با ID ارائه‌شده توسط client هم همین‌طور. اگر broker هنگام redelivery ترتیب را حفظ کند، message handler از نوع idempotent را می‌توان چند بار با خیال راحت اجرا کرد.

متأسفانه منطق اپلیکیشن اغلب idempotent نیست؛ یا شاید broker هنگام redelivery ترتیب را حفظ نکند. پیام duplicate یا خارج از ترتیب می‌تواند bug بسازد. در این شرایط باید handlerای بنویسید که پیام‌ها را دنبال و duplicateها را کنار بگذارد.

#### دنبال کردن پیام‌ها و کنار گذاشتن duplicateها

message handlerای را در نظر بگیرید که credit card مشتری را authorize می‌کند. باید برای هر order دقیقاً یک بار card را authorize کند. این منطق هر بار اجرا اثر متفاوتی دارد. اگر duplicate message باعث چند بار اجرای آن شود، اپلیکیشن اشتباه رفتار می‌کند. پس handler باید با شناسایی و حذف duplicateها idempotent شود.

راه ساده این است که consumer با استفاده از message id، پیام‌های پردازش‌شده را دنبال کند و duplicateها را کنار بگذارد. مثلاً می‌تواند message id هر پیام مصرف‌شده را در جدول دیتابیس ذخیره کند. شکل ۳.۱۲ استفاده از جدول اختصاصی را نشان می‌دهد.

![شکل ۳.۱۲](images/chapter-3/figure-3-12.png)

**شکل ۳.۱۲ —** consumer با ثبت ID پیام‌های پردازش‌شده در جدول دیتابیس، duplicateها را شناسایی و کنار می‌گذارد. اگر پیام قبلاً پردازش شده باشد، `INSERT` در جدول `PROCESSED_MESSAGES` با failure روبه‌رو می‌شود.

وقتی consumer پیام را مدیریت می‌کند، message id را به‌عنوان بخشی از تراکنشی که business entityها را می‌سازد یا update می‌کند در جدول دیتابیس ثبت می‌کند. در این مثال، consumer یک row شامل message id را در جدول `PROCESSED_MESSAGES` می‌گذارد. اگر پیام duplicate باشد، `INSERT` با failure روبه‌رو می‌شود و consumer پیام را کنار می‌گذارد.

<!-- source-pdf-page: 127 -->

گزینه‌ی دیگر این است که handler به‌جای جدول اختصاصی، message idها را در جدول اپلیکیشن ذخیره کند. این رویکرد به‌ویژه برای دیتابیس NoSQL با transaction model محدود مفید است؛ مدلی که update کردن دو جدول در یک تراکنش دیتابیس را پشتیبانی نمی‌کند. فصل ۷ نمونه‌ای از این روش را نشان می‌دهد.

### ۳.۳.۷ transactional messaging

سرویس اغلب باید پیام‌ها را به‌عنوان بخشی از تراکنشی منتشر کند که دیتابیس را update می‌کند. در سراسر این کتاب نمونه‌هایی از سرویس‌هایی می‌بینید که هنگام ساختن یا update کردن business entity، domain event منتشر می‌کنند. update دیتابیس و فرستادن پیام باید در یک تراکنش اتفاق بیفتند. وگرنه ممکن است سرویس دیتابیس را update کند و پیش از فرستادن پیام crash کند. اگر این دو operation به‌صورت atomic انجام نشوند، یک failure می‌تواند سیستم را در state ناسازگار رها کند.

راه‌حل سنتی، distributed transactionای است که دیتابیس و message broker را پوشش می‌دهد. اما همان‌طور که در فصل ۴ خواهید دید، distributed transaction برای اپلیکیشن مدرن انتخاب خوبی نیست و بسیاری از brokerهای مدرن مثل Apache Kafka هم از آن پشتیبانی نمی‌کنند.

در نتیجه اپلیکیشن برای انتشار قابل‌اعتماد پیام به سازوکار دیگری نیاز دارد. ببینیم چطور کار می‌کند.

#### استفاده از جدول دیتابیس به‌عنوان message queue

فرض کنید اپلیکیشن از relational database استفاده می‌کند. راه سرراست برای انتشار قابل‌اعتماد پیام‌ها، الگوی Transactional outbox است. این الگو جدول دیتابیس را به‌عنوان message queue موقت به کار می‌گیرد. همان‌طور که شکل ۳.۱۳ نشان می‌دهد، سرویس فرستنده‌ی پیام یک جدول `OUTBOX` دارد. سرویس در قالب بخشی از تراکنش دیتابیس

![شکل ۳.۱۳](images/chapter-3/figure-3-13.png)

**شکل ۳.۱۳ —** سرویس با insert کردن پیام در جدول `OUTBOX`، به‌عنوان بخشی از تراکنشی که دیتابیس را update می‌کند، پیام را با اطمینان منتشر می‌کند. Message Relay جدول `OUTBOX` را می‌خواند و پیام‌ها را در message broker منتشر می‌کند.

<!-- source-pdf-page: 128 -->

که business objectها را create، update و delete می‌کند، پیام‌ها را در جدول `OUTBOX` insert می‌کند. چون این یک تراکنش local از نوع ACID است، atomicity تضمین می‌شود.

جدول `OUTBOX` نقش message queue موقت را دارد. `MessageRelay` componentای است که این جدول را می‌خواند و پیام‌ها را در message broker منتشر می‌کند.

> **Pattern: Transactional outbox**
>
> event یا پیام را با ذخیره کردنش در `OUTBOX` دیتابیس، به‌عنوان بخشی از تراکنش دیتابیس منتشر کنید. [شرح الگو](http://microservices.io/patterns/data/transactional-outbox.html)

برای بعضی دیتابیس‌های NoSQL هم می‌توان رویکرد مشابهی به کار برد. هر business entity ذخیره‌شده به‌شکل record در دیتابیس، attributeای دارد که فهرست پیام‌های در انتظار انتشار است. وقتی سرویس entity را update می‌کند، پیامی به این فهرست append می‌کند. چون این کار با یک operation دیتابیس انجام می‌شود، atomic است. چالش اینجاست که business entityهای دارای event را چطور کارآمد پیدا و منتشر کنیم.

چند راه برای انتقال پیام از دیتابیس به message broker وجود دارد. هریک را بررسی کنیم.

#### انتشار eventها با الگوی Polling publisher

اگر اپلیکیشن از relational database استفاده کند، راه بسیار ساده برای انتشار پیام‌های insertشده در `OUTBOX` این است که `MessageRelay` جدول را برای پیام‌های منتشرنشده poll کند. `MessageRelay` به‌صورت دوره‌ای چنین queryای اجرا می‌کند:

```sql
SELECT * FROM OUTBOX ORDERED BY ... ASC
```

بعد پیام‌ها را در message broker و هرکدام را به destination channel خودش می‌فرستد. در پایان پیام‌ها را از جدول `OUTBOX` حذف می‌کند:

```sql
BEGIN
 DELETE FROM OUTBOX WHERE ID in (....)
COMMIT
```

> **Pattern: Polling publisher**
>
> پیام‌ها را با poll کردن outbox داخل دیتابیس منتشر کنید. [شرح الگو](http://microservices.io/patterns/data/polling-publisher.html)

poll کردن دیتابیس رویکرد ساده‌ای است که در scale پایین نسبتاً خوب کار می‌کند. ضعفش این است که polling مکرر دیتابیس می‌تواند پرهزینه باشد. امکان استفاده از این روش در دیتابیس NoSQL هم به قابلیت‌های query آن بستگی دارد، چون اپلیکیشن به‌جای جدول `OUTBOX` باید business entityها را query کند و

<!-- source-pdf-page: 129 -->

شاید انجام کارآمد این کار ممکن نباشد. به‌خاطر این معایب و محدودیت‌ها، معمولاً بهتر و گاهی ضروری است از رویکرد پیچیده‌تر و سریع‌تر tail کردن transaction log دیتابیس استفاده کنید.

#### انتشار eventها با الگوی Transaction log tailing

راه‌حل پیشرفته این است که `MessageRelay`، transaction log دیتابیس یا همان commit log را tail کند. هر update از نوع commitشده توسط اپلیکیشن به‌شکل entry در transaction log ثبت می‌شود. transaction log miner می‌تواند log را بخواند و هر تغییر را به‌صورت پیام در broker منتشر کند. شکل ۳.۱۴ نحوه‌ی کار را نشان می‌دهد.

![شکل ۳.۱۴](images/chapter-3/figure-3-14.png)

**شکل ۳.۱۴ —** سرویس با mining کردن transaction log دیتابیس، پیام‌های insertشده در جدول `OUTBOX` را منتشر می‌کند.

Transaction Log Miner، entryهای transaction log را می‌خواند. هر entry مرتبط با پیام insertشده را به پیام تبدیل و در message broker منتشر می‌کند. این رویکرد هم برای انتشار پیام‌های نوشته‌شده در جدول `OUTBOX` یک RDBMS و هم پیام‌های appendشده به recordهای دیتابیس NoSQL کاربرد دارد.

> **Pattern: Transaction log tailing**
>
> تغییرهای دیتابیس را با tail کردن transaction log منتشر کنید. [شرح الگو](http://microservices.io/patterns/data/transaction-log-tailing.html)

<!-- source-pdf-page: 130 -->

چند نمونه از این رویکرد در عمل وجود دارد:

- **Debezium:** پروژه‌ای اوپن‌سورس که تغییرهای دیتابیس را در message broker مربوط به Apache Kafka منتشر می‌کند.
- **LinkedIn Databus:** پروژه‌ای اوپن‌سورس که transaction log مربوط به Oracle را mine و تغییرها را به‌شکل event منتشر می‌کند. لینکدین از Databus برای sync کردن derived data storeهای مختلف با system of record استفاده می‌کند.
- **DynamoDB Streams:** streamهای DynamoDB شامل توالی زمانی تغییرهای ۲۴ ساعت گذشته روی itemهای جدول DynamoDB هستند؛ یعنی create، update و delete. اپلیکیشن می‌تواند این تغییرها را از stream بخواند و مثلاً به‌شکل event منتشر کند.
- **Eventuate Tram:** library اوپن‌سورس transactional messaging ساخته‌ی نویسنده که با protocol مربوط به MySQL binlog، سازوکار Postgres WAL یا polling، تغییرهای جدول `OUTBOX` را می‌خواند و در Apache Kafka منتشر می‌کند.

این رویکرد با وجود ناآشنا بودن، بسیار خوب کار می‌کند. چالش این است که پیاده‌سازی‌اش به مقداری توسعه نیاز دارد. مثلاً می‌توانید کد سطح‌پایینی بنویسید که APIهای مخصوص دیتابیس را فرا بخواند، یا از framework اوپن‌سورسی مثل Debezium استفاده کنید که تغییرهای اپلیکیشن در MySQL، Postgres یا MongoDB را در Apache Kafka منتشر می‌کند. ضعف Debezium این است که روی capture کردن تغییر در سطح دیتابیس تمرکز دارد و APIهای ارسال و دریافت پیام خارج از scope آن هستند. به همین دلیل framework مربوط به Eventuate Tram را ساختم که علاوه بر transaction tailing و polling، APIهای messaging را هم فراهم می‌کند.

### ۳.۳.۸ libraryها و frameworkهای messaging

سرویس برای ارسال و دریافت پیام به library نیاز دارد. یک راه استفاده‌ی مستقیم از client library مربوط به broker است، اما چند مشکل دارد:

- client library، منطق کسب‌وکاری را که پیام منتشر می‌کند به APIهای broker وابسته می‌کند.
- client library معمولاً سطح‌پایین است و برای ارسال یا دریافت پیام به خط‌های زیادی کد نیاز دارد. توسعه‌دهنده نمی‌خواهد بارها boilerplate بنویسد و نویسنده هم نمی‌خواهد example codeهای کتاب با جزئیات سطح‌پایین شلوغ شوند.
- client library معمولاً فقط سازوکار پایه‌ی ارسال و دریافت پیام را می‌دهد و interaction styleهای سطح‌بالاتر را پشتیبانی نمی‌کند.

راه بهتر، استفاده از library یا framework سطح‌بالاتری است که جزئیات سطح‌پایین را پنهان و interaction styleهای سطح‌بالا را مستقیماً پشتیبانی کند. برای سادگی، مثال‌های کتاب از framework مربوط به Eventuate Tram استفاده می‌کنند. API ساده و قابل‌فهم آن پیچیدگی استفاده از broker را پنهان می‌کند. این framework علاوه بر API

<!-- source-pdf-page: 131 -->

ارسال و دریافت پیام، interaction styleهای سطح‌بالاتر مثل asynchronous request/response و انتشار domain event را هم پشتیبانی می‌کند.

> **چی؟ چرا frameworkهای Eventuate؟**
>
> sample codeهای کتاب برای transactional messaging، event sourcing و saga از frameworkهای اوپن‌سورس Eventuate استفاده می‌کنند که خودم توسعه داده‌ام. دلیل انتخابشان این است که برخلاف موضوعی مثل dependency injection و Spring، برای بسیاری از قابلیت‌های موردنیاز معماری میکروسرویس framework فراگیری وجود ندارد. بدون Eventuate Tram، بسیاری از مثال‌ها ناچار بودند مستقیم از APIهای سطح‌پایین messaging استفاده کنند؛ در نتیجه بسیار پیچیده‌تر می‌شدند و مفهوم‌های مهم را پنهان می‌کردند. گزینه‌ی دیگر استفاده از frameworkای بود که خودش فراگیر نیست و باز هم انتقاد به دنبال داشت.
>
> در عوض، مثال‌ها از frameworkهای Eventuate Tram استفاده می‌کنند که API ساده و قابل‌فهمی دارند و جزئیات پیاده‌سازی را پنهان می‌کنند. می‌توانید این frameworkها را در اپلیکیشن خودتان به کار ببرید یا آن‌ها را مطالعه و مفهوم‌ها را خودتان دوباره پیاده کنید.

Eventuate Tram دو سازوکار مهم دیگر را هم پیاده می‌کند:

- **Transactional messaging:** پیام را به‌عنوان بخشی از تراکنش دیتابیس منتشر می‌کند.
- **تشخیص duplicate message:** consumer مربوط به Eventuate Tram، پیام duplicate را شناسایی و کنار می‌گذارد. همان‌طور که بخش ۳.۳.۶ گفت، این کار برای تضمین اینکه consumer هر پیام را دقیقاً یک بار پردازش کند ضروری است.

حالا APIهای Eventuate Tram را ببینیم.

#### messaging پایه

API پایه‌ی messaging از دو Java interface تشکیل می‌شود: `MessageProducer` و `MessageConsumer`. سرویس producer با interface اول پیام را در message channel منتشر می‌کند:

```java
MessageProducer messageProducer = ...;
String channel = ...;
String payload = ...;
messageProducer.send(destination, MessageBuilder.withPayload(payload).build())
```

سرویس consumer با `MessageConsumer` در پیام‌ها subscribe می‌کند:

```java
MessageConsumer messageConsumer;
messageConsumer.subscribe(subscriberId, Collections.singleton(destination),
     message -> { ... })
```

`MessageProducer` و `MessageConsumer` پایه‌ی APIهای سطح‌بالاتر asynchronous request/response و انتشار domain event هستند.

حالا درباره‌ی publish و subscribe کردن eventها حرف بزنیم.

<!-- source-pdf-page: 132 -->

#### انتشار domain event

Eventuate Tram برای انتشار و مصرف domain eventها API دارد. فصل ۵ توضیح می‌دهد domain eventها eventهایی هستند که یک aggregate یا business object هنگام create، update یا delete شدن منتشر می‌کند. سرویس با interface مربوط به `DomainEventPublisher` یک domain event منتشر می‌کند:

```java
DomainEventPublisher domainEventPublisher;

String accountId = ...;

DomainEvent domainEvent = new AccountDebited(...);

domainEventPublisher.publish("Account", accountId, Collections.singletonList(
     domainEvent));
```

سرویس با `DomainEventDispatcher`، domain eventها را مصرف می‌کند:

```java
DomainEventHandlers domainEventHandlers = DomainEventHandlersBuilder
            .forAggregateType("Order")
            .onEvent(AccountDebited.class, domainEvent -> { ... })
            .build();

new DomainEventDispatcher("eventDispatcherId",
            domainEventHandlers,
            messageConsumer);
```

event تنها الگوی سطح‌بالای messaging نیست که Eventuate Tram پشتیبانی می‌کند؛ command/reply هم پشتیبانی می‌شود.

#### messaging مبتنی بر command/reply

client با interface مربوط به `CommandProducer` می‌تواند command message به سرویس بفرستد:

```java
CommandProducer commandProducer = ...;

Map<String, String> extraMessageHeaders = Collections.emptyMap();

String commandId = commandProducer.send("CustomerCommandChannel",
        new DoSomethingCommand(),
        "ReplyToChannel",
        extraMessageHeaders);
```

سرویس command messageها را با class مربوط به `CommandDispatcher` مصرف می‌کند. این class با interface مربوط به `MessageConsumer` در eventهای مشخص subscribe می‌کند و هر command message را به handler method مناسب می‌فرستد:

```java
CommandHandlers commandHandlers = CommandHandlersBuilder
            .fromChannel(commandChannel)
            .onMessage(DoSomethingCommand.class, (command) ->
                 { ... ; return withSuccess(); })
            .build();
```

<!-- source-pdf-page: 133 -->

```java
CommandDispatcher dispatcher = new CommandDispatcher("subscribeId",
     commandHandlers, messageConsumer, messageProducer);
```

در سراسر کتاب example codeهایی خواهید دید که برای ارسال و دریافت پیام از این APIها استفاده می‌کنند.

همان‌طور که دیدید، Eventuate Tram برای اپلیکیشن‌های Java، transactional messaging را پیاده می‌کند. هم API سطح‌پایین برای ارسال و دریافت transactional پیام دارد و هم APIهای سطح‌بالا برای انتشار و مصرف domain event و ارسال و پردازش command.

حالا رویکردی در طراحی سرویس را بررسی کنیم که با asynchronous messaging، availability را بهتر می‌کند.

## ۳.۴ استفاده از asynchronous messaging برای بهبود availability

همان‌طور که دیدید، سازوکارهای مختلف IPC، trade-offهای متفاوتی دارند. یکی از این trade-offها اثر انتخاب IPC بر availability است. در این بخش می‌بینید ارتباط synchronous با سرویس‌های دیگر هنگام رسیدگی به request، availability اپلیکیشن را کم می‌کند. پس باید سرویس‌ها را طوری طراحی کنید که هرجا ممکن است از asynchronous messaging استفاده کنند.

اول مشکل ارتباط synchronous و اثرش بر availability را ببینیم.

### ۳.۴.۱ ارتباط synchronous، availability را کاهش می‌دهد

REST سازوکار IPC بسیار محبوبی است و شاید وسوسه شوید برای ارتباط بین سرویس‌ها از آن استفاده کنید. مشکل REST این است که protocolی synchronous است: HTTP client باید منتظر response سرویس بماند. هرگاه سرویس‌ها با protocol synchronous ارتباط برقرار کنند، availability اپلیکیشن کمتر می‌شود.

برای فهم دلیلش scenario شکل ۳.۱۵ را در نظر بگیرید. Order Service برای ساختن Order یک REST API دارد. این سرویس برای validate کردن Order، سرویس‌های Consumer و Restaurant را فرا می‌خواند که هردو REST API دارند.

![شکل ۳.۱۵](images/chapter-3/figure-3-15.png)

**شکل ۳.۱۵ —** Order Service با REST سرویس‌های دیگر را فرا می‌خواند. این روش سرراست است، اما همه‌ی سرویس‌ها باید هم‌زمان available باشند و همین availability API را کاهش می‌دهد.

<!-- source-pdf-page: 134 -->

توالی ساختن order چنین است:

1. client یک HTTP request از نوع `POST /orders` برای Order Service می‌فرستد.
2. Order Service با HTTP request از نوع `GET /consumers/id` به Consumer Service، اطلاعات consumer را می‌گیرد.
3. Order Service با HTTP request از نوع `GET /restaurant/id` به Restaurant Service، اطلاعات restaurant را می‌گیرد.
4. Order Taking با اطلاعات consumer و restaurant، request را validate می‌کند.
5. Order Taking یک Order می‌سازد.
6. Order Taking یک HTTP response به client می‌فرستد.

چون این سرویس‌ها از HTTP استفاده می‌کنند، برای پردازش request مربوط به `CreateOrder` در FTGO همگی باید هم‌زمان available باشند. اگر یکی از سه سرویس از کار بیفتد، FTGO نمی‌تواند order بسازد. از نظر ریاضی، availability هر system operation حاصل‌ضرب availability سرویس‌هایی است که آن operation فرا می‌خواند. اگر Order Service و دو سرویس فراخوانی‌شده هرکدام ۹۹٫۵٪ availability داشته باشند، availability کلی برابر `(99.5%)^3 = 98.5%` است که به‌وضوح کمتر است. هر سرویس اضافه‌ای که در رسیدگی به request شرکت کند، availability را باز هم پایین‌تر می‌آورد.

این مشکل مخصوص REST نیست. هرگاه سرویس فقط بعد از گرفتن response از سرویس دیگر بتواند به client پاسخ دهد، availability کم می‌شود؛ حتی اگر سرویس‌ها به سبک request/response روی asynchronous messaging ارتباط داشته باشند. مثلاً اگر Order Service از راه message broker به Consumer Service پیام بفرستد و منتظر response بماند، availability آن باز هم کاهش پیدا می‌کند.

برای بیشینه کردن availability باید ارتباط synchronous را به حداقل برسانید. ببینیم چطور.

### ۳.۴.۲ حذف تعامل synchronous

چند راه برای کاهش ارتباط synchronous با سرویس‌های دیگر هنگام رسیدگی به requestهای synchronous وجود دارد. یک راه این است که صورت مسئله را با تعریف سرویس‌هایی که فقط asynchronous API دارند حذف کنید، اما همیشه ممکن نیست. مثلاً APIهای public معمولاً RESTful هستند و سرویس گاهی ناچار است synchronous API داشته باشد.

خوشبختانه می‌شود request synchronous را بدون فرستادن request synchronous مدیریت کرد. گزینه‌ها را بررسی کنیم.

#### استفاده از interaction styleهای asynchronous

در حالت ایدئال همه‌ی تعامل‌ها باید از interaction styleهای asynchronous استفاده کنند. فرض کنید client اپلیکیشن FTGO برای ساختن order از asynchronous request/asynchronous response استفاده کند. client با ارسال request message به Order Service، order می‌سازد.

<!-- source-pdf-page: 135 -->

این سرویس سپس به‌صورت asynchronous با سرویس‌های دیگر پیام ردوبدل می‌کند و در نهایت reply message را به client می‌فرستد. شکل ۳.۱۶ این طراحی را نشان می‌دهد.

![شکل ۳.۱۶](images/chapter-3/figure-3-16.png)

**شکل ۳.۱۶ —** اگر سرویس‌های FTGO به‌جای فراخوانی synchronous از asynchronous messaging استفاده کنند، availability اپلیکیشن بیشتر می‌شود.

client و سرویس‌ها با فرستادن پیام از راه messaging channelها به‌صورت asynchronous ارتباط دارند. هیچ شرکت‌کننده‌ای برای response block نمی‌شود.

این معماری بسیار resilient است، چون message broker پیام‌ها را تا زمان مصرف buffer می‌کند. مشکل اینجاست که سرویس‌ها اغلب external API مبتنی بر protocol synchronous مثل REST دارند و باید فوراً به request پاسخ دهند.

اگر سرویس synchronous API داشته باشد، یک راه بهبود availability تکثیر دیتا است. ببینیم چطور.

#### تکثیر دیتا

یک راه کاهش requestهای synchronous هنگام پردازش، تکثیر دیتاست. سرویس replicaای از دیتای لازم برای پردازش requestها نگه می‌دارد و با subscribe کردن در eventهای منتشرشده توسط مالک دیتا، replica را به‌روز نگه می‌دارد. مثلاً Order Service می‌تواند replicaای از دیتای Consumer Service و Restaurant Service نگه دارد. در نتیجه می‌تواند بدون تعامل با آن سرویس‌ها request ساخت order را مدیریت کند. شکل ۳.۱۷ این طراحی را نشان می‌دهد.

Consumer Service و Restaurant Service با هر تغییر دیتا event منتشر می‌کنند. Order Service در آن eventها subscribe می‌کند و replica خودش را به‌روزرسانی می‌کند.

در بعضی وضعیت‌ها تکثیر دیتا مفید است. مثلاً فصل ۵ توضیح می‌دهد Order Service چطور دیتای Restaurant Service را تکثیر می‌کند تا menu itemها را validate و قیمت‌گذاری کند. یکی از معایب replication این است که گاهی باید حجم زیادی دیتا تکثیر شود که ناکارآمد است. مثلاً به‌دلیل تعداد زیاد consumerها شاید نگه‌داری replica از دیتای Consumer Service در Order Service عملی نباشد. مشکل دیگر

<!-- source-pdf-page: 136 -->

![شکل ۳.۱۷](images/chapter-3/figure-3-17.png)

**شکل ۳.۱۷ —** Order Service خودبسنده است، چون replicaهایی از دیتای consumer و restaurant دارد.

replication این است که مسئله‌ی update کردن دیتای متعلق به سرویس‌های دیگر را حل نمی‌کند.

یک راه حل این مسئله آن است که سرویس تعامل با دیگر سرویس‌ها را به بعد از پاسخ دادن به client موکول کند. حالا ببینیم چطور.

#### تکمیل پردازش پس از برگرداندن response

راه دیگر حذف ارتباط synchronous هنگام پردازش request این است که سرویس چنین عمل کند:

1. request را فقط با دیتای local validate کند.
2. دیتابیس خودش را update کند و پیام‌ها را هم در جدول `OUTBOX` بگذارد.
3. response را به client برگرداند.

سرویس هنگام رسیدگی به request، هیچ سرویس دیگری را به‌صورت synchronous فرا نمی‌خواند؛ در عوض به‌صورت asynchronous برایشان پیام می‌فرستد. این رویکرد loosely coupled بودن سرویس‌ها را تضمین می‌کند و، همان‌طور که در فصل بعد می‌بینید، اغلب با saga پیاده می‌شود.

مثلاً اگر Order Service از این روش استفاده کند، order را در state برابر `PENDING` می‌سازد و سپس با تبادل پیام با سرویس‌های دیگر، آن را به‌صورت asynchronous validate می‌کند. شکل ۳.۱۸ اتفاق‌های زمان فراخوانی `createOrder()` را نشان می‌دهد:

1. Order Service یک Order در state برابر `PENDING` می‌سازد.
2. Order Service response شامل order ID را به client برمی‌گرداند.
3. Order Service پیام `ValidateConsumerInfo` را به Consumer Service می‌فرستد.

<!-- source-pdf-page: 137 -->

![شکل ۳.۱۸](images/chapter-3/figure-3-18.png)

**شکل ۳.۱۸ —** Order Service بدون فراخوانی هیچ سرویس دیگری order می‌سازد. سپس Order تازه را با تبادل asynchronous پیام با سرویس‌هایی مثل Consumer Service و Restaurant Service، validate می‌کند.

4. Order Service پیام `ValidateOrderDetails` را به Restaurant Service می‌فرستد.
5. Consumer Service پیام `ValidateConsumerInfo` را می‌گیرد، بررسی می‌کند consumer اجازه‌ی ثبت order دارد و پیام `ConsumerValidated` را به Order Service می‌فرستد.
6. Restaurant Service پیام `ValidateOrderDetails` را می‌گیرد، معتبر بودن menu itemها و امکان delivery به delivery address را بررسی می‌کند و پیام `OrderDetailsValidated` را به Order Service می‌فرستد.
7. Order Service پیام‌های `ConsumerValidated` و `OrderDetailsValidated` را می‌گیرد و state سفارش را به `VALIDATED` تغییر می‌دهد.
8. ...

Order Service می‌تواند دو پیام `ConsumerValidated` و `OrderDetailsValidated` را با هر ترتیبی دریافت کند. با تغییر state سفارش، ثبت می‌کند کدام پیام زودتر رسیده است. اگر `ConsumerValidated` اول برسد، state را به `CONSUMER_VALIDATED` تغییر می‌دهد؛ اگر `OrderDetailsValidated` اول برسد، state به `ORDER_DETAILS_VALIDATED` می‌رود. Order Service پس از رسیدن پیام دیگر، state مربوط به Order را به `VALIDATED` تغییر می‌دهد.

<!-- source-pdf-page: 138 -->

پس از validate شدن Order، سرویس بقیه‌ی فرایند ساخت order را که در فصل بعد بررسی می‌شود تکمیل می‌کند. مزیت این رویکرد این است که حتی اگر مثلاً Consumer Service از کار افتاده باشد، Order Service باز هم order می‌سازد و به client پاسخ می‌دهد. Consumer Service سرانجام دوباره بالا می‌آید، پیام‌های داخل queue را پردازش می‌کند و orderها validate می‌شوند.

ضعف پاسخ دادن پیش از تکمیل کامل request این است که client را پیچیده‌تر می‌کند. مثلاً Order Service هنگام response دادن، تضمین بسیار محدودی درباره‌ی state سفارش تازه می‌دهد. order را می‌سازد و پیش از validate کردن آن و authorize کردن credit card مشتری، فوراً برمی‌گردد. بنابراین client برای فهمیدن موفقیت ساخت order باید به‌صورت دوره‌ای poll کند یا Order Service برایش notification message بفرستد. با وجود پیچیده به نظر رسیدن، در بسیاری شرایط این رویکرد ترجیح داده می‌شود؛ مخصوصاً چون مسئله‌ی مدیریت distributed transaction را هم حل می‌کند که در فصل بعد بررسی می‌کنم. فصل‌های ۴ و ۵ نحوه‌ی استفاده‌ی Order Service از این روش را توضیح می‌دهند.

## جمع‌بندی

- معماری میکروسرویس، معماری توزیع‌شده است؛ بنابراین ارتباط بین‌پردازشی نقشی کلیدی دارد.
- تکامل API سرویس باید با دقت مدیریت شود. تغییرهای backward-compatible آسان‌ترند چون روی clientها اثر ندارند. اگر breaking change بدهید، سرویس معمولاً باید تا زمان upgrade شدن clientها هردو نسخه‌ی قدیم و جدید را پشتیبانی کند.
- تکنولوژی‌های IPC فراوان‌اند و هرکدام trade-offهای متفاوتی دارند. یکی از تصمیم‌های کلیدی، انتخاب میان الگوی synchronous Remote procedure invocation و الگوی asynchronous Messaging است. protocolهای synchronous مبتنی بر RPI مثل REST ساده‌ترند، اما برای افزایش availability بهتر است سرویس‌ها با asynchronous messaging ارتباط برقرار کنند.
- برای جلوگیری از پخش زنجیره‌ای failure در سیستم، client سرویس که از protocol synchronous استفاده می‌کند باید partial failure را مدیریت کند؛ یعنی حالتی که سرویس فراخوانی‌شده از کار افتاده یا latency زیادی دارد. باید برای requestها timeout بگذارد، تعداد requestهای outstanding را محدود کند و با الگوی Circuit breaker از فراخوانی سرویس failing دوری کند.
- معماری مبتنی بر protocolهای synchronous باید سازوکار service discovery داشته باشد تا client بتواند network location یک instance سرویس را پیدا کند. ساده‌ترین راه، استفاده از discovery ارائه‌شده توسط platform است: الگوهای Server-side discovery و 3rd party registration. گزینه‌ی دیگر، service discovery در سطح اپلیکیشن است: الگوهای Client-side discovery و Self registration.

<!-- source-pdf-page: 139 -->

  این روش کار بیشتری می‌برد، اما scenario اجرای سرویس‌ها روی چند deployment platform را پوشش می‌دهد.
- برای طراحی معماری مبتنی بر messaging بهتر است از مدل پیام‌ها و channelها استفاده کنید که جزئیات سیستم messaging زیرین را انتزاع می‌کند. بعد می‌توانید طراحی را روی زیرساخت messaging مشخصی نگاشت کنید که معمولاً مبتنی بر message broker است.
- یکی از چالش‌های کلیدی messaging، update اتمیک دیتابیس و انتشار پیام است. راه‌حل خوب، الگوی Transactional outbox است: ابتدا پیام را به‌عنوان بخشی از تراکنش دیتابیس در خود دیتابیس بنویسید. سپس process جداگانه‌ای با الگوی Polling publisher یا Transaction log tailing پیام را از دیتابیس می‌گیرد و در message broker منتشر می‌کند.
