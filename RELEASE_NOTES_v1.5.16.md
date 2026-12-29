# 📦 ملاحظات الإصدار الرسمي — سجدة POS (v1.5.16)
### Release Notes — Sajda POS Version 1.5.16

> **تاريخ الإصدار:** 29 ديسمبر 2026  
> **المنصات المدعومة:** Windows 10 / 11 (64-bit) + Android 8.0+ (الهواتف وأجهزة الكاشير الذكية)  
> **قاعدة البيانات السحابية:** Supabase Postgres (الترحيل `072`: `maintenance_external_services` + `external_cost_total` + تكامل كامل مع الورديات والسيولة والتقارير وكشف حساب المورد)  
> **التركيز الأساسي:** إطلاق ميزة الصيانة / السوفت وير الخارجي لدى الغير بدون تسريب التكلفة لإيصال العميل، إصلاح ثبات تفعيل قسم الصيانة عند الفتح البارد وحفظ الإعدادات المعدّلة فقط، تعميم عبارة «مُقيد آجل (على الحساب)» في إيصالات المبيعات والصيانة مع إصلاح اتجاه العملة والضمان في PDF، تقسيم السداد في تسليم الصيانة، وتطوير شاشة الشحن وتفاصيل الصيانة على الموبايل.

---

## 🚀 أبرز ما تم إنجازه في الإصدار v1.5.16 (Major Highlights)

### 1️⃣ ميزة الصيانة والسوفت وير الخارجي لدى الغير (`Migration 072`)
- **إدارة المهام الخارجية (`maintenance_external_services`):** إرسال أي جهاز لفني أو ورشة خارجية (سوفت وير، فك حساب / FRP / iCloud، هاردوير / CPU، باغة) بدفع فوري (درج/خزينة/بنك) أو عند الاستلام لاحقاً أو آجل على حساب مورد مسجّل.
- **ربط محاسبي وتشغيلي كامل:** خصم `external_cost_total` تلقائياً من صافي ربح الصيانة وعمولات الفنيين، وتكامل مع `shift_compute_totals` و`get_liquidity_breakdown` و`list_liquidity_source_items` و`list_unified_cash_ledger` و`get_maintenance_report` و`get_pos_net_profit_summary` وكشف حساب المورد (`maintenance_outsource`).
- **حماية خصوصية التكلفة:** شارة «لدى: اسم الورشة» وفلتر «بصيانة خارجية» لمتابعة الأجهزة بسهولة، مع **منع ظهور تكلفة الورشة أو اسمها نهائياً على إيصال العميل**.

### 2️⃣ ثبات تفعيل قسم الصيانة وحفظ الإعدادات المعدّلة فقط (`P0`)
- **حل اختفاء تبويب الصيانة عند الإقلاع البارد:** فصل `_clearTenantRuntimeData()` عن `_clearTenantState()` وتنفيذ التنظيف قبل تطبيق `boot['settings']` من `my_bootstrap()`.
- **حفظ جزئي آمن (`StoreSettingsPage`):** جلب أحدث الإعدادات من السيرفر عند فتح الشاشة، وإرسال المفاتيح المعدّلة فقط (`diff-only patch`) إلى `update_tenant_settings`.

### 3️⃣ إيصالات PDF واضحة + تعميم «مُقيد آجل (على الحساب)» + تقسيم التسليم
- **الإيصالات المطبوعة (`MaintenanceReceiptBuilder` + `ReceiptData.fromInvoice`):** تعميم **`مُقيد آجل (على الحساب)`** بدلاً من «مدفوع آجل» على إيصالات الصيانة والمبيعات، إزالة تكرار رقم التذكرة، وتقسيم شهادة الضمان لسطرين.
- **إصلاح اتجاه `RTL/LTR` في `PdfReceiptService`:** فصل العملة (`ج.م`) عن الأرقام لمنع تداخلها مثل `1,500.00 م.`، مع حاوية ضمان كاملة العرض باتجاه `RTL`.
- **تسليم الصيانة (`showMaintenanceDeliveryDialog`):** خانتان مترابطتان **«المدفوع الآن»** و**«آجل على الحساب»** تحسبان بعضهما تلقائياً لحظياً مع شريط ملخص واضح قبل الاعتماد.

### 4️⃣ تطوير شاشة إدارة الشحن وتفاصيل الصيانة على الموبايل (`360dp`)
- تحويل `ShippingHubPage` إلى `NestedScrollView` مع تثبيت الـ `TabBar`، شبكة KPIs `2×2`، توسيع قائمة «الشركة» (`isExpanded: true`)، وزر «فلاتر متقدمة» بشريط تمرير أفقي.
- إصلاح جميع ملاحظات الـ overflow على شاشة `360dp` داخل `MaintenanceOrderDetailsDialog` و`MaintenancePartsAndFinancialsSection` و`MaintenanceDeliveryDialog`.

---

## 🔒 روابط التحميل والبصمات الرقمية الرسمية (SHA-256)

| الحزمة | المنصة | الحجم | بصمة SHA-256 | رابط التنزيل المباشر |
| :--- | :---: | :---: | :--- | :---: |
| `SajdaPOS-Android-1.5.16.apk` | أندرويد (الهواتف وكاشير) | 91.2 MB | `F3A2CEAE3024A486BBAD21CB3ED4A8BCEB7358CB6465016E2CBDFB47ECB90A45` | [**تحميل APK**](https://github.com/khalidsakrjoker/Sajda_Apps/releases/download/v1.5.16/SajdaPOS-Android-1.5.16.apk) |
| `SajdaPOS-Setup-1.5.16.exe` | ويندوز (مثبت رسمي) | 16.57 MB | `29233163163F52C9DCAECCA3EF1675B38AC0B5CC240D4E573231F38BC758C627` | [**تحميل Setup**](https://github.com/khalidsakrjoker/Sajda_Apps/releases/download/v1.5.16/SajdaPOS-Setup-1.5.16.exe) |
| `SajdaPOS-Windows-Portable-1.5.16.zip` | ويندوز (نسخة محمولة) | 19.96 MB | `0E2A0B4A27F3290151BC21C3FF498221C4196237773627EEBEA74D044684528E` | [**تحميل Portable**](https://github.com/khalidsakrjoker/Sajda_Apps/releases/download/v1.5.16/SajdaPOS-Windows-Portable-1.5.16.zip) |
