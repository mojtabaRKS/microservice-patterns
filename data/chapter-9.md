# فصل نه: تست میکروسرویس‌ها، بخش اول

<!-- source-pdf-page: 322 -->

## در این فصل می‌خوانید

- استراتژی‌های مؤثر برای تست میکروسرویس‌ها
- استفاده از mock و stub برای تست یک جزء نرم‌افزاری به‌صورت مستقل
- استفاده از هرم تست برای تعیین تمرکز تلاش‌های تست
- unit test کردن classهای داخل یک سرویس

FTGO هم مثل خیلی از سازمان‌ها رویکردی سنتی به تست داشت. تست عمدتاً کاری بود که بعد از توسعه انجام می‌شد. توسعه‌دهندگان FTGO کدشان را از روی دیوار برای تیم QA پرتاب می‌کردند و آن تیم بررسی می‌کرد نرم‌افزار همان‌طور که انتظار می‌رود کار می‌کند یا نه. تازه بیشتر تست‌ها هم دستی بود. متأسفانه این رویکرد به دو دلیل اساسی مشکل دارد:

- **تست دستی به‌شدت ناکارآمد است:** هرگز نباید از انسان بخواهید کاری را انجام دهد که ماشین بهتر انجامش می‌دهد. انسان در مقایسه با ماشین کند است و نمی‌تواند شبانه‌روز کار کند. اگر به تست دستی متکی باشید، نمی‌توانید نرم‌افزار را سریع و ایمن تحویل دهید. نوشتن تست‌های خودکار ضروری است.
- **تست خیلی دیر در فرایند تحویل انجام می‌شود:** تست‌هایی که بعد از نوشته شدن اپلیکیشن آن را نقد و ارزیابی می‌کنند جای خودشان را دارند، اما تجربه نشان داده کافی نیستند. رویکرد خیلی بهتر این است که توسعه‌دهندگان در جریان توسعه تست‌های خودکار را هم بنویسند. این کار بهره‌وری‌شان را بالا می‌برد؛ مثلاً هنگام ویرایش کد، تست‌هایی دارند که فوراً بازخورد می‌دهند.

<!-- source-pdf-page: 323 -->

از این نظر FTGO سازمان نسبتاً معمولی‌ای است. گزارش *Testing Trends in 2018* از Sauce Labs تصویر نسبتاً تیره‌ای از وضعیت خودکارسازی تست ترسیم می‌کند: فقط ۲۶٪ سازمان‌ها بیشتر تست‌هایشان را خودکار کرده‌اند و سهم سازمان‌هایی که کاملاً خودکارند تنها ۳٪ است.

اتکا به تست دستی از کمبود ابزار و framework ناشی نمی‌شود. مثلاً JUnit، یکی از frameworkهای محبوب تست Java، اولین بار در سال ۱۹۹۸ منتشر شد. نبود تست خودکار بیشتر ریشه‌ی فرهنگی دارد: «تست کار QA است»، «این بهترین استفاده از وقت توسعه‌دهنده نیست» و حرف‌هایی از این دست. البته ساختن یک test suite سریع، مؤثر و قابل‌نگه‌داری هم چالش‌برانگیز است و تست کردن یک اپلیکیشن مونولیتی بزرگ و معمولی به‌شدت دشوار است.

همان‌طور که در فصل ۲ گفتیم، یکی از انگیزه‌های اصلی استفاده از معماری میکروسرویس بهتر کردن testability است. در عین حال، پیچیدگی معماری میکروسرویس شما را ناچار می‌کند تست خودکار بنویسید. بعضی جنبه‌های تست میکروسرویس‌ها هم دشوارند؛ چون باید مطمئن شویم سرویس‌ها درست با هم تعامل می‌کنند و هم‌زمان تعداد تست‌های end-to-end کند، پیچیده و نامطمئنی را که چندین سرویس را اجرا می‌کنند به حداقل برسانیم.

این فصل اولین فصل از دو فصل مربوط به تست است و مفاهیم مقدماتی تست را معرفی می‌کند. فصل ۱۰ سراغ مفاهیم پیشرفته‌تر می‌رود. هر دو فصل طولانی‌اند، اما کنار هم ایده‌ها و تکنیک‌هایی را پوشش می‌دهند که هم برای توسعه‌ی مدرن نرم‌افزار و هم به‌طور خاص برای معماری میکروسرویس ضروری‌اند.

فصل را با استراتژی‌های مؤثر تست اپلیکیشن مبتنی بر میکروسرویس شروع می‌کنم. این استراتژی‌ها کمک می‌کنند با وجود پایین نگه داشتن پیچیدگی و زمان اجرای تست، از درست کار کردن نرم‌افزار مطمئن باشید. بعد توضیح می‌دهم چطور یک نوع خاص از تست، یعنی unit test، را برای سرویس‌ها بنویسید. فصل ۱۰ انواع دیگر تست، یعنی integration، component و end-to-end را بررسی می‌کند.

بیایید اول نگاهی به استراتژی‌های تست میکروسرویس‌ها بیندازیم.

> **چرا مفاهیم مقدماتی تست را مرور می‌کنیم؟**
>
> شاید بپرسید چرا این فصل مفاهیم پایه‌ای مثل هرم تست و انواع تست را توضیح می‌دهد. اگر از قبل با این مفاهیم آشنا هستید، می‌توانید این فصل را سریع‌تر بخوانید و سراغ فصل بعد بروید که روی موضوع‌های خاص تست میکروسرویس تمرکز دارد. اما تجربه‌ی من از مشاوره و آموزش به مشتریان سراسر دنیا نشان می‌دهد یکی از ضعف‌های بنیادی خیلی از سازمان‌های توسعه‌ی نرم‌افزار، نبود تست خودکار است.
>
> اگر می‌خواهید نرم‌افزار را سریع و مطمئن تحویل دهید، تست خودکار کاملاً ضروری است. فقط با این روش می‌شود lead time کوتاهی داشت؛ یعنی فاصله‌ی commit شدن کد تا رسیدنش به Production. شاید مهم‌تر از آن، تست خودکار شما را وادار می‌کند اپلیکیشنی testable بسازید. معمولاً اضافه کردن تست خودکار به اپلیکیشنی که از قبل بزرگ و پیچیده شده خیلی دشوار است. به بیان دیگر، مسیر سریع رسیدن به جهنم مونولیت این است که تست خودکار ننویسید.

<!-- source-pdf-page: 324 -->

## ۹.۱ استراتژی‌های تست برای معماری میکروسرویس

فرض کنید تغییری در Order Service اپلیکیشن FTGO داده‌اید. طبیعتاً قدم بعدی این است که کد را اجرا کنید و مطمئن شوید تغییر درست کار می‌کند. یک گزینه، تست دستی تغییر است. ابتدا Order Service و همه‌ی dependencyهایش را اجرا می‌کنید؛ از سرویس‌های زیرساختی مثل دیتابیس گرفته تا سرویس‌های دیگر اپلیکیشن. بعد با فراخوانی API سرویس یا استفاده از UI اپلیکیشن FTGO آن را «تست» می‌کنید. ایراد این روش، کند و دستی بودن آن است.

گزینه‌ی خیلی بهتر داشتن تست‌های خودکاری است که هنگام توسعه اجرا شوند. workflow توسعه باید این‌طور باشد: کد را ویرایش کنید، تست‌ها را ــ در حالت ایدئال با یک کلید ــ اجرا کنید و این چرخه را تکرار کنید. تست‌های سریع ظرف چند ثانیه می‌گویند تغییرها درست کار می‌کنند یا نه. اما چنین تست‌هایی را چطور می‌نویسید؟ آیا همین‌ها کافی‌اند یا به تست‌های جامع‌تری هم نیاز دارید؟ این بخش و بخش‌های بعدی به چنین سؤال‌هایی پاسخ می‌دهند.

این بخش را با مروری بر مفاهیم مهم تست خودکار آغاز می‌کنم. هدف تست و ساختار یک تست معمولی را می‌بینیم، انواع تست‌هایی را که باید بنویسید بررسی می‌کنیم و با هرم تست آشنا می‌شویم؛ مدلی که راهنمای ارزشمندی برای تعیین تمرکز تلاش‌های تست است. بعد از مفاهیم پایه، سراغ استراتژی‌های تست میکروسرویس می‌رویم. چالش‌های خاص تست اپلیکیشن‌های مبتنی بر معماری میکروسرویس و تکنیک‌هایی را بررسی می‌کنیم که با آن‌ها می‌شود تست‌هایی ساده‌تر و سریع‌تر و در عین حال مؤثر نوشت.

