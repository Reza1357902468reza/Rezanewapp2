# Secure QR PDF App

اپلیکیشن نمونه Flutter برای:

- اسکن QR Code
- تشخیص QR مربوط به PDF رمزنگاری‌شده یا لینک وب
- گرفتن نام کاربری و رمز عبور
- رمزگشایی PDF رمزنگاری‌شده با AES-256-GCM
- نمایش PDF داخل اپلیکیشن
- باز کردن لینک وب داخل WebView
- کامپایل خودکار APK با GitHub Actions

> این پروژه یک قالب اولیه است. برای امنیت واقعی، بهتر است احراز هویت و مدیریت کلیدها سمت سرور انجام شود.

---

## فرمت QR Codeها

### حالت PDF

QR باید چنین متنی داشته باشد:

```text
pdf:manual1
```

یعنی فایل زیر باز می‌شود:

```text
assets/encrypted_pdfs/manual1.enc
```

### حالت وب

QR باید چنین متنی داشته باشد:

```text
web:https://example.com/protected-page
```

---

## یوزر و پسورد پیش‌فرض نمونه

در فایل `lib/config.dart` تعریف شده است:

```dart
const demoUsername = 'admin';
const demoPassword = '123456';
```

حتماً برای استفاده واقعی تغییرش دهید.

---

## رمزگذاری PDFها

ابتدا پکیج‌های پایتون را نصب کنید:

```bash
pip install cryptography
```

سپس PDF خود را رمزگذاری کنید:

```bash
python tools/encrypt_pdf.py input.pdf assets/encrypted_pdfs/manual1.enc 123456
```

پسوردی که اینجا وارد می‌کنید باید همان پسوردی باشد که کاربر در اپ وارد می‌کند.

---

## اجرای محلی

اگر Flutter نصب دارید:

```bash
flutter pub get
flutter run
```

---

## کامپایل در GitHub

1. یک repository جدید در GitHub بسازید.
2. فایل‌های این پروژه را داخل repository آپلود کنید.
3. وارد تب `Actions` شوید.
4. Workflow با نام `Build Android APK` را اجرا کنید یا یک commit جدید push کنید.
5. بعد از اتمام build، فایل APK را از بخش `Artifacts` دانلود کنید.

مسیر workflow:

```text
.github/workflows/android-apk.yml
```

---

## نکته امنیتی مهم

اگر کلید رمزگشایی یا پسورد داخل خود اپ باشد، یک فرد حرفه‌ای می‌تواند با مهندسی معکوس آن را استخراج کند. برای امنیت بالاتر:

- احراز هویت را سمت سرور انجام دهید.
- کلید رمزگشایی را بعد از login موفق از سرور بگیرید.
- لینک دانلود PDF را موقت و محدود کنید.
- از SSL Pinning و obfuscation استفاده کنید.
