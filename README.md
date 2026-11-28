# Stronghold III — Android (Native ARM64 Port)

**Developed & Maintained by Sehil Lamine**

مشغّل ومحرك توافق أصلي (ARM64) لتشغيل لعبة **Stronghold 3** على هواتف أندرويد مباشرةً بأداء عالٍ دون الحاجة لمحاكيات سطح مكتب ثقيلة، مع واجهة تحكّم لمسية ودعم كامل للغة العربية.

A native ARM64 compatibility runtime and launcher for running **Stronghold 3** on Android devices using FEXCore JIT, Vulkan (DXVK), and AAudio, featuring touch/keyboard controls and full Arabic UI support.

---

## المميزات | Key Features

* **محرك ترجمة أصلي (FEXCore ARM64 JIT):** تنفيذ مباشر لشفرة x86 بأداء مستقر على معالجات أندرويد 64-بت.
* **رسوميات Vulkan عبر DXVK:** ترجمة Direct3D 9 إلى Vulkan مع تفعيل ذاكرة التخزين المؤقت للمظلّلات (`DXVK_STATE_CACHE`) لتسريع التحميل.
* **تحكّم لمسي ولوحة مفاتيح مدمجة:** دعم كامل للمس، عجلة التقريب، وإدخال لوحة المفاتيح دون توقّف اللعبة.
* **استئناف فوري بدون إعادة تحميل:** إمكانية الخروج والعودة للتطبيق مع الحفاظ على الجلسة في الذاكرة.
* **دعم اللغة العربية:** واجهة «بوابة القلعة» بالعربية مع دعم ترميز النصوص العربية داخل المحرك.

---

## المتطلبات | Requirements

| المكوّن / Component | الحد الأدنى / Minimum |
| :--- | :--- |
| **النظام / OS** | Android 8.0+ (API 26+) |
| **المعمارية / ABI** | `arm64-v8a` (64-bit) |
| **الرسوميات / GPU** | Vulkan 1.1+ |
| **ملفات اللعبة / Game Data** | نسختك القانونية من لعبة Stronghold 3 للحاسوب (غير مضمّنة) |

---

## النسخ المتوافقة | Compatible Game Versions

| نسخة اللعبة (PC) / Game Edition | التوافق / Status | ملاحظات / Notes |
| :--- | :--- | :--- |
| **Stronghold 3 Gold (GOG / DRM-Free)** | **متوافقة بالكامل (مُوصى بها)** / Fully Compatible | الخيار الأفضل لخلوّ `Stronghold3.exe` من أي تشفير إضافي |
| **Stronghold 3 Gold (Steam)** | **متوافقة** / Compatible | محاكاة `steam_api.dll` مدمجة؛ يُشترط ألا يكون `Stronghold3.exe` مشفّراً بحماية SteamStub |
| **Stronghold 3 القديمة (v1.0 قبل Gold)** | **غير مضمونة** / Not Guaranteed | اختلافات في مكتبات المحرك والملفات عن إصدار Gold النهائي |

---

## طريقة التثبيت | Installation

1. حمّل أحدث نسخة موقّعة **`Stronghold3-Android-v1.0-signed.apk`** من قسم **Releases**.
2. *(مهم)* إذا كنت تثبّت التطبيق فوق نسخة تجريبية قديمة، احذف النسخة القديمة أولاً (دون حذف مجلد بيانات اللعبة).
3. انسخ ملفات نسختك القانونية من **Stronghold 3 Gold (PC)** إلى المسار:
   `/sdcard/Download/gamedata/Stronghold3/`
4. تأكّد من وجود ملف التشغيل التنفيذي في المسار الدقيق التالي:
   `/sdcard/Download/gamedata/Stronghold3/bin/win32_release/Stronghold3.exe`
5. افتح تطبيق **Stronghold III** وامنحه صلاحية الوصول للتخزين لبدء التشغيل.

---

## التحقّق من الأصالة | Official Signature Verification

للتأكّد من أن ملف الـ APK أصلي ولم يتم التلاعب به أو تعديله من جهة خارجية، تحقّق من تطابق بصمة شهادة التوقيع (`SHA-256`) التالية:

* **Signer:** `CN=Sehil Lamine, OU=Stronghold III Android, O=Sehil Lamine, C=FR`
* **SHA-256:** `58:63:D6:75:05:72:B9:FF:48:17:B3:EB:CC:83:6E:2D:92:15:73:1E:2C:9D:A1:80:37:9F:DF:97:D9:99:F9:F1`

---

## إخلاء مسؤولية وحقوق الملكية | Legal & License

* هذا المشروع **مغلق المصدر** وجميع حقوقه محفوظة للمطوّر **Sehil Lamine** — راجع ملف [`LICENSE`](LICENSE).
* لا يحتوي هذا المستودع أو ملف الـ APK على أي ملفات أو أصول محمية بحقوق النشر من لعبة *Stronghold 3* (جميع حقوق اللعبة الأصلية مملوكة لـ **FireFly Studios**).
