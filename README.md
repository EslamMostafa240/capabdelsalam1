# CAP.AbdElslam - Advanced Internet Usage Monitor & Network Controller

تطبيق Android احترافي متكامل لمراقبة استهلاك الإنترنت وإدارة حدود استخدام الشبكات، مع فصل كامل بين واجهة المستخدم وواجهة الإدارة.

## المميزات الرئيسية

### 🔐 نظام تسجيل دخول متقدم
- **وضع الإدارة (ADMIN)**: تحكم كامل في جميع إعدادات التطبيق
- **وضع المستخدم (USER)**: عرض الإحصائيات والتنبيهات فقط
- كلمات مرور افتراضية:
  - مدير: `454107650`
  - مستخدم: `123456`
- تشفير كلمات المرور باستخدام PBKDF2 مع Salt
- حماية Android Keystore للمفاتيح الحساسة
- إدارة الجلسات وقفل الحساب بعد محاولات فاشلة

### 📊 مراقبة الشبكات
- اكتشاف الشبكة المتصل بها حالياً (Wi-Fi، بيانات الهاتف، Hotspot)
- عرض تفاصيل الشبكة: SSID، BSSID، نوع الاتصال، IP، السرعة
- سجل مستقل لكل شبكة مع إحصائيات شاملة
- فصل كامل بين استهلاك Wi-Fi، بيانات الهاتف، و Hotspot

### 🎯 حدود الاستهلاك والتنبيهات
- حدود مستقلة لكل شبكة (يومي، أسبوعي، شهري، سنوي، مخصص)
- وحدات مرنة: KB، MB، GB، TB
- تنبيهات متعددة المستويات: 80%، 90%، 100%
- إجراءات حظر تلقائية عند تجاوز الحد

### 🛡️ نظام الحظر الذكي
- استخدام VPNService محلي لحظر حركة الإنترنت
- حظر انتقائي للشبكة المتجاوزة فقط
- عدم التأثير على الشبكات الأخرى
- تسجيل أحداث الحظر مع إمكانية الإلغاء من الإدارة

### 📈 لوحة معلومات تفاعلية
- دائرة استهلاك اليوم مع نسبة التقدم
- بطاقات منفصلة لكل نوع اتصال
- سرعة التحميل والرفع الحالية
- رسوم بيانية احترافية (خطوط، أعمدة، دائري)
- تفاعل مع الرسوم البيانية لعرض التفاصيل

### 📱 مراقبة التطبيقات
- ترتيب التطبيقات حسب الاستهلاك
- فصل استهلاك كل تطبيق حسب نوع الشبكة
- نسبة مساهمة كل تطبيق في الاستهلاك الكلي
- صلاحية Usage Access لبيانات دقيقة

### 📅 التقارير والفترات الزمنية
- فترات محددة مسبقاً: 24 ساعة، 7 أيام، 30 يوماً، 90 يوماً، 12 شهراً
- فترات مخصصة من تاريخ إلى تاريخ
- مقارنة بين فترتين زمنيتين
- إحصائيات مفصلة: متوسط، أعلى يوم، أقل يوم، أيام الاتصال

### 📄 تصدير التقارير
- تقارير PDF احترافية مع دعم RTL للعربية
- تضمين الرسوم البيانية والجداول
- تصدير CSV للبيانات الخام
- نسخ احتياطي واستعادة قاعدة البيانات

### 🎨 واجهة مستخدم متميزة
- Material 3 مع Jetpack Compose
- وضع داكن وفاتح مع تبديل فوري
- دعم كامل للغة العربية و RTL
- تصميم متجاوب لجميع أحجام الشاشات
- حركات انتقالية سلسة

### 🔒 الأمان والخصوصية
- تطبيق Offline First - لا إرسال بيانات للخارج
- لا إعلانات، لا تتبع
- لا يتطلب Root
- صلاحيات محدودة وضرورية فقط
- تشفير البيانات الحساسة

## المتطلبات التقنية

- **Android 10 (API 29)** كحد أدنى
- **Android 14 (API 34)** كهدف
- **Kotlin** مع **Jetpack Compose**
- **Room Database** للتخزين المحلي
- **WorkManager** للمهام الخلفية
- **Foreground Service** للمراقبة المستمرة
- **VPNService** للحظر الانتقائي
- **Hilt** للـ Dependency Injection

## الصلاحيات المطلوبة

