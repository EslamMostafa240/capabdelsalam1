# دليل بناء APK باستخدام Codemagic / GitHub Actions

هذا الدليل يشرح كيفية الحصول على ملف `CAP.AbdElslam.apk` جاهز للتثبيت **دون تثبيت Android Studio** على جهازك.

---

## 🚀 الطريقة الأسرع: GitHub Actions (مجاني 100%)

### الخطوة 1: إنشاء مستودع GitHub
1. ادخل على [github.com](https://github.com) وسجل دخول
2. اضغط **New repository** → اسم: `CAPAbdElslam` → **Public** → **Create repository**

### الخطوة 2: رفع المشروع
```bash
# في مجلد المشروع على جهازك:
cd "C:\Users\Elmistro\AppData\Local\Claude-3p\local-agent-mode-sessions\b2f07873\00000000\0827214c\outputs\CAPAbdElslam"

git init
git add .
git commit -m "Initial commit: CAP.AbdElslam complete source"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/CAPAbdElslam.git
git push -u origin main
```
*استبدل `YOUR_USERNAME` باسم مستخدمك على GitHub*

### الخطوة 3: إضافة أسرار التوقيع (Secrets)
في GitHub، اذهب إلى: **Settings → Secrets and variables → Actions → New repository secret**

أضف هذه **4 أسرار** (Values):

| Name | Value |
|------|-------|
| `KEYSTORE_BASE64` | (محتوى ملف keystore مشفر بـ Base64 - راجع الخطوة 4) |
| `KEYSTORE_PASSWORD` | `capabdelslam2024` |
| `KEY_ALIAS` | `release` |
| `KEY_PASSWORD` | `capabdelslam2024` |

### الخطوة 4: إنشاء Keystore وتحويله لـ Base64
```bash
# على جهازك (يتطلب Java):
keytool -genkeypair -v -keystore release.keystore -alias release \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -storepass capabdelslam2024 -keypass capabdelslam2024 \
  -dname "CN=CAP.AbdElslam, OU=Development, O=CAP.AbdElslam, L=Cairo, ST=Cairo, C=EG"

# تحويل لـ Base64 (Linux/Mac/Git Bash):
base64 -w 0 release.keystore

# أو على PowerShell:
[Convert]::ToBase64String([IO.File]::ReadAllBytes("release.keystore"))
```
**انسخ الناتج بالكامل** وضعه في Secret `KEYSTORE_BASE64`

### الخطوة 5: تشغيل البناء
1. اذهب إلى تبويب **Actions** في مستودعك
2. اختر **Build Release APK** → **Run workflow** → **Run workflow**
3. انتظر 3-5 دقائق
4. ستجد الـ APK في:
   - **Artifacts** (أعلى الصفحة) → `CAP.AbdElslam-release-apk`
   - أو في **Releases** إذا عملت tag: `git tag v1.0.0 && git push origin v1.0.0`

---

## ☁️ الطريقة الأسهل: Codemagic.io (واجهة رسومية)

### 1. التسجيل والربط
1. ادخل [codemagic.io](https://codemagic.io) → **Sign up with GitHub**
2.Authorize للوصول لمستودعاتك

### 2. إضافة التطبيق
1. اضغط **Add application** → اختر مستودع `CAPAbdElslam`
2. اختر **Android** → **Next**

### 3. إعداد متغيرات البيئة (Environment Variables)
في تبويب **Environment variables** أضف:

| Variable name | Value | Secure |
|---------------|-------|--------|
| `KEYSTORE_BASE64` | (نفس القيمة من الخطوة 4 أعلاه) | ✅ Yes |
| `KEYSTORE_PASSWORD` | `capabdelslam2024` | ✅ Yes |
| `KEY_PASSWORD` | `capabdelslam2024` | ✅ Yes |
| `EMAIL_RECIPIENT` | `your-email@example.com` | ❌ No |

### 4. إضافة مجموعة Keystore
1. اذهب إلى **Teams → Environment variable groups** → **Add group**
2. اسم: `keystore_credentials`
3. أضف نفس المتغيرات أعلاه

### 5. بدء البناء
1. اضغط **Start build** → اختر **android-build** workflow
2. انتظر 5-10 دقائق
3. ستحصل على:
   - إيميل برابط التحميل
   - APK في تبويب **Artifacts** على Codemagic

---

## 📱 التحقق من الـ APK المنتج

بعد التحميل، تحقق من:
```bash
# على جهازك (يتطلب apksigner من Android SDK):
apksigner verify --print-certs CAP.AbdElslam-v1.apk

# أو ارفعه على:
# https://apk.vercel.app/ أو https://www.apkanalyzer.com/
```

---

## 🔑 كلمات المرور الافتراضية في التطبيق

| الدور | كلمة المرور |
|-------|------------|
| **Admin** | `454107650` |
| **User** | `123456` |

---

## 🆘 استكشاف الأخطاء

| المشكلة | الحل |
|----------|-------|
| `Keystore not found` | تأكد من إضافة `KEYSTORE_BASE64` بشكل صحيح |
| `Keystore password incorrect` | تحقق من `KEYSTORE_PASSWORD` و `KEY_PASSWORD` |
| `Build failed` | راجع تبويب **Logs** في GitHub Actions / Codemagic |
| `APK not installing` | تأكد من تفعيل "Install unknown apps" على الهاتف |

---

## 📞 تحتاج مساعدة؟

إذا واجهت أي مشكلة:
1. راجع **Logs** البناء في GitHub Actions أو Codemagic
2. تأكد من أن جميع الـ Secrets مضافة بشكل صحيح
3. جرب بناء Debug أولاً: workflow `build-debug` لا يحتاج Keystore

---

**النتيجة النهائية**: ملف `CAP.AbdElslam.apk` موقع وجاهز للتثبيت على أي جهاز Android 10+.