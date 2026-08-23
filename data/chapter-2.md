# فصل دو: استراتژی‌های تجزیه

<!-- source-pdf-page: 63 -->

## در این فصل می‌خوانید

- معماری نرم‌افزار چیست و چرا اهمیت دارد
- چطور با دو الگوی Decompose by business capability و Decompose by subdomain اپلیکیشن را به سرویس‌ها تجزیه کنیم
- چطور با مفهوم bounded context در Domain-Driven Design یا DDD، دیتای درهم‌تنیده را باز کنیم و تجزیه را آسان‌تر کنیم

گاهی باید حواستان باشد چه آرزویی می‌کنید! مری بعد از تلاش و رایزنی فراوان بالاخره کسب‌وکار را قانع کرده بود که مهاجرت به معماری میکروسرویس تصمیم درستی است. با ترکیبی از هیجان و کمی نگرانی، یک صبح کامل با معماران نرم‌افزار جلسه گذاشت تا درباره‌ی نقطه‌ی شروع حرف بزنند. در جریان بحث روشن شد بعضی جنبه‌های زبان الگوهای معماری میکروسرویس، مثل deployment و service discovery، تازه و ناآشنا اما سرراست‌اند. چالش کلیدی ــ و جوهره‌ی معماری میکروسرویس ــ تجزیه‌ی عملیاتی اپلیکیشن به سرویس‌هاست. بنابراین اولین و مهم‌ترین جنبه‌ی معماری، تعریف سرویس‌هاست.

<!-- source-pdf-page: 64 -->

اعضای تیم FTGO دور تخته‌سفید ایستاده بودند و از خودشان می‌پرسیدند دقیقاً چطور باید این کار را انجام دهند!

در این فصل یاد می‌گیرید برای یک اپلیکیشن معماری میکروسرویس تعریف کنید. استراتژی‌های تجزیه‌ی اپلیکیشن به سرویس‌ها را توضیح می‌دهم و می‌بینید سرویس‌ها نه حول دغدغه‌های فنی، بلکه حول دغدغه‌های کسب‌وکار سازمان می‌یابند. همچنین نشان می‌دهم چطور از ایده‌های DDD برای حذف god classها استفاده کنیم؛ classهایی که در سراسر اپلیکیشن مصرف می‌شوند و با ساختن وابستگی‌های درهم‌تنیده جلوی تجزیه را می‌گیرند.

فصل را با تعریف معماری میکروسرویس بر پایه‌ی مفاهیم معماری نرم‌افزار شروع می‌کنم. بعد فرایندی را توضیح می‌دهم که از نیازمندی‌ها آغاز می‌شود و به تعریف معماری میکروسرویس اپلیکیشن می‌رسد. درباره‌ی استراتژی‌ها و موانع تجزیه به مجموعه‌ای از سرویس‌ها و راه غلبه بر این موانع حرف می‌زنم. اول مفهوم معماری نرم‌افزار را بررسی کنیم.

## ۲.۱ معماری میکروسرویس دقیقاً چیست؟

فصل ۱ توضیح داد که ایده‌ی کلیدی معماری میکروسرویس، تجزیه‌ی عملیاتی است: به‌جای توسعه‌ی یک اپلیکیشن بزرگ، آن را به مجموعه‌ای از سرویس‌ها سازمان می‌دهید. این توصیف از یک طرف مفید است، اما از طرف دیگر چند سؤال را بی‌پاسخ می‌گذارد: معماری میکروسرویس چه ارتباطی با مفاهیم کلی‌تر معماری نرم‌افزار دارد؟ سرویس چیست؟ و اندازه‌ی سرویس چقدر مهم است؟

برای پاسخ باید یک قدم عقب برویم و ببینیم معماری نرم‌افزار یعنی چه. معماری اپلیکیشن نرم‌افزاری ساختار سطح‌بالای آن است که از اجزای سازنده و وابستگی میان آن‌ها تشکیل می‌شود. همان‌طور که می‌بینید معماری اپلیکیشن چندبعدی است و راه‌های مختلفی برای توصیفش وجود دارد. معماری مهم است چون quality attributeهای نرم‌افزار یا همان ilities را تعیین می‌کند. هدف سنتی معماری scalability، reliability و security بوده، اما امروز معماری باید تحویل سریع و امن نرم‌افزار را هم ممکن کند. خواهید دید معماری میکروسرویس سبکی از معماری است که maintainability، testability و deployability بالایی به اپلیکیشن می‌دهد.

این بخش را با مفهوم معماری نرم‌افزار و اهمیتش شروع می‌کنم؛ سپس architectural style را بررسی و معماری میکروسرویس را به‌عنوان یک سبک مشخص تعریف می‌کنم.

### ۲.۱.۱ معماری نرم‌افزار چیست و چرا اهمیت دارد؟

