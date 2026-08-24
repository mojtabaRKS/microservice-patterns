# فصل پنج: طراحی منطق کسب‌وکار در معماری میکروسرویس

<!-- source-pdf-page: 176 -->

## در این فصل می‌خوانید

- چطور از الگوهای سازمان‌دهی منطق کسب‌وکار استفاده کنیم: الگوی Transaction Script و الگوی Domain Model
- چطور منطق کسب‌وکار را با الگوی Aggregate در Domain-driven design یا DDD طراحی کنیم
- چطور الگوی Domain Event را در معماری میکروسرویس به کار بگیریم

قلب یک اپلیکیشن سازمانی، منطق کسب‌وکار آن است؛ همان بخشی که قوانین کسب‌وکار را پیاده می‌کند. توسعه‌ی منطق کسب‌وکار پیچیده همیشه چالش‌برانگیز است. منطق کسب‌وکار اپلیکیشن FTGO، به‌خصوص در زمینه‌ی مدیریت سفارش و مدیریت ارسال، قوانین نسبتاً پیچیده‌ای را پیاده می‌کند. مری تیمش را تشویق کرده بود اصول طراحی شیءگرا را به کار بگیرند، چون تجربه‌اش نشان می‌داد این بهترین راه برای پیاده‌سازی منطق کسب‌وکار پیچیده است. بخشی از منطق کسب‌وکار از الگوی proceduralِ Transaction Script استفاده می‌کرد، اما بیشتر منطق کسب‌وکار FTGO در قالب یک domain model شیءگرا پیاده شده بود که با JPA به دیتابیس نگاشت می‌شد.

توسعه‌ی منطق کسب‌وکار پیچیده در معماری میکروسرویس دشوارتر هم می‌شود، چون این منطق میان چند سرویس پخش شده است. باید دو چالش اصلی را حل کنید.

<!-- source-pdf-page: 177 -->

اول اینکه یک domain model معمولی شبکه‌ای درهم‌تنیده از classهای به‌هم‌مرتبط است. در اپلیکیشن مونولیتی این موضوع مشکلی ایجاد نمی‌کند، اما در معماری میکروسرویس که classها میان سرویس‌های مختلف پخش شده‌اند، باید object referenceهایی را که در غیر این صورت از مرز سرویس‌ها عبور می‌کنند حذف کنید. چالش دوم، طراحی منطق کسب‌وکاری است که با محدودیت‌های مدیریت تراکنش در معماری میکروسرویس سازگار باشد. منطق کسب‌وکار می‌تواند داخل هر سرویس از تراکنش ACID استفاده کند، اما همان‌طور که در فصل ۴ گفتیم، برای حفظ سازگاری دیتا میان سرویس‌ها باید الگوی Saga را به کار بگیرد.

خوشبختانه با الگوی Aggregate در DDD می‌توانیم این مسائل را حل کنیم. الگوی Aggregate منطق کسب‌وکار یک سرویس را به‌شکل مجموعه‌ای از aggregateها ساختاربندی می‌کند. aggregate خوشه‌ای از objectهاست که می‌شود با آن‌ها مثل یک واحد رفتار کرد. aggregateها به دو دلیل در توسعه‌ی منطق کسب‌وکار برای معماری میکروسرویس مفیدند:

- aggregateها احتمال عبور object reference از مرز سرویس‌ها را از بین می‌برند، چون reference میان دو aggregate به‌جای object reference، مقدار یک primary key است.
- چون هر تراکنش فقط می‌تواند یک aggregate را بسازد یا به‌روز کند، aggregateها با محدودیت‌های مدل تراکنش در میکروسرویس‌ها سازگارند.

در نتیجه تضمین می‌شود هر تراکنش ACID کاملاً درون یک سرویس قرار بگیرد.

این فصل را با توضیح روش‌های مختلف سازمان‌دهی منطق کسب‌وکار شروع می‌کنم: الگوی Transaction Script و الگوی Domain Model. بعد مفهوم aggregate در DDD را معرفی می‌کنم و توضیح می‌دهم چرا building block خوبی برای منطق کسب‌وکار یک سرویس است. سپس الگوی Domain Event را شرح می‌دهم و می‌گویم چرا انتشار event برای یک سرویس مفید است. فصل را هم با دو نمونه از منطق کسب‌وکار Kitchen Service و Order Service به پایان می‌رسانم.

حالا بیایید الگوهای سازمان‌دهی منطق کسب‌وکار را بررسی کنیم.

## ۵.۱ الگوهای سازمان‌دهی منطق کسب‌وکار

شکل ۵.۱ معماری یک سرویس معمولی را نشان می‌دهد. همان‌طور که در فصل ۲ گفتیم، منطق کسب‌وکار هسته‌ی معماری hexagonal است. adapterهای ورودی و خروجی دور این منطق قرار دارند. adapter ورودی درخواست‌های clientها را مدیریت و منطق کسب‌وکار را فراخوانی می‌کند. adapter خروجی را منطق کسب‌وکار فراخوانی می‌کند و آن adapter هم سرویس‌ها و اپلیکیشن‌های دیگر را فراخوانی می‌کند.

این سرویس از منطق کسب‌وکار و adapterهای زیر تشکیل شده است:

- **REST API adapter:** یک adapter ورودی که REST APIای را پیاده می‌کند که منطق کسب‌وکار را فراخوانی می‌کند.
- **`OrderCommandHandlers`:** یک adapter ورودی که command messageها را از یک message channel مصرف و منطق کسب‌وکار را فراخوانی می‌کند.
- **Database Adapter:** یک adapter خروجی که منطق کسب‌وکار برای دسترسی به دیتابیس آن را فراخوانی می‌کند.
- **Domain Event Publishing Adapter:** یک adapter خروجی که eventها را در message broker منتشر می‌کند.

<!-- source-pdf-page: 178 -->

![شکل ۵.۱](images/chapter-5/figure-5-1.png)

**شکل ۵.۱ — Order Service معماری hexagonal دارد:** این سرویس از منطق کسب‌وکار و یک یا چند adapter تشکیل شده که رابط آن با اپلیکیشن‌های خارجی و سرویس‌های دیگرند.

منطق کسب‌وکار معمولاً پیچیده‌ترین بخش سرویس است. هنگام توسعه‌ی آن باید آگاهانه ساختاری را انتخاب کنید که بیشترین تناسب را با اپلیکیشن‌تان دارد. بالاخره احتمالاً خودتان درماندگی ناشی از نگهداری کد بدساختار شخص دیگری را تجربه کرده‌اید. بیشتر اپلیکیشن‌های سازمانی با زبانی شیءگرا مثل Java نوشته می‌شوند و بنابراین از class و method تشکیل شده‌اند. اما استفاده از زبان شیءگرا تضمین نمی‌کند که منطق کسب‌وکار طراحی شیءگرا داشته باشد. تصمیم اصلی هنگام توسعه‌ی منطق کسب‌وکار این است که رویکردی شیءگرا انتخاب کنید یا procedural. برای سازمان‌دهی منطق کسب‌وکار دو الگوی اصلی وجود دارد:

<!-- source-pdf-page: 179 -->

الگوی proceduralِ Transaction Script و الگوی شیءگرای Domain Model.

### ۵.۱.۱ طراحی منطق کسب‌وکار با الگوی Transaction Script

با اینکه من از طرفداران جدی رویکرد شیءگرا هستم، در بعضی موقعیت‌ها ــ مثلاً هنگام توسعه‌ی منطق کسب‌وکار ساده ــ استفاده از آن زیاده‌روی است. در چنین وضعیتی بهتر است کد procedural بنویسید و از چیزی استفاده کنید که مارتین فاولر در کتاب *Patterns of Enterprise Application Architecture* الگوی Transaction Script نامیده است. به‌جای انجام هرگونه طراحی شیءگرا، برای رسیدگی به هر درخواست از presentation tier یک method به نام transaction script می‌نویسید. همان‌طور که شکل ۵.۲ نشان می‌دهد، یکی از ویژگی‌های مهم این رویکرد آن است که classهای پیاده‌کننده‌ی behavior از classهای نگهدارنده‌ی state جدا هستند.

![شکل ۵.۲](images/chapter-5/figure-5-2.png)

**شکل ۵.۲ — سازمان‌دهی منطق کسب‌وکار به‌شکل transaction script:** در یک طراحی معمولی مبتنی بر transaction script، یک مجموعه class، behavior را پیاده می‌کند و مجموعه‌ای دیگر state را نگه می‌دارد. transaction scriptها در classهایی سازمان‌دهی می‌شوند که معمولاً state ندارند. این scriptها از classهای دیتا استفاده می‌کنند که معمولاً behavior ندارند.

هنگام استفاده از الگوی Transaction Script، scriptها معمولاً در service classها قرار می‌گیرند؛ در این نمونه، در class مربوط به `OrderService`. هر service class برای هر request یا system operation یک method دارد. آن method منطق کسب‌وکار آن درخواست را پیاده می‌کند و با استفاده از objectهای دسترسی به دیتا یا DAOهایی مثل `OrderDao` به دیتابیس دسترسی پیدا می‌کند. objectهای دیتا ــ که در این نمونه class مربوط به `Order` هستند ــ صرفاً دیتا نگه می‌دارند و behavior بسیار کمی دارند یا اصلاً behavior ندارند.

> **Pattern: Transaction Script**
>
> منطق کسب‌وکار را به‌شکل مجموعه‌ای از transaction scriptهای procedural سازمان‌دهی کنید؛ یک script برای هر نوع درخواست.

این سبک طراحی بسیار procedural است و تنها از بخش کوچکی از قابلیت‌های زبان‌های object-oriented programming یا OOP استفاده می‌کند. اگر اپلیکیشن را با C یا زبانی غیرشیءگرا می‌نوشتید، چیزی شبیه همین می‌ساختید. بااین‌حال وقتی طراحی procedural انتخاب مناسبی است، نباید از به‌کارگیری آن خجالت بکشید.

<!-- source-pdf-page: 180 -->

این رویکرد برای منطق کسب‌وکار ساده خوب جواب می‌دهد. عیبش این است که معمولاً راه مناسبی برای پیاده‌سازی منطق کسب‌وکار پیچیده نیست.

### ۵.۱.۲ طراحی منطق کسب‌وکار با الگوی Domain Model

سادگی رویکرد procedural می‌تواند خیلی وسوسه‌کننده باشد. بدون اینکه لازم باشد با دقت به نحوه‌ی سازمان‌دهی classها فکر کنید، کد می‌نویسید. مشکل اینجاست که اگر منطق کسب‌وکار پیچیده شود، ممکن است در نهایت به کدی برسید که نگهداری‌اش کابوس است. در واقع همان‌طور که اپلیکیشن مونولیتی عادت دارد مدام رشد کند، transaction scriptها هم همین مشکل را دارند. در نتیجه، مگر اینکه اپلیکیشن فوق‌العاده ساده‌ای می‌نویسید، باید در برابر وسوسه‌ی نوشتن کد procedural مقاومت کنید و در عوض الگوی Domain Model را به کار بگیرید و یک طراحی شیءگرا بسازید.

> **Pattern: Domain Model**
>
> منطق کسب‌وکار را به‌شکل یک object model متشکل از classهایی سازمان‌دهی کنید که state و behavior دارند.

در طراحی شیءگرا، منطق کسب‌وکار از یک object model، یعنی شبکه‌ای از classهای نسبتاً کوچک، تشکیل می‌شود. این classها معمولاً مستقیماً با مفهوم‌هایی از دامنه‌ی مسئله متناظرند. در چنین طراحی‌ای بعضی classها فقط state یا فقط behavior دارند، اما بسیاری از آن‌ها هر دو را در خود جای می‌دهند و این ویژگی شاخص یک class خوش‌طراحی است. شکل ۵.۳ نمونه‌ای از الگوی Domain Model را نشان می‌دهد.

