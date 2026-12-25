<div dir="rtl">

<div align="center">
  <h1>DELIVA (دلیوا) — نمایش عمومی پروژه</h1>
  <p><strong>پلتفرم چندنقشی دریافت، هماهنگی و تحویل غذای رزروشده دانشگاه صنعتی اصفهان</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Access-Public%20Showcase%20%28No%20Source%20Code%29-blue" />
    <img src="https://img.shields.io/badge/Frontend-Next.js%2016%20%7C%20React%2019%20%7C%20TS-000000?logo=nextdotjs&logoColor=white" />
    <img src="https://img.shields.io/badge/Backend-Django%205.2%20LTS%20%7C%20DRF-092E20?logo=django&logoColor=white" />
    <img src="https://img.shields.io/badge/DB-PostgreSQL-4169E1?logo=postgresql&logoColor=white" />
  </p>
  <p><strong>فارسی</strong> | <a href="README.md">English Version</a></p>
</div>

> **توجه:** این مخزن یک **معرفی عمومی (Showcase)** است و فقط شامل تصاویر، اطلس صفحات، گرافیک برند و مستندات معماری است. **سورس‌کد در مخازن خصوصی (`DelivaFront` و `DelivafoodBackend`) نگهداری می‌شود.**

---

## پیش‌نمایش تصاویر

| نمایش رابط کاربری ۱ | نمایش رابط کاربری ۲ |
| :---: | :---: |
| ![دلیوا ۱](images/deliva-ui-showcase-1.png) | ![دلیوا ۲](images/deliva-ui-showcase-2.png) |

| کانسپت تحویل | مسیر دانشگاه | صحنه کوله‌پشتی |
| :---: | :---: | :---: |
| ![پیک](images/deliva-delivery-ride.png) | ![مسیر](images/deliva-campus-route.png) | ![کوله‌پشتی](images/deliva-backpack-scene.png) |

### اطلس صفحات (همه نقش‌ها)

| عمومی و ورود | دانشجو — ثبت سفارش | دانشجو — حساب و پشتیبانی |
| :---: | :---: | :---: |
| ![اطلس ۱](images/atlas-01-public-auth.jpg) | ![اطلس ۲](images/atlas-02-student-order.jpg) | ![اطلس ۳](images/atlas-03-student-account.jpg) |

| پیک و حالت‌ها | مدیریت عملیات | مدیریت کل |
| :---: | :---: | :---: |
| ![اطلس ۴](images/atlas-04-courier-states.jpg) | ![اطلس ۵](images/atlas-05-operations-admin.jpg) | ![اطلس ۶](images/atlas-06-super-admin.jpg) |

---

## نکات برجسته فنی

- **بک‌اند (`Django 5.2 LTS / DRF`):** ۱۱ اپلیکیشن ماژولار، مستندات **OpenAPI 3.0**، دفتر کل دوطرفه، موتور تخفیف/کوپن، صف بررسی دستی هویت و انتقال غذا با کنترل نسخه.
- **فرانت‌اند/BFF (`Next.js 16 / React 19 / TypeScript`):** طراحی RTL فارسی، نقشهٔ تعاملی **MapLibre GL**، ویجت گزارش اشکال درون‌برنامه‌ای و تست‌های **Playwright**.
- **تست و کیفیت:** **۱۲۳ تست واحد وب**، **۹۳۴ تست بک‌اند** (اجرای ۲۶ نوامبر)، **۱۳۶ تست متمرکز PostgreSQL** (۲۷ نوامبر)، به همراه `Ruff`، `Bandit` و `pip-audit`.
- **زیرساخت:** استک ایمیل Docker (**Stalwart**، **SnappyMail**، **Nginx**، **Brevo**) و اپ موبایل **Expo / React Native**.
- **وضعیت:** پیش از استقرار نهایی (`NOT_READY` — در انتظار آزمون نهایی SMS/SMTP، سناریوی چهارنقشی و GPS موبایل).

---

## توسعه‌دهنده

**محمدصادق قاسمی** — دانشگاه صنعتی اصفهان | گیت‌هاب: [`@mohammas3983`](https://github.com/mohammas3983)

</div>
