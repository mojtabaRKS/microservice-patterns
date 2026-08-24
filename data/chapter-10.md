# فصل ده: تست میکروسرویس‌ها، بخش دوم

<!-- source-pdf-page: 348 -->

## در این فصل می‌خوانید

- تکنیک‌های تست سرویس‌ها به‌شکل مستقل
- استفاده از consumer-driven contract testing برای نوشتن تست‌هایی که ارتباط بین سرویس‌ها را سریع و در عین حال قابل‌اعتماد بررسی می‌کنند
- چه زمانی و چطور باید اپلیکیشن‌ها را end-to-end تست کرد

این فصل ادامه‌ی فصل قبل است؛ فصلی که مفهوم‌های تست، از جمله test pyramid، را معرفی کرد. test pyramid نسبت تقریبی انواع مختلف تست‌هایی را نشان می‌دهد که باید بنویسید. فصل قبل شیوه‌ی نوشتن unit testها را توضیح داد که در پایه‌ی test pyramid قرار دارند. در این فصل بالا رفتن از test pyramid را ادامه می‌دهیم.

فصل را با نحوه‌ی نوشتن integration testها شروع می‌کنیم؛ تست‌هایی که یک سطح بالاتر از unit testها در test pyramid قرار دارند. integration testها بررسی می‌کنند که یک سرویس می‌تواند به‌درستی با سرویس‌های زیرساختی مثل دیتابیس‌ها و همین‌طور سرویس‌های دیگر اپلیکیشن تعامل کند. بعد به component testها می‌پردازم که acceptance testهای یک سرویس‌اند. component test با استفاده از stub برای dependencyهای سرویس، آن را به‌شکل مستقل تست می‌کند. پس از آن توضیح می‌دهم چطور end-to-end test بنویسیم؛ تست‌هایی که گروهی از سرویس‌ها یا کل اپلیکیشن را آزمایش می‌کنند.

<!-- source-pdf-page: 349 -->

end-to-end testها در بالاترین نقطه‌ی test pyramid قرار دارند؛ بنابراین باید با احتیاط و به‌ندرت از آن‌ها استفاده کنید.

بیایید اول ببینیم integration test را چطور می‌نویسند.

## ۱۰.۱ نوشتن integration testها

سرویس‌ها معمولاً با سرویس‌های دیگر تعامل دارند. برای نمونه، همان‌طور که شکل ۱۰.۱ نشان می‌دهد، Order Service با چند سرویس تعامل می‌کند. API Gateway مصرف‌کننده‌ی REST API آن است و سرویس‌هایی از جمله Order History Service، domain eventهایش را مصرف می‌کنند. Order Service نیز از چند سرویس دیگر استفاده می‌کند. `Order`ها را در MySQL نگه می‌دارد، برای سرویس‌هایی مثل Kitchen Service command می‌فرستد و reply آن‌ها را مصرف می‌کند.

![شکل ۱۰.۱](images/chapter-10/figure-10-1.png)

**شکل ۱۰.۱ — integration testها باید بررسی کنند که یک سرویس می‌تواند با clientها و dependencyهایش ارتباط برقرار کند.** اما به‌جای تست کامل سرویس‌ها، استراتژی این است که تک‌تک classهای adapter پیاده‌کننده‌ی ارتباط را تست کنیم.

برای اینکه مطمئن شویم سرویسی مثل Order Service همان‌طور که انتظار داریم کار می‌کند، باید تست‌هایی بنویسیم که تعامل درست آن با سرویس‌های زیرساختی و دیگر سرویس‌های اپلیکیشن را بررسی کنند. یک رویکرد این است که همه‌ی سرویس‌ها را اجرا کنیم و از طریق APIهایشان آن‌ها را تست کنیم. اما این همان end-to-end testing است که کند، شکننده و پرهزینه است. همان‌طور که در بخش ۱۰.۳ توضیح می‌دهم، گاهی end-to-end testing لازم است، اما چون در رأس test pyramid قرار دارد باید تعداد این تست‌ها را به حداقل برسانید.

<!-- source-pdf-page: 350 -->

استراتژی بسیار مؤثرتر، نوشتن چیزی است که integration test نام دارد. همان‌طور که شکل ۱۰.۲ نشان می‌دهد، integration testها یک لایه بالاتر از unit testها در test pyramid قرار دارند. این تست‌ها بررسی می‌کنند که سرویس می‌تواند به‌درستی با سرویس‌های زیرساختی و سرویس‌های دیگر تعامل کند. اما برخلاف end-to-end testها، سرویس‌ها را اجرا نمی‌کنند. در عوض، از دو استراتژی استفاده می‌کنیم که بدون کاهش اثربخشی تست‌ها، آن‌ها را بسیار ساده‌تر می‌کنند.

![شکل ۱۰.۲](images/chapter-10/figure-10-2.png)

**شکل ۱۰.۲ — integration testها یک لایه بالاتر از unit testها قرار دارند:** بررسی می‌کنند که یک سرویس می‌تواند با dependencyهایش، از جمله سرویس‌های زیرساختی مثل دیتابیس و سرویس‌های اپلیکیشن، ارتباط برقرار کند.

استراتژی اول این است که هر adapter سرویس را همراه با classهای پشتیبان احتمالی‌اش تست کنید. برای نمونه، در بخش ۱۰.۱.۱ یک تست persistence مبتنی بر JPA می‌بینید که بررسی می‌کند `Order`ها درست ذخیره می‌شوند. این تست به‌جای آزمایش persistence از طریق API مربوط به Order Service، مستقیماً class مربوط به `OrderRepository` را تست می‌کند. همین‌طور در بخش ۱۰.۱.۳ تستی می‌بینید که با آزمایش class مربوط به `OrderDomainEventPublisher` بررسی می‌کند Order Service، domain eventهایی با ساختار درست منتشر می‌کند. مزیت تست تعداد کمی class به‌جای کل سرویس این است که تست‌ها بسیار ساده‌تر و سریع‌تر می‌شوند.

استراتژی دوم برای ساده کردن integration testهایی که تعامل میان سرویس‌های اپلیکیشن را بررسی می‌کنند، استفاده از contractهایی است که در فصل ۹ مطرح شدند. contract نمونه‌ای عینی از تعامل میان دو سرویس است. همان‌طور که جدول ۱۰.۱ نشان می‌دهد، ساختار contract به نوع تعامل میان سرویس‌ها بستگی دارد.

**جدول ۱۰.۱ — ساختار contract به نوع تعامل میان سرویس‌ها بستگی دارد**

| سبک تعامل | Consumer | Provider | Contract |
|---|---|---|---|
| request/response مبتنی بر REST | API Gateway | Order Service | HTTP request و response |
| Publish/subscribe | Order History Service | Order Service | Domain event |
| request/response ناهم‌زمان | Order Service | Kitchen Service | command message و reply message |

<!-- source-pdf-page: 351 -->

در تعامل‌های publish/subscribe، contract از یک پیام تشکیل می‌شود و در تعامل‌های request/response و request/response ناهم‌زمان، دو پیام دارد.

از contractها برای تست consumer و provider استفاده می‌شود تا اطمینان پیدا کنیم هر دو درباره‌ی API توافق دارند. شیوه‌ی استفاده از آن‌ها بسته به اینکه consumer را تست می‌کنید یا provider، کمی فرق دارد:

- **تست‌های سمت consumer:** این‌ها تست‌های adapter مربوط به consumer هستند. با contractها، stubهایی پیکربندی می‌کنند که provider را شبیه‌سازی می‌کنند؛ بنابراین می‌توانید بدون نیاز به provider در حال اجرا برای consumer، integration test بنویسید.
- **تست‌های سمت provider:** این‌ها تست‌های adapter مربوط به provider هستند. با contractها و mock کردن dependencyهای adapter، خود adapterها را تست می‌کنند.

بعدتر در همین بخش نمونه‌هایی از این تست‌ها را توضیح می‌دهم؛ اما اول ببینیم تست persistence را چطور می‌نویسند.

### ۱۰.۱.۱ integration testهای persistence

سرویس‌ها معمولاً دیتا را در دیتابیس ذخیره می‌کنند. مثلاً Order Service با استفاده از JPA، aggregateهایی مثل `Order` را در MySQL نگه می‌دارد. Order History Service هم یک view مربوط به CQRS را در AWS DynamoDB نگهداری می‌کند. unit testهایی که قبلاً نوشتیم فقط objectهای in-memory را تست می‌کنند. برای اطمینان از کارکرد درست سرویس باید integration testهای persistence بنویسیم که بررسی کنند منطق دسترسی سرویس به دیتابیس مطابق انتظار کار می‌کند. برای Order Service یعنی repositoryهای JPA مثل `OrderRepository` را تست کنیم.

هر مرحله از integration test مربوط به persistence این‌طور رفتار می‌کند:

- **Setup:** دیتابیس را با ساخت schema و مقداردهی آن به یک state معلوم آماده می‌کند. شاید یک database transaction هم شروع کند.
- **Execute:** یک operation دیتابیس را انجام می‌دهد.
- **Verify:** درباره‌ی state دیتابیس و objectهای بازیابی‌شده از آن assertion می‌نویسد.
- **Teardown:** مرحله‌ای اختیاری که ممکن است تغییرهای دیتابیس را خنثی کند؛ مثلاً transaction آغازشده در مرحله‌ی setup را rollback کند.