![شکل ۵.۳](images/chapter-5/figure-5-3.png)

**شکل ۵.۳ — سازمان‌دهی منطق کسب‌وکار به‌شکل domain model:** بخش عمده‌ی منطق کسب‌وکار از classهایی تشکیل شده که هم state دارند و هم behavior.

<!-- source-pdf-page: 181 -->

در اینجا هم مثل الگوی Transaction Script، class مربوط به `OrderService` برای هر request یا system operation یک method دارد. اما هنگام استفاده از الگوی Domain Model، service methodها معمولاً ساده‌اند، چون تقریباً همیشه کار را به domain objectهای persistent می‌سپارند که بخش عمده‌ی منطق کسب‌وکار را در خود دارند. برای نمونه، یک service method ممکن است domain objectای را از دیتابیس load کند و یکی از methodهای آن را فراخوانی کند. در این مثال class مربوط به `Order` هم state دارد و هم behavior. علاوه بر این، state آن private است و فقط به‌شکل غیرمستقیم و از طریق methodهایش می‌توان به آن دسترسی داشت.

استفاده از طراحی شیءگرا چند مزیت دارد. اول اینکه فهم و نگهداری طراحی ساده است. به‌جای یک class بزرگ که همه‌کار می‌کند، چند class کوچک داریم که هرکدام تعداد کمی مسئولیت دارند. classهایی مثل `Account`، `BankingTransaction` و `OverdraftPolicy` هم شباهت زیادی به دنیای واقعی دارند و به همین دلیل نقششان در طراحی راحت‌تر فهمیده می‌شود. دوم اینکه تست طراحی شیءگرای ما ساده‌تر است: هر class را می‌توان و باید مستقل از بقیه تست کرد. در نهایت، توسعه‌دادن طراحی شیءگرا ساده‌تر است، چون می‌تواند از design patternهای شناخته‌شده‌ای مثل Strategy و Template Method استفاده کند که راه‌های توسعه‌ی یک component را بدون تغییر کد آن تعریف می‌کنند.

الگوی Domain Model خوب جواب می‌دهد، اما این رویکرد مشکلاتی هم دارد، به‌خصوص در معماری میکروسرویس. برای حل آن‌ها باید از شکل اصلاح‌شده‌ای از OOD به نام DDD استفاده کنید.

### ۵.۱.۳ درباره‌ی Domain-driven design

DDD که اریک اوانز آن را در کتاب *Domain-Driven Design* شرح داده، شکل اصلاح‌شده‌ای از OOD و رویکردی برای توسعه‌ی منطق کسب‌وکار پیچیده است. در فصل ۲، هنگام بحث درباره‌ی کاربرد subdomainهای DDD برای تجزیه‌ی اپلیکیشن به سرویس‌ها، DDD را معرفی کردم. هنگام استفاده از DDD هر سرویس domain model خودش را دارد و به این ترتیب از مشکلات یک domain model واحد برای کل اپلیکیشن جلوگیری می‌شود. subdomainها و مفهوم مرتبط با آن‌ها، یعنی Bounded Context، دو الگوی استراتژیک DDD هستند.

DDD چند الگوی تاکتیکی هم دارد که building blockهای domain model هستند. هر الگو نقشی را تعریف می‌کند که یک class در domain model بر عهده دارد و ویژگی‌های آن class را مشخص می‌کند. building blockهایی که توسعه‌دهندگان به‌طور گسترده پذیرفته‌اند عبارت‌اند از:

- **Entity:** objectای با هویت persistent. دو entity که attributeهایشان مقادیر یکسانی دارد، همچنان دو object متفاوت‌اند. در اپلیکیشن Java EE، classهایی که با `@Entity` در JPA ذخیره می‌شوند معمولاً entityهای DDD هستند.
- **Value object:** objectای که مجموعه‌ای از valueهاست. دو value object که attributeهایشان مقادیر یکسانی دارد، به‌جای یکدیگر قابل استفاده‌اند. نمونه‌اش class مربوط به `Money` است که از currency و amount تشکیل می‌شود.
- **Factory:** object یا methodای که منطق ساخت object را، وقتی پیچیده‌تر از آن است که مستقیماً در constructor انجام شود، پیاده می‌کند. factory همچنین می‌تواند concrete classهایی را که instantiate می‌شوند پنهان کند.

<!-- source-pdf-page: 182 -->

ممکن است factory به‌شکل static method یک class پیاده‌سازی شود.
- **Repository:** objectای که دسترسی به entityهای persistent را فراهم و سازوکار دسترسی به دیتابیس را encapsulate می‌کند.
- **Service:** objectای که منطق کسب‌وکاری را پیاده می‌کند که جایش در entity یا value object نیست.

خیلی از توسعه‌دهندگان از این building blockها استفاده می‌کنند. frameworkهایی مثل JPA و Spring هم از بعضی‌هایشان پشتیبانی می‌کنند. یک building block دیگر وجود دارد که به‌جز طرفداران سرسخت DDD، بقیه ــ از جمله خود من! ــ عموماً آن را نادیده گرفته‌اند: aggregateها. اتفاقاً aggregateها در توسعه‌ی میکروسرویس مفهوم فوق‌العاده مفیدی‌اند. اول بیایید بعضی از مشکلات ظریف OOD کلاسیک را ببینیم که aggregateها حل می‌کنند.

## ۵.۲ طراحی domain model با الگوی Aggregate در DDD

در طراحی شیءگرای سنتی، domain model مجموعه‌ای از classها و رابطه‌های میان آن‌هاست. classها معمولاً داخل packageها سازمان‌دهی می‌شوند. برای نمونه، شکل ۵.۴ بخشی از domain model اپلیکیشن FTGO را نشان می‌دهد. این یک domain model معمولی است که از شبکه‌ای از classهای به‌هم‌مرتبط تشکیل شده است.

![شکل ۵.۴](images/chapter-5/figure-5-4.png)

**شکل ۵.۴ — domain model سنتی شبکه‌ای از classهای به‌هم‌مرتبط است:** این مدل مرزهای business objectهایی مثل `Consumer` و `Order` را صریحاً مشخص نمی‌کند.

این نمونه چند class متناظر با business objectها دارد: `Consumer`، `Order`، `Restaurant` و `Courier`. اما جالب اینجاست که در این نوع domain model سنتی، مرز صریح هیچ‌یک از business objectها مشخص نیست. مثلاً معلوم نمی‌کند

<!-- source-pdf-page: 183 -->

کدام classها بخشی از business object مربوط به `Order` هستند. نبود چنین مرزهایی گاهی اوقات، به‌خصوص در معماری میکروسرویس، مشکل‌ساز می‌شود.

این بخش را با نمونه‌ای از مشکلی شروع می‌کنم که نبود مرزهای صریح ایجاد می‌کند. بعد مفهوم aggregate و مرزهای صریح آن را توضیح می‌دهم. سپس سراغ قواعدی می‌روم که aggregateها باید رعایت کنند و می‌گویم چرا این قواعد aggregate را برای معماری میکروسرویس مناسب می‌کنند. بعد توضیح می‌دهم چطور مرزهای aggregateها را با دقت انتخاب کنید و چرا این موضوع مهم است. در پایان هم طراحی منطق کسب‌وکار با aggregateها را بررسی می‌کنم. اول ببینیم مرزهای مبهم چه مشکلاتی ایجاد می‌کنند.

### ۵.۲.۱ مشکل مرزهای مبهم

فرض کنید می‌خواهید operationای مثل load یا delete را روی business object مربوط به `Order` انجام دهید. این دقیقاً یعنی چه؟ محدوده‌ی operation کجاست؟ قطعاً object مربوط به `Order` را load یا delete می‌کنید، اما در واقع `Order` چیزی بیشتر از خود object مربوط به `Order` است. order line itemها، payment information و موارد دیگر هم وجود دارند. شکل ۵.۴ تعیین مرزهای domain object را به تشخیص خود توسعه‌دهنده واگذار می‌کند.

نبود مرزهای صریح، علاوه بر ابهام مفهومی، هنگام به‌روزرسانی business object هم مشکل ایجاد می‌کند. یک business object معمولی invariantهایی دارد؛ قوانین کسب‌وکاری که باید همیشه برقرار باشند. مثلاً `Order` یک حداقل مبلغ سفارش دارد. اپلیکیشن FTGO باید مطمئن شود هیچ تلاشی برای به‌روزرسانی سفارش، invariantی مثل حداقل مبلغ سفارش را نقض نمی‌کند. چالش این است که برای enforce کردن invariantها باید منطق کسب‌وکار را با دقت طراحی کنید.

برای نمونه، ببینیم وقتی چند consumer با همکاری هم سفارشی را می‌سازند، چطور می‌توانیم مطمئن شویم حداقل مبلغ سفارش رعایت می‌شود. دو consumer به نام سم و مری با هم روی یک سفارش کار می‌کنند و هم‌زمان به این نتیجه می‌رسند که مبلغ سفارش از بودجه‌شان بیشتر است. سم تعداد سمبوسه‌ها را کم می‌کند و مری تعداد نان‌ها را. از دید اپلیکیشن، هر دو consumer سفارش و line itemهایش را از دیتابیس دریافت می‌کنند. سپس هرکدام یک line item را به‌روزرسانی می‌کند تا هزینه‌ی سفارش کاهش پیدا کند. از دید هر consumer، حداقل مبلغ سفارش همچنان رعایت شده است. دنباله‌ی database transactionها چنین است:

```text
Consumer - Mary                              Consumer - Sam

BEGIN TXN                                    BEGIN TXN

  SELECT ORDER_TOTAL FROM ORDER                SELECT ORDER_TOTAL FROM ORDER
    WHERE ORDER ID = X                           WHERE ORDER ID = X

  SELECT * FROM ORDER_LINE_ITEM                SELECT * FROM ORDER_LINE_ITEM
    WHERE ORDER_ID = X                           WHERE ORDER_ID = X
  ...                                          ...
END TXN                                      END TXN

Verify minimum is met
```

<!-- source-pdf-page: 184 -->

```text
BEGIN TXN

  UPDATE ORDER_LINE_ITEM
    SET VERSION=..., QUANTITY=...
  WHERE VERSION = <loaded version>
    AND ID = ...

END TXN
                                                Verify minimum is met

                                                BEGIN TXN

                                                  UPDATE ORDER_LINE_ITEM
                                                    SET VERSION=..., QUANTITY=...
                                                  WHERE VERSION = <loaded version>
                                                    AND ID = ...

                                                END TXN
```

هر consumer یک line item را با دنباله‌ای از دو تراکنش تغییر می‌دهد. تراکنش اول سفارش و line itemهای آن را load می‌کند. UI پیش از اجرای تراکنش دوم بررسی می‌کند که حداقل مبلغ سفارش رعایت شده باشد. تراکنش دوم با یک بررسی optimistic offline locking، مقدار line item را به‌روز می‌کند؛ این بررسی مطمئن می‌شود order line از زمان load شدن در تراکنش اول تغییری نکرده است.

در این سناریو، سم مجموع سفارش را به‌اندازه‌ی `$X` و مری آن را به‌اندازه‌ی `$Y` کاهش می‌دهد. در نتیجه `Order` دیگر معتبر نیست، با اینکه اپلیکیشن پس از به‌روزرسانی هر consumer بررسی کرده بود که حداقل مبلغ سفارش همچنان رعایت می‌شود. همان‌طور که می‌بینید، به‌روزرسانی مستقیم بخشی از business object می‌تواند باعث نقض قوانین کسب‌وکار شود. aggregateهای DDD برای حل همین مشکل ساخته شده‌اند.

