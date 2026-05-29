# شهد & عبد الرحمن — موقع الخطوبة 💛

## ملفات المشروع

```
index.html      ← الموقع الكامل
manifest.json   ← إعدادات PWA
sw.js           ← Service Worker
README.md       ← هذا الملف
```

## كيفية الاستخدام

### 1. رفع الصور في الكاروسيل
في `index.html`، ابحث عن كل `<div class="photo-placeholder">` واستبدلها بـ:
```html
<img src="photo1.jpg" alt="صورتنا" style="width:100%;height:100%;object-fit:cover;">
```

### 2. إضافة الفيديو
ابحث عن `<div class="ring-animation">` واستبدله بـ:
```html
<video autoplay muted loop playsinline style="width:100%;height:100%;object-fit:cover;opacity:0.4;">
  <source src="ring-video.mp4" type="video/mp4">
</video>
```

### 3. إضافة الموسيقى
ابحث عن السطر المعلّق `<!-- <source src="music.mp3"> -->` وفعّله بعد وضع ملف الموسيقى.

### 4. تعديل الموقع في الخريطة
ابحث عن iframe الخريطة وغيّر إحداثيات `q=30.0444,31.2357` بإحداثيات القاعة الحقيقية.

## النشر على GitHub Pages

1. أنشئ Repository جديد
2. ارفع جميع الملفات
3. فعّل GitHub Pages من Settings → Pages → Branch: main

## PWA — التثبيت كتطبيق

الموقع يدعم التثبيت كتطبيق على iPhone وAndroid تلقائياً عند فتحه من المتصفح.

## الميزات المدمجة

- ✅ Dark / Light Mode
- ✅ Countdown Timer (٢٦ يونيو ٢٠٢٦)
- ✅ Carousel مع Swipe للموبايل
- ✅ تذكير بالإشعارات (بعد إذن المستخدم فقط)
- ✅ تحميل ملف .ics للتقويم (Google + Apple)
- ✅ خريطة Google Maps
- ✅ PWA + Service Worker
- ✅ Animations تعمل تلقائياً