Listing ۱۰.۱ یک integration test مربوط به persistence را برای aggregate مربوط به `Order` و `OrderRepository` نشان می‌دهد. این تست‌ها، به‌جز تکیه بر JPA برای ساخت schema دیتابیس، هیچ فرضی درباره‌ی state دیتابیس ندارند. بنابراین لازم نیست تغییرهایشان را rollback کنند و در نتیجه از مشکلات ناشی از cache کردن تغییرهای دیتا در حافظه به‌وسیله‌ی ORM دور می‌مانند.

**Listing ۱۰.۱ — integration testی که بررسی می‌کند یک `Order` را می‌توان ذخیره کرد**

```java
@RunWith(SpringRunner.class)
@SpringBootTest(classes = OrderJpaTestConfiguration.class)
public class OrderJpaTest {

    @Autowired
    private OrderRepository orderRepository;

    @Autowired
    private TransactionTemplate transactionTemplate;

    @Test
    public void shouldSaveAndLoadOrder() {

        Long orderId = transactionTemplate.execute((ts) -> {
          Order order =
                  new Order(CONSUMER_ID, AJANTA_ID, CHICKEN_VINDALOO_LINE_ITEMS);
          orderRepository.save(order);
          return order.getId();
        });

        transactionTemplate.execute((ts) -> {
          Order order = orderRepository.findById(orderId).get();

          assertEquals(OrderState.APPROVAL_PENDING, order.getState());
          assertEquals(AJANTA_ID, order.getRestaurantId());
          assertEquals(CONSUMER_ID, order.getConsumerId().longValue());
          assertEquals(CHICKEN_VINDALOO_LINE_ITEMS, order.getLineItems());
          return null;
        });

    }

}
```

<!-- source-pdf-page: 352 -->

متد تست `shouldSaveAndLoadOrder()` دو transaction اجرا می‌کند. اولی `Order` تازه‌ساخته‌شده‌ای را در دیتابیس ذخیره می‌کند. transaction دوم آن `Order` را بارگیری می‌کند و بررسی می‌کند که fieldهایش درست مقداردهی شده‌اند.

یکی از مسئله‌هایی که باید حل کنید provision کردن دیتابیسی است که integration testهای persistence از آن استفاده می‌کنند. Docker راه‌حل مؤثری برای اجرای یک instance دیتابیس هنگام تست است. بخش ۱۰.۲ توضیح می‌دهد چطور با plugin مربوط به Docker Compose در Gradle، سرویس‌ها را هنگام component testing به‌شکل خودکار اجرا کنید. برای نمونه می‌توانید از رویکرد مشابهی برای اجرای MySQL هنگام integration testing مربوط به persistence استفاده کنید.

دیتابیس فقط یکی از سرویس‌های خارجی‌ای است که یک سرویس با آن تعامل دارد. حالا ببینیم چطور برای ارتباط بین سرویس‌های اپلیکیشن integration test بنویسیم؛ از REST شروع می‌کنیم.

### ۱۰.۱.۲ integration testing برای تعامل‌های request/response مبتنی بر REST

REST سازوکار پرکاربردی برای ارتباط بین سرویس‌هاست. REST client و REST service باید درباره‌ی REST API توافق داشته باشند؛ APIای که endpointهای REST و ساختار body مربوط به request و response را شامل می‌شود. client باید HTTP request را به endpoint درست بفرستد و سرویس هم response مورد انتظار client را برگرداند.

<!-- source-pdf-page: 353 -->

برای نمونه، فصل ۸ توضیح می‌دهد که API Gateway اپلیکیشن FTGO چطور برای سرویس‌های متعددی از جمله Consumer Service، Order Service و Delivery Service، REST API call می‌فرستد. endpoint مربوط به `GET /orders/{orderId}` در Order Service یکی از endpointهایی است که API Gateway فراخوانی می‌کند. برای اینکه بدون استفاده از end-to-end test مطمئن شویم API Gateway و Order Service می‌توانند با هم ارتباط برقرار کنند، باید integration test بنویسیم.

همان‌طور که فصل قبل گفت، یک استراتژی مناسب برای integration testing استفاده از consumer-driven contract testهاست. تعامل میان API Gateway و `GET /orders/{orderId}` را می‌توان با مجموعه‌ای contract مبتنی بر HTTP توصیف کرد. هر contract از یک HTTP request و یک HTTP reply تشکیل شده و از این contractها برای تست API Gateway و Order Service استفاده می‌شود.

شکل ۱۰.۳ نشان می‌دهد چطور با Spring Cloud Contract تعامل‌های مبتنی بر REST را تست کنید. integration testهای سمت consumer مربوط به API Gateway از contractها برای پیکربندی HTTP stub serverای استفاده می‌کنند که رفتار Order Service را شبیه‌سازی می‌کند. request مربوط به contract، HTTP request ارسالی از API Gateway را مشخص می‌کند و response آن، پاسخی را تعیین می‌کند که stub به API Gateway برمی‌گرداند. Spring Cloud Contract از contractها برای تولید کد integration testهای سمت provider مربوط به Order Service استفاده می‌کند؛ این تست‌ها controllerها را با Spring Mock MVC یا Rest Assured Mock MVC می‌آزمایند. request مربوط به contract، HTTP request ارسالی به controller را مشخص می‌کند و response، پاسخ مورد انتظار controller را تعیین می‌کند.

تست سمت consumer یعنی `OrderServiceProxyTest`، کلاس `OrderServiceProxy` را فراخوانی می‌کند که برای ارسال HTTP request به WireMock پیکربندی شده است. WireMock ابزاری برای mock کردن کارآمد HTTP serverهاست و در این تست Order Service را شبیه‌سازی می‌کند. Spring Cloud Contract، WireMock را مدیریت می‌کند و آن را طوری پیکربندی می‌کند که به HTTP requestهای تعریف‌شده در contractها پاسخ دهد.

![شکل ۱۰.۳](images/chapter-10/figure-10-3.png)

**شکل ۱۰.۳ — از contractها برای بررسی سازگاری classهای adapter دو طرف ارتباط REST میان API Gateway و Order Service استفاده می‌شود.** تست‌های سمت consumer بررسی می‌کنند که `OrderServiceProxy`، سرویس Order Service را درست فراخوانی می‌کند. تست‌های سمت provider هم بررسی می‌کنند که `OrderController`، endpointهای REST API را درست پیاده کرده است.

<!-- source-pdf-page: 354 -->

در سمت provider، Spring Cloud Contract یک class تست به نام `HttpTest` تولید می‌کند که با Rest Assured Mock MVC، controllerهای Order Service را تست می‌کند. classهای تستی مثل `HttpTest` باید از base classای دست‌نویس ارث‌بری کنند. در این نمونه، base class مربوط به `BaseHttp`، یک `OrderController` می‌سازد که dependencyهای mockشده به آن inject شده‌اند و برای پیکربندی Spring MVC، متد `RestAssuredMockMvc.standaloneSetup()` را فراخوانی می‌کند.

بیایید با یک contract نمونه، سازوکار را دقیق‌تر بررسی کنیم.

#### نمونه‌ای از contract برای REST API

یک REST contract مثل مورد Listing ۱۰.۲، HTTP request ارسالی REST client و HTTP response مورد انتظار client از REST server را مشخص می‌کند. request مربوط به contract شامل HTTP method، path و headerهای اختیاری است. response آن هم HTTP status code، headerهای اختیاری و، در صورت نیاز، body مورد انتظار را مشخص می‌کند.

**Listing ۱۰.۲ — contractی که یک تعامل request/response مبتنی بر HTTP را توصیف می‌کند**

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
        body('''{"orderId" : "1223232", "state" : "APPROVAL_PENDING"}''')
    }
}
```

این contract مشخص، تلاش موفق API Gateway برای بازیابی یک `Order` از Order Service را توصیف می‌کند. حالا ببینیم چطور با این contract integration test بنویسیم؛ از تست‌های Order Service شروع می‌کنیم.

#### consumer-driven contract integration testهای Order Service

consumer-driven contract integration testهای Order Service بررسی می‌کنند که API این سرویس انتظارهای clientهایش را برآورده می‌کند. Listing ۱۰.۳، `HttpBase` را نشان می‌دهد؛ base class مربوط به class تستی که Spring Cloud Contract کد آن را تولید می‌کند. این class مسئول مرحله‌ی setup تست است. controllerهایی با dependencyهای mock می‌سازد و mockها را طوری پیکربندی می‌کند که مقدارهایی برگردانند که باعث تولید response مورد انتظار در controller شوند.

**Listing ۱۰.۳ — base class انتزاعی برای تست‌هایی که Spring Cloud Contract کدشان را تولید می‌کند**

```java
public abstract class HttpBase {

  private StandaloneMockMvcBuilder controllers(Object... controllers) {
    ...

    return MockMvcBuilders.standaloneSetup(controllers)
                     .setMessageConverters(...);
  }

