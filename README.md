# LableQR — تسجيل حضور الاجتماعات

تطبيق أندرويد لتسجيل حضور الأشخاص في الاجتماعات برمز QR. هذا المستودع لنشر نسخ التطبيق فقط.

[تحميل أحدث نسخة](https://github.com/newcom0/Registration-meeting/releases/latest)

## ماذا يفعل التطبيق

- **الأشخاص**: استيراد قائمة الأشخاص من ملف إكسل، أو إضافتهم وتعديلهم يدوياً. لكل شخص رمز QR خاص به، يمكن حفظه صورة أو مشاركته أو إرساله عبر واتساب.
- **الاجتماعات**: إنشاء الاجتماعات وتفعيلها أو إيقافها. اضغط على أي اجتماع لترى من حضر ومن لم يحضر، وصدّر القائمتين إلى إكسل.
- **بوابة الحضور**: وجّه الكاميرا نحو رمز الشخص فيُسجَّل حضوره فوراً، ولا يتكرر التسجيل. يمكن أيضاً رفع صورة للرمز.
- **التقارير**: تصفية سجلات الحضور حسب الاجتماع أو التاريخ أو الشخص، وتصديرها إلى إكسل.
- **المستخدمون**: حسابات مدير ومشغّل بصلاحيات مختلفة.
- **التحديث التلقائي**: يتحقق التطبيق من وجود نسخة أحدث هنا، ويحمّلها ويثبّتها بضغطة.
- الدخول بالبصمة، والوضعان الداكن والفاتح.
- العربية افتراضياً، مع الإنجليزية.

## التثبيت

1. افتح [صفحة أحدث نسخة](https://github.com/newcom0/Registration-meeting/releases/latest) من الهاتف.
2. حمّل الملف المناسب لهاتفك:
   - `LableQR-<الإصدار>-arm64-v8a.apk`: لأغلب الهواتف الحديثة.
   - `LableQR-<الإصدار>-armeabi-v7a.apk`: للهواتف القديمة.
   - `LableQR-<الإصدار>-x86_64.apk`: للمحاكيات وبعض الأجهزة اللوحية.
3. افتح الملف. إذا طلب أندرويد السماح بتثبيت التطبيقات من هذا المصدر، اسمح له ثم ارجع وأكمل التثبيت.
4. سجّل الدخول بالحساب الافتراضي: اسم المستخدم `admin` وكلمة المرور `password`، ثم غيّر كلمة المرور من صفحة المستخدمين.

إذا كانت عندك نسخة أقدم من 1.4.0، احذفها أولاً ثم ثبّت النسخة الجديدة. النسخ القديمة موقّعة بمفتاح مختلف، فلا يقبل أندرويد تثبيت الجديدة فوقها. حذف التطبيق يحذف البيانات المحفوظة في الهاتف، فصدّر التقارير التي تحتاجها قبل الحذف.

## التحديثات

من الإصدار 1.4.0 فما بعد، لا حاجة لتحميل النسخ يدوياً. عند نشر نسخة جديدة هنا، تظهر أيقونة تحديث في أعلى التطبيق. اضغط عليها لترى ما الجديد، ثم "تحميل وتثبيت". تبقى بياناتك كما هي بعد التحديث.

يمكنك أيضاً التحقق يدوياً من القائمة ⋮ ثم "عن التطبيق" ثم "التحقق من التحديثات".

## التحقق من الملفات

مع كل نسخة ملف `SHA256SUMS.txt` فيه بصمة كل ملف APK، للتأكد من أن الملف المحمَّل سليم.

---

# LableQR — meeting check-in

An Android app for checking people in to meetings with QR codes. This repository only hosts the app's releases.

[Download the latest version](https://github.com/newcom0/Registration-meeting/releases/latest)

## What it does

- **People**: import a roster from Excel, or add and edit people by hand. Each person gets their own QR code, which you can save, share, or send over WhatsApp.
- **Meetings**: create meetings and turn them on or off. Tap a meeting to see who attended and who didn't, and export both lists to Excel.
- **Check-in gate**: point the camera at a person's code to check them in at once, never twice. You can also upload a photo of the code.
- **Reports**: filter attendance by meeting, date, or person, and export it to Excel.
- **Users**: admin and operator accounts with different permissions.
- **Automatic updates**: the app looks here for a newer version and downloads and installs it in one tap.
- Fingerprint sign-in, and dark and light themes.
- Arabic by default, with English.

## Installing

1. On the phone, open the [latest release page](https://github.com/newcom0/Registration-meeting/releases/latest).
2. Download the file for your phone:
   - `LableQR-<version>-arm64-v8a.apk`: most current phones.
   - `LableQR-<version>-armeabi-v7a.apk`: older phones.
   - `LableQR-<version>-x86_64.apk`: emulators and some tablets.
3. Open the file. If Android asks to allow installs from this source, allow it, then go back and finish installing.
4. Sign in with the default account, username `admin` and password `password`, then change the password on the Users page.

If you have a version older than 1.4.0, uninstall it first, then install the new one. Older versions were signed with a different key, so Android won't install the new one over them. Uninstalling deletes the data stored on the phone, so export any reports you need first.

## Updates

From 1.4.0 on, you don't need to download new versions by hand. When a new version is published here, an update icon appears at the top of the app. Tap it to see what's new, then "Download and install". Your data stays as it is.

To check by hand: the ⋮ menu, then About, then Check for updates.

## Checking the files

Each release includes `SHA256SUMS.txt` with the fingerprint of every APK, so you can confirm a download is intact.