معماری آشکارا مهم است. دست‌کم دو کنفرانس به آن اختصاص دارند: [O’Reilly Software Architecture Conference](https://conferences.oreilly.com/software-architecture) و [SATURN](https://resources.sei.cmu.edu/news-events/events/saturn/). خیلی از توسعه‌دهندگان هم هدفشان این است که معمار نرم‌افزار شوند. اما معماری چیست و چرا اهمیت دارد؟

<!-- source-pdf-page: 65 -->

برای پاسخ، اول اصطلاح معماری نرم‌افزار را تعریف می‌کنم. بعد توضیح می‌دهم معماری اپلیکیشن چندبعدی است و بهتر است با مجموعه‌ای view یا blueprint توصیف شود. در پایان می‌بینیم اهمیت معماری از اثرش بر quality attributeهای نرم‌افزار می‌آید.

#### تعریف معماری نرم‌افزار

برای معماری نرم‌افزار [تعریف‌های زیادی](https://en.wikiquote.org/wiki/Software_architecture) وجود دارد. تعریف محبوب من متعلق به Len Bass و همکارانش در [Software Engineering Institute](https://www.sei.cmu.edu) است؛ افرادی که در تبدیل معماری نرم‌افزار به یک رشته‌ی مستقل نقش کلیدی داشتند:

> معماری نرم‌افزار یک سیستم محاسباتی، مجموعه ساختارهایی است که برای استدلال درباره‌ی سیستم لازم‌اند؛ ساختارهایی شامل عناصر نرم‌افزاری، رابطه‌های میان آن‌ها و ویژگی‌های هردو. — *Documenting Software Architectures*، نوشته‌ی Bass و همکاران

این تعریف طبیعتاً خیلی انتزاعی است. جوهره‌اش این است که معماری اپلیکیشن یعنی تجزیه‌ی آن به اجزا یا elementها و رابطه یا relation میان آن اجزا. تجزیه به دو دلیل اهمیت دارد:

- تقسیم کار و دانش را آسان می‌کند و اجازه می‌دهد چند نفر یا چند تیم، احتمالاً با دانش تخصصی، با بهره‌وری روی یک اپلیکیشن همکاری کنند.
- نحوه‌ی تعامل عناصر نرم‌افزاری را تعریف می‌کند.

همین تجزیه به اجزا و رابطه‌ی بینشان است که ilities اپلیکیشن را تعیین می‌کند.

#### مدل 4+1 view معماری نرم‌افزار

همان‌طور که معماری ساختمان را می‌شود از دید سازه، لوله‌کشی، برق و جنبه‌های دیگر دید، معماری اپلیکیشن هم چند perspective دارد. Phillip Krutchen در مقاله‌ی کلاسیک [«Architectural Blueprints—The ‘4+1’ View Model of Software Architecture»](https://www.cs.ubc.ca/~gregor/teaching/papers/4+1view-architecture.pdf) مدل 4+1 view را توصیف کرده است. این مدل، که در شکل ۲.۱ می‌بینید، چهار view متفاوت از معماری نرم‌افزار تعریف می‌کند. هرکدام جنبه‌ای مشخص از معماری را با مجموعه‌ی خاصی از عناصر نرم‌افزاری و رابطه‌های میانشان نشان می‌دهند.

هدف هر view این است:

- **Logical view:** عناصر نرم‌افزاری‌ای که توسعه‌دهندگان می‌سازند. در زبان‌های شی‌گرا این عناصر class و package هستند. رابطه‌ها شامل inheritance، association و depends-on میان classها و packageهاست.
- **Implementation view:** خروجی build system. از moduleها، یعنی کد بسته‌بندی‌شده، و componentها، یعنی واحدهای اجرایی یا قابل استقرار تشکیل می‌شود.

<!-- source-pdf-page: 66 -->

  در Java، module یک فایل JAR و component معمولاً فایل WAR یا JAR اجرایی است. رابطه‌ها شامل dependency بین moduleها و composition میان componentها و moduleهاست.
- **Process view:** componentهای runtime. هر element یک process است و رابطه‌ی میان processها ارتباط بین‌پردازشی را نشان می‌دهد.
- **Deployment view:** نحوه‌ی نگاشت processها روی ماشین‌ها. elementها شامل ماشین‌های فیزیکی یا مجازی و processها هستند، رابطه‌ی میان ماشین‌ها networking را نشان می‌دهد و این view رابطه‌ی process و ماشین را هم توصیف می‌کند.

![شکل ۲.۱](images/chapter-2/figure-2-1.png)

**شکل ۲.۱ — مدل 4+1 view:** Logical view چیزی را نشان می‌دهد که توسعه‌دهنده می‌سازد؛ Implementation view خروجی build system را؛ Process view componentهای در حال اجرا را؛ و Deployment view، processهای روی ماشین‌ها و ارتباط شبکه‌ای را. scenarioها با نمایش همکاری عناصر برای رسیدگی به درخواست، این viewها را زنده می‌کنند.

علاوه بر چهار view، scenarioها همان `+1` مدل هستند که viewها را به حرکت درمی‌آورند. هر scenario نشان می‌دهد componentهای معماری در یک view مشخص چطور برای رسیدگی به درخواست همکاری می‌کنند. مثلاً scenario در Logical view همکاری classها و در Process view همکاری processها را نشان می‌دهد.

مدل 4+1 راه بسیار خوبی برای توصیف معماری اپلیکیشن است. هر view جنبه‌ای مهم را توضیح می‌دهد و scenarioها همکاری عناصر آن view را نمایش می‌دهند. حالا ببینیم چرا معماری مهم است.

<!-- source-pdf-page: 67 -->

#### چرا معماری اهمیت دارد؟

اپلیکیشن دو دسته نیازمندی دارد. دسته‌ی اول functional requirementها هستند که مشخص می‌کنند اپلیکیشن چه کاری باید انجام دهد و معمولاً به شکل use case یا user story بیان می‌شوند. معماری ارتباط چندانی با این نیازمندی‌ها ندارد؛ آن‌ها را تقریباً با هر معماری، حتی Big Ball of Mud، می‌توان پیاده کرد.

اهمیت معماری از این می‌آید که اپلیکیشن را قادر می‌کند دسته‌ی دوم، یعنی quality of service requirementها، را برآورده کند. این‌ها همان quality attributeها یا ilities هستند. این نیازمندی‌ها هم کیفیت‌های runtime مثل scalability و reliability را تعریف می‌کنند و هم کیفیت‌های زمان توسعه مثل maintainability، testability و deployability را. معماری انتخابی شما تعیین می‌کند اپلیکیشن تا چه حد این نیازمندی‌های کیفی را برآورده کند.

### ۲.۱.۲ نمای کلی architectural styleها

در دنیای فیزیکی معماری ساختمان معمولاً از سبکی مشخص مثل Victorian، American Craftsman یا Art Deco پیروی می‌کند. هر سبک بسته‌ای از تصمیم‌های طراحی است که ویژگی‌ها و مصالح ساختمان را محدود می‌کند. مفهوم architectural style در نرم‌افزار هم کاربرد دارد. David Garlan و Mary Shaw در مقاله‌ی [*An Introduction to Software Architecture*](https://www.cs.cmu.edu/afs/cs/project/able/ftp/intro_softarch/intro_softarch.pdf)، آن را این‌طور تعریف می‌کنند:

> architectural style خانواده‌ای از سیستم‌ها را بر اساس الگویی برای سازمان‌دهی ساختاری تعریف می‌کند. دقیق‌تر اینکه vocabulary مربوط به componentها و connectorهای قابل استفاده و مجموعه‌ای از محدودیت‌ها برای نحوه‌ی ترکیبشان را تعیین می‌کند.

یک architectural style مجموعه‌ی محدودی از عناصر یا componentها و رابطه‌ها یا connectorها فراهم می‌کند تا با آن‌ها یکی از viewهای معماری اپلیکیشن را تعریف کنید. اپلیکیشن معمولاً ترکیبی از چند سبک را به کار می‌برد. مثلاً کمی بعد می‌بینیم معماری مونولیت، Implementation view را به‌صورت یک component اجرایی یا قابل استقرار واحد سازمان می‌دهد؛ درحالی‌که معماری میکروسرویس اپلیکیشن را به مجموعه‌ای از سرویس‌های loosely coupled تبدیل می‌کند.

#### سبک معماری لایه‌ای

نمونه‌ی کلاسیک architectural style، معماری لایه‌ای است. این معماری عناصر نرم‌افزاری را در layerهایی با مسئولیت‌های روشن سازمان می‌دهد و وابستگی میان layerها را محدود می‌کند. هر layer فقط می‌تواند به layer بلافاصله زیر خودش در strict layering، یا به هرکدام از layerهای پایین‌تر وابسته باشد.

<!-- source-pdf-page: 68 -->

معماری لایه‌ای را می‌شود روی هر چهار view قبلی اعمال کرد. معماری سه‌لایه‌ی محبوب در واقع معماری لایه‌ای روی Logical view است و classهای اپلیکیشن را در این layerها سازمان می‌دهد:

- **Presentation layer:** کد پیاده‌سازی UI یا APIهای خارجی
- **Business logic layer:** منطق کسب‌وکار
- **Persistence layer:** منطق تعامل با دیتابیس

معماری لایه‌ای نمونه‌ی خیلی خوبی از architectural style است، اما معایب مهمی دارد:

- **Presentation layer واحد:** نشان نمی‌دهد که احتمالاً بیش از یک سیستم اپلیکیشن را فرا می‌خواند.
- **Persistence layer واحد:** نشان نمی‌دهد که اپلیکیشن احتمالاً با بیش از یک دیتابیس تعامل دارد.
- **وابستگی Business logic layer به Persistence layer:** در تئوری این وابستگی اجازه نمی‌دهد منطق کسب‌وکار را بدون دیتابیس تست کنید.

معماری لایه‌ای وابستگی‌های یک اپلیکیشن خوش‌طراحی را هم اشتباه نمایش می‌دهد. معمولاً منطق کسب‌وکار یک interface یا repository متشکل از interfaceهای متد دسترسی به دیتا تعریف می‌کند و persistence tier شامل classهای DAO است که آن interfaceها را پیاده می‌کنند. یعنی وابستگی درست برعکس چیزی است که معماری لایه‌ای نشان می‌دهد.

حالا معماری جایگزینی را بررسی کنیم که این معایب را برطرف می‌کند: معماری شش‌ضلعی.

#### درباره‌ی سبک معماری شش‌ضلعی

معماری شش‌ضلعی جایگزین سبک لایه‌ای است. همان‌طور که شکل ۲.۲ نشان می‌دهد، Logical view را طوری سازمان می‌دهد که منطق کسب‌وکار در مرکز باشد. به‌جای Presentation layer، اپلیکیشن یک یا چند inbound adapter دارد که با فراخوانی منطق کسب‌وکار به درخواست‌های بیرونی رسیدگی می‌کنند. به‌جای persistence tier هم یک یا چند outbound adapter دارد که منطق کسب‌وکار آن‌ها را فرا می‌خواند و آن‌ها اپلیکیشن‌های خارجی را صدا می‌زنند. ویژگی و مزیت کلیدی این معماری آن است که منطق کسب‌وکار به adapterها وابسته نیست؛ adapterها به آن وابسته‌اند.

منطق کسب‌وکار یک یا چند port دارد. port مجموعه‌ای از operationها را تعریف می‌کند و راه تعامل منطق کسب‌وکار با بیرون است؛ در Java اغلب یک interface است. دو نوع port داریم: inbound و outbound. inbound port یک API ارائه‌شده توسط منطق کسب‌وکار است که اپلیکیشن‌های خارجی می‌توانند آن را فرا بخوانند. service interface که متدهای public سرویس را تعریف می‌کند نمونه‌ی آن است. outbound port راه فراخوانی سیستم‌های خارجی توسط منطق کسب‌وکار است؛ مثلاً repository interface که مجموعه‌ای از operationهای دسترسی به دیتا را تعریف می‌کند.

<!-- source-pdf-page: 69 -->

![شکل ۲.۲](images/chapter-2/figure-2-2.png)

**شکل ۲.۲ — نمونه‌ای از معماری شش‌ضلعی:** منطق کسب‌وکار و یک یا چند adapter با سیستم‌های خارجی ارتباط دارند. inbound adapterهایی مثل controller مرورگر و message consumer از راه inbound port، `Foo service` را فرا می‌خوانند. outbound adapterهایی مثل DAO و message producer، outbound port مربوط به repository یا messaging را پیاده می‌کنند و به دیتابیس یا message broker وصل می‌شوند.

همانند portها، adapterها هم دو نوع‌اند. inbound adapter با فراخوانی inbound port به درخواست دنیای بیرون رسیدگی می‌کند؛ مثلاً Spring MVC Controller که مجموعه‌ای REST endpoint یا صفحه‌ی وب را پیاده می‌کند، یا client مربوط به message broker که subscribe می‌کند. چند inbound adapter می‌توانند یک inbound port مشترک را فرا بخوانند.

outbound adapter یک outbound port را پیاده می‌کند و در پاسخ به درخواست منطق کسب‌وکار، اپلیکیشن یا سرویس خارجی را فرا می‌خواند. class مربوط به Data Access Object یا DAO برای دسترسی به دیتابیس و proxy class برای فراخوانی سرویس راه‌دور نمونه‌اند. outbound adapter می‌تواند event هم منتشر کند.

یکی از مزیت‌های مهم سبک شش‌ضلعی این است که منطق کسب‌وکار را از presentation و منطق دسترسی به دیتای adapterها جدا می‌کند. منطق کسب‌وکار به هیچ‌کدام وابسته نیست.

<!-- source-pdf-page: 70 -->

این جداسازی تست مستقل منطق کسب‌وکار را بسیار آسان‌تر می‌کند. مزیت دیگر این است که معماری اپلیکیشن مدرن را دقیق‌تر نشان می‌دهد. چند adapter می‌توانند منطق کسب‌وکار را فرا بخوانند و هرکدام API یا UI خاصی را پیاده کنند. منطق کسب‌وکار هم می‌تواند چند adapter را فرا بخواند که هرکدام به سیستم خارجی متفاوتی وصل‌اند. معماری شش‌ضلعی راهی عالی برای توصیف معماری هر سرویس در معماری میکروسرویس است.

معماری لایه‌ای و شش‌ضلعی هر دو نمونه‌ی architectural style هستند. هرکدام اجزای سازنده‌ی معماری را تعریف و رابطه‌هایشان را محدود می‌کنند. شکل سه‌لایه‌ی معماری لایه‌ای و معماری شش‌ضلعی، Logical view را سازمان می‌دهند. حالا معماری میکروسرویس را به‌عنوان سبکی تعریف کنیم که Implementation view را سازمان می‌دهد.

### ۲.۱.۳ معماری میکروسرویس یک architectural style است

حالا که مدل 4+1 view و architectural styleها را بررسی کردیم، می‌توانیم معماری مونولیت و میکروسرویس را تعریف کنیم. هردو architectural style هستند. معماری مونولیت Implementation view را به‌صورت یک component، یعنی فایل اجرایی یا WAR واحد، سازمان می‌دهد. این تعریف درباره‌ی viewهای دیگر چیزی نمی‌گوید؛ مثلاً Logical view یک اپلیکیشن مونولیت می‌تواند بر اساس معماری شش‌ضلعی سازمان یافته باشد.

> **Pattern: Monolithic architecture**
>
> اپلیکیشن را به‌شکل یک component اجرایی یا قابل استقرار واحد سازمان بدهید. [شرح الگو](http://microservices.io/patterns/monolithic.html)

معماری میکروسرویس هم یک architectural style است. Implementation view را به‌صورت مجموعه‌ای از چند component، یعنی فایل‌های اجرایی یا WAR، سازمان می‌دهد. componentها سرویس‌اند و connectorها protocolهای ارتباطی‌ای هستند که همکاری سرویس‌ها را ممکن می‌کنند. هر سرویس Logical view خودش را دارد که معمولاً معماری شش‌ضلعی است. شکل ۲.۳ یک معماری میکروسرویس احتمالی برای FTGO را نشان می‌دهد. سرویس‌های آن متناظر با business capabilityهایی مثل مدیریت سفارش و رستوران‌اند.

> **Pattern: Microservice architecture**
>
> اپلیکیشن را به مجموعه‌ای از سرویس‌های loosely coupled و مستقل در استقرار سازمان بدهید. [شرح الگو](http://microservices.io/patterns/microservices.html)

کمی بعد در همین فصل business capability را تعریف می‌کنم. connectorهای بین سرویس‌ها با سازوکارهای ارتباط بین‌پردازشی مثل REST API و asynchronous messaging پیاده می‌شوند. فصل ۳ این ارتباط را مفصل‌تر بررسی می‌کند.

<!-- source-pdf-page: 71 -->

![شکل ۲.۳](images/chapter-2/figure-2-3.png)

**شکل ۲.۳ — یک معماری میکروسرویس احتمالی برای FTGO:** API Gateway درخواست‌های اپ‌های موبایل پیک و مشتری را به سرویس‌ها هدایت می‌کند و Restaurant Web UI در اختیار رستوران است. سرویس‌های Order، Restaurant، Kitchen، Delivery، Accounting و Notification که متناظر با business capabilityها یا subdomainهای DDD هستند از راه API همکاری می‌کنند. adapterهای Stripe، Twilio و Amazon SES ارتباط با سیستم‌های خارجی را می‌سازند. سرویس‌ها API دارند و دیتای هر سرویس خصوصی است.

یکی از محدودیت‌های کلیدی معماری میکروسرویس این است که سرویس‌ها باید loosely coupled باشند؛ بنابراین نحوه‌ی همکاری‌شان محدودیت‌هایی دارد. برای توضیح این محدودیت‌ها، اول سرویس را تعریف می‌کنم، بعد معنای loosely coupled بودن و دلیل اهمیتش را می‌گویم.

#### سرویس چیست؟

سرویس یک component نرم‌افزاری مستقل و قابل استقرار جداگانه است که کارکرد مفیدی را پیاده می‌کند. شکل ۲.۴ نمای بیرونی Order Service را نشان می‌دهد. سرویس APIای دارد که clientها از راه آن به کارکردش دسترسی پیدا می‌کنند. دو نوع operation وجود دارد: command و query. API از commandها، queryها و eventها تشکیل می‌شود. commandی مثل `createOrder()` کاری انجام می‌دهد و دیتا را به‌روزرسانی می‌کند؛ queryای مثل `findOrderById()` دیتا را می‌گیرد. سرویس eventهایی مثل `OrderCreated` هم منتشر می‌کند که clientهایش مصرف می‌کنند.

API سرویس پیاده‌سازی داخلی آن را encapsulate می‌کند. برخلاف مونولیت، توسعه‌دهنده نمی‌تواند کدی بنویسد که API را دور بزند. به این ترتیب معماری میکروسرویس modularity اپلیکیشن را enforce می‌کند.

هر سرویس معماری و احتمالاً technology stack خودش را دارد، اما یک سرویس معمولی معماری شش‌ضلعی دارد. API آن را adapterهایی پیاده می‌کنند که با منطق کسب‌وکار تعامل دارند. operations adapter منطق کسب‌وکار را فرا می‌خواند و events adapter، eventهای تولیدشده توسط آن را منتشر می‌کند.

<!-- source-pdf-page: 72 -->

![شکل ۲.۴](images/chapter-2/figure-2-4.png)

**شکل ۲.۴ — API سرویس پیاده‌سازی را encapsulate می‌کند:** client، commandهایی مثل `createOrder()` و queryهایی مثل `findOrderbyId()` را فرا می‌خواند. با تغییر دیتا، Order event publisher رخدادهایی مثل `OrderCreated` و `OrderCancelled` منتشر می‌کند که client می‌تواند subscribe کند.

در فصل ۱۲ و بحث تکنولوژی‌های استقرار می‌بینید Implementation view سرویس شکل‌های مختلفی دارد: component ممکن است processی مستقل، web application یا OSGI bundle در container، یا serverless cloud function باشد. نیاز اساسی این است که سرویس API داشته باشد و مستقل deploy شود.

#### loose coupling چیست؟

ویژگی مهم معماری میکروسرویس [loosely coupled](https://en.wikipedia.org/wiki/Loose_coupling) بودن سرویس‌هاست. همه‌ی تعامل‌ها با سرویس از راه API انجام می‌شود و API جزئیات پیاده‌سازی را encapsulate می‌کند. بنابراین پیاده‌سازی سرویس بدون اثر گذاشتن بر clientهایش قابل تغییر است. سرویس‌های loosely coupled برای بهبود ویژگی‌های زمان توسعه مثل maintainability و testability کلیدی‌اند، چون فهم، تغییر و تستشان بسیار آسان‌تر است.

الزام loose coupling و همکاری فقط از راه API، ارتباط سرویس‌ها از طریق دیتابیس را ممنوع می‌کند. باید دیتای ماندگار سرویس را مثل fieldهای یک class خصوصی نگه دارید. خصوصی بودن دیتا اجازه می‌دهد توسعه‌دهنده schema دیتابیس سرویسش را بدون هماهنگی زمان‌بر با تیم‌های دیگر تغییر دهد.

<!-- source-pdf-page: 73 -->

به‌اشتراک نگذاشتن جدول‌های دیتابیس isolation هنگام اجرا را هم بهتر می‌کند؛ مثلاً تضمین می‌کند یک سرویس database lockای نگیرد که سرویس دیگر را block کند. البته بعداً می‌بینید یکی از معایب این کار، پیچیده‌تر شدن حفظ سازگاری دیتا و query بین سرویس‌هاست.

#### نقش libraryهای مشترک

توسعه‌دهندگان اغلب کارکردی را در یک library یا module بسته‌بندی می‌کنند تا چند اپلیکیشن بدون تکرار کد از آن استفاده کنند. اصلاً بدون repositoryهای Maven یا npm امروز کجا بودیم؟ شاید وسوسه شوید در معماری میکروسرویس هم از library مشترک استفاده کنید؛ در نگاه اول راه خوبی برای کاهش تکرار کد است. اما باید مطمئن شوید ناخواسته میان سرویس‌ها coupling ایجاد نمی‌کنید.

فرض کنید چند سرویس باید business object مربوط به Order را به‌روزرسانی کنند. یک راه این است که این کارکرد را در library مشترکی بگذارید. از یک طرف تکرار کد حذف می‌شود، اما اگر نیازمندی‌ها طوری تغییر کنند که Order را تحت تأثیر قرار دهند، مجبور می‌شوید همه‌ی آن سرویس‌ها را هم‌زمان rebuild و redeploy کنید. راه بسیار بهتر این است که کارکردهای مستعد تغییر، مثل مدیریت سفارش، را به‌شکل سرویس پیاده کنید.

سعی کنید library را برای کارکردهایی به کار ببرید که بعید است تغییر کنند. مثلاً منطقی نیست هر سرویس یک class عمومی `Money` را دوباره پیاده کند؛ به‌جایش library مشترکی بسازید.

#### اندازه‌ی سرویس عمدتاً بی‌اهمیت است

مشکل واژه‌ی microservice این است که اول از همه «micro» به گوش می‌رسد و القا می‌کند سرویس باید خیلی کوچک باشد؛ واژه‌های مبتنی بر اندازه مثل miniservice و nanoservice هم همین مشکل را دارند. در واقع اندازه metric مفیدی نیست.

هدف بهتر این است که سرویس خوش‌طراحی را سرویسی بدانیم که تیمی کوچک با کمترین lead time و حداقل همکاری با تیم‌های دیگر بتواند آن را توسعه دهد. در تئوری ممکن است یک تیم فقط مسئول یک سرویس باشد و آن سرویس اصلاً micro نباشد. برعکس، اگر سرویس به تیمی بزرگ نیاز دارد یا تستش طولانی است، احتمالاً باید تیم و سرویس را تقسیم کنید. اگر هم تغییر سرویس‌های دیگر مدام شما را وادار به تغییر این سرویس می‌کند یا تغییر آن باعث تغییر بقیه می‌شود، نشانه‌ی loosely coupled نبودن است. شاید حتی یک distributed monolith ساخته باشید.

معماری میکروسرویس اپلیکیشن را به مجموعه‌ای از سرویس‌های کوچک و loosely coupled سازمان می‌دهد. در نتیجه ویژگی‌های زمان توسعه مثل maintainability، testability و deployability را بهتر می‌کند و سازمان می‌تواند نرم‌افزار بهتری را سریع‌تر بسازد. scalability اپلیکیشن هم بهتر می‌شود، هرچند هدف اصلی نیست. برای طراحی این معماری باید سرویس‌ها و نحوه‌ی همکاری‌شان را پیدا کنید.

<!-- source-pdf-page: 74 -->

## ۲.۲ تعریف معماری میکروسرویس یک اپلیکیشن

چطور باید معماری میکروسرویس را تعریف کنیم؟ مثل هر تلاش توسعه‌ای، نقطه‌ی شروع نیازمندی‌های مکتوب، ترجیحاً domain expertها و شاید یک اپلیکیشن موجود است. تعریف معماری هم مثل بخش بزرگی از توسعه‌ی نرم‌افزار بیشتر هنر است تا علم. این بخش فرایند ساده‌ی سه‌مرحله‌ای شکل ۲.۵ را توضیح می‌دهد، اما یادتان باشد نمی‌شود مکانیکی دنبالش کرد؛ احتمالاً iterative است و خلاقیت زیادی می‌خواهد.

![شکل ۲.۵](images/chapter-2/figure-2-5.png)

**شکل ۲.۵ — فرایند سه‌مرحله‌ای تعریف معماری:**

1. از functional requirementهایی مثل user storyها، system operationهایی مثل `createOrder()` و `acceptOrder()` را پیدا کنید.
2. سرویس‌هایی مثل Order، Restaurant و Kitchen را شناسایی کنید.
3. API سرویس‌ها و همکاری میانشان را تعریف کنید؛ مثلاً `createOrder()` به `verifyOrder()` و `createTicket()` نیاز پیدا می‌کند. این مراحل به‌صورت iterative تکرار می‌شوند.

اپلیکیشن برای رسیدگی به درخواست‌ها وجود دارد، پس قدم اول این است که نیازمندی‌ها را به درخواست‌های کلیدی تقطیر کنیم. به‌جای توصیف درخواست با تکنولوژی مشخص IPC مثل REST یا messaging، از مفهوم انتزاعی system operation استفاده می‌کنم.

<!-- source-pdf-page: 75 -->

system operation انتزاعی از درخواستی است که اپلیکیشن باید رسیدگی کند؛ یا command است که دیتا را به‌روزرسانی می‌کند، یا query است که دیتا می‌گیرد. رفتار هر command با یک domain model انتزاعی تعریف می‌شود که آن هم از نیازمندی‌ها به دست آمده است. system operationها به scenarioهای معماری تبدیل می‌شوند که همکاری سرویس‌ها را نشان می‌دهند.

قدم دوم تعیین نحوه‌ی تجزیه به سرویس‌هاست. چند استراتژی داریم. یکی که از business architecture می‌آید، تعریف سرویس‌های متناظر با business capabilityهاست. استراتژی دیگر، سازمان‌دهی حول subdomainهای DDD است. نتیجه در هر دو حالت سرویس‌هایی است که حول مفاهیم کسب‌وکار، نه مفاهیم فنی، سازمان یافته‌اند.

قدم سوم تعیین API هر سرویس است. برای این کار هر system operation مرحله‌ی اول را به یک سرویس واگذار می‌کنید. ممکن است سرویس operation را کاملاً تنها پیاده کند یا به همکاری با سرویس‌های دیگر نیاز داشته باشد. در حالت دوم باید نحوه‌ی همکاری را تعیین کنید؛ چیزی که معمولاً نیازمند پشتیبانی سرویس‌ها از operationهای اضافه است. همچنین باید تصمیم بگیرید API هر سرویس را با کدام سازوکار IPC فصل ۳ پیاده کنید.

تجزیه چند مانع دارد. اول network latency: شاید به‌خاطر رفت‌وبرگشت‌های زیاد بین سرویس‌ها یک تجزیه عملی نباشد. دوم، ارتباط synchronous بین سرویس‌ها availability را کم می‌کند؛ شاید لازم باشد از مفهوم self-contained service فصل ۳ استفاده کنید. سوم، نیاز به حفظ سازگاری دیتا میان سرویس‌هاست که معمولاً با sagaهای فصل ۴ حل می‌شود. مانع چهارم و آخر god classهایی هستند که سراسر اپلیکیشن از آن‌ها استفاده می‌کند. خوشبختانه مفاهیم DDD برای حذفشان کمک می‌کنند.

ابتدا روش شناسایی operationهای اپلیکیشن را توضیح می‌دهم، بعد استراتژی‌ها، راهنماها و موانع تجزیه و راه برخورد با آن‌ها را بررسی می‌کنیم و در پایان API هر سرویس را تعریف می‌کنیم.

### ۲.۲.۱ شناسایی system operationها

قدم اول تعریف معماری، تعریف system operationهاست. نقطه‌ی شروع نیازمندی‌ها، از جمله user story و user scenarioهای مرتبط با آن‌هاست؛ این‌ها با scenario معماری فرق دارند. system operationها با فرایند دومرحله‌ای شکل ۲.۶ شناسایی و تعریف می‌شوند که از فرایند طراحی شی‌گرای کتاب *Applying UML and Patterns* نوشته‌ی Craig Larman الهام گرفته است. مرحله‌ی اول یک domain model سطح‌بالا از classهای کلیدی می‌سازد که vocabulary لازم برای توصیف operationها را فراهم می‌کند.

<!-- source-pdf-page: 76 -->

مرحله‌ی دوم system operationها را شناسایی و رفتار هرکدام را بر اساس domain model توصیف می‌کند.

![شکل ۲.۶](images/chapter-2/figure-2-6.png)

**شکل ۲.۶ — استخراج system operation از نیازمندی‌ها:** در مرحله‌ی اول، از functional requirementها domain model سطح‌بالایی شامل Order، Restaurant و Delivery ساخته می‌شود. در مرحله‌ی دوم، user storyها به operationهایی مثل `createOrder()` و `acceptOrder()` نگاشت می‌شوند و این operationها بر اساس domain model تعریف می‌شوند.

domain model بیشتر از اسم‌ها و system operationها بیشتر از فعل‌های user story به دست می‌آیند. می‌توانید domain model را با تکنیک Event Storming فصل ۵ هم تعریف کنید. رفتار هر operation بر اساس اثری توصیف می‌شود که بر یک یا چند domain object و رابطه‌ی میان آن‌ها دارد. operation می‌تواند object را بسازد، به‌روزرسانی یا حذف کند و رابطه‌ای میانشان بسازد یا از بین ببرد.

اول domain model سطح‌بالا را تعریف کنیم و بعد operationها را بر اساس آن توضیح دهیم.

#### ساخت domain model سطح‌بالا

قدم اول شناسایی system operationها، ترسیم domain model سطح‌بالای اپلیکیشن است. این مدل از چیزی که در نهایت پیاده می‌شود بسیار ساده‌تر است. حتی اپلیکیشن یک domain model واحد نخواهد داشت، چون کمی بعد می‌بینید هر سرویس مدل خودش را دارد. با وجود این ساده‌سازی شدید، مدل سطح‌بالا در این مرحله مفید است چون vocabulary توصیف رفتار system operationها را تعریف می‌کند.

domain model با روش‌های استانداردی مثل تحلیل اسم‌های story و scenario و گفتگو با domain expertها ساخته می‌شود. مثلاً story مربوط به Place Order را می‌توان به این user scenario گسترش داد:

<!-- source-pdf-page: 77 -->

```gherkin
Given a consumer
  And a restaurant
  And a delivery address/time that can be served by that restaurant
  And an order total that meets the restaurant's order minimum
When the consumer places an order for the restaurant
Then consumer's credit card is authorized
  And an order is created in the PENDING_ACCEPTANCE state
  And the order is associated with the consumer
  And the order is associated with the restaurant
```

اسم‌های این scenario به وجود classهایی مثل `Consumer`، `Order`، `Restaurant` و `CreditCard` اشاره می‌کنند.

به همین ترتیب، story مربوط به Accept Order را می‌شود به این scenario گسترش داد:

```gherkin
Given an order that is in the PENDING_ACCEPTANCE state
  And a courier that is available to deliver the order
When a restaurant accepts an order with a promise to prepare by a particular time
Then the state of the order is changed to ACCEPTED
  And the order's promiseByTime is updated to the promised time
  And the courier is assigned to deliver the order
```

این scenario از وجود classهای `Courier` و `Delivery` خبر می‌دهد. بعد از چند iteration تحلیل، domain model شامل این classها و موارد دیگری مثل `MenuItem` و `Address` خواهد بود.

![شکل ۲.۷](images/chapter-2/figure-2-7.png)

**شکل ۲.۷ — classهای کلیدی domain model در FTGO:** `Consumer` با `PaymentInfo` سفارش `Order` را ثبت می‌کند. Order شامل `OrderLineItem` و `DeliveryInfo` است و به `Restaurant` مربوط می‌شود. Restaurant آیتم‌های `MenuItem` و آدرس `Address` دارد؛ `Courier` با موقعیت `Location` هم به تحویل سفارش اختصاص می‌یابد.

<!-- source-pdf-page: 78 -->

مسئولیت هر class چنین است:

- **Consumer:** مشتری‌ای که سفارش ثبت می‌کند.
- **Order:** سفارش ثبت‌شده‌ی مشتری؛ جزئیات و وضعیتش را نگه می‌دارد.
- **OrderLineItem:** یکی از اقلام Order.
- **DeliveryInfo:** زمان و مکان تحویل سفارش.
- **Restaurant:** رستورانی که سفارش را برای تحویل به مشتری آماده می‌کند.
- **MenuItem:** یکی از آیتم‌های منوی رستوران.
- **Courier:** پیکی که سفارش را به مشتری تحویل می‌دهد؛ availability و location فعلی او را دنبال می‌کند.
- **Address:** آدرس Consumer یا Restaurant.
- **Location:** latitude و longitude پیک.

class diagramی مثل شکل ۲.۷ یکی از جنبه‌های معماری اپلیکیشن را نشان می‌دهد، اما بدون scenarioهایی که زنده‌اش کنند چیزی بیشتر از تصویری زیبا نیست. قدم بعد تعریف system operationهایی است که با scenarioهای معماری متناظرند.

#### تعریف system operationها

پس از تعریف domain model سطح‌بالا، باید درخواست‌هایی را شناسایی کنید که اپلیکیشن به آن‌ها رسیدگی می‌کند. جزئیات UI خارج از محدوده‌ی کتاب است، اما می‌شود تصور کرد UI در هر user scenario برای گرفتن و به‌روزرسانی دیتا از منطق backend درخواست می‌فرستد. FTGO عمدتاً اپلیکیشن وب است و بیشتر درخواست‌ها HTTP-based هستند، ولی ممکن است بعضی clientها از messaging استفاده کنند. پس به‌جای متعهد شدن به protocol مشخص، بهتر است درخواست‌ها را با مفهوم انتزاعی system operation نمایش دهیم.

دو نوع system operation داریم:

- **Command:** دیتا را ایجاد، به‌روزرسانی یا حذف می‌کند.
- **Query:** دیتا را می‌خواند یا query می‌کند.

این operationها در نهایت با endpointهای REST، RPC یا messaging متناظر می‌شوند، اما فعلاً انتزاعی فکر کردن مفید است. برای شناسایی commandها، فعل‌های user story و scenario نقطه‌ی شروع خوبی‌اند. مثلاً story مربوط به Place Order روشن می‌کند سیستم باید operationای به نام Create Order داشته باشد. خیلی از storyهای دیگر هم مستقیم به command تبدیل می‌شوند.

| Actor | Story | Command | توضیح |
|---|---|---|---|
| Consumer | Create Order | `createOrder()` | سفارشی ایجاد می‌کند. |
| Restaurant | Accept Order | `acceptOrder()` | اعلام می‌کند رستوران سفارش را پذیرفته و متعهد شده تا زمان مشخص آن را آماده کند. |

<!-- source-pdf-page: 79 -->

| Actor | Story | Command | توضیح |
|---|---|---|---|
| Restaurant | Order Ready for Pickup | `noteOrderReadyForPickup()` | اعلام می‌کند سفارش آماده‌ی تحویل گرفتن است. |
| Courier | Update Location | `noteUpdatedLocation()` | موقعیت فعلی پیک را به‌روزرسانی می‌کند. |
| Courier | Delivery picked up | `noteDeliveryPickedUp()` | اعلام می‌کند پیک سفارش را تحویل گرفته است. |
| Courier | Delivery delivered | `noteDeliveryDelivered()` | اعلام می‌کند پیک سفارش را به مشتری تحویل داده است. |

هر command مشخصاتی دارد که parameterها، مقدار بازگشتی و رفتارش را بر اساس classهای domain model تعریف می‌کند. مشخصات رفتار از preconditionهایی تشکیل می‌شود که هنگام فراخوانی باید برقرار باشند و post-conditionهایی که پس از فراخوانی برقرار می‌شوند. مشخصات `createOrder()` چنین است:

| مورد | مشخصات |
|---|---|
| Operation | `createOrder(consumerId, paymentMethod, deliveryAddress, deliveryTime, restaurantId, orderLineItems)` |
| Returns | `orderId, …` |
| Preconditions | Consumer وجود دارد و می‌تواند سفارش بدهد؛ اقلام سفارش با آیتم‌های منوی رستوران متناظرند؛ رستوران می‌تواند در آدرس و زمان تعیین‌شده سرویس بدهد. |
| Post-conditions | کارت اعتباری مشتری به‌اندازه‌ی مبلغ کل authorize شده؛ Order با وضعیت `PENDING_ACCEPTANCE` ساخته شده است. |

preconditionها بازتاب `Given`های scenario مربوط به Place Order و post-conditionها بازتاب `Then`ها هستند. system operation هنگام فراخوانی preconditionها را بررسی و کارهای لازم برای برقرار شدن post-conditionها را انجام می‌دهد.

مشخصات `acceptOrder()` چنین است:

| مورد | مشخصات |
|---|---|
| Operation | `acceptOrder(restaurantId, orderId, readyByTime)` |
| Returns | — |
| Preconditions | `order.status` برابر `PENDING_ACCEPTANCE` است؛ پیکی برای تحویل سفارش در دسترس است. |
| Post-conditions | `order.status` به `ACCEPTED` تغییر کرده؛ `order.readyByTime` برابر `readyByTime` شده؛ پیک به تحویل سفارش اختصاص یافته است. |

<!-- source-pdf-page: 80 -->

preconditionها و post-conditionهای این operation هم بازتاب user scenario قبلی‌اند.

بیشتر system operationهای مهم از نظر معماری command هستند، اما گاهی queryهایی که دیتا را می‌گیرند هم اهمیت دارند. اپلیکیشن علاوه بر command باید query هم پیاده کند تا اطلاعات لازم برای تصمیم‌گیری کاربر را در اختیار UI بگذارد. هنوز طراحی UI مشخصی برای FTGO نداریم، اما جریان ثبت سفارش مشتری را در نظر بگیرید:

1. کاربر آدرس و زمان تحویل را وارد می‌کند.
2. سیستم رستوران‌های موجود را نشان می‌دهد.
3. کاربر رستوران را انتخاب می‌کند.
4. سیستم منو را نمایش می‌دهد.
5. کاربر آیتم‌ها را انتخاب و checkout می‌کند.
6. سیستم سفارش را می‌سازد.

این user scenario دو query را پیشنهاد می‌کند:

- `findAvailableRestaurants(deliveryAddress, deliveryTime)` رستوران‌هایی را می‌گیرد که می‌توانند در آدرس و زمان مشخص غذا تحویل دهند.
- `findRestaurantMenu(id)` اطلاعات رستوران، از جمله آیتم‌های منو، را می‌گیرد.

از این دو، `findAvailableRestaurants()` احتمالاً از نظر معماری مهم‌تر است. query پیچیده‌ای است که geosearch دارد: باید همه‌ی نقطه‌ها، یعنی رستوران‌های نزدیک یک location، یعنی آدرس تحویل، را پیدا کند. همچنین رستوران‌هایی را کنار می‌گذارد که هنگام آماده‌سازی و تحویل گرفتن سفارش بسته‌اند. performance هم حیاتی است، چون هر بار مشتری بخواهد سفارش بدهد این query اجرا می‌شود.

domain model سطح‌بالا و system operationها کاری را ثبت می‌کنند که اپلیکیشن انجام می‌دهد و تعریف معماری را هدایت می‌کنند. رفتار هر operation با domain model توصیف می‌شود و هر operation مهم یک scenario مهم معماری است که بخشی از توصیف معماری را می‌سازد.

پس از تعریف operationها باید سرویس‌های اپلیکیشن را پیدا کنید. فرایند مکانیکی‌ای وجود ندارد، اما استراتژی‌های مختلفی هست که هرکدام از زاویه‌ای متفاوت و با اصطلاحات خودشان به مسئله حمله می‌کنند. نتیجه‌ی همه یکی است: معماری‌ای از سرویس‌هایی که بیشتر حول مفاهیم کسب‌وکار سازمان یافته‌اند تا فنی. اول استراتژی تعریف سرویس بر اساس business capability را ببینیم.

<!-- source-pdf-page: 81 -->

### ۲.۲.۲ تعریف سرویس‌ها با الگوی Decompose by business capability

یکی از استراتژی‌های ساخت معماری میکروسرویس، تجزیه بر اساس business capability است. business capability مفهومی از مدل‌سازی business architecture و کاری است که کسب‌وکار برای تولید ارزش انجام می‌دهد. مجموعه‌ی capabilityها به نوع کسب‌وکار بستگی دارد. مثلاً capabilityهای شرکت بیمه معمولاً Underwriting، Claims management، Billing و Compliance هستند؛ فروشگاه آنلاین هم Order management، Inventory management و Shipping دارد.

> **Pattern: Decompose by business capability**
>
> سرویس‌ها را متناظر با business capabilityها تعریف کنید. [شرح الگو](http://microservices.io/patterns/decomposition/decompose-by-business-capability.html)

#### business capabilityها مشخص می‌کنند سازمان چه کاری انجام می‌دهد

business capabilityها چیستی کسب‌وکار سازمان را ثبت می‌کنند و برخلاف چگونگی انجام کار که با گذر زمان ــ گاهی شدیداً ــ عوض می‌شود، عموماً پایدارند. امروز با رشد سریع استفاده از تکنولوژی برای خودکارسازی business processها این تفاوت کاملاً آشکار است. تا همین چند وقت پیش چک را به تحویل‌دار بانک می‌دادید، بعد واریز با ATM ممکن شد و امروز بیشتر چک‌ها را راحت با گوشی واریز می‌کنید. capability مربوط به Deposit check ثابت مانده، اما روش انجامش کاملاً تغییر کرده است.

#### شناسایی business capabilityها

business capabilityهای سازمان با تحلیل هدف، ساختار و business processهای آن شناسایی می‌شوند. می‌شود هر capability را مثل یک سرویس دید، با این تفاوت که جهت‌گیری کسب‌وکاری دارد نه فنی. مشخصاتش از اجزایی مثل input، output و Service-Level Agreement تشکیل می‌شود. مثلاً input مربوط به Insurance underwriting درخواست مشتری و output آن تأیید و قیمت است.

business capability اغلب روی business object خاصی متمرکز است؛ مثلاً `Claim` محور Claim management است. capability معمولاً به sub-capability هم تجزیه می‌شود؛ Claim management شامل Claim information management، Claim review و Claim payment management است.

به‌سادگی می‌توان تصور کرد capabilityهای FTGO شامل این موارد باشند:

- **Supplier management**
  - **Courier management:** مدیریت اطلاعات پیک
  - **Restaurant information management:** مدیریت منو و اطلاعات دیگری مثل موقعیت و ساعت کاری رستوران

<!-- source-pdf-page: 82 -->

- **Consumer management:** مدیریت اطلاعات مشتری
- **Order taking and fulfillment**
  - **Order management:** امکان ساخت و مدیریت سفارش برای مشتری
  - **Restaurant order management:** مدیریت آماده‌سازی سفارش در رستوران
  - **Logistics**
    - **Courier availability management:** مدیریت availability لحظه‌ای پیک‌ها برای تحویل سفارش
    - **Delivery management:** تحویل سفارش به مشتری
- **Accounting**
  - **Consumer accounting:** مدیریت صورتحساب مشتری
  - **Restaurant accounting:** مدیریت پرداخت به رستوران
  - **Courier accounting:** مدیریت پرداخت به پیک
- …

capabilityهای سطح‌بالا Supplier management، Consumer management، Order taking and fulfillment و Accounting هستند. احتمالاً capabilityهای دیگری مثل موارد مربوط به marketing هم وجود دارند. بیشتر capabilityهای سطح‌بالا به sub-capability تجزیه می‌شوند؛ مثلاً Order taking and fulfillment پنج sub-capability دارد.

نکته‌ی جالب این سلسله‌مراتب وجود سه capability مربوط به رستوران است: Restaurant information management، Restaurant order management و Restaurant accounting. دلیلش این است که سه جنبه‌ی کاملاً متفاوت از عملیات رستوران را نمایش می‌دهند.

حالا ببینیم چطور از business capabilityها برای تعریف سرویس استفاده کنیم.

#### از business capability به سرویس

پس از شناسایی capabilityها، برای هر capability یا گروهی از capabilityهای مرتبط یک سرویس تعریف می‌کنید. شکل ۲.۸ نگاشت capabilityهای FTGO به سرویس‌ها را نشان می‌دهد. بعضی capabilityهای سطح‌بالا مثل Accounting مستقیم به سرویس تبدیل می‌شوند و در موارد دیگر sub-capabilityها به سرویس نگاشت می‌شوند.

انتخاب سطحی از سلسله‌مراتب که به سرویس تبدیل می‌شود تا حدی subjective است. دلیل من برای نگاشت شکل ۲.۸ این است:

- sub-capabilityهای Supplier management را به دو سرویس تبدیل کردم، چون رستوران و پیک دو نوع کاملاً متفاوت تأمین‌کننده‌اند.
- Order taking and fulfillment را به سه سرویس تبدیل کردم که هرکدام مسئول مرحله‌ای متفاوت‌اند. Courier availability management و Delivery management را چون عمیقاً درهم‌تنیده‌اند در یک سرویس گذاشتم.
- Accounting را یک سرویس مستقل کردم، چون انواع مختلف حسابداری شبیه هم به نظر می‌رسند.

<!-- source-pdf-page: 83 -->

![شکل ۲.۸](images/chapter-2/figure-2-8.png)

**شکل ۲.۸ — نگاشت business capabilityهای FTGO به سرویس‌ها:** Courier management به Courier Service، Restaurant information management به Restaurant Service، Consumer management به Consumer Service، Order management به Order Service، Restaurant order management به Kitchen Service، دو capability مربوط به courier availability و delivery به Delivery Service و همه‌ی انواع Accounting به Accounting Service نگاشت می‌شوند.

ممکن است بعداً جدا کردن پرداخت به رستوران و پیک از صورتحساب مشتری منطقی شود.

مزیت کلیدی سازمان‌دهی سرویس‌ها حول capabilityها این است که به‌دلیل پایداری آن‌ها، معماری حاصل هم نسبتاً پایدار می‌ماند. componentهای معماری با تغییر «چگونگی» کسب‌وکار تکامل پیدا می‌کنند، اما خود معماری ثابت می‌ماند.

البته سرویس‌های شکل ۲.۸ فقط اولین تلاش برای تعریف معماری‌اند و با یادگیری بیشتر درباره‌ی domain اپلیکیشن ممکن است تکامل پیدا کنند. یکی از قدم‌های مهم تعریف معماری، بررسی همکاری سرویس‌ها در هر scenario مهم معماری است. شاید بفهمید یک تجزیه به‌خاطر ارتباط بین‌پردازشی بیش‌ازحد ناکارآمد است و باید سرویس‌ها را ترکیب کنید. برعکس، ممکن است پیچیدگی یک سرویس آن‌قدر رشد کند که تقسیمش به چند سرویس ارزش داشته باشد. بخش ۲.۲.۵ هم چند مانع تجزیه را توضیح می‌دهد که شاید تصمیم شما را عوض کنند.

<!-- source-pdf-page: 84 -->

حالا راه دیگری را برای تجزیه بررسی کنیم که بر DDD بنا شده است.

### ۲.۲.۳ تعریف سرویس‌ها با الگوی Decompose by subdomain

DDD، چنان‌که در کتاب عالی *Domain-Driven Design* نوشته‌ی Eric Evans آمده، روشی برای ساخت اپلیکیشن‌های نرم‌افزاری پیچیده است که بر توسعه‌ی domain model شی‌گرا تمرکز دارد. domain model دانش یک domain را در قالبی ثبت می‌کند که برای حل مسائل همان domain قابل استفاده است. vocabulary مورد استفاده‌ی تیم را تعریف می‌کند که DDD آن را Ubiquitous Language می‌نامد. طراحی و پیاده‌سازی اپلیکیشن هم بازتاب نزدیکی از domain model است. DDD دو مفهوم بسیار مفید برای معماری میکروسرویس دارد: subdomain و bounded context.

> **Pattern: Decompose by subdomain**
>
> سرویس‌ها را متناظر با subdomainهای DDD تعریف کنید. [شرح الگو](http://microservices.io/patterns/decomposition/decompose-by-subdomain.html)

DDD با روش سنتی enterprise modeling که یک مدل برای کل سازمان می‌سازد خیلی فرق دارد. در آن مدل، هر business entity مثل customer یا order فقط یک تعریف دارد. مشکل این است که توافق بخش‌های مختلف سازمان بر سر یک مدل واحد کاری عظیم است. از دید هر بخش هم مدل برای نیازهایش بیش‌ازحد پیچیده می‌شود. از طرفی domain model می‌تواند گیج‌کننده باشد، چون بخش‌های مختلف شاید یک اصطلاح را برای مفهوم‌های متفاوت یا اصطلاح‌های متفاوت را برای یک مفهوم به کار ببرند. DDD با تعریف چند domain model که هرکدام scope روشنی دارند از این مشکلات دوری می‌کند.

DDD برای هر subdomain یک domain model جدا تعریف می‌کند. subdomain بخشی از domain است؛ domain اصطلاح DDD برای فضای مسئله‌ی اپلیکیشن است. subdomainها درست مثل business capabilityها با تحلیل کسب‌وکار و شناسایی حوزه‌های مختلف تخصص پیدا می‌شوند. نتیجه احتمالاً subdomainهایی شبیه business capabilityهاست. نمونه‌های FTGO شامل Order taking، Order management، Kitchen management، Delivery و Financials هستند.

<!-- source-pdf-page: 85 -->

DDD محدوده‌ی هر domain model را bounded context می‌نامد. bounded context artifactهای کدی پیاده‌کننده‌ی مدل را دربر می‌گیرد. در معماری میکروسرویس هر bounded context یک سرویس یا احتمالاً مجموعه‌ای از سرویس‌هاست. با اعمال DDD و تعریف سرویس برای هر subdomain می‌توانیم معماری میکروسرویس بسازیم.

![شکل ۲.۹](images/chapter-2/figure-2-9.png)

**شکل ۲.۹ — از subdomain به سرویس:** subdomainهای Order taking، Delivery، Kitchen و Accounting در domain مربوط به FTGO، به‌ترتیب به Order Service، Delivery Service، Kitchen Service و Accounting Service نگاشت می‌شوند و هر سرویس domain model خودش را دارد.

DDD و معماری میکروسرویس تقریباً کاملاً هم‌راستا هستند. subdomain و bounded context به‌خوبی با سرویس‌ها نگاشت می‌شوند. مفهوم تیم‌های خودمختار مالک سرویس هم کاملاً با این ایده‌ی DDD هماهنگ است که هر domain model را یک تیم مالک است و توسعه می‌دهد. حتی بهتر اینکه کمی بعد می‌بینیم subdomain با domain model مستقل راه عالی‌ای برای حذف god classها و آسان‌تر کردن تجزیه است.

Decompose by subdomain و Decompose by business capability دو الگوی اصلی تعریف معماری میکروسرویس‌اند. چند راهنمای مفید برای تجزیه هم وجود دارند که ریشه‌شان در طراحی شی‌گراست.

<!-- source-pdf-page: 86 -->

### ۲.۲.۴ راهنماهای تجزیه

تا اینجا راه‌های اصلی تعریف معماری میکروسرویس را دیدیم. همچنین می‌توانیم هنگام استفاده از این معماری دو اصل طراحی شی‌گرا از Robert C. Martin و کتاب کلاسیکش *Designing Object Oriented C++ Applications Using The Booch Method* را اقتباس کنیم: Single Responsibility Principle یا SRP برای تعریف مسئولیت class و Common Closure Principle یا CCP برای سازمان‌دهی classها در package.

#### Single Responsibility Principle

یکی از هدف‌های اصلی معماری و طراحی نرم‌افزار تعیین مسئولیت هر عنصر است. SRP می‌گوید:

> یک class فقط باید یک دلیل برای تغییر داشته باشد. — Robert C. Martin

هر مسئولیت class یک دلیل بالقوه برای تغییر آن است. اگر چند مسئولیت مستقل داشته باشد، پایدار نخواهد بود. با رعایت SRP هر class یک مسئولیت و در نتیجه یک دلیل برای تغییر دارد.

می‌توانیم SRP را در معماری میکروسرویس به کار ببریم و سرویس‌های کوچک و cohesive با یک مسئولیت بسازیم. این کار اندازه‌ی سرویس را کم و پایداری‌اش را زیاد می‌کند. معماری جدید FTGO نمونه‌ی SRP است: ثبت، آماده‌سازی و تحویل غذا هرکدام مسئولیت سرویسی جدا هستند.

#### Common Closure Principle

اصل مفید دیگر CCP است:

> classهای یک package باید در برابر انواع یکسان تغییر، با هم closed باشند. تغییری که package را تحت تأثیر قرار می‌دهد روی همه‌ی classهای آن اثر می‌گذارد. — Robert C. Martin

ایده این است که اگر دو class به یک دلیل زیربنایی هم‌زمان تغییر می‌کنند، باید در یک package باشند؛ مثلاً شاید جنبه‌های مختلف یک business rule را پیاده کنند. هدف این است که با تغییر آن rule، توسعه‌دهندگان فقط تعداد کمی package، و در حالت ایدئال یکی، را عوض کنند. رعایت CCP maintainability را به‌شکل چشمگیری بهتر می‌کند.

در معماری میکروسرویس می‌توانیم componentهایی را که به یک دلیل تغییر می‌کنند در یک سرویس بگذاریم. این کار تعداد سرویس‌هایی را که هر تغییر نیاز دارد به حداقل می‌رساند.

<!-- source-pdf-page: 87 -->

در نتیجه با تغییر یک نیازمندی، تعداد کمتری سرویس باید تغییر و deploy شود. در حالت ایدئال تغییر فقط روی یک تیم و یک سرویس اثر می‌گذارد. CCP پادزهر anti-pattern مربوط به distributed monolith است.

SRP و CCP دو مورد از یازده اصلی هستند که Bob Martin ساخته است و به‌خصوص در توسعه‌ی معماری میکروسرویس مفیدند. نه اصل دیگر هنگام طراحی class و package به کار می‌روند. برای جزئیات بیشتر مقاله‌ی [«The Principles of Object Oriented Design»](http://butunclebob.com/ArticleS.UncleBob.PrinciplesOfOod) را ببینید.

تجزیه بر اساس business capability و subdomain در کنار SRP و CCP تکنیک‌های خوبی برای شکستن اپلیکیشن به سرویس‌ها هستند. برای اعمال موفقشان و ساخت معماری میکروسرویس باید چند مسئله‌ی مدیریت تراکنش و ارتباط بین‌پردازشی را حل کنید.

### ۲.۲.۵ موانع تجزیه‌ی اپلیکیشن به سرویس‌ها

در ظاهر، ساخت معماری میکروسرویس با تعریف سرویس‌های متناظر با business capability یا subdomain سرراست است، اما ممکن است با چند مانع روبه‌رو شوید:

- network latency
- کاهش availability به‌دلیل ارتباط synchronous
- حفظ سازگاری دیتا بین سرویس‌ها
- به دست آوردن نمایی سازگار از دیتا
- god classهایی که جلوی تجزیه را می‌گیرند

#### network latency

network latency دغدغه‌ای همیشگی در distributed system است. شاید بفهمید تجزیه‌ای مشخص رفت‌وبرگشت‌های زیادی میان دو سرویس ایجاد می‌کند. گاهی می‌توانید با یک batch API که چند object را در یک رفت‌وبرگشت می‌گیرد، latency را به حد قابل‌قبولی برسانید. در وضعیت‌های دیگر باید سرویس‌ها را ترکیب و IPC پرهزینه را با method call یا function call در سطح زبان جایگزین کنید.

#### ارتباط بین‌پردازشی synchronous، availability را کم می‌کند

مسئله‌ی دیگر پیاده‌سازی ارتباط بین سرویس‌ها بدون کاهش availability است. مثلاً سرراست‌ترین راه `createOrder()` این است که Order Service سرویس‌های دیگر را با REST و به‌صورت synchronous فرا بخواند. عیب protocolی مثل REST این است که availability سرویس سفارش را کم می‌کند: اگر یکی از سرویس‌های دیگر unavailable باشد، سفارش ساخته نمی‌شود. گاهی این trade-off ارزش دارد، اما در فصل ۳ می‌بینید asynchronous messaging که tight coupling را حذف و availability را بهتر می‌کند اغلب انتخاب بهتری است.

<!-- source-pdf-page: 88 -->

#### حفظ سازگاری دیتا بین سرویس‌ها

چالش دیگر حفظ سازگاری دیتا بین سرویس‌هاست. بعضی system operationها باید دیتای چند سرویس را تغییر دهند. مثلاً وقتی رستوران سفارش را می‌پذیرد، Kitchen Service وضعیت Ticket را عوض می‌کند و Delivery Service تحویل سفارش را زمان‌بندی می‌کند. هردو به‌روزرسانی باید به‌شکل atomic انجام شوند.

راه‌حل سنتی، سازوکار مدیریت distributed transaction بر پایه‌ی two-phase commit است. اما فصل ۴ نشان می‌دهد این انتخاب برای اپلیکیشن مدرن مناسب نیست و باید از رویکرد بسیار متفاوت saga استفاده کنید. saga دنباله‌ای از local transactionهاست که با messaging هماهنگ می‌شوند. از ACID transaction سنتی پیچیده‌تر است، اما در خیلی از موقعیت‌ها خوب کار می‌کند. یکی از محدودیت‌های saga، eventually consistent بودن آن است. اگر بخشی از دیتا باید atomic به‌روزرسانی شود، باید در یک سرویس قرار بگیرد و این می‌تواند مانع تجزیه شود.

#### به دست آوردن نمایی سازگار از دیتا

مانع دیگر ناتوانی در گرفتن نمایی واقعاً سازگار از دیتای چند دیتابیس است. در مونولیت، ویژگی‌های ACID transaction تضمین می‌کنند query نمایی سازگار از دیتابیس برگرداند. در میکروسرویس، با اینکه دیتابیس هر سرویس سازگار است، نمی‌توانید نمایی globally consistent از دیتا بگیرید. اگر به نمای سازگار بخشی از دیتا نیاز دارید، آن دیتا باید در یک سرویس باشد و شاید جلوی تجزیه را بگیرد. خوشبختانه در عمل به‌ندرت مشکل‌ساز می‌شود.

#### god classها جلوی تجزیه را می‌گیرند

[god classها](http://wiki.c2.com/?GodClass) classهای متورمی هستند که در سراسر اپلیکیشن مصرف می‌شوند. معمولاً منطق کسب‌وکار مربوط به جنبه‌های مختلف را پیاده می‌کنند و fieldهای زیادی دارند که به جدولی با columnهای زیاد نگاشت شده‌اند. بیشتر اپلیکیشن‌ها دست‌کم یکی از آن‌ها را دارند که مفهومی مرکزی در domain را نمایش می‌دهد: account در بانکداری، order در تجارت الکترونیکی و policy در بیمه. چون god class، state و behavior جنبه‌های مختلف را یکجا بسته‌بندی می‌کند، مانعی عبورناپذیر برای تقسیم منطق کسب‌وکاری است که از آن استفاده می‌کند.

`Order` نمونه‌ی عالی god class در FTGO است؛ عجیب هم نیست، چون هدف FTGO رساندن سفارش غذا به مشتری است و بیشتر بخش‌های سیستم با سفارش سروکار دارند. اگر FTGO یک domain model واحد داشت، `Order` class بسیار بزرگی با state و behavior مربوط به قسمت‌های مختلف بود.

<!-- source-pdf-page: 89 -->

![شکل ۲.۱۰](images/chapter-2/figure-2-10.png)

**شکل ۲.۱۰ — Order god class با مسئولیت‌های فراوان متورم شده است:** fieldهایی مثل مبلغ، زمان تحویل، status، زمان دریافت و transaction ID و methodهایی برای ساخت و لغو سفارش، پذیرش یا رد رستوران، آماده شدن، تخصیص پیک، دریافت و تحویل دارد. همچنین به Address، Courier، Consumer، Restaurant، PaymentInfo و OrderLineItem وصل است.

این class به‌خاطر نمایش transitionهای state در بخش‌های نامرتبط اپلیکیشن، state model پیچیده‌ای دارد و در شکل فعلی تقسیم کد به سرویس‌ها را بسیار دشوار می‌کند.

یک راه این است که `Order` را در library بگذاریم و دیتابیس مرکزی Order بسازیم تا همه‌ی سرویس‌ها library و دیتابیس را استفاده کنند. مشکل این است که یکی از اصول کلیدی معماری میکروسرویس را نقض و tight coupling نامطلوب ایجاد می‌کند؛ مثلاً هر تغییر schema سفارش همه‌ی تیم‌ها را مجبور می‌کند کدشان را هماهنگ تغییر دهند.

راه دیگر encapsulate کردن دیتابیس در Order Service است تا بقیه برای گرفتن و تغییر سفارش آن را فرا بخوانند. مشکل این طراحی آن است که Order Service به data serviceای با anemic domain model و منطق کسب‌وکار کم یا صفر تبدیل می‌شود. هیچ‌کدام جذاب نیستند، اما DDD راه‌حل دارد.

رویکرد خیلی بهتر این است که هر سرویس را subdomain جدا با domain model خودش بدانیم. یعنی هر سرویس FTGO که با سفارش سروکار دارد نسخه‌ی خودش از `Order` را در مدلش داشته باشد. Delivery Service نمونه‌ی خوبی از مزیت چند domain model است. نمای آن از Order بسیار ساده است: آدرس و زمان دریافت و آدرس و زمان تحویل. حتی به‌جای Order نام دقیق‌تر Delivery را به کار می‌برد.

<!-- source-pdf-page: 90 -->

![شکل ۲.۱۱](images/chapter-2/figure-2-11.png)

**شکل ۲.۱۱ — domain model سرویس Delivery:** شیء `Delivery` شامل status، `scheduledPickupTime` و `scheduledDeliveryTime` است، به location دریافت و تحویل از نوع `Address` وصل می‌شود و `Courier` به آن اختصاص می‌یابد. این سرویس به ویژگی‌های دیگر سفارش علاقه‌ای ندارد.

Kitchen Service هم نمای بسیار ساده‌تری دارد و نسخه‌ی Order خودش را `Ticket` می‌نامد. `Ticket` فقط status، `requestedDeliveryTime`، `prepareByTime` و فهرستی از اقلامی دارد که می‌گویند رستوران چه چیزی آماده کند؛ مشتری، پرداخت و تحویل برایش اهمیتی ندارند.

![شکل ۲.۱۲](images/chapter-2/figure-2-12.png)

**شکل ۲.۱۲ — domain model سرویس Kitchen:** `Ticket` شامل status، `requestedDeliveryTime` و `preparedByTime` است و `TicketLineItem`ها quantity و item را نگه می‌دارند.

Order Service پیچیده‌ترین نمای سفارش را دارد، اما با وجود field و methodهای متعدد هنوز خیلی ساده‌تر از نسخه‌ی اصلی است.

![شکل ۲.۱۳](images/chapter-2/figure-2-13.png)

**شکل ۲.۱۳ — domain model سرویس Order:** `Order` شامل status، `orderTotal`، `deliveryTime` و `OrderLineItem`هاست و با `Address`، `PaymentInfo`، `Consumer` و `Restaurant` ارتباط دارد.

`Order` در هر domain model جنبه‌ی متفاوتی از یک business entity مشترک را نمایش می‌دهد. FTGO باید سازگاری این objectهای متفاوت در سرویس‌های مختلف را حفظ کند. مثلاً پس از authorize کردن کارت مشتری توسط Order Service، باید ساخت `Ticket` در Kitchen Service آغاز شود.

<!-- source-pdf-page: 91 -->

همچنین اگر رستوران از راه Kitchen Service سفارش را رد کند، باید سفارش در Order Service لغو و پول مشتری در billing service برگردانده شود. فصل ۴ نشان می‌دهد چطور با سازوکار event-driven saga سازگاری بین سرویس‌ها را حفظ کنیم.

چند domain model علاوه بر چالش فنی روی پیاده‌سازی تجربه‌ی کاربر هم اثر می‌گذارد. اپلیکیشن باید بین تجربه‌ی کاربری ــ که خودش domain model دارد ــ و domain model هر سرویس ترجمه کند. مثلاً status سفارشی که FTGO به مشتری نشان می‌دهد از اطلاعات Order در چند سرویس به دست می‌آید. این ترجمه اغلب بر عهده‌ی API gateway فصل ۸ است. با وجود این چالش‌ها، هنگام تعریف معماری باید god classها را پیدا و حذف کنید.

حالا API سرویس‌ها را تعریف کنیم.

### ۲.۲.۶ تعریف API سرویس‌ها

تا اینجا فهرستی از system operationها و سرویس‌های احتمالی داریم. قدم بعد تعریف API هر سرویس، یعنی operationها و eventهایش است. operation در API به یکی از دو دلیل وجود دارد: بعضی operationها متناظر با system operation هستند و client خارجی و شاید سرویس‌های دیگر آن‌ها را فرا می‌خوانند؛ بعضی دیگر فقط برای همکاری بین سرویس‌ها وجود دارند و تنها سرویس‌های دیگر آن‌ها را صدا می‌زنند.

سرویس event را عمدتاً برای همکاری با بقیه منتشر می‌کند. فصل ۴ توضیح می‌دهد eventها چطور sagaهایی را پیاده می‌کنند که سازگاری دیتا را بین سرویس‌ها حفظ می‌کنند. فصل ۷ هم استفاده از event برای به‌روزرسانی CQRS view و query کارآمد را بررسی می‌کند. اپلیکیشن می‌تواند با event به client خارجی هم اطلاع دهد؛ مثلاً با WebSocket رخداد را به مرورگر برساند.

تعریف API با نگاشت هر system operation به یک سرویس شروع می‌شود. بعد تصمیم می‌گیریم آیا سرویس برای پیاده‌سازی operation باید با بقیه همکاری کند یا نه. اگر لازم بود، API مورد نیاز در سرویس‌های دیگر را تعیین می‌کنیم.

#### واگذاری system operationها به سرویس‌ها

اول باید تصمیم بگیرید کدام سرویس entry point اولیه‌ی درخواست است. خیلی از operationها به‌خوبی به یک سرویس نگاشت می‌شوند، اما گاهی انتخاب روشن نیست. مثلاً `noteUpdatedLocation()` موقعیت پیک را تغییر می‌دهد. از یک طرف چون به پیک مربوط است باید به Courier Service برود؛ از طرف دیگر Delivery Service به موقعیت نیاز دارد. در این مورد واگذاری operation به سرویسی که اطلاعات را لازم دارد انتخاب بهتری است. در موقعیت‌های دیگر شاید واگذاری به سرویسی منطقی باشد که اطلاعات لازم برای رسیدگی را در اختیار دارد.

<!-- source-pdf-page: 92 -->

| سرویس | Operationها |
|---|---|
| Consumer Service | `createConsumer()` |
| Order Service | `createOrder()` |
| Restaurant Service | `findAvailableRestaurants()` |
| Kitchen Service | `acceptOrder()`، `noteOrderReadyForPickup()` |
| Delivery Service | `noteUpdatedLocation()`، `noteDeliveryPickedUp()`، `noteDeliveryDelivered()` |

پس از واگذاری operationها، باید مشخص کنیم سرویس‌ها برای رسیدگی به هر system operation چطور همکاری می‌کنند.

#### تعیین APIهای لازم برای همکاری سرویس‌ها

بعضی system operationها کاملاً در یک سرویس انجام می‌شوند؛ مثلاً Consumer Service به‌تنهایی `createConsumer()` را مدیریت می‌کند. بقیه چند سرویس را دربر می‌گیرند و شاید دیتای مورد نیازشان در چند سرویس پخش باشد. مثلاً Order Service برای بررسی preconditionها و برقرار کردن post-conditionهای `createOrder()` باید این سرویس‌ها را فرا بخواند:

- **Consumer Service:** بررسی کند مشتری می‌تواند سفارش بدهد و اطلاعات پرداختش را بگیرد.
- **Restaurant Service:** اقلام سفارش را validate کند، در محدوده بودن آدرس و زمان تحویل و رعایت حداقل سفارش را بررسی و قیمت اقلام را بگیرد.
- **Kitchen Service:** `Ticket` را بسازد.
- **Accounting Service:** کارت اعتباری مشتری را authorize کند.

به همین ترتیب Kitchen Service برای پیاده‌سازی `acceptOrder()` باید Delivery Service را فرا بخواند تا پیکی برای تحویل زمان‌بندی شود. جدول ۲.۳ APIهای بازنگری‌شده و همکاران هر سرویس را نشان می‌دهد. برای تعریف کامل API باید تک‌تک system operationها و همکاری لازمشان را تحلیل کنید.

<!-- source-pdf-page: 93 -->

| سرویس | Operationها | همکاران |
|---|---|---|
| Consumer Service | `verifyConsumerDetails()` | — |
| Order Service | `createOrder()` | Consumer Service: `verifyConsumerDetails()`؛ Restaurant Service: `verifyOrderDetails()`؛ Kitchen Service: `createTicket()`؛ Accounting Service: `authorizeCard()` |
| Restaurant Service | `findAvailableRestaurants()`، `verifyOrderDetails()` | — |
| Kitchen Service | `createTicket()`، `acceptOrder()`، `noteOrderReadyForPickup()` | Delivery Service: `scheduleDelivery()` |
| Delivery Service | `scheduleDelivery()`، `noteUpdatedLocation()`، `noteDeliveryPickedUp()`، `noteDeliveryDelivered()` | — |
| Accounting Service | `authorizeCard()` | — |

تا اینجا سرویس‌ها و operationهایشان را پیدا کرده‌ایم، اما یادتان باشد این معماری هنوز بسیار انتزاعی است. تکنولوژی مشخص IPC انتخاب نکرده‌ایم و با اینکه واژه‌ی operation نوعی IPC مبتنی بر synchronous request/response را تداعی می‌کند، asynchronous messaging نقش مهمی خواهد داشت. در سراسر کتاب مفاهیم معماری و طراحی مؤثر بر همکاری سرویس‌ها را توضیح می‌دهم.

فصل ۳ تکنولوژی‌های مشخص IPC، از جمله REST برای ارتباط synchronous و asynchronous messaging با message broker را شرح می‌دهد. همچنین اثر ارتباط synchronous بر availability و مفهوم self-contained service را بررسی می‌کند؛ سرویسی که بقیه را synchronous فرا نمی‌خواند. یک راه پیاده‌سازی آن CQRS فصل ۷ است. مثلاً Order Service می‌تواند replicaای از دیتای Restaurant Service نگه دارد تا برای validate کردن سفارش مجبور به فراخوانی synchronous آن نباشد. replica با subscribe کردن به eventهایی که Restaurant Service هنگام تغییر دیتا منتشر می‌کند به‌روز می‌ماند.

فصل ۴ مفهوم saga و استفاده‌اش از asynchronous messaging برای هماهنگی سرویس‌های شرکت‌کننده را معرفی می‌کند. saga علاوه بر به‌روزرسانی قابل‌اعتماد دیتای پراکنده در چند سرویس، راهی برای پیاده‌سازی self-contained service هم هست.

<!-- source-pdf-page: 94 -->

برای مثال توضیح می‌دهم `createOrder()` چطور با saga پیاده می‌شود و Consumer Service، Kitchen Service و Accounting Service را با asynchronous messaging فرا می‌خواند.

فصل ۸ API gateway را توضیح می‌دهد که API را در اختیار clientهای خارجی می‌گذارد. ممکن است gateway به‌جای مسیریابی ساده‌ی query به یک سرویس، آن را با API composition فصل ۷ پیاده کند: منطق gateway دیتای لازم را با فراخوانی چند سرویس جمع و نتیجه‌ها را ترکیب می‌کند. در این حالت system operation به‌جای سرویس به API gateway واگذار می‌شود و سرویس‌ها باید query operationهای مورد نیاز gateway را پیاده کنند.

## جمع‌بندی

- معماری ilities اپلیکیشن، از جمله maintainability، testability و deployability را تعیین می‌کند که مستقیم بر سرعت توسعه اثر دارند.
- معماری میکروسرویس architectural styleای است که maintainability، testability و deployability بالایی به اپلیکیشن می‌دهد.
- سرویس‌ها حول دغدغه‌های کسب‌وکار ــ business capability یا subdomain ــ سازمان می‌یابند، نه دغدغه‌های فنی.
- دو الگوی تجزیه داریم:
  - Decompose by business capability که ریشه در business architecture دارد.
  - Decompose by subdomain که بر مفاهیم DDD بنا شده است.
- می‌توانید با اعمال DDD و تعریف domain model جدا برای هر سرویس، god classهایی را حذف کنید که وابستگی‌های درهم‌تنیده می‌سازند و جلوی تجزیه را می‌گیرند.
