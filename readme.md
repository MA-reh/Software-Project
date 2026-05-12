# Independent Bookstore & Reader's Club Network
## Implementation Report — Functions & Design Patterns

---

## Design Patterns المستخدمة

---

### 1. Singleton Pattern
**الملف:** `app/Singleton/DatabaseConnection.php`

**المشكلة التي يحلها:**
كل Controller كان بيفتح Database Connection جديد، مما يسبب استهلاك زائد في الموارد.

**الحل:**
Connection واحد بس طول عمر البرنامج — لو الـ instance موجودة بترجعها، لو لأ بتعملها.

```
getInstance() → لو instance موجودة يرجعها
              → لو لأ يعملها ويرجعها
```

**الكلاسات:**
- `DatabaseConnection` — يحتوي على `$instance` (static) و `$connectionCount`
- Methods: `getInstance()` / `getConnection()` / `getConnectionCount()`

---

### 2. Observer Pattern
**الملفات:** `app/Observer/`

**المشكلة التي يحلها:**
الإشعارات كانت مكتوبة يدوياً في كل Controller بشكل متكرر وغير منظم.

**الحل:**
نظام اشتراك أوتوماتيك — الـ Subject بيبلّغ كل الـ Observers لما يحصل event.

**الكلاسات:**
- `ObserverInterface` — interface للـ Observer
- `SubjectInterface` — interface للـ Subject
- `NotificationSubject` — الـ Subject الرئيسي
- `ReaderNotificationObserver` — يبعت إشعار للـ Reader
- `OwnerNotificationObserver` — يبعت إشعار للـ Owner

**الـ Events المدعومة:**
| Event | من يُبلَّغ |
|---|---|
| `order_placed` | Reader + Owner |
| `order_cancelled` | Owner |
| `ticket_purchased` | Reader |
| `waitlist_slot_available` | Reader |
| `dispute_opened` | Owner |
| `dispute_resolved` | Reader + Owner |

---

### 3. Strategy Pattern
**الملفات:** `app/Strategy/`

**المشكلة التي يحلها:**
3 خوارزميات توصية كانت داخل `if/else` ضخمة في Controller واحد.

**الحل:**
كل خوارزمية في Class مستقل قابل للتبديل في runtime.

**الكلاسات:**
- `RecommendationStrategy` — interface مشترك
- `LiteraryDNAStrategy` — توصية بناءً على تذوق القارئ
- `CollaborativeStrategy` — توصية بناءً على قراء مشابهين
- `StaffPickStrategy` — توصيات يدوية من المكتبة
- `RecommendationContext` — يختار الـ Strategy المناسب

---
---

## Functions بالتفصيل — 19 Controller

---

### AuthController

| Function | الشرح |
|---|---|
| `showLogin()` | تعرض صفحة Login — لو المستخدم مسجل دخول بالفعل بتحوله لـ dashboard بتاعه حسب الـ role |
| `login()` | تتحقق من الـ email والـ password، تتحقق إن الحساب active، تسجل last_login، وتسجل في AuditLog |
| `showRegister()` | تعرض صفحة التسجيل |
| `register()` | تنشئ User جديد، وبناءً على الـ role تنشئ Reader أو Author أو BookstoreOwner record، وتسجل في AuditLog |
| `logout()` | تسجل الخروج، تمسح الـ session، تسجل في AuditLog |
| `redirectByRole()` | Helper خاص — تحول المستخدم للـ dashboard المناسب حسب الـ role |

---

### AdminController

| Function | الشرح |
|---|---|
| `dashboard()` | يجيب إحصائيات عامة: عدد Users / Books / Orders / Disputes المفتوحة |
| `users()` | يعرض كل المستخدمين مع فلترة وبحث |
| `toggleUserStatus()` | يفعّل أو يوقف حساب مستخدم |
| `changeUserRole()` | يغير role المستخدم |
| `createAdmin()` / `storeAdmin()` | ينشئ Admin جديد |
| `stores()` | يعرض كل المتاجر مع حالة التحقق |
| `verifyStore()` | يوافق أو يرفض متجر |
| `disputes()` | يعرض كل النزاعات |
| `resolveDispute()` | يحل نزاع ويغير حالته |
| `reports()` | يعرض التقارير العامة |

---

### ReaderController

| Function | الشرح |
|---|---|
| `dashboard()` | يجيب إحصائيات القارئ: Orders / Tickets / Clubs / Badges + Recommendations |
| `profile()` | يعرض صفحة الملف الشخصي مع الـ Badges |
| `updateProfile()` | يحدث اسم القارئ وتفضيلاته |
| `updatePassword()` | يغير كلمة المرور بعد التحقق من القديمة |
| `history()` | يعرض سجل الكتب المقروءة |
| `badges()` | يعرض كل الـ Badges الخاصة بالقارئ |
| `followAuthor()` | يضيف Author لقائمة المتابعين |
| `unfollowAuthor()` | يزيل Author من قائمة المتابعين |

