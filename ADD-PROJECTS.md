# راهنمای افزودن پروژه به وب‌سایت مسعود نظامی

1. وارد مخزن GitHub سایت شوید.
2. فایل `assets/projects.json` را باز کنید و روی Edit بزنید.
3. یک شیء جدید با ساختار زیر به آرایه اضافه کنید. بین دو شیء JSON کاما بگذارید.
4. تاریخ‌ها را با قالب `YYYY-MM` بنویسید.
5. Commit changes را بزنید. صفحه فارسی و انگلیسی پروژه‌ها خودکار به‌روز و بر اساس جدیدترین تاریخ پایان مرتب می‌شود.

## الگوی یک رکورد جدید
```json
{
  "id": "unique-project-id",
  "type": "project",
  "startDate": "2024-01",
  "endDate": "2024-06",
  "yearLabel": "January 2024 – June 2024",
  "country": [
    "Country"
  ],
  "project": {
    "en": "Project title",
    "fa": "عنوان پروژه"
  },
  "company": "Company / Client (only if publishable)",
  "role": {
    "en": "Role",
    "fa": "نقش"
  },
  "industry": [
    "Industry"
  ],
  "description": {
    "en": "Short public description",
    "fa": "شرح کوتاه قابل انتشار"
  },
  "responsibilities": {
    "en": [
      "Responsibility 1"
    ],
    "fa": [
      "مسئولیت ۱"
    ]
  },
  "visibility": "public",
  "sourceNote": "Source / confirmation note (internal)"
}
```

## نکات
- `id` باید برای هر رکورد یکتا باشد.
- اگر پروژه هنوز ادامه دارد، `endDate` را `null` قرار دهید.
- کشور، شرکت، کارفرما و نام پروژه فقط در صورت تأیید و مجاز بودن منتشر شود.
- اطلاعات محرمانه را وارد نکنید؛ شرح کلی و غیرمحرمانه بنویسید.
- این سایت GitHub Pages است و پنل مدیریت/بک‌اند امن ندارد؛ مدیریت محتوا با ویرایش همین فایل در GitHub انجام می‌شود.
