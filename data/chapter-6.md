# فصل شش: توسعه‌ی منطق کسب‌وکار با Event Sourcing

<!-- source-pdf-page: 213 -->

## در این فصل می‌خوانید

- چطور با الگوی Event Sourcing منطق کسب‌وکار را توسعه دهیم
- چطور یک event store پیاده‌سازی کنیم
- چطور Sagaها را با منطق کسب‌وکار مبتنی بر Event Sourcing یکپارچه کنیم
- چطور saga orchestratorها را با Event Sourcing پیاده‌سازی کنیم

مری از ایده‌ای که در فصل ۵ مطرح شد خوشش آمده بود: اینکه منطق کسب‌وکار را به‌صورت مجموعه‌ای از aggregateهای DDD ساختاربندی کنیم که domain event منتشر می‌کنند. می‌توانست تصور کند استفاده از این eventها در معماری میکروسرویس چقدر مفید خواهد بود. مری قصد داشت برای پیاده‌سازی Sagaهای مبتنی بر choreography از eventها استفاده کند؛ Sagaهایی که سازگاری دیتا میان سرویس‌ها را حفظ می‌کنند و در فصل ۴ توضیح داده شدند. همچنین انتظار داشت از viewهای CQRS استفاده کند؛ replicaهایی که از query کارآمد پشتیبانی می‌کنند و در فصل ۷ توضیح داده می‌شوند.

بااین‌حال، نگران بود منطق انتشار event مستعد خطا باشد. از یک طرف این منطق نسبتاً سرراست است. هر متد aggregate که وضعیت آن را مقداردهی اولیه می‌کند یا تغییر می‌دهد، فهرستی از eventها برمی‌گرداند. بعد domain service آن eventها را منتشر می‌کند. اما از طرف دیگر،

<!-- source-pdf-page: 214 -->

منطق انتشار event به منطق کسب‌وکار وصله شده است. حتی اگر توسعه‌دهنده فراموش کند eventی منتشر کند، منطق کسب‌وکار همچنان کار می‌کند. مری نگران بود این روش انتشار event به منبع bug تبدیل شود.

مری سال‌ها پیش با Event Sourcing آشنا شده بود؛ روشی eventمحور برای نوشتن منطق کسب‌وکار و persist کردن domain objectها. آن زمان مزیت‌های متعددش، از جمله حفظ تاریخچه‌ی کامل تغییرهای یک aggregate، برایش جذاب بود، اما Event Sourcing در حد موضوعی کنجکاوی‌برانگیز باقی ماند. حالا با توجه به اهمیت domain eventها در معماری میکروسرویس، از خودش می‌پرسید آیا بررسی استفاده از Event Sourcing در اپلیکیشن FTGO ارزشش را دارد یا نه. به‌هرحال Event Sourcing با تضمین انتشار event در هر بار ساخت یا update شدن aggregate، یکی از سرچشمه‌های خطاهای برنامه‌نویسی را حذف می‌کند.

این فصل را با توضیح سازوکار Event Sourcing و شیوه‌ی استفاده از آن برای نوشتن منطق کسب‌وکار شروع می‌کنم. توضیح می‌دهم Event Sourcing چطور هر aggregate را به‌شکل دنباله‌ای از eventها در چیزی به نام event store نگه می‌دارد. مزایا و معایب Event Sourcing را بررسی می‌کنم و سراغ پیاده‌سازی event store می‌روم. یک framework ساده برای نوشتن منطق کسب‌وکار مبتنی بر Event Sourcing معرفی می‌کنم. بعد توضیح می‌دهم چرا Event Sourcing پایه‌ی خوبی برای پیاده‌سازی Sagaهاست. بیایید با روش توسعه‌ی منطق کسب‌وکار به کمک Event Sourcing شروع کنیم.

## ۶.۱ توسعه‌ی منطق کسب‌وکار با Event Sourcing

Event Sourcing روش متفاوتی برای ساختاربندی منطق کسب‌وکار و persist کردن aggregateهاست. این روش aggregate را به‌صورت دنباله‌ای از eventها persist می‌کند. هر event نماینده‌ی تغییری در وضعیت aggregate است. اپلیکیشن با replay کردن eventها، وضعیت فعلی aggregate را دوباره می‌سازد.

