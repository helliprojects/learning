# راهنمای نصب دستی پلاگین در Obsidian

این مخزن یک راهنمای فارسی، تصویری و مناسب کاربران کاملاً مبتدی برای نصب دستی افزونه‌های Obsidian است.

## مشاهده آموزش

پس از فعال‌سازی GitHub Pages، سایت از این نشانی در دسترس خواهد بود:

**https://helliprojects.github.io/learning/**

## محتوای آموزش

- دانلود نسخه آماده پلاگین از بخش Releases
- تشخیص فایل‌های لازم و تفاوت آن‌ها با Source code
- پیدا کردن شناسه پلاگین از `manifest.json`
- پیدا کردن پوشه Vault و نمایش پوشه‌های مخفی
- ساخت مسیر صحیح `.obsidian/plugins/<plugin-id>/`
- کپی فایل‌ها و فعال‌سازی پلاگین
- رفع خطاهای رایج در Windows، macOS و Linux

## ساختار پروژه

```text
learning/
├── .github/
│   └── workflows/
│       └── pages.yml
├── site/
│   ├── index.html
│   ├── 404.html
│   └── favicon.svg
└── README.md
```

## انتشار در GitHub Pages

برای انتشار خودکار، فایل workflow در مسیر `.github/workflows/pages.yml` قرار دارد.

فقط یک تنظیم اولیه لازم است:

1. در GitHub وارد بخش **Settings** همین مخزن شوید.
2. از ستون کناری **Pages** را باز کنید.
3. در قسمت **Build and deployment**، گزینه **Source** را روی **GitHub Actions** قرار دهید.
4. پس از ذخیره، به تب **Actions** بروید و اجرای workflow با نام **Deploy to GitHub Pages** را بررسی کنید. اگر اجرای قبلی پیش از فعال‌سازی Pages شکست خورده بود، آن را دوباره اجرا کنید.

پس از موفقیت انتشار، سایت در نشانی بالا نمایش داده می‌شود. هر بار که فایل‌های شاخه `main` تغییر کنند، سایت به‌صورت خودکار به‌روزرسانی خواهد شد.

## توسعه محلی

فایل `site/index.html` را مستقیماً در مرورگر باز کنید. پروژه برای نمایش سایت به Node.js، بسته‌های npm یا سرویس خارجی نیاز ندارد.

## منابع

- [مستندات رسمی توسعه پلاگین Obsidian](https://docs.obsidian.md/plugins/build)
- [سیاست‌های توسعه‌دهندگان Obsidian](https://docs.obsidian.md/community-directory/developer-policies)
- [راهنمای رسمی GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)

> این راهنما مستقل و غیررسمی است و وابستگی یا تأیید رسمی از سوی Obsidian ندارد.