  @Before
  public void setup() {
    OrderService orderService = mock(OrderService.class);
    OrderRepository orderRepository = mock(OrderRepository.class);
    OrderController orderController =
              new OrderController(orderService, orderRepository);

    when(orderRepository.findById(1223232L))
            .thenReturn(Optional.of(OrderDetailsMother.CHICKEN_VINDALOO_ORDER));
    ...
    RestAssuredMockMvc.standaloneSetup(controllers(orderController));

  }
}
```

<!-- source-pdf-page: 355 -->

آرگومان `1223232L` که به متد `findById()` در `OrderRepository` mockشده داده می‌شود، با `orderId` مشخص‌شده در contract مربوط به Listing ۱۰.۲ یکسان است. این تست بررسی می‌کند که Order Service یک endpoint به‌شکل `GET /orders/{orderId}` دارد که با انتظار clientش سازگار است.

حالا تست متناظر client را بررسی کنیم.

#### integration test سمت consumer برای `OrderServiceProxy` در API Gateway

`OrderServiceProxy` مربوط به API Gateway، endpoint مربوط به `GET /orders/{orderId}` را فراخوانی می‌کند. Listing ۱۰.۴ class مربوط به تست `OrderServiceProxyIntegrationTest` را نشان می‌دهد که سازگاری آن با contractها را بررسی می‌کند. این class با `@AutoConfigureStubRunner` ارائه‌شده به‌وسیله‌ی Spring Cloud Contract annotate شده است. این annotation به Spring Cloud Contract می‌گوید WireMock server را روی یک port تصادفی اجرا کند و آن را با contractهای مشخص‌شده پیکربندی کند. `OrderServiceProxyIntegrationTest` هم `OrderServiceProxy` را طوری پیکربندی می‌کند که requestها را به port مربوط به WireMock بفرستد.

**Listing ۱۰.۴ — integration test سمت consumer برای `OrderServiceProxy` در API Gateway**

```java
@RunWith(SpringRunner.class)
@SpringBootTest(classes=TestConfiguration.class,
        webEnvironment= SpringBootTest.WebEnvironment.NONE)
@AutoConfigureStubRunner(ids =
         {"net.chrisrichardson.ftgo.contracts:ftgo-order-service-contracts"},
        workOffline = false)
@DirtiesContext
public class OrderServiceProxyIntegrationTest {

    @Value("${stubrunner.runningstubs.ftgo-order-service-contracts.port}")
    private int port;
    private OrderDestinations orderDestinations;
    private OrderServiceProxy orderService;

    @Before
    public void setUp() throws Exception {
      orderDestinations = new OrderDestinations();
      String orderServiceUrl = "http://localhost:" + port;
      orderDestinations.setOrderServiceUrl(orderServiceUrl);
      orderService = new OrderServiceProxy(orderDestinations,
                                           WebClient.create());
    }

    @Test
    public void shouldVerifyExistingCustomer() {
      OrderInfo result = orderService.findOrderById("1223232").block();
      assertEquals("1223232", result.getOrderId());
      assertEquals("APPROVAL_PENDING", result.getState());
    }

    @Test(expected = OrderNotFoundException.class)
    public void shouldFailToFindMissingOrder() {
      orderService.findOrderById("555").block();
    }

}
```

<!-- source-pdf-page: 356 -->

هر متد تست، `OrderServiceProxy` را فراخوانی می‌کند و بررسی می‌کند که یا مقدارهای درست را برگرداند یا exception مورد انتظار را پرتاب کند. متد تست `shouldVerifyExistingCustomer()` بررسی می‌کند که `findOrderById()` مقدارهایی برابر با مقدارهای مشخص‌شده در response مربوط به contract برگرداند. متد `shouldFailToFindMissingOrder()` تلاش می‌کند `Order`ای ناموجود را بازیابی کند و بررسی می‌کند که `OrderServiceProxy` یک `OrderNotFoundException` پرتاب کند. تست کردن REST client و REST service با contractهای یکسان تضمین می‌کند که هر دو درباره‌ی API توافق دارند.

حالا ببینیم برای سرویس‌هایی که با messaging تعامل دارند چطور همین نوع تست را انجام دهیم.

### ۱۰.۱.۳ integration testing تعامل‌های publish/subscribe

سرویس‌ها اغلب domain eventهایی منتشر می‌کنند که یک یا چند سرویس دیگر آن‌ها را مصرف می‌کنند. integration testing باید بررسی کند که publisher و consumerهایش درباره‌ی message channel و ساختار domain eventها توافق دارند. مثلاً Order Service هر بار که aggregate مربوط به `Order` را می‌سازد یا به‌روزرسانی می‌کند، eventهایی از نوع `Order*` منتشر می‌کند. Order History Service یکی از consumerهای این eventهاست. بنابراین باید تست‌هایی بنویسیم که توانایی تعامل این سرویس‌ها را بررسی کنند.

شکل ۱۰.۴ رویکرد integration testing تعامل‌های publish/subscribe را نشان می‌دهد. این رویکرد شباهت زیادی به تست تعامل‌های REST دارد. مثل قبل، مجموعه‌ای contract تعامل‌ها را تعریف می‌کند. تفاوت اینجاست که هر contract یک domain event را مشخص می‌کند.

<!-- source-pdf-page: 357 -->

![شکل ۱۰.۴](images/chapter-10/figure-10-4.png)

**شکل ۱۰.۴ — از contractها برای تست هر دو طرف تعامل publish/subscribe استفاده می‌شود.** تست‌های سمت provider بررسی می‌کنند که `OrderDomainEventPublisher`، eventهایی سازگار با contract منتشر می‌کند. تست‌های سمت consumer هم بررسی می‌کنند که `OrderHistoryEventHandlers`، eventهای نمونه‌ی contract را مصرف می‌کند.

هر تست سمت consumer، event مشخص‌شده در contract را منتشر و سپس بررسی می‌کند که `OrderHistoryEventHandlers`، dependencyهای mockشده‌اش را درست فراخوانی کرده باشد.

در سمت provider، Spring Cloud Contract classهای تستی تولید می‌کند که از `MessagingBase`، یعنی superclass انتزاعی دست‌نویس، ارث می‌برند. هر متد تست، hook methodای را فراخوانی می‌کند که در `MessagingBase` تعریف شده و باید باعث انتشار event از سوی سرویس شود. در این نمونه، هر hook method، `OrderDomainEventPublisher` را فراخوانی می‌کند که مسئول انتشار eventهای aggregate مربوط به `Order` است. متد تست سپس بررسی می‌کند که `OrderDomainEventPublisher`، event مورد انتظار را منتشر کرده باشد. بیایید جزئیات کار این تست‌ها را از contract شروع کنیم.

#### contract مربوط به انتشار event از نوع `OrderCreated`

Listing ۱۰.۵، contract مربوط به یک event از نوع `OrderCreated` را نشان می‌دهد. این contract، channel مربوط به event را همراه body و message headerهای مورد انتظار مشخص می‌کند.

<!-- source-pdf-page: 358 -->

**Listing ۱۰.۵ — contract مربوط به سبک تعامل publish/subscribe**

```groovy
package contracts;

org.springframework.cloud.contract.spec.Contract.make {
    label 'orderCreatedEvent'
    input {
        triggeredBy('orderCreated()')
    }
    outputMessage {
        sentTo('net.chrisrichardson.ftgo.orderservice.domain.Order')
        body('''{"orderDetails":{"lineItems":[{"quantity":5,"menuItemId":"1",
                  "name":"Chicken Vindaloo","price":"12.34","total":"61.70"}],
                  "orderTotal":"61.70","restaurantId":1,
         "consumerId":1511300065921},"orderState":"APPROVAL_PENDING"}''')
        headers {
            header('event-aggregate-type',
                         'net.chrisrichardson.ftgo.orderservice.domain.Order')
            header('event-aggregate-id', '1')
        }
    }
}
```

این contract دو element مهم دیگر هم دارد:

- **`label`:** تست consumer با آن انتشار event را به‌وسیله‌ی Spring Cloud Contract راه می‌اندازد.
- **`triggeredBy`:** نام متد superclass که متد تست تولیدشده برای آغاز انتشار event فراخوانی می‌کند.

حالا ببینیم contract چطور استفاده می‌شود؛ از تست سمت provider برای Order Service شروع می‌کنیم.

#### consumer-driven contract testهای Order Service

تست سمت provider مربوط به Order Service یک consumer-driven contract integration test دیگر است. این تست بررسی می‌کند که `OrderDomainEventPublisher`، یعنی class مسئول انتشار domain eventهای aggregate مربوط به `Order`، eventهایی مطابق انتظار clientهایش منتشر می‌کند. Listing ۱۰.۶، `MessagingBase` را نشان می‌دهد که base class مربوط به classهای تستی تولیدشده به‌وسیله‌ی Spring Cloud Contract است. این class، `OrderDomainEventPublisher` را برای استفاده از messaging stubهای in-memory پیکربندی می‌کند. همچنین متدهایی مثل `orderCreated()` را تعریف می‌کند که تست‌های تولیدشده برای آغاز انتشار event فراخوانی می‌کنند.

**Listing ۱۰.۶ — base class انتزاعی برای تست‌های سمت provider در Spring Cloud Contract**

```java
@RunWith(SpringRunner.class)
@SpringBootTest(classes = MessagingBase.TestConfiguration.class,
                webEnvironment = SpringBootTest.WebEnvironment.NONE)
@AutoConfigureMessageVerifier
public abstract class MessagingBase {

    @Configuration
    @EnableAutoConfiguration
    @Import({EventuateContractVerifierConfiguration.class,
             TramEventsPublisherConfiguration.class,
             TramInMemoryConfiguration.class})
    public static class TestConfiguration {

        @Bean
        public OrderDomainEventPublisher
                OrderDomainEventPublisher(DomainEventPublisher eventPublisher) {
          return new OrderDomainEventPublisher(eventPublisher);
        }
    }

    @Autowired
    private OrderDomainEventPublisher OrderDomainEventPublisher;

    protected void orderCreated() {
       OrderDomainEventPublisher.publish(CHICKEN_VINDALOO_ORDER,
            singletonList(new OrderCreatedEvent(CHICKEN_VINDALOO_ORDER_DETAILS)
       ));
    }

}
```

<!-- source-pdf-page: 359 -->

این class تست، `OrderDomainEventPublisher` را با messaging stubهای in-memory پیکربندی می‌کند. متد تستی که از contract مربوط به Listing ۱۰.۵ تولید شده، `orderCreated()` را فراخوانی می‌کند. این متد هم `OrderDomainEventPublisher` را برای انتشار یک event از نوع `OrderCreated` فراخوانی می‌کند. متد تست تلاش می‌کند این event را دریافت کند و بعد بررسی می‌کند با event مشخص‌شده در contract یکسان باشد. حالا تست‌های متناظر سمت consumer را ببینیم.

#### contract test سمت consumer برای Order History Service

Order History Service، eventهای منتشرشده به‌وسیله‌ی Order Service را مصرف می‌کند. همان‌طور که در فصل ۷ توضیح دادم، class مربوط به adapter رسیدگی‌کننده به این eventها، `OrderHistoryEventHandlers` است. event handlerهایش `OrderHistoryDao` را فراخوانی می‌کنند تا view مربوط به CQRS به‌روز شود. Listing ۱۰.۷، integration test سمت consumer را نشان می‌دهد. این تست یک `OrderHistoryEventHandlers` می‌سازد که `OrderHistoryDao` mockشده به آن inject شده است. هر متد تست ابتدا Spring Cloud Contract را برای انتشار event تعریف‌شده در contract فراخوانی می‌کند و سپس بررسی می‌کند که `OrderHistoryEventHandlers`، `OrderHistoryDao` را درست فراخوانی کرده باشد.

**Listing ۱۰.۷ — integration test سمت consumer برای class مربوط به `OrderHistoryEventHandlers`**

```java
@RunWith(SpringRunner.class)
@SpringBootTest(classes= OrderHistoryEventHandlersTest.TestConfiguration.class,
        webEnvironment= SpringBootTest.WebEnvironment.NONE)
@AutoConfigureStubRunner(ids =
        {"net.chrisrichardson.ftgo.contracts:ftgo-order-service-contracts"},
        workOffline = false)
@DirtiesContext
public class OrderHistoryEventHandlersTest {

  @Configuration
  @EnableAutoConfiguration
  @Import({OrderHistoryServiceMessagingConfiguration.class,
          TramCommandProducerConfiguration.class,
          TramInMemoryConfiguration.class,
          EventuateContractVerifierConfiguration.class})
  public static class TestConfiguration {

      @Bean
      public OrderHistoryDao orderHistoryDao() {
        return mock(OrderHistoryDao.class);
       }
  }

  @Test
  public void shouldHandleOrderCreatedEvent() throws ... {
    stubFinder.trigger("orderCreatedEvent");
     eventually(() -> {
       verify(orderHistoryDao).addOrder(any(Order.class), any(Optional.class));
    });
  }
}
```

<!-- source-pdf-page: 360 -->

متد تست `shouldHandleOrderCreatedEvent()` از Spring Cloud Contract می‌خواهد event مربوط به `OrderCreated` را منتشر کند. سپس بررسی می‌کند که `OrderHistoryEventHandlers`، متد `orderHistoryDao.addOrder()` را فراخوانی کرده باشد. تست publisher و consumer مربوط به domain event با contractهای یکسان تضمین می‌کند که آن‌ها درباره‌ی API توافق دارند. حالا ببینیم سرویس‌هایی را که با request/response ناهم‌زمان تعامل می‌کنند چطور integration test کنیم.

### ۱۰.۱.۴ integration contract testهای تعامل‌های request/response ناهم‌زمان

Publish/subscribe تنها سبک تعامل مبتنی بر messaging نیست. سرویس‌ها با request/response ناهم‌زمان هم تعامل می‌کنند. مثلاً در فصل ۴ دیدیم که Order Service، Sagaهایی را پیاده می‌کند که برای سرویس‌های مختلفی مثل Kitchen Service، command message می‌فرستند و reply messageها را پردازش می‌کنند.

دو طرف تعامل request/response ناهم‌زمان عبارت‌اند از requestor، یعنی سرویسی که command را می‌فرستد، و replier، یعنی سرویسی که command را پردازش می‌کند و reply برمی‌گرداند. آن‌ها باید درباره‌ی نام channel مربوط به command message و ساختار command messageها و reply messageها توافق داشته باشند. ببینیم چطور برای تعامل‌های request/response ناهم‌زمان integration test بنویسیم.

شکل ۱۰.۵ روش تست تعامل میان Order Service و Kitchen Service را نشان می‌دهد. رویکرد integration testing برای تعامل‌های request/response ناهم‌زمان شباهت زیادی به رویکرد تست تعامل‌های REST دارد. مجموعه‌ای contract تعامل میان سرویس‌ها را تعریف می‌کند. تفاوت این است که contract به‌جای HTTP request و reply، یک input message و یک output message را مشخص می‌کند.

<!-- source-pdf-page: 361 -->

![شکل ۱۰.۵](images/chapter-10/figure-10-5.png)

**شکل ۱۰.۵ — از contractها برای تست classهای adapter پیاده‌کننده‌ی دو طرف تعامل request/response ناهم‌زمان استفاده می‌شود.** تست‌های سمت provider بررسی می‌کنند که `KitchenServiceCommandHandler` به commandها رسیدگی می‌کند و reply می‌فرستد. تست‌های سمت consumer هم بررسی می‌کنند که `KitchenServiceProxy`، commandهایی مطابق contract می‌فرستد و replyهای نمونه‌ی contract را درست پردازش می‌کند.

تست سمت consumer بررسی می‌کند که class مربوط به proxy پیام commandهایی با ساختار درست می‌فرستد و reply messageها را هم درست پردازش می‌کند. در این نمونه، `KitchenServiceProxyTest`، class مربوط به `KitchenServiceProxy` را تست می‌کند. این تست با Spring Cloud Contract، messaging stubها را طوری پیکربندی می‌کند که تطابق command message با input message مربوط به contract را بررسی کنند و با output message متناظر پاسخ دهند.

Spring Cloud Contract کد تست‌های سمت provider را تولید می‌کند. هر متد تست با یک contract متناظر است. input message مربوط به contract را در قالب command message می‌فرستد و بررسی می‌کند که reply message با output message مربوط به contract یکسان باشد. بیایید جزئیات را از contract شروع کنیم.

#### نمونه‌ی contract مربوط به request/response ناهم‌زمان

Listing ۱۰.۸، contract مربوط به یک تعامل را نشان می‌دهد. این contract از یک input message و یک output message تشکیل شده است. هر دو پیام یک message channel، message body و message headerها را مشخص می‌کنند. قرارداد نام‌گذاری از دید provider است. element مربوط به `messageFrom` در input message، channelای را مشخص می‌کند که پیام از آن خوانده می‌شود.

<!-- source-pdf-page: 362 -->

به همین ترتیب، element مربوط به `sentTo` در output message، channelای را تعیین می‌کند که reply باید به آن فرستاده شود.

**Listing ۱۰.۸ — contractی که نحوه‌ی فراخوانی ناهم‌زمان Kitchen Service به‌وسیله‌ی Order Service را توصیف می‌کند**

```groovy
package contracts;

org.springframework.cloud.contract.spec.Contract.make {
    label 'createTicket'
    input {
        messageFrom('kitchenService')
        messageBody('''{"orderId":1,"restaurantId":1,"ticketDetails":{...}}''')
        messageHeaders {
            header('command_type','net.chrisrichardson...CreateTicket')
            header('command_saga_type','net.chrisrichardson...CreateOrderSaga')
            header('command_saga_id',$(consumer(regex('[0-9a-f]{16}-[0-9a-f]{16}'))))
            header('command_reply_to','net.chrisrichardson...CreateOrderSaga-Reply')
        }
    }
    outputMessage {
        sentTo('net.chrisrichardson...CreateOrderSaga-reply')
        body([
                ticketId: 1
        ])
        headers {
            header('reply_type', 'net.chrisrichardson...CreateTicketReply')
            header('reply_outcome-type', 'SUCCESS')
        }
    }
}
```

در این contract، input message یک command از نوع `CreateTicket` است که به channel مربوط به `kitchenService` فرستاده می‌شود. output message هم reply موفقی است که به channel پاسخ `CreateOrderSaga` ارسال می‌شود. ببینیم این contract را چطور در تست‌ها به کار ببریم؛ از تست‌های سمت consumer مربوط به Order Service شروع می‌کنیم.

#### contract integration test سمت consumer برای تعامل request/response ناهم‌زمان

استراتژی نوشتن integration test سمت consumer برای تعامل request/response ناهم‌زمان شبیه تست کردن REST client است. تست، messaging proxy سرویس را فراخوانی می‌کند و دو جنبه از رفتارش را بررسی می‌کند. اول بررسی می‌کند که messaging proxy، command messageای مطابق contract بفرستد. دوم بررسی می‌کند که proxy، reply message را درست پردازش کند.

Listing ۱۰.۹، integration test سمت consumer مربوط به `KitchenServiceProxy` را نشان می‌دهد؛ messaging proxyای که Order Service برای فراخوانی Kitchen Service استفاده می‌کند. هر تست با `KitchenServiceProxy` یک command message می‌فرستد و بررسی می‌کند که نتیجه‌ی مورد انتظار برگردد. Spring Cloud Contract، messaging stubهای Kitchen Service را طوری پیکربندی می‌کند که contract دارای input message منطبق با command message را پیدا کنند و output message آن را در قالب reply بفرستند. تست‌ها برای سادگی و سرعت از messaging در حافظه استفاده می‌کنند.

<!-- source-pdf-page: 363 -->

**Listing ۱۰.۹ — contract integration test سمت consumer برای Order Service**

```java
@RunWith(SpringRunner.class)
@SpringBootTest(classes=
     KitchenServiceProxyIntegrationTest.TestConfiguration.class,
        webEnvironment= SpringBootTest.WebEnvironment.NONE)