### ۹.۱.۱ مروری بر تست

تمرکز این فصل روی تست خودکار است و از اینجا به بعد واژه‌ی «تست» را به‌اختصار به معنای تست خودکار به کار می‌برم. تعریف یک test case یا تست این است:

> test case مجموعه‌ای از ورودی‌های تست، شرایط اجرا و نتیجه‌های مورد انتظار است که برای هدفی مشخص، مثل پیمودن یک مسیر خاص برنامه یا بررسی انطباق با یک نیازمندی، طراحی می‌شود.

به بیان دیگر، همان‌طور که شکل ۹.۱ نشان می‌دهد، هدف تست بررسی رفتار System Under Test یا SUT است. در این تعریف، system فقط نام رسمی‌تری برای جزء نرم‌افزاریِ در حال تست است. SUT می‌تواند به کوچکی یک class، به بزرگی کل اپلیکیشن یا چیزی میان این دو، مثل مجموعه‌ای از classها یا یک سرویس منفرد باشد. مجموعه‌ای از تست‌های مرتبط یک test suite را تشکیل می‌دهد.

ابتدا مفهوم تست خودکار را بررسی می‌کنیم؛ بعد انواع تست‌هایی را که باید بنویسید و سپس هرم تست را می‌بینیم که نسبت مناسب میان انواع تست‌ها را توصیف می‌کند.

<!-- source-pdf-page: 325 -->

![شکل ۹.۱](images/chapter-9/figure-9-1.png)

**شکل ۹.۱ — هدف تست، بررسی رفتار system under test است:** SUT می‌تواند به کوچکی یک class یا به بزرگی کل اپلیکیشن باشد.

#### نوشتن تست‌های خودکار

تست‌های خودکار معمولاً با یک testing framework نوشته می‌شوند. مثلاً JUnit یک framework محبوب تست Java است. شکل ۹.۲ ساختار یک تست خودکار را نشان می‌دهد. هر تست با یک test method پیاده می‌شود که عضو یک test class است.

![شکل ۹.۲](images/chapter-9/figure-9-2.png)

**شکل ۹.۲ — هر تست خودکار با یک test method درون یک test class پیاده می‌شود:** تست چهار مرحله دارد: setup که test fixture، یعنی همه‌ی چیزهای لازم برای اجرای تست را آماده می‌کند؛ exercise که SUT را فراخوانی می‌کند؛ verify که نتیجه را بررسی می‌کند؛ و teardown که test fixture را پاک‌سازی می‌کند.

یک تست خودکار معمولاً چهار مرحله دارد:

1. **Setup:** مقداردهی test fixture، شامل SUT و dependencyهایش، به وضعیت اولیه‌ی دلخواه. مثلاً class زیر تست را بسازید و آن را در وضعیتی قرار دهید که رفتار مورد نظر را بروز دهد.
2. **Exercise:** فراخوانی SUT؛ مثلاً اجرای یک متد از class زیر تست.
3. **Verify:** assertionهایی درباره‌ی نتیجه‌ی فراخوانی و وضعیت SUT انجام دهید؛ مثلاً مقدار برگشتی متد و وضعیت جدید class را بررسی کنید.

<!-- source-pdf-page: 326 -->

4. **Teardown:** در صورت نیاز test fixture را پاک‌سازی کنید. خیلی از تست‌ها این مرحله را ندارند، اما بعضی تست‌های دیتابیس مثلاً تراکنشی را که در setup شروع شده rollback می‌کنند.

برای کم کردن تکرار کد و ساده‌تر شدن تست‌ها، test class ممکن است متدهای setup داشته باشد که پیش از هر test method اجرا می‌شوند و متدهای teardown که بعد از آن اجرا می‌شوند. test suite مجموعه‌ای از test classهاست و test runner آن‌ها را اجرا می‌کند.

#### تست با mock و stub

SUT اغلب dependencyهایی دارد و مشکل اینجاست که dependencyها می‌توانند تست را پیچیده و کند کنند. مثلاً class مربوط به `OrderController`، کلاس `OrderService` را فراخوانی می‌کند که در نهایت به تعداد زیادی سرویس اپلیکیشن و زیرساخت وابسته است. منطقی نیست برای تست `OrderController` بخش بزرگی از سیستم را اجرا کنیم. باید بتوانیم SUT را به‌صورت مستقل تست کنیم.

همان‌طور که شکل ۹.۳ نشان می‌دهد، راه‌حل این است که dependencyهای SUT را با test double جایگزین کنیم. test double شیئی است که رفتار dependency را شبیه‌سازی می‌کند.

![شکل ۹.۳](images/chapter-9/figure-9-3.png)

**شکل ۹.۳ — جایگزین کردن dependency با test double امکان تست مستقل SUT را فراهم می‌کند:** تست ساده‌تر و سریع‌تر می‌شود.

دو نوع test double داریم: stub و mock. این دو اصطلاح را اغلب به‌جای هم به کار می‌برند، هرچند رفتارشان کمی فرق دارد. stub یک test double است که مقدارهایی را به SUT برمی‌گرداند. mock یک test double است که تست با آن بررسی می‌کند SUT یک dependency را درست فراخوانی کرده است. mock در خیلی از موارد stub هم هست.

در ادامه‌ی فصل نمونه‌های واقعی test double را می‌بینید. مثلاً بخش ۹.۲.۵ نشان می‌دهد چطور با یک test double برای `OrderService`، کلاس `OrderController` را مستقل تست کنیم. آن test double با Mockito، یک framework محبوب mock object در Java، پیاده می‌شود. فصل ۱۰ هم نشان می‌دهد چطور Order Service را با test doubleهایی برای سرویس‌های فراخوانی‌شده‌اش تست کنیم. این test doubleها به command messageهای فرستاده‌شده از Order Service پاسخ می‌دهند.

حالا انواع مختلف تست را بررسی کنیم.

<!-- source-pdf-page: 327 -->

#### انواع مختلف تست

تست‌های گوناگونی وجود دارند. بعضی تست‌ها مثل performance test و usability test بررسی می‌کنند اپلیکیشن نیازمندی‌های quality of service را برآورده می‌کند یا نه. تمرکز این فصل روی تست‌های خودکاری است که جنبه‌های functional اپلیکیشن یا سرویس را بررسی می‌کنند. چهار نوع تست را توضیح می‌دهم:

- **Unit test:** بخش کوچکی از سرویس، مثل یک class را تست می‌کند.
- **Integration test:** بررسی می‌کند سرویس می‌تواند با سرویس‌های زیرساختی مثل دیتابیس‌ها و دیگر سرویس‌های اپلیکیشن تعامل کند.
- **Component test:** acceptance test یک سرویس منفرد است.
- **End-to-end test:** acceptance test کل اپلیکیشن است.

تفاوت اصلی آن‌ها در scope است. یک سر طیف unit test قرار دارد که رفتار کوچک‌ترین جزء معنادار برنامه را بررسی می‌کند؛ در زبان object-oriented مثل Java این جزء یک class است. سر دیگر طیف end-to-end test قرار دارد که رفتار کل اپلیکیشن را بررسی می‌کند. component testها که سرویس‌های منفرد را تست می‌کنند بین این دو هستند. همان‌طور که در فصل بعد می‌بینید، integration test scope نسبتاً کوچکی دارد اما از unit test خالص پیچیده‌تر است. scope فقط یکی از راه‌های توصیف تست‌هاست؛ راه دیگر استفاده از test quadrant است.

> **Unit testهای compile-time**
>
> تست بخش جدایی‌ناپذیر توسعه است. workflow مدرن توسعه این است که کد را ویرایش و بعد تست‌ها را اجرا کنید. اگر هم از Test-Driven Development یا TDD استفاده می‌کنید، برای ساخت feature جدید یا رفع bug ابتدا تستی می‌نویسید که fail شود و بعد کدی را می‌نویسید که آن را pass کند. حتی اگر پیرو TDD نیستید، راه بسیار خوبی برای رفع bug این است که اول تستی بنویسید که bug را بازتولید کند و بعد کد اصلاحی را بنویسید.
>
> تست‌هایی که در این workflow اجرا می‌شوند compile-time test نام دارند. در IDE مدرنی مثل IntelliJ IDEA یا Eclipse معمولاً compile کردن مرحله‌ی جداگانه‌ای نیست؛ با یک کلید کد را compile و تست‌ها را اجرا می‌کنید. برای اینکه تمرکزتان به هم نخورد، این تست‌ها باید سریع اجرا شوند؛ در حالت ایدئال ظرف چند ثانیه.