---

### BookstoreOwnerController

| Function | الشرح |
|---|---|
| `dashboard()` | يجيب إحصائيات المتجر: Orders / Pending / Inventory / Net Payout |
| `orders()` | يعرض Orders المتجر |
| `markOrderReady()` | يغير حالة Order من Placed إلى Ready |
| `markOrderCollected()` | يغير حالة Order من Ready إلى Collected |
| `ledger()` | يعرض سجل العمولات والمدفوعات |
| `updateBankDetails()` | يحدث بيانات البنك بشكل مشفر |

---

### AuthorController

| Function | الشرح |
|---|---|
| `dashboard()` | يجيب إحصائيات الكاتب: Events / Pending Feedback / Followers |
| `updateProfile()` | يحدث Bio والـ nationality |
| `events()` | يعرض كل Events الكاتب |
| `signedCopies()` | يعرض النسخ الموقعة |
| `listSignedCopy()` | يضيف نسخة موقعة جديدة مرتبطة بكتاب وـ Event |
| `feedback()` | يعرض كل الـ Feedback الخاصة بالكاتب |
| `respondToFeedback()` | يرد على Feedback محدد |

---

### BookController

| Function | الشرح |
|---|---|
| `index()` | يعرض كل الكتب مع إمكانية البحث بالعنوان/ISBN/Genre والفلترة |
| `show()` | يعرض تفاصيل كتاب واحد مع الـ Inventory في كل المتاجر |
| `create()` | يعرض فورم إضافة كتاب جديد |
| `store()` | يحفظ كتاب جديد مع رفع صورة الغلاف ويسجل في AuditLog |
| `edit()` | يعرض فورم تعديل كتاب |
| `update()` | يحدث بيانات الكتاب ويسجل في AuditLog |
| `destroy()` | يحذف الكتاب وصورته ويسجل في AuditLog |

---

### BookstoreController

| Function | الشرح |
|---|---|
| `index()` | يعرض كل المتاجر |
| `show()` | يعرض تفاصيل متجر مع الـ Inventory بتاعه |
| `create()` | يعرض فورم إنشاء متجر |
| `store()` | يحفظ متجر جديد بحالة Pending |
| `edit()` | يعرض فورم تعديل المتجر |
| `update()` | يحدث بيانات المتجر |
| `destroy()` | يحذف المتجر لو مفيش Orders نشطة |

---

### InventoryController

| Function | الشرح |
|---|---|
| `index()` | يعرض Inventory المتجر الحالي |
| `create()` | يعرض فورم إضافة كتاب للـ Inventory |
| `store()` | يضيف كتاب للـ Inventory مع تحديد الكمية والسعر والحالة |
| `update()` | يحدث بيانات Inventory item |
| `destroy()` | يحذف item من الـ Inventory |
| `uploadCsv()` | يرفع CSV لإضافة كتب متعددة دفعة واحدة |

---

### CartController

| Function | الشرح |
|---|---|
| `index()` | يعرض محتويات السلة مع إجمالي كل متجر |
| `add()` | يضيف كتاب للسلة ويزيد الـ reserved_qty في الـ Inventory لمنع Ghost Listings |
| `update()` | يحدث كمية item في السلة |
| `remove()` | يحذف item من السلة ويرجع الـ reserved_qty |
| `clear()` | يفرغ السلة كاملة ويرجع كل الـ reserved_qty |

---

### OrderController

| Function | الشرح |
|---|---|
| `index()` | يعرض Orders القارئ |
| `show()` | يعرض تفاصيل Order واحدة مع الـ Items والـ Dispute |
| `place()` | ينشئ Orders بـ DB Transaction — يقسم السلة حسب المتجر، ينشئ Order لكل متجر، يحسب الـ Tax، يخصم الـ reserved_qty، ينشئ CommissionLedger، ويبعت إشعارات بـ Observer |
| `cancel()` | يلغي Order بحالة Placed أو Confirmed ويبعت إشعار للـ Owner |
| `preOrder()` | يسجل طلب حجز مسبق لكتاب قبل صدوره |
| `hold()` | يسجل طلب حجز كتاب في متجر محدد لفترة زمنية |

---

### BookClubController

