# توصيلة | الإدارة

لوحة إدارة منصة توصيلة: المتاجر، المندوبين، والطلبات.

الكود كله في `admin-source.b64` (ملف ZIP متشفّر base64). لفك الضغط:

```sh
base64 -d admin-source.b64 > admin-source.zip
unzip admin-source.zip -d admin-source
cd admin-source
flutter pub get --enforce-lockfile
flutter test
```

الدخول مسموح لإيميل واحد بس موجود في جدول `admin_emails` على قاعدة البيانات. أي حساب تاني مش بيشوف ولا بيغيّر أي حاجة، والمنع من قاعدة البيانات نفسها مش من الشاشة.