#### دسته‌بندی تست‌ها با test quadrant

test quadrant برایان ماریک راه خوبی برای دسته‌بندی تست‌هاست. این مدل که در شکل ۹.۴ آمده، تست‌ها را در دو بُعد دسته‌بندی می‌کند:

- **Business-facing یا technology-facing بودن:** تست business-facing با اصطلاحات domain expert توصیف می‌شود، در حالی که تست technology-facing با اصطلاحات توسعه‌دهندگان و implementation بیان می‌شود.
- **پشتیبانی از برنامه‌نویسی یا نقد اپلیکیشن:** توسعه‌دهندگان تست‌های پشتیبان برنامه‌نویسی را در کار روزمره به کار می‌برند. تست‌های نقادانه تلاش می‌کنند بخش‌های نیازمند بهبود را پیدا کنند.

<!-- source-pdf-page: 328 -->

![شکل ۹.۴](images/chapter-9/figure-9-4.png)

**شکل ۹.۴ — test quadrant تست‌ها را در دو بُعد دسته‌بندی می‌کند:** بُعد اول business-facing یا technology-facing بودن تست و بُعد دوم پشتیبانی از برنامه‌نویسی یا نقد اپلیکیشن است.

test quadrant چهار دسته‌ی تست تعریف می‌کند:

- **Q1 ــ پشتیبانی از برنامه‌نویسی/technology-facing:** unit test و integration test
- **Q2 ــ پشتیبانی از برنامه‌نویسی/business-facing:** component test و end-to-end test
- **Q3 ــ نقد اپلیکیشن/business-facing:** usability test و exploratory test
- **Q4 ــ نقد اپلیکیشن/technology-facing:** nonfunctional acceptance test مثل performance test

test quadrant تنها روش سازمان‌دهی تست‌ها نیست. هرم تست هم راهنمایی می‌کند از هر نوع تست چه تعداد بنویسید.

#### استفاده از هرم تست برای تمرکز تلاش‌های تست

برای اینکه از کارکرد درست اپلیکیشن مطمئن باشیم باید انواع مختلف تست را بنویسیم. چالش این است که زمان اجرا و پیچیدگی تست با بزرگ‌تر شدن scope افزایش پیدا می‌کند. هرچه scope تست بزرگ‌تر و اجزای متحرک آن بیشتر باشد، قابلیت اعتمادش کمتر می‌شود. تست نامطمئن تقریباً به بدی نداشتن تست است، چون وقتی نتوانید به تست اعتماد کنید احتمالاً failureهایش را نادیده می‌گیرید.

یک سر طیف unit testهای classهای منفرد قرار دارند؛ سریع، ساده و مطمئن‌اند. سر دیگر، end-to-end testهای کل اپلیکیشن‌اند که معمولاً به‌دلیل پیچیدگی کند، دشوار و نامطمئن‌اند. چون بودجه‌ی نامحدودی برای توسعه و تست نداریم، می‌خواهیم بدون کم کردن اثربخشی test suite روی تست‌های با scope کوچک تمرکز کنیم.

هرم تست در شکل ۹.۵ راهنمای خوبی است. کف هرم unit testهای سریع، ساده و مطمئن قرار دارند و رأس آن end-to-end testهای کند، پیچیده و شکننده. هرم تست، مثل هرم غذایی USDA ــ البته مفیدتر و کم‌حاشیه‌تر ــ نسبت مناسب انواع تست را نشان می‌دهد.

ایده‌ی اصلی این است که هرچه در هرم بالاتر می‌رویم باید تست‌های کمتری بنویسیم: تعداد زیادی unit test و فقط تعداد بسیار کمی end-to-end test.

<!-- source-pdf-page: 329 -->

![شکل ۹.۵](images/chapter-9/figure-9-5.png)

**شکل ۹.۵ — هرم تست نسبت انواع تست‌هایی را که باید بنویسید نشان می‌دهد:** هرچه بالاتر می‌روید باید تعداد تست‌ها کمتر شود.

در این فصل استراتژی‌ای را توضیح می‌دهم که بر تست اجزای یک سرویس تأکید دارد و حتی تعداد component testهایی را که کل یک سرویس را تست می‌کنند به حداقل می‌رساند.

تست کردن میکروسرویس مستقلی مثل Consumer Service که به سرویس دیگری وابسته نیست روشن است. اما تکلیف سرویسی مثل Order Service که dependencyهای فراوانی دارد چیست؟ چطور مطمئن شویم کل اپلیکیشن درست کار می‌کند؟ این چالش اصلی تست اپلیکیشن مبتنی بر معماری میکروسرویس است. پیچیدگی تست از خود سرویس‌ها به تعامل میان آن‌ها منتقل شده است. بیایید ببینیم چطور باید با این مسئله روبه‌رو شویم.

### ۹.۱.۲ چالش تست میکروسرویس‌ها

نقش ارتباط بین‌پردازشی در اپلیکیشن مبتنی بر میکروسرویس خیلی مهم‌تر از اپلیکیشن مونولیتی است. یک اپلیکیشن مونولیتی ممکن است فقط با چند client و سرویس خارجی ارتباط داشته باشد. مثلاً نسخه‌ی مونولیتی FTGO از چند وب‌سرویس شخص ثالث با APIهای پایدار استفاده می‌کند: Stripe برای پرداخت، Twilio برای پیام‌رسانی و Amazon SES برای ایمیل. تعامل بین moduleهای داخل اپلیکیشن هم از طریق APIهای مبتنی بر زبان برنامه‌نویسی انجام می‌شود. در چنین اپلیکیشنی، ارتباط بین‌پردازشی بیشتر در لبه‌ها قرار دارد.

در مقابل، ارتباط بین‌پردازشی در قلب معماری میکروسرویس است. اپلیکیشن مبتنی بر میکروسرویس یک distributed system است. تیم‌ها مدام سرویس‌هایشان را توسعه می‌دهند و APIها را تکامل می‌دهند. بنابراین توسعه‌دهندگان هر سرویس باید تست‌هایی بنویسند که تعامل درست آن سرویس با dependencyها و clientهایش را بررسی کند.

همان‌طور که فصل ۳ توضیح داد، سرویس‌ها با سبک‌های تعاملی و سازوکارهای IPC گوناگون با هم ارتباط دارند. بعضی سرویس‌ها از تعامل request/response با پروتکل هم‌زمانی مثل REST یا gRPC استفاده می‌کنند.

<!-- source-pdf-page: 330 -->

سرویس‌های دیگر با request/asynchronous reply یا publish/subscribe و از طریق asynchronous messaging تعامل دارند. شکل ۹.۶ بخشی از ارتباط سرویس‌های FTGO را نشان می‌دهد. هر پیکان از سرویس consumer به سرویس producer اشاره می‌کند.

![شکل ۹.۶](images/chapter-9/figure-9-6.png)

**شکل ۹.۶ — بخشی از ارتباط بین سرویس‌های اپلیکیشن FTGO:** هر پیکان از سرویس consumer به سرویس producer اشاره می‌کند.

پیکان در جهت dependency، یعنی از مصرف‌کننده‌ی API به فراهم‌کننده‌ی آن است. فرض‌های consumer درباره‌ی API به نوع تعامل بستگی دارد:

- **REST client → service:** API gateway درخواست‌ها را به سرویس‌ها route و API composition را پیاده می‌کند.
- **Domain event consumer → publisher:** Order History Service، eventهای منتشرشده توسط Order Service را مصرف می‌کند.
- **Command message requestor → replier:** Order Service برای سرویس‌های مختلف command message می‌فرستد و replyها را مصرف می‌کند.

<!-- source-pdf-page: 331 -->

هر تعامل میان دو سرویس نوعی توافق یا contract میان آن‌هاست. مثلاً Order History Service و Order Service باید بر سر ساختار event message و channel انتشارش توافق داشته باشند. API gateway و سرویس‌ها هم باید درباره‌ی endpointهای REST API توافق کنند. Order Service و سرویس‌هایی که با request/response ناهم‌زمان فراخوانی می‌کند نیز باید بر سر command channel و قالب command و reply messageها هم‌نظر باشند.

به‌عنوان توسعه‌دهنده‌ی یک سرویس باید مطمئن باشید API سرویس‌هایی که مصرف می‌کنید پایدار است. از طرف دیگر نمی‌خواهید ناخواسته تغییری breaking در API سرویس خودتان ایجاد کنید. اگر روی Order Service کار می‌کنید، باید مطمئن شوید توسعه‌دهندگان dependencyهایی مثل Consumer Service و Kitchen Service، APIهایشان را به شکلی ناسازگار تغییر نمی‌دهند. هم‌زمان باید تضمین کنید API خود Order Service را طوری تغییر ندهید که API Gateway یا Order History Service را خراب کند.

یک راه بررسی تعامل دو سرویس این است که هر دو را اجرا کنید، APIای را فراخوانی کنید که آن ارتباط را راه می‌اندازد و نتیجه‌ی مورد انتظار را بررسی کنید. این روش حتماً مشکل‌های integration را پیدا می‌کند، اما عملاً یک end-to-end test است. احتمالاً باید تعداد زیادی از dependencyهای transitive آن سرویس‌ها را هم اجرا کند. حتی ممکن است برای تست IPC سطح‌پایین مجبور شود قابلیت پیچیده و سطح‌بالایی مثل منطق کسب‌وکار را فراخوانی کند. بهتر است چنین end-to-end testهایی ننویسیم. به تست‌هایی سریع‌تر، ساده‌تر و مطمئن‌تر نیاز داریم که ترجیحاً سرویس‌ها را مستقل تست کنند. راه‌حل consumer-driven contract testing است.

#### Consumer-driven contract testing

فرض کنید عضو تیم توسعه‌ی API Gateway فصل ۸ هستید. `OrderServiceProxy` در API Gateway چند endpoint از REST را فراخوانی می‌کند، از جمله `GET /orders/{orderId}`. باید تست‌هایی بنویسیم که بررسی کنند API Gateway و Order Service درباره‌ی API توافق دارند. در اصطلاح consumer contract testing، این دو سرویس رابطه‌ی consumer-provider دارند: API Gateway مصرف‌کننده و Order Service فراهم‌کننده است. consumer contract test یک integration test برای providerی مثل Order Service است که بررسی می‌کند API آن با انتظارهای consumerی مثل API Gateway مطابقت دارد.

consumer contract test روی بررسی «شکل» API فراهم‌کننده تمرکز می‌کند. برای یک REST endpoint، contract test بررسی می‌کند provider endpointی پیاده کرده که:

- HTTP method و path مورد انتظار را دارد؛
- headerهای مورد انتظار را، اگر وجود داشته باشند، می‌پذیرد؛
- request body را، اگر وجود داشته باشد، می‌پذیرد؛
- responseای با status code، headerها و body مورد انتظار برمی‌گرداند.

یادتان باشد contract test منطق کسب‌وکار provider را عمیق تست نمی‌کند؛ این کار unit test است. بعدتر می‌بینید consumer contract testهای REST API در واقع تست‌های mock controller هستند.

<!-- source-pdf-page: 332 -->

تیمی که consumer را توسعه می‌دهد یک contract test suite می‌نویسد و مثلاً با pull request آن را به test suite فراهم‌کننده اضافه می‌کند. توسعه‌دهندگان سرویس‌های دیگری که Order Service را فراخوانی می‌کنند هم، مطابق شکل ۹.۷، test suite خودشان را اضافه می‌کنند. هر test suite آن بخش‌هایی از API سرویس را تست می‌کند که برای consumer مربوطه مهم‌اند. مثلاً test suite مربوط به Order History Service بررسی می‌کند Order Service eventهای مورد انتظار را منتشر می‌کند.

![شکل ۹.۷](images/chapter-9/figure-9-7.png)

**شکل ۹.۷ — هر تیمی که سرویسی مصرف‌کننده‌ی API سرویس Order Service را توسعه می‌دهد یک contract test suite ارائه می‌کند:** این suite مطابقت API با انتظارهای consumer را بررسی می‌کند و همراه suiteهای تیم‌های دیگر در deployment pipeline سرویس Order Service اجرا می‌شود.

deployment pipeline سرویس Order Service این test suiteها را اجرا می‌کند. failure یک consumer contract test به تیم producer می‌گوید تغییری breaking در API ایجاد کرده‌اند. آن‌ها باید API را اصلاح کنند یا با تیم consumer گفت‌وگو کنند.