| Function | الشرح |
|---|---|
| `index()` | يعرض كل الأندية |
| `show()` | يعرض تفاصيل نادي مع الأعضاء والنقاشات والتصويت |
| `create()` | يعرض فورم إنشاء نادي |
| `store()` | ينشئ نادي جديد |
| `join()` | ينضم قارئ لنادي وينشئ ClubMembership |
| `leave()` | يغادر قارئ نادياً |
| `storeDiscussion()` | ينشئ نقاش جديد داخل نادي |
| `storePost()` | يضيف رد على نقاش |
| `storeAnnotation()` | يضيف تعليق على كتاب |
| `castVote()` | يصوت في VotingSession |
| `storeNicheCircle()` | ينشئ NicheCircle متخصص |
| `destroy()` | يحذف نادي (Admin فقط) |

---

### EventController

| Function | الشرح |
|---|---|
| `index()` | يعرض Events المنشورة (Published) فقط |
| `show()` | يعرض تفاصيل Event مع الـ Tickets والـ Waitlist والـ Bundles |
| `create()` | يعرض فورم إنشاء Event |
| `store()` | يحفظ Event جديد بحالة Draft |
| `edit()` | يعرض فورم تعديل Event |
| `update()` | يحدث بيانات Event |
| `publish()` | يغير حالة Event من Draft إلى Published |
| `cancel()` | يلغي Event |
| `joinWaitlist()` | يضيف قارئ لقائمة الانتظار |
| `storeBundle()` | ينشئ Bundle من كتب مرتبط بـ Event |
| `destroy()` | يحذف Event |

---

### TicketController

| Function | الشرح |
|---|---|
| `index()` | يعرض Tickets القارئ |
| `purchase()` | يشتري تذكرة لـ Event، يضيف Loyalty Points، وينشئ QR Code، ويبعت إشعار |
| `cancel()` | يلغي تذكرة |
| `transfer()` | ينقل تذكرة لقارئ آخر |
| `joinSigningQueue()` | يضيف صاحب التذكرة لطابور التوقيع |

---

### DisputeController

| Function | الشرح |
|---|---|
| `index()` | يعرض Disputes المستخدم |
| `create()` | يعرض فورم فتح نزاع |
| `store()` | يفتح نزاع جديد على Order ويبعت إشعار للـ Owner |
| `escalate()` | يصعّد النزاع للـ Admin |

---

### NotificationController

| Function | الشرح |
|---|---|
| `index()` | يعرض كل الإشعارات |
| `markRead()` | يعلّم إشعار واحد كمقروء |
| `markAllRead()` | يعلّم كل الإشعارات كمقروءة |
| `destroy()` | يحذف إشعار |
| `count()` | API يرجع عدد الإشعارات غير المقروءة |

---

### RecommendationController

| Function | الشرح |
|---|---|
| `index()` | يعرض التوصيات مع فلتر حسب الخوارزمية (LiteraryDNA / Collaborative / StaffPick) |
| `dismiss()` | يخفي توصية من القارئ |
| `refresh()` | يعيد توليد التوصيات |

---

### StaffPickController

| Function | الشرح |
|---|---|
| `index()` | يعرض Staff Picks المتجر |
| `create()` | يعرض فورم إضافة Staff Pick |
| `store()` | يضيف كتاب كـ Staff Pick بعد التحقق إنه موجود في الـ Inventory |
| `destroy()` | يحذف Staff Pick |

---

### AuthorFeedbackController

| Function | الشرح |
|---|---|
| `store()` | القارئ يبعت Feedback لكاتب عن كتاب |
| `respond()` | الكاتب يرد على Feedback |
| `destroy()` | يحذف Feedback |

---

### AuditLogController

| Function | الشرح |
|---|---|
| `index()` | يعرض كل الـ Audit Logs مع فلترة |
| `show()` | يعرض تفاصيل Log واحد |
| `export()` | يصدّر الـ Logs كـ CSV |
| `log()` | Static Helper — يُستخدم من كل الـ Controllers لتسجيل أي action |

---

## ملخص الـ Functions حسب الـ Module

| Module | Controllers | عدد Functions |
|---|---|---|
| Auth & Users | AuthController + AdminController + ReaderController | 19 |
| Inventory & Orders | BookController + BookstoreController + InventoryController + CartController + OrderController | 30 |
| Book Club & Social | BookClubController | 12 |
| Events & Tickets | EventController + TicketController | 16 |
| Recommendations & Admin | RecommendationController + StaffPickController + AuthorFeedbackController + AuditLogController | 13 |
| Author Panel | AuthorController | 7 |
| Notifications | NotificationController | 5 |
| **الإجمالي** | **19 Controller** | **~102 Function** |

---

*Independent Bookstore & Reader's Club Network — Implementation Report*
