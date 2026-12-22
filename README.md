# LableQR — تسجيل حضور الاجتماعات

تطبيق لتسجيل حضور الأشخاص في الاجتماعات برمز QR، لأندرويد ولويندوز. هذا المستودع لنشر نسخ التطبيق فقط.

[تحميل أحدث نسخة للهاتف](https://github.com/newcom0/Registration-meeting/releases/latest) · [نسخة سطح المكتب (ويندوز)](#نسخة-سطح-المكتب-ويندوز)

🎬 [مقطع شرح الاستخدام (أقل من دقيقة)](https://github.com/newcom0/Registration-meeting/releases/download/guide/LableQR-guide.mp4)

## ماذا يفعل التطبيق

- **الأشخاص**: استيراد قائمة الأشخاص من ملف إكسل، أو إضافتهم وتعديلهم يدوياً. لكل شخص رمز QR خاص به، يمكن حفظه صورة أو مشاركته أو إرساله عبر واتساب.
- **بطاقات PDF**: يصدّر المدير بطاقات QR للجميع أو لمجموعة أو للمحدّدين في ملف PDF جاهز للطباعة، تسع بطاقات في كل صفحة A4.
- **المزامنة بين الهاتف وسطح المكتب**: يُربط الهاتف بسطح المكتب مرة واحدة برمز ربط، فيأخذ الأسماء والجلسات المفتوحة، ويرسل الحضور الذي سجّله ولو دون اتصال. يُدمج الحضور من عدة هواتف دون تكرار.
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

## نسخة سطح المكتب (ويندوز)

نسخة لويندوز 10 و11 بنفس التصميم والميزات، مع الدخول بـ Windows Hello. نسخ سطح المكتب منشورة هنا أيضاً بوسم يبدأ بـ `desktop-v`، مثل [desktop-v2.0.0](https://github.com/newcom0/Registration-meeting/releases/tag/desktop-v2.0.0).

1. حمّل `LableQR-Desktop-<الإصدار>-win-x64.zip` من [صفحة النسخ](https://github.com/newcom0/Registration-meeting/releases).
2. فك الضغط في مجلد تستطيع الكتابة فيه، مثل `%LOCALAPPDATA%\Programs\LableQR`، ثم شغّل `LableQR.exe`. لا يحتاج تثبيت .NET.
3. سجّل الدخول بـ `admin` وكلمة المرور `password`.

يتحقق التطبيق من النسخ الأحدث ويحدّث نفسه في نفس المجلد، وتبقى البيانات في `%LOCALAPPDATA%\LableQR`.

### الربط بين الهاتف وسطح المكتب

يحتاج سطح المكتب 2.1.0 أو أحدث، والهاتف 1.8.0 أو أحدث على أندرويد 10 أو أحدث.

1. في سطح المكتب، يفتح المدير صفحة المزامنة فيظهر رمز ربط.
2. في الهاتف: الإعدادات ← سطح المكتب، ثم اقرأ رمز الربط.
3. بعدها يزامن الهاتف الأسماء والجلسات والحضور، ويمكن إلغاء ربط أي هاتف من سطح المكتب.

## التحقق من الملفات

مع كل نسخة ملف `SHA256SUMS.txt` فيه بصمة كل ملف، للتأكد من أن الملف المحمَّل سليم.

---

# LableQR — meeting check-in

An app for checking people in to meetings with QR codes, for Android and Windows. This repository only hosts the app's releases.

[Download the latest phone version](https://github.com/newcom0/Registration-meeting/releases/latest) · [Desktop version (Windows)](#desktop-version-windows)

🎬 [How-to video (under a minute, Arabic)](https://github.com/newcom0/Registration-meeting/releases/download/guide/LableQR-guide.mp4)

## What it does

- **People**: import a roster from Excel, or add and edit people by hand. Each person gets their own QR code, which you can save, share, or send over WhatsApp.
- **PDF badges**: admins export QR badges for everyone, a group, or the selected people to a print-ready PDF, nine to an A4 page.
- **Phone–desktop sync**: pair a phone with the desktop once by scanning a pairing code; the phone takes the people list and open sessions, and sends back the check-ins it recorded, even offline. Check-ins from several phones are merged without duplicates.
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

## Desktop version (Windows)

A Windows 10/11 version with the same design and features, plus Windows Hello sign-in. Desktop versions are published here too, with tags starting `desktop-v`, such as [desktop-v2.0.0](https://github.com/newcom0/Registration-meeting/releases/tag/desktop-v2.0.0).

1. Download `LableQR-Desktop-<version>-win-x64.zip` from the [releases page](https://github.com/newcom0/Registration-meeting/releases).
2. Unzip it into a folder you can write to, such as `%LOCALAPPDATA%\Programs\LableQR`, and run `LableQR.exe`. No .NET install needed.
3. Sign in with `admin` and password `password`.

The app checks for newer versions and updates itself in the same folder; data stays in `%LOCALAPPDATA%\LableQR`.

### Pairing a phone with the desktop

Needs desktop 2.1.0 or later and phone 1.8.0 or later on Android 10 or later.

1. On the desktop, an admin opens the sync page, which shows a pairing code.
2. On the phone: Settings › Desktop, then scan the pairing code.
3. From then on the phone syncs people, sessions and check-ins; any phone can be unpaired from the desktop.

## Checking the files

Each release includes `SHA256SUMS.txt` with the fingerprint of every file, so you can confirm a download is intact.