@AutoConfigureStubRunner(ids =
         {"net.chrisrichardson.ftgo.contracts:ftgo-kitchen-service-contracts"},
        workOffline = false)
@DirtiesContext
public class KitchenServiceProxyIntegrationTest {

    @Configuration
    @EnableAutoConfiguration
    @Import({TramCommandProducerConfiguration.class,
            TramInMemoryConfiguration.class,
              EventuateContractVerifierConfiguration.class})
    public static class TestConfiguration { ... }

    @Autowired
    private SagaMessagingTestHelper sagaMessagingTestHelper;

    @Autowired
    private KitchenServiceProxy kitchenServiceProxy;

    @Test
    public void shouldSuccessfullyCreateTicket() {
      CreateTicket command = new CreateTicket(AJANTA_ID,
            OrderDetailsMother.ORDER_ID,
        new TicketDetails(Collections.singletonList(
          new TicketLineItem(CHICKEN_VINDALOO_MENU_ITEM_ID,
                             CHICKEN_VINDALOO,
                             CHICKEN_VINDALOO_QUANTITY))));
        String sagaType = CreateOrderSaga.class.getName();

        CreateTicketReply reply =
           sagaMessagingTestHelper
                 .sendAndReceiveCommand(kitchenServiceProxy.create,
                                       command,
                                        CreateTicketReply.class, sagaType);

        assertEquals(new CreateTicketReply(OrderDetailsMother.ORDER_ID), reply);

    }

}
```

<!-- source-pdf-page: 364 -->

متد تست `shouldSuccessfullyCreateTicket()` یک command message از نوع `CreateTicket` می‌فرستد و بررسی می‌کند reply حاوی دیتای مورد انتظار باشد. این متد از `SagaMessagingTestHelper` استفاده می‌کند؛ class کمکی تستی که پیام‌ها را به‌شکل هم‌زمان می‌فرستد و دریافت می‌کند.

حالا ببینیم integration testهای سمت provider را چطور می‌نویسند.

#### نوشتن consumer-driven contract test سمت provider برای تعامل‌های request/response ناهم‌زمان

integration test سمت provider باید بررسی کند که provider با فرستادن reply درست به command message رسیدگی می‌کند. Spring Cloud Contract، classهای تستی‌ای تولید می‌کند که برای هر contract یک متد تست دارند. هر متد تست، input message مربوط به contract را می‌فرستد و بررسی می‌کند که reply با output message آن contract یکسان باشد.

integration testهای سمت provider مربوط به Kitchen Service، class مربوط به `KitchenServiceCommandHandler` را تست می‌کنند. این class با فراخوانی `KitchenService` به پیام رسیدگی می‌کند. Listing ۱۰.۱۰، class مربوط به `AbstractKitchenServiceConsumerContractTest` را نشان می‌دهد که base class تست‌های تولیدشده به‌وسیله‌ی Spring Cloud Contract است. این class یک `KitchenServiceCommandHandler` می‌سازد که `KitchenService` mockشده به آن inject شده است.

**Listing ۱۰.۱۰ — superclass مربوط به consumer-driven contract testهای سمت provider برای Kitchen Service**

```java
@RunWith(SpringRunner.class)
@SpringBootTest(classes =
     AbstractKitchenServiceConsumerContractTest.TestConfiguration.class,
                webEnvironment = SpringBootTest.WebEnvironment.NONE)
@AutoConfigureMessageVerifier
public abstract class AbstractKitchenServiceConsumerContractTest {

  @Configuration
  @Import(RestaurantMessageHandlersConfiguration.class)
  public static class TestConfiguration {
    ...
    @Bean
    public KitchenService kitchenService() {
        return mock(KitchenService.class);
    }
  }

  @Autowired
  private KitchenService kitchenService;

  @Before
  public void setup() {
     reset(kitchenService);
     when(kitchenService
           .createTicket(eq(1L), eq(1L),
                            any(TicketDetails.class)))
           .thenReturn(new Ticket(1L, 1L,
                           new TicketDetails(Collections.emptyList())));
  }

}
```

<!-- source-pdf-page: 365 -->

`KitchenServiceCommandHandler`، `KitchenService` را با آرگومان‌های استخراج‌شده از input message مربوط به contract فراخوانی می‌کند و از مقدار برگشتی، reply message می‌سازد. متد `setup()` در class تست، `KitchenService` mockشده را طوری پیکربندی می‌کند که مقدارهای سازگار با output message مربوط به contract را برگرداند.

integration testها و unit testها رفتار بخش‌های جداگانه‌ی سرویس را بررسی می‌کنند. integration testها بررسی می‌کنند که سرویس‌ها می‌توانند با clientها و dependencyهایشان ارتباط برقرار کنند و unit testها درستی منطق سرویس را می‌سنجند. هیچ‌کدام کل سرویس را اجرا نمی‌کنند. برای بررسی کارکرد سرویس به‌عنوان یک کل، یک پله در pyramid بالاتر می‌رویم و می‌بینیم component testها را چطور می‌نویسند.

## ۱۰.۲ توسعه‌ی component testها

تا اینجا دیدیم که classهای منفرد و clusterهایی از classها را چطور تست کنیم. اما تصور کنید حالا می‌خواهیم بررسی کنیم Order Service مطابق انتظار کار می‌کند. به‌عبارت دیگر می‌خواهیم acceptance testهای سرویس را بنویسیم؛ تست‌هایی که با آن مثل black box رفتار می‌کنند و رفتارش را از طریق API می‌سنجند. یک رویکرد این است که عملاً end-to-end test بنویسیم و Order Service را همراه همه‌ی dependencyهای transitive آن deploy کنیم. همان‌طور که دیگر باید بدانید، این روشی کند، شکننده و گران برای تست سرویس است.

> **Pattern: Service component test**
>
> یک سرویس را به‌شکل مستقل تست کنید. [شرح الگو](http://microservices.io/patterns/testing/service-component-test.html)

راه بسیار بهتر برای نوشتن acceptance testهای سرویس، استفاده از component testing است. همان‌طور که شکل ۱۰.۶ نشان می‌دهد، component testها میان integration testها و end-to-end testها قرار دارند. component testing رفتار سرویس را به‌شکل مستقل بررسی می‌کند و dependencyهایش را با stubهایی جایگزین می‌کند که رفتار آن‌ها را شبیه‌سازی می‌کنند. حتی ممکن است از نسخه‌های in-memory سرویس‌های زیرساختی مثل دیتابیس استفاده کند. در نتیجه نوشتن component testها بسیار ساده‌تر و اجرای آن‌ها سریع‌تر است.

اول به‌اختصار توضیح می‌دهم چطور با DSL تستی Gherkin برای سرویس‌هایی مثل Order Service، acceptance test بنویسید. بعد مسئله‌های مختلف طراحی component testing را بررسی می‌کنم و سپس نشان می‌دهم acceptance testهای Order Service را چطور بنویسید.

بیایید نوشتن acceptance test با Gherkin را بررسی کنیم.

<!-- source-pdf-page: 366 -->

![شکل ۱۰.۶](images/chapter-10/figure-10-6.png)

**شکل ۱۰.۶ — component test یک سرویس را به‌شکل مستقل تست می‌کند:** معمولاً برای dependencyهای سرویس از stub استفاده می‌کند.

### ۱۰.۲.۱ تعریف acceptance testها

acceptance testها تست‌های business-facing یک مؤلفه‌ی نرم‌افزاری‌اند. آن‌ها به‌جای پیاده‌سازی داخلی، رفتار بیرونی مطلوب را از دید clientهای مؤلفه توصیف می‌کنند. این تست‌ها از user storyها یا use caseها به دست می‌آیند. برای نمونه، یکی از storyهای کلیدی Order Service، داستان Place Order است:

> به‌عنوان consumer سرویس Order Service  
> باید بتوانم سفارش ثبت کنم

می‌توانیم این story را به scenarioهایی مثل مورد زیر بسط دهیم:

```gherkin
Given a valid consumer
Given using a valid credit card
Given the restaurant is accepting orders
When I place an order for Chicken Vindaloo at Ajanta
Then the order should be APPROVED
And an OrderAuthorized event should be published
```

این scenario، رفتار مطلوب Order Service را از نظر API آن توصیف می‌کند.

هر scenario یک acceptance test تعریف می‌کند. `Given`ها با مرحله‌ی setup تست متناظرند، `When` با مرحله‌ی execute و `Then` و `And` با مرحله‌ی verification. بعدتر تستی را برای این scenario می‌بینید که کارهای زیر را انجام می‌دهد:

1. با فراخوانی endpoint مربوط به `POST /orders` یک `Order` می‌سازد.
2. با فراخوانی endpoint مربوط به `GET /orders/{orderId}`، state آن `Order` را بررسی می‌کند.
3. با subscribe کردن در message channel مناسب، بررسی می‌کند که Order Service یک event از نوع `OrderAuthorized` منتشر کرده باشد.

می‌توانیم هر scenario را به کد Java ترجمه کنیم. اما گزینه‌ی ساده‌تر این است که acceptance testها را با DSLای مثل Gherkin بنویسیم.

<!-- source-pdf-page: 367 -->

### ۱۰.۲.۲ نوشتن acceptance test با Gherkin

نوشتن acceptance test با Java دشوار است. این خطر وجود دارد که scenarioها و تست‌های Java از هم فاصله بگیرند. میان scenarioهای سطح‌بالا و تست‌های Java که از جزئیات سطح پایین پیاده‌سازی تشکیل شده‌اند هم گسست وجود دارد. علاوه بر این، ممکن است scenario دقت کافی نداشته باشد یا مبهم باشد و نتوان آن را به کد Java تبدیل کرد. رویکرد بسیار بهتر این است که مرحله‌ی ترجمه‌ی دستی را حذف و scenarioهای اجرایی بنویسیم.

Gherkin یک DSL برای نوشتن specificationهای اجرایی است. هنگام استفاده از Gherkin، acceptance testها را با scenarioهایی شبیه زبان انگلیسی، مثل همان نمونه‌ی قبلی، تعریف می‌کنید. بعد specificationها را با Cucumber اجرا می‌کنید؛ frameworkای برای خودکارسازی تست‌های Gherkin. Gherkin و Cucumber نیاز به ترجمه‌ی دستی scenarioها به کد اجرایی را از بین می‌برند.

specification مربوط به Gherkin برای سرویسی مثل Order Service از مجموعه‌ای feature تشکیل می‌شود. هر feature با مجموعه‌ای scenario مثل همان مورد قبلی توصیف می‌شود. scenario ساختار given-when-then دارد. givenها پیش‌شرط‌اند، when همان action یا event رخ‌داده است و then/and نتیجه‌ی مورد انتظار را مشخص می‌کنند.

برای نمونه، رفتار مطلوب Order Service با چند feature از جمله Place Order، Cancel Order و Revise Order تعریف می‌شود. Listing ۱۰.۱۱ بخشی از feature مربوط به Place Order است. این feature چند element دارد:

- **Name:** نام این feature برابر Place Order است.
- **Specification brief:** توضیح می‌دهد feature چرا وجود دارد. برای این feature، specification brief همان user story است.
- **Scenarioها:** Order authorized و Order rejected due to expired credit card.

**Listing ۱۰.۱۱ — تعریف feature مربوط به Place Order و بعضی scenarioهایش با Gherkin**

```gherkin
Feature: Place Order

  As a consumer of the Order Service
  I should be able to place an order

  Scenario: Order authorized
    Given a valid consumer
    Given using a valid credit card
    Given the restaurant is accepting orders
    When I place an order for Chicken Vindaloo at Ajanta
    Then the order should be APPROVED
    And an OrderAuthorized event should be published

  Scenario: Order rejected due to expired credit card
    Given a valid consumer
    Given using an expired credit card
    Given the restaurant is accepting orders
    When I place an order for Chicken Vindaloo at Ajanta
    Then the order should be REJECTED
    And an OrderRejected event should be published