| الصلاحية | الغرض |
|-----------|-------|
| `INTERNET` | اتصال بالإنترنت (للـ VPN) |
| `ACCESS_NETWORK_STATE` | معرفة حالة الشبكة |
| `ACCESS_WIFI_STATE` | قراءة معلومات Wi-Fi |
| `CHANGE_WIFI_STATE` | إدارة اتصالات Wi-Fi |
| `READ_PHONE_STATE` | معرفة نوع اتصال البيانات |
| `FOREGROUND_SERVICE` | خدمة مراقبة في الخلفية |
| `FOREGROUND_SERVICE_DATA_SYNC` | مزامنة البيانات |
| `FOREGROUND_SERVICE_NETWORK_MONITORING` | مراقبة الشبكة |
| `WAKE_LOCK` | منع النوم أثناء المراقبة |
| `RECEIVE_BOOT_COMPLETED` | تشغيل تلقائي عند الإقلاع |
| `POST_NOTIFICATIONS` | إظهار التنبيهات |
| `PACKAGE_USAGE_STATS` | إحصائيات استخدام التطبيقات |
| `MANAGE_EXTERNAL_STORAGE` | حفظ التقارير |
| `BIND_VPN_SERVICE` | خدمة VPN للحظر |
| `QUERY_ALL_PACKAGES` | قائمة التطبيقات المثبتة |

## بناء التطبيق

### المتطلبات المسبقة
- Android Studio Koala أو أحدث
- JDK 17
- Android SDK 34

### خطوات البناء

```bash
# استنساخ المشروع
git clone <repository-url>
cd CAPAbdElslam

# مزامنة Gradle
./gradlew sync

# تنظيف وبناء
./gradlew clean assembleRelease

# موقع ملف APK
app/build/outputs/apk/release/app-release.apk
```

### توقيع APK
يتم توقيع APK تلقائياً باستخدام Keystore في `app/keystore/release.keystore`.

لإنشاء Keystore جديد:
```bash
keytool -genkeypair -v -keystore app/keystore/release.keystore -alias release \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -storepass capabdelslam2024 -keypass capabdelslam2024 \
  -dname "CN=CAP.AbdElslam, OU=Development, O=CAP.AbdElslam, L=Cairo, ST=Cairo, C=EG"
```

متغيرات البيئة المطلوبة:
```bash
export KEYSTORE_PASSWORD=capabdelslam2024
export KEY_PASSWORD=capabdelslam2024
```

## هيكل المشروع

```
CAPAbdElslam/
├── app/
│   ├── src/main/
│   │   ├── java/com/capabdelslam/internetmonitor/
│   │   │   ├── database/          # Room entities, DAOs, Database
│   │   │   ├── di/                # Hilt modules
│   │   │   ├── monitoring/        # Network monitoring engine
│   │   │   ├── presentation/      # Compose UI screens
│   │   │   │   ├── admin/         # Admin screens
│   │   │   │   ├── appusage/      # App usage screen
│   │   │   │   ├── login/         # Login screens
│   │   │   │   ├── main/          # Main dashboard
│   │   │   │   ├── settings/      # Settings screen
│   │   │   │   └── statistics/    # Statistics screen
│   │   │   ├── reports/           # PDF report generator
│   │   │   ├── security/          # Auth & encryption
│   │   │   ├── vpn/               # VPN blocking service
│   │   │   ├── ui/theme/          # Material 3 theme
│   │   │   ├── CAPApplication.kt  # Application class
│   │   │   └── MainActivity.kt    # Main activity
│   │   ├── res/                   # Resources
│   │   └── AndroidManifest.xml
│   ├── build.gradle.kts
│   ├── proguard-rules.pro
│   └── keystore/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
└── README.md
```

## الاختبارات

```bash
# Unit Tests
./gradlew test

# Instrumented Tests
./gradlew connectedAndroidTest

# Lint
./gradlew lint
```

## الترخيص

هذا المشروع مرخص تحت رخصة MIT - راجع ملف LICENSE للتفاصيل.

## المساهمة

المساهمات مرحبة! يرجى قراءة CONTRIBUTING.md للإرشادات.

## التواصل

- **المطور**: CAP.AbdElslam
- **البريد الإلكتروني**: support@capabdelslam.com
- **الموقع**: https://capabdelslam.com

---

**ملاحظة**: هذا التطبيق مصمم للاستخدام الشخصي والتعليمي. تأكد من الامتثال للقوانين المحلية عند استخدام ميزات الحظر والمراقبة.