# سيكيورتي موقع dhihar.tech — ملفات التطبيق على الاستضافة

الحالة: مجهّزة للمعاينة المعتمدة، **لم تُنشر** ولم يُعدَّل الموقع الحي.

## ما طُبّق في المعاينة نفسها (`../home-preview.html`)
- **CSP عبر meta tag** في أول `<head>`: `default-src 'self'`، و`object-src 'none'`، و`base-uri/form-action 'self'`، و`connect/media/font/img 'self'` (الصور تسمح أيضًا `data:`)، و`worker-src 'none'`، و`upgrade-insecure-requests`.
- لا JavaScript تنفيذي في الصفحة أصلًا (فقط JSON-LD للبيانات المنظمة)، ولا سكربتات أو خطوط أو صور خارجية، ولا أي طلب خارجي عند التحميل (حُذف `preconnect` لواتساب). الأنماط والـJSON-LD داخلية ومسموحة ببصمة `sha256` دقيقة بدل `'unsafe-inline'`.
- حُوّلت كل `style="..."` الداخلية إلى كلاسات، حتى تعمل CSP الصارمة دون كسر التصميم أو حركة المكتب الافتراضي.
- كل روابط واتساب الخارجية `rel="noopener noreferrer"`، ولا يوجد `target="_blank"` ولا نماذج ولا iframes.
- `referrer` meta: `strict-origin-when-cross-origin`.
- ملاحظة: `frame-ancestors` لا تعمل عبر meta tag؛ تُفعَّل فقط من ترويسات الاستضافة أدناه.

## ملفات الاستضافة (اختر حسب المنصة)
| الملف | المنصة | طريقة التفعيل عند النشر |
|---|---|---|
| `_headers` | Cloudflare Pages / Netlify | يوضع في جذر الموقع المنشور بجانب `index.html` |
| `.htaccess` | Apache 2.4 | يُدمج مع أي `.htaccess` موجود (لا يُستبدل أعمى)؛ يتطلب `mod_headers` وأن تسمح الاستضافة به |
| `nginx-http-map.conf` + `nginx-server-security.conf` | nginx | الأول داخل `http {}` والثاني داخل `server {}` الخاص بـHTTPS، ثم `nginx -t` وإعادة تحميل |

## الترويسات المفعّلة عند النشر
- `Content-Security-Policy` كما أعلاه + `frame-ancestors 'none'` — **مقصورة على الصفحة الرئيسية** (`/` و`/index.html`) لأن بصماتها تطابق المعاينة حرفيًا. قبل تعميمها على `/*` يجب تدقيق بقية الصفحات: أي أنماط/سكربتات داخلية فيها تحتاج بصماتها أو نقلها لملفات خارجية، وإلا ستُحظر.
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy`: إغلاق الكاميرا والميكروفون والموقع الجغرافي والدفع وUSB وغيرها؛ `fullscreen` و`picture-in-picture` و`publickey-credentials-get` للموقع نفسه فقط.
- `X-Frame-Options: DENY` (احتياط للمتصفحات القديمة بجانب `frame-ancestors`).
- `Cross-Origin-Opener-Policy: same-origin` و`Cross-Origin-Resource-Policy: same-origin` و`X-Permitted-Cross-Domain-Policies: none`.
- `Strict-Transport-Security: max-age=31536000; includeSubDomains` — قبل التفعيل تأكد أن كل النطاقات الفرعية تعمل HTTPS؛ لا `preload` مقصودًا حتى لا يصعب التراجع.
- Apache فقط: `Options -Indexes` لمنع سرد المجلدات.

## صيانة البصمات
أي تعديل على كتلة `<style>` أو JSON-LD في المعاينة يغيّر بصمتها وستُحظر حتى تُحدَّث. شغّل:
`python3 update-csp-hashes.py`
فيحدّث meta المعاينة وملفات الاستضافة معًا.

## تحقق قبل/بعد النشر
1. افتح المعاينة محليًا وتأكد من سلامة التصميم وحركة المكتب وروابط واتساب، وخلو وحدة تحكم المتصفح من أخطاء CSP.
2. بعد النشر افحص ترويسات `https://dhihar.tech/` (مثلًا `curl -I`) وتأكد من وصول CSP وبقية الترويسات مرة واحدة دون تكرار أو تعارض مع إعدادات سابقة.
3. جرّب تضمين الصفحة في iframe خارجي — يجب أن يُرفض.
4. إن أُضيفت لاحقًا تحليلات أو خطوط أو فيديوهات خارجية، أضف نطاقاتها صراحة إلى CSP بدل فتحها بـ`'unsafe-inline'` أو `*`.
