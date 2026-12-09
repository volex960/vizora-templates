# VIZORA — متجر القوالب

صفحة واحدة بيعرض فيها VIZORA القوالب اللي بيبنيها، وبيتباع منها على واتساب.
كل منتج ليه باقته أو باقتين حسب المنتج نفسه، والأسعار والحقوق بتظهر في قسم الباقات جوه صفحة المنتج.

- عربي أولًا مع زر تبديل للإنجليزي (اللينك الإنجليزي: `?lang=en`).
- صفحة لكل قالب بلينك مستقل: `#/product/<slug>`.
- موبايل أولًا، من غير أي مكتبات أو خطوط أو سكربتات خارجية.
- كل المنتجات والأسعار في ملف واحد: `products.js`.

## الملفات

```
index.html        الواجهة: التصميم، التبديل بين العربي والإنجليزي، صفحة القالب
products.js       بيانات المنتجات والأسعار (الملف اللي بيتعدل)
demo-desktop.webp صورة من الديمو الحي (قالب الوظائف)
dashboard.webp    صورة من لوحة التحكم
```

## إضافة منتج

افتح `products.js` وزوّد كائن في `VIZORA_PRODUCTS`:

```js
{
  slug: "school",                       // بيستخدم في لينك صفحة المنتج
  status: "live",                       // "live" = كارت كامل، "soon" = قايمة «قريبًا»
  name_ar: "قالب موقع مدرسة", name_en: "School website template",
  category_ar: "قالب موقع", category_en: "Website template",
  tagline_ar: "سطر واحد.", tagline_en: "One line.",
  bullets_ar: ["...", "...", "...", "..."], bullets_en: ["..."],
  preview_url: "https://volex960.github.io/school/",
  demo_url: "https://volex960.github.io/school/demo/",
  demo_note_ar: "الديمو يعمل ببيانات وهمية ولا يحتاج تسجيل.",
  demo_note_en: "The demo runs on sample data and needs no sign-up.",
  thumbnail: "https://volex960.github.io/school/store/thumbnail-1200x900.png",
  screenshots: [
    "https://volex960.github.io/school/store/shot-1.png",
    "https://volex960.github.io/school/store/shot-2.png"
  ],
  repo_url: "https://github.com/volex960/school",
  stack: "HTML · CSS · JavaScript",
  pages: 5,
  licence_ar: "MIT", licence_en: "MIT",
  not_included_ar: ["الاستضافة أو الدومين"], not_included_en: ["Hosting or a domain"],
  tiers: tiers(450, 1000),              // أو عدّل السطور بتمرير {standard: [...], full: [...]}
  order_message_ar: "مرحبًا VIZORA، عايز أشتري {product} — باقة «{package}» ({price} ج.م). ممكن تفاصيل الدفع؟"
}
```

- `{product}` و`{package}` و`{price}` بتتبدل أوتوماتيك في رسالة الواتساب، فكل زرار
  بيوصل بالباقة والسعر الصح.
- الحقول الإنجليزية اختيارية: لو مش موجودة، الصفحة الإنجليزية بتستخدم العربي.
- رسالة الواتساب: `order_message_ar` للصفحة العربي، و`order_message_en` اختياري للصفحة
  الإنجليزية (لو مش موجود، الصفحة الإنجليزية بتبعت رسالة إنجليزي جاهزة من غير اسم منتج إنجليزي).
- `status: "soon"` بيخلي المنتج يظهر في قايمة «قريبًا» من غير سعر ولا زرار، لحد ما
  يكون ليه صفحة حقيقية.

## تغيير الأسعار

- سعر كل باقة: `tiers(egp_standard, egp_full)` أو `price_egp` / `price_usd` جوه الباقة.
- الدولار بيتحسب تقريبي بسعر `RATE` في أول `products.js` (54 ج.م).
- رمز العملة: `SITE.currency.local` في `index.html` (`ج.م` / `EGP`).

## الدفع

`SITE.payment` في `index.html` فاضي عن قصد:

```js
payment: { local: "", international: "" }
```

طول ما هو فاضي، الصفحة بتقول إن طريقة الدفع بتتأكد على واتساب. لو حطيت نص
(رقم محفظة أو طريقة تحويل)، هيظهر تلقائيًا في قسم «إزاي بتشتري».

## النشر

GitHub Pages من فرع `main`، من الجذر (root). مفيش خطوة بناء.

## ملاحظات

- صور قالب الوظائف من الديمو الحي: https://volex960.github.io/auto-jobs-blogger/demo/
- القالب مفتوح المصدر بترخيص MIT: https://github.com/volex960/auto-jobs-blogger
- الإيميل اللي بيستقبل الطلبات: volex131@gmail.com