> **Pattern: Consumer-driven contract test**
>
> بررسی کنید یک سرویس انتظارهای clientهایش را برآورده می‌کند. [شرح الگو](http://microservices.io/patterns/testing/service-integration-contract-test.html)

consumer-driven contract testها معمولاً testing by example انجام می‌دهند. تعامل consumer و provider با مجموعه‌ای از مثال‌ها به نام contract تعریف می‌شود. هر contract از messageهای نمونه‌ای تشکیل می‌شود که در یک تعامل ردوبدل می‌شوند.

<!-- source-pdf-page: 333 -->

مثلاً contract مربوط به REST API شامل یک HTTP request و response نمونه است. شاید در نگاه اول بهتر به نظر برسد تعامل را با schemaهایی مثل OpenAPI یا JSON schema تعریف کنیم، اما schema برای نوشتن تست چندان مفید نیست. تست می‌تواند response را با schema اعتبارسنجی کند، ولی هنوز باید provider را با یک request نمونه فراخوانی کند.

علاوه بر این، تست‌های consumer به response نمونه هم نیاز دارند. با اینکه تمرکز consumer-driven contract testing روی تست provider است، از contractها برای بررسی پایبندی consumer هم استفاده می‌شود. مثلاً consumer-side contract test یک REST client با استفاده از contract یک HTTP stub service را تنظیم می‌کند. این stub بررسی می‌کند HTTP request با request موجود در contract مطابقت دارد و بعد HTTP response همان contract را برمی‌گرداند. تست هر دو سوی تعامل تضمین می‌کند consumer و provider درباره‌ی API توافق دارند. کمی بعد نمونه‌های این نوع تست را می‌بینیم؛ اما اول ببینیم consumer contract test را با Spring Cloud Contract چطور می‌نویسیم.

> **Pattern: Consumer-side contract test**
>
> بررسی کنید client یک سرویس می‌تواند با آن سرویس ارتباط برقرار کند. [شرح الگو](https://microservices.io/patterns/testing/consumer-side-contract-test.html)

#### تست سرویس‌ها با Spring Cloud Contract

دو framework محبوب contract testing عبارت‌اند از Spring Cloud Contract برای اپلیکیشن‌های Spring و خانواده‌ی Pact که از زبان‌های مختلف پشتیبانی می‌کند. چون اپلیکیشن FTGO بر Spring Framework بنا شده، این فصل Spring Cloud Contract را توضیح می‌دهد. این ابزار یک domain-specific language یا DSL مبتنی بر Groovy برای نوشتن contractها فراهم می‌کند. هر contract نمونه‌ی واقعی یک تعامل consumer و provider است، مثل یک HTTP request و response. کد Spring Cloud Contract از روی contractها برای provider تست تولید می‌کند و mockهایی مثل mock HTTP server را برای integration testهای consumer تنظیم می‌کند.

فرض کنید روی API Gateway کار می‌کنید و می‌خواهید برای Order Service یک consumer contract test بنویسید. فرایند شکل ۹.۸ به همکاری با تیم Order Service نیاز دارد. شما contractهایی می‌نویسید که نحوه‌ی تعامل API Gateway با Order Service را تعریف می‌کنند. تیم Order Service با آن‌ها سرویس خودش را تست می‌کند و شما هم از آن‌ها برای تست API Gateway استفاده می‌کنید. مراحل این فرایند چنین است:

1. یک یا چند contract مثل فهرست ۹.۱ می‌نویسید. هر contract شامل HTTP requestای است که API Gateway ممکن است برای Order Service بفرستد و HTTP response مورد انتظار. contractها را، مثلاً با Git pull request، به تیم Order Service می‌دهید.
2. تیم Order Service با consumer contract testهایی که Spring Cloud Contract از contractها تولید کرده، Order Service را تست می‌کند.

<!-- source-pdf-page: 334 -->

![شکل ۹.۸](images/chapter-9/figure-9-8.png)

**شکل ۹.۸ — تیم API Gateway، contractها را می‌نویسد:** تیم Order Service با آن‌ها Order Service را تست می‌کند و سپس contractها را در repository منتشر می‌کند. تیم API Gateway هم از contractهای منتشرشده برای تست API Gateway استفاده می‌کند.

3. تیم Order Service، contractهایی را که سرویس با آن‌ها تست شده در یک Maven repository منتشر می‌کند.
4. شما با contractهای منتشرشده برای API Gateway تست می‌نویسید.

چون API Gateway را با contractهای منتشرشده تست می‌کنید، مطمئن هستید با Order Service مستقرشده کار می‌کند.

contractها بخش کلیدی این استراتژی تست‌اند. فهرست زیر یک Spring Cloud Contract نمونه را نشان می‌دهد که از یک HTTP request و یک HTTP response تشکیل شده است.

**فهرست ۹.۱ — contractای که نحوه‌ی فراخوانی Order Service توسط API Gateway را توصیف می‌کند**

```groovy
org.springframework.cloud.contract.spec.Contract.make {
    request {
        method 'GET'
        url '/orders/1223232'
    }
    response {
        status 200
        headers {
            header('Content-Type': 'application/json;charset=UTF-8')
        }
        body("{ ... }")
    }
}
```

- `method` و `url`، method و path مربوط به HTTP request را مشخص می‌کنند.
- `status`، `headers` و `body`، status code، headerها و body مربوط به HTTP response را مشخص می‌کنند.

<!-- source-pdf-page: 335 -->

عنصر `request` یک HTTP request برای REST endpoint مربوط به `GET /orders/{orderId}` است. عنصر `response` هم HTTP responseای را توصیف می‌کند که شامل `Order` مورد انتظار API Gateway است. contractهای Groovy بخشی از codebase سرویس provider هستند. هر تیم consumer contractهایی را می‌نویسد که نحوه‌ی تعامل سرویسش با provider را توصیف می‌کنند و مثلاً با Git pull request به تیم provider می‌دهد. تیم provider مسئول package کردن contractها در قالب JAR و انتشارشان در Maven repository است. تست‌های سمت consumer این JAR را از repository دانلود می‌کنند.

request و response هر contract هم‌زمان دو نقش دارند: دیتای تست و specification رفتار مورد انتظار. در تست سمت consumer، contract برای تنظیم stubای استفاده می‌شود که شبیه mock object در Mockito است و رفتار Order Service را شبیه‌سازی می‌کند. به این ترتیب API Gateway بدون اجرای Order Service تست می‌شود. در تست سمت provider، test class تولیدشده provider را با request موجود در contract فراخوانی و بررسی می‌کند response با response موجود در contract تطابق دارد. فصل بعد جزئیات استفاده از Spring Cloud Contract را توضیح می‌دهد. حالا ببینیم consumer contract testing برای messaging APIها چطور استفاده می‌شود.

#### Consumer contract test برای messaging APIها

REST client تنها consumerی نیست که از API فراهم‌کننده انتظارهایی دارد. سرویس‌هایی که در domain eventها subscribe می‌کنند یا از ارتباط ناهم‌زمان request/response استفاده می‌کنند هم consumer هستند. آن‌ها messaging API سرویس دیگری را مصرف می‌کنند و درباره‌ی ماهیت آن API فرض‌هایی دارند. برای این سرویس‌ها هم باید consumer contract test بنویسیم.

Spring Cloud Contract از تست تعامل‌های مبتنی بر messaging هم پشتیبانی می‌کند. ساختار contract و نحوه‌ی استفاده‌ی تست‌ها از آن به نوع تعامل بستگی دارد. contract انتشار domain event شامل یک domain event نمونه است. تست provider باعث می‌شود provider یک event منتشر کند و بعد تطابقش را با event داخل contract بررسی می‌کند. تست consumer هم بررسی می‌کند consumer قادر به پردازش آن event است. فصل بعد نمونه‌ای از این تست را توضیح می‌دهد.

contract یک تعامل ناهم‌زمان request/response شبیه HTTP contract است و از request message و response message تشکیل می‌شود. تست provider، API را با request message موجود در contract فراخوانی و تطابق response را بررسی می‌کند. تست consumer از contract برای تنظیم stub subscriberای استفاده می‌کند که منتظر request message مربوطه می‌ماند و response مشخص‌شده را می‌فرستد. فصل بعد نمونه‌ی این تست را هم بررسی می‌کند. اما اول سراغ deployment pipeline می‌رویم که این تست‌ها و تست‌های دیگر را اجرا می‌کند.

### ۹.۱.۳ Deployment pipeline

هر سرویس یک deployment pipeline دارد. کتاب *Continuous Delivery* نوشته‌ی Jez Humble، deployment pipeline را فرایند خودکار انتقال کد از سیستم توسعه‌دهنده به Production تعریف می‌کند. همان‌طور که شکل ۹.۹ نشان می‌دهد، pipeline از دنباله‌ای stage تشکیل شده که test suiteها را اجرا می‌کنند و بعد به stage انتشار یا استقرار سرویس می‌رسد.

<!-- source-pdf-page: 336 -->

در حالت ایدئال pipeline کاملاً خودکار است، اما می‌تواند مرحله‌های دستی هم داشته باشد. deployment pipeline اغلب با یک سرور Continuous Integration یا CI مثل Jenkins پیاده می‌شود.

![شکل ۹.۹](images/chapter-9/figure-9-9.png)

**شکل ۹.۹ — نمونه‌ی deployment pipeline برای Order Service:** pipeline دنباله‌ای از stageهاست. توسعه‌دهنده پیش از commit کردن کد، pre-commit testها را اجرا می‌کند و ابزار خودکاری مثل سرور Jenkins CI باقی stageها را اجرا می‌کند.

با حرکت کد در pipeline، test suiteها آن را در محیط‌هایی هرچه شبیه‌تر به Production، دقیق‌تر تست می‌کنند. در همین حال زمان اجرای هر test suite معمولاً بیشتر می‌شود. هدف این است که بازخورد failure تست‌ها تا جای ممکن سریع برسد.

deployment pipeline نمونه‌ی شکل ۹.۹ این stageها را دارد:

- **Pre-commit tests stage:** unit testها را اجرا می‌کند. توسعه‌دهنده پیش از commit تغییرها این stage را اجرا می‌کند.
- **Commit tests stage:** سرویس را compile می‌کند، unit testها را اجرا می‌کند و static code analysis انجام می‌دهد.
- **Integration tests stage:** integration testها را اجرا می‌کند.
- **Component tests stage:** component testهای سرویس را اجرا می‌کند.
- **Deploy stage:** سرویس را در Production مستقر می‌کند.

سرور CI با commit شدن تغییر توسط توسعه‌دهنده، commit stage را اجرا می‌کند. این stage خیلی سریع اجرا می‌شود و به commit بازخورد فوری می‌دهد. stageهای بعدی زمان بیشتری می‌برند و بازخوردشان دیرتر می‌رسد. اگر همه‌ی تست‌ها pass شوند، stage نهایی سرویس را در Production مستقر می‌کند.

در این مثال deployment pipeline از commit تا استقرار کاملاً خودکار است، اما گاهی stage دستی لازم می‌شود؛ مثلاً ممکن است به stage تست دستی در staging environment نیاز داشته باشید. در این وضعیت وقتی tester با کلیک روی یک دکمه موفقیت مرحله را تأیید کند، کد به stage بعد می‌رود. حالت دیگر pipeline محصول on-premise است که نسخه‌ی جدید سرویس را release می‌کند.

<!-- source-pdf-page: 337 -->

بعداً سرویس‌های releaseشده در یک release محصول package و برای مشتریان ارسال می‌شوند.

حالا که سازمان‌دهی deployment pipeline و زمان اجرای انواع تست را دیدیم، به پایین هرم تست می‌رویم و شیوه‌ی نوشتن unit test برای یک سرویس را بررسی می‌کنیم.

## ۹.۲ نوشتن unit test برای یک سرویس

فرض کنید می‌خواهید تستی بنویسید که بررسی کند Order Service در FTGO حاصل‌جمع جزئی یک `Order` را درست محاسبه می‌کند. می‌توانید تست‌هایی بنویسید که Order Service را اجرا کنند، REST API آن را برای ساختن `Order` فراخوانی کنند و وجود مقدارهای مورد انتظار در HTTP response را بررسی کنند. ایراد این رویکرد این است که تست هم پیچیده است و هم کند. اگر این‌ها compile-time testهای class مربوط به `Order` باشند، زمان زیادی را منتظر تمام شدنشان می‌مانید. راه خیلی پربازده‌تر نوشتن unit test برای class مربوط به `Order` است.

همان‌طور که شکل ۹.۱۰ نشان می‌دهد، unit test پایین‌ترین سطح هرم تست است. این تست‌ها technology-facing هستند و از توسعه پشتیبانی می‌کنند. unit test بررسی می‌کند یک unit، یعنی بخش بسیار کوچکی از سرویس، درست کار می‌کند. unit معمولاً یک class است، پس هدف unit testing بررسی رفتار مورد انتظار آن است.

![شکل ۹.۱۰](images/chapter-9/figure-9-10.png)

**شکل ۹.۱۰ — unit testها کف هرم‌اند و سریع، ساده و مطمئن هستند:** solitary unit test یک class را مستقل و با mock یا stub کردن dependencyها تست می‌کند. sociable unit test یک class و dependencyهایش را با هم تست می‌کند.

<!-- source-pdf-page: 338 -->

دو نوع unit test وجود دارد:

- **Solitary unit test:** یک class را مستقل و با mock objectهایی برای dependencyهایش تست می‌کند.
- **Sociable unit test:** یک class و dependencyهایش را با هم تست می‌کند.

مسئولیت‌های class و نقشش در معماری تعیین می‌کنند کدام نوع تست مناسب است. شکل ۹.۱۱ معماری hexagonal یک سرویس معمولی و نوع unit test مناسب هر نوع class را نشان می‌دهد. classهای controller و service اغلب با solitary unit test و domain objectهایی مثل entity و value object معمولاً با sociable unit test تست می‌شوند.

![شکل ۹.۱۱](images/chapter-9/figure-9-11.png)

**شکل ۹.۱۱ — مسئولیت‌های هر class تعیین می‌کنند از solitary unit test استفاده شود یا sociable unit test.**

<!-- source-pdf-page: 339 -->

استراتژی معمول تست هر class چنین است:

- entityهایی مثل `Order` که مطابق فصل ۵ شیءهایی با هویت persistent هستند، با sociable unit test تست می‌شوند.
- value objectهایی مثل `Money` که مطابق فصل ۵ مجموعه‌ای از مقدارها هستند، با sociable unit test تست می‌شوند.
- Sagaهایی مثل `CreateOrderSaga` که مطابق فصل ۴ سازگاری دیتا را میان سرویس‌ها حفظ می‌کنند، با sociable unit test تست می‌شوند.
- domain serviceهایی مثل `OrderService` که مطابق فصل ۵ منطق کسب‌وکاری را پیاده می‌کنند که متعلق به entity یا value object نیست، با solitary unit test تست می‌شوند.
- controllerهایی مثل `OrderController` که HTTP requestها را رسیدگی می‌کنند، با solitary unit test تست می‌شوند.
- gatewayهای inbound و outbound مربوط به messaging با solitary unit test تست می‌شوند.

بیایید از شیوه‌ی تست entityها شروع کنیم.

### ۹.۲.۱ ساخت unit test برای entityها

فهرست زیر بخشی از class مربوط به `OrderTest` را نشان می‌دهد که unit testهای entity مربوط به `Order` را پیاده می‌کند. این class یک متد `@Before setUp()` دارد که پیش از اجرای هر تست یک `Order` می‌سازد. متدهای `@Test` ممکن است `Order` را بیشتر مقداردهی کنند، یکی از متدهایش را فراخوانی کنند و بعد درباره‌ی مقدار برگشتی و وضعیت `Order` assertion انجام دهند.

**فهرست ۹.۲ — unit test ساده و سریعی برای entity مربوط به `Order`**

```java
public class OrderTest {

    private ResultWithEvents<Order> createResult;
    private Order order;

    @Before
    public void setUp() throws Exception {
      createResult = Order.createOrder(CONSUMER_ID, AJANTA_ID, CHICKEN_VINDALOO
       _LINE_ITEMS);
      order = createResult.result;
    }

    @Test
    public void shouldCalculateTotal() {
      assertEquals(CHICKEN_VINDALOO_PRICE.multiply(CHICKEN_VINDALOO_QUANTITY),
       order.getOrderTotal());
    }

    ...
}
```

متد `@Test shouldCalculateTotal()` بررسی می‌کند `Order.getOrderTotal()` مقدار مورد انتظار را برمی‌گرداند. unit testها منطق کسب‌وکار را به‌طور کامل تست می‌کنند. این تست‌ها sociable unit testهایی برای class مربوط به `Order` و dependencyهایش هستند.

<!-- source-pdf-page: 340 -->

چون خیلی سریع اجرا می‌شوند می‌توانید آن‌ها را به‌عنوان compile-time test به کار ببرید. class مربوط به `Order` به value object مربوط به `Money` متکی است، پس تست کردن آن class هم مهم است.

### ۹.۲.۲ نوشتن unit test برای value objectها

value objectها immutable هستند، بنابراین معمولاً تستشان ساده است و لازم نیست نگران side effect باشید. تست یک value object معمولاً آن را در وضعیتی مشخص می‌سازد، یکی از متدهایش را فراخوانی می‌کند و درباره‌ی مقدار برگشتی assertion انجام می‌دهد. فهرست ۹.۳ تست‌های value object مربوط به `Money` را نشان می‌دهد؛ class ساده‌ای که یک مقدار پولی را نمایش می‌دهد. این تست‌ها رفتار متدهای `Money` از جمله `add()` برای جمع دو شیء `Money` و `multiply()` برای ضرب یک `Money` در عدد صحیح را بررسی می‌کنند. چون `Money` به هیچ class دیگری در اپلیکیشن وابسته نیست، این تست‌ها solitary هستند.

**فهرست ۹.۳ — تست ساده و سریعی برای value object مربوط به `Money`**

```java
public class MoneyTest {

    private final int M1_AMOUNT = 10;
    private final int M2_AMOUNT = 15;

    private Money m1 = new Money(M1_AMOUNT);
    private Money m2 = new Money(M2_AMOUNT);

    @Test
    public void shouldAdd() {
       assertEquals(new Money(M1_AMOUNT + M2_AMOUNT), m1.add(m2));
    }

    @Test
    public void shouldMultiply() {
      int multiplier = 12;
      assertEquals(new Money(M2_AMOUNT * multiplier), m2.multiply(multiplier));
    }

    ...
}
```

تست اول بررسی می‌کند دو شیء `Money` را می‌شود با هم جمع کرد و تست دوم ضرب یک `Money` در عدد صحیح را بررسی می‌کند.

entityها و value objectها اجزای سازنده‌ی منطق کسب‌وکار سرویس‌اند، اما بخشی از منطق کسب‌وکار در Sagaها و serviceها قرار دارد. حالا شیوه‌ی تست آن‌ها را می‌بینیم.

### ۹.۲.۳ ساخت unit test برای Sagaها

Sagaای مثل class مربوط به `CreateOrderSaga` منطق کسب‌وکار مهمی را پیاده می‌کند و باید تست شود. Saga یک شیء persistent است که برای participantهایش command message می‌فرستد و replyهایشان را پردازش می‌کند. مطابق فصل ۴، `CreateOrderSaga` با چند سرویس مثل Consumer Service و Kitchen Service پیام‌های command/reply ردوبدل می‌کند. تست این class یک Saga می‌سازد و بررسی می‌کند دنباله‌ی درست messageها را برای participantها می‌فرستد.

<!-- source-pdf-page: 341 -->

باید یک تست برای happy path و تست‌هایی برای سناریوهای مختلف rollback شدن Saga به‌دلیل دریافت failure message از participantها بنویسید.

یک رویکرد این است که تست‌ها از دیتابیس و message broker واقعی و stubهایی برای شبیه‌سازی participantهای Saga استفاده کنند. مثلاً stub مربوط به Consumer Service در command channel مربوط به `consumerService` subscribe می‌کند و reply دلخواه را برمی‌گرداند. ولی چنین تست‌هایی خیلی کند خواهند بود. رویکرد مؤثرتر این است که classهای در تعامل با دیتابیس و message broker را mock کنیم تا فقط مسئولیت اصلی Saga را تست کنیم.

فهرست ۹.۴ یک تست برای `CreateOrderSaga` نشان می‌دهد. این تست یک sociable unit test برای class مربوط به Saga و dependencyهایش است و با testing framework مربوط به Eventuate Tram Saga نوشته شده است. این framework یک DSL ساده فراهم می‌کند که جزئیات تعامل با Sagaها را پنهان می‌کند. با آن می‌توانید Saga بسازید و ارسال command messageهای درست را بررسی کنید. در پشت صحنه، framework تست Saga، framework اصلی Saga را با mockهایی برای دیتابیس و زیرساخت messaging تنظیم می‌کند.

**فهرست ۹.۴ — unit test ساده و سریعی برای `CreateOrderSaga`**

```java
public class CreateOrderSagaTest {

  @Test
  public void shouldCreateOrder() {
    given()
        .saga(new CreateOrderSaga(kitchenServiceProxy),
                  new CreateOrderSagaState(ORDER_ID,
                             CHICKEN_VINDALOO_ORDER_DETAILS)).
    expect().
         command(new ValidateOrderByConsumer(CONSUMER_ID, ORDER_ID,
                 CHICKEN_VINDALOO_ORDER_TOTAL)).
        to(ConsumerServiceChannels.consumerServiceChannel).
    andGiven().
        successReply().
    expect().
         command(new CreateTicket(AJANTA_ID, ORDER_ID, null)).
            to(KitchenServiceChannels.kitchenServiceChannel);
  }

  @Test
  public void shouldRejectOrderDueToConsumerVerificationFailed() {
    given()
        .saga(new CreateOrderSaga(kitchenServiceProxy),
                new CreateOrderSagaState(ORDER_ID,
                           CHICKEN_VINDALOO_ORDER_DETAILS)).
    expect().
        command(new ValidateOrderByConsumer(CONSUMER_ID, ORDER_ID,
                CHICKEN_VINDALOO_ORDER_TOTAL)).
        to(ConsumerServiceChannels.consumerServiceChannel).
    andGiven().
```

<!-- source-pdf-page: 342 -->

```java
        failureReply().
    expect().
        command(new RejectOrderCommand(ORDER_ID)).
        to(OrderServiceChannels.orderServiceChannel);
  }
}
```

در تست اول، `given()` Saga را می‌سازد؛ `expect()` بررسی می‌کند `ValidateOrderByConsumer` برای Consumer Service ارسال شده؛ `successReply()` پاسخ موفق را شبیه‌سازی می‌کند؛ و `expect()` بعدی ارسال `CreateTicket` برای Kitchen Service را بررسی می‌کند. در تست دوم، `failureReply()` پاسخ failure مبنی بر رد `Order` توسط Consumer Service را می‌فرستد و تست بررسی می‌کند Saga برای جبران، `RejectOrderCommand` را به Order Service ارسال می‌کند.

متد `@Test shouldCreateOrder()`، happy path را تست می‌کند. متد `@Test shouldRejectOrderDueToConsumerVerificationFailed()` سناریوی رد سفارش از سوی Consumer Service را می‌آزماید. class مربوط به `CreateOrderSagaTest` برای سناریوهای failure دیگر هم متدهایی دارد.

حالا ببینیم domain serviceها را چطور تست کنیم.

### ۹.۲.۴ نوشتن unit test برای domain serviceها

بیشتر منطق کسب‌وکار سرویس در entityها، value objectها و Sagaها پیاده می‌شود و domain serviceهایی مثل `OrderService` بخش باقی‌مانده را پیاده می‌کنند. این class یک domain service معمولی است: متدهایش entity و repository را فراخوانی و domain event منتشر می‌کنند. روش مؤثر تست چنین classی استفاده از unit test تقریباً solitary است که dependencyهایی مثل repository و classهای messaging را mock می‌کند.

فهرست ۹.۵، class مربوط به `OrderServiceTest` را نشان می‌دهد که `OrderService` را تست می‌کند. این class solitary unit testهایی دارد که برای dependencyهای سرویس از mockهای Mockito استفاده می‌کنند. هر تست مرحله‌های زیر را دارد:

1. **Setup:** تنظیم mock objectهای dependencyهای سرویس
2. **Execute:** فراخوانی یکی از متدهای سرویس
3. **Verify:** بررسی درستی مقدار برگشتی متد و درست فراخوانی شدن dependencyها

**فهرست ۹.۵ — unit test ساده و سریعی برای class مربوط به `OrderService`**

```java
public class OrderServiceTest {

    private OrderService orderService;
    private OrderRepository orderRepository;
    private DomainEventPublisher eventPublisher;
    private RestaurantRepository restaurantRepository;
    private SagaManager<CreateOrderSagaState> createOrderSagaManager;
    private SagaManager<CancelOrderSagaData> cancelOrderSagaManager;
    private SagaManager<ReviseOrderSagaData> reviseOrderSagaManager;

    @Before
    public void setup() {
      orderRepository = mock(OrderRepository.class);
      eventPublisher = mock(DomainEventPublisher.class);
      restaurantRepository = mock(RestaurantRepository.class);
```

<!-- source-pdf-page: 343 -->

```java
      createOrderSagaManager = mock(SagaManager.class);
      cancelOrderSagaManager = mock(SagaManager.class);
      reviseOrderSagaManager = mock(SagaManager.class);
      orderService = new OrderService(orderRepository, eventPublisher,
               restaurantRepository, createOrderSagaManager,
               cancelOrderSagaManager, reviseOrderSagaManager);
    }

    @Test
    public void shouldCreateOrder() {
      when(restaurantRepository
          .findById(AJANTA_ID)).thenReturn(Optional.of(AJANTA_RESTAURANT_));
      when(orderRepository.save(any(Order.class))).then(invocation -> {
        Order order = (Order) invocation.getArguments()[0];
        order.setId(ORDER_ID);
        return order;
      });

      Order order = orderService.createOrder(CONSUMER_ID,
                    AJANTA_ID, CHICKEN_VINDALOO_MENU_ITEMS_AND_QUANTITIES);

      verify(orderRepository).save(same(order));

      verify(eventPublisher).publish(Order.class, ORDER_ID,
              singletonList(
                  new OrderCreatedEvent(CHICKEN_VINDALOO_ORDER_DETAILS)));

      verify(createOrderSagaManager)
              .create(new CreateOrderSagaState(ORDER_ID,
                          CHICKEN_VINDALOO_ORDER_DETAILS),
                     Order.class, ORDER_ID);
    }
}
```

در `setup()`، برای dependencyهای `OrderService`، mockهای Mockito ساخته و به `OrderService` تزریق می‌شوند. در `shouldCreateOrder()`، ابتدا `RestaurantRepository.findById()` طوری تنظیم می‌شود که رستوران Ajanta را برگرداند و `OrderRepository.save()` هم ID مربوط به `Order` را تنظیم کند. بعد `OrderService.createOrder()` فراخوانی می‌شود. در پایان تست بررسی می‌کند `OrderService`، شیء تازه‌ساخته‌شده را در دیتابیس ذخیره کرده، یک `OrderCreatedEvent` منتشر کرده و `CreateOrderSaga` را ساخته است.

حالا که unit test کردن classهای منطق domain را دیدیم، سراغ adapterهایی می‌رویم که با سیستم‌های خارجی تعامل دارند.

### ۹.۲.۵ ساخت unit test برای controllerها

سرویس‌هایی مثل Order Service معمولاً یک یا چند controller دارند که HTTP requestهای سرویس‌های دیگر و API gateway را رسیدگی می‌کنند. class مربوط به controller مجموعه‌ای از request handler methodهاست و هر متد یک REST API endpoint را پیاده می‌کند. parameterهای متد مقدارهای HTTP request، مثل path variableها را نشان می‌دهند. متد معمولاً یک domain service یا repository را فراخوانی و یک response object برمی‌گرداند.

<!-- source-pdf-page: 344 -->

مثلاً `OrderController`، کلاس‌های `OrderService` و `OrderRepository` را فراخوانی می‌کند. استراتژی مؤثر برای controllerها، solitary unit testهایی است که service و repository را mock می‌کنند.

می‌توانید test classای شبیه `OrderServiceTest` بنویسید که controller را instantiate و متدهایش را فراخوانی کند. اما این رویکرد بعضی قابلیت‌های مهم مثل request routing را تست نمی‌کند. استفاده از یک mock MVC testing framework مثل Spring Mock Mvc از Spring Framework یا Rest Assured Mock MVC که روی آن ساخته شده مؤثرتر است. تست‌های نوشته‌شده با این frameworkها requestهایی شبیه HTTP request می‌سازند و درباره‌ی HTTP responseها assertion انجام می‌دهند. به این ترتیب بدون network call واقعی، هم HTTP request routing و هم تبدیل objectهای Java به JSON و برعکس تست می‌شود. Spring Mock Mvc در پشت صحنه فقط آن مقدار از classهای Spring MVC را instantiate می‌کند که برای این کار لازم است.

> **آیا این‌ها واقعاً unit test هستند؟**
>
> چون این تست‌ها از Spring Framework استفاده می‌کنند شاید بگویید unit test نیستند. قطعاً از unit testهایی که تا اینجا دیدیم سنگین‌ترند. مستندات Spring Mock Mvc آن‌ها را integration testهای بیرون از servlet container می‌نامد، در حالی که Rest Assured Mock MVC آن‌ها را unit test توصیف می‌کند. مستقل از این بحث اصطلاح‌شناختی، نوشتن این تست‌ها مهم است.

فهرست ۹.۶، class مربوط به `OrderControllerTest` را نشان می‌دهد که `OrderController` در Order Service را تست می‌کند. این class solitary unit testهایی دارد که dependencyهای `OrderController` را mock می‌کنند. تست با Rest Assured Mock MVC نوشته شده؛ ابزاری با DSL ساده که جزئیات تعامل با controllerها را پنهان می‌کند. با Rest Assured می‌شود به‌سادگی یک mock HTTP request برای controller فرستاد و response را بررسی کرد. `OrderControllerTest`، controllerای می‌سازد که mockهای Mockito مربوط به `OrderService` و `OrderRepository` به آن تزریق شده‌اند. هر تست mockها را تنظیم می‌کند، یک HTTP request می‌فرستد، response را بررسی می‌کند و در صورت نیاز درست فراخوانی شدن mockها را هم می‌سنجد.

**فهرست ۹.۶ — unit test ساده و سریعی برای class مربوط به `OrderController`**

```java
public class OrderControllerTest {

  private OrderService orderService;
  private OrderRepository orderRepository;

  @Before
  public void setUp() throws Exception {
    orderService = mock(OrderService.class);
    orderRepository = mock(OrderRepository.class);
```

<!-- source-pdf-page: 345 -->

```java
    orderController = new OrderController(orderService, orderRepository);
  }

  @Test
  public void shouldFindOrder() {
    when(orderRepository.findById(1L))
          .thenReturn(Optional.of(CHICKEN_VINDALOO_ORDER_));

    given().
      standaloneSetup(configureControllers(
            new OrderController(orderService, orderRepository))).
    when().
      get("/orders/1").
    then().
      statusCode(200).
      body("orderId",
          equalTo(new Long(OrderDetailsMother.ORDER_ID).intValue())).
      body("state",
          equalTo(OrderDetailsMother.CHICKEN_VINDALOO_ORDER_STATE.name())).
      body("orderTotal",
          equalTo(CHICKEN_VINDALOO_ORDER_TOTAL.asString()))
    ;
  }

  @Test
  public void shouldFindNotOrder() { ... }

  private StandaloneMockMvcBuilder controllers(Object... controllers) { ... }
}
```

متد `setUp()`، mockهای dependencyهای `OrderController` را می‌سازد. متد `shouldFindOrder()` ابتدا mock مربوط به `OrderRepository` را طوری تنظیم می‌کند که یک `Order` برگرداند. بعد controller را تنظیم و یک HTTP request برای دریافت سفارش ارسال می‌کند. در پایان status code موفق و مقدارهای `orderId`، `state` و `orderTotal` در JSON response را بررسی می‌کند.

controllerها تنها adapterهای رسیدگی‌کننده به درخواست سیستم‌های خارجی نیستند. event handlerها و message handlerها هم وجود دارند؛ حالا شیوه‌ی unit test کردن آن‌ها را بررسی کنیم.

### ۹.۲.۶ نوشتن unit test برای event handlerها و message handlerها

سرویس‌ها اغلب messageهای سیستم‌های خارجی را پردازش می‌کنند. مثلاً Order Service، یک message adapter به نام `OrderEventConsumer` دارد که domain eventهای منتشرشده توسط سرویس‌های دیگر را رسیدگی می‌کند. message adapterها هم مثل controllerها معمولاً classهای ساده‌ای هستند که domain serviceها را فراخوانی می‌کنند. هر متد message adapter عموماً یک service method را با دیتای message یا event فراخوانی می‌کند.

می‌توانیم message adapterها را با رویکردی شبیه controllerها unit test کنیم. هر تست message adapter را instantiate می‌کند، messageای به channel می‌فرستد و درست فراخوانی شدن service mock را بررسی می‌کند.

<!-- source-pdf-page: 346 -->

با این حال، زیرساخت messaging در پشت صحنه stub شده است و message broker واقعی در کار نیست. بیایید تست class مربوط به `OrderEventConsumer` را ببینیم.

فهرست ۹.۷ بخشی از `OrderEventConsumerTest` را نشان می‌دهد که `OrderEventConsumer` را تست می‌کند. این تست بررسی می‌کند `OrderEventConsumer` هر event را به handler method مناسب route و `OrderService` را درست فراخوانی می‌کند. تست از Eventuate Tram Mock Messaging استفاده می‌کند که DSL ساده‌ای برای mock messaging testها با قالب given-when-then مشابه Rest Assured دارد. هر تست یک `OrderEventConsumer` با `OrderService` mockشده می‌سازد، domain event منتشر می‌کند و فراخوانی درست service mock را می‌سنجد.

**فهرست ۹.۷ — unit test سریعی برای class مربوط به `OrderEventConsumer`**

```java
public class OrderEventConsumerTest {

  private OrderService orderService;
  private OrderEventConsumer orderEventConsumer;

  @Before
  public void setUp() throws Exception {
    orderService = mock(OrderService.class);
    orderEventConsumer = new OrderEventConsumer(orderService);
  }

  @Test
  public void shouldCreateMenu() {
    given().
      eventHandlers(orderEventConsumer.domainEventHandlers()).
    when().
      aggregate("net.chrisrichardson.ftgo.restaurantservice.domain.Restaurant",
                AJANTA_ID).
      publishes(new RestaurantCreated(AJANTA_RESTAURANT_NAME,
                  RestaurantMother.AJANTA_RESTAURANT_MENU)).
    then().
      verify(() -> {
        verify(orderService)
            .createMenu(AJANTA_ID,
              new RestaurantMenu(RestaurantMother.AJANTA_RESTAURANT_MENU_ITEMS));
      })
    ;
  }
}
```

در `setUp()`، یک `OrderEventConsumer` ساخته می‌شود که dependency آن mock شده است. در `shouldCreateMenu()`، ابتدا domain handlerهای `OrderEventConsumer` تنظیم می‌شوند، سپس یک event از نوع `RestaurantCreated` منتشر می‌شود و در پایان تست بررسی می‌کند `OrderEventConsumer`، متد `OrderService.createMenu()` را فراخوانی کرده است.

class مربوط به `OrderEventConsumerTest` و سایر unit testها بسیار سریع اجرا می‌شوند؛ همه‌ی unit testها فقط چند ثانیه زمان می‌برند.

<!-- source-pdf-page: 347 -->

اما unit testها بررسی نمی‌کنند سرویسی مثل Order Service به‌درستی با سرویس‌های دیگر تعامل دارد. مثلاً بررسی نمی‌کنند یک `Order` واقعاً در MySQL persist می‌شود؛ یا `CreateOrderSaga`، command messageها را با قالب درست به message channel درست می‌فرستد؛ یا event مربوط به `RestaurantCreated` که `OrderEventConsumer` پردازش می‌کند همان ساختاری را دارد که Restaurant Service منتشر کرده است. برای بررسی تعامل درست یک سرویس با سرویس‌های دیگر باید integration test بنویسیم. همچنین به component testهایی نیاز داریم که کل یک سرویس را مستقل تست کنند. فصل بعد این دو نوع تست و همچنین end-to-end test را بررسی می‌کند.

## خلاصه

- تست خودکار پایه‌ی اصلی تحویل سریع و ایمن نرم‌افزار است. افزون بر این، به‌دلیل پیچیدگی ذاتی معماری میکروسرویس، برای بهره‌بردن کامل از آن باید تست‌ها را خودکار کنید.
- هدف تست بررسی رفتار system under test یا SUT است. system در این تعریف همان جزء نرم‌افزاری زیر تست است؛ از یک class کوچک تا کل اپلیکیشن یا چیزی میان این دو، مثل مجموعه‌ای از classها یا یک سرویس. مجموعه‌ای از تست‌های مرتبط یک test suite را تشکیل می‌دهد.
- راه خوب ساده و سریع کردن تست، استفاده از test double است؛ شیئی که رفتار یکی از dependencyهای SUT را شبیه‌سازی می‌کند. stub مقداری به SUT برمی‌گرداند و mock به تست امکان می‌دهد درست فراخوانی شدن dependency توسط SUT را بررسی کند.
- برای تعیین تمرکز تلاش‌های تست هر سرویس از هرم تست استفاده کنید. بیشتر تست‌ها باید unit testهای سریع، مطمئن و ساده باشند. تعداد end-to-end testها را به حداقل برسانید، چون کند و شکننده‌اند و نوشتنشان زمان زیادی می‌برد.
