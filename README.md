# آزمایشگاه کدنویس‌های آینده

این مخزن، بستر تعاملی تمرین‌های مجموعه کتاب‌های «کدنویس‌های آینده» است.

## هدف

هر کتاب یک پوشه مستقل دارد. هر تمرین کتاب یک Notebook مستقل دارد و با یک لینک ثابت از طریق GitHub Pages و JupyterLite اجرا می‌شود.

دانش‌آموز با اسکن QR وارد همان تمرین می‌شود، کد را اجرا می‌کند، تغییر می‌دهد و خروجی را در مرورگر می‌بیند.

## ساختار اصلی

```text
content/
  books/
    book00_intro_to_python_ai/
      notebooks/
      assets/
      data/
    book01_python_start/
      notebooks/
    book02_variables_data/
      notebooks/
  shared/
    assets/
    templates/
docs/
.github/
  workflows/
    deploy.yml
```

## لینک نمونه پس از فعال شدن GitHub Pages

```text
https://Mojtaba-jahanian.github.io/future-coders-lab/lab/index.html?path=books/book00_intro_to_python_ai/notebooks/page08_why_python.ipynb
```

## فعال‌سازی

1. فایل‌ها را داخل مخزن GitHub آپلود کنید.
2. از مسیر Settings → Pages گزینه GitHub Actions را انتخاب کنید.
3. از تب Actions اجرای Workflow را بررسی کنید.
4. بعد از Deploy، لینک سایت در بخش Pages نمایش داده می‌شود.

## استاندارد نام‌گذاری تمرین‌ها

```text
book00_intro_to_python_ai/notebooks/page08_why_python.ipynb
book00_intro_to_python_ai/notebooks/lesson01_hello_world.ipynb
book00_intro_to_python_ai/notebooks/project_my_smart_card.ipynb
```

## کدهای QR

هر QR باید به لینک مستقیم Notebook وصل شود. علاوه بر QR، روی کتاب یک کد تمرین هم چاپ می‌شود:

```text
FC-B00-P08
FC-B00-L01
FC-B00-PRJ
```