### ۵.۲.۲ aggregateها مرزهای صریح دارند

aggregate خوشه‌ای از domain objectها درون یک مرز است که می‌شود با آن مثل یک واحد رفتار کرد. aggregate از یک root entity و احتمالاً یک یا چند entity و value object دیگر تشکیل می‌شود. بسیاری از business objectها به‌شکل aggregate مدل می‌شوند. مثلاً در فصل ۲ با تحلیل اسم‌هایی که در requirementها و صحبت‌های domain expertها به کار رفته بود، یک domain model اولیه ساختیم. بسیاری از این اسم‌ها مثل `Order`، `Consumer` و `Restaurant` aggregate هستند.

> **Pattern: Aggregate**
>
> یک domain model را به‌شکل مجموعه‌ای از aggregateها سازمان‌دهی کنید که هرکدام graphی از objectها هستند و می‌شود با آن‌ها مثل یک واحد رفتار کرد.

شکل ۵.۵ aggregate مربوط به `Order` و مرز آن را نشان می‌دهد. یک aggregate مربوط به `Order` از یک entity به نام `Order`، یک یا چند value object به نام `OrderLineItem` و value objectهای دیگری مثل delivery `Address` و `PaymentInformation` تشکیل می‌شود.

<!-- source-pdf-page: 185 -->

![شکل ۵.۵](images/chapter-5/figure-5-5.png)

**شکل ۵.۵ — ساختاربندی domain model به‌شکل مجموعه‌ای از aggregateها، مرزها را صریح می‌کند.**

aggregateها domain model را به بخش‌هایی تقسیم می‌کنند که فهم جداگانه‌ی هرکدام آسان‌تر است. همچنین محدوده‌ی operationهایی مثل load، update و delete را روشن می‌کنند. این operationها به‌جای بخشی از aggregate، روی کل آن عمل می‌کنند. aggregate اغلب به‌طور کامل از دیتابیس load می‌شود و به این ترتیب پیچیدگی‌های lazy loading به وجود نمی‌آید. delete کردن aggregate هم تمام objectهای آن را از دیتابیس حذف می‌کند.

#### aggregateها مرز سازگاری‌اند

به‌روزرسانی کل aggregate به‌جای بخش‌های آن، مشکل‌های سازگاری مثل نمونه‌ی قبلی را حل می‌کند. update operationها روی aggregate root فراخوانی می‌شوند و root هم invariantها را enforce می‌کند. هم‌زمانی نیز با lock کردن aggregate root ــ مثلاً با version number یا lock در سطح دیتابیس ــ مدیریت می‌شود. برای نمونه، به‌جای به‌روزرسانی مستقیم مقدار line itemها، client باید methodای را روی root مربوط به aggregate `Order` فراخوانی کند؛ این method invariantهایی مثل حداقل مبلغ سفارش را enforce می‌کند. البته این رویکرد لزوماً به معنی به‌روزرسانی کل aggregate در دیتابیس نیست. اپلیکیشن ممکن است فقط rowهای متناظر با object مربوط به `Order` و `OrderLineItem` به‌روزشده را update کند.

#### شناسایی aggregateها کلیدی است

در DDD، یکی از بخش‌های اصلی طراحی domain model شناسایی aggregateها، مرزهایشان و rootهایشان است. جزئیات ساختار داخلی aggregateها در اولویت دوم قرار دارد. بااین‌حال مزیت aggregateها بسیار فراتر از modular کردن domain model است، چون aggregateها باید قواعد مشخصی را رعایت کنند.

### ۵.۲.۳ قواعد aggregate

DDD از aggregateها می‌خواهد مجموعه‌ای از قواعد را رعایت کنند. این قواعد مطمئن می‌شوند aggregate واحدی self-contained است که می‌تواند invariantهای خودش را enforce کند. بیایید هرکدام را بررسی کنیم.

<!-- source-pdf-page: 186 -->

#### قاعده‌ی اول: فقط به aggregate root ارجاع دهید

نمونه‌ی قبلی خطرهای به‌روزرسانی مستقیم `OrderLineItem`ها را نشان داد. هدف قاعده‌ی اول aggregate حذف همین مشکل است. طبق این قاعده، root entity باید تنها بخش aggregate باشد که classهای بیرون از aggregate می‌توانند به آن ارجاع دهند. client فقط با فراخوانی یک method روی aggregate root می‌تواند aggregate را به‌روز کند.

مثلاً سرویس با استفاده از repository، aggregate را از دیتابیس load می‌کند و reference مربوط به aggregate root را به دست می‌آورد. سپس با فراخوانی یک method روی aggregate root، آن را به‌روز می‌کند. این قاعده تضمین می‌کند aggregate بتواند invariant خودش را enforce کند.

#### قاعده‌ی دوم: reference میان aggregateها باید از primary key استفاده کند

قاعده‌ی دیگر این است که aggregateها به‌جای object reference، با identity ــ مثلاً primary key ــ به یکدیگر ارجاع دهند. برای نمونه، همان‌طور که شکل ۵.۶ نشان می‌دهد، `Order` به‌جای reference به object مربوط به `Consumer`، با `consumerId` به آن ارجاع می‌دهد. به همین شکل، `Order` با `restaurantId` به `Restaurant` ارجاع می‌دهد.

![شکل ۵.۶](images/chapter-5/figure-5-6.png)

**شکل ۵.۶ — reference میان aggregateها با primary key است، نه object reference:** aggregate مربوط به `Order` شناسه‌های aggregateهای `Consumer` و `Restaurant` را در خود دارد. objectهای درون هر aggregate به یکدیگر reference دارند.

این رویکرد با object modeling سنتی خیلی فرق دارد؛ در آنجا foreign key در domain model یک design smell محسوب می‌شود. این رویکرد چند مزیت دارد. استفاده از identity به‌جای object reference باعث می‌شود aggregateها loosely coupled باشند. مرز میان aggregateها را به‌وضوح تعریف می‌کند و از به‌روزرسانی تصادفی aggregate دیگر جلوگیری می‌کند. همچنین اگر aggregate بخشی از سرویس دیگری باشد، دیگر با مشکل object referenceهایی که از مرز سرویس عبور می‌کنند مواجه نمی‌شویم.

این رویکرد persistence را هم ساده‌تر می‌کند، چون aggregate واحد storage است. ذخیره‌سازی aggregateها در دیتابیس NoSQLای مثل MongoDB آسان‌تر می‌شود. همچنین

<!-- source-pdf-page: 187 -->

نیاز به transparent lazy loading و مشکلات مرتبط با آن از بین می‌رود. scale کردن دیتابیس از طریق sharding aggregateها هم نسبتاً سرراست است.

#### قاعده‌ی سوم: هر تراکنش فقط یک aggregate را می‌سازد یا به‌روز می‌کند

قاعده‌ی دیگری که aggregateها باید رعایت کنند این است که هر تراکنش فقط می‌تواند یک aggregate را بسازد یا به‌روز کند. سال‌ها پیش که اولین بار این قاعده را خواندم، اصلاً برایم منطقی نبود! آن زمان اپلیکیشن‌های مونولیتی سنتی با RDBMS می‌ساختم و تراکنش‌ها می‌توانستند چند aggregate را به‌روز کنند. امروز این محدودیت کاملاً مناسب معماری میکروسرویس است، چون تضمین می‌کند تراکنش داخل یک سرویس باقی بماند. این محدودیت با مدل تراکنش محدود بیشتر دیتابیس‌های NoSQL هم سازگار است.

این قاعده پیاده‌سازی operationهایی را که باید چند aggregate را بسازند یا به‌روز کنند پیچیده‌تر می‌کند. اما Sagaها که در فصل ۴ شرح دادیم دقیقاً برای حل همین مشکل طراحی شده‌اند. هر گام Saga دقیقاً یک aggregate را می‌سازد یا به‌روز می‌کند. شکل ۵.۷ نحوه‌ی کار را نشان می‌دهد.

![شکل ۵.۷](images/chapter-5/figure-5-7.png)

**شکل ۵.۷ — هر تراکنش فقط می‌تواند یک aggregate را بسازد یا به‌روز کند، بنابراین اپلیکیشن برای به‌روزرسانی چند aggregate از Saga استفاده می‌کند:** هر گام Saga یک aggregate را می‌سازد یا به‌روز می‌کند.

در این نمونه، Saga از سه تراکنش تشکیل شده است. تراکنش اول aggregate مربوط به `X` را در سرویس A به‌روز می‌کند. دو تراکنش دیگر هر دو در سرویس B هستند. یکی aggregate مربوط به `X` و دیگری aggregate مربوط به `Y` را به‌روز می‌کند.

یک روش جایگزین برای حفظ سازگاری میان چند aggregate درون یک سرویس، تقلب کردن و به‌روزرسانی چند aggregate در یک تراکنش است. مثلاً سرویس B می‌تواند aggregateهای `Y` و `Z` را در یک تراکنش به‌روز کند. این کار فقط وقتی ممکن است که از دیتابیسی مثل RDBMS با مدل تراکنش غنی استفاده کنید. اگر دیتابیس NoSQL شما فقط تراکنش‌های ساده دارد، هیچ گزینه‌ای جز Saga ندارید.

یا واقعاً ندارید؟ معلوم می‌شود مرز aggregateها روی سنگ حک نشده است. هنگام توسعه‌ی domain model، خودتان محل قرارگیری مرزها را انتخاب می‌کنید. اما درست مثل یک قدرت استعمارگر قرن بیستمی که مرزهای ملی را ترسیم می‌کند، باید محتاط باشید.

<!-- source-pdf-page: 188 -->

### ۵.۲.۴ granularity در aggregate

هنگام توسعه‌ی domain model، یکی از تصمیم‌های اصلی این است که هر aggregate چقدر بزرگ باشد. از یک طرف بهتر است aggregateها کوچک باشند. چون updateهای هر aggregate به‌صورت serial اجرا می‌شوند، aggregateهای ریزدانه‌تر تعداد درخواست‌های هم‌زمان قابل رسیدگی توسط اپلیکیشن را افزایش و scalability را بهبود می‌دهند. تجربه‌ی کاربری هم بهتر می‌شود، چون احتمال اینکه دو کاربر بخواهند updateهای متعارضی روی یک aggregate انجام دهند کاهش پیدا می‌کند. از طرف دیگر، چون aggregate محدوده‌ی تراکنش است، شاید لازم باشد برای atomic کردن یک update مشخص، aggregate بزرگ‌تری تعریف کنید.

مثلاً پیش‌تر گفتیم در domain model اپلیکیشن FTGO، `Order` و `Consumer` دو aggregate جدا هستند. طراحی جایگزین این است که `Order` را بخشی از aggregate مربوط به `Consumer` در نظر بگیریم. شکل ۵.۸ این طراحی جایگزین را نشان می‌دهد.

![شکل ۵.۸](images/chapter-5/figure-5-8.png)

**شکل ۵.۸ — در یک طراحی جایگزین، aggregate مربوط به `Customer` شامل classهای `Customer` و `Order` است:** این طراحی به اپلیکیشن اجازه می‌دهد یک `Consumer` و یک یا چند `Order` آن را به‌شکل atomic به‌روز کند.

مزیت aggregate بزرگ‌تر `Consumer` این است که اپلیکیشن می‌تواند یک `Consumer` و یک یا چند `Order` آن را به‌شکل atomic به‌روز کند. عیب این رویکرد کاهش scalability است. تراکنش‌هایی که سفارش‌های متفاوت یک مشتری را به‌روز می‌کنند باید به‌صورت serial اجرا شوند. به همین شکل، اگر دو کاربر بخواهند سفارش‌های متفاوت یک مشتری را ویرایش کنند، با هم conflict پیدا می‌کنند.

عیب دیگر این رویکرد در معماری میکروسرویس این است که مانعی برای decomposition ایجاد می‌کند. مثلاً منطق کسب‌وکار `Order`ها و `Consumer`ها باید در یک سرویس قرار بگیرد و این سرویس بزرگ‌تر می‌شود. به‌خاطر این مشکلات، بهتر است aggregateها را تا حد امکان ریزدانه تعریف کنید.

<!-- source-pdf-page: 189 -->

### ۵.۲.۵ طراحی منطق کسب‌وکار با aggregateها

در یک (میکرو)سرویس معمولی، بخش عمده‌ی منطق کسب‌وکار از aggregateها تشکیل می‌شود. باقی منطق کسب‌وکار در domain serviceها و Sagaها قرار می‌گیرد. Sagaها برای enforce کردن سازگاری دیتا، دنباله‌ای از local transactionها را orchestrate می‌کنند. serviceها نقطه‌ی ورود به منطق کسب‌وکارند و adapterهای ورودی آن‌ها را فراخوانی می‌کنند. هر service با استفاده از repository، aggregateها را از دیتابیس دریافت می‌کند یا در دیتابیس ذخیره می‌کند. هر repository را یک adapter خروجی پیاده می‌کند که به دیتابیس دسترسی دارد. شکل ۵.۹ طراحی مبتنی بر aggregate منطق کسب‌وکار Order Service را نشان می‌دهد.

![شکل ۵.۹](images/chapter-5/figure-5-9.png)

**شکل ۵.۹ — طراحی مبتنی بر aggregate برای منطق کسب‌وکار Order Service**

منطق کسب‌وکار از aggregate مربوط به `Order`، service class مربوط به `OrderService`، `OrderRepository` و یک یا چند Saga تشکیل شده است. `OrderService` برای ذخیره و load کردن `Order`ها، `OrderRepository` را فراخوانی می‌کند. برای درخواست‌های ساده‌ای که local سرویس هستند،

<!-- source-pdf-page: 190 -->

service یک aggregate مربوط به `Order` را به‌روز می‌کند. اگر درخواست update چند سرویس را در بر بگیرد، `OrderService` همان‌طور که در فصل ۴ گفتیم یک Saga هم می‌سازد.

به‌زودی کد را بررسی می‌کنیم، اما قبل از آن بیایید مفهومی را ببینیم که ارتباط نزدیکی با aggregateها دارد: domain event.

## ۵.۳ انتشار domain eventها

