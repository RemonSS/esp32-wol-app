# استضافة Telegram Mini App مجاناً للأبد في دقيقتين (بدون سيرفر Backend)

ملف `index.html` في هذا المجلد هو تطبيق **Telegram Mini App** كامل يعمل 100% من هاتفك بدون أي سيرفر خلفي أو قاعدة بيانات أو بطاقة ائتمان.

---

## الطريقة الأسهل: عبر GitHub Pages (مجاناً للأبد)
1. افتح حسابك على [GitHub](https://github.com) واضغط **New Repository** (مثلاً باسم `esp32-wol-app`) واجعله **Public**.
2. اضغط **Add file → Upload files** وارفع ملف **`index.html`** فقط الموجود في هذا المجلد، ثم اضغط **Commit changes**.
3. ادخل **Settings → Pages**:
   - تحت **Source** اختر **Deploy from a branch**.
   - اختر الفرع **`main`** والمجلد **`/ (root)`** ثم اضغط **Save**.
4. بعد دقيقة واحدة سيظهر لك رابط `HTTPS` دائم بهذا الشكل:
   ```text
   https://<YourGitHubUsername>.github.io/esp32-wol-app/
   ```

## بديل سريع آخر: Cloudflare Pages (سحب وإفلات بدون Git!)
1. ادخل [Cloudflare Pages](https://pages.cloudflare.com) → **Create → Pages → Direct Upload**.
2. اسحب مجلد `mini_app` كاملاً واضغط **Deploy site** فتحصل فوراً على رابط `https://esp32-wol-app.pages.dev/`.

---

## ربط الرابط بالـ ESP32 (في ثانية واحدة!)
أرسل هذا الأمر مباشرة إلى بوتك على تيليجرام (من حساب الأدمن الرئيسي 👑):
```text
/setwebapp https://<YourGitHubUsername>.github.io/esp32-wol-app/
```
*(أو ألصق الرابط في تبويب **⚙️ النظام** داخل صفحة الويب المحلية للقطعة).*

سيظهر فوراً زر **`📱 فتح لوحة التحكم (Mini App)`** في أعلى الكيبورد السفلية داخل تيليجرام!
> **الخصوصية 100%:** لا يحتوي `index.html` على أي كلمات سر أو توكنات أو IP خاص بك؛ الـ ESP32 يمرّر بيانات أجهزتك داخل `#s=` في الرابط (لا يُرسل لسيرفرات GitHub أبداً) ويعود الأمر مشفّراً عبر تيليجرام نفسه (`web_app_data`).