> **Pattern: Event Sourcing**
>
> aggregate را به‌صورت دنباله‌ای از domain eventها persist کنید که تغییرهای وضعیت را نمایش می‌دهند. [شرح الگو](http://microservices.io/patterns/data/event-sourcing.html)

Event Sourcing چند مزیت مهم دارد. برای نمونه تاریخچه‌ی aggregateها را حفظ می‌کند که برای audit و اهداف قانونی ارزشمند است. domain eventها را نیز قابل‌اعتماد منتشر می‌کند؛ قابلیتی که به‌خصوص در معماری میکروسرویس مفید است. Event Sourcing معایبی هم دارد. چون روش متفاوتی برای نوشتن منطق کسب‌وکار است، یادگیری‌اش زمان می‌برد. علاوه بر این، query گرفتن از event store اغلب دشوار است و ناچار می‌شوید از الگوی CQRS استفاده کنید که در فصل ۷ توضیح داده می‌شود.

این بخش را با شرح محدودیت‌های persistence سنتی آغاز می‌کنم. سپس Event Sourcing را با جزئیات توضیح می‌دهم و می‌گویم چطور بر آن محدودیت‌ها غلبه می‌کند. بعد نشان می‌دهم aggregate مربوط به `Order` را چطور با Event Sourcing پیاده‌سازی کنیم. در پایان هم مزایا و معایب Event Sourcing را بررسی می‌کنم.

اول سراغ محدودیت‌های رویکرد سنتی persistence برویم.

<!-- source-pdf-page: 215 -->

### ۶.۱.۱ دردسرهای persistence سنتی

رویکرد سنتی persistence، classها را به tableهای دیتابیس، fieldهای آن classها را به columnهای table و instanceهای آن classها را به rowهای table نگاشت می‌کند. برای نمونه شکل ۶.۱ نشان می‌دهد aggregate مربوط به `Order` که در فصل ۵ توضیح داده شد چطور به table مربوط به `ORDER` نگاشت می‌شود. `OrderLineItem`هایش نیز به table مربوط به `ORDER_LINE_ITEM` نگاشت می‌شوند.

![شکل ۶.۱](images/chapter-6/figure-6-1.png)

**شکل ۶.۱ — رویکرد سنتی persistence، classها را به table و objectها را به row نگاشت می‌کند.**

اپلیکیشن یک instance از سفارش را به‌شکل rowهایی در tableهای `ORDER` و `ORDER_LINE_ITEM` persist می‌کند. ممکن است این کار را با یک framework مربوط به ORM مثل JPA یا framework سطح پایین‌تری مثل MyBATIS انجام دهد.

واضح است که این رویکرد خوب کار می‌کند، چون بیشتر اپلیکیشن‌های سازمانی دیتا را به همین شکل ذخیره می‌کنند. اما چند عیب و محدودیت دارد:

- ناسازگاری Object-Relational یا O/R impedance mismatch
- نبود تاریخچه‌ی aggregate
- خسته‌کننده و مستعد خطا بودن پیاده‌سازی audit logging
- وصله شدن انتشار event به منطق کسب‌وکار

بیایید هریک از این مشکل‌ها را بررسی کنیم و از مشکل O/R impedance mismatch شروع کنیم.

#### ناسازگاری Object-Relational

یکی از مشکل‌های قدیمی، مسئله‌ای است که O/R impedance mismatch نامیده می‌شود. میان schema جدولی relational و ساختار گرافی یک domain model غنی با رابطه‌های پیچیده‌اش، ناسازگاری مفهومی بنیادی‌ای وجود دارد. بخشی از این مسئله را می‌توان در بحث‌های دوقطبی درباره‌ی مناسب بودن frameworkهای Object/Relational Mapping یا ORM دید. برای نمونه تد نیوارد گفته است: «Object-Relational Mapping، ویتنام علوم کامپیوتر است.» ([منبع](http://blogs.tedneward.com/post/the-vietnam-of-computer-science/)) انصافاً خودم با Hibernate اپلیکیشن‌هایی را با موفقیت توسعه داده‌ام که

<!-- source-pdf-page: 216 -->

schema دیتابیسشان از object model مشتق شده بود. اما مشکل‌ها عمیق‌تر از محدودیت‌های هر framework خاص ORM هستند.

#### نبود تاریخچه‌ی aggregate

یکی دیگر از محدودیت‌های persistence سنتی این است که فقط وضعیت فعلی aggregate را ذخیره می‌کند. وقتی aggregate update شود، وضعیت قبلی‌اش از دست می‌رود. اگر اپلیکیشن، مثلاً برای اهداف قانونی، مجبور باشد تاریخچه‌ی aggregate را حفظ کند، توسعه‌دهندگان باید این سازوکار را خودشان پیاده‌سازی کنند. پیاده‌سازی سازوکار تاریخچه‌ی aggregate وقت‌گیر است و مستلزم تکرار codeای است که باید با منطق کسب‌وکار هماهنگ بماند.

#### پیاده‌سازی audit logging خسته‌کننده و مستعد خطاست

مسئله‌ی دیگر audit logging است. خیلی از اپلیکیشن‌ها باید audit logای نگه دارند که ثبت کند کدام کاربران aggregate را تغییر داده‌اند. بعضی اپلیکیشن‌ها به دلایل امنیتی یا قانونی به audit نیاز دارند. در اپلیکیشن‌های دیگر، تاریخچه‌ی کارهای کاربر feature مهمی است. برای نمونه issue trackerها و اپلیکیشن‌های مدیریت task مثل آسانا و جیرا تاریخچه‌ی تغییر taskها و issueها را نمایش می‌دهند. چالش پیاده‌سازی audit این است که علاوه بر وقت‌گیر بودن، code مربوط به audit logging ممکن است از منطق کسب‌وکار فاصله بگیرد و bug ایجاد کند.

#### انتشار event به منطق کسب‌وکار وصله شده است

یکی دیگر از محدودیت‌های persistence سنتی این است که معمولاً از انتشار domain event پشتیبانی نمی‌کند. domain eventها که در فصل ۵ بررسی شدند، eventهایی‌اند که aggregate هنگام تغییر وضعیتش منتشر می‌کند. آن‌ها سازوکار مفیدی برای همگام‌سازی دیتا و ارسال notification در معماری میکروسرویس هستند. بعضی frameworkهای ORM مثل Hibernate می‌توانند هنگام تغییر data objectها callbackهایی را صدا بزنند که اپلیکیشن فراهم کرده است. اما از انتشار خودکار پیام در همان تراکنشی که دیتا را update می‌کند پشتیبانی نمی‌شود. در نتیجه، درست مثل تاریخچه و audit، توسعه‌دهندگان باید منطق تولید event را به سیستم وصله کنند و این خطر وجود دارد که آن منطق با منطق کسب‌وکار هماهنگ نماند. خوشبختانه برای این مشکل‌ها راه‌حلی وجود دارد: Event Sourcing.

### ۶.۱.۲ مروری بر Event Sourcing

Event Sourcing تکنیکی eventمحور برای پیاده‌سازی منطق کسب‌وکار و persist کردن aggregateهاست. aggregate در دیتابیس به‌صورت مجموعه‌ای از eventها ذخیره می‌شود. هر event نماینده‌ی تغییری در وضعیت aggregate است. منطق کسب‌وکار aggregate حول الزام تولید و مصرف این eventها ساختاربندی می‌شود. بیایید ببینیم چطور کار می‌کند.

#### Event Sourcing با استفاده از eventها aggregateها را persist می‌کند

پیش‌تر در بخش ۶.۱.۱ گفتم persistence سنتی چطور aggregateها را به table، fieldهایشان را به column و instanceهایشان را به row نگاشت می‌کند. Event Sourcing رویکرد بسیار متفاوتی برای persist کردن aggregateهاست که بر مفهوم domain event بنا شده است. این روش هر aggregate را به‌صورت دنباله‌ای از eventها در دیتابیسی به نام event store نگه می‌دارد.

<!-- source-pdf-page: 217 -->

برای نمونه aggregate مربوط به `Order` را در نظر بگیرید. همان‌طور که شکل ۶.۲ نشان می‌دهد، Event Sourcing به‌جای ذخیره‌ی هر `Order` در قالب یک row از table مربوط به `ORDER`، هر aggregate مربوط به `Order` را به‌شکل یک یا چند row در table مربوط به `EVENTS` نگه می‌دارد. هر row یک domain event است؛ مثل `OrderCreated`،‏ `OrderApproved`،‏ `OrderShipped` و غیره.

![شکل ۶.۲](images/chapter-6/figure-6-2.png)

**شکل ۶.۲ — Event Sourcing هر aggregate را به‌صورت دنباله‌ای از eventها persist می‌کند:** برای نمونه اپلیکیشن مبتنی بر RDBMS می‌تواند eventها را در table مربوط به `EVENTS` ذخیره کند.

وقتی اپلیکیشن aggregateای می‌سازد یا update می‌کند، eventهایی را که aggregate منتشر کرده در table مربوط به `EVENTS` درج می‌کند. اپلیکیشن برای load کردن aggregate از event store، eventهایش را می‌گیرد و آن‌ها را replay می‌کند. به‌طور مشخص، load کردن aggregate سه گام دارد:

1. load کردن eventهای aggregate
2. ساختن instanceای از aggregate با default constructor آن
3. پیمایش eventها و فراخوانی `apply()`

برای نمونه framework مربوط به Eventuate Client که بعدتر در بخش ۶.۲.۲ بررسی می‌شود، برای بازسازی aggregate از codeای شبیه این استفاده می‌کند:

```java
Class aggregateClass = ...;
Aggregate aggregate = aggregateClass.newInstance();
for (Event event : events) {
  aggregate = aggregate.applyEvent(event);
}
// use aggregate...
```

این code یک instance از class می‌سازد و با پیمایش eventها، متد `applyEvent()` مربوط به aggregate را فراخوانی می‌کند. اگر با functional programming آشنا باشید، احتمالاً این کار را به‌عنوان operation مربوط به fold یا reduce می‌شناسید.

<!-- source-pdf-page: 218 -->

شاید بازسازی وضعیت in-memory یک aggregate با load و replay کردن eventها عجیب و ناآشنا به نظر برسد. اما از بعضی جهت‌ها چندان با روش load کردن entity توسط frameworkهای ORM مثل JPA یا Hibernate فرق ندارد. framework مربوط به ORM برای load کردن object، یک یا چند عبارت `SELECT` اجرا می‌کند تا وضعیت persistشده‌ی فعلی را بگیرد و با default constructorها objectها را instantiate کند. بعد با reflection آن objectها را مقداردهی اولیه می‌کند. تفاوت Event Sourcing در این است که بازسازی وضعیت in-memory با eventها انجام می‌شود.

حالا الزامات Event Sourcing برای domain eventها را بررسی کنیم.

#### eventها نماینده‌ی تغییر وضعیت‌اند

فصل ۵ domain eventها را سازوکاری برای آگاه کردن subscriberها از تغییرهای aggregate تعریف می‌کند. eventها می‌توانند دیتای حداقلی، مثلاً فقط ID مربوط به aggregate، داشته باشند یا با دیتایی غنی شوند که برای یک مصرف‌کننده‌ی معمولی مفید است. برای نمونه Order Service می‌تواند هنگام ساخت یک سفارش event مربوط به `OrderCreated` را منتشر کند. event مربوط به `OrderCreated` شاید فقط `orderId` را داشته باشد. یا می‌تواند کل سفارش را در خود جای دهد تا مصرف‌کنندگان event مجبور نباشند دیتا را از Order Service بگیرند. نیازهای مصرف‌کنندگان تعیین می‌کند چه eventهایی منتشر شوند و چه محتوایی داشته باشند. اما در Event Sourcing، این خود aggregate است که پیش از هر چیز eventها و ساختارشان را تعیین می‌کند.

در Event Sourcing، eventها اختیاری نیستند. هر تغییر وضعیت aggregate، از جمله ساخته شدن آن، با یک domain event نمایش داده می‌شود. هر وقت وضعیت aggregate تغییر کند، باید eventی منتشر کند. مثلاً aggregate مربوط به `Order` هنگام ساخته شدن باید event مربوط به `OrderCreated` را منتشر کند و در هر update نیز eventی از خانواده‌ی `Order*` بسازد. این الزام خیلی سخت‌گیرانه‌تر از قبل است؛ زمانی که aggregate فقط eventهای موردعلاقه‌ی مصرف‌کنندگان را منتشر می‌کرد.

علاوه بر این، event باید دیتایی را داشته باشد که aggregate برای انجام state transition لازم دارد. وضعیت aggregate از مقدار fieldهای objectهایی تشکیل می‌شود که aggregate را می‌سازند. تغییر وضعیت ممکن است به سادگی تغییر مقدار field یک object، مثل `Order.state`، باشد. یا می‌تواند شامل افزودن یا حذف objectها باشد؛ مثل بازبینی line itemهای یک `Order`.

فرض کنید همان‌طور که شکل ۶.۳ نشان می‌دهد، وضعیت فعلی aggregate برابر `S` و وضعیت جدید برابر `S'` است. event مربوط به `E` که این تغییر وضعیت را نمایش می‌دهد باید دیتایی داشته باشد که اگر `Order` در وضعیت `S` بود، فراخوانی `order.apply(E)` آن را به وضعیت `S'` ببرد. در بخش بعد می‌بینید `apply()` متدی است که تغییر وضعیت نمایش‌داده‌شده با event را انجام می‌دهد.

بعضی eventها مثل `OrderShipped` دیتای کم یا هیچ دیتایی ندارند و فقط state transition را نمایش می‌دهند. متد `apply()` با تغییر field مربوط به status در `Order` به `SHIPPED`، event مربوط به `OrderShipped` را مدیریت می‌کند. اما eventهای دیگر دیتای زیادی دارند. برای نمونه event مربوط به `OrderCreated` باید همه‌ی دیتای لازم برای مقداردهی اولیه‌ی `Order` توسط متد `apply()` را داشته باشد؛ از جمله line itemها، اطلاعات پرداخت، اطلاعات delivery و غیره. چون eventها برای persist کردن aggregate استفاده می‌شوند، دیگر نمی‌توانید event حداقلی `OrderCreated` را به کار ببرید که فقط `orderId` دارد.

<!-- source-pdf-page: 219 -->

![شکل ۶.۳](images/chapter-6/figure-6-3.png)

**شکل ۶.۳ — اعمال event مربوط به `E` روی `Order` در وضعیت `S` باید وضعیت آن را به `S'` تغییر دهد:** event باید دیتای لازم برای انجام این تغییر وضعیت را داشته باشد.

#### متدهای aggregate همه حول eventها می‌چرخند

منطق کسب‌وکار برای رسیدگی به درخواست update یک aggregate، متد commandای را روی aggregate root فراخوانی می‌کند. در اپلیکیشن سنتی، متد command معمولاً argumentهایش را اعتبارسنجی می‌کند و بعد یک یا چند field مربوط به aggregate را update می‌کند. متدهای command در اپلیکیشن مبتنی بر Event Sourcing متفاوت عمل می‌کنند، چون باید event تولید کنند. همان‌طور که شکل ۶.۴ نشان می‌دهد، نتیجه‌ی فراخوانی متد command یک aggregate، دنباله‌ای از eventهاست که تغییرهای لازم وضعیت را نمایش می‌دهد. این eventها در دیتابیس persist می‌شوند و برای update وضعیت روی aggregate اعمال می‌شوند.

![شکل ۶.۴](images/chapter-6/figure-6-4.png)

**شکل ۶.۴ — پردازش command بدون تغییر وضعیت aggregate، event تولید می‌کند:** aggregate با اعمال event update می‌شود.

الزام تولید و اعمال eventها مستلزم بازساختاربندی منطق کسب‌وکار است؛ هرچند بازساختاربندی‌ای مکانیکی. Event Sourcing یک متد command را به دو یا چند متد refactor می‌کند. متد اول یک command object را به‌عنوان parameter می‌گیرد که نماینده‌ی درخواست است و تعیین می‌کند چه تغییرهایی باید در وضعیت انجام شود. argumentهایش را اعتبارسنجی می‌کند و بدون تغییر وضعیت aggregate، فهرستی از eventهای نماینده‌ی تغییرهای وضعیت برمی‌گرداند. اگر command قابل‌اجرا نباشد، این متد معمولاً exception پرتاب می‌کند.

<!-- source-pdf-page: 220 -->

متدهای دیگر هرکدام نوع مشخصی از event را به‌عنوان parameter می‌گیرند و aggregate را update می‌کنند. برای هر event یکی از این متدها وجود دارد. نکته‌ی مهم این است که این متدها نمی‌توانند دچار failure شوند، چون event نماینده‌ی تغییر وضعیتی است که اتفاق افتاده است. هر متد aggregate را بر اساس event update می‌کند.

framework مربوط به Eventuate Client که frameworkای برای Event Sourcing است و در بخش ۶.۲.۲ با جزئیات بیشتری توضیح داده می‌شود، این متدها را `process()` و `apply()` می‌نامد. متد `process()` یک command object را که argumentهای درخواست update در آن قرار دارند به‌عنوان parameter می‌گیرد و فهرستی از eventها برمی‌گرداند. متد `apply()` یک event را به‌عنوان parameter می‌گیرد و `void` برمی‌گرداند. aggregate چند نسخه‌ی overloadشده از این متدها تعریف می‌کند: یک متد `process()` برای هر command class و یک متد `apply()` برای هر نوع eventای که aggregate منتشر می‌کند. شکل ۶.۵ نمونه‌ای را نشان می‌دهد.

![شکل ۶.۵](images/chapter-6/figure-6-5.png)

**شکل ۶.۵ — Event Sourcing متدی را که aggregate را update می‌کند به یک متد `process()` و یک یا چند متد `apply()` تقسیم می‌کند:** متد `process()` یک command می‌گیرد و event برمی‌گرداند؛ متدهای `apply()` نیز event می‌گیرند و aggregate را update می‌کنند.

<!-- source-pdf-page: 221 -->

در این نمونه، متد `reviseOrder()` با یک متد `process()` و یک متد `apply()` جایگزین شده است. متد `process()` یک command از نوع `ReviseOrder` را به‌عنوان parameter می‌گیرد. این command class با اعمال refactoring مربوط به [Introduce Parameter Object](https://refactoring.com/catalog/introduceParameterObject.html) روی متد `reviseOrder()` تعریف شده است. متد `process()` یا event مربوط به `OrderRevisionProposed` را برمی‌گرداند، یا اگر برای بازبینی `Order` دیر شده باشد یا بازبینی پیشنهادی حداقل مبلغ سفارش را رعایت نکند، exception پرتاب می‌کند. متد `apply()` مربوط به event نوع `OrderRevisionProposed` وضعیت `Order` را به `REVISION_PENDING` تغییر می‌دهد.

aggregate با گام‌های زیر ساخته می‌شود:

1. aggregate root را با default constructor آن instantiate کنید.
2. برای تولید eventهای جدید `process()` را فراخوانی کنید.
3. با پیمایش eventهای جدید و فراخوانی `apply()`، aggregate را update کنید.
4. eventهای جدید را در event store ذخیره کنید.

aggregate با گام‌های زیر update می‌شود:

1. eventهای aggregate را از event store load کنید.
2. aggregate root را با default constructor آن instantiate کنید.
3. eventهای loadشده را پیمایش کنید و `apply()` را روی aggregate root فراخوانی کنید.
4. برای تولید eventهای جدید، متد `process()` آن را فراخوانی کنید.
5. با پیمایش eventهای جدید و فراخوانی `apply()`، aggregate را update کنید.
6. eventهای جدید را در event store ذخیره کنید.

برای دیدن این فرایند در عمل، حالا نسخه‌ی مبتنی بر Event Sourcing مربوط به aggregate نوع `Order` را بررسی کنیم.

#### aggregate مربوط به `Order` مبتنی بر Event Sourcing

قطعه‌کد ۶.۱ fieldهای aggregate مربوط به `Order` و متدهای مسئول ساخت آن را نشان می‌دهد. نسخه‌ی مبتنی بر Event Sourcing این aggregate شباهت‌هایی با نسخه‌ی مبتنی بر JPA دارد که در فصل ۵ دیدیم. fieldهایش تقریباً یکسان‌اند و eventهای مشابهی منتشر می‌کند. تفاوت این است که منطق کسب‌وکارش بر پایه‌ی پردازش commandهایی پیاده‌سازی شده که event منتشر می‌کنند و سپس با اعمال آن eventها وضعیت خود را update می‌کند. هر متدی که aggregate مبتنی بر JPA را می‌سازد یا update می‌کند، مثل `createOrder()` و `reviseOrder()`، در نسخه‌ی مبتنی بر Event Sourcing با متدهای `process()` و `apply()` جایگزین شده است.

**قطعه‌کد ۶.۱ — fieldهای aggregate مربوط به `Order` و متدهایی که یک instance را مقداردهی اولیه می‌کنند**

```java
public class Order {

  private OrderState state;
  private Long consumerId;
  private Long restaurantId;
  private OrderLineItems orderLineItems;
  private DeliveryInformation deliveryInformation;
  private PaymentInformation paymentInformation;
  private Money orderMinimum;
```

<!-- source-pdf-page: 222 -->

```java
  public Order() {
  }

  public List<Event> process(CreateOrderCommand command) {
    ... validate command ...
    return events(new OrderCreatedEvent(command.getOrderDetails()));
  }

  public void apply(OrderCreatedEvent event) {
    OrderDetails orderDetails = event.getOrderDetails();
    this.orderLineItems = new OrderLineItems(orderDetails.getLineItems());
    this.orderMinimum = orderDetails.getOrderMinimum();
    this.state = APPROVAL_PENDING;
  }
}
```

متد `process()`،‏ command را اعتبارسنجی می‌کند و یک `OrderCreatedEvent` برمی‌گرداند. متد `apply()` هم با مقداردهی اولیه‌ی fieldهای `Order`،‏ `OrderCreatedEvent` را اعمال می‌کند.

fieldهای این class شبیه fieldهای `Order` مبتنی بر JPA هستند. تنها تفاوت این است که `id` مربوط به aggregate داخل خود aggregate ذخیره نمی‌شود. متدهای `Order` تفاوت زیادی دارند. factory method مربوط به `createOrder()` با متدهای `process()` و `apply()` جایگزین شده است. متد `process()` یک command از نوع `CreateOrder` می‌گیرد و event مربوط به `OrderCreated` را منتشر می‌کند. متد `apply()` نیز `OrderCreated` را می‌گیرد و fieldهای `Order` را مقداردهی اولیه می‌کند.

حالا منطق کسب‌وکار کمی پیچیده‌تر مربوط به بازبینی سفارش را بررسی می‌کنیم. پیش‌تر این منطق از سه متد `reviseOrder()`،‏ `confirmRevision()` و `rejectRevision()` تشکیل می‌شد. نسخه‌ی مبتنی بر Event Sourcing این سه متد را با سه متد `process()` و چند متد `apply()` جایگزین می‌کند. قطعه‌کد بعد نسخه‌ی مبتنی بر Event Sourcing مربوط به `reviseOrder()` و `confirmRevision()` را نشان می‌دهد.

**قطعه‌کد ۶.۲ — متدهای `process()` و `apply()` که aggregate مربوط به `Order` را بازبینی می‌کنند**

```java
public class Order {

  public List<Event> process(ReviseOrder command) {
    OrderRevision orderRevision = command.getOrderRevision();
    switch (state) {
      case APPROVED:
        LineItemQuantityChange change =
                orderLineItems.lineItemQuantityChange(orderRevision);
        if (change.newOrderTotal.isGreaterThanOrEqual(orderMinimum)) {
          throw new OrderMinimumNotMetException();
        }
        return singletonList(new OrderRevisionProposed(orderRevision,
                              change.currentOrderTotal, change.newOrderTotal));

      default:
        throw new UnsupportedStateTransitionException(state);
    }
  }

  public void apply(OrderRevisionProposed event) {
    this.state = REVISION_PENDING;
  }
```

متد `process()` بررسی می‌کند که `Order` قابل‌بازبینی است و سفارش بازبینی‌شده حداقل مبلغ را رعایت می‌کند. متد `apply()` هم وضعیت `Order` را به `REVISION_PENDING` تغییر می‌دهد.

<!-- source-pdf-page: 223 -->

```java
  public List<Event> process(ConfirmReviseOrder command) {
    OrderRevision orderRevision = command.getOrderRevision();
    switch (state) {
      case REVISION_PENDING:
        LineItemQuantityChange licd =
               orderLineItems.lineItemQuantityChange(orderRevision);
        return singletonList(new OrderRevised(orderRevision,
                 licd.currentOrderTotal, licd.newOrderTotal));
      default:
        throw new UnsupportedStateTransitionException(state);
    }
  }

  public void apply(OrderRevised event) {
    OrderRevision orderRevision = event.getOrderRevision();
    if (!orderRevision.getRevisedLineItemQuantities().isEmpty()) {
      orderLineItems.updateLineItems(orderRevision);
    }
    this.state = APPROVED;
  }
}
```

متد `process()` بررسی می‌کند بازبینی قابل‌تأیید است و یک event از نوع `OrderRevised` برمی‌گرداند. متد `apply()` نیز `Order` را بازبینی می‌کند.

همان‌طور که می‌بینید، هر متد با یک متد `process()` و یک یا چند متد `apply()` جایگزین شده است. متد `reviseOrder()` با `process(ReviseOrder)` و `apply(OrderRevisionProposed)` جایگزین شده است. به همین ترتیب، `confirmRevision()` نیز با `process(ConfirmReviseOrder)` و `apply(OrderRevised)` جایگزین شده است.

### ۶.۱.۳ مدیریت updateهای هم‌زمان با optimistic locking

غیرعادی نیست که دو یا چند درخواست هم‌زمان یک aggregate را update کنند. اپلیکیشنی که از persistence سنتی استفاده می‌کند، اغلب با optimistic locking جلوی overwrite شدن تغییرهای یک تراکنش توسط تراکنشی دیگر را می‌گیرد. optimistic locking معمولاً با یک column مربوط به version تشخیص می‌دهد aggregate از زمان خوانده شدن تغییر کرده است یا نه. اپلیکیشن aggregate root را به tableای نگاشت می‌کند که column مربوط به `VERSION` دارد و این مقدار با هر update aggregate افزایش پیدا می‌کند. اپلیکیشن با عبارت `UPDATE` زیر aggregate را update می‌کند:

```sql
UPDATE AGGREGATE_ROOT_TABLE
SET VERSION = VERSION + 1 ...
WHERE VERSION = <original version>
```

این عبارت `UPDATE` فقط زمانی موفق می‌شود که version نسبت به زمان خواندن aggregate تغییر نکرده باشد. اگر دو تراکنش یک aggregate را بخوانند، اولین تراکنشی که آن را update کند موفق می‌شود. دومی دچار failure می‌شود، چون شماره‌ی version تغییر کرده است؛ بنابراین تغییرهای تراکنش اول را ناخواسته overwrite نمی‌کند.

event store هم می‌تواند برای مدیریت updateهای هم‌زمان از optimistic locking استفاده کند. هر instance از aggregate یک version دارد که همراه eventها خوانده می‌شود. وقتی اپلیکیشن eventها را درج می‌کند، event store بررسی می‌کند version تغییر نکرده باشد. یک رویکرد ساده

<!-- source-pdf-page: 224 -->

این است که تعداد eventها را شماره‌ی version در نظر بگیریم. یا همان‌طور که پایین‌تر در بخش ۶.۲ می‌بینید، event store می‌تواند شماره‌ی version صریحی نگه دارد.

### ۶.۱.۴ Event Sourcing و انتشار eventها

اگر دقیق بگوییم، Event Sourcing aggregateها را به‌صورت event persist می‌کند و وضعیت فعلی آن‌ها را از روی همان eventها بازمی‌سازد. می‌توانید از Event Sourcing به‌عنوان سازوکاری قابل‌اعتماد برای انتشار event هم استفاده کنید. ذخیره کردن event در event store ذاتاً operationی atomic است. باید سازوکاری پیاده‌سازی کنیم که همه‌ی eventهای persistشده را به مصرف‌کنندگان علاقه‌مند تحویل دهد.

فصل ۳ دو سازوکار متفاوت، یعنی polling و transaction log tailing، را برای انتشار پیام‌هایی توضیح می‌دهد که به‌عنوان بخشی از یک تراکنش در دیتابیس درج می‌شوند. اپلیکیشن مبتنی بر Event Sourcing می‌تواند با یکی از این سازوکارها event منتشر کند. تفاوت اصلی این است که eventها را برای همیشه در table مربوط به `EVENTS` ذخیره می‌کند، نه اینکه موقتاً در table مربوط به `OUTBOX` بگذارد و بعد حذفشان کند. بیایید هردو رویکرد را بررسی کنیم و از polling شروع کنیم.

#### استفاده از polling برای انتشار eventها

اگر eventها در table مربوط به `EVENTS` در شکل ۶.۶ ذخیره شوند، event publisher می‌تواند با اجرای عبارت `SELECT`،‏ table را برای eventهای جدید poll کند و آن‌ها را در message broker منتشر کند. چالش اصلی تشخیص eventهای جدید است. برای نمونه تصور کنید `eventId`ها به‌شکل یکنواخت صعودی‌اند. رویکردی که در نگاه اول جذاب به نظر می‌رسد این است که event publisher آخرین `eventId` پردازش‌شده را ثبت کند. بعد eventهای جدید را با query زیر بگیرد: `SELECT * FROM EVENTS where event_id > ? ORDER BY event_id ASC`.

مشکل این رویکرد این است که ممکن است ترتیب commit شدن تراکنش‌ها با ترتیب تولید eventهایشان فرق داشته باشد. در نتیجه event publisher ممکن است تصادفی از eventی رد شود. شکل ۶.۶ چنین سناریویی را نشان می‌دهد.

![شکل ۶.۶](images/chapter-6/figure-6-6.png)

**شکل ۶.۶ — سناریویی که event به‌دلیل commit شدن تراکنش A پس از تراکنش B نادیده گرفته می‌شود:** polling ابتدا `eventId=1020` را می‌بیند و بعد `eventId=1010` را نادیده می‌گیرد.

<!-- source-pdf-page: 225 -->

در این سناریو تراکنش A یک event با `EVENT_ID` برابر ۱۰۱۰ درج می‌کند. سپس تراکنش B یک event با `EVENT_ID` برابر ۱۰۲۰ درج می‌کند و commit می‌شود. اگر event publisher حالا table مربوط به `EVENTS` را query بگیرد، event شماره‌ی ۱۰۲۰ را پیدا می‌کند. بعدتر که تراکنش A commit می‌شود و event شماره‌ی ۱۰۱۰ قابل‌مشاهده می‌شود، event publisher آن را نادیده می‌گیرد.

یک راه‌حل این است که column دیگری به table مربوط به `EVENTS` اضافه کنیم تا مشخص کند event منتشر شده است یا نه. event publisher فرایند زیر را اجرا می‌کند:

1. eventهای منتشرنشده را با این عبارت `SELECT` پیدا کند: `SELECT * FROM EVENTS where PUBLISHED = 0 ORDER BY event_id ASC`.
2. eventها را در message broker منتشر کند.
3. eventها را به‌عنوان منتشرشده علامت بزند: `UPDATE EVENTS SET PUBLISHED = 1 WHERE EVENT_ID in`.

این رویکرد مانع نادیده گرفته شدن eventها توسط event publisher می‌شود.

#### استفاده از transaction log tailing برای انتشار قابل‌اعتماد eventها

event storeهای پیشرفته‌تر از transaction log tailing استفاده می‌کنند که همان‌طور که فصل ۳ توضیح می‌دهد، انتشار eventها را تضمین می‌کند و کارایی و scalability بهتری هم دارد. برای نمونه Eventuate Local که یک event store اوپن‌سورس است از همین رویکرد استفاده می‌کند. eventهای درج‌شده در table مربوط به `EVENTS` را از transaction log دیتابیس می‌خواند و در message broker منتشر می‌کند. بخش ۶.۲ با جزئیات بیشتری سازوکار Eventuate Local را توضیح می‌دهد.

### ۶.۱.۵ استفاده از snapshot برای بهبود کارایی

aggregate مربوط به `Order` state transitionهای نسبتاً کمی دارد، بنابراین تعداد eventهایش کم است. query گرفتن از event store برای آن eventها و بازسازی aggregate مربوط به `Order` کارآمد است. اما aggregateهای پردوام می‌توانند eventهای زیادی داشته باشند. برای نمونه aggregate مربوط به `Account` ممکن است تعداد زیادی event داشته باشد. با گذشت زمان، load و fold کردن این eventها روزبه‌روز ناکارآمدتر می‌شود.

راه‌حل رایج این است که هرچند وقت یک‌بار snapshotای از وضعیت aggregate را persist کنیم. شکل ۶.۷ نمونه‌ای از snapshot را نشان می‌دهد. اپلیکیشن وضعیت

![شکل ۶.۷](images/chapter-6/figure-6-7.png)

**شکل ۶.۷ — استفاده از snapshot با حذف نیاز به load کردن همه‌ی eventها، کارایی را بهتر می‌کند:** اپلیکیشن فقط باید snapshot و eventهای پس از آن را load کند.

<!-- source-pdf-page: 226 -->

aggregate را با load کردن جدیدترین snapshot و فقط eventهایی بازیابی می‌کند که بعد از ساخت snapshot رخ داده‌اند.

در این نمونه version مربوط به snapshot برابر `N` است. اپلیکیشن برای بازیابی وضعیت aggregate فقط باید snapshot و دو event بعد از آن را load کند. `N` event قبلی از event store load نمی‌شوند.

برای بازیابی وضعیت aggregate از snapshot، اپلیکیشن ابتدا یک instance از aggregate را از snapshot می‌سازد و سپس eventها را پیمایش و اعمال می‌کند. برای نمونه framework مربوط به Eventuate Client که در بخش ۶.۲.۲ توضیح داده می‌شود، برای بازسازی aggregate از codeای شبیه این استفاده می‌کند:

```java
Class aggregateClass = ...;
Snapshot snapshot = ...;
Aggregate aggregate = recreateFromSnapshot(aggregateClass, snapshot);
for (Event event : events) {
  aggregate = aggregate.applyEvent(event);
}
// use aggregate...
```

هنگام استفاده از snapshot، instance مربوط به aggregate به‌جای ساخته شدن با default constructor از روی snapshot بازسازی می‌شود. اگر aggregate ساختار ساده‌ای داشته باشد که به‌آسانی serialize می‌شود، snapshot می‌تواند مثلاً serialization آن به JSON باشد. از aggregateهای پیچیده‌تر می‌توان با الگوی [Memento](https://en.wikipedia.org/wiki/Memento_pattern) snapshot گرفت.

aggregate مربوط به `Customer` در نمونه‌ی فروشگاه آنلاین ساختار بسیار ساده‌ای دارد: اطلاعات مشتری، سقف اعتبار او و رزروهای اعتبارش. snapshot یک `Customer` همان serialization وضعیتش به JSON است. شکل ۶.۸ نشان می‌دهد چطور یک `Customer` را از snapshot متناظر با وضعیت آن در زمان event شماره‌ی ۱۰۳ بازسازی کنیم. Customer Service باید snapshot و eventهای بعد از event شماره‌ی ۱۰۳ را load کند.

![شکل ۶.۸](images/chapter-6/figure-6-8.png)

**شکل ۶.۸ — Customer Service با deserialize کردن JSON مربوط به snapshot و سپس load و اعمال کردن eventهای شماره‌ی ۱۰۴ تا ۱۰۶،‏ `Customer` را بازسازی می‌کند.**

Customer Service با deserialize کردن JSON مربوط به snapshot و سپس load و اعمال eventهای شماره‌ی ۱۰۴ تا ۱۰۶،‏ `Customer` را بازسازی می‌کند.

<!-- source-pdf-page: 227 -->

### ۶.۱.۶ پردازش idempotent پیام

سرویس‌ها اغلب پیام‌هایی را از اپلیکیشن‌ها یا سرویس‌های دیگر مصرف می‌کنند. برای نمونه یک سرویس ممکن است domain eventهای منتشرشده توسط aggregateها یا command messageهای فرستاده‌شده از saga orchestrator را مصرف کند. همان‌طور که فصل ۳ توضیح داد، هنگام توسعه‌ی message consumer باید حواستان باشد idempotent باشد، چون message broker ممکن است یک پیام را چند بار تحویل دهد.

message consumer زمانی idempotent است که بتوان آن را چند بار با همان پیام فراخوانی کرد و نتیجه همچنان درست بماند. برای نمونه framework مربوط به Eventuate Tram با تشخیص و دور انداختن پیام‌های تکراری، مدیریت idempotent پیام را پیاده‌سازی می‌کند. این framework در همان local transaction از نوع ACID که منطق کسب‌وکار برای ساخت یا update aggregateها به کار می‌برد، ID پیام‌های پردازش‌شده را در table مربوط به `PROCESSED_MESSAGES` ثبت می‌کند. اگر ID پیام در این table باشد، پیام تکراری است و می‌توان آن را دور انداخت. منطق کسب‌وکار مبتنی بر Event Sourcing باید سازوکاری معادل پیاده‌سازی کند. روش انجام این کار به این بستگی دارد که event store از RDBMS استفاده می‌کند یا دیتابیس NoSQL.

#### پردازش idempotent پیام با event store مبتنی بر RDBMS

اگر اپلیکیشن از event store مبتنی بر RDBMS استفاده کند، برای تشخیص و دور انداختن پیام‌های تکراری می‌تواند دقیقاً همان رویکرد را به کار ببرد. اپلیکیشن ID پیام را در همان تراکنشی که eventها را در table مربوط به `EVENTS` درج می‌کند، در table مربوط به `PROCESSED_MESSAGES` نیز درج می‌کند.

#### پردازش idempotent پیام با event store مبتنی بر NoSQL

event store مبتنی بر NoSQL که مدل تراکنش محدودی دارد باید از سازوکار دیگری برای مدیریت idempotent پیام استفاده کند. message consumer باید به شکلی atomic هم eventها را persist کند و هم ID پیام را ثبت کند. خوشبختانه راه‌حل ساده‌ای وجود دارد. message consumer،‏ ID پیام را داخل eventهایی ذخیره می‌کند که هنگام پردازش آن تولید می‌شوند. برای تشخیص پیام تکراری بررسی می‌کند هیچ‌یک از eventهای aggregate آن ID پیام را نداشته باشند.

یکی از چالش‌های این رویکرد زمانی است که پردازش پیام هیچ eventی تولید نکند. نبود event یعنی هیچ سابقه‌ای از پردازش شدن پیام وجود ندارد. تحویل و پردازش دوباره‌ی همان پیام ممکن است رفتار نادرستی ایجاد کند. برای نمونه این سناریو را در نظر بگیرید:

1. پیام A پردازش می‌شود، اما aggregate را update نمی‌کند.
2. پیام B پردازش می‌شود و message consumer،‏ aggregate را update می‌کند.
3. پیام A دوباره تحویل می‌شود و چون سابقه‌ای از پردازش شدنش وجود ندارد، message consumer،‏ aggregate را update می‌کند.
4. پیام B دوباره پردازش می‌شود و الی آخر.

در این سناریو تحویل دوباره‌ی eventها نتیجه‌ای متفاوت و احتمالاً نادرست ایجاد می‌کند.

یکی از راه‌های پیشگیری از این مشکل این است که همیشه event منتشر کنید. اگر aggregate هیچ eventی منتشر نکرد، اپلیکیشن صرفاً برای ثبت ID پیام یک pseudo event ذخیره می‌کند. مصرف‌کنندگان event باید این pseudo eventها را نادیده بگیرند.

<!-- source-pdf-page: 228 -->

### ۶.۱.۷ تکامل domain eventها

Event Sourcing دست‌کم از نظر مفهومی eventها را برای همیشه ذخیره می‌کند؛ ویژگی‌ای که شمشیری دولبه است. از یک طرف، audit logای تضمین‌شده و دقیق از تغییرها در اختیار اپلیکیشن می‌گذارد. همچنین اپلیکیشن می‌تواند وضعیت تاریخی aggregate را بازسازی کند. از طرف دیگر چالش ایجاد می‌کند، چون ساختار eventها اغلب با گذشت زمان تغییر می‌کند.

اپلیکیشن ممکن است مجبور باشد با چند version از eventها کار کند. برای نمونه سرویسی که aggregate مربوط به `Order` را load می‌کند شاید لازم باشد چند version از eventها را fold کند. subscriber یک event نیز ممکن است چند version مختلف ببیند.

اول راه‌های مختلف تغییر eventها را بررسی می‌کنیم و بعد رویکرد رایج مدیریت تغییرها را توضیح می‌دهم.

#### تکامل schema مربوط به event

از نظر مفهومی، schema یک اپلیکیشن مبتنی بر Event Sourcing در سه سطح سازمان‌دهی می‌شود:

- از یک یا چند aggregate تشکیل شده است.
- eventهایی را تعریف می‌کند که هر aggregate منتشر می‌کند.
- ساختار eventها را تعریف می‌کند.

جدول ۶.۱ انواع تغییرهای ممکن در هر سطح را نشان می‌دهد.

**جدول ۶.۱ — روش‌های مختلف تکامل eventهای یک اپلیکیشن**

| سطح | تغییر | backward compatible |
|---|---|---|
| Schema | تعریف نوع جدیدی از aggregate | بله |
| حذف aggregate | حذف aggregate موجود | خیر |
| تغییر نام aggregate | تغییر نام نوع aggregate | خیر |
| Aggregate | افزودن نوع جدیدی از event | بله |
| حذف event | حذف نوعی از event | خیر |
| تغییر نام event | تغییر نام نوع event | خیر |
| Event | افزودن field جدید | بله |
| حذف field | حذف یک field | خیر |
| تغییر نام field | تغییر نام یک field | خیر |
| تغییر نوع field | تغییر نوع یک field | خیر |

این تغییرها با تکامل domain model سرویس در طول زمان به‌طور طبیعی رخ می‌دهند؛ برای نمونه زمانی که نیازمندی‌های سرویس تغییر می‌کند یا توسعه‌دهندگانش شناخت عمیق‌تری از domain پیدا می‌کنند و domain model را بهبود می‌دهند. در سطح schema، توسعه‌دهندگان aggregate classها را اضافه، حذف یا rename می‌کنند. در سطح aggregate، انواع eventهایی که

<!-- source-pdf-page: 229 -->

یک aggregate مشخص منتشر می‌کند ممکن است تغییر کنند. توسعه‌دهندگان می‌توانند با افزودن یا حذف field و تغییر نام یا نوع آن، ساختار نوعی از event را تغییر دهند.

خوشبختانه خیلی از این تغییرها backward-compatible هستند. برای نمونه افزودن field به event بعید است روی مصرف‌کنندگان اثر بگذارد؛ مصرف‌کننده fieldهای ناشناخته را نادیده می‌گیرد. اما تغییرهای دیگر backward-compatible نیستند. مثلاً تغییر نام event یا نام field مستلزم تغییر مصرف‌کنندگان آن نوع event است.

#### مدیریت تغییر schema با upcasting

در دنیای دیتابیس SQL، تغییر schema دیتابیس معمولاً با schema migration مدیریت می‌شود. هر تغییر schema در قالب migration نمایش داده می‌شود؛ scriptای SQL که schema را تغییر می‌دهد و دیتا را به schema جدید migrate می‌کند. schema migrationها در version control system ذخیره و با ابزاری مثل Flyway روی دیتابیس اعمال می‌شوند.

اپلیکیشن مبتنی بر Event Sourcing می‌تواند برای مدیریت تغییرهای ناسازگار با نسخه‌های قبلی از رویکرد مشابهی استفاده کند. اما framework مربوط به Event Sourcing به‌جای migrate کردن eventها به version جدید schema در همان محل، هنگام load شدن آن‌ها از event store تبدیلشان می‌کند. componentای که معمولاً upcaster نام دارد، تک‌تک eventها را از version قدیمی به version جدیدتر تبدیل می‌کند. در نتیجه code اپلیکیشن همیشه فقط با schema فعلی event سروکار دارد.

حالا که سازوکار Event Sourcing را بررسی کردیم، بیایید مزایا و معایبش را ببینیم.

### ۶.۱.۸ مزایای Event Sourcing

Event Sourcing هم مزیت دارد و هم عیب. مزیت‌هایش عبارت‌اند از:

- domain eventها را قابل‌اعتماد منتشر می‌کند.
- تاریخچه‌ی aggregateها را حفظ می‌کند.
- تا حد زیادی از مشکل O/R impedance mismatch دوری می‌کند.
- یک ماشین زمان در اختیار توسعه‌دهندگان می‌گذارد.

بیایید هر مزیت را دقیق‌تر بررسی کنیم.

#### انتشار قابل‌اعتماد domain eventها

یکی از مزیت‌های مهم Event Sourcing این است که با هر تغییر وضعیت aggregate،‏ eventها را به‌شکل قابل‌اعتماد منتشر می‌کند. این پایه‌ی خوبی برای معماری میکروسرویس event-driven است. همچنین چون هر event می‌تواند هویت کاربری را ذخیره کند که تغییر را انجام داده است، Event Sourcing یک audit log تضمین‌شده و دقیق فراهم می‌کند. stream مربوط به eventها را می‌توان برای کارهای دیگری مثل آگاه کردن کاربران، یکپارچه‌سازی اپلیکیشن، analytics و monitoring استفاده کرد.

#### حفظ تاریخچه‌ی aggregateها

یکی دیگر از مزیت‌های Event Sourcing این است که کل تاریخچه‌ی هر aggregate را ذخیره می‌کند. به‌آسانی می‌توانید temporal queryهایی پیاده‌سازی کنید که وضعیت گذشته‌ی aggregate را برمی‌گردانند. برای تعیین وضعیت aggregate در نقطه‌ای مشخص از زمان، eventهای رخ‌داده تا آن زمان را fold می‌کنید.

<!-- source-pdf-page: 230 -->

برای نمونه محاسبه‌ی اعتبار در دسترس مشتری در زمانی مشخص از گذشته سرراست است.

#### دوری تا حد زیادی از مشکل O/R impedance mismatch

Event Sourcing به‌جای aggregateها،‏ eventها را persist می‌کند. eventها معمولاً ساختاری ساده دارند که به‌آسانی serialize می‌شود. همان‌طور که پیش‌تر گفتیم، سرویس می‌تواند با serialize کردن یک memento از وضعیت aggregate پیچیده snapshot بگیرد؛ کاری که یک سطح indirection میان aggregate و نمایش serializeشده‌ی آن ایجاد می‌کند.

#### دادن ماشین زمان به توسعه‌دهندگان

Event Sourcing تاریخچه‌ی هر اتفاقی را که در طول عمر اپلیکیشن افتاده ذخیره می‌کند. تصور کنید توسعه‌دهندگان FTGO باید نیازمندی جدیدی برای مشتریانی پیاده‌سازی کنند که کالایی را به سبد خریدشان افزوده و بعد حذف کرده‌اند. اپلیکیشن سنتی این اطلاعات را حفظ نمی‌کند، پس فقط می‌تواند مشتریانی را هدف بازاریابی قرار دهد که پس از پیاده‌سازی feature، کالایی را اضافه و حذف می‌کنند. در مقابل، اپلیکیشن مبتنی بر Event Sourcing می‌تواند بلافاصله مشتریانی را هدف بگیرد که در گذشته این کار را کرده‌اند. انگار Event Sourcing ماشین زمانی در اختیار توسعه‌دهندگان می‌گذارد تا به گذشته سفر کنند و نیازمندی‌های پیش‌بینی‌نشده را پیاده‌سازی کنند.

### ۶.۱.۹ معایب Event Sourcing

Event Sourcing راه‌حلی جادویی نیست. معایب زیر را دارد:

- programming model متفاوتی دارد که یادگیری‌اش زمان می‌برد.
- پیچیدگی یک اپلیکیشن messagingمحور را دارد.
- تکامل eventها می‌تواند دشوار باشد.
- حذف دیتا دشوار است.
- query گرفتن از event store چالش‌برانگیز است.

بیایید هر عیب را بررسی کنیم.

#### programming model متفاوتی دارد که یادگیری‌اش زمان می‌برد

programming model متفاوت و ناآشنایی است، بنابراین یادگیری‌اش زمان می‌برد. برای استفاده از Event Sourcing در اپلیکیشن موجود باید منطق کسب‌وکارش را بازنویسی کنید. خوشبختانه این تبدیل نسبتاً مکانیکی است و می‌توانید آن را هنگام migrate کردن اپلیکیشن به میکروسرویس انجام دهید.

#### پیچیدگی اپلیکیشن messagingمحور

یکی دیگر از معایب Event Sourcing این است که message brokerها معمولاً delivery از نوع at-least-once را تضمین می‌کنند. event handlerهایی که idempotent نیستند باید eventهای تکراری را تشخیص دهند و دور بیندازند. framework مربوط به Event Sourcing می‌تواند با تخصیص ID یکنواخت صعودی به هر event کمک کند. event handler نیز با نگه داشتن بیشترین ID مشاهده‌شده، eventهای تکراری را تشخیص می‌دهد. وقتی event handlerها aggregateها را update می‌کنند، این کار حتی به‌طور خودکار انجام می‌شود.

<!-- source-pdf-page: 231 -->

#### تکامل eventها می‌تواند دشوار باشد

در Event Sourcing،‏ schema مربوط به eventها و snapshotها با گذشت زمان تکامل پیدا می‌کند. چون eventها برای همیشه ذخیره می‌شوند، aggregateها شاید مجبور باشند eventهای متناظر با چند version از schema را fold کنند. این خطر جدی وجود دارد که aggregateها از code مربوط به مدیریت همه‌ی versionهای مختلف پُر شوند. همان‌طور که در بخش ۶.۱.۷ گفتیم، راه‌حل خوب این است که هنگام load شدن eventها از event store، آن‌ها را به جدیدترین version ارتقا دهید. این رویکرد code مربوط به ارتقای eventها را از aggregate جدا می‌کند و aggregateها را ساده‌تر نگه می‌دارد، چون فقط باید جدیدترین version eventها را اعمال کنند.

#### حذف دیتا دشوار است

چون یکی از هدف‌های Event Sourcing حفظ تاریخچه‌ی aggregateهاست، عمداً دیتا را برای همیشه ذخیره می‌کند. روش سنتی حذف دیتا در Event Sourcing،‏ soft delete است. اپلیکیشن با تنظیم یک flag مربوط به deleted،‏ aggregate را حذف می‌کند. aggregate معمولاً event مربوط به `Deleted` را منتشر می‌کند تا مصرف‌کنندگان علاقه‌مند را باخبر کند. هر codeای که به آن aggregate دسترسی دارد می‌تواند flag را بررسی و متناسب با آن عمل کند.

soft delete برای خیلی از انواع دیتا خوب کار می‌کند. اما یکی از چالش‌ها رعایت General Data Protection Regulation یا GDPR است؛ مقررات اروپایی حفاظت و حریم خصوصی دیتا که حق پاک شدن را به افراد می‌دهد ([ماده‌ی ۱۷ GDPR](https://gdpr-info.eu/art-17-gdpr/)). اپلیکیشن باید بتواند اطلاعات شخصی کاربر، مثل آدرس ایمیل او، را فراموش کند. مسئله در اپلیکیشن مبتنی بر Event Sourcing این است که آدرس ایمیل ممکن است در event مربوط به `AccountCreated` ذخیره شده یا به‌عنوان primary key یک aggregate استفاده شده باشد. اپلیکیشن باید به‌شکلی کاربر را بدون حذف eventها فراموش کند.

encryption یکی از سازوکارهای حل این مشکل است. هر کاربر encryption keyای دارد که در table جداگانه‌ای در دیتابیس ذخیره می‌شود. اپلیکیشن پیش از ذخیره‌ی eventهای دارای اطلاعات شخصی کاربر در event store، آن‌ها را با همان key رمزگذاری می‌کند. وقتی کاربر درخواست پاک شدن می‌دهد، اپلیکیشن رکورد encryption key را از table دیتابیس حذف می‌کند. اطلاعات شخصی کاربر عملاً حذف می‌شود، چون eventها دیگر decryptشدنی نیستند.

رمزگذاری eventها بیشتر مشکل‌های پاک کردن اطلاعات شخصی کاربر را حل می‌کند. اما اگر بخشی از اطلاعات شخصی مثل آدرس ایمیل به‌عنوان ID مربوط به aggregate استفاده شود، کنار گذاشتن encryption key شاید کافی نباشد. برای نمونه بخش ۶.۲ event storeای را توضیح می‌دهد که table مربوط به `entities` دارد و primary key آن همان ID مربوط به aggregate است. یک راه‌حل استفاده از pseudonymization است: آدرس ایمیل را با tokenای از نوع UUID جایگزین کنید و آن را به‌عنوان ID مربوط به aggregate به کار ببرید. اپلیکیشن ارتباط میان token نوع UUID و آدرس ایمیل را در table دیتابیس ذخیره می‌کند. وقتی کاربر درخواست پاک شدن می‌دهد، اپلیکیشن row مربوط به آدرس ایمیل او را از آن table حذف می‌کند. به این ترتیب اپلیکیشن دیگر نمی‌تواند UUID را دوباره به آدرس ایمیل نگاشت کند.

<!-- source-pdf-page: 232 -->

#### query گرفتن از event store چالش‌برانگیز است

تصور کنید باید مشتریانی را پیدا کنید که همه‌ی سقف اعتبارشان را مصرف کرده‌اند. چون columnای برای مقدار اعتبار وجود ندارد، نمی‌توانید بنویسید `SELECT * FROM CUSTOMER WHERE CREDIT_LIMIT = 0`. در عوض باید query پیچیده‌تر و احتمالاً ناکارآمدی با `SELECT` تو‌در‌تو بنویسید که با fold کردن eventهای تعیین و تعدیل اعتبار، سقف اعتبار را محاسبه کند. بدتر اینکه event store مبتنی بر NoSQL معمولاً فقط lookup بر اساس primary key را پشتیبانی می‌کند. در نتیجه باید queryها را با رویکرد CQRS توضیح‌داده‌شده در فصل ۷ پیاده‌سازی کنید.

## ۶.۲ پیاده‌سازی event store

اپلیکیشنی که از Event Sourcing استفاده می‌کند eventهایش را در event store ذخیره می‌کند. event store ترکیبی از دیتابیس و message broker است. مثل دیتابیس رفتار می‌کند، چون APIای برای درج و گرفتن eventهای aggregate بر اساس primary key دارد. مثل message broker هم رفتار می‌کند، چون APIای برای subscribe شدن در eventها دارد.

راه‌های مختلفی برای پیاده‌سازی event store وجود دارد. یک گزینه این است که event store و framework مربوط به Event Sourcing را خودتان پیاده‌سازی کنید. مثلاً می‌توانید eventها را در RDBMS نگه دارید. راه ساده اما کم‌بازده انتشار eventها این است که subscriberها table مربوط به `EVENTS` را poll کنند. اما همان‌طور که در بخش ۶.۱.۴ گفتیم، یکی از چالش‌ها این است که مطمئن شوید subscriber همه‌ی eventها را به‌ترتیب پردازش می‌کند.

گزینه‌ی دیگر استفاده از event store تخصصی است که معمولاً مجموعه‌ی غنی‌تری از featureها، کارایی بهتر و scalability بیشتری دارد. چند نمونه از آن‌ها عبارت‌اند از:

- **Event Store:**‏ event store اوپن‌سورس مبتنی بر .NET که گرگ یانگ، از پیش‌گامان Event Sourcing، توسعه داده است ([وب‌سایت](https://eventstore.org)).
- **Lagom:**‏ frameworkای برای میکروسرویس که Lightbend، شرکت پیش‌تر معروف به Typesafe، توسعه داده است ([وب‌سایت](https://www.lightbend.com/lagom-framework)).
- **Axon:**‏ framework اوپن‌سورس Java برای توسعه‌ی اپلیکیشن‌های event-driven که از Event Sourcing و CQRS استفاده می‌کنند ([وب‌سایت](https://www.axonframework.org)).
- **Eventuate:** استارتاپ خودم، Eventuate، آن را توسعه داده است ([وب‌سایت](http://eventuate.io)). Eventuate دو نسخه دارد: Eventuate SaaS که سرویس cloud است و Eventuate Local که پروژه‌ای اوپن‌سورس مبتنی بر Apache Kafka و RDBMS است.

هرچند جزئیات این frameworkها با هم فرق دارد، مفهوم‌های اصلی یکسان‌اند. چون Eventuate همان frameworkای است که بیشتر از همه با آن آشنایی دارم، در اینجا آن را بررسی می‌کنم. معماری سرراست و قابل‌فهمی دارد که مفهوم‌های Event Sourcing را نشان می‌دهد. می‌توانید آن را در اپلیکیشنتان به کار ببرید، مفهوم‌هایش را خودتان دوباره پیاده‌سازی کنید یا آموخته‌های این بخش را برای ساخت اپلیکیشن با یکی دیگر از frameworkهای Event Sourcing به کار بگیرید.

بخش‌های بعد را با توضیح سازوکار event store مربوط به Eventuate Local شروع می‌کنم. سپس framework مربوط به Eventuate Client برای Java را توضیح می‌دهم؛ frameworkای ساده برای نوشتن منطق کسب‌وکار مبتنی بر Event Sourcing که از event store مربوط به Eventuate Local استفاده می‌کند.

<!-- source-pdf-page: 233 -->

### ۶.۲.۱ سازوکار event store مربوط به Eventuate Local

Eventuate Local یک event store اوپن‌سورس است. شکل ۶.۹ معماری آن را نشان می‌دهد. eventها در دیتابیسی مثل MySQL ذخیره می‌شوند. اپلیکیشن‌ها eventهای aggregate را بر اساس primary key درج و دریافت می‌کنند. اپلیکیشن‌ها eventها را از message brokerای مثل Apache Kafka مصرف می‌کنند. سازوکار transaction log tailing،‏ eventها را از دیتابیس به message broker منتقل می‌کند.

![شکل ۶.۹](images/chapter-6/figure-6-9.png)

**شکل ۶.۹ — معماری Eventuate Local:** از یک event database مثل MySQL که eventها را ذخیره می‌کند، یک event broker مثل Apache Kafka که eventها را به subscriberها تحویل می‌دهد و یک event relay که eventهای ذخیره‌شده در event database را در event broker منتشر می‌کند، تشکیل شده است.

بیایید componentهای مختلف Eventuate Local را بررسی کنیم و از schema دیتابیس شروع کنیم.

#### schema مربوط به event database در Eventuate Local

event database سه table دارد:

- `events`:‏ eventها را ذخیره می‌کند.
- `entities`: برای هر entity یک row دارد.
- `snapshots`:‏ snapshotها را ذخیره می‌کند.

table اصلی `events` است. ساختار این table شباهت زیادی به table شکل ۶.۲ دارد. تعریفش این است:

<!-- source-pdf-page: 234 -->

```sql
create table events (
   event_id varchar(1000) PRIMARY KEY,
   event_type varchar(1000),
   event_data varchar(1000) NOT NULL,
   entity_type VARCHAR(1000) NOT NULL,
   entity_id VARCHAR(1000) NOT NULL,
   triggering_event VARCHAR(1000)
);
```

column مربوط به `triggering_event` برای تشخیص eventها یا پیام‌های تکراری استفاده می‌شود. این column،‏ ID پیام یا eventی را ذخیره می‌کند که پردازشش این event را تولید کرده است.

table مربوط به `entities`،‏ version فعلی هر entity را ذخیره می‌کند و برای پیاده‌سازی optimistic locking به کار می‌رود. تعریف این table چنین است:

```sql
create table entities (
   entity_type VARCHAR(1000),
   entity_id VARCHAR(1000),
   entity_version VARCHAR(1000) NOT NULL,
   PRIMARY KEY(entity_type, entity_id)
);
```

وقتی entity ساخته می‌شود، rowای در این table درج می‌شود. با هر update شدن entity،‏ column مربوط به `entity_version` نیز update می‌شود.

table مربوط به `snapshots`،‏ snapshotهای هر entity را نگه می‌دارد. تعریفش چنین است:

```sql
create table snapshots (
  entity_type VARCHAR(1000),
  entity_id VARCHAR(1000),
  entity_version VARCHAR(1000),
  snapshot_type VARCHAR(1000) NOT NULL,
  snapshot_json VARCHAR(1000) NOT NULL,
  triggering_events VARCHAR(1000),
  PRIMARY KEY(entity_type, entity_id, entity_version)
);
```

columnهای `entity_type` و `entity_id`،‏ entity مربوط به snapshot را مشخص می‌کنند. column مربوط به `snapshot_json` نمایش serializeشده‌ی snapshot را دارد و `snapshot_type` نوع آن را نگه می‌دارد. `entity_version` نیز version همان entityای را مشخص می‌کند که snapshot از آن گرفته شده است.

این schema از سه operation به نام‌های `find()`،‏ `create()` و `update()` پشتیبانی می‌کند. operation مربوط به `find()`،‏ table مربوط به `snapshots` را query می‌گیرد تا جدیدترین snapshot را، اگر وجود داشته باشد، دریافت کند. اگر snapshot وجود داشته باشد، `find()` از table مربوط به `events` همه‌ی eventهایی را می‌گیرد که `event_id` آن‌ها از `entity_version` مربوط به snapshot بزرگ‌تر است. در غیر این صورت، `find()` همه‌ی eventهای entity مشخص‌شده را می‌گیرد. operation مربوط به `find()`،‏ table مربوط به `entity` را هم query می‌گیرد تا version فعلی entity را دریافت کند.

operation مربوط به `create()` یک row در table مربوط به `entity` و eventها را در table مربوط به `events` درج می‌کند. operation مربوط به `update()` نیز eventها را در table مربوط به `events` درج می‌کند. این operation

<!-- source-pdf-page: 235 -->

با update کردن version مربوط به entity در table مربوط به `entities` و با عبارت `UPDATE` زیر، optimistic locking را هم بررسی می‌کند:

```sql
UPDATE entities SET entity_version = ?
WHERE entity_type = ? and entity_id = ? and entity_version = ?
```

این عبارت بررسی می‌کند version از زمان دریافت شدن توسط operation مربوط به `find()` تغییر نکرده باشد. همچنین `entity_version` را به version جدید تغییر می‌دهد. operation مربوط به `update()` برای تضمین atomicity این updateها را داخل یک تراکنش انجام می‌دهد.

حالا که دیدیم Eventuate Local چطور eventها و snapshotهای aggregate را ذخیره می‌کند، بیایید ببینیم client چطور با event broker مربوط به Eventuate Local در eventها subscribe می‌شود.

#### مصرف eventها با subscribe شدن در event broker مربوط به Eventuate Local

سرویس‌ها با subscribe شدن در event broker که با Apache Kafka پیاده‌سازی شده است، eventها را مصرف می‌کنند. event broker برای هر نوع aggregate یک topic دارد. همان‌طور که فصل ۳ توضیح داد، topic یک message channel پارتیشن‌بندی‌شده است. در نتیجه مصرف‌کنندگان می‌توانند ضمن حفظ ترتیب پیام‌ها به‌شکل افقی scale شوند. ID مربوط به aggregate به‌عنوان partition key استفاده می‌شود و ترتیب eventهای منتشرشده توسط هر aggregate را حفظ می‌کند. سرویس برای مصرف eventهای یک aggregate در topic مربوط به آن subscribe می‌شود.

حالا event relay را بررسی کنیم؛ چسب میان event database و event broker.

#### event relay مربوط به Eventuate Local،‏ eventها را از دیتابیس به message broker منتقل می‌کند

event relay،‏ eventهای درج‌شده در event database را به event broker منتقل می‌کند. هرجا ممکن باشد از transaction log tailing و برای دیتابیس‌های دیگر از polling استفاده می‌کند. برای نمونه نسخه‌ی MySQL مربوط به event relay از protocol مربوط به replication از نوع master/slave در MySQL استفاده می‌کند. event relay طوری به سرور MySQL متصل می‌شود که انگار یک slave است و binlog مربوط به MySQL، یعنی سابقه‌ی updateهای دیتابیس، را می‌خواند. درج‌ها در table مربوط به `EVENTS` که متناظر با event هستند در topic مناسب Apache Kafka منتشر می‌شوند. event relay هر نوع تغییر دیگری را نادیده می‌گیرد.

event relay به‌صورت process مستقلی deploy می‌شود. برای restart صحیح، موقعیت فعلی در binlog، یعنی filename و offset، را هرچند وقت یک‌بار در topic ویژه‌ای در Apache Kafka ذخیره می‌کند. هنگام startup ابتدا آخرین موقعیت ثبت‌شده را از topic می‌گیرد. بعد خواندن binlog مربوط به MySQL را از همان موقعیت شروع می‌کند.

event database،‏ message broker و event relay در کنار هم event store را می‌سازند. حالا frameworkای را بررسی کنیم که اپلیکیشن Java برای دسترسی به event store استفاده می‌کند.

### ۶.۲.۲ framework مربوط به Eventuate Client برای Java

framework مربوط به Eventuate Client به توسعه‌دهندگان اجازه می‌دهد اپلیکیشن‌های مبتنی بر Event Sourcingای بنویسند که از event store مربوط به Eventuate Local استفاده می‌کنند. این framework که در شکل ۶.۱۰ نشان داده شده، پایه‌ی توسعه‌ی aggregateها، سرویس‌ها و event handlerهای مبتنی بر Event Sourcing را فراهم می‌کند.

<!-- source-pdf-page: 236 -->

![شکل ۶.۱۰](images/chapter-6/figure-6-10.png)

**شکل ۶.۱۰ — classها و interfaceهای اصلی framework مربوط به Eventuate Client برای Java**

این framework base classهایی برای aggregateها،‏ commandها و eventها فراهم می‌کند. classای به نام `AggregateRepository` نیز دارد که قابلیت CRUD فراهم می‌کند. علاوه بر این‌ها، APIای برای subscribe شدن در eventها دارد.

بیایید هریک از typeهای شکل ۶.۱۰ را مختصر بررسی کنیم.

#### تعریف aggregateها با class مربوط به `ReflectiveMutableCommandProcessingAggregate`

`ReflectiveMutableCommandProcessingAggregate`،‏ base class مربوط به aggregateهاست. classای generic است که دو type parameter دارد: اولی class concrete مربوط به aggregate و دومی superclass مربوط به command classهای aggregate است. همان‌طور که از نام نسبتاً طولانی‌اش پیداست، برای dispatch کردن commandها و eventها به متد مناسب از reflection استفاده می‌کند. commandها به متد `process()` و eventها به متد `apply()` فرستاده می‌شوند.

class مربوط به `Order` که پیش‌تر دیدید، `ReflectiveMutableCommandProcessingAggregate` را extend می‌کند. قطعه‌کد بعدی class مربوط به `Order` را نشان می‌دهد.

**قطعه‌کد ۶.۳ — نسخه‌ی Eventuate از class مربوط به `Order`**

```java
public class Order extends ReflectiveMutableCommandProcessingAggregate<Order,
      OrderCommand> {

  public List<Event> process(CreateOrderCommand command) { ... }

  public void apply(OrderCreatedEvent event) { ... }
```

<!-- source-pdf-page: 237 -->

```java
  ...
}
```

دو type parameterای که به `ReflectiveMutableCommandProcessingAggregate` فرستاده می‌شوند `Order` و `OrderCommand` هستند. `OrderCommand`،‏ base interface مربوط به commandهای `Order` است.

#### تعریف commandهای aggregate

command classهای aggregate باید base interface مخصوص aggregate را extend کنند و خود آن interface نیز باید interface مربوط به `Command` را extend کند. برای نمونه commandهای aggregate مربوط به `Order`،‏ `OrderCommand` را extend می‌کنند:

```java
public interface OrderCommand extends Command {
}

public class CreateOrderCommand implements OrderCommand { ... }
```

interface مربوط به `OrderCommand`،‏ `Command` را extend می‌کند و command class مربوط به `CreateOrderCommand`،‏ `OrderCommand` را implement می‌کند.

#### تعریف domain eventها

event classهای یک aggregate باید interface مربوط به `Event` را extend کنند که marker interfaceای بدون متد است. همچنین بهتر است برای همه‌ی event classهای یک aggregate، base interface مشترکی تعریف کنید که `Event` را extend می‌کند. برای نمونه تعریف event مربوط به `OrderCreated` این است:

```java
interface OrderEvent extends Event {
}

public class OrderCreated extends OrderEvent { ... }
```

event class مربوط به `OrderCreated`،‏ `OrderEvent` را extend می‌کند که base interface مربوط به event classهای aggregate نوع `Order` است. interface مربوط به `OrderEvent` نیز `Event` را extend می‌کند.

#### ساخت، پیدا کردن و update کردن aggregateها با class مربوط به `AggregateRepository`

این framework چند راه برای ساخت، پیدا کردن و update کردن aggregateها فراهم می‌کند. ساده‌ترین رویکردی که اینجا توضیح می‌دهم استفاده از `AggregateRepository` است. `AggregateRepository` یک class generic است که با aggregate class و base command class مربوط به aggregate parameterize می‌شود. سه متد overloadشده فراهم می‌کند:

- `save()`:‏ aggregate را می‌سازد.
- `find()`:‏ aggregate را پیدا می‌کند.
- `update()`:‏ aggregate را update می‌کند.

متدهای `save()` و `update()` بسیار کاربردی‌اند، چون boilerplate code لازم برای ساخت و update aggregateها را در خود کپسوله می‌کنند. برای نمونه `save()` یک command object را به‌عنوان parameter می‌گیرد و گام‌های زیر را اجرا می‌کند:

1. aggregate را با default constructor آن instantiate می‌کند.
2. برای پردازش command،‏ `process()` را فراخوانی می‌کند.

<!-- source-pdf-page: 238 -->

3. با فراخوانی `apply()`،‏ eventهای تولیدشده را اعمال می‌کند.
4. eventهای تولیدشده را در event store ذخیره می‌کند.

متد `update()` مشابه است. دو parameter دارد، یک ID مربوط به aggregate و یک command، و گام‌های زیر را انجام می‌دهد:

1. aggregate را از event store دریافت می‌کند.
2. برای پردازش command،‏ `process()` را فراخوانی می‌کند.
3. با فراخوانی `apply()`،‏ eventهای تولیدشده را اعمال می‌کند.
4. eventهای تولیدشده را در event store ذخیره می‌کند.

class مربوط به `AggregateRepository` بیشتر توسط سرویس‌هایی استفاده می‌شود که در پاسخ به درخواست‌های خارجی aggregate می‌سازند و update می‌کنند. برای نمونه قطعه‌کد زیر نشان می‌دهد `OrderService` چطور با `AggregateRepository` یک `Order` می‌سازد.

**قطعه‌کد ۶.۴ — استفاده‌ی `OrderService` از `AggregateRepository`**

```java
public class OrderService {
  private AggregateRepository<Order, OrderCommand> orderRepository;

  public OrderService(AggregateRepository<Order, OrderCommand> orderRepository)
  {
    this.orderRepository = orderRepository;
  }

  public EntityWithIdAndVersion<Order> createOrder(OrderDetails orderDetails) {
    return orderRepository.save(new CreateOrder(orderDetails));
  }
}
```

یک `AggregateRepository` مربوط به `Order`ها به `OrderService` تزریق می‌شود. متد `create()` آن،‏ `AggregateRepository.save()` را با command نوع `CreateOrder` فراخوانی می‌کند.

#### subscribe شدن در domain eventها

framework مربوط به Eventuate Client برای نوشتن event handlerها نیز API دارد. قطعه‌کد ۶.۵ یک event handler را برای eventهای `CreditReserved` نشان می‌دهد. annotation مربوط به `@EventSubscriber`،‏ ID مربوط به durable subscription را مشخص می‌کند. eventهایی که هنگام اجرا نبودن subscriber منتشر می‌شوند، پس از startup به آن تحویل داده خواهند شد. annotation مربوط به `@EventHandlerMethod` نیز متد `creditReserved()` را به‌عنوان event handler مشخص می‌کند.

**قطعه‌کد ۶.۵ — event handler مربوط به `OrderCreatedEvent`**

```java
@EventSubscriber(id="orderServiceEventHandlers")
public class OrderServiceEventHandlers {

  @EventHandlerMethod
  public void creditReserved(EventHandlerContext<CreditReserved> ctx) {
    CreditReserved event = ctx.getEvent();
    ...
  }
```

<!-- source-pdf-page: 239 -->

```java
}
```

event handler پارامتری از نوع `EventHandlerContext` دارد که event و metadata مربوط به آن را در خود نگه می‌دارد.

حالا که دیدیم چطور با framework مربوط به Eventuate Client منطق کسب‌وکار مبتنی بر Event Sourcing بنویسیم، بیایید شیوه‌ی استفاده از این منطق کسب‌وکار در کنار Sagaها را بررسی کنیم.

## ۶.۳ استفاده‌ی هم‌زمان از Sagaها و Event Sourcing

تصور کنید یک یا چند سرویس را با Event Sourcing پیاده‌سازی کرده‌اید. احتمالاً سرویس‌هایی شبیه قطعه‌کد ۶.۴ نوشته‌اید. اما اگر فصل ۴ را خوانده باشید می‌دانید سرویس‌ها اغلب باید Sagaها را آغاز کنند یا در آن‌ها مشارکت داشته باشند؛ Sagaهایی که دنباله‌ای از local transactionها برای حفظ سازگاری دیتا میان سرویس‌ها هستند. برای نمونه Order Service با یک Saga،‏ `Order` را اعتبارسنجی می‌کند. Kitchen Service،‏ Consumer Service و Accounting Service در آن Saga مشارکت می‌کنند. بنابراین باید Sagaها را با منطق کسب‌وکار مبتنی بر Event Sourcing یکپارچه کنید.

Event Sourcing استفاده از Sagaهای مبتنی بر choreography را آسان می‌کند. participantها domain eventهایی را ردوبدل می‌کنند که aggregateهایشان منتشر کرده‌اند. aggregateهای هر participant با پردازش commandها و انتشار eventهای جدید، eventها را مدیریت می‌کنند. باید aggregateها و event handler classهایی را بنویسید که aggregateها را update می‌کنند.

اما یکپارچه کردن منطق کسب‌وکار مبتنی بر Event Sourcing با Sagaهای مبتنی بر orchestration می‌تواند دشوارتر باشد. دلیلش این است که مفهوم تراکنش در event store ممکن است بسیار محدود باشد. در بعضی event storeها اپلیکیشن فقط می‌تواند یک aggregate را بسازد یا update کند و eventهای حاصل را منتشر کند. اما هر گام Saga از چند action تشکیل می‌شود که باید به‌شکل atomic انجام شوند:

- **ساخت Saga:** سرویسی که Saga را آغاز می‌کند باید به‌شکل atomic یک aggregate را بسازد یا update کند و saga orchestrator را نیز بسازد. برای نمونه متد `createOrder()` مربوط به Order Service باید یک aggregate نوع `Order` و یک `CreateOrderSaga` بسازد.
- **orchestration مربوط به Saga:**‏ saga orchestrator باید به‌شکل atomic replyها را مصرف کند، وضعیت خودش را update کند و command message بفرستد.
- **participantهای Saga:**‏ participantهایی مثل Kitchen Service و Order Service باید به‌شکل atomic پیام‌ها را مصرف کنند، پیام‌های تکراری را تشخیص دهند و دور بیندازند، aggregateها را بسازند یا update کنند و reply message بفرستند.

به‌دلیل این ناسازگاری میان نیازمندی‌ها و قابلیت‌های تراکنشی event store، یکپارچه‌سازی Sagaهای مبتنی بر orchestration با Event Sourcing ممکن است چالش‌های جالبی ایجاد کند.

عامل کلیدی در تعیین آسانی یکپارچه‌سازی Event Sourcing و Sagaهای مبتنی بر orchestration این است که event store از RDBMS استفاده می‌کند یا دیتابیس NoSQL. framework مربوط به Eventuate Tram برای Saga که در فصل ۴ معرفی شد و framework زیربنایی Tram برای messaging که در فصل ۳ توضیح داده شد، به تراکنش‌های منعطف ACID فراهم‌شده توسط RDBMS متکی‌اند. saga orchestrator و participantهای Saga برای update کردن دیتابیس‌هایشان و ردوبدل کردن پیام‌ها به‌شکل atomic از تراکنش‌های ACID استفاده می‌کنند. اگر اپلیکیشن از event store مبتنی بر RDBMS مثل Eventuate Local استفاده کند، می‌تواند کمی تقلب کند و

<!-- source-pdf-page: 240 -->

framework مربوط به Eventuate Tram برای Saga را فراخوانی و event store را درون یک تراکنش ACID update کند. اما اگر event store از دیتابیس NoSQL استفاده کند که نمی‌تواند در همان تراکنش framework مربوط به Eventuate Tram برای Saga مشارکت کند، باید رویکرد دیگری در پیش بگیرد.

بیایید چند سناریو و مسئله‌ی مختلفی را که باید حل کنید دقیق‌تر بررسی کنیم:

- پیاده‌سازی Sagaهای مبتنی بر choreography
- ساخت Saga مبتنی بر orchestration
- پیاده‌سازی participant مبتنی بر Event Sourcing برای Saga
- پیاده‌سازی saga orchestratorها با Event Sourcing

با شیوه‌ی پیاده‌سازی Sagaهای مبتنی بر choreography به کمک Event Sourcing شروع می‌کنیم.

### ۶.۳.۱ پیاده‌سازی Sagaهای مبتنی بر choreography با Event Sourcing

ماهیت event-driven در Event Sourcing، پیاده‌سازی Sagaهای مبتنی بر choreography را کاملاً سرراست می‌کند. وقتی aggregate update می‌شود، eventی منتشر می‌کند. event handler مربوط به aggregate دیگری می‌تواند آن event را مصرف و aggregate خودش را update کند. framework مربوط به Event Sourcing به‌طور خودکار هر event handler را idempotent می‌کند.

برای نمونه فصل ۴ پیاده‌سازی Create Order Saga با choreography را توضیح می‌دهد. `ConsumerService`،‏ `KitchenService` و `AccountingService` در eventهای `OrderService` و برعکس subscribe می‌شوند. هر سرویس event handlerای شبیه قطعه‌کد ۶.۵ دارد. event handler،‏ aggregate متناظر را update می‌کند و آن aggregate event دیگری منتشر می‌کند.

Event Sourcing و Sagaهای مبتنی بر choreography خیلی خوب در کنار هم کار می‌کنند. Event Sourcing سازوکارهای موردنیاز Sagaها را فراهم می‌کند؛ از جمله IPC مبتنی بر messaging، حذف پیام‌های تکراری و update کردن وضعیت و فرستادن پیام به‌شکل atomic. Sagaهای مبتنی بر choreography با وجود سادگی چند عیب دارند. در فصل ۴ بعضی از آن‌ها را گفتم، اما یک عیب هم مخصوص Event Sourcing وجود دارد.

مشکل استفاده از event برای choreography مربوط به Saga این است که حالا eventها دو هدف دارند. Event Sourcing از eventها برای نمایش تغییر وضعیت استفاده می‌کند، اما استفاده از event برای choreography مربوط به Saga مستلزم آن است که aggregate حتی در نبود تغییر وضعیت هم event منتشر کند. برای نمونه اگر update کردن aggregate قانون کسب‌وکاری را نقض کند، aggregate باید eventی برای گزارش خطا منتشر کند. مشکل بدتر زمانی است که participant یک Saga نتواند aggregateای بسازد. در این حالت aggregateای وجود ندارد که error event منتشر کند.

به‌دلیل چنین مسائلی، بهتر است Sagaهای پیچیده‌تر را با orchestration پیاده‌سازی کنید. بخش‌های بعد توضیح می‌دهند Sagaهای مبتنی بر orchestration و Event Sourcing را چطور یکپارچه کنید. همان‌طور که خواهید دید، باید چند مسئله‌ی جالب را حل کنید.

اول ببینیم متدی از سرویس مثل `OrderService.createOrder()` چطور saga orchestrator می‌سازد.

<!-- source-pdf-page: 241 -->

### ۶.۳.۲ ساخت Saga مبتنی بر orchestration

saga orchestratorها توسط بعضی متدهای سرویس ساخته می‌شوند. متدهایی مثل `OrderService.createOrder()` دو کار انجام می‌دهند: aggregateای را می‌سازند یا update می‌کنند و saga orchestrator می‌سازند. سرویس باید هردو action را طوری انجام دهد که تضمین شود اگر اولی را انجام داد، دومی هم سرانجام انجام خواهد شد. روش تضمین این دو action به نوع event store سرویس بستگی دارد.

#### ساخت saga orchestrator با event store مبتنی بر RDBMS

اگر سرویس از event store مبتنی بر RDBMS استفاده کند، می‌تواند event store را update و saga orchestrator را در همان تراکنش ACID بسازد. برای نمونه تصور کنید `OrderService` از Eventuate Local و framework مربوط به Eventuate Tram برای Saga استفاده می‌کند. متد `createOrder()` آن چنین خواهد بود:

```java
class OrderService {

  @Autowired
  private SagaManager<CreateOrderSagaState> createOrderSagaManager;

  @Transactional
  public EntityWithIdAndVersion<Order> createOrder(OrderDetails orderDetails) {
    EntityWithIdAndVersion<Order> order =
        orderRepository.save(new CreateOrder(orderDetails));

    CreateOrderSagaState data =
        new CreateOrderSagaState(order.getId(), orderDetails);
    createOrderSagaManager.create(data, Order.class, order.getId());

    return order;
  }
  ...
}
```

annotation مربوط به `@Transactional` تضمین می‌کند `createOrder()` داخل database transaction اجرا شود. ابتدا aggregate مربوط به `Order` و سپس `CreateOrderSaga` ساخته می‌شود.

این code ترکیبی از `OrderService` در قطعه‌کد ۶.۴ و `OrderService` توضیح‌داده‌شده در فصل ۴ است. چون Eventuate Local از RDBMS استفاده می‌کند، می‌تواند در همان تراکنش ACID مربوط به framework مربوط به Eventuate Tram برای Saga مشارکت کند. اما اگر سرویس از event store مبتنی بر NoSQL استفاده کند، ساخت saga orchestrator به این سادگی نیست.

#### ساخت saga orchestrator با event store مبتنی بر NoSQL

سرویسی که از event store مبتنی بر NoSQL استفاده می‌کند به احتمال زیاد نمی‌تواند event store را به‌شکل atomic update و saga orchestrator را ایجاد کند. framework مربوط به orchestration یک Saga شاید از دیتابیسی کاملاً متفاوت استفاده کند. حتی اگر از همان دیتابیس NoSQL استفاده کند، به‌دلیل مدل تراکنش محدود آن نمی‌تواند دو object مختلف را به‌شکل atomic بسازد یا update کند. در عوض سرویس باید event handlerای داشته باشد که در پاسخ به domain event منتشرشده توسط aggregate،‏ saga orchestrator را بسازد.

برای نمونه شکل ۶.۱۱ نشان می‌دهد Order Service چطور با event handler مربوط به event نوع `OrderCreated` یک `CreateOrderSaga` می‌سازد. Order Service ابتدا یک

<!-- source-pdf-page: 242 -->

aggregate مربوط به `Order` می‌سازد و آن را در event store نگه می‌دارد. event store،‏ event مربوط به `OrderCreated` را منتشر می‌کند و event handler آن را مصرف می‌کند. event handler،‏ framework مربوط به Eventuate Tram برای Saga را فراخوانی می‌کند تا یک `CreateOrderSaga` بسازد.

![شکل ۶.۱۱](images/chapter-6/figure-6-11.png)

**شکل ۶.۱۱ — استفاده از event handler برای ساخت قابل‌اعتماد Saga پس از ساخت aggregate مبتنی بر Event Sourcing توسط سرویس**

هنگام نوشتن event handlerای که saga orchestrator می‌سازد، باید به خاطر داشته باشید که eventهای تکراری را مدیریت کند. delivery از نوع at-least-once یعنی event handler سازنده‌ی Saga ممکن است چند بار فراخوانی شود. باید مطمئن شوید فقط یک instance از Saga ساخته می‌شود.

رویکرد سرراست این است که ID مربوط به Saga را از attribute یکتایی در event مشتق کنید. چند گزینه وجود دارد. یکی اینکه ID مربوط به aggregate منتشرکننده‌ی event را به‌عنوان ID مربوط به Saga به کار ببرید. این روش برای Sagaهایی خوب است که در پاسخ به eventهای ساخت aggregate ساخته می‌شوند.

گزینه‌ی دیگر استفاده از ID مربوط به event به‌عنوان ID مربوط به Saga است. چون IDهای event یکتا هستند، این کار یکتا بودن ID مربوط به Saga را تضمین می‌کند. اگر event تکراری باشد، تلاش event handler برای ساخت Saga دچار failure می‌شود، چون آن ID از قبل وجود دارد. این گزینه زمانی مفید است که برای یک instance مشخص از aggregate، چند instance از همان Saga بتوانند وجود داشته باشند.

سرویسی که از event store مبتنی بر RDBMS استفاده می‌کند نیز می‌تواند با همین رویکرد event-driven،‏ Saga بسازد. یکی از مزیت‌های این رویکرد ترویج loose coupling است، چون سرویس‌هایی مثل `OrderService` دیگر Sagaها را صریحاً instantiate نمی‌کنند.

حالا که شیوه‌ی ساخت قابل‌اعتماد saga orchestrator را بررسی کردیم، ببینیم سرویس‌های مبتنی بر Event Sourcing چطور می‌توانند در Sagaهای مبتنی بر orchestration مشارکت کنند.

<!-- source-pdf-page: 243 -->

### ۶.۳.۳ پیاده‌سازی participant مبتنی بر Event Sourcing برای Saga

تصور کنید با Event Sourcing سرویسی را پیاده‌سازی کرده‌اید که باید در Sagaای مبتنی بر orchestration مشارکت کند. جای تعجب نیست که اگر سرویس از event store مبتنی بر RDBMS مثل Eventuate Local استفاده کند، به‌آسانی می‌توانید مطمئن شوید command messageهای Saga را به‌شکل atomic پردازش می‌کند و reply می‌فرستد. این سرویس می‌تواند event store را در همان تراکنش ACID آغازشده توسط framework مربوط به Eventuate Tram update کند. اما اگر سرویس از event storeای استفاده کند که نمی‌تواند در همان تراکنش مشارکت داشته باشد، باید رویکرد کاملاً متفاوتی به کار ببرید.

دو مسئله‌ی مختلف را باید حل کنید:

- مدیریت idempotent مربوط به command message
- فرستادن reply message به‌شکل atomic

اول شیوه‌ی پیاده‌سازی command message handlerهای idempotent را بررسی کنیم.

#### مدیریت idempotent مربوط به command message

اولین مسئله این است که participant مبتنی بر Event Sourcing برای Saga چطور می‌تواند پیام‌های تکراری را تشخیص دهد و دور بیندازد تا مدیریت idempotent مربوط به command message را پیاده‌سازی کند. خوشبختانه با سازوکار مدیریت idempotent پیام که پیش‌تر توضیح دادیم، حل این مسئله آسان است. participant یک Saga،‏ ID پیام را در eventهایی ثبت می‌کند که هنگام پردازش آن پیام تولید می‌شوند. participant پیش از update کردن aggregate با جست‌وجوی ID پیام در eventها بررسی می‌کند که قبلاً آن را پردازش نکرده باشد.

#### فرستادن reply message به‌شکل atomic

دومین مسئله این است که participant مبتنی بر Event Sourcing برای Saga چطور replyها را به‌شکل atomic بفرستد. از نظر تئوری saga orchestrator می‌تواند در eventهای منتشرشده توسط aggregate subscribe شود، اما این رویکرد دو مشکل دارد. اول اینکه command مربوط به Saga شاید وضعیت aggregate را واقعاً تغییر ندهد. در این سناریو aggregate هیچ eventی منتشر نمی‌کند، بنابراین replyای برای saga orchestrator فرستاده نمی‌شود. مشکل دوم این است که saga orchestrator مجبور می‌شود با participantهایی که از Event Sourcing استفاده می‌کنند متفاوت از بقیه برخورد کند؛ چون برای دریافت domain eventها، علاوه بر reply channel خودش باید در event channel مربوط به aggregate هم subscribe شود.

رویکرد بهتر این است که participant همچنان reply message را به reply channel مربوط به saga orchestrator بفرستد. اما به‌جای فرستادن مستقیم reply، فرایندی دوگامی اجرا کند:

1. وقتی command handler مربوط به Saga aggregateای می‌سازد یا update می‌کند، ترتیبی می‌دهد تا pseudo eventای از نوع `SagaReplyRequested` همراه eventهای واقعی منتشرشده توسط aggregate در event store ذخیره شود.
2. event handler مربوط به pseudo event نوع `SagaReplyRequested` با دیتای event،‏ reply message را می‌سازد و بعد آن را در reply channel مربوط به saga orchestrator می‌نویسد.

برای دیدن سازوکار این روش، نمونه‌ای را بررسی کنیم.

<!-- source-pdf-page: 244 -->

#### نمونه‌ی participant مبتنی بر Event Sourcing برای Saga

این نمونه Accounting Service، یکی از participantهای Create Order Saga، را بررسی می‌کند. شکل ۶.۱۲ نشان می‌دهد Accounting Service چطور command مربوط به `Authorize` را که Saga فرستاده مدیریت می‌کند. Accounting Service با framework مربوط به Eventuate Saga پیاده‌سازی شده است. Eventuate Saga یک framework اوپن‌سورس برای نوشتن Sagaهایی است که از Event Sourcing استفاده می‌کنند و بر framework مربوط به Eventuate Client بنا شده است.

![شکل ۶.۱۲](images/chapter-6/figure-6-12.png)

**شکل ۶.۱۲ — شیوه‌ی مشارکت Accounting Service مبتنی بر Event Sourcing در Create Order Saga**

این شکل تعامل Create Order Saga و `AccountingService` را نشان می‌دهد. ترتیب eventها چنین است:

<!-- source-pdf-page: 245 -->

1. Create Order Saga یک command از نوع `AuthorizeAccount` را از طریق messaging channel برای `AccountingService` می‌فرستد. `SagaCommandDispatcher` مربوط به framework نوع Eventuate Saga،‏ `AccountingServiceCommandHandler` را برای مدیریت command message فراخوانی می‌کند.
2. `AccountingServiceCommandHandler`،‏ command را به aggregate مشخص‌شده‌ی `Account` می‌فرستد.
3. aggregate دو event به نام‌های `AccountAuthorized` و `SagaReplyRequestedEvent` منتشر می‌کند.
4. `SagaReplyRequestedEventHandler` با فرستادن reply message برای `CreateOrderSaga`،‏ `SagaReplyRequestedEvent` را مدیریت می‌کند.

`AccountingServiceCommandHandler` در قطعه‌کد زیر با فراخوانی `AggregateRepository.update()` برای update کردن aggregate مربوط به `Account`،‏ command message نوع `AuthorizeAccount` را مدیریت می‌کند.

**قطعه‌کد ۶.۶ — مدیریت command messageهای فرستاده‌شده توسط Sagaها**

```java
public class AccountingServiceCommandHandler {

  @Autowired
  private AggregateRepository<Account, AccountCommand> accountRepository;

  public void authorize(CommandMessage<AuthorizeCommand> cm) {
    AuthorizeCommand command = cm.getCommand();
    accountRepository.update(command.getOrderId(),
            command,
            replyingTo(cm)
                .catching(AccountDisabledException.class,
                           () -> withFailure(new AccountDisabledReply()))
                .build());
  }

  ...
}
```

متد `authorize()` برای update کردن aggregate مربوط به `Account`،‏ `AggregateRepository` را فراخوانی می‌کند. سومین argument مربوط به `update()` که همان `UpdateOptions` است با expression زیر محاسبه می‌شود:

```java
replyingTo(cm)
    .catching(AccountDisabledException.class,
               () -> withFailure(new AccountDisabledReply()))
    .build()
```

این `UpdateOptions`ها متد `update()` را طوری پیکربندی می‌کنند که کارهای زیر را انجام دهد:

1. از ID پیام به‌عنوان idempotency key استفاده کند تا مطمئن شود پیام دقیقاً یک‌بار پردازش می‌شود. همان‌طور که پیش‌تر گفتیم، framework مربوط به Eventuate،‏ idempotency key را در همه‌ی eventهای تولیدشده ذخیره می‌کند تا تلاش‌های تکراری برای update کردن aggregate را تشخیص دهد و نادیده بگیرد.

<!-- source-pdf-page: 246 -->

2. یک pseudo event از نوع `SagaReplyRequestedEvent` به فهرست eventهای ذخیره‌شده در event store اضافه کند. وقتی `SagaReplyRequestedEventHandler`،‏ pseudo event نوع `SagaReplyRequestedEvent` را دریافت می‌کند، replyای به reply channel مربوط به `CreateOrderSaga` می‌فرستد.
3. وقتی aggregate،‏ `AccountDisabledException` پرتاب می‌کند، به‌جای error reply پیش‌فرض یک `AccountDisabledReply` بفرستد.

حالا که پیاده‌سازی participantهای Saga با Event Sourcing را بررسی کردیم، بیایید سراغ پیاده‌سازی saga orchestratorها برویم.

### ۶.۳.۴ پیاده‌سازی saga orchestratorها با Event Sourcing

تا اینجا توضیح دادم سرویس‌های مبتنی بر Event Sourcing چطور Sagaها را آغاز می‌کنند و در آن‌ها مشارکت دارند. برای پیاده‌سازی saga orchestratorها نیز می‌توانید از Event Sourcing استفاده کنید. این کار اجازه می‌دهد اپلیکیشن‌هایی توسعه دهید که کاملاً بر event store متکی‌اند.

هنگام پیاده‌سازی saga orchestrator باید سه مسئله‌ی کلیدی طراحی را حل کنید:

1. saga orchestrator را چطور persist کنیم؟
2. وضعیت orchestrator را چطور به‌شکل atomic تغییر دهیم و command message بفرستیم؟
3. چطور مطمئن شویم saga orchestrator،‏ reply messageها را دقیقاً یک‌بار پردازش می‌کند؟

فصل ۴ شیوه‌ی پیاده‌سازی saga orchestrator مبتنی بر RDBMS را توضیح داد. بیایید روش حل این مسئله‌ها با Event Sourcing را بررسی کنیم.

#### persist کردن saga orchestrator با Event Sourcing

saga orchestrator چرخه‌ی عمر خیلی ساده‌ای دارد. اول ساخته می‌شود و بعد در پاسخ به replyهای participantهای Saga update می‌شود. بنابراین می‌توانیم Saga را با eventهای زیر persist کنیم:

- `SagaOrchestratorCreated`:‏ saga orchestrator ساخته شده است.
- `SagaOrchestratorUpdated`:‏ saga orchestrator update شده است.

saga orchestrator هنگام ساخته شدن event مربوط به `SagaOrchestratorCreated` و پس از update شدن event مربوط به `SagaOrchestratorUpdated` را منتشر می‌کند. این eventها دیتای لازم برای بازسازی وضعیت saga orchestrator را دارند. برای نمونه eventهای `CreateOrderSaga` توضیح‌داده‌شده در فصل ۴، یک `CreateOrderSagaState` serializeشده، مثلاً با JSON، خواهند داشت.

#### فرستادن قابل‌اعتماد command messageها

یکی دیگر از مسئله‌های کلیدی طراحی این است که وضعیت Saga را چطور به‌شکل atomic update کنیم و command بفرستیم. همان‌طور که فصل ۴ توضیح داد، پیاده‌سازی Saga مبتنی بر Eventuate Tram با update کردن orchestrator و درج command message در message table، هردو را در همان تراکنش انجام می‌دهد. اپلیکیشنی که از

<!-- source-pdf-page: 247 -->

event store مبتنی بر RDBMS مثل Eventuate Local استفاده می‌کند می‌تواند همان رویکرد را به کار ببرد. اپلیکیشنی که از event store مبتنی بر NoSQL مثل Eventuate SaaS استفاده می‌کند نیز با وجود مدل تراکنش بسیار محدودش می‌تواند رویکردی مشابه داشته باشد.

ترفند کار این است که `SagaCommandEvent`ای را persist کنیم که نماینده‌ی command ارسالی است. بعد event handler در `SagaCommandEvent`ها subscribe می‌شود و هر command message را به channel مناسب می‌فرستد. شکل ۶.۱۳ سازوکار این روش را نشان می‌دهد.

![شکل ۶.۱۳](images/chapter-6/figure-6-13.png)

**شکل ۶.۱۳ — شیوه‌ی فرستادن commandها به participantهای Saga توسط saga orchestrator مبتنی بر Event Sourcing**

saga orchestrator برای فرستادن commandها فرایندی دوگامی اجرا می‌کند:

1. saga orchestrator برای هر command ارسالی یک `SagaCommandEvent` منتشر می‌کند. `SagaCommandEvent` همه‌ی دیتای لازم برای فرستادن command، مثل destination channel و command object، را دارد. این eventها در event store persist می‌شوند.
2. event handler این `SagaCommandEvent`ها را پردازش و command messageها را به destination message channel می‌فرستد.

این رویکرد دوگامی تضمین می‌کند command دست‌کم یک‌بار فرستاده شود.

چون event store،‏ delivery از نوع at-least-once را فراهم می‌کند، ممکن است event handler چند بار با همان event فراخوانی شود. در نتیجه event handler مربوط به `SagaCommandEvent`ها command messageهای تکراری می‌فرستد. خوشبختانه participant یک Saga می‌تواند commandهای تکراری را با سازوکار زیر به‌آسانی تشخیص دهد و دور بیندازد.

<!-- source-pdf-page: 248 -->

ID مربوط به `SagaCommandEvent` که یکتا بودنش تضمین شده است به‌عنوان ID مربوط به command message استفاده می‌شود. در نتیجه پیام‌های تکراری ID یکسانی خواهند داشت. participant یک Saga که command message تکراری دریافت می‌کند، با سازوکاری که پیش‌تر توضیح دادیم آن را دور می‌اندازد.

#### پردازش دقیقاً یک‌باره‌ی replyها

saga orchestrator باید reply messageهای تکراری را هم تشخیص دهد و دور بیندازد؛ کاری که با سازوکار توضیح‌داده‌شده در قبل انجام می‌شود. orchestrator،‏ ID مربوط به reply message را داخل eventهایی ذخیره می‌کند که هنگام پردازش reply منتشر می‌کند. به این ترتیب به‌آسانی تشخیص می‌دهد پیام تکراری است یا نه.

همان‌طور که می‌بینید Event Sourcing پایه‌ی خوبی برای پیاده‌سازی Sagaهاست. این مزیت در کنار مزیت‌های دیگر Event Sourcing قرار می‌گیرد؛ از جمله تولید ذاتاً قابل‌اعتماد event با هر تغییر دیتا، audit logging قابل‌اعتماد و امکان اجرای temporal query. البته Event Sourcing راه‌حلی جادویی نیست. یادگیری‌اش زمان قابل‌توجهی می‌برد و تکامل schema مربوط به event همیشه سرراست نیست. با وجود این معایب، Event Sourcing نقش مهمی در معماری میکروسرویس دارد. در فصل بعد مسیر بحث را عوض می‌کنیم و سراغ چالش دیگری در مدیریت distributed data در معماری میکروسرویس می‌رویم: queryها. توضیح می‌دهم queryهایی را چطور پیاده‌سازی کنید که دیتای پراکنده میان چند سرویس را دریافت می‌کنند.

## خلاصه

- Event Sourcing یک aggregate را به‌صورت دنباله‌ای از eventها persist می‌کند. هر event نماینده‌ی ساخت aggregate یا تغییر وضعیت آن است. اپلیکیشن با replay کردن eventها وضعیت aggregate را بازسازی می‌کند. Event Sourcing تاریخچه‌ی domain object را حفظ می‌کند، audit log دقیقی فراهم می‌کند و domain eventها را به‌شکل قابل‌اعتماد منتشر می‌کند.
- snapshotها با کاهش تعداد eventهایی که باید replay شوند، کارایی را بهتر می‌کنند.
- eventها در event store ذخیره می‌شوند؛ ترکیبی از دیتابیس و message broker. وقتی سرویس eventی را در event store ذخیره می‌کند، event store آن را به subscriberها تحویل می‌دهد.
- Eventuate Local یک event store اوپن‌سورس مبتنی بر MySQL و Apache Kafka است. توسعه‌دهندگان با framework مربوط به Eventuate Client،‏ aggregate و event handler می‌نویسند.
- یکی از چالش‌های استفاده از Event Sourcing، مدیریت تکامل eventهاست. اپلیکیشن هنگام replay کردن eventها شاید مجبور باشد چند version از event را مدیریت کند. یک راه‌حل خوب upcasting است که هنگام load شدن eventها از event store، آن‌ها را به جدیدترین version ارتقا می‌دهد.
- حذف دیتا در اپلیکیشن مبتنی بر Event Sourcing دشوار است. اپلیکیشن برای رعایت مقرراتی مثل GDPR اتحادیه‌ی اروپا که حذف دیتای افراد را الزامی می‌کند باید از تکنیک‌هایی مثل encryption و pseudonymization استفاده کند.

<!-- source-pdf-page: 249 -->

- Event Sourcing راهی ساده برای پیاده‌سازی Sagaهای مبتنی بر choreography است. سرویس‌ها event handlerهایی دارند که به eventهای منتشرشده توسط aggregateهای مبتنی بر Event Sourcing گوش می‌دهند.
- Event Sourcing روش خوبی برای پیاده‌سازی saga orchestratorهاست. در نتیجه می‌توانید اپلیکیشن‌هایی بنویسید که منحصراً از event store استفاده می‌کنند.
