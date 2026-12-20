<p align="center"><img src="screenshot.png" alt="Matrix AI API Directory screenshot" width="100%"></p>

# Matrix AI API Directory

فهرستی دوزبانه و ریسپانسیو برای پیدا کردن ارائه‌دهندگان API هوش مصنوعی، دیدن توضیحات، شرایط اعلام‌شده و نشانی API در موارد موجود.

**[باز کردن سایت](https://matrixteam.cv/ai-api-directory/)** · [English](#english) · [گزارش مشکل](https://github.com/matrixteam403-hash/ai-api-directory/issues)

## امکانات

- جست‌وجو در نام، نشانی و توضیحات ارائه‌دهندگان (در هر دو زبان)
- فیلتر دسته‌بندی و فیلتر «فقط دارای نشانی API»
- مرتب‌سازی نتایج: پیش‌فرض، نام (الفبا) یا اولویت به موارد دارای نشانی API
- بخش «سرویس‌ها در یک نگاه»: شاخص‌ها، نمودار میله‌ای دسته‌بندی‌ها و حلقه درصد سرویس‌های دارای نشانی API
- میان‌برهای کلیدی: `/` برای رفتن به جست‌وجو و `Esc` برای پاک کردن عبارت جست‌وجو
- نشانی اشتراک‌پذیر: جست‌وجو، دسته، فیلتر API، ترتیب و زبان در URL ذخیره می‌شوند (`?q=&cat=&api=1&sort=&lang=en`)
- لینک «رفتن به محتوای اصلی»، فوکوس نمایان، `aria-pressed`/`aria-live` و احترام به `prefers-reduced-motion`
- معرفی با آمار زنده از داده‌های دایرکتوری (تعداد سرویس‌ها، مستندات رسمی، ارائه‌دهنده‌های معرفی‌شده و نشانی‌های API)
- نمایش و کپی آدرس سایت و آدرس API در صورت موجود بودن
- طراحی ذغالی تیره با اکسنت سبز، هم‌خوان با دیگر دایرکتوری‌های Matrix Team؛ مناسب موبایل، تبلت و دسکتاپ
- فونت Vazirmatn به‌صورت محلی در `fonts/`؛ بدون CDN خارجی و بدون وابستگی به شبکه برای فونت یا آیکون
- برچسب‌گذاری مطالب برگرفته از مستندات رسمی، موارد تست‌نشده و پیوندهای HTTP
- رابط کامل فارسی و انگلیسی؛ **توضیحات همه ارائه‌دهندگان در هر دو زبان فارسی و انگلیسی است** و با سوییچ FA/EN، `lang`، `dir`، عنوان صفحه و داده‌ها عوض می‌شوند

> **مهم:** شرایط رایگان، نام مدل‌ها، اعتبار و نشانی API موارد معرفی‌شده مستقلاً تست نشده‌اند و ممکن است تغییر کنند، منقضی شده یا نیازمند پرداخت باشند. موارد «مستندات رسمی» بر پایه مستندات‌اند، نه تست عملی حساب یا API. هیچ سرویس ناشناسی را با داده حساس یا کلید شخصی امتحان نکنید. ارتباط با هیچ ارائه‌دهنده‌ای تأیید یا تضمین نمی‌شود.

## اجرا و توسعه

پروژه استاتیک است و مرحله نصب یا ساخت ندارد. `index.html` را در مرورگر باز کنید یا در پوشه پروژه اجرا کنید:

```bash
python3 -m http.server 8000
```

سپس به `http://localhost:8000` بروید. داده‌ها داخل ثابت `DATA` در فایل `index.html` قرار دارند و هر مورد، متن‌های فارسی و انگلیسی (`en`) دارد. فونت از `fonts/Vazirmatn-VF.woff2` بارگذاری می‌شود و آیکون‌ها و نشان سرویس‌ها محلی و بدون درخواست خارجی‌اند. ارسال محتوا به سایت‌های ارائه‌دهنده صرفاً با کلیک شما انجام می‌شود. امکان کپی در مرورگر به دسترسی کلیپ‌بورد و محیط امن وابسته است.

### آزمون

```bash
python3 -m unittest discover -s tests -v
```

این تست‌ها ساختار داده، کامل بودن متن‌های انگلیسی، محلی بودن فونت و نبود CDN خارجی را بررسی می‌کنند و آزمایش اتصال یا اعتبار APIها نیستند.

## English

A bilingual, responsive directory of AI API providers with search, category and API-address filters, API addresses when available, and a graphite dark theme with emerald accents that matches the other Matrix Team directories. The hero summary shows live stats from the directory data, a sort control orders the results, and a "Providers at a glance" section shows category bars, key numbers and the share of services with an API address. Keyboard users get a skip link, visible focus and `/` (focus search) and `Esc` (clear the search) shortcuts. The current search, filter, sort and language are kept in the URL, so a link restores the same view. The interface is available in Persian (RTL, default) and English (LTR); all provider descriptions, offers and safety notes are available in both languages.

**[Live site](https://matrixteam.cv/ai-api-directory/)**

The Vazirmatn font is bundled locally in `fonts/` and service monograms are drawn locally, so the page makes no external font or icon requests. Provider offers, claims and community-listed API URLs have not been independently tested and can expire or require payment. Entries labelled official documentation are based on provider documentation, not live API tests. Review pricing, privacy and security before use. Providers are opened only when you select a link.

## License

[MIT](LICENSE). Provider names and logos belong to their respective owners; listing does not imply affiliation or endorsement.
