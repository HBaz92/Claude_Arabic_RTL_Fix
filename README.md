# <img src="https://claude.ai/favicon.ico" width="28" style="vertical-align:middle"/> Claude Arabic RTL Fix

![Version](https://img.shields.io/badge/version-v1.0.1-blue)
![Manifest](https://img.shields.io/badge/manifest-v3-orange)
![License](https://img.shields.io/badge/license-MIT-green)

امتداد بسيط للمتصفح يُصلح اتجاه النصوص العربية (RTL) على موقع [claude.ai](https://claude.ai).

---

## معاينة

| قبل الإصلاح ❌ | بعد الإصلاح ✅ |
|:-:|:-:|
| ![before](screenshots/before.png) | ![after](screenshots/after.jpg) |

---

## المشكلة

عند كتابة نصوص عربية على Claude.ai، يظهر النص بشكل غير صحيح من اليسار إلى اليمين (LTR) بدلاً من اليمين إلى اليسار (RTL).

## الحل

يُطبّق هذا الامتداد CSS بسيط يُعيد ضبط اتجاه النصوص تلقائيًا عند تحميل الصفحة، مع الحفاظ على اتجاه LTR لكتل الكود البرمجي.

---

## التثبيت

### Chrome / Edge / Brave

1. حمّل أو استنسخ هذا المستودع
   ```bash
   git clone https://github.com/HBaz92/Claude_Arabic_RTL_Fix.git
   ```
2. افتح المتصفح واذهب إلى `chrome://extensions/`
3. فعّل **وضع المطور** (Developer mode)
4. اضغط **"تحميل غير مضغوط"** (Load unpacked)
5. اختر مجلد المستودع

---

## الملفات

| الملف | الوصف |
|-------|-------|
| `manifest.json` | إعدادات الامتداد (Manifest v3) |
| `rtl.css` | قواعد CSS لإصلاح الاتجاه |

---

## كيف يعمل

```css
/* يُطبّق RTL على عناصر النص الرئيسية */
.pb-3, .break-words, .grid-rows-[auto_auto] {
    direction: rtl;
}

/* يُبقي كتل الكود بالاتجاه الطبيعي LTR */
code, .code-block__code, .font-small {
    direction: ltr;
}
```

---

## الإصدارات

| الإصدار | التغييرات |
|---------|-----------|
| v1.0.1  | الإصدار الأول |

---

## الترخيص

[MIT](LICENSE)