...
```
<!-- source-pdf-page: 368 -->

در هر دو scenario، یک consumer تلاش می‌کند سفارش ثبت کند. در scenario اول موفق می‌شود. در scenario دوم سفارش رد می‌شود، چون اعتبار کارت اعتباری consumer منقضی شده است.

#### اجرای specificationهای Gherkin با Cucumber

Cucumber یک framework خودکار تست است که تست‌های نوشته‌شده با Gherkin را اجرا می‌کند. برای زبان‌های مختلفی از جمله Java در دسترس است. هنگام استفاده از Cucumber برای Java، یک step definition class مثل Listing ۱۰.۱۲ می‌نویسید. step definition class از متدهایی تشکیل شده که معنای هر گام given-then-when را تعریف می‌کنند. هر step definition method با یکی از `@Given`، `@When`، `@Then` یا `@And` annotate می‌شود. هرکدام از این annotationها یک element مربوط به value دارند که regular expression است و Cucumber آن را با گام‌ها match می‌کند.

**Listing ۱۰.۱۲ — step definition class مربوط به Java، scenarioهای Gherkin را اجرایی می‌کند**

```java
public class StepDefinitions ... {

    ...

    @Given("A valid consumer")
    public void useConsumer() { ... }

    @Given("using a(.?) (.*) credit card")
    public void useCreditCard(String ignore, String creditCard) { ... }

    @When("I place an order for Chicken Vindaloo at Ajanta")
    public void placeOrder() { ... }

    @Then("the order should be (.*)")
    public void theOrderShouldBe(String desiredOrderState) { ... }

    @And("an (.*) event should be published")
    public void verifyEventPublished(String expectedEventClass) { ... }

}
```

هر نوع متد بخشی از مرحله‌ای مشخص در تست است:

- **`@Given`:** مرحله‌ی setup
- **`@When`:** مرحله‌ی execute
- **`@Then` و `@And`:** مرحله‌ی verification

بعدتر در بخش ۱۰.۲.۴، وقتی این class را با جزئیات بیشتری توضیح می‌دهم، می‌بینید که بسیاری از این متدها برای Order Service، REST call می‌فرستند. مثلاً متد `placeOrder()` با فراخوانی REST endpoint مربوط به `POST /orders` یک `Order` می‌سازد. متد `theOrderShouldBe()` هم با فراخوانی `GET /orders/{orderId}`، وضعیت سفارش را بررسی می‌کند.

اما پیش از ورود به جزئیات نوشتن step classها، چند مسئله‌ی طراحی component test را بررسی کنیم.

<!-- source-pdf-page: 369 -->

### ۱۰.۲.۳ طراحی component testها

تصور کنید component testهای Order Service را پیاده می‌کنید. بخش ۱۰.۲.۲ نشان داد چطور رفتار مطلوب را با Gherkin مشخص و با Cucumber اجرا کنید. اما component test پیش از اجرای scenarioهای Gherkin باید Order Service را اجرا و dependencyهای سرویس را آماده کند. قرار است Order Service را به‌شکل مستقل تست کنید؛ پس component test باید برای چند سرویس از جمله Kitchen Service، stub پیکربندی کند. همچنین باید دیتابیس و زیرساخت messaging را آماده کند. چند گزینه‌ی مختلف وجود دارد که میان واقع‌گرایی از یک سو و سرعت و سادگی از سوی دیگر trade-off ایجاد می‌کنند.

#### component testهای in-process

یک گزینه نوشتن component testهای in-process است. component test درون process، سرویس را با stubها و mockهای in-memory مربوط به dependencyهایش اجرا می‌کند. مثلاً می‌توانید برای یک سرویس مبتنی بر Spring Boot با framework تست Spring Boot، component test بنویسید. class تست که با `@SpringBootTest` annotate شده، سرویس را در همان JVM مربوط به تست اجرا می‌کند. با dependency injection، سرویس را برای استفاده از mockها و stubها پیکربندی می‌کند. برای نمونه، تست Order Service آن را طوری پیکربندی می‌کند که از یک دیتابیس JDBC در حافظه مثل H2، HSQLDB یا Derby و stubهای in-memory مربوط به Eventuate Tram استفاده کند. تست‌های in-process ساده‌تر نوشته می‌شوند و سریع‌ترند، اما عیبشان این است که سرویس قابل deploy را تست نمی‌کنند.

#### component testing خارج از process

رویکرد واقع‌گرایانه‌تر این است که سرویس را با فرمت آماده‌ی production بسته‌بندی و در process جداگانه‌ای اجرا کنید. مثلاً فصل ۱۲ توضیح می‌دهد که بسته‌بندی سرویس‌ها در قالب Docker container image روزبه‌روز رایج‌تر می‌شود. component test خارج از process از سرویس‌های زیرساختی واقعی مثل دیتابیس و message broker استفاده می‌کند، اما dependencyهایی را که سرویس اپلیکیشن‌اند با stub جایگزین می‌کند. برای نمونه، component test خارج از process مربوط به FTGO Order Service از MySQL و Apache Kafka و stub سرویس‌هایی مثل Consumer Service و Accounting Service استفاده می‌کند. چون Order Service با messaging با این سرویس‌ها تعامل دارد، stubها پیام‌های Apache Kafka را مصرف و reply message برمی‌گردانند.

یکی از مزیت‌های اصلی component testing خارج از process این است که test coverage را بهتر می‌کند، چون چیزی که تست می‌شود بسیار به چیزی نزدیک‌تر است که deploy خواهد شد. عیبش این است که نوشتن این نوع تست پیچیده‌تر است، کندتر اجرا می‌شود و ممکن است از component test درون process شکننده‌تر باشد. همچنین باید راهی برای stub کردن سرویس‌های اپلیکیشن پیدا کنید. ببینیم این کار را چطور می‌توان انجام داد.

#### شیوه‌ی stub کردن سرویس‌ها در component testهای خارج از process

سرویس تحت تست اغلب dependencyها را با سبک‌های تعاملی فراخوانی می‌کند که پاسخ برمی‌گردانند. مثلاً Order Service از request/response ناهم‌زمان استفاده می‌کند و برای سرویس‌های مختلف command message می‌فرستد. API Gateway هم از HTTP استفاده می‌کند که سبکی از تعامل request/response است. تست خارج از process باید برای این نوع dependencyها stubهایی پیکربندی کند که requestها را پردازش کنند و reply برگردانند.

یک گزینه استفاده از Spring Cloud Contract است که پیش‌تر در بخش ۱۰.۱ و هنگام بحث درباره‌ی integration testها دیدیم. می‌توانیم contractهایی بنویسیم که stubهای component testها را پیکربندی کنند.

<!-- source-pdf-page: 370 -->

با این حال باید در نظر داشت که این contractها، برخلاف contractهای integration، احتمالاً فقط در component testها استفاده می‌شوند.

عیب دیگر استفاده از Spring Cloud Contract برای component testing این است که چون تمرکزش consumer contract testing است، رویکرد نسبتاً سنگینی دارد. فایل‌های JAR حاوی contractها باید در Maven repository مستقر شوند و صرفاً قرار گرفتنشان در classpath کافی نیست. رسیدگی به تعامل‌هایی که مقدارهای پویا تولید می‌کنند نیز دشوار است. در نتیجه گزینه‌ی ساده‌تر این است که stubها را درون خود تست پیکربندی کنید.

مثلاً تست می‌تواند یک HTTP stub را با DSL مربوط به WireMock stubbing پیکربندی کند. به همین شکل، تست سرویسی که از Eventuate Tram messaging استفاده می‌کند می‌تواند messaging stubها را پیکربندی کند. بعدتر در همین بخش library آسانی برای Java نشان می‌دهم که همین کار را انجام می‌دهد.

حالا که طراحی component testها را بررسی کردیم، بیایید نحوه‌ی نوشتن component test برای FTGO Order Service را ببینیم.

### ۱۰.۲.۴ نوشتن component test برای FTGO Order Service

همان‌طور که پیش‌تر در این بخش دیدید، چند راه مختلف برای پیاده‌سازی component test وجود دارد. این بخش component testهای Order Service را توضیح می‌دهد که با استراتژی خارج از process، سرویس در حال اجرا در Docker container را تست می‌کنند. خواهید دید تست‌ها چطور با یک plugin مربوط به Gradle، Docker container را start و stop می‌کنند. همچنین توضیح می‌دهم چطور با Cucumber، scenarioهای مبتنی بر Gherkin را اجرا کنید که رفتار مطلوب Order Service را تعریف می‌کنند.

شکل ۱۰.۷ طراحی component testهای Order Service را نشان می‌دهد. `OrderServiceComponentTest` همان class تستی است که Cucumber را اجرا می‌کند:

```java
@RunWith(Cucumber.class)
@CucumberOptions(features = "src/component-test/resources/features")
public class OrderServiceComponentTest {
}
```

این class annotation مربوط به `@CucumberOptions` را دارد که محل feature fileهای Gherkin را مشخص می‌کند. همچنین با `@RunWith(Cucumber.class)` annotate شده که به JUnit می‌گوید از test runner مربوط به Cucumber استفاده کند. اما برخلاف class تست معمول مبتنی بر JUnit، هیچ متد تستی ندارد. در عوض، تست‌ها را با خواندن featureهای Gherkin تعریف می‌کند و برای اجرایی کردنشان از class مربوط به `OrderServiceComponentTestStepDefinitions` استفاده می‌کند.

استفاده از Cucumber همراه framework تست Spring Boot به ساختاری کمی نامعمول نیاز دارد. `OrderServiceComponentTestStepDefinitions` با اینکه class تست نیست، باز هم با `@ContextConfiguration`، بخشی از framework تست Spring، annotate شده است. این class یک Spring `ApplicationContext` می‌سازد که componentهای مختلف Spring، از جمله messaging stubها، را تعریف می‌کند. بیایید جزئیات step definitionها را بررسی کنیم.

<!-- source-pdf-page: 371 -->

![شکل ۱۰.۷](images/chapter-10/figure-10-7.png)

**شکل ۱۰.۷ — component testهای Order Service با framework تست Cucumber، scenarioهای تست نوشته‌شده با acceptance testing DSL مربوط به Gherkin را اجرا می‌کنند.** تست‌ها با Docker، سرویس Order Service را همراه سرویس‌های زیرساختی‌اش مثل Apache Kafka و MySQL اجرا می‌کنند.

#### class مربوط به `OrderServiceComponentTestStepDefinitions`

class مربوط به `OrderServiceComponentTestStepDefinitions` قلب تست‌هاست. این class معنای هر گام component testهای Order Service را تعریف می‌کند. Listing ۱۰.۱۳ متد `useCreditCard()` را نشان می‌دهد که معنای گام `Given using … credit card` را تعریف می‌کند.

**Listing ۱۰.۱۳ — متد `@Given useCreditCard()` معنای گام `Given using … credit card` را تعریف می‌کند**

```java
@ContextConfiguration(classes =
     OrderServiceComponentTestStepDefinitions.TestConfiguration.class)
public class OrderServiceComponentTestStepDefinitions {

  ...

  @Autowired
  protected SagaParticipantStubManager sagaParticipantStubManager;

  @Given("using a(.?) (.*) credit card")
  public void useCreditCard(String ignore, String creditCard) {
    if (creditCard.equals("valid"))
      sagaParticipantStubManager
            .forChannel("accountingService")
            .when(AuthorizeCommand.class).replyWithSuccess();
    else if (creditCard.equals("invalid"))
      sagaParticipantStubManager
```

<!-- source-pdf-page: 372 -->

```java
            .forChannel("accountingService")
            .when(AuthorizeCommand.class).replyWithFailure();
    else
      fail("Don't know what to do with this credit card");
  }
}
```

این متد از class مربوط به `SagaParticipantStubManager` استفاده می‌کند؛ class کمکی تستی که stubهای participantهای Saga را پیکربندی می‌کند. متد `useCreditCard()` بسته به کارت اعتباری مشخص‌شده، stub مربوط به Accounting Service را طوری پیکربندی می‌کند که با success message یا failure message پاسخ دهد.

Listing ۱۰.۱۴ متد `placeOrder()` را نشان می‌دهد که گام `When I place an order for Chicken Vindaloo at Ajanta` را تعریف می‌کند. این متد REST API مربوط به Order Service را برای ساخت `Order` فراخوانی و response را برای اعتبارسنجی در گامی بعدی ذخیره می‌کند.

**Listing ۱۰.۱۴ — متد `placeOrder()` گام `When I place an order for Chicken Vindaloo at Ajanta` را تعریف می‌کند**

```java
@ContextConfiguration(classes =
     OrderServiceComponentTestStepDefinitions.TestConfiguration.class)
public class OrderServiceComponentTestStepDefinitions {

  private int port = 8082;
  private String host = System.getenv("DOCKER_HOST_IP");

  protected String baseUrl(String path) {
    return String.format("http://%s:%s%s", host, port, path);
  }

  private Response response;

  @When("I place an order for Chicken Vindaloo at Ajanta")
  public void placeOrder() {

      response = given().
              body(new CreateOrderRequest(consumerId,
                      RestaurantMother.AJANTA_ID, Collections.singletonList(
                          new CreateOrderRequest.LineItem(
                             RestaurantMother.CHICKEN_VINDALOO_MENU_ITEM_ID,
                            OrderDetailsMother.CHICKEN_VINDALOO_QUANTITY)))).
              contentType("application/json").
              when().
              post(baseUrl("/orders"));
  }

}
```

متد کمکی `baseUrl()`، URL مربوط به Order Service را برمی‌گرداند.

Listing ۱۰.۱۵ متد `theOrderShouldBe()` را نشان می‌دهد که معنای گام `Then the order should be …` را تعریف می‌کند. این متد بررسی می‌کند که `Order` با موفقیت ساخته شده و در state مورد انتظار قرار دارد.

<!-- source-pdf-page: 373 -->

**Listing ۱۰.۱۵ — متد `@Then theOrderShouldBe()` موفق بودن HTTP request را بررسی می‌کند**

```java
@ContextConfiguration(classes =
     OrderServiceComponentTestStepDefinitions.TestConfiguration.class)
public class OrderServiceComponentTestStepDefinitions {

    @Then("the order should be (.*)")
    public void theOrderShouldBe(String desiredOrderState) {

        Integer orderId =
                 this.response.then().statusCode(200).
                        extract().path("orderId");
        assertNotNull(orderId);

        eventually(() -> {
          String state = given().
                  when().
                  get(baseUrl("/orders/" + orderId)).
                  then().
                  statusCode(200)
                  .extract().
                           path("state");
          assertEquals(desiredOrderState, state);
         });

    }
}
```

assertion مربوط به state مورد انتظار در فراخوانی `eventually()` پیچیده شده است؛ متدی که assertion را چند بار اجرا می‌کند.

Listing ۱۰.۱۶ متد `verifyEventPublished()` را نشان می‌دهد که گام `And an … event should be published` را تعریف می‌کند. این متد بررسی می‌کند که domain event مورد انتظار منتشر شده باشد.

**Listing ۱۰.۱۶ — step definition class مربوط به Cucumber برای component testهای Order Service**

```java
@ContextConfiguration(classes =
     OrderServiceComponentTestStepDefinitions.TestConfiguration.class)
public class OrderServiceComponentTestStepDefinitions {

    @Autowired
    protected MessageTracker messageTracker;

