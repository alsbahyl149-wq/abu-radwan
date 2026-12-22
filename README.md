# موقع أبو رضوان | دليل التشغيل والتعديل

الموقع صفحة عربية ثابتة. لا يحتاج إلى Node.js أو قاعدة بيانات أو تسجيل.

**الرابط المباشر:** https://abu-radwan.netlify.app
**المستودع:** https://github.com/alsbahyl149-wq/abu-radwan (النشر التلقائي إلى Netlify عند كل دفع إلى `main` عبر GitHub Actions).

## ١. المعاينة على جهازك

1. فك ضغط الملف كاملًا. افتح مجلد `abu-radwan`، ثم افتح `public/index.html` في المتصفح. لا تفصل الملف عن مجلد `public` حتى تظهر الصور والخطوط. إذا ظهر خط مختلف عند الفتح المباشر، استخدم طريقة الرابط المحلي أدناه.
2. للمعاينة كرابط محلي، تحتاج إلى Python 3. نفّذ الأمر التالي من داخل `abu-radwan`:

   ```bash
   python -m http.server 8080 --bind 127.0.0.1 --directory public
   ```

   افتح `http://127.0.0.1:8080`. في بعض الأجهزة استخدم `python3` بدل `python`. أوقف الخادم بـ `Ctrl+C`.
3. صغّر نافذة المتصفح لترى شريط الاتصال وواتساب الخاص بالجوال. الضغط على واتساب يفتح مسودة قابلة للتعديل، ولا يرسلها تلقائيًا. زر الاتصال يحتاج جهازًا يدعم روابط الهاتف.

## ٢. أين تعدّل؟

| الملف | ماذا يحتوي؟ |
|---|---|
| `public/index.html` | أقسام الصفحة، النصوص، روابط الاتصال وواتساب والخريطة، العنوان والوصف وبيانات الخدمة لمحركات البحث. |
| `public/styles.css` | الألوان في `:root`، الخطوط، تصميم الأقسام، والاستجابة للجوال. |
| `public/assets/` | نسخ WebP من الصور الأصلية وصورتين توضيحيتين جديدتين، أيقونة الموقع، والخطوط المحلية مع ترخيصها. |
| `netlify.toml` | إعدادات نشر Netlify: مجلد النشر `public` دون خطوة بناء. |
| `vercel.json` | إعدادات نشر المجلد `public` إن أردت لاحقًا النشر على Vercel أيضًا. |

إذا غيّرت رقم الهاتف، حدّث الرقم الظاهر والمكرر، وروابط `tel:` وواتساب، والرقم في بيانات الخدمة أعلى `index.html`. إذا استبدلت صورة الواجهة، حدّث نسختيها العادية والصغيرة وخصائص `srcset` و`width` و`height` والنص البديل عند الحاجة. الصور توضيحية وليست أعمال تركيب منفّذة.

صور الأمثلة الجديدة هي `lock-fingerprint-illustrative.webp` و`lock-keypad-illustrative.webp`. أُنشئت خصيصًا للموقع وتصور تصاميم عامة غير مرتبطة بعلامة تجارية. لا تعرض أعمال تركيب فعلية أو موديلات متوفرة لدى أبو رضوان. تظهر في قسم التركيب والتوافق، ولم تُستبدل أي من الصور السابقة.

## ٣. النشر والمزامنة

الموقع منشور حاليًا على Netlify: https://abu-radwan.netlify.app

- **مزامنة تلقائية:** أي دفع (`push`) إلى الفرع `main` في https://github.com/alsbahyl149-wq/abu-radwan يشغّل GitHub Actions (`.github/workflows/deploy.yml`) الذي ينشر المجلد `public` إلى Netlify إنتاجيًا.
- **نشر يدوي:** من جذر المشروع، مع مفتاح Netlify الشخصي:

  ```powershell
  $env:NETLIFY_AUTH_TOKEN="<token>"
  npx netlify-cli deploy --prod --dir=public
  ```

- رابط الموقع والـ `canonical` و`sitemap.xml` و`robots.txt` مضبوطة على `https://abu-radwan.netlify.app`. إن أضفت نطاقًا مخصصًا لاحقًا، حدّثها كلها في `public/index.html` و`public/robots.txt` و`public/sitemap.xml`.
- الموقع مضاف إلى Google Search Console (حساب alsbahyl149@gmail.com) مع إرسال `sitemap.xml` وطلب الفهرسة.

[مرجع Netlify الرسمي](https://docs.netlify.com/) · [مرجع Vercel الرسمي لإعدادات البناء](https://vercel.com/docs/builds/configure-a-build)
