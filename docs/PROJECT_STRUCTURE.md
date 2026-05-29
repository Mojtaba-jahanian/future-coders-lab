# استاندارد فنی پروژه ملی «کدنویس‌های آینده»

## اصل ۱: هر کتاب یک پوشه مستقل

هر جلد کتاب باید پوشه جداگانه داشته باشد:

```text
book00_intro_to_python_ai
book01_python_start
book02_variables_data
...
book20_final_project
```

## اصل ۲: هر تمرین یک Notebook مستقل

هر تمرین باید یک فایل `.ipynb` داشته باشد تا مستقیم در JupyterLite باز شود.

## اصل ۳: هر تمرین یک کد ثابت دارد

نمونه:

```text
FC-B00-P08
FC-B00-L01
FC-B00-PRJ
```

این کدها نباید تغییر کنند؛ چون روی کتاب چاپ می‌شوند.

## اصل ۴: لینک QR باید مستقیم باشد

نمونه لینک بعد از انتشار:

```text
https://Mojtaba-jahanian.github.io/future-coders-lab/lab/index.html?path=books/book00_intro_to_python_ai/notebooks/lesson01_hello_world.ipynb
```

## اصل ۵: محتوای آموزشی از طراحی جدا باشد

کد، تصویر، داده و دفترچه آموزشی باید تفکیک شوند:

```text
notebooks/   فایل‌های تمرین
assets/      تصویرها و QRها
data/        داده‌های تمرین‌ها
```

## اصل ۶: همه چیز قابل توسعه برای ۲۰ جلد باشد

این معماری برای ۲۰ کتاب کوچک طراحی شده است و نباید محدود به جلد صفر بماند.