    @And("an (.*) event should be published")
    public void verifyEventPublished(String expectedEventClass)
        throws ClassNotFoundException {
      messageTracker.assertDomainEventPublished(
        "net.chrisrichardson.ftgo.orderservice.domain.Order",
```

<!-- source-pdf-page: 374 -->

```java
            (Class<DomainEvent>)Class.forName(
              "net.chrisrichardson.ftgo.orderservice.domain." + expectedEventClass));
    }
    ....
}
```

متد `verifyEventPublished()` از class مربوط به `MessageTracker` استفاده می‌کند؛ class کمکی تستی که eventهای منتشرشده در طول تست را ثبت می‌کند. این class و `SagaParticipantStubManager` را class پیکربندی `TestConfiguration` با annotation مربوط به `@Configuration` می‌سازد.

حالا که step definitionها را دیدیم، بیایید نحوه‌ی اجرای component testها را بررسی کنیم.

#### اجرای component testها

چون این تست‌ها نسبتاً کندند، نمی‌خواهیم آن‌ها را در قالب `./gradlew test` اجرا کنیم. در عوض کد تست را در دایرکتوری جداگانه‌ی `src/component-test/java` می‌گذاریم و آن‌ها را با `./gradlew componentTest` اجرا می‌کنیم. برای دیدن پیکربندی Gradle، فایل `ftgo-order-service/build.gradle` را ببینید.

تست‌ها برای اجرای Order Service و dependencyهایش از Docker استفاده می‌کنند. همان‌طور که فصل ۱۲ توضیح می‌دهد، Docker container سازوکار سبک virtualize کردن سیستم‌عامل است که اجازه می‌دهد یک instance سرویس را در sandboxی جدا deploy کنید. Docker Compose ابزار بسیار مفیدی است که با آن می‌توانید مجموعه‌ای container تعریف کنید و همه را به‌عنوان یک واحد start و stop کنید. اپلیکیشن FTGO در دایرکتوری اصلی خود یک فایل `docker-compose` دارد که containerهای همه‌ی سرویس‌ها و سرویس‌های زیرساختی را تعریف می‌کند.

می‌توانیم با plugin مربوط به Gradle Docker Compose، containerها را پیش از اجرای تست‌ها اجرا کنیم و پس از پایان تست‌ها متوقفشان کنیم:

```groovy
apply plugin: 'docker-compose'

dockerCompose.isRequiredBy(componentTest)
componentTest.dependsOn(assemble)

dockerCompose {
   startedServices = [ 'ftgo-order-service']
}
```

قطعه پیکربندی Gradle بالا دو کار انجام می‌دهد. اول plugin مربوط به Gradle Docker Compose را طوری پیکربندی می‌کند که پیش از component testها اجرا شود و Order Service را همراه سرویس‌های زیرساختی‌ای که به‌عنوان dependency آن پیکربندی شده‌اند شروع کند. دوم `componentTest` را وابسته به `assemble` می‌کند تا فایل JAR مورد نیاز Docker image ابتدا build شود. حالا می‌توانیم این component testها را با command زیر اجرا کنیم:

```bash
./gradlew :ftgo-order-service:componentTest
```

<!-- source-pdf-page: 375 -->

این command که اجرای آن چند دقیقه طول می‌کشد، کارهای زیر را انجام می‌دهد:

1. Order Service را build می‌کند.
2. سرویس و سرویس‌های زیرساختی‌اش را اجرا می‌کند.
3. تست‌ها را اجرا می‌کند.
4. سرویس‌های در حال اجرا را متوقف می‌کند.

حالا که دیدیم یک سرویس را چطور به‌شکل مستقل تست کنیم، می‌بینیم کل اپلیکیشن را چطور باید تست کرد.

## ۱۰.۳ نوشتن end-to-end testها

component testing هر سرویس را جداگانه تست می‌کند، اما end-to-end testing کل اپلیکیشن را می‌آزماید. همان‌طور که شکل ۱۰.۸ نشان می‌دهد، end-to-end testing در رأس test pyramid قرار دارد. دلیلش هم این است که این نوع تست‌ها ــ حالا دیگر با من تکرار کنید ــ کند، شکننده و وقت‌گیرند.

![شکل ۱۰.۸](images/chapter-10/figure-10-8.png)

**شکل ۱۰.۸ — end-to-end testها در رأس test pyramid قرار دارند:** توسعه‌ی آن‌ها کند، شکننده و وقت‌گیر است؛ پس باید تعدادشان را به حداقل برسانید.

end-to-end testها اجزای متحرک زیادی دارند. باید چند سرویس و سرویس‌های زیرساختی پشتیبانشان را deploy کنید. در نتیجه end-to-end testها کندند. علاوه بر این، اگر تست شما به deploy تعداد زیادی سرویس نیاز داشته باشد، به احتمال زیاد یکی از آن‌ها deploy نمی‌شود و تست‌ها غیرقابل‌اعتماد خواهند شد. بنابراین باید تعداد end-to-end testها را به حداقل برسانید.

### ۱۰.۳.۱ طراحی end-to-end testها

همان‌طور که توضیح دادم، بهتر است تا جای ممکن تعداد کمی از این تست‌ها بنویسید. نوشتن user journey test استراتژی خوبی است. user journey test با مسیر حرکت کاربر در سیستم متناظر است. مثلاً به‌جای تست جداگانه‌ی ساخت، بازبینی و لغو سفارش، می‌توانید یک تست واحد بنویسید که هر سه کار را انجام دهد. این رویکرد تعداد تست‌های لازم را به‌طور چشمگیری کاهش می‌دهد و زمان اجرای تست را کوتاه‌تر می‌کند.

<!-- source-pdf-page: 376 -->

### ۱۰.۳.۲ نوشتن end-to-end testها

end-to-end testها، مثل acceptance testهای بخش ۱۰.۲، تست‌های business-facing هستند. منطقی است آن‌ها را با DSL سطح‌بالایی بنویسیم که افراد کسب‌وکار آن را بفهمند. مثلاً می‌توانید end-to-end testها را با Gherkin بنویسید و با Cucumber اجرا کنید. Listing بعدی نمونه‌ای از چنین تستی را نشان می‌دهد. شبیه acceptance testهایی است که قبلاً دیدیم. تفاوت اصلی این است که به‌جای یک `Then`، چند action دارد.

**Listing ۱۰.۱۷ — specification مبتنی بر Gherkin برای یک user journey**

```gherkin
Feature: Place Revise and Cancel

  As a consumer of the Order Service
  I should be able to place, revise, and cancel an order

  Scenario: Order created, revised, and cancelled
    Given a valid consumer
    Given using a valid credit card
    Given the restaurant is accepting orders
    When I place an order for Chicken Vindaloo at Ajanta
    Then the order should be APPROVED
    Then the order total should be 16.33
    And when I revise the order by adding 2 vegetable samosas
    Then the order total should be 20.97
    And when I cancel the order
    Then the order should be CANCELLED
```

این scenario یک سفارش ثبت می‌کند، آن را بازبینی و بعد لغو می‌کند. بیایید ببینیم چطور باید آن را اجرا کرد.

### ۱۰.۳.۳ اجرای end-to-end testها

end-to-end testها باید کل اپلیکیشن، از جمله همه‌ی سرویس‌های زیرساختی مورد نیاز را اجرا کنند. همان‌طور که پیش‌تر در بخش ۱۰.۲ دیدید، plugin مربوط به Gradle Docker Compose راه راحتی برای این کار فراهم می‌کند. اما به‌جای اجرای تنها یک سرویس اپلیکیشن، فایل Docker Compose همه‌ی سرویس‌های اپلیکیشن را اجرا می‌کند.

حالا که جنبه‌های مختلف طراحی و نوشتن end-to-end testها را بررسی کردیم، بیایید نمونه‌ای از end-to-end test را ببینیم.

module مربوط به `ftgo-end-to-end-test`، end-to-end testهای اپلیکیشن FTGO را پیاده می‌کند. پیاده‌سازی end-to-end test شباهت زیادی به پیاده‌سازی component testهای بخش ۱۰.۲ دارد. این تست‌ها با Gherkin نوشته و با Cucumber اجرا می‌شوند. plugin مربوط به Gradle Docker Compose، containerها را پیش از اجرای تست‌ها راه می‌اندازد. start کردن containerها و اجرای تست‌ها حدود چهار تا پنج دقیقه طول می‌کشد.

شاید این مدت طولانی به نظر نرسد، اما این اپلیکیشنی نسبتاً ساده با تنها چند container و چند تست است. تصور کنید صدها container و تست‌های بسیار بیشتری وجود داشت. اجرای تست‌ها ممکن بود خیلی طول بکشد. بنابراین بهتر است روی نوشتن تست‌هایی تمرکز کنید که در لایه‌های پایین‌تر pyramid قرار دارند.

<!-- source-pdf-page: 377 -->

## جمع‌بندی

- از contractها، یعنی پیام‌های نمونه، برای هدایت تست تعامل میان سرویس‌ها استفاده کنید. به‌جای نوشتن تست‌های کندی که هر دو سرویس و dependencyهای transitive آن‌ها را اجرا می‌کنند، تست‌هایی بنویسید که سازگاری adapterهای هر دو سرویس با contractها را بررسی کنند.
- برای بررسی رفتار سرویس از طریق API آن، component test بنویسید. با تست مستقل سرویس و استفاده از stub برای dependencyهایش، component testها را ساده‌تر و سریع‌تر کنید.
- برای به حداقل رساندن تعداد end-to-end testها که کند، شکننده و وقت‌گیرند، user journey test بنویسید. user journey test مسیر کاربر در اپلیکیشن را شبیه‌سازی می‌کند و رفتار سطح‌بالای بخش نسبتاً بزرگی از قابلیت‌های اپلیکیشن را بررسی می‌کند. چون تعداد تست‌ها کم است، سربار هر تست مثل setup آن به حداقل می‌رسد و اجرای تست‌ها سریع‌تر می‌شود.
