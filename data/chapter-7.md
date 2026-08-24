# فصل هفت: پیاده‌سازی Queryها در معماری میکروسرویس

<!-- source-pdf-page: 250 -->

## در این فصل می‌خوانید

- چالش‌های Query گرفتن از دیتا در معماری میکروسرویس
- چه وقت و چطور Queryها را با الگوی API composition پیاده کنیم
- چه وقت و چطور Queryها را با الگوی Command Query Responsibility Segregation یا CQRS پیاده کنیم

مری و تیمش تازه داشتند با ایده‌ی استفاده از Saga برای حفظ سازگاری دیتا کنار می‌آمدند که فهمیدند هنگام مهاجرت اپلیکیشن FTGO به میکروسرویس‌ها، مدیریت تراکنش تنها چالش مرتبط با دیتای توزیع‌شده نیست. آن‌ها باید راه پیاده‌سازی Queryها را هم پیدا می‌کردند.

اپلیکیشن FTGO برای پشتیبانی از UI، operationهای Query متنوعی پیاده می‌کند. پیاده‌سازی این Queryها در اپلیکیشن مونولیتی فعلی نسبتاً سرراست است، چون فقط یک دیتابیس دارد. در بیشتر موارد، توسعه‌دهندگان FTGO فقط باید چند دستور `SELECT` در SQL می‌نوشتند و indexهای لازم را تعریف می‌کردند. اما مری فهمید نوشتن Query در معماری میکروسرویس دشوار است. Queryها اغلب باید دیتایی را بازیابی کنند که میان

<!-- source-pdf-page: 251 -->

دیتابیس‌های متعلق به چند سرویس پراکنده شده است. بااین‌حال نمی‌توانید از سازوکار سنتی distributed query استفاده کنید، چون حتی اگر از نظر فنی شدنی باشد، encapsulation را نقض می‌کند.

برای نمونه، operationهای Query اپلیکیشن FTGO را در نظر بگیرید که در فصل ۲ توضیح دادیم. بعضی Queryها دیتایی را بازیابی می‌کنند که فقط به یک سرویس تعلق دارد. مثلاً Query مربوط به `findConsumerProfile()` دیتای Consumer Service را برمی‌گرداند. اما operationهای دیگری مثل `findOrder()` و `findOrderHistory()` دیتای متعلق به چند سرویس را برمی‌گردانند. پیاده‌سازی این operationها به همان اندازه سرراست نیست.

برای پیاده‌سازی operationهای Query در معماری میکروسرویس دو الگوی متفاوت وجود دارد:

- **الگوی API composition:** ساده‌ترین رویکرد است و هرجا ممکن باشد باید از آن استفاده کنید. در این الگو، client سرویس‌های مالک دیتا مسئول فراخوانی آن سرویس‌ها و ترکیب نتیجه‌هاست.
- **الگوی Command Query Responsibility Segregation یا CQRS:** از API composition قدرتمندتر، اما پیچیده‌تر است. این الگو یک یا چند view database نگه می‌دارد که تنها هدفشان پشتیبانی از Queryهاست.

پس از بررسی این دو الگو، درباره‌ی طراحی viewهای CQRS حرف می‌زنم و بعد یک view نمونه را پیاده می‌کنم. بیایید از الگوی API composition شروع کنیم.

## ۷.۱ Query گرفتن با الگوی API composition

اپلیکیشن FTGO تعداد زیادی operation مربوط به Query پیاده می‌کند. همان‌طور که گفتیم، بعضی Queryها دیتا را از یک سرویس می‌گیرند. پیاده‌سازی این Queryها معمولاً سرراست است؛ هرچند جلوتر در همین فصل، وقتی به الگوی CQRS برسیم، نمونه‌هایی از Queryهای تک‌سرویسی را می‌بینید که پیاده‌سازی‌شان دشوار است.

Queryهایی هم وجود دارند که دیتا را از چند سرویس بازیابی می‌کنند. در این بخش operation مربوط به `findOrder()` را شرح می‌دهم که نمونه‌ای از همین Queryهاست. چالش‌هایی را توضیح می‌دهم که معمولاً هنگام پیاده‌سازی این نوع Query در معماری میکروسرویس پیش می‌آیند. سپس الگوی API composition را معرفی می‌کنم و نشان می‌دهم چطور با آن Queryهایی مثل `findOrder()` را پیاده کنید.

### ۷.۱.۱ operation مربوط به `findOrder()`

operation مربوط به `findOrder()` یک سفارش را با primary key آن بازیابی می‌کند. پارامترش `orderId` است و objectای از نوع `OrderDetails` برمی‌گرداند که اطلاعات سفارش را در خود دارد. همان‌طور که شکل ۷.۱ نشان می‌دهد، یک ماژول frontend مثل اپلیکیشن موبایل یا وب که view مربوط به Order Status را پیاده می‌کند، این operation را فراخوانی می‌کند.

اطلاعاتی که view مربوط به Order Status نمایش می‌دهد شامل اطلاعات پایه‌ی سفارش است؛ از جمله وضعیت سفارش، وضعیت پرداخت، وضعیت سفارش از دید

<!-- source-pdf-page: 252 -->

![شکل ۷.۱](images/chapter-7/figure-7-1.png)

**شکل ۷.۱ — operation مربوط به `findOrder()` را یکی از ماژول‌های frontend در FTGO فراخوانی می‌کند و جزئیات یک `Order` را پس می‌گیرد.**

رستوران و وضعیت delivery، از جمله موقعیت و زمان تخمینی تحویل اگر سفارش در راه باشد.

اپلیکیشن مونولیتی FTGO چون دیتایش در یک دیتابیس قرار دارد، می‌تواند جزئیات سفارش را به‌سادگی با اجرای یک دستور `SELECT` بازیابی کند که جدول‌های مختلف را به هم join می‌زند. در مقابل، در نسخه‌ی مبتنی بر میکروسرویس FTGO، دیتا میان سرویس‌های زیر پخش شده است:

- **Order Service:** اطلاعات پایه‌ی سفارش، از جمله جزئیات و وضعیت آن
- **Kitchen Service:** وضعیت سفارش از دید رستوران و زمان تخمینی آماده‌شدن آن برای pickup
- **Delivery Service:** وضعیت delivery سفارش، اطلاعات تخمینی تحویل و موقعیت فعلی آن
- **Accounting Service:** وضعیت پرداخت سفارش

هر clientی که به جزئیات سفارش نیاز دارد باید از همه‌ی این سرویس‌ها سؤال کند.

### ۷.۱.۲ مروری بر الگوی API composition

یکی از راه‌های پیاده‌سازی operationهایی مثل `findOrder()` که دیتای متعلق به چند سرویس را بازیابی می‌کنند، استفاده از الگوی API composition است. این الگو یک

<!-- source-pdf-page: 253 -->

operation مربوط به Query را با فراخوانی سرویس‌های مالک دیتا و ترکیب نتیجه‌ها پیاده می‌کند. شکل ۷.۲ ساختار این الگو را نشان می‌دهد. این الگو دو نوع participant دارد:

- **API composer:** با Query گرفتن از provider serviceها، operation مربوط به Query را پیاده می‌کند.
- **Provider service:** سرویسی است که مالک بخشی از دیتای بازگشتی Query است.

![شکل ۷.۲](images/chapter-7/figure-7-2.png)

**شکل ۷.۲ — الگوی API composition از یک API composer و دو یا چند provider service تشکیل شده است:** API composer با Query گرفتن از providerها و ترکیب نتیجه‌ها، Query را پیاده می‌کند.

شکل ۷.۲ سه provider service را نشان می‌دهد. API composer دیتا را از آن‌ها می‌گیرد و نتیجه‌ها را با هم ترکیب می‌کند. API composer می‌تواند clientی مثل یک اپلیکیشن وب باشد که برای render کردن صفحه‌ی وب به دیتا نیاز دارد. یا می‌تواند سرویسی مثل API gateway و گونه‌ی Backends for frontends آن باشد که در فصل ۸ توضیح می‌دهیم و operation مربوط به Query را به‌شکل یک API endpoint در اختیار دیگران می‌گذارد.