فرهنگ لغت Merriam-Webster برای واژه‌ی [event](https://www.merriam-webster.com/dictionary/event) چند تعریف آورده است، از جمله:

1. چیزی که اتفاق می‌افتد
2. رخدادی قابل توجه
3. مناسبت یا فعالیتی اجتماعی
4. رخدادی پزشکیِ نامطلوب یا آسیب‌زا، مثل حمله‌ی قلبی یا یک cardiac event دیگر

در زمینه‌ی DDD، domain event چیزی است که برای یک aggregate اتفاق افتاده است. این event با یک class در domain model نمایش داده می‌شود و معمولاً نشان‌دهنده‌ی تغییر state است. مثلاً aggregate مربوط به `Order` در اپلیکیشن FTGO را در نظر بگیرید. eventهای تغییردهنده‌ی state آن شامل Order Created، Order Cancelled، Order Shipped و موارد دیگرند. اگر consumerهایی به این تغییرها علاقه‌مند باشند، aggregate مربوط به `Order` ممکن است در هر state transition یکی از این eventها را منتشر کند.

> **Pattern: Domain Event**
>
> هرگاه aggregate ساخته می‌شود یا تغییر مهم دیگری را پشت سر می‌گذارد، یک domain event منتشر می‌کند.

### ۵.۳.۱ چرا change event منتشر کنیم؟

domain eventها مفیدند، چون طرف‌های دیگر ــ کاربران، اپلیکیشن‌های دیگر یا componentهای دیگر همان اپلیکیشن ــ اغلب می‌خواهند از تغییر state یک aggregate باخبر شوند. چند نمونه از این سناریوها عبارت‌اند از:

- حفظ سازگاری دیتا میان سرویس‌ها با Sagaهای مبتنی بر choreography که در فصل ۴ توضیح دادیم.
- اطلاع دادن تغییر دیتای منبع به سرویسی که یک replica را نگهداری می‌کند. این رویکرد Command Query Responsibility Segregation یا CQRS نام دارد و در فصل ۷ شرح داده می‌شود.
- اطلاع دادن به اپلیکیشنی دیگر از طریق webhook ثبت‌شده یا message broker برای آغاز گام بعدی یک فرایند کسب‌وکار.
- اطلاع دادن به component دیگری از همان اپلیکیشن، مثلاً برای فرستادن یک WebSocket message به browser کاربر یا به‌روزرسانی یک text database مثل Elasticsearch.
- ارسال اعلان‌هایی مثل پیامک یا ایمیل به کاربران برای اطلاع دادن اینکه سفارششان ارسال شده، نسخه‌ی دارویی‌شان آماده‌ی تحویل است یا پروازشان تأخیر دارد.

<!-- source-pdf-page: 191 -->

- پایش domain eventها برای اطمینان از اینکه اپلیکیشن درست رفتار می‌کند.
- تحلیل eventها برای مدل‌سازی رفتار کاربر.

در همه‌ی این سناریوها، trigger اعلان تغییر state یک aggregate در دیتابیس اپلیکیشن است.

### ۵.۳.۲ domain event چیست؟

domain event یک class است که نام آن با فعل past participle ساخته می‌شود. propertyهایی دارد که event را به‌شکلی معنادار بیان می‌کنند. هر property یا یک primitive value است یا یک value object. مثلاً class مربوط به event `OrderCreated` یک property به نام `orderId` دارد.

domain event معمولاً metadataهایی مثل شناسه‌ی event و timestamp هم دارد. ممکن است هویت کاربری را که تغییر را ایجاد کرده نیز داشته باشد، چون این اطلاعات برای auditing مفید است. metadata می‌تواند بخشی از event object باشد و شاید در superclass تعریف شود. راه دیگر این است که metadata مربوط به event در envelope objectای قرار بگیرد که event object را wrap می‌کند. شناسه‌ی aggregate منتشرکننده‌ی event هم ممکن است به‌جای یک property صریح در event، بخشی از envelope باشد.

event مربوط به `OrderCreated` نمونه‌ای از domain event است. این event هیچ fieldای ندارد، چون شناسه‌ی `Order` بخشی از event envelope است. listing زیر classهای `OrderCreated` و `DomainEventEnvelope` را نشان می‌دهد.

**Listing ۵.۱ — event مربوط به `OrderCreated` و class مربوط به `DomainEventEnvelope`**

```java
interface DomainEvent {}

interface OrderDomainEvent extends DomainEvent {}

class OrderCreated implements OrderDomainEvent {}

class DomainEventEnvelope<T extends DomainEvent> {
  private String aggregateType;
  private Object aggregateId;
  private T event;
  ...
}
```

interface مربوط به `DomainEvent` یک marker interface است که مشخص می‌کند یک class، domain event است. `OrderDomainEvent` هم marker interface مربوط به eventهایی مثل `OrderCreated` است که aggregate مربوط به `Order` منتشرشان می‌کند. `DomainEventEnvelope` کلاسی است که metadata مربوط به event و خود event object را در بر می‌گیرد. این یک generic class است که با نوع domain event پارامتری می‌شود.

### ۵.۳.۳ غنی‌سازی event

فرض کنید event consumerای می‌نویسید که eventهای `Order` را processing می‌کند. class مربوط به `OrderCreated` که پیش‌تر دیدیم، ماهیت آنچه اتفاق افتاده را ثبت می‌کند. اما event consumer شما ممکن است هنگام processing یک event از نوع `OrderCreated` به جزئیات سفارش نیاز داشته باشد.

<!-- source-pdf-page: 192 -->

یک گزینه این است که consumer آن اطلاعات را از Order Service دریافت کند. عیب query گرفتن event consumer از سرویس برای دریافت aggregate، overhead یک service request است.

رویکرد جایگزینی که event enrichment نام دارد این است که eventها اطلاعات مورد نیاز consumerها را در خود داشته باشند. این کار event consumerها را ساده می‌کند، چون دیگر لازم نیست دیتا را از سرویس منتشرکننده‌ی event درخواست کنند. در event مربوط به `OrderCreated`، aggregate مربوط به `Order` می‌تواند با افزودن جزئیات سفارش، event را غنی کند. listing زیر event غنی‌شده را نشان می‌دهد.

**Listing ۵.۲ — event غنی‌شده‌ی `OrderCreated`**

```java
class OrderCreated implements OrderEvent {
  private List<OrderLineItem> lineItems;
  private DeliveryInformation deliveryInformation;
  private PaymentInformation paymentInformation;
  private long restaurantId;
  private String restaurantName;
  ...
}
```

چون این نسخه از event مربوط به `OrderCreated` جزئیات سفارش را در خود دارد، event consumerای مثل Order History Service که در فصل ۷ بررسی می‌کنیم، دیگر هنگام processing این event لازم نیست دیتا را دریافت کند.

غنی‌سازی event با اینکه consumerها را ساده می‌کند، ممکن است پایداری event classها را کاهش دهد. شاید هر بار که requirementهای consumerها تغییر می‌کند، event class هم نیاز به تغییر داشته باشد. این موضوع maintainability را کاهش می‌دهد، چون چنین تغییری ممکن است بخش‌های متعددی از اپلیکیشن را تحت تأثیر قرار دهد. راضی کردن همه‌ی consumerها هم شاید تلاشی بی‌حاصل باشد. خوشبختانه در خیلی از موقعیت‌ها نسبتاً واضح است چه propertyهایی باید در event قرار بگیرند.

حالا که مبانی domain eventها را بررسی کردیم، ببینیم چطور باید آن‌ها را کشف کنیم.

### ۵.۳.۴ شناسایی domain eventها

برای شناسایی domain event چند strategy مختلف وجود دارد. requirementها اغلب سناریوهایی را شرح می‌دهند که به اعلان نیاز دارند. ممکن است عبارتی شبیه «وقتی X اتفاق افتاد، Y را انجام بده» در requirementها باشد. مثلاً یکی از requirementهای اپلیکیشن FTGO این است: «وقتی `Order` ثبت شد، برای consumer ایمیل بفرست.» requirement مربوط به یک اعلان، نشانه‌ی وجود یک domain event است.

رویکرد دیگری که روزبه‌روز محبوب‌تر می‌شود event storming است. event storming قالب workshopای event-centric برای فهم یک دامنه‌ی پیچیده است. در این روش domain expertها را با تعداد زیادی sticky note در اتاقی جمع می‌کنید و سطح بسیار بزرگی ــ whiteboard یا رول کاغذ ــ برای چسباندن noteها در اختیارشان می‌گذارید. نتیجه‌ی event storming یک domain model مبتنی بر event است که از aggregateها و eventها تشکیل می‌شود.

<!-- source-pdf-page: 193 -->

event storming سه گام اصلی دارد:

1. **brainstorm کردن eventها:** از domain expertها بخواهید درباره‌ی domain eventها brainstorm کنند. domain eventها با sticky noteهای نارنجی نمایش داده می‌شوند و روی یک timeline تقریبی بر سطح مدل‌سازی چیده می‌شوند.
2. **شناسایی triggerهای event:** از domain expertها بخواهید trigger هر event را شناسایی کنند. trigger یکی از موارد زیر است:
   - action کاربر که به‌شکل command روی sticky note آبی نمایش داده می‌شود؛
   - سیستم خارجی که با sticky note بنفش نمایش داده می‌شود؛
   - domain event دیگر؛
   - گذر زمان.
3. **شناسایی aggregateها:** از domain expertها بخواهید aggregateای را شناسایی کنند که هر command را مصرف و event متناظر را منتشر می‌کند. aggregateها با sticky note زرد نمایش داده می‌شوند.

شکل ۵.۱۰ نتیجه‌ی یک workshop مربوط به event storming را نشان می‌دهد. شرکت‌کنندگان فقط در چند ساعت تعداد زیادی domain event، command و aggregate شناسایی کردند. این شروع خوبی برای فرایند ساخت domain model بود.

![شکل ۵.۱۰](images/chapter-5/figure-5-10.png)

**شکل ۵.۱۰ — نتیجه‌ی workshop مربوط به event storming که چند ساعت طول کشید:** sticky noteها شامل eventهایی هستند که در امتداد timeline قرار گرفته‌اند، commandهایی که actionهای کاربر را نشان می‌دهند و aggregateهایی که در پاسخ به command، event منتشر می‌کنند.

event storming تکنیک مفیدی برای ساخت سریع domain model است.

حالا که مبانی domain eventها را بررسی کردیم، بیایید سازوکار تولید و انتشارشان را ببینیم.

<!-- source-pdf-page: 194 -->

### ۵.۳.۵ تولید و انتشار domain eventها

ارتباط از طریق domain event نوعی asynchronous messaging است که در فصل ۳ بررسی کردیم. اما قبل از اینکه منطق کسب‌وکار بتواند domain eventها را در message broker منتشر کند، ابتدا باید آن‌ها را بسازد. ببینیم این کار چطور انجام می‌شود.

#### تولید domain eventها

از نظر مفهومی، aggregateها domain eventها را منتشر می‌کنند. aggregate می‌داند state آن چه زمانی تغییر کرده و در نتیجه می‌داند کدام event را باید منتشر کند. aggregate می‌تواند مستقیماً messaging API را فراخوانی کند. عیب این رویکرد آن است که چون aggregateها نمی‌توانند از dependency injection استفاده کنند، messaging API باید به‌شکل method argument میان بخش‌های مختلف دست‌به‌دست شود. این کار concernهای infrastructure را با منطق کسب‌وکار درهم می‌آمیزد که به‌شدت نامطلوب است.

رویکرد بهتر این است که مسئولیت را میان aggregate و service یا class مشابهی که آن را فراخوانی می‌کند تقسیم کنیم. serviceها می‌توانند با dependency injection یک reference به messaging API بگیرند و eventها را به‌سادگی منتشر کنند. aggregate هرگاه state آن تغییر کند eventها را تولید می‌کند و آن‌ها را به service برمی‌گرداند. aggregate می‌تواند eventها را به چند روش مختلف به service برگرداند. یک گزینه این است که مقدار بازگشتی method مربوط به aggregate شامل فهرستی از eventها باشد. مثلاً listing زیر نشان می‌دهد method مربوط به `accept()` در aggregate `Ticket` چطور می‌تواند یک `TicketAcceptedEvent` به caller برگرداند.

**Listing ۵.۳ — method مربوط به `accept()` در aggregate `Ticket`**

```java
public class Ticket {

  public List<DomainEvent> accept(ZonedDateTime readyBy) {
    ...
    this.acceptTime = ZonedDateTime.now();
    this.readyBy = readyBy;
    return singletonList(new TicketAcceptedEvent(readyBy));
  }
}
```

service، method مربوط به aggregate root را فراخوانی و بعد eventها را منتشر می‌کند. برای نمونه، listing زیر نشان می‌دهد `KitchenService` چطور `Ticket.accept()` را فراخوانی و eventها را منتشر می‌کند.

**Listing ۵.۴ — `KitchenService`، متد `Ticket.accept()` را فراخوانی می‌کند**

```java
public class KitchenService {

  @Autowired
  private TicketRepository ticketRepository;

  @Autowired
  private DomainEventPublisher domainEventPublisher;
```

<!-- source-pdf-page: 195 -->

```java
  public void accept(long ticketId, ZonedDateTime readyBy) {
    Ticket ticket =
        ticketRepository.findById(ticketId)
          .orElseThrow(() ->
              new TicketNotFoundException(ticketId));
    List<DomainEvent> events = ticket.accept(readyBy);
    domainEventPublisher.publish(Ticket.class, orderId, events);
  }
}
```

method مربوط به `accept()` ابتدا `TicketRepository` را فراخوانی می‌کند تا `Ticket` را از دیتابیس load کند. سپس با فراخوانی `accept()`، `Ticket` را به‌روز می‌کند. بعد `KitchenService` با فراخوانی `DomainEventPublisher.publish()` که کمی بعد توضیح می‌دهیم، eventهای برگشتی از `Ticket` را منتشر می‌کند.

این رویکرد بسیار ساده است. methodهایی که در حالت عادی return type آن‌ها `void` بود، حالا `List<Event>` برمی‌گردانند. تنها عیب احتمالی این است که return type مربوط به methodهای non-void پیچیده‌تر می‌شود. آن‌ها باید objectای برگردانند که هم مقدار بازگشتی اصلی و هم `List<Event>` را در خود دارد. به‌زودی نمونه‌ای از چنین methodای می‌بینید.

گزینه‌ی دیگر این است که aggregate root، eventها را در یک field جمع کند. سپس service آن‌ها را دریافت و منتشر می‌کند. مثلاً listing زیر نسخه‌ای از class مربوط به `Ticket` را نشان می‌دهد که به این شکل کار می‌کند.

**Listing ۵.۵ — `Ticket` از superclassای ارث‌بری می‌کند که domain eventها را ثبت می‌کند**

```java
public class Ticket extends AbstractAggregateRoot {

  public void accept(ZonedDateTime readyBy) {
    ...
    this.acceptTime = ZonedDateTime.now();
    this.readyBy = readyBy;
    registerDomainEvent(new TicketAcceptedEvent(readyBy));
  }
}
```

`Ticket` از `AbstractAggregateRoot` ارث‌بری می‌کند که methodای به نام `registerDomainEvent()` برای ثبت event تعریف کرده است. service برای دریافت این eventها `AbstractAggregateRoot.getDomainEvents()` را فراخوانی می‌کند.

من گزینه‌ی اول را ترجیح می‌دهم: method، eventها را به service برگرداند. اما جمع کردن eventها در aggregate root هم گزینه‌ی مناسبی است. در واقع Spring Data Ingalls سازوکاری را پیاده می‌کند که eventها را به‌طور خودکار در Spring `ApplicationContext` منتشر می‌کند. عیب اصلی این است که برای کاهش تکرار کد، aggregate rootها باید از superclassای مثل `AbstractAggregateRoot` ارث‌بری کنند و این شاید با نیاز به ارث‌بری از superclass دیگری conflict داشته باشد. مسئله‌ی دیگر این است که methodهای aggregate root به‌سادگی می‌توانند `registerDomainEvent()` را فراخوانی کنند، اما این کار برای methodهای classهای دیگر داخل aggregate دشوار است. به احتمال زیاد آن‌ها باید به شکلی eventها را به aggregate root منتقل کنند.

<!-- source-pdf-page: 196 -->

#### چطور domain eventها را قابل اعتماد منتشر کنیم؟

فصل ۳ توضیح داد چطور messageها را به‌عنوان بخشی از یک local database transaction به‌شکلی قابل اعتماد بفرستیم. domain eventها هم تفاوتی ندارند. service باید برای انتشار eventها از transactional messaging استفاده کند تا تضمین شود eventها به‌عنوان بخشی از همان تراکنشی منتشر می‌شوند که aggregate را در دیتابیس به‌روز می‌کند. framework مربوط به Eventuate Tram که در فصل ۳ شرح دادیم، چنین سازوکاری را پیاده می‌کند. این framework در همان تراکنش ACIDای که دیتابیس را به‌روز می‌کند، eventها را در جدول `OUTBOX` insert می‌کند. پس از commit شدن تراکنش، eventهای insertشده در `OUTBOX` در message broker منتشر می‌شوند.

framework مربوط به Tram، interfaceای به نام `DomainEventPublisher` فراهم می‌کند که در listing زیر آمده است. این interface چند method با نام `publish()` و overloadهای متفاوت تعریف می‌کند که نوع و شناسه‌ی aggregate و همچنین فهرستی از domain eventها را به‌عنوان parameter می‌گیرند.

**Listing ۵.۶ — interface مربوط به `DomainEventPublisher` در framework مربوط به Eventuate Tram**

```java
public interface DomainEventPublisher {
  void publish(String aggregateType, Object aggregateId,
      List<DomainEvent> domainEvents);
}
```

این interface برای انتشار transactional آن eventها از interface مربوط به `MessageProducer` در framework مربوط به Eventuate Tram استفاده می‌کند.

service می‌تواند مستقیماً `DomainEventPublisher` را فراخوانی کند. اما یکی از عیب‌های این کار آن است که تضمین نمی‌کند service فقط eventهای معتبر را منتشر کند. مثلاً `KitchenService` باید فقط eventهایی را منتشر کند که `TicketDomainEvent` را implement می‌کنند؛ همان marker interface مربوط به eventهای aggregate `Ticket`. گزینه‌ی بهتر این است که serviceها subclassای از `AbstractAggregateDomainEventPublisher` را پیاده کنند که در listing ۵.۷ می‌بینید. `AbstractAggregateDomainEventPublisher` یک abstract class است که interfaceای type-safe برای انتشار domain eventها فراهم می‌کند. این generic class دو type parameter دارد: `A` که نوع aggregate است و `E` که نوع marker interface مربوط به domain eventهاست. service با فراخوانی method مربوط به `publish()`، eventها را منتشر می‌کند. این method دو parameter دارد: aggregateای از نوع `A` و فهرستی از eventهای نوع `E`.

**Listing ۵.۷ — superclass انتزاعیِ domain event publisherهای type-safe**

```java
public abstract class AbstractAggregateDomainEventPublisher<
    A, E extends DomainEvent> {
  private Function<A, Object> idSupplier;
  private DomainEventPublisher eventPublisher;
  private Class<A> aggregateType;

  protected AbstractAggregateDomainEventPublisher(
      DomainEventPublisher eventPublisher,
      Class<A> aggregateType,
      Function<A, Object> idSupplier) {
    this.eventPublisher = eventPublisher;
    this.aggregateType = aggregateType;
```

<!-- source-pdf-page: 197 -->

```java
    this.idSupplier = idSupplier;
  }

  public void publish(A aggregate, List<E> events) {
    eventPublisher.publish(aggregateType, idSupplier.apply(aggregate),
        (List<DomainEvent>) events);
  }
}
```

method مربوط به `publish()` شناسه‌ی aggregate را دریافت و `DomainEventPublisher.publish()` را فراخوانی می‌کند. listing زیر `TicketDomainEventPublisher` را نشان می‌دهد که domain eventهای aggregate `Ticket` را منتشر می‌کند.

**Listing ۵.۸ — interfaceای type-safe برای انتشار domain eventهای aggregateهای `Ticket`**

```java
public class TicketDomainEventPublisher extends
    AbstractAggregateDomainEventPublisher<Ticket, TicketDomainEvent> {

  public TicketDomainEventPublisher(DomainEventPublisher eventPublisher) {
    super(eventPublisher, Ticket.class, Ticket::getId);
  }
}
```

این class فقط eventهایی را منتشر می‌کند که subclassای از `TicketDomainEvent` باشند.

حالا که نحوه‌ی انتشار domain eventها را دیدیم، بیایید نحوه‌ی مصرفشان را بررسی کنیم.

### ۵.۳.۶ مصرف domain eventها

domain eventها در نهایت به‌شکل message در message brokerای مثل Apache Kafka منتشر می‌شوند. consumer می‌تواند مستقیماً از client API مربوط به broker استفاده کند. اما استفاده از API سطح بالاتری مثل `DomainEventDispatcher` در framework مربوط به Eventuate Tram که در فصل ۳ شرح دادیم راحت‌تر است. `DomainEventDispatcher` هر domain event را به handle method مناسب dispatch می‌کند. listing ۵.۹ نمونه‌ای از یک event handler class را نشان می‌دهد. `KitchenServiceEventConsumer` هرگاه منوی رستورانی به‌روزرسانی شود، در eventهای منتشرشده توسط Restaurant Service subscribe می‌کند. این class مسئول به‌روز نگه داشتن replicaی دیتا در Kitchen Service است.

**Listing ۵.۹ — dispatch کردن eventها به event handler methodها**

```java
public class KitchenServiceEventConsumer {
  @Autowired
  private RestaurantService restaurantService;

  public DomainEventHandlers domainEventHandlers() {
    return DomainEventHandlersBuilder
        .forAggregateType(
          "net.chrisrichardson.ftgo.restaurantservice.Restaurant")
        .onEvent(RestaurantMenuRevised.class, this::reviseMenu)
```

<!-- source-pdf-page: 198 -->

```java
        .build();
  }

  public void reviseMenu(DomainEventEnvelope<RestaurantMenuRevised> de) {
    long id = Long.parseLong(de.getAggregateId());
    RestaurantMenu revisedMenu = de.getEvent().getRevisedMenu();
    restaurantService.reviseMenu(id, revisedMenu);
  }
}
```

method مربوط به `reviseMenu()`، eventهای `RestaurantMenuRevised` را handle می‌کند. این method، `restaurantService.reviseMenu()` را فراخوانی می‌کند که منوی رستوران را به‌روز می‌کند. آن method فهرستی از domain eventها را برمی‌گرداند و event handler آن‌ها را منتشر می‌کند.

حالا که aggregateها و domain eventها را بررسی کردیم، وقت آن است نمونه‌هایی از منطق کسب‌وکار پیاده‌شده با aggregateها را ببینیم.

## ۵.۴ منطق کسب‌وکار Kitchen Service

نمونه‌ی اول Kitchen Service است که به رستوران اجازه می‌دهد سفارش‌هایش را مدیریت کند. دو aggregate اصلی این سرویس `Restaurant` و `Ticket` هستند. aggregate مربوط به `Restaurant` منو و ساعات کاری رستوران را می‌شناسد و می‌تواند سفارش‌ها را اعتبارسنجی کند. `Ticket` سفارشی را نمایش می‌دهد که رستوران باید برای تحویل گرفتن courier آماده کند. شکل ۵.۱۱ این aggregateها، بخش‌های کلیدی دیگر منطق کسب‌وکار سرویس و adapterهای آن را نشان می‌دهد.

علاوه بر aggregateها، بخش‌های اصلی دیگر منطق کسب‌وکار Kitchen Service عبارت‌اند از `KitchenService`، `TicketRepository` و `RestaurantRepository`. `KitchenService` نقطه‌ی ورود به منطق کسب‌وکار است و methodهایی برای ساخت و به‌روزرسانی aggregateهای `Restaurant` و `Ticket` تعریف می‌کند. `TicketRepository` و `RestaurantRepository` هم به‌ترتیب methodهایی برای persist کردن `Ticket`ها و `Restaurant`ها تعریف می‌کنند.

Kitchen Service سه adapter ورودی دارد:

- **REST API:** همان REST APIای که UI مورد استفاده‌ی کارکنان رستوران آن را فراخوانی می‌کند. این API برای ساخت و به‌روزرسانی `Ticket`ها، `KitchenService` را فراخوانی می‌کند.
- **`KitchenServiceCommandHandler`:** API مبتنی بر asynchronous request/response که Sagaها آن را فراخوانی می‌کنند. این API برای ساخت و به‌روزرسانی `Ticket`ها، `KitchenService` را فراخوانی می‌کند.
- **`KitchenServiceEventConsumer`:** در eventهای منتشرشده توسط Restaurant Service subscribe می‌کند و برای ساخت و به‌روزرسانی `Restaurant`ها، `KitchenService` را فراخوانی می‌کند.

این سرویس دو adapter خروجی هم دارد:

- **DB adapter:** interfaceهای `TicketRepository` و `RestaurantRepository` را پیاده می‌کند و به دیتابیس دسترسی دارد.
- **`DomainEventPublishingAdapter`:** interface مربوط به `DomainEventPublisher` را پیاده و domain eventهای `Ticket` را منتشر می‌کند.

<!-- source-pdf-page: 199 -->

![شکل ۵.۱۱](images/chapter-5/figure-5-11.png)

**شکل ۵.۱۱ — طراحی Kitchen Service**

بیایید طراحی `KitchenService` را دقیق‌تر بررسی کنیم و از aggregate مربوط به `Ticket` شروع کنیم.

### ۵.۴.۱ aggregate مربوط به Ticket

`Ticket` یکی از aggregateهای Kitchen Service است. همان‌طور که در فصل ۲ هنگام صحبت درباره‌ی Bounded Context گفتیم، این aggregate نمای رستوران از یک سفارش را نمایش می‌دهد. اطلاعات consumer مثل هویت او، اطلاعات ارسال یا جزئیات پرداخت در آن قرار ندارد. تمرکز این aggregate بر این است که آشپزخانه‌ی رستوران بتواند `Order` را برای تحویل گرفتن courier آماده کند. علاوه بر این، `KitchenService` برای این aggregate شناسه‌ی unique تولید نمی‌کند و به‌جای آن از شناسه‌ای استفاده می‌کند که `OrderService` در اختیارش می‌گذارد.

اول ساختار این class را می‌بینیم و بعد methodهایش را بررسی می‌کنیم.

<!-- source-pdf-page: 200 -->

#### ساختار class مربوط به Ticket

listing زیر بخشی از کد این class را نشان می‌دهد. class مربوط به `Ticket` شبیه یک domain class سنتی است. تفاوت اصلی این است که reference به aggregateهای دیگر با primary key انجام می‌شود.

**Listing ۵.۱۰ — بخشی از class مربوط به `Ticket` که یک entity در JPA است**

```java
@Entity(table="tickets")
public class Ticket {

  @Id
  private Long id;
  private TicketState state;
  private Long restaurantId;

  @ElementCollection
  @CollectionTable(name="ticket_line_items")
  private List<TicketLineItem> lineItems;

  private ZonedDateTime readyBy;
  private ZonedDateTime acceptTime;
  private ZonedDateTime preparingTime;
  private ZonedDateTime pickedUpTime;
  private ZonedDateTime readyForPickupTime;
  ...
}
```

این class با JPA persist و به جدول `TICKETS` نگاشت می‌شود. field مربوط به `restaurantId` به‌جای object reference به `Restaurant`، از نوع `Long` است. field مربوط به `readyBy` زمان تخمینی آماده شدن سفارش برای تحویل را نگه می‌دارد. class مربوط به `Ticket` چند field برای ثبت تاریخچه‌ی سفارش دارد، از جمله `acceptTime`، `preparingTime` و `pickupTime`. حالا methodهای این class را بررسی کنیم.

#### behavior مربوط به aggregate Ticket

aggregate مربوط به `Ticket` چند method تعریف می‌کند. همان‌طور که پیش‌تر دیدید، یک static method به نام `create()` دارد؛ factory methodای که `Ticket` را می‌سازد. چند method دیگر هم هنگام به‌روزرسانی state سفارش توسط رستوران فراخوانی می‌شوند:

- **`accept()`:** رستوران سفارش را پذیرفته است.
- **`preparing()`:** رستوران آماده‌سازی سفارش را شروع کرده است؛ یعنی سفارش دیگر قابل تغییر یا لغو نیست.
- **`readyForPickup()`:** حالا می‌توان سفارش را تحویل گرفت.

listing بعدی بعضی از methodهای آن را نشان می‌دهد.

<!-- source-pdf-page: 201 -->

**Listing ۵.۱۱ — بعضی از methodهای `Ticket`**

```java
public class Ticket {

  public static ResultWithAggregateEvents<Ticket, TicketDomainEvent>
      create(Long id, TicketDetails details) {
    return new ResultWithAggregateEvents<>(new Ticket(id, details), new
        TicketCreatedEvent(id, details));
  }

  public List<TicketPreparationStartedEvent> preparing() {
    switch (state) {
      case ACCEPTED:
        this.state = TicketState.PREPARING;
        this.preparingTime = ZonedDateTime.now();
        return singletonList(new TicketPreparationStartedEvent());
      default:
        throw new UnsupportedStateTransitionException(state);
    }
  }

  public List<TicketDomainEvent> cancel() {
    switch (state) {
      case CREATED:
      case ACCEPTED:
        this.state = TicketState.CANCELLED;
        return singletonList(new TicketCancelled());
      case READY_FOR_PICKUP:
        throw new TicketCannotBeCancelledException();
      default:
        throw new UnsupportedStateTransitionException(state);
    }
  }
}
```

method مربوط به `create()` یک `Ticket` می‌سازد. method مربوط به `preparing()` وقتی فراخوانی می‌شود که رستوران آماده‌سازی سفارش را شروع می‌کند. این method، state سفارش را به `PREPARING` تغییر می‌دهد، زمان را ثبت می‌کند و eventای منتشر می‌کند. method مربوط به `cancel()` وقتی فراخوانی می‌شود که کاربر می‌خواهد سفارشی را لغو کند. اگر لغو مجاز باشد، این method state سفارش را تغییر می‌دهد و eventای برمی‌گرداند؛ در غیر این صورت exception پرتاب می‌کند. این methodها هم در پاسخ به درخواست‌های REST API و هم در پاسخ به eventها و command messageها فراخوانی می‌شوند. حالا classهایی را ببینیم که methodهای aggregate را فراخوانی می‌کنند.

#### domain service مربوط به KitchenService

adapterهای ورودی سرویس، `KitchenService` را فراخوانی می‌کنند. این class methodهای مختلفی برای تغییر state سفارش تعریف می‌کند، از جمله `accept()`، `reject()`، `preparing()` و چند method دیگر. هر method، aggregate مشخص‌شده را load می‌کند، method متناظر را روی aggregate root فراخوانی می‌کند و هر domain event تولیدشده را منتشر می‌کند. listing بعدی method مربوط به `accept()` را نشان می‌دهد.

<!-- source-pdf-page: 202 -->

**Listing ۵.۱۲ — method مربوط به `accept()` در service، `Ticket` را به‌روز می‌کند**

```java
public class KitchenService {

  @Autowired
  private TicketRepository ticketRepository;

  @Autowired
  private TicketDomainEventPublisher domainEventPublisher;

  public void accept(long ticketId, ZonedDateTime readyBy) {
    Ticket ticket =
        ticketRepository.findById(ticketId)
          .orElseThrow(() ->
              new TicketNotFoundException(ticketId));
    List<TicketDomainEvent> events = ticket.accept(readyBy);
    domainEventPublisher.publish(ticket, events);
  }
}
```

method مربوط به `accept()` زمانی فراخوانی می‌شود که رستوران سفارش تازه‌ای را می‌پذیرد. این method دو parameter دارد:

- **`orderId`:** شناسه‌ی سفارشی که باید پذیرفته شود.
- **`readyBy`:** زمان تخمینی آماده شدن سفارش برای تحویل.

این method، aggregate مربوط به `Ticket` را دریافت می‌کند و `accept()` آن را فراخوانی می‌کند. سپس همه‌ی eventهای تولیدشده را منتشر می‌کند.

حالا classای را بررسی کنیم که commandهای asynchronous را handle می‌کند.

#### class مربوط به KitchenServiceCommandHandler

class مربوط به `KitchenServiceCommandHandler` یک adapter است که مسئولیت handle کردن command messageهای ارسال‌شده توسط Sagaهای مختلف Order Service را بر عهده دارد. این class برای هر command یک handler method تعریف می‌کند که برای ساخت یا به‌روزرسانی `Ticket`، `KitchenService` را فراخوانی می‌کند. listing زیر بخشی از این class را نشان می‌دهد.

**Listing ۵.۱۳ — handle کردن command messageهایی که Sagaها می‌فرستند**

```java
public class KitchenServiceCommandHandler {

  @Autowired
  private KitchenService kitchenService;

  public CommandHandlers commandHandlers() {
    return CommandHandlersBuilder
        .fromChannel("orderService")
        .onMessage(CreateTicket.class, this::createTicket)
        .onMessage(ConfirmCreateTicket.class,
            this::confirmCreateTicket)
```

<!-- source-pdf-page: 203 -->

```java
        .onMessage(CancelCreateTicket.class,
            this::cancelCreateTicket)
        .build();
  }

  private Message createTicket(CommandMessage<CreateTicket> cm) {
    CreateTicket command = cm.getCommand();
    long restaurantId = command.getRestaurantId();
    Long ticketId = command.getOrderId();
    TicketDetails ticketDetails = command.getTicketDetails();

    try {
      Ticket ticket =
          kitchenService.createTicket(restaurantId,
              ticketId, ticketDetails);
      CreateTicketReply reply =
          new CreateTicketReply(ticket.getId());
      return withSuccess(reply);
    } catch (RestaurantDetailsVerificationException e) {
      return withFailure();
    }
  }

  private Message confirmCreateTicket(
      CommandMessage<ConfirmCreateTicket> cm) {
    Long ticketId = cm.getCommand().getTicketId();
    kitchenService.confirmCreateTicket(ticketId);
    return withSuccess();
  }

  ...
}
```

همه‌ی command handler methodها `KitchenService` را فراخوانی می‌کنند و در پاسخ، success reply یا failure reply می‌فرستند.

حالا که منطق کسب‌وکار یک سرویس نسبتاً ساده را دیدید، سراغ نمونه‌ای پیچیده‌تر می‌رویم: Order Service.

## ۵.۵ منطق کسب‌وکار Order Service

همان‌طور که در فصل‌های قبل گفتیم، Order Service برای ساخت، به‌روزرسانی و لغو سفارش‌ها API فراهم می‌کند. consumer اصلی‌ترین فراخواننده‌ی این API است. شکل ۵.۱۲ طراحی سطح بالای سرویس را نشان می‌دهد. aggregate مربوط به `Order`، aggregate مرکزی Order Service است. اما aggregate دیگری به نام `Restaurant` هم وجود دارد که replicaی ناقصی از دیتای متعلق به Restaurant Service است. این aggregate به Order Service امکان می‌دهد line itemهای یک `Order` را اعتبارسنجی و قیمت‌گذاری کند.

منطق کسب‌وکار علاوه بر aggregateهای `Order` و `Restaurant` از `OrderService`، `OrderRepository`، `RestaurantRepository` و Sagaهای مختلفی مثل `CreateOrderSaga` فصل ۴ تشکیل شده است. `OrderService` نقطه‌ی ورود اصلی به منطق کسب‌وکار است و methodهایی برای ساخت و به‌روزرسانی `Order`ها

<!-- source-pdf-page: 204 -->

![شکل ۵.۱۲](images/chapter-5/figure-5-12.png)

**شکل ۵.۱۲ — طراحی Order Service:** این سرویس برای مدیریت سفارش‌ها REST API دارد و از طریق چند message channel با سرویس‌های دیگر message و event ردوبدل می‌کند.

و `Restaurant`ها تعریف می‌کند. `OrderRepository` methodهایی برای persist کردن `Order`ها تعریف می‌کند و `RestaurantRepository` هم methodهایی برای persist کردن `Restaurant`ها دارد. Order Service چند adapter ورودی دارد:

- **REST API:** همان REST APIای که UI مورد استفاده‌ی consumerها آن را فراخوانی می‌کند. این API برای ساخت و به‌روزرسانی `Order`ها، `OrderService` را فراخوانی می‌کند.

<!-- source-pdf-page: 205 -->

- **`OrderEventConsumer`:** در eventهای منتشرشده توسط Restaurant Service subscribe می‌کند و برای ساخت و به‌روزرسانی replicaی `Restaurant`ها، `OrderService` را فراخوانی می‌کند.
- **`OrderCommandHandlers`:** API مبتنی بر asynchronous request/response که Sagaها آن را فراخوانی می‌کنند. این API برای به‌روزرسانی `Order`ها، `OrderService` را فراخوانی می‌کند.
- **`SagaReplyAdapter`:** در reply channelهای Saga subscribe و Sagaها را فراخوانی می‌کند.

این سرویس چند adapter خروجی هم دارد:

- **DB adapter:** interface مربوط به `OrderRepository` را پیاده و به دیتابیس Order Service دسترسی پیدا می‌کند.
- **`DomainEventPublishingAdapter`:** interface مربوط به `DomainEventPublisher` را پیاده و domain eventهای `Order` را منتشر می‌کند.
- **`OutboundCommandMessageAdapter`:** interface مربوط به `CommandPublisher` را پیاده و برای participantهای Saga، command message می‌فرستد.

اول aggregate مربوط به `Order` را دقیق‌تر بررسی می‌کنیم و بعد سراغ `OrderService` می‌رویم.

### ۵.۵.۱ aggregate مربوط به Order

aggregate مربوط به `Order` سفارشی را نمایش می‌دهد که یک consumer ثبت کرده است. ابتدا ساختار aggregate `Order` و سپس methodهایش را بررسی می‌کنیم.

#### ساختار aggregate مربوط به Order

شکل ۵.۱۳ ساختار aggregate مربوط به `Order` را نشان می‌دهد. class مربوط به `Order`، root این aggregate است. aggregate مربوط به `Order` همچنین از value objectهایی مثل `OrderLineItem`، `DeliveryInfo` و `PaymentInfo` تشکیل شده است.

![شکل ۵.۱۳](images/chapter-5/figure-5-13.png)

**شکل ۵.۱۳ — طراحی aggregate مربوط به `Order`:** این aggregate از aggregate root مربوط به `Order` و value objectهای مختلف تشکیل شده است.

<!-- source-pdf-page: 206 -->

class مربوط به `Order` مجموعه‌ای از `OrderLineItem`ها دارد. چون `Consumer` و `Restaurant` مربوط به `Order`، aggregateهای دیگری هستند، `Order` با مقدار primary key به آن‌ها ارجاع می‌دهد. class مربوط به `Order` یک `DeliveryInfo` دارد که آدرس و زمان دلخواه ارسال را نگه می‌دارد و یک `PaymentInfo` که اطلاعات پرداخت را ذخیره می‌کند. listing زیر کد را نشان می‌دهد.

**Listing ۵.۱۴ — class مربوط به `Order` و fieldهایش**

```java
@Entity
@Table(name="orders")
@Access(AccessType.FIELD)
public class Order {

  @Id
  @GeneratedValue
  private Long id;

  @Version
  private Long version;

  private OrderState state;
  private Long consumerId;
  private Long restaurantId;

  @Embedded
  private OrderLineItems orderLineItems;

  @Embedded
  private DeliveryInformation deliveryInformation;

  @Embedded
  private PaymentInformation paymentInformation;

  @Embedded
  private Money orderMinimum;
```

این class با JPA persist و به جدول `ORDERS` نگاشت می‌شود. field مربوط به `id` همان primary key است. field مربوط به `version` برای optimistic locking استفاده می‌شود. state یک `Order` با enumeration مربوط به `OrderState` نمایش داده می‌شود. fieldهای `DeliveryInformation` و `PaymentInformation` با annotation مربوط به `@Embedded` نگاشت و به‌شکل columnهای جدول `ORDERS` ذخیره می‌شوند. field مربوط به `orderLineItems` یک embedded object است که order line itemها را در خود دارد. aggregate مربوط به `Order` فقط از fieldها تشکیل نشده؛ منطق کسب‌وکاری هم پیاده می‌کند که می‌شود آن را با state machine توصیف کرد. بیایید این state machine را ببینیم.

#### state machine مربوط به aggregate Order

Order Service برای ساخت یا به‌روزرسانی سفارش باید با استفاده از Sagaها با سرویس‌های دیگر همکاری کند. `OrderService` یا گام اول Saga، methodای از `Order` را فراخوانی می‌کند که امکان انجام operation را بررسی می‌کند و state مربوط به `Order` را به یک pending state تغییر می‌دهد. pending state همان‌طور که در فصل ۴ گفتیم، نمونه‌ای از

<!-- source-pdf-page: 207 -->

semantic lock countermeasure است که کمک می‌کند Sagaها از یکدیگر isolation داشته باشند. در نهایت، بعد از اینکه Saga سرویس‌های participant را فراخوانی کرد، `Order` را به‌روز می‌کند تا نتیجه را بازتاب دهد. مثلاً همان‌طور که در فصل ۴ گفتیم، Create Order Saga چند سرویس participant دارد، از جمله Consumer Service، Accounting Service و Kitchen Service. `OrderService` ابتدا یک `Order` در state مربوط به `APPROVAL_PENDING` می‌سازد و بعد state آن را به `APPROVED` یا `REJECTED` تغییر می‌دهد. behavior یک `Order` را می‌توان با state machine شکل ۵.۱۴ مدل کرد.

![شکل ۵.۱۴](images/chapter-5/figure-5-14.png)

**شکل ۵.۱۴ — بخشی از مدل state machine مربوط به aggregate `Order`**

به همین شکل، operationهای دیگر Order Service مثل `revise()` و `cancel()` ابتدا `Order` را به یک pending state می‌برند و با Saga بررسی می‌کنند که آیا operation قابل انجام است یا نه. سپس وقتی Saga امکان انجام operation را تأیید کرد، `Order` را به state دیگری transition می‌دهند که نتیجه‌ی موفق operation را بازتاب می‌دهد. اگر verification مربوط به operation دچار failure شود، `Order` به state قبلی برمی‌گردد. مثلاً operation مربوط به `cancel()` ابتدا `Order` را به state مربوط به `CANCEL_PENDING` می‌برد. اگر سفارش قابل لغو باشد، Cancel Order Saga، state مربوط به `Order` را به `CANCELLED` تغییر می‌دهد. در غیر این صورت، اگر operation مربوط به `cancel()` مثلاً به‌دلیل دیر شدن زمان لغو رد شود، `Order` دوباره به state مربوط به `APPROVED` برمی‌گردد.

حالا ببینیم aggregate مربوط به `Order` این state machine را چطور پیاده می‌کند.

#### methodهای aggregate مربوط به Order

class مربوط به `Order` چند گروه method دارد که هرکدام با یک Saga متناظرند. در هر گروه، یک method در شروع Saga و methodهای دیگر در پایان آن فراخوانی می‌شوند. ابتدا منطق کسب‌وکاری را بررسی می‌کنیم که `Order` را می‌سازد و سپس سراغ نحوه‌ی به‌روزرسانی آن می‌رویم. listing زیر methodهایی از `Order` را نشان می‌دهد که در فرایند ساخت `Order` فراخوانی می‌شوند.

<!-- source-pdf-page: 208 -->

**Listing ۵.۱۵ — methodهایی که هنگام ساخت سفارش فراخوانی می‌شوند**

```java
public class Order { ...

  public static ResultWithDomainEvents<Order, OrderDomainEvent>
      createOrder(long consumerId, Restaurant restaurant,
          List<OrderLineItem> orderLineItems) {
    Order order = new Order(consumerId, restaurant.getId(), orderLineItems);
    List<OrderDomainEvent> events = singletonList(new OrderCreatedEvent(
        new OrderDetails(consumerId, restaurant.getId(), orderLineItems,
            order.getOrderTotal()),
        restaurant.getName()));
    return new ResultWithDomainEvents<>(order, events);
  }

  public Order(OrderDetails orderDetails) {
    this.orderLineItems = new OrderLineItems(orderDetails.getLineItems());
    this.orderMinimum = orderDetails.getOrderMinimum();
    this.state = APPROVAL_PENDING;
  }
  ...

  public List<DomainEvent> noteApproved() {
    switch (state) {
      case APPROVAL_PENDING:
        this.state = APPROVED;
        return singletonList(new OrderAuthorized());
      ...
      default:
        throw new UnsupportedStateTransitionException(state);
    }
  }

  public List<DomainEvent> noteRejected() {
    switch (state) {
      case APPROVAL_PENDING:
        this.state = REJECTED;
        return singletonList(new OrderRejected());
      ...
      default:
        throw new UnsupportedStateTransitionException(state);
    }
  }
}
```

method مربوط به `createOrder()` یک static factory method است که `Order` را می‌سازد و یک `OrderCreatedEvent` منتشر می‌کند. `OrderCreatedEvent` با جزئیات `Order` غنی شده است، از جمله line itemها، مبلغ کل، شناسه‌ی رستوران و نام رستوران. فصل ۷ توضیح می‌دهد Order History Service چطور از eventهای `Order`، از جمله `OrderCreatedEvent`، برای نگهداری replicaی `Order`ها استفاده می‌کند که به‌سادگی می‌توان از آن query گرفت.

<!-- source-pdf-page: 209 -->

state اولیه‌ی `Order` برابر `APPROVAL_PENDING` است. وقتی `CreateOrderSaga` تمام شود، یکی از methodهای `noteApproved()` یا `noteRejected()` را فراخوانی می‌کند. method مربوط به `noteApproved()` زمانی فراخوانی می‌شود که کارت اعتباری consumer با موفقیت authorize شده باشد. method مربوط به `noteRejected()` وقتی فراخوانی می‌شود که یکی از سرویس‌ها سفارش را رد کند یا authorization دچار failure شود. همان‌طور که می‌بینید، state مربوط به aggregate `Order`، behavior بیشتر methodهایش را تعیین می‌کند. این aggregate هم مثل aggregate مربوط به `Ticket`، event منتشر می‌کند.

class مربوط به `Order` علاوه بر `createOrder()` چند update method هم تعریف می‌کند. مثلاً Revise Order Saga ابتدا با فراخوانی method مربوط به `revise()` سفارشی را اصلاح می‌کند و بعد، وقتی تأیید شد این اصلاح قابل انجام است، method مربوط به `confirmRevised()` را فراخوانی می‌کند. listing زیر این methodها را نشان می‌دهد.

**Listing ۵.۱۶ — methodهای `Order` برای اصلاح یک `Order`**

```java
class Order ...

  public List<OrderDomainEvent> revise(OrderRevision orderRevision) {
    switch (state) {
      case APPROVED:
        LineItemQuantityChange change =
            orderLineItems.lineItemQuantityChange(orderRevision);
        if (change.newOrderTotal.isGreaterThanOrEqual(orderMinimum)) {
          throw new OrderMinimumNotMetException();
        }
        this.state = REVISION_PENDING;
        return singletonList(new OrderRevisionProposed(orderRevision,
            change.currentOrderTotal, change.newOrderTotal));

      default:
        throw new UnsupportedStateTransitionException(state);
    }
  }

  public List<OrderDomainEvent> confirmRevision(OrderRevision orderRevision) {
    switch (state) {
      case REVISION_PENDING:
        LineItemQuantityChange licd =
            orderLineItems.lineItemQuantityChange(orderRevision);

        orderRevision
            .getDeliveryInformation()
            .ifPresent(newDi -> this.deliveryInformation = newDi);

        if (!orderRevision.getRevisedLineItemQuantities().isEmpty()) {
          orderLineItems.updateLineItems(orderRevision);
        }

        this.state = APPROVED;
        return singletonList(new OrderRevised(orderRevision,
            licd.currentOrderTotal, licd.newOrderTotal));
```

<!-- source-pdf-page: 210 -->

```java
      default:
        throw new UnsupportedStateTransitionException(state);
    }
  }
}
```

method مربوط به `revise()` برای آغاز اصلاح یک سفارش فراخوانی می‌شود. این method در کنار کارهای دیگر، بررسی می‌کند که سفارش اصلاح‌شده حداقل مبلغ سفارش را نقض نکند و state سفارش را به `REVISION_PENDING` تغییر می‌دهد. بعد از اینکه Revise Order Saga با موفقیت Kitchen Service و Accounting Service را به‌روز کرد، برای تکمیل اصلاح، `confirmRevision()` را فراخوانی می‌کند.

این methodها را `OrderService` فراخوانی می‌کند. بیایید این class را بررسی کنیم.

### ۵.۵.۲ class مربوط به OrderService

class مربوط به `OrderService`، methodهایی برای ساخت و به‌روزرسانی `Order`ها تعریف می‌کند. این class نقطه‌ی ورود اصلی به منطق کسب‌وکار است و adapterهای ورودی مختلفی مثل REST API آن را فراخوانی می‌کنند. بیشتر methodهایش برای orchestrate کردن ساخت و به‌روزرسانی aggregateهای `Order` یک Saga می‌سازند. در نتیجه این service از class مربوط به `KitchenService` که پیش‌تر بررسی کردیم پیچیده‌تر است. listing زیر بخشی از این class را نشان می‌دهد. dependencyهای مختلفی از جمله `OrderRepository`، `OrderDomainEventPublisher` و چند saga manager به `OrderService` inject می‌شوند. این class چند method از جمله `createOrder()` و `reviseOrder()` تعریف می‌کند.

**Listing ۵.۱۷ — class مربوط به `OrderService` برای ساخت و مدیریت سفارش‌ها method دارد**

```java
@Transactional
public class OrderService {

  @Autowired
  private OrderRepository orderRepository;

  @Autowired
  private SagaManager<CreateOrderSagaState, CreateOrderSagaState>
      createOrderSagaManager;

  @Autowired
  private SagaManager<ReviseOrderSagaState, ReviseOrderSagaData>
      reviseOrderSagaManagement;

  @Autowired
  private OrderDomainEventPublisher orderAggregateEventPublisher;

  public Order createOrder(OrderDetails orderDetails) {

    Restaurant restaurant = restaurantRepository.findById(restaurantId)
        .orElseThrow(() ->
            new RestaurantNotFoundException(restaurantId));
```

<!-- source-pdf-page: 211 -->

```java
    List<OrderLineItem> orderLineItems =
        makeOrderLineItems(lineItems, restaurant);

    ResultWithDomainEvents<Order, OrderDomainEvent> orderAndEvents =
        Order.createOrder(consumerId, restaurant, orderLineItems);

    Order order = orderAndEvents.result;
    orderRepository.save(order);

    orderAggregateEventPublisher.publish(order, orderAndEvents.events);

    OrderDetails orderDetails =
        new OrderDetails(consumerId, restaurantId, orderLineItems,
            order.getOrderTotal());
    CreateOrderSagaState data = new CreateOrderSagaState(order.getId(),
        orderDetails);

    createOrderSagaManager.create(data, Order.class, order.getId());

    return order;
  }

  public Order reviseOrder(Long orderId, Long expectedVersion,
      OrderRevision orderRevision) {
    public Order reviseOrder(long orderId, OrderRevision orderRevision) {
      Order order = orderRepository.findById(orderId)
          .orElseThrow(() -> new OrderNotFoundException(orderId));
      ReviseOrderSagaData sagaData =
          new ReviseOrderSagaData(order.getConsumerId(), orderId,
              null, orderRevision);
      reviseOrderSagaManager.create(sagaData);
      return order;
    }
  }
}
```

method مربوط به `createOrder()` ابتدا یک aggregate مربوط به `Order` می‌سازد و آن را persist می‌کند. سپس domain eventهای منتشرشده توسط aggregate را انتشار می‌دهد. در پایان هم یک `CreateOrderSaga` می‌سازد. method مربوط به `reviseOrder()`، `Order` را دریافت و بعد یک `ReviseOrderSaga` می‌سازد.

از خیلی جهات، منطق کسب‌وکار یک اپلیکیشن مبتنی بر میکروسرویس تفاوت چندانی با اپلیکیشن مونولیتی ندارد. این منطق از classهایی مثل serviceها، entityهای پشتیبانی‌شده با JPA و repositoryها تشکیل شده است. البته تفاوت‌هایی هم وجود دارد. domain model به‌شکل مجموعه‌ای از aggregateهای DDD سازمان‌دهی می‌شود که محدودیت‌های طراحی مختلفی تحمیل می‌کنند. برخلاف object model سنتی، reference میان classهای aggregateهای مختلف به‌جای object reference با مقدار primary key انجام می‌شود. همچنین هر تراکنش فقط می‌تواند یک aggregate را بسازد یا به‌روز کند. بهتر است aggregateها هنگام تغییر state خود domain event منتشر کنند.

تفاوت مهم دیگر این است که serviceها اغلب برای حفظ سازگاری دیتا میان چند سرویس از Saga استفاده می‌کنند. مثلاً Kitchen Service صرفاً در Sagaها شرکت می‌کند و آن‌ها را آغاز نمی‌کند. در مقابل، Order Service هنگام

<!-- source-pdf-page: 212 -->

ساخت و به‌روزرسانی سفارش‌ها اتکای زیادی به Saga دارد، چون `Order`ها باید با دیتای متعلق به سرویس‌های دیگر transactionally consistent باشند. در نتیجه بیشتر methodهای `OrderService` به‌جای به‌روزرسانی مستقیم یک `Order`، یک Saga می‌سازند.

این فصل نحوه‌ی پیاده‌سازی منطق کسب‌وکار با رویکرد سنتی persistence را بررسی کرد. در این رویکرد باید messaging و انتشار event را با مدیریت database transaction یکپارچه کنیم. کد انتشار event با منطق کسب‌وکار درهم‌تنیده است. فصل بعدی event sourcing را بررسی می‌کند؛ رویکردی event-centric برای نوشتن منطق کسب‌وکار که در آن تولید event به‌جای اینکه بعداً به منطق کسب‌وکار وصله شود، بخش جدایی‌ناپذیر آن است.

## خلاصه

- الگوی proceduralِ Transaction Script اغلب راه خوبی برای پیاده‌سازی منطق کسب‌وکار ساده است. اما هنگام پیاده‌سازی منطق کسب‌وکار پیچیده بهتر است الگوی شیءگرای Domain Model را در نظر بگیرید.
- یک راه خوب برای سازمان‌دهی منطق کسب‌وکار سرویس، تعریف آن به‌شکل مجموعه‌ای از aggregateهای DDD است. aggregateهای DDD مفیدند، چون domain model را modular می‌کنند، احتمال وجود object reference میان سرویس‌ها را از بین می‌برند و تضمین می‌کنند هر تراکنش ACID داخل یک سرویس قرار داشته باشد.
- aggregate باید هنگام ساخته یا به‌روزرسانی شدن domain event منتشر کند. domain eventها کاربردهای گوناگونی دارند. فصل ۴ توضیح داد چطور می‌توانند Sagaهای مبتنی بر choreography را پیاده کنند. در فصل ۷ هم می‌گویم چطور از domain event برای به‌روزرسانی دیتای replicateشده استفاده کنیم. subscriberهای domain event همچنین می‌توانند به کاربران و اپلیکیشن‌های دیگر اعلان بفرستند و WebSocket messageهایی در browser کاربر منتشر کنند.