> **Pattern: API composition**
>
> Queryای را که دیتای چند سرویس را بازیابی می‌کند، با Query گرفتن از API هر سرویس و ترکیب نتیجه‌ها پیاده کنید. [شرح الگو](http://microservices.io/patterns/data/api-composition.html)

اینکه بتوانید یک operation مشخص را با این الگو پیاده کنید، به عوامل مختلفی بستگی دارد؛ از جمله نحوه‌ی partition شدن دیتا، قابلیت APIهایی که سرویس‌های مالک دیتا ارائه می‌کنند و قابلیت دیتابیس‌های آن سرویس‌ها. مثلاً حتی اگر provider serviceها API لازم برای بازیابی

<!-- source-pdf-page: 254 -->

دیتای موردنیاز را داشته باشند، aggregator شاید مجبور شود join بزرگ و ناکارآمدی را داخل memory انجام دهد. جلوتر نمونه‌هایی از operationهایی را می‌بینید که با این الگو قابل پیاده‌سازی نیستند. خوشبختانه این الگو در سناریوهای زیادی کاربرد دارد. برای دیدن نمونه‌ی عملی آن، یک مثال را بررسی کنیم.

### ۷.۱.۳ پیاده‌سازی operation مربوط به `findOrder()` با الگوی API composition

Query مربوط به `findOrder()` متناظر با یک equi-join ساده بر پایه‌ی primary key است. منطقی است انتظار داشته باشیم هر provider service یک API endpoint برای بازیابی دیتای لازم با `orderId` داشته باشد. در نتیجه `findOrder()` گزینه‌ی بسیار خوبی برای پیاده‌سازی با الگوی API composition است. API composer چهار سرویس را فراخوانی و نتیجه‌ها را با هم ترکیب می‌کند. شکل ۷.۳ طراحی Find Order Composer را نشان می‌دهد.

![شکل ۷.۳](images/chapter-7/figure-7-3.png)

**شکل ۷.۳ — پیاده‌سازی `findOrder()` با الگوی API composition**

در این مثال، API composer سرویسی است که Query را به‌شکل یک REST endpoint ارائه می‌کند. provider serviceها نیز REST API پیاده می‌کنند، اما اگر سرویس‌ها به‌جای HTTP از پروتکل IPC دیگری مثل gRPC استفاده کنند، مفهوم تغییری نمی‌کند. Find Order Composer یک REST endpoint به نام `GET /order/{orderId}` پیاده می‌کند. چهار سرویس را فراخوانی می‌کند و responseها را با `orderId` به هم join می‌زند. هر provider service یک REST endpoint دارد که response متناظر با یک aggregate را برمی‌گرداند. Order Service نسخه‌ی خودش از `Order` را با primary key بازیابی می‌کند و سرویس‌های دیگر برای بازیابی aggregateهایشان از `orderId` به‌عنوان foreign key استفاده می‌کنند.

همان‌طور که می‌بینید، الگوی API composition بسیار ساده است. حالا دو مسئله‌ی طراحی را بررسی کنیم که هنگام استفاده از این الگو باید حل کنید.

<!-- source-pdf-page: 255 -->

### ۷.۱.۴ مسائل طراحی API composition

هنگام استفاده از این الگو باید به دو مسئله‌ی طراحی رسیدگی کنید:

- کدام component معماری نقش API composer مربوط به operation را بازی کند؟
- منطق aggregation کارآمد را چطور بنویسیم؟

بیایید هرکدام را بررسی کنیم.

#### چه کسی نقش API composer را بازی می‌کند؟

یکی از تصمیم‌ها این است که چه کسی نقش API composer مربوط به Query را بازی کند. سه گزینه دارید. گزینه‌ی اول که شکل ۷.۴ نشان می‌دهد این است که یکی از clientهای سرویس‌ها API composer باشد.

![شکل ۷.۴](images/chapter-7/figure-7-4.png)

**شکل ۷.۴ — پیاده‌سازی API composition در client:** client برای بازیابی دیتا از provider serviceها Query می‌گیرد.

یک frontend client مثل اپلیکیشن وب که view مربوط به Order Status را پیاده کرده و روی همان LAN اجرا می‌شود، می‌تواند با این الگو جزئیات سفارش را به‌شکل کارآمد بازیابی کند. اما همان‌طور که در فصل ۸ می‌بینید، این گزینه برای clientهایی که بیرون firewall هستند و از طریق شبکه‌ای کندتر به سرویس‌ها دسترسی دارند، احتمالاً عملی نیست.

گزینه‌ی دوم که شکل ۷.۵ نشان می‌دهد این است که API gateway ــ که API خارجی اپلیکیشن را پیاده می‌کند ــ برای یک operation مربوط به Query نقش API composer را داشته باشد.

این گزینه وقتی منطقی است که operation بخشی از API خارجی اپلیکیشن باشد. API gateway به‌جای route کردن request به سرویسی دیگر، منطق API composition را خودش پیاده می‌کند. در نتیجه clientی مثل دستگاه موبایل که بیرون firewall اجرا می‌شود، می‌تواند دیتای چندین سرویس را با یک API call به‌شکل کارآمد بازیابی کند. در فصل ۸ درباره‌ی API gateway حرف می‌زنم.

گزینه‌ی سوم که شکل ۷.۶ نشان می‌دهد، پیاده‌سازی API composer به‌شکل یک سرویس مستقل است.

<!-- source-pdf-page: 256 -->

![شکل ۷.۵](images/chapter-7/figure-7-5.png)

**شکل ۷.۵ — پیاده‌سازی API composition در API gateway:** API از provider serviceها Query می‌گیرد، دیتا را بازیابی و نتیجه‌ها را ترکیب می‌کند و response را به client برمی‌گرداند.

![شکل ۷.۶](images/chapter-7/figure-7-6.png)

**شکل ۷.۶ — operation مربوط به Query که چند client و سرویس از آن استفاده می‌کنند، به‌شکل یک سرویس مستقل پیاده می‌شود.**

<!-- source-pdf-page: 257 -->

این گزینه را باید برای Queryای به کار ببرید که چند سرویس در داخل اپلیکیشن از آن استفاده می‌کنند. همین operation می‌تواند برای Queryهای بیرونی‌ای هم استفاده شود که منطق aggregationشان پیچیده‌تر از آن است که داخل API gateway قرار بگیرد.

#### API composerها باید از reactive programming model استفاده کنند

هنگام توسعه‌ی distributed system، کمینه‌کردن latency همیشه دغدغه است. API composer هرجا ممکن باشد باید provider serviceها را موازی فراخوانی کند تا زمان response مربوط به Query کمینه شود. مثلاً Find Order Aggregator باید چهار سرویس را هم‌زمان فراخوانی کند، چون callها به هم وابسته نیستند. البته گاهی API composer برای فراخوانی یک سرویس به نتیجه‌ی provider service دیگری نیاز دارد. در این حالت مجبور است بعضی ــ و امیدواریم نه همه‌ی ــ providerها را ترتیبی فراخوانی کند.

منطق اجرای کارآمد ترکیبی از فراخوانی‌های ترتیبی و موازی می‌تواند پیچیده باشد. API composer برای اینکه هم نگهداشت‌پذیر و هم performant و scalable باشد، باید از طراحی reactive مبتنی بر `CompletableFuture` در Java، observableهای RxJava یا abstraction معادل دیگری استفاده کند. در فصل ۸ و هنگام بررسی الگوی API gateway بیشتر درباره‌ی این موضوع حرف می‌زنم.

### ۷.۱.۵ مزایا و معایب الگوی API composition

این الگو راهی ساده و شهودی برای پیاده‌سازی operationهای Query در معماری میکروسرویس است، اما چند عیب دارد:

- overhead بیشتر
- خطر کاهش availability
- نبود سازگاری transactional دیتا

بیایید آن‌ها را بررسی کنیم.

#### overhead بیشتر

یکی از معایب این الگو، overhead فراخوانی چند سرویس و Query گرفتن از چند دیتابیس است. در اپلیکیشن مونولیتی، client می‌تواند دیتا را با یک request بگیرد که اغلب فقط یک database query اجرا می‌کند. در مقابل، الگوی API composition چند request و database query ایجاد می‌کند. بنابراین منابع پردازشی و شبکه‌ای بیشتری لازم است و هزینه‌ی اجرای اپلیکیشن بالا می‌رود.

#### خطر کاهش availability

عیب دیگر این الگو کاهش availability است. همان‌طور که در فصل ۳ گفتیم، availability یک operation با افزایش تعداد سرویس‌های درگیر کم می‌شود. چون پیاده‌سازی یک Query دست‌کم سه سرویس را درگیر می‌کند ــ API composer و حداقل دو provider service ــ availability آن به‌طور چشمگیری کمتر از یک سرویس تنهاست. مثلاً اگر availability هر سرویس ۹۹٫۵٪ باشد، availability endpoint مربوط به `findOrder()` که چهار provider service را فراخوانی می‌کند، برابر `99.5%^(4+1) = 97.5%` خواهد بود!

برای بهترکردن availability دو استراتژی دارید. استراتژی اول این است که وقتی provider service

<!-- source-pdf-page: 258 -->

در دسترس نیست، API composer دیتای cacheشده‌ی قبلی را برگرداند. API composer گاهی برای بهبود performance دیتای بازگشتی provider service را cache می‌کند و می‌تواند از همان cache برای افزایش availability هم استفاده کند. اگر provider در دسترس نباشد، API composer می‌تواند دیتای cache را برگرداند، هرچند شاید قدیمی باشد.

استراتژی دیگر برای بهبود availability این است که API composer دیتای ناقص برگرداند. مثلاً فرض کنید Kitchen Service موقتاً در دسترس نیست. API composer مربوط به `findOrder()` می‌تواند دیتای این سرویس را از response حذف کند، چون UI هنوز می‌تواند اطلاعات مفیدی نمایش دهد. در فصل ۸ جزئیات بیشتری درباره‌ی طراحی API، caching و reliability می‌بینید.

#### نبود سازگاری transactional دیتا

عیب دیگر الگوی API composition نبود سازگاری دیتا است. اپلیکیشن مونولیتی معمولاً operation مربوط به Query را داخل یک database transaction اجرا می‌کند. تراکنش‌های ACID ــ با درنظرگرفتن جزئیات سطح‌های isolation ــ تضمین می‌کنند اپلیکیشن نمایی سازگار از دیتا داشته باشد، حتی اگر چند database query اجرا کند. در مقابل، الگوی API composition چند Query را روی چند دیتابیس اجرا می‌کند؛ پس ممکن است operation دیتای ناسازگار برگرداند.

مثلاً `Order` بازیابی‌شده از Order Service شاید در وضعیت `CANCELLED` باشد، درحالی‌که `Ticket` متناظر در Kitchen Service هنوز cancel نشده است. API composer باید این اختلاف را حل کند و همین پیچیدگی کد را بالا می‌برد. بدتر اینکه API composer همیشه نمی‌تواند دیتای ناسازگار را تشخیص دهد و ممکن است آن را به client برگرداند.

با وجود این معایب، الگوی API composition فوق‌العاده مفید است و می‌توانید خیلی از operationهای Query را با آن پیاده کنید. بااین‌حال بعضی Queryها را نمی‌شود با این الگو به‌شکل کارآمد پیاده کرد. مثلاً شاید API composer مجبور شود join بزرگی را روی datasetهای بزرگ داخل memory انجام دهد.

معمولاً بهتر است این نوع Queryها را با الگوی CQRS پیاده کنید. بیایید ببینیم این الگو چطور کار می‌کند.

## ۷.۲ استفاده از الگوی CQRS

خیلی از اپلیکیشن‌های سازمانی از یک RDBMS به‌عنوان transactional system of record و از دیتابیس جست‌وجوی متن مثل Elasticsearch یا Solr برای Queryهای متنی استفاده می‌کنند. بعضی اپلیکیشن‌ها با نوشتن هم‌زمان در هر دو دیتابیس، آن‌ها را sync نگه می‌دارند. بعضی دیگر به‌صورت دوره‌ای دیتا را از RDBMS به موتور جست‌وجوی متن کپی می‌کنند. اپلیکیشن‌هایی با این معماری از قوت چند دیتابیس بهره می‌برند: ویژگی‌های transactional در RDBMS و قابلیت‌های Query در دیتابیس متنی.

> **Pattern: Command Query Responsibility Segregation**
>
> Queryای را که به دیتای چند سرویس نیاز دارد، با استفاده از eventها برای نگهداری یک view فقط‌خواندنی پیاده کنید که دیتای سرویس‌ها را replicate می‌کند. [شرح الگو](http://microservices.io/patterns/data/cqrs.html)

<!-- source-pdf-page: 259 -->

CQRS تعمیمی از این نوع معماری است. یک یا چند view database ــ نه فقط دیتابیس جست‌وجوی متن ــ نگه می‌دارد که یک یا چند Query اپلیکیشن را پیاده می‌کنند. برای اینکه ببینیم چرا این کار مفید است، چند Query را بررسی می‌کنیم که با API composition به‌شکل کارآمد پیاده نمی‌شوند. سپس طرز کار CQRS و مزایا و معایبش را توضیح می‌دهم. اول ببینیم چه وقت به CQRS نیاز دارید.

### ۷.۲.۱ انگیزه‌های استفاده از CQRS

الگوی API composition راه خوبی برای پیاده‌سازی خیلی از Queryهایی است که باید دیتا را از چند سرویس بگیرند. متأسفانه این الگو فقط بخشی از مسئله‌ی Query گرفتن در معماری میکروسرویس را حل می‌کند، چون بعضی Queryهای چندسرویسی را نمی‌تواند به‌شکل کارآمد پیاده کند.

علاوه بر این، بعضی Queryهای تک‌سرویسی هم پیاده‌سازی دشواری دارند. شاید دیتابیس سرویس از Query به‌شکل کارآمد پشتیبانی نکند. گاهی هم منطقی است که سرویسی Query روی دیتای متعلق به سرویس دیگری را پیاده کند. بیایید این مشکلات را بررسی کنیم و از یک Query چندسرویسی شروع کنیم که API composition آن را به‌شکل کارآمد پیاده نمی‌کند.

#### پیاده‌سازی operation مربوط به `findOrderHistory()`

operation مربوط به `findOrderHistory()` تاریخچه‌ی سفارش‌های یک مشتری را بازیابی می‌کند. چند پارامتر دارد:

- `consumerId`: مشتری را مشخص می‌کند.
- `pagination`: صفحه‌ای از نتیجه‌ها که باید برگردد.
- `filter`: معیارهای فیلتر شامل بیشینه‌ی سن سفارش‌ها، وضعیت اختیاری سفارش و keywordهای اختیاری منطبق با نام رستوران و آیتم‌های منو.

این Query یک object از نوع `OrderHistory` برمی‌گرداند که خلاصه‌ی سفارش‌های منطبق را از جدید به قدیم مرتب کرده است. ماژولی که view مربوط به Order History را پیاده می‌کند آن را فراخوانی می‌کند. این view خلاصه‌ی هر سفارش را شامل شماره، وضعیت، مبلغ کل و زمان تخمینی تحویل نمایش می‌دهد.

در ظاهر این operation شبیه `findOrder()` است و فقط به‌جای یک سفارش، چند سفارش برمی‌گرداند. شاید به نظر برسد API composer فقط باید همان Query را روی هر provider service اجرا و نتیجه‌ها را ترکیب کند، اما متأسفانه به این سادگی نیست.

دلیلش این است که همه‌ی سرویس‌ها attributeهای لازم برای filter یا sort را ذخیره نمی‌کنند. مثلاً یکی از معیارهای filter در `findOrderHistory()`، keyword منطبق با یک آیتم منوست. فقط Order Service و Kitchen Service آیتم‌های منوی `Order` را ذخیره می‌کنند. Delivery Service و Accounting Service آیتم‌های منو را ندارند و نمی‌توانند دیتایشان را با این keyword فیلتر کنند. به همین ترتیب، Kitchen Service و Delivery Service نمی‌توانند بر اساس attribute مربوط به `orderCreationDate` مرتب‌سازی کنند.

<!-- source-pdf-page: 260 -->

API composer به دو روش می‌تواند این مشکل را حل کند. راه اول، همان‌طور که شکل ۷.۷ نشان می‌دهد، انجام join داخل memory است. همه‌ی سفارش‌های مشتری را از Delivery Service و Accounting Service می‌گیرد و با سفارش‌های بازیابی‌شده از Order Service و Kitchen Service join می‌زند.

![شکل ۷.۷](images/chapter-7/figure-7-7.png)

**شکل ۷.۷ — API composition نمی‌تواند سفارش‌های مشتری را به‌شکل کارآمد بازیابی کند، چون بعضی providerها مثل Delivery Service، attributeهای لازم برای filtering را ذخیره نمی‌کنند.**

عیب این رویکرد این است که شاید API composer مجبور شود datasetهای بزرگی را بگیرد و join بزند که ناکارآمد است.

راه دیگر این است که API composer سفارش‌های منطبق را از Order Service و Kitchen Service بگیرد و بعد سفارش‌ها را با ID از سرویس‌های دیگر درخواست کند. اما این راه فقط وقتی عملی است که آن سرویس‌ها bulk fetch API داشته باشند. درخواست جداگانه‌ی هر سفارش احتمالاً به‌دلیل ترافیک شبکه‌ی زیاد ناکارآمد خواهد بود.

Queryهایی مثل `findOrderHistory()` از API composer می‌خواهند کارکرد query execution engine در RDBMS را دوباره بسازد. از یک طرف شاید کار را از دیتابیس کم‌تر scalable به اپلیکیشن scalableتر منتقل کند، اما از طرف دیگر ناکارآمدتر است. ضمن اینکه توسعه‌دهنده باید قابلیت‌های کسب‌وکار بنویسد، نه query execution engine.

در ادامه نشان می‌دهم چطور الگوی CQRS را به کار ببرید و از datastore جداگانه‌ای استفاده کنید که برای پیاده‌سازی کارآمد `findOrderHistory()` طراحی شده است.

<!-- source-pdf-page: 261 -->

اما اول نمونه‌ای از Queryای را ببینیم که با وجود محلی‌بودن در یک سرویس، پیاده‌سازی دشواری دارد.

#### یک Query دشوار در یک سرویس: `findAvailableRestaurants()`

همان‌طور که دیدید، پیاده‌سازی Queryهایی که دیتا را از چند سرویس بازیابی می‌کنند می‌تواند دشوار باشد. اما حتی Queryهای محلی یک سرویس هم گاهی سخت‌اند. دو دلیل رایج دارد. نخست اینکه گاهی مناسب نیست سرویس مالک دیتا خودش Query را پیاده کند؛ موضوعی که کمی بعد بررسی می‌کنیم. دلیل دیگر این است که گاهی دیتابیس یا data model سرویس از Query به‌شکل کارآمد پشتیبانی نمی‌کند.

برای نمونه operation مربوط به `findAvailableRestaurants()` را در نظر بگیرید. این Query رستوران‌هایی را پیدا می‌کند که در زمان مشخصی امکان تحویل به آدرس معینی را دارند. هسته‌ی Query یک جست‌وجوی geospatial یا مبتنی بر موقعیت است که رستوران‌های واقع در فاصله‌ی مشخصی از آدرس تحویل را پیدا می‌کند. این Query بخش حیاتی فرایند سفارش است و ماژول UI نمایش‌دهنده‌ی رستوران‌های موجود آن را فراخوانی می‌کند.

چالش اصلی پیاده‌سازی این operation، اجرای کارآمد geospatial query است. روش پیاده‌سازی `findAvailableRestaurants()` به قابلیت دیتابیسی بستگی دارد که رستوران‌ها را ذخیره می‌کند. مثلاً پیاده‌سازی این Query با MongoDB یا extensionهای geospatial در PostgreSQL و MySQL سرراست است. این دیتابیس‌ها از datatype، index و Queryهای geospatial پشتیبانی می‌کنند. با استفاده از یکی از آن‌ها، Restaurant Service هر `Restaurant` را به‌شکل database recordای با attribute مربوط به `location` نگه می‌دارد و رستوران‌های موجود را با geospatial queryای پیدا می‌کند که index مربوط به `location` آن را بهینه کرده است.

اگر FTGO رستوران‌ها را در نوع دیگری از دیتابیس ذخیره کند، پیاده‌سازی `findAvailableRestaurant()` دشوارتر می‌شود. اپلیکیشن باید replicaای از دیتای رستوران را در قالبی نگه دارد که برای geospatial query طراحی شده باشد. مثلاً می‌تواند از [Geospatial Indexing Library for DynamoDB](https://github.com/awslabs/dynamodb-geo) استفاده کند که یک table را به‌عنوان geospatial index به کار می‌برد. یا replicaی دیتای رستوران را در نوع کاملاً متفاوتی از دیتابیس ذخیره کند؛ وضعیتی بسیار شبیه استفاده از دیتابیس جست‌وجوی متن برای Queryهای متنی.

چالش استفاده از replica این است که هر وقت دیتای اصلی تغییر کرد، replica هم به‌روز بماند. همان‌طور که جلوتر می‌بینید، CQRS مسئله‌ی sync کردن replicaها را حل می‌کند.

#### نیاز به separation of concerns

دلیل دیگر دشواری بعضی Queryهای تک‌سرویسی این است که گاهی سرویس مالک دیتا نباید پیاده‌کننده‌ی Query باشد. `findAvailableRestaurants()` دیتای متعلق به Restaurant Service را بازیابی می‌کند. این سرویس به صاحبان رستوران اجازه می‌دهد profile و آیتم‌های منوی رستوران را مدیریت کنند. attributeهای مختلف رستوران، از جمله نام، آدرس، نوع غذا، منو و ساعت کاری را ذخیره می‌کند. چون این سرویس مالک

<!-- source-pdf-page: 262 -->

دیتاست، در نگاه اول منطقی به نظر می‌رسد همین Query را هم پیاده کند. اما مالکیت دیتا تنها عامل تصمیم‌گیری نیست.

باید نیاز به separation of concerns را هم در نظر بگیرید و اجازه ندهید مسئولیت‌های زیاد سرویس را بیش از حد سنگین کند. مثلاً مسئولیت اصلی تیم توسعه‌دهنده‌ی Restaurant Service این است که مدیران رستوران بتوانند رستوران‌هایشان را نگهداری کنند. این کار با پیاده‌سازی یک Query حیاتی و پرترافیک کاملاً متفاوت است. اگر همین تیم مسئول `findAvailableRestaurants()` هم باشد، همیشه از deploy تغییری می‌ترسد که جلوی ثبت سفارش مشتریان را بگیرد.

منطقی است Restaurant Service صرفاً دیتای رستوران را در اختیار سرویس دیگری قرار دهد که `findAvailableRestaurants()` را پیاده می‌کند و احتمالاً تحت مالکیت تیم Order Service است. درست مثل `findOrderHistory()` و نیاز به نگهداری geospatial index، برای پیاده‌سازی Query باید replicaای eventually consistent از بخشی از دیتا نگه داریم. حالا ببینیم CQRS چطور این کار را انجام می‌دهد.

### ۷.۲.۲ مروری بر CQRS

مثال‌های بخش ۷.۲.۱ سه مشکل رایج پیاده‌سازی Query در معماری میکروسرویس را نشان دادند:

- بازیابی دیتای پراکنده در چند سرویس با API composition به joinهای پرهزینه و ناکارآمد داخل memory منجر می‌شود.
- سرویس مالک دیتا، آن را در قالب یا دیتابیسی نگه می‌دارد که از Query لازم به‌شکل کارآمد پشتیبانی نمی‌کند.
- نیاز به separation of concerns یعنی سرویس مالک دیتا لزوماً همان سرویسی نیست که باید operation مربوط به Query را پیاده کند.

راه‌حل هر سه مشکل استفاده از الگوی CQRS است.

#### CQRS، commandها را از Queryها جدا می‌کند

Command Query Responsibility Segregation همان‌طور که از نامش پیداست، درباره‌ی جداسازی مسئولیت‌هاست. شکل ۷.۸ نشان می‌دهد این الگو persistent data model و ماژول‌های استفاده‌کننده از آن را به دو بخش command side و query side تقسیم می‌کند. ماژول‌ها و data model سمت command، operationهای create، update و delete را پیاده می‌کنند که به‌اختصار CUD نامیده می‌شوند؛ مثل `POST`، `PUT` و `DELETE` در HTTP. ماژول‌ها و data model سمت Query نیز Queryهایی مثل `GET` در HTTP را پیاده می‌کنند. query side با subscribe شدن در eventهای منتشرشده‌ی command side، data model خودش را با data model آن sync نگه می‌دارد.

نسخه‌های CQRS و non-CQRS سرویس هر دو APIای با operationهای مختلف CRUD دارند. در سرویس non-CQRS، معمولاً domain model نگاشت‌شده به دیتابیس این operationها را پیاده می‌کند. برای performance شاید چند Query از domain model عبور نکنند و مستقیم به دیتابیس دسترسی داشته باشند. یک persistent data model هم از commandها و هم Queryها پشتیبانی می‌کند.

<!-- source-pdf-page: 263 -->

![شکل ۷.۸](images/chapter-7/figure-7-8.png)

**شکل ۷.۸ — سمت چپ نسخه‌ی non-CQRS سرویس و سمت راست نسخه‌ی CQRS آن قرار دارد:** CQRS سرویس را به ماژول‌های command side و query side بازسازی می‌کند که دیتابیس‌های جداگانه دارند.

در سرویس مبتنی بر CQRS، domain model سمت command به operationهای CRUD رسیدگی می‌کند و به دیتابیس خودش نگاشت می‌شود. شاید Queryهای ساده مثل Query بدون join بر پایه‌ی primary key را هم انجام دهد. command side هر وقت دیتایش تغییر کند domain event منتشر می‌کند. این eventها ممکن است با frameworkای مثل Eventuate Tram یا با event sourcing منتشر شوند.

یک query model جداگانه به Queryهای غیرساده رسیدگی می‌کند. این مدل از command side خیلی ساده‌تر است، چون مسئول پیاده‌سازی قوانین کسب‌وکار نیست. query side از هر نوع دیتابیسی استفاده می‌کند که با Queryهایش سازگار باشد. event handlerهای query side در domain eventها subscribe می‌شوند و یک یا چند دیتابیس را به‌روز می‌کنند. حتی ممکن است برای هر نوع Query یک query model جدا وجود داشته باشد.

#### CQRS و سرویس‌های فقط‌Query

CQRS را نه‌فقط داخل یک سرویس، بلکه برای تعریف query serviceها هم می‌توانید به کار ببرید. API یک query service فقط از operationهای Query تشکیل شده و command ندارد. این سرویس با Query گرفتن از دیتابیسی که از طریق subscribe شدن در eventهای یک یا چند سرویس دیگر به‌روز نگه می‌دارد، operationهایش را پیاده می‌کند. query-side service راه خوبی برای پیاده‌سازی viewای است که از

<!-- source-pdf-page: 264 -->

eventهای منتشرشده‌ی چند سرویس ساخته می‌شود. چنین viewای به سرویس خاصی تعلق ندارد؛ پس منطقی است آن را به‌شکل سرویس مستقل پیاده کنیم. نمونه‌ی خوبش Order History Service است؛ query serviceای که `findOrderHistory()` را پیاده می‌کند. شکل ۷.۹ نشان می‌دهد این سرویس در eventهای منتشرشده‌ی چند سرویس از جمله Order Service و Delivery Service subscribe می‌شود.

![شکل ۷.۹](images/chapter-7/figure-7-9.png)

**شکل ۷.۹ — طراحی Order History Service که یک query-side service است:** این سرویس با Query گرفتن از دیتابیسی که از طریق subscribe شدن در eventهای چند سرویس دیگر نگه می‌دارد، `findOrderHistory()` را پیاده می‌کند.

Order History Service چند event handler دارد که در eventهای چند سرویس subscribe می‌شوند و Order History View Database را به‌روز می‌کنند. در بخش ۷.۴ پیاده‌سازی این سرویس را با جزئیات بیشتری توضیح می‌دهم.

query service راه خوبی برای پیاده‌سازی viewای است که دیتای متعلق به یک سرویس را replicate می‌کند اما به‌دلیل separation of concerns بخشی از آن سرویس نیست. مثلاً توسعه‌دهندگان FTGO می‌توانند Available Restaurants Service را تعریف کنند که `findAvailableRestaurants()` را پیاده می‌کند. این سرویس در eventهای Restaurant Service subscribe می‌شود و دیتابیسی را به‌روز می‌کند که برای geospatial queryهای کارآمد طراحی شده است.

CQRS از خیلی جهات تعمیم eventمحور رویکرد رایجی است که RDBMS را system of record می‌گیرد و برای Queryهای متنی از موتور جست‌وجوی متنی مثل Elasticsearch استفاده می‌کند. تفاوت این است که CQRS از دامنه‌ی گسترده‌تری از انواع دیتابیس استفاده می‌کند؛

<!-- source-pdf-page: 265 -->

نه فقط موتور جست‌وجوی متن. viewهای query side در CQRS نیز با subscribe شدن در eventها تقریباً real-time به‌روز می‌شوند.

حالا مزایا و معایب CQRS را بررسی کنیم.

### ۷.۲.۳ مزایای CQRS

CQRS هم مزایا و هم معایبی دارد. مزایایش این‌ها هستند:

- پیاده‌سازی کارآمد Queryها در معماری میکروسرویس را ممکن می‌کند.
- پیاده‌سازی کارآمد Queryهای متنوع را ممکن می‌کند.
- Query گرفتن در اپلیکیشن مبتنی بر event sourcing را ممکن می‌کند.
- separation of concerns را بهبود می‌دهد.

#### پیاده‌سازی کارآمد Queryها در معماری میکروسرویس

یکی از مزایای الگوی CQRS این است که Queryهای بازیابی‌کننده‌ی دیتای چند سرویس را به‌شکل کارآمد پیاده می‌کند. همان‌طور که گفتیم، پیاده‌سازی بعضی Queryها با API composition به joinهای پرهزینه و ناکارآمد datasetهای بزرگ داخل memory منجر می‌شود. برای این Queryها استفاده از viewای در CQRS که Query گرفتن از آن آسان است و دیتای دو یا چند سرویس را از قبل join کرده، کارآمدتر خواهد بود.

#### پیاده‌سازی کارآمد Queryهای متنوع

مزیت دیگر CQRS این است که اپلیکیشن یا سرویس می‌تواند مجموعه‌ی متنوعی از Queryها را به‌شکل کارآمد پیاده کند. پشتیبانی از همه‌ی Queryها با یک persistent data model معمولاً دشوار و گاهی ناممکن است. قابلیت Query بعضی دیتابیس‌های NoSQL بسیار محدود است. حتی اگر دیتابیس extension لازم برای نوع خاصی از Query را داشته باشد، استفاده از دیتابیس تخصصی اغلب کارآمدتر است. الگوی CQRS با تعریف یک یا چند view که هرکدام Queryهای مشخصی را به‌شکل کارآمد پیاده می‌کنند، محدودیت یک datastore را کنار می‌زند.

#### Query گرفتن در اپلیکیشن مبتنی بر event sourcing

CQRS محدودیت مهم event sourcing را هم برطرف می‌کند. event store فقط از Queryهای مبتنی بر primary key پشتیبانی می‌کند. الگوی CQRS با تعریف یک یا چند view از aggregateها این محدودیت را رفع می‌کند. این viewها با subscribe شدن در stream eventهای منتشرشده‌ی aggregateهای مبتنی بر event sourcing، به‌روز نگه داشته می‌شوند. در نتیجه اپلیکیشن مبتنی بر event sourcing همیشه از CQRS استفاده می‌کند.

#### بهبود separation of concerns

مزیت دیگر CQRS جداسازی مسئولیت‌هاست. domain model و persistent data model متناظر آن مجبور نیستند هم commandها و هم Queryها را مدیریت کنند. الگوی CQRS برای command side و query side سرویس، ماژول‌های کد و schemaهای دیتابیس جداگانه تعریف می‌کند. با این جداسازی، احتمالاً هر دو سمت ساده‌تر و نگهداشت‌پذیرتر می‌شوند.

علاوه بر این، CQRS اجازه می‌دهد سرویس پیاده‌کننده‌ی Query با سرویس مالک دیتا متفاوت باشد. پیش‌تر گفتم با اینکه Restaurant Service مالک دیتایی است که `findAvailableRestaurants()` روی آن Query می‌گیرد، منطقی است سرویس دیگری چنین Query حیاتی و

<!-- source-pdf-page: 266 -->

پرترافیکی را پیاده کند. یک query service در CQRS با subscribe شدن در eventهای منتشرشده‌ی سرویس یا سرویس‌های مالک دیتا، view را نگه می‌دارد.

### ۷.۲.۴ معایب CQRS

CQRS با وجود مزایایش، معایب مهمی هم دارد:

- معماری پیچیده‌تر
- کنارآمدن با replication lag

بیایید از پیچیدگی بیشتر شروع کنیم.

#### معماری پیچیده‌تر

یکی از معایب CQRS این است که پیچیدگی را بیشتر می‌کند. توسعه‌دهندگان باید سرویس‌های query side را بنویسند که viewها را به‌روز می‌کنند و از آن‌ها Query می‌گیرند. مدیریت و اجرای datastoreهای اضافه هم پیچیدگی عملیاتی بیشتری ایجاد می‌کند. علاوه بر این، اپلیکیشن شاید از انواع مختلف دیتابیس استفاده کند که کار توسعه‌دهنده و تیم عملیات را باز هم پیچیده‌تر می‌کند.

#### کنارآمدن با replication lag

عیب دیگر CQRS، کنارآمدن با «فاصله» میان viewهای command side و query side است. همان‌طور که انتظار دارید، میان انتشار event توسط command side و پردازش آن در query side و به‌روزرسانی view تأخیر وجود دارد. clientی که aggregate را به‌روز می‌کند و بلافاصله از view Query می‌گیرد، شاید نسخه‌ی قبلی aggregate را ببیند. اغلب باید client را طوری نوشت که این ناسازگاری احتمالی را به کاربر نشان ندهد.

یک راه‌حل این است که APIهای command side و query side اطلاعات version را به client بدهند تا قدیمی‌بودن query side را تشخیص دهد. client می‌تواند view سمت Query را poll کند تا به‌روز شود. کمی بعد می‌گویم API سرویس چطور این امکان را فراهم می‌کند.

یک اپلیکیشن UI مثل اپلیکیشن native موبایل یا single-page application در JavaScript می‌تواند پس از موفقیت command، بدون اجرای Query مدل محلی‌اش را به‌روز کند؛ مثلاً از دیتای بازگشتی command استفاده کند. امیدواریم تا وقتی action کاربر Queryای را آغاز می‌کند، view به‌روز شده باشد. عیب این رویکرد این است که شاید کد UI برای به‌روزرسانی مدل مجبور به تکرار کد سرور شود.

همان‌طور که می‌بینید CQRS هم مزایا و هم معایبی دارد. هرجا ممکن است باید از API composition استفاده کنید و فقط وقتی ناچارید سراغ CQRS بروید.

حالا که مزایا و معایب CQRS را دیدید، بیایید طراحی viewهای آن را بررسی کنیم.

## ۷.۳ طراحی viewهای CQRS

ماژول view در CQRS، APIای با یک یا چند operation مربوط به Query دارد. این operationها را با Query گرفتن از دیتابیسی پیاده می‌کند که از طریق subscribe شدن در eventهای یک یا چند سرویس نگه می‌دارد. شکل ۷.۱۰ نشان می‌دهد یک view module از یک view database و سه submodule تشکیل شده است.

<!-- source-pdf-page: 267 -->

![شکل ۷.۱۰](images/chapter-7/figure-7-10.png)

**شکل ۷.۱۰ — طراحی یک ماژول view در CQRS:** event handlerها view database را به‌روز می‌کنند و ماژول Query API از آن Query می‌گیرد.

ماژول data access منطق دسترسی به دیتابیس را پیاده می‌کند. ماژول‌های event handler و Query API برای update و Query دیتابیس از data access استفاده می‌کنند. ماژول event handler در eventها subscribe می‌شود و دیتابیس را به‌روز می‌کند. ماژول Query API نیز API مربوط به Query را پیاده می‌کند.

هنگام توسعه‌ی view module باید چند تصمیم طراحی مهم بگیرید:

- یک دیتابیس انتخاب و schema را طراحی کنید.
- در طراحی ماژول data access به مسائل مختلفی از جمله idempotent بودن updateها و رسیدگی به updateهای concurrent بپردازید.
- هنگام پیاده‌سازی view جدید در اپلیکیشن موجود یا تغییر schemaی اپلیکیشن، سازوکاری برای ساخت یا بازسازی کارآمد view پیاده کنید.
- تصمیم بگیرید client یک view چطور با replication lag گفته‌شده کنار بیاید.

بیایید این مسائل را یکی‌یکی بررسی کنیم.

### ۷.۳.۱ انتخاب datastore برای view

انتخاب دیتابیس و طراحی schema یک تصمیم کلیدی است. هدف اصلی دیتابیس و data model، پیاده‌سازی کارآمد operationهای Query در view module است. هنگام انتخاب دیتابیس، ویژگی‌های این Queryها مهم‌ترین ملاحظه‌اند. البته دیتابیس باید operationهای update اجراشده به‌وسیله‌ی event handlerها را هم به‌شکل کارآمد پیاده کند.

#### دیتابیس SQL در برابر NoSQL

تا همین چند وقت پیش، یک نوع دیتابیس بر همه فرمانروایی می‌کرد: RDBMS مبتنی بر SQL. اما با محبوب‌شدن وب، شرکت‌های مختلف فهمیدند RDBMS نمی‌تواند نیازهای web-scale آن‌ها را برآورده کند. همین موضوع به پیدایش

<!-- source-pdf-page: 268 -->

دیتابیس‌هایی منجر شد که NoSQL نام گرفتند. دیتابیس NoSQL معمولاً شکل محدودی از تراکنش و قابلیت Query کم‌عمومیتری دارد. برای بعضی use caseها این دیتابیس‌ها نسبت به SQL مزایایی دارند، از جمله data model منعطف‌تر و performance و scalability بهتر.

دیتابیس NoSQL اغلب انتخاب خوبی برای view در CQRS است، چون view می‌تواند از قوت‌هایش استفاده و ضعف‌هایش را نادیده بگیرد. view در CQRS از data model غنی‌تر و performance دیتابیس NoSQL بهره می‌برد. محدودیت‌های NoSQL هم روی آن اثری ندارند، چون فقط از تراکنش‌های ساده استفاده می‌کند و مجموعه‌ای ثابت از Queryها را اجرا می‌کند.

بااین‌حال گاهی پیاده‌سازی view با دیتابیس SQL منطقی است. RDBMS مدرن روی سخت‌افزار مدرن performance بسیار خوبی دارد. توسعه‌دهندگان، database administratorها و تیم IT operations هم عموماً با SQL بیشتر از NoSQL آشنا هستند. همان‌طور که گفتیم، دیتابیس‌های SQL اغلب برای قابلیت‌های غیررابطه‌ای مثل datatype و Queryهای geospatial، extension دارند. ممکن است view برای پشتیبانی از reporting engine هم به دیتابیس SQL نیاز داشته باشد.

جدول ۷.۱ نشان می‌دهد گزینه‌های زیادی وجود دارد. انتخاب حتی از این هم پیچیده‌تر می‌شود، چون تفاوت میان انواع دیتابیس کم‌کم محو شده است. مثلاً MySQL با اینکه RDBMS است، پشتیبانی بسیار خوبی از JSON دارد؛ قابلیتی که یکی از نقاط قوت MongoDB به‌عنوان دیتابیس document-oriented مبتنی بر JSON است.

**جدول ۷.۱ — datastoreهای view در query side**

| اگر به این نیاز دارید | از این استفاده کنید | مثال |
|---|---|---|
| lookup مبتنی بر primary key برای objectهای JSON | document store مثل MongoDB یا DynamoDB، یا key-value store مثل Redis | پیاده‌سازی تاریخچه‌ی سفارش با نگهداری document جداگانه‌ی MongoDB برای هر مشتری |
| lookup مبتنی بر Query برای objectهای JSON | document store مثل MongoDB یا DynamoDB | پیاده‌سازی customer view با MongoDB یا DynamoDB |
| Queryهای متنی | موتور جست‌وجوی متن مثل Elasticsearch | پیاده‌سازی جست‌وجوی متنی سفارش‌ها با نگهداری یک document در Elasticsearch برای هر سفارش |
| Queryهای graph | graph database مثل Neo4j | پیاده‌سازی تشخیص تقلب با نگهداری graphای از مشتریان، سفارش‌ها و دیتای دیگر |
| گزارش‌گیری سنتی SQL یا BI | یک RDBMS | گزارش‌های استاندارد کسب‌وکار و analytics |

حالا که انواع دیتابیس قابل‌استفاده برای view در CQRS را بررسی کردیم، ببینیم چطور view را به‌شکل کارآمد به‌روز کنیم.

#### پشتیبانی از operationهای update

data model مربوط به view، علاوه بر پیاده‌سازی کارآمد Queryها، باید operationهای update اجراشده توسط event handlerها را هم به‌شکل کارآمد پیاده کند. معمولاً یک event

<!-- source-pdf-page: 269 -->

handler با استفاده از primary key، recordای را در view database به‌روز یا حذف می‌کند. مثلاً کمی بعد طراحی viewای را برای `findOrderHistory()` توضیح می‌دهم. این view هر `Order` را به‌شکل database recordای ذخیره می‌کند که `orderId` آن primary key است. وقتی view از Order Service یک event می‌گیرد، می‌تواند record متناظر را مستقیم به‌روز کند.

اما گاهی لازم است record با چیزی معادل foreign key به‌روز یا حذف شود. مثلاً event handlerهای eventهای `Delivery*` را در نظر بگیرید. اگر میان `Delivery` و `Order` رابطه‌ی یک‌به‌یک باشد، ممکن است `Delivery.id` با `Order.id` یکسان باشد. در این حالت handlerهای `Delivery*` به‌سادگی database record سفارش را به‌روز می‌کنند.

اما فرض کنید `Delivery` primary key خودش را دارد یا میان `Order` و `Delivery` رابطه‌ی یک‌به‌چند برقرار است. بعضی eventهای `Delivery*` مثل `DeliveryCreated`، `orderId` را در خود دارند، ولی eventهای دیگری مثل `DeliveryPickedUp` شاید آن را نداشته باشند. در این سناریو handler مربوط به `DeliveryPickedUp` باید با استفاده از `deliveryId` به‌عنوان چیزی معادل foreign key، record سفارش را به‌روز کند.

بعضی دیتابیس‌ها از operationهای update مبتنی بر foreign key به‌شکل کارآمد پشتیبانی می‌کنند. مثلاً در RDBMS یا MongoDB روی columnهای لازم index می‌سازید. اما در بعضی دیتابیس‌های NoSQL، update بر پایه‌ی چیزی غیر از primary key سرراست نیست. اپلیکیشن باید نوعی mapping مخصوص دیتابیس از foreign key به primary key نگه دارد تا record مناسب برای update را پیدا کند. مثلاً اپلیکیشنی که از DynamoDB استفاده می‌کند ــ و DynamoDB فقط update و delete مبتنی بر primary key دارد ــ باید اول از secondary index در DynamoDB که کمی بعد توضیح می‌دهیم Query بگیرد تا primary key آیتم‌های لازم برای update یا delete را پیدا کند.

### ۷.۳.۲ طراحی ماژول data access

event handlerها و ماژول Query API مستقیم به datastore دسترسی ندارند. در عوض از ماژول data access استفاده می‌کنند که از یک data access object یا DAO و classهای کمکی آن تشکیل شده است. DAO چند مسئولیت دارد. operationهای update فراخوانی‌شده توسط event handlerها و operationهای Query فراخوانی‌شده توسط query module را پیاده می‌کند. میان نوع دیتای استفاده‌شده در کد سطح بالاتر و API دیتابیس mapping انجام می‌دهد. همچنین باید updateهای concurrent را مدیریت کند و idempotent بودن updateها را تضمین کند.

بیایید از رسیدگی به updateهای concurrent شروع کنیم.

#### مدیریت concurrency

گاهی DAO باید احتمال چند update هم‌زمان روی یک database record را مدیریت کند. اگر view فقط در eventهای منتشرشده‌ی یک نوع aggregate subscribe شود، مشکل concurrency پیش نمی‌آید؛ چون eventهای یک instance مشخص از aggregate به‌ترتیب پردازش می‌شوند. در نتیجه record متناظر با آن instance هم‌زمان به‌روز نمی‌شود. اما اگر view در eventهای چند نوع aggregate subscribe شود، ممکن است چند event handler یک record را هم‌زمان به‌روز کنند.

<!-- source-pdf-page: 270 -->

مثلاً شاید handler مربوط به eventای از نوع `Order*` هم‌زمان با handler مربوط به eventای از نوع `Delivery*` برای همان سفارش فراخوانی شود. هر دو handler هم‌زمان DAO را برای update کردن database record آن `Order` صدا می‌زنند. DAO باید طوری نوشته شود که این وضعیت را درست مدیریت کند و نگذارد یک update روی update دیگر نوشته شود. اگر DAO ابتدا record را بخواند و بعد نسخه‌ی به‌روزشده را بنویسد، باید از pessimistic locking یا optimistic locking استفاده کند. در بخش بعد نمونه‌ای از DAO را می‌بینید که بدون خواندن اولیه‌ی database record، updateهای concurrent را مدیریت می‌کند.

#### event handlerهای idempotent

همان‌طور که در فصل ۳ گفتیم، ممکن است event handler با یک event بیش از یک بار فراخوانی شود. اگر handler سمت Query idempotent باشد، معمولاً مشکلی پیش نمی‌آید. event handler وقتی idempotent است که رسیدگی به eventهای تکراری نتیجه‌ی درستی تولید کند. در بدترین حالت view datastore برای مدت کوتاهی قدیمی می‌شود. مثلاً handler نگهدارنده‌ی Order History شاید با دنباله‌ی ــ البته بعید ــ شکل ۷.۱۱ فراخوانی شود: `DeliveryPickedUp`، `DeliveryDelivered`، `DeliveryPickedUp` و `DeliveryDelivered`. پس از تحویل اولین `DeliveryPickedUp` و `DeliveryDelivered`، message broker شاید به‌دلیل خطای شبکه تحویل را از نقطه‌ای قدیمی‌تر شروع و آن دو event را دوباره ارسال کند.

![شکل ۷.۱۱](images/chapter-7/figure-7-11.png)

**شکل ۷.۱۱ — eventهای `DeliveryPickedUp` و `DeliveryDelivered` دو بار تحویل می‌شوند و وضعیت سفارش در view موقتاً قدیمی می‌شود.**

بعد از پردازش دومین `DeliveryPickedUp`، وضعیت قدیمی `Order` تا زمان پردازش `DeliveryDelivered` در Order History view باقی می‌ماند. اگر این رفتار مطلوب نیست، event handler باید مثل یک handler غیرidempotent، eventهای تکراری را تشخیص دهد و کنار بگذارد.

event handler وقتی idempotent نیست که eventهای تکراری نتیجه‌ی نادرستی ایجاد کنند. مثلاً handlerای که موجودی حساب بانکی را افزایش می‌دهد idempotent نیست. همان‌طور که در فصل ۳ گفتیم، handler غیرidempotent باید با ثبت ID eventهای پردازش‌شده در view datastore، event تکراری را تشخیص دهد و کنار بگذارد.

<!-- source-pdf-page: 271 -->

برای reliability، event handler باید ID event را ثبت و datastore را به‌شکل atomic به‌روز کند. روش کار به نوع دیتابیس بستگی دارد. اگر view datastore دیتابیس SQL باشد، handler می‌تواند eventهای پردازش‌شده را در همان تراکنشی که view را به‌روز می‌کند داخل جدول `PROCESSED_EVENTS` بنویسد. اما اگر view datastore دیتابیس NoSQL با transaction model محدود باشد، handler باید event را داخل همان «record» datastore که به‌روزرسانی می‌شود ذخیره کند؛ مثلاً در MongoDB document یا آیتم table در DynamoDB.

نکته‌ی مهم این است که handler لازم نیست ID تک‌تک eventها را ثبت کند. اگر مثل Eventuate، ID eventها به‌شکل یکنواخت افزایشی باشد، هر record فقط باید `max(eventId)` دریافتی از یک instance مشخص aggregate را ذخیره کند. اگر record متناظر با یک instance واحد aggregate باشد، همین `max(eventId)` کافی است. فقط recordهایی که join eventهای چند aggregate را نمایش می‌دهند باید mappingای از `[aggregate type, aggregate id]` به `max(eventId)` داشته باشند.

مثلاً کمی بعد می‌بینید پیاده‌سازی DynamoDB برای Order History view، آیتم‌هایی با attributeهای زیر برای ردیابی event دارد:

```json
{
  "Order3949384394-039434903": "0000015e0c6fc18f-0242ac1100e50002",
  "Delivery3949384394-039434903": "0000015e0c6fc264-0242ac1100e50002"
}
```

این view حاصل join eventهای منتشرشده‌ی سرویس‌های مختلف است. نام هر attribute ردیابی event برابر `«aggregateType»«aggregateId»` و مقدار آن `eventId` است. جلوتر جزئیات طرز کارش را توضیح می‌دهم.

#### امکان استفاده‌ی client از viewای که eventually consistent است

همان‌طور که قبلاً گفتم، یکی از مسائل CQRS این است که client پس از update کردن command side و اجرای فوری Query شاید update خودش را نبیند. view به‌دلیل latency اجتناب‌ناپذیر messaging infrastructure، eventually consistent است.

APIهای ماژول command و Query می‌توانند با رویکرد زیر به client کمک کنند ناسازگاری را تشخیص دهد. operation سمت command، tokenای شامل ID event منتشرشده را به client می‌دهد. client این token را به operation مربوط به Query می‌فرستد و اگر view هنوز با آن event به‌روز نشده باشد، operation خطا برمی‌گرداند. view module می‌تواند این سازوکار را با همان روش تشخیص event تکراری پیاده کند.

### ۷.۳.۳ افزودن و به‌روزرسانی viewهای CQRS

در طول عمر اپلیکیشن، viewهای CQRS اضافه و به‌روز می‌شوند. گاهی برای پشتیبانی از Query جدید باید view تازه‌ای اضافه کنید. گاهی هم به‌دلیل تغییر schema یا رفع bug در کد به‌روزرسانی view باید آن را دوباره بسازید.

از نظر مفهومی افزودن و به‌روزرسانی view ساده است. برای ساخت view جدید، ماژول query side را توسعه می‌دهید، datastore را راه می‌اندازید و سرویس را deploy می‌کنید. event handlerهای ماژول query

<!-- source-pdf-page: 272 -->

side همه‌ی eventها را پردازش می‌کنند و view سرانجام به‌روز می‌شود. update کردن view موجود هم از نظر مفهومی ساده است: event handlerها را تغییر می‌دهید و view را از صفر بازسازی می‌کنید. اما این رویکرد احتمالاً در عمل جواب نمی‌دهد. بیایید مشکلاتش را ببینیم.

#### ساخت viewهای CQRS با eventهای archiveشده

یک مشکل این است که message broker نمی‌تواند پیام‌ها را تا ابد نگه دارد. brokerهای سنتی مثل RabbitMQ پس از پردازش پیام توسط consumer آن را حذف می‌کنند. حتی brokerهای مدرن‌تری مثل Apache Kafka که پیام‌ها را تا retention period قابل‌تنظیمی نگه می‌دارند، برای ذخیره‌ی همیشگی eventها طراحی نشده‌اند. پس view را نمی‌توان فقط با خواندن تمام eventهای لازم از message broker ساخت. اپلیکیشن باید eventهای قدیمی‌تر archiveشده، مثلاً در AWS S3، را هم بخواند. این کار را می‌توانید با تکنولوژی scalable مربوط به big data مثل Apache Spark انجام دهید.

#### ساخت incremental viewهای CQRS

مشکل دیگر ساخت view این است که زمان و منابع لازم برای پردازش همه‌ی eventها به‌مرور بیشتر می‌شود. سرانجام ساخت view بیش از حد کند و گران خواهد شد. راه‌حل، الگوریتم incremental دومرحله‌ای است. گام اول به‌صورت دوره‌ای snapshot هر instance از aggregate را بر پایه‌ی snapshot قبلی و eventهای رخ‌داده پس از آن محاسبه می‌کند. گام دوم با snapshotها و همه‌ی eventهای بعد از آن‌ها view را می‌سازد.

## ۷.۴ پیاده‌سازی یک view در CQRS با AWS DynamoDB

حالا که مسائل مختلف طراحی CQRS را دیدیم، یک نمونه را بررسی کنیم. این بخش نحوه‌ی پیاده‌سازی view مربوط به `findOrderHistory()` با DynamoDB را شرح می‌دهد. AWS DynamoDB یک دیتابیس NoSQL و scalable است که به‌شکل سرویس روی cloud آمازون ارائه می‌شود. data model آن از tableهایی تشکیل شده که آیتم‌هایشان مثل objectهای JSON، مجموعه‌هایی سلسله‌مراتبی از جفت‌های نام و مقدار هستند. AWS DynamoDB یک دیتابیس کاملاً مدیریت‌شده است و می‌توانید throughput capacity هر table را به‌شکل پویا کم و زیاد کنید.

view مربوط به `findOrderHistory()` eventهای چند سرویس را مصرف می‌کند، پس به‌شکل Order View Service مستقل پیاده می‌شود. API این سرویس دو operation دارد: `findOrderHistory()` و `findOrder()`. با اینکه `findOrder()` را می‌شود با API composition پیاده کرد، این view آن را بدون هزینه‌ی اضافه فراهم می‌کند. شکل ۷.۱۲ طراحی سرویس را نشان می‌دهد. برای ساده‌ترکردن توسعه و تست، Order History Service از مجموعه‌ای ماژول تشکیل شده که هرکدام مسئولیت مشخصی دارند:

- `OrderHistoryEventHandlers`: در eventهای سرویس‌های مختلف subscribe می‌شود و `OrderHistoryDAO` را فراخوانی می‌کند.
- ماژول `OrderHistoryQuery API`: REST endpointهایی را که پیش‌تر گفتیم پیاده می‌کند.

<!-- source-pdf-page: 273 -->

- `OrderHistoryDataAccess`: شامل `OrderHistoryDAO` و classهای کمکی آن است؛ DAO متدهای update و Query روی table مربوط به `ftgo-order-history` در DynamoDB را تعریف می‌کند.
- table مربوط به `ftgo-order-history` در DynamoDB: سفارش‌ها را ذخیره می‌کند.

![شکل ۷.۱۲](images/chapter-7/figure-7-12.png)

**شکل ۷.۱۲ — طراحی Order History Service:** ماژول `OrderHistoryEventHandlers` در واکنش به eventها دیتابیس را به‌روز می‌کند. ماژول `OrderHistoryQuery` با Query گرفتن از دیتابیس، operationهای Query را پیاده می‌کند. هر دو ماژول برای دسترسی به دیتابیس از `OrderHistoryDataAccess` استفاده می‌کنند.

بیایید طراحی event handlerها، DAO و table در DynamoDB را دقیق‌تر بررسی کنیم.

### ۷.۴.۱ ماژول `OrderHistoryEventHandlers`

این ماژول از event handlerهایی تشکیل شده که eventها را مصرف و table در DynamoDB را به‌روز می‌کنند. listing بعدی نشان می‌دهد handlerها متدهای ساده‌ای هستند. هر متد فقط یک خط دارد که متدی از `OrderHistoryDao` را با argumentهای به‌دست‌آمده از event فراخوانی می‌کند.

<!-- source-pdf-page: 274 -->

**Listing ۷.۱ — event handlerهایی که `OrderHistoryDao` را فراخوانی می‌کنند**

```java
public class OrderHistoryEventHandlers {

  private OrderHistoryDao orderHistoryDao;

  public OrderHistoryEventHandlers(OrderHistoryDao orderHistoryDao) {
    this.orderHistoryDao = orderHistoryDao;
  }

  public void handleOrderCreated(DomainEventEnvelope<OrderCreated> dee) {
    orderHistoryDao.addOrder(makeOrder(dee.getAggregateId(), dee.getEvent()),
                              makeSourceEvent(dee));
  }

  private Order makeOrder(String orderId, OrderCreatedEvent event) {
    ...
  }

  public void handleDeliveryPickedUp(DomainEventEnvelope<DeliveryPickedUp>
                                             dee) {
    orderHistoryDao.notePickedUp(dee.getEvent().getOrderId(),
                                 makeSourceEvent(dee));
  }

  ...
}
```

هر event handler یک پارامتر از نوع `DomainEventEnvelope` دارد که event و metadata توصیف‌کننده‌ی آن را نگه می‌دارد. مثلاً متد `handleOrderCreated()` برای رسیدگی به event مربوط به `OrderCreated` فراخوانی می‌شود. این متد با اجرای `orderHistoryDao.addOrder()` یک `Order` در دیتابیس می‌سازد. به همین ترتیب، `handleDeliveryPickedUp()` برای رسیدگی به `DeliveryPickedUp` فراخوانی می‌شود و با اجرای `orderHistoryDao.notePickedUp()` وضعیت `Order` را در دیتابیس به‌روز می‌کند.

هر دو متد، متد کمکی `makeSourceEvent()` را فراخوانی می‌کنند که `SourceEvent`ای شامل نوع و ID aggregate منتشرکننده‌ی event و ID خود event می‌سازد. در بخش بعد می‌بینید `OrderHistoryDao` چطور با `SourceEvent` از idempotent بودن operationهای update مطمئن می‌شود.

حالا ابتدا طراحی table در DynamoDB و بعد `OrderHistoryDao` را بررسی کنیم.

### ۷.۴.۲ طراحی data model و Query با DynamoDB

DynamoDB مثل خیلی از دیتابیس‌های NoSQL، operationهای دسترسی به دیتایی دارد که بسیار ضعیف‌تر از قابلیت‌های RDBMS هستند. بنابراین باید نحوه‌ی ذخیره‌ی دیتا را با دقت طراحی کنید. به‌خصوص اینکه Queryها اغلب طراحی schema را تعیین می‌کنند. باید به چند مسئله بپردازیم:

- طراحی table مربوط به `ftgo-order-history`
- تعریف index برای Query مربوط به `findOrderHistory`

<!-- source-pdf-page: 275 -->

- پیاده‌سازی Query مربوط به `findOrderHistory`
- pagination نتیجه‌های Query
- update کردن سفارش‌ها
- تشخیص eventهای تکراری

هرکدام را به‌ترتیب بررسی می‌کنیم.

#### طراحی table مربوط به `ftgo-order-history`

storage model در DynamoDB از tableها، که آیتم‌ها را نگه می‌دارند، و indexها تشکیل شده است؛ indexها راه‌های جایگزینی برای دسترسی به آیتم‌های table فراهم می‌کنند که کمی بعد توضیح می‌دهیم. هر آیتم مجموعه‌ای از attributeهای نام‌دار است. مقدار attribute می‌تواند scalar مثل string، مجموعه‌ای چندمقداری از stringها، یا مجموعه‌ای از attributeهای نام‌دار باشد. با اینکه item معادل row در RDBMS است، بسیار منعطف‌تر است و می‌تواند یک aggregate کامل را ذخیره کند.

این انعطاف به ماژول `OrderHistoryDataAccess` اجازه می‌دهد هر `Order` را به‌شکل یک آیتم در tableای از DynamoDB به نام `ftgo-order-history` ذخیره کند. شکل ۷.۱۳ نشان می‌دهد هر field در class مربوط به `Order` به attributeای از item نگاشت می‌شود. fieldهای ساده مثل `orderCreationTime` و `status` به attributeهای تک‌مقداری نگاشت می‌شوند. field مربوط به `lineItems` به attributeای نگاشت می‌شود که فهرستی از mapهاست؛ یک map برای هر line item. می‌توان آن را آرایه‌ای JSON از objectها در نظر گرفت.

![شکل ۷.۱۳](images/chapter-7/figure-7-13.png)

**شکل ۷.۱۳ — ساختار اولیه‌ی table مربوط به Order History در DynamoDB**

بخش مهم تعریف table، primary key آن است. اپلیکیشن DynamoDB آیتم‌های table را با primary key insert، update و retrieve می‌کند. به نظر می‌رسد منطقی باشد `orderId` را primary key بگیریم. در این صورت Order History Service می‌تواند سفارش را با `orderId` درج، به‌روز و بازیابی کند. اما پیش از نهایی‌کردن این تصمیم، اول ببینیم primary key یک table چه اثری بر operationهای قابل‌پشتیبانی دسترسی به دیتا دارد.

#### تعریف index برای Query مربوط به `findOrderHistory`

تعریف فعلی table از read و write سفارش بر پایه‌ی primary key پشتیبانی می‌کند، اما از Queryای مثل `findOrderHistory()` پشتیبانی نمی‌کند که چند سفارش منطبق را از جدید به قدیم برمی‌گرداند. دلیلش این است که همان‌طور که جلوتر می‌بینید، این Query از operation مربوط به `query()` در DynamoDB استفاده می‌کند که table باید برای آن

<!-- source-pdf-page: 276 -->

primary key ترکیبی با دو attribute از نوع scalar داشته باشد. attribute اول partition key است. دلیل این نام‌گذاری این است که Z-axis scaling در DynamoDB که در فصل ۱ توضیح دادیم، با آن storage partition آیتم را انتخاب می‌کند. attribute دوم sort key است. operation مربوط به `query()` آیتم‌هایی را برمی‌گرداند که partition key مشخص‌شده، sort key در محدوده‌ی تعیین‌شده و انطباق با filter expression اختیاری دارند. ترتیب آیتم‌های بازگشتی را sort key مشخص می‌کند.

operation مربوط به `findOrderHistory()` سفارش‌های مشتری را از جدید به قدیم برمی‌گرداند. بنابراین به primary keyای نیاز دارد که `consumerId` در آن partition key و `orderCreationDate` در آن sort key باشد. اما منطقی نیست `(consumerId, orderCreationDate)` را primary key مربوط به table در `ftgo-order-history` بگیریم، چون unique نیست.

راه‌حل این است که `findOrderHistory()` از چیزی Query بگیرد که DynamoDB آن را secondary index روی table مربوط به `ftgo-order-history` می‌نامد. key غیرunique این index برابر `(consumerId, orderCreationDate)` است. index در DynamoDB مثل index در RDBMS هر وقت table به‌روز شود، خودکار به‌روز می‌شود. اما برخلاف index معمولی در RDBMS، index در DynamoDB می‌تواند attributeهای غیرkey هم داشته باشد. attributeهای غیرkey performance را بهتر می‌کنند، چون همراه نتیجه‌ی Query برمی‌گردند و اپلیکیشن لازم نیست آن‌ها را از table بگیرد. کمی بعد می‌بینید که برای filtering هم می‌توان از آن‌ها استفاده کرد. شکل ۷.۱۴ ساختار table و این index را نشان می‌دهد.

این index بخشی از تعریف table مربوط به `ftgo-order-history` است و `ftgo-order-history-by-consumer-id-and-creation-time` نام دارد. attributeهای index

![شکل ۷.۱۴](images/chapter-7/figure-7-14.png)

**شکل ۷.۱۴ — طراحی table و index مربوط به Order History**

<!-- source-pdf-page: 277 -->

شامل attributeهای primary key، یعنی `consumerId` و `orderCreationTime`، و attributeهای غیرkey از جمله `orderId` و `status` است.

index مربوط به `ftgo-order-history-by-consumer-id-and-creation-time` به `OrderHistoryDaoDynamoDb` اجازه می‌دهد سفارش‌های مشتری را به‌شکل کارآمد و از جدید به قدیم بازیابی کند.

حالا ببینیم فقط سفارش‌های منطبق با معیارهای filter را چطور بازیابی کنیم.

#### پیاده‌سازی Query مربوط به `findOrderHistory`

operation مربوط به `findOrderHistory()` پارامتر `filter` دارد که معیارهای جست‌وجو را مشخص می‌کند. یکی از این معیارها بیشینه‌ی سن سفارش‌های بازگشتی است. پیاده‌سازی آن آسان است، چون key condition expression در operation مربوط به Query در DynamoDB از محدودیت بازه‌ای روی sort key پشتیبانی می‌کند. معیارهای دیگر filter متناظر با attributeهای غیرkey هستند و می‌شود آن‌ها را با filter expression که یک عبارت Boolean است پیاده کرد. operation مربوط به Query در DynamoDB فقط آیتم‌هایی را برمی‌گرداند که filter expression درباره‌ی آن‌ها درست باشد. مثلاً برای پیداکردن `Order`هایی با وضعیت `CANCELLED`، متد `OrderHistoryDaoDynamoDb` از query expression برابر `orderStatus = :orderStatus` استفاده می‌کند که `:orderStatus` یک پارامتر placeholder است.

پیاده‌سازی معیار keyword دشوارتر است. این معیار سفارش‌هایی را انتخاب می‌کند که نام رستوران یا آیتم‌های منویشان با یکی از keywordهای تعیین‌شده منطبق باشد. `OrderHistoryDaoDynamoDb` با tokenize کردن نام رستوران و آیتم‌های منو و ذخیره‌ی مجموعه‌ی keywordها در attribute چندمقداری `keywords`، جست‌وجوی keyword را ممکن می‌کند. سپس با filter expressionای شامل تابع `contains()` سفارش‌های منطبق را پیدا می‌کند؛ مثلاً `contains(keywords, :keyword1) OR contains(keywords, :keyword2)` که در آن `:keyword1` و `:keyword2` placeholderهای keywordهای تعیین‌شده‌اند.

#### pagination نتیجه‌های Query

بعضی مشتریان سفارش‌های زیادی دارند، پس منطقی است `findOrderHistory()` از pagination استفاده کند. operation مربوط به Query در DynamoDB پارامتر `pageSize` دارد که بیشینه‌ی تعداد آیتم‌های بازگشتی را مشخص می‌کند. اگر آیتم‌های بیشتری وجود داشته باشند، نتیجه‌ی Query یک attribute غیرnull به نام `LastEvaluatedKey` دارد. DAO می‌تواند با اجرای Query بعدی و قرار دادن `LastEvaluatedKey` در پارامتر `exclusiveStartKey`، صفحه‌ی بعدی آیتم‌ها را بگیرد.

همان‌طور که می‌بینید DynamoDB از pagination مبتنی بر position پشتیبانی نمی‌کند. بنابراین Order History Service یک pagination token مبهم به client می‌دهد و client با آن صفحه‌ی بعدی نتیجه‌ها را درخواست می‌کند.

حالا که نحوه‌ی Query گرفتن از DynamoDB برای سفارش‌ها را دیدیم، بیایید insert و update آن‌ها را بررسی کنیم.

#### update کردن سفارش‌ها

DynamoDB برای افزودن و update آیتم‌ها دو operation دارد: `PutItem()` و `UpdateItem()`. operation مربوط به `PutItem()` کل آیتم را با primary key می‌سازد یا جایگزین می‌کند. در تئوری `OrderHistoryDaoDynamoDb` می‌تواند برای insert

<!-- source-pdf-page: 278 -->

و update سفارش‌ها از این operation استفاده کند. اما یکی از چالش‌های `PutItem()` این است که باید از مدیریت درست updateهای هم‌زمان یک آیتم مطمئن شوید.

مثلاً سناریویی را در نظر بگیرید که دو event handler هم‌زمان می‌خواهند یک آیتم را update کنند. هر handler، `OrderHistoryDaoDynamoDb` را فراخوانی می‌کند تا آیتم را از DynamoDB load کند، آن را داخل memory تغییر دهد و با `PutItem()` در DynamoDB به‌روز کند. یک handler شاید روی تغییر handler دیگر بنویسد. `OrderHistoryDaoDynamoDb` می‌تواند با optimistic locking در DynamoDB جلوی lost update را بگیرد، اما روش ساده‌تر و کارآمدتر استفاده از `UpdateItem()` است.

operation مربوط به `UpdateItem()` هر attribute آیتم را جداگانه به‌روز می‌کند و اگر لازم باشد خود آیتم را می‌سازد. چون event handlerهای مختلف attributeهای متفاوتی از آیتم `Order` را تغییر می‌دهند، استفاده از `UpdateItem()` منطقی است. این operation کارآمدتر هم هست، چون لازم نیست اول سفارش را از table بگیرد.

همان‌طور که گفتیم، یکی از چالش‌های update دیتابیس در واکنش به eventها، تشخیص و کنارگذاشتن eventهای تکراری است. حالا ببینیم این کار را با DynamoDB چطور انجام دهیم.

#### تشخیص eventهای تکراری

همه‌ی event handlerهای Order History Service، idempotent هستند. هرکدام یک یا چند attribute آیتم `Order` را set می‌کنند. بنابراین Order History Service می‌تواند مسئله‌ی event تکراری را نادیده بگیرد. عیب این کار این است که آیتم `Order` گاهی موقتاً قدیمی می‌شود؛ چون handler با دریافت event تکراری، attributeهای آیتم را به مقدارهای قبلی برمی‌گرداند. آیتم تا وقتی eventهای بعدی دوباره تحویل نشوند مقدارهای درست را نخواهد داشت.

همان‌طور که قبلاً گفتیم، یکی از راه‌های جلوگیری از قدیمی‌شدن دیتا، تشخیص و کنارگذاشتن event تکراری است. `OrderHistoryDaoDynamoDb` می‌تواند eventهایی را که باعث update هر آیتم شده‌اند داخل همان آیتم ثبت کند. بعد با سازوکار conditional update در `UpdateItem()` فقط وقتی آیتم را به‌روز کند که event تکراری نباشد.

conditional update فقط وقتی اجرا می‌شود که condition expression درست باشد. condition expression بررسی می‌کند attribute وجود دارد یا مقدار مشخصی دارد. DAO مربوط به `OrderHistoryDaoDynamoDb` می‌تواند eventهای دریافتی از هر instance از aggregate را با attributeای به نام `«aggregateType»«aggregateId»` ردیابی کند که مقدارش بیشترین ID event دریافتی است. اگر attribute وجود داشته باشد و مقدارش از ID event کوچک‌تر یا با آن برابر باشد، event تکراری است. DAO از condition expression زیر استفاده می‌کند:

```text
attribute_not_exists(«aggregateType»«aggregateId»)
     OR «aggregateType»«aggregateId» < :eventId
```

این condition expression فقط وقتی update را مجاز می‌کند که attribute وجود نداشته باشد یا `eventId` از ID آخرین event پردازش‌شده بزرگ‌تر باشد.

<!-- source-pdf-page: 279 -->

مثلاً فرض کنید event handler یک event از نوع `DeliveryPickup` با ID برابر `123323-343434` از aggregate مربوط به `Delivery` با ID برابر `3949384394-039434903` دریافت کند. نام attribute ردیابی `Delivery3949384394-039434903` است. اگر مقدار این attribute بزرگ‌تر یا مساوی `123323-343434` باشد، handler باید event را تکراری بداند. operation مربوط به `query()` که handler فراخوانی می‌کند، آیتم `Order` را با condition expression زیر به‌روز می‌کند:

```text
attribute_not_exists(Delivery3949384394-039434903)
     OR Delivery3949384394-039434903 < :eventId
```

حالا که data model و طراحی Query در DynamoDB را توضیح دادم، بیایید `OrderHistoryDaoDynamoDb` را بررسی کنیم که متدهای read و write روی table مربوط به `ftgo-order-history` را تعریف می‌کند.

### ۷.۴.۳ class مربوط به `OrderHistoryDaoDynamoDb`

class مربوط به `OrderHistoryDaoDynamoDb` متدهایی برای read و write آیتم‌های table مربوط به `ftgo-order-history` پیاده می‌کند. متدهای update آن را `OrderHistoryEventHandlers` و متدهای Query آن را `OrderHistoryQuery API` فراخوانی می‌کنند. چند متد نمونه را بررسی کنیم و از `addOrder()` شروع کنیم.

#### متد `addOrder()`

متد `addOrder()` که در listing ۷.۲ می‌بینید، سفارش را به table مربوط به `ftgo-order-history` اضافه می‌کند. دو پارامتر `order` و `sourceEvent` دارد. پارامتر `order` همان `Order` به‌دست‌آمده از event مربوط به `OrderCreated` است که باید اضافه شود. پارامتر `sourceEvent` شامل `eventId` و نوع و ID aggregate منتشرکننده‌ی event است و برای پیاده‌سازی conditional update استفاده می‌شود.

**Listing ۷.۲ — متد `addOrder()` یک `Order` را اضافه یا به‌روز می‌کند**

```java
public class OrderHistoryDaoDynamoDb ...

@Override
public boolean addOrder(Order order, Optional<SourceEvent> eventSource) {
  UpdateItemSpec spec = new UpdateItemSpec()
          .withPrimaryKey("orderId", order.getOrderId())
          .withUpdateExpression("SET orderStatus = :orderStatus, " +
                  "creationDate = :cd, consumerId = :consumerId, lineItems =" +
                  " :lineItems, keywords = :keywords, restaurantName = " +
                  ":restaurantName")
          .withValueMap(new Maps()
                  .add(":orderStatus", order.getStatus().toString())
                  .add(":cd", order.getCreationDate().getMillis())
                  .add(":consumerId", order.getConsumerId())
                  .add(":lineItems", mapLineItems(order.getLineItems()))
                  .add(":keywords", mapKeywords(order))
                  .add(":restaurantName", order.getRestaurantName())
                  .map())
          .withReturnValues(ReturnValue.NONE);
  return idempotentUpdate(spec, eventSource);
}
```

در این کد، `withPrimaryKey()` primary key آیتم `Order` را مشخص می‌کند؛ `withUpdateExpression()` عبارت update کننده‌ی attributeها را می‌سازد؛ و `withValueMap()` مقدار placeholderهای همان عبارت را تعیین می‌کند.

<!-- source-pdf-page: 280 -->

متد `addOrder()` یک `UpdateSpec` می‌سازد که بخشی از AWS SDK است و operation مربوط به update را توصیف می‌کند. پس از ساخت `UpdateSpec`، متد کمکی `idempotentUpdate()` را فراخوانی می‌کند؛ این متد بعد از افزودن condition expression محافظ در برابر update تکراری، update را انجام می‌دهد.

#### متد `notePickedUp()`

متد `notePickedUp()` در listing ۷.۳ را event handler مربوط به `DeliveryPickedUp` فراخوانی می‌کند. این متد `deliveryStatus` آیتم `Order` را به `PICKED_UP` تغییر می‌دهد.

**Listing ۷.۳ — متد `notePickedUp()` وضعیت delivery سفارش را به `PICKED_UP` تغییر می‌دهد**

```java
public class OrderHistoryDaoDynamoDb ...

@Override
public void notePickedUp(String orderId, Optional<SourceEvent> eventSource) {
  UpdateItemSpec spec = new UpdateItemSpec()
          .withPrimaryKey("orderId", orderId)
          .withUpdateExpression("SET #deliveryStatus = :deliveryStatus")
          .withNameMap(Collections.singletonMap("#deliveryStatus",
                  DELIVERY_STATUS_FIELD))
          .withValueMap(Collections.singletonMap(":deliveryStatus",
                  DeliveryStatus.PICKED_UP.toString()))
          .withReturnValues(ReturnValue.NONE);
  idempotentUpdate(spec, eventSource);
}
```

این متد شبیه `addOrder()` است. یک `UpdateItemSpec` می‌سازد و `idempotentUpdate()` را فراخوانی می‌کند. حالا متد `idempotentUpdate()` را ببینیم.

#### متد `idempotentUpdate()`

listing بعد متد `idempotentUpdate()` را نشان می‌دهد که پس از افزودن احتمالی یک condition expression به `UpdateItemSpec` برای محافظت در برابر update تکراری، آیتم را به‌روز می‌کند.

**Listing ۷.۴ — متد `idempotentUpdate()` eventهای تکراری را نادیده می‌گیرد**

```java
public class OrderHistoryDaoDynamoDb ...

private boolean idempotentUpdate(UpdateItemSpec spec,
        Optional<SourceEvent> eventSource) {
  try {
    table.updateItem(eventSource.map(es -> es.addDuplicateDetection(spec))
            .orElse(spec));
    return true;
  } catch (ConditionalCheckFailedException e) {
    // Do nothing
    return false;
  }
}
```

<!-- source-pdf-page: 281 -->

اگر `sourceEvent` فراهم شده باشد، `idempotentUpdate()` متد `SourceEvent.addDuplicateDetection()` را فراخوانی می‌کند تا condition expression توضیح‌داده‌شده را به `UpdateItemSpec` اضافه کند. متد `idempotentUpdate()`، exception مربوط به `ConditionalCheckFailedException` را می‌گیرد و نادیده می‌گیرد؛ `updateItem()` وقتی event تکراری باشد این exception را پرتاب می‌کند.

حالا که کد update کردن table را دیدیم، متد Query را بررسی کنیم.

#### متد `findOrderHistory()`

متد `findOrderHistory()` در listing ۷.۵ با Query گرفتن از table مربوط به `ftgo-order-history` از طریق secondary index به نام `ftgo-order-history-by-consumer-id-and-creation-time`، سفارش‌های مشتری را بازیابی می‌کند. دو پارامتر دارد: `consumerId` مشتری را مشخص می‌کند و `filter` معیارهای جست‌وجو را. این متد از پارامترهایش `QuerySpec` می‌سازد که مثل `UpdateSpec` بخشی از AWS SDK است، از index Query می‌گیرد و آیتم‌های بازگشتی را به objectای از نوع `OrderHistory` تبدیل می‌کند.

**Listing ۷.۵ — متد `findOrderHistory()` سفارش‌های منطبق مشتری را بازیابی می‌کند**

```java
public class OrderHistoryDaoDynamoDb ...

@Override
public OrderHistory findOrderHistory(String consumerId, OrderHistoryFilter
        filter) {
  QuerySpec spec = new QuerySpec()
          .withScanIndexForward(false)
          .withHashKey("consumerId", consumerId)
          .withRangeKeyCondition(new RangeKeyCondition("creationDate")
                  .gt(filter.getSince().getMillis()));

  filter.getStartKeyToken().ifPresent(token ->
          spec.withExclusiveStartKey(toStartingPrimaryKey(token)));

  Map<String, Object> valuesMap = new HashMap<>();

  String filterExpression = Expressions.and(
          keywordFilterExpression(valuesMap, filter.getKeywords()),
          statusFilterExpression(valuesMap, filter.getStatus()));

  if (!valuesMap.isEmpty())
    spec.withValueMap(valuesMap);

  if (StringUtils.isNotBlank(filterExpression)) {
    spec.withFilterExpression(filterExpression);
  }

  filter.getPageSize().ifPresent(spec::withMaxResultSize);

  ItemCollection<QueryOutcome> result = index.query(spec);

  return new OrderHistory(
          StreamSupport.stream(result.spliterator(), false)

```

<!-- source-pdf-page: 282 -->

```java
          .map(this::toOrder)
          .collect(toList()),
          Optional.ofNullable(result
                  .getLastLowLevelResult()
                  .getQueryResult().getLastEvaluatedKey())
          .map(this::toStartKeyToken));
}
```

در این listing، `withScanIndexForward(false)` مشخص می‌کند Query سفارش‌ها را از جدید به قدیم برگرداند. شرط range، بیشینه‌ی سن سفارش‌ها را اعمال می‌کند. `filterExpression` و `valuesMap` از `OrderHistoryFilter` ساخته می‌شوند و `withMaxResultSize` در صورت تعیین page size از سوی caller، تعداد نتیجه‌ها را محدود می‌کند. در پایان نیز هر item بازگشتی Query به یک `Order` تبدیل می‌شود.

این متد پس از ساخت `QuerySpec`، Query را اجرا می‌کند و از آیتم‌های بازگشتی یک `OrderHistory` حاوی فهرست `Order`ها می‌سازد.

متد `findOrderHistory()` با serialize کردن مقدار بازگشتی `getLastEvaluatedKey()` به یک token در JSON، pagination را پیاده می‌کند. اگر client در `OrderHistoryFilter` یک start token تعیین کند، `findOrderHistory()` آن را serialize می‌کند و با فراخوانی `withExclusiveStartKey()`، start key را تنظیم می‌کند.

همان‌طور که می‌بینید، هنگام پیاده‌سازی view در CQRS باید به مسائل زیادی رسیدگی کنید؛ از جمله انتخاب دیتابیس، طراحی data modelای که update و Query را به‌شکل کارآمد پیاده کند، مدیریت updateهای concurrent و برخورد با eventهای تکراری. تنها بخش پیچیده‌ی کد DAO است، چون باید concurrency را درست مدیریت و idempotent بودن updateها را تضمین کند.

## خلاصه

- پیاده‌سازی Queryهایی که دیتا را از چند سرویس بازیابی می‌کنند دشوار است، چون دیتای هر سرویس private است.
- برای پیاده‌سازی این نوع Query دو راه وجود دارد: الگوی API composition و الگوی Command Query Responsibility Segregation یا CQRS.
- الگوی API composition که دیتا را از چند سرویس گردآوری می‌کند، ساده‌ترین راه پیاده‌سازی Query است و هرجا ممکن باشد باید از آن استفاده کنید.
- یکی از محدودیت‌های API composition این است که بعضی Queryهای پیچیده به join ناکارآمد datasetهای بزرگ داخل memory نیاز دارند.
- الگوی CQRS که Queryها را با view database پیاده می‌کند قدرتمندتر است، اما پیاده‌سازی پیچیده‌تری دارد.
- ماژول view در CQRS باید updateهای concurrent را مدیریت و eventهای تکراری را تشخیص دهد و کنار بگذارد.
- CQRS با فراهم‌کردن امکان پیاده‌سازی Query روی دیتای متعلق به سرویس دیگر، separation of concerns را بهتر می‌کند.
- clientها باید eventual consistency در viewهای CQRS را مدیریت کنند.
