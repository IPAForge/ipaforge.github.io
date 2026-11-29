[→ العودة إلى README](../../../README.md) · [← البدء السريع](../../getting-started.md)

# تثبيت IPAForge

> **IPAForge في مرحلة ألفا.** أولى النسخ التجريبية متاحة في **[صفحة الإصدارات](https://github.com/IPAForge/ipaforge/releases)** كإصدارات تجريبية. إنها تعمل، لكن توقّع بعض العيوب، ويُرجى [الإبلاغ](#problems) عمّا يتعطل.

## التنزيل

نزّل IPAForge من **[صفحة الإصدارات](https://github.com/IPAForge/ipaforge/releases)**، ومنها فقط. يسرد كل إصدار مجاميع SHA-256 الاختبارية لملفاته في `SHA256SUMS.txt`.

| حاسوبك | الملف |
|---|---|
| **Mac بمعالج Apple silicon** (M1 وما بعده) | `IPAForge-<version>-mac-arm64.dmg` |
| **Mac بمعالج Intel** | `IPAForge-<version>-mac-x64.dmg` |
| **Windows 10/11** (x64؛ ويعمل أيضًا على Windows on Arm) | `IPAForge-<version>-win-x64.exe`، أو `.msi` للتثبيت المُدار |
| **Linux** (x64 وarm64) | `IPAForge-<version>-linux-*.AppImage` يعمل في أي مكان؛ أما `.deb` و`.rpm` فيتكاملان مع مدير الحزم لديك |

ملفات `.zip` و`.blockmap` و`latest*.yml` مخصصة للتحديث التلقائي؛ لا تحتاج إليها.

### التحقق من ملف منزَّل

بجوار كل ملف توقيع هو `<file>.sigstore.json`، أنشأه سير عمل الإصدار بهويته على GitHub: وهو يثبت أن الملف بُني بواسطة سير عمل هذا المستودع انطلاقًا من وسم الإصدار، وأنه لم يتغير منذ ذلك الحين. باستخدام [cosign](https://docs.sigstore.dev/cosign/system_config/installation/):

```sh
cosign verify-blob IPAForge-<version>-mac-arm64.dmg \
  --bundle IPAForge-<version>-mac-arm64.dmg.sigstore.json \
  --certificate-identity "https://github.com/IPAForge/ipaforge/.github/workflows/release.yml@refs/tags/v<version>" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

الإصدارات حتى 0.1.0-alpha.4 صدرت قبل انتقال المستودع إلى مؤسسة IPAForge: وفي هذه الحالة تبدأ الهوية بـ `https://github.com/SirReaDy/ipaforge/`.

تطبيق macOS نفسه موقَّع بشهادة IPAForge الخاصة. للتحقق من التطبيق الذي ثبّتته:

```sh
codesign -d -r- /Applications/IPAForge.app
```

يجب أن يطبع النص التالي تمامًا:

```
designated => identifier "io.github.sirready.ipaforge" and certificate root = H"72fc71d719dcb0c2bf3caf939a41d6c3afb1da63"
```

(بصمة SHA-256 للشهادة هي `34:91:A0:2E:C9:E5:2B:B7:A1:70:73:12:BA:B2:91:D8:9B:75:D8:A9:5B:B3:01:F4:50:3A:CB:4D:9D:67:DE:BD`.)

لا يغني أي من الفحصين عن التوثيق (notarisation) من Apple، لذا سيظل نظامك يسألك قبل أول فتح (انظر أدناه).

### فتح IPAForge لأول مرة

لم يُوثَّق IPAForge لدى Apple ولم يُوقَّع بشهادة Windows بعد، لذا يسألك نظامك مرة واحدة قبل فتح أي تنزيل جديد.

**macOS**

1. افتح ملف DMG واسحب **IPAForge** إلى **Applications**.
2. افتح IPAForge. تعرض macOS الرسالة *"IPAForge" Not Opened* لأن Apple لا تستطيع فحصه. انقر **Done** (وليس *Move to Bin*).
3. افتح **System Settings ‹ Privacy & Security** وانزل إلى **Security**. بجانب *"IPAForge" was blocked to protect your Mac* انقر **Open Anyway**، ثم أكّد بكلمة المرور أو Touch ID.
4. يُفتح IPAForge، ومن ثم يُفتح بشكل طبيعي. كل نسخة جديدة تنزّلها تسأل مرة أخرى.

من Terminal، يتجاوز الأمر `xattr -dr com.apple.quarantine /Applications/IPAForge.app` الخطوتين 2 و3.

**سلسلة المفاتيح (keychain).** عند تسجيل الدخول لأول مرة، تسأل macOS هل يجوز لـ IPAForge استخدام *IPAForge Safe Storage*، وهو عنصر سلسلة مفاتيح خاص به يحمي حسابات Apple ID المحفوظة (يحفظ Chrome وVS Code وSlack بياناتها بالطريقة نفسها). انقر **Always Allow**. كل إصدارات IPAForge موقَّعة بشهادة IPAForge نفسها، لذا لا تسأل التحديثات مجددًا. عند اختيار **Deny** يظل IPAForge يعمل لكنه يحتفظ بحسابات Apple ID حتى إغلاقه فقط، وتوضح صفحة **الحسابات** ذلك.

**Windows.** تعرض SmartScreen رسالة بأنها حمت جهازك: انقر **More info ‹ Run anyway**.

**Linux** لا يتحقق من التواقيع؛ اجعل ملف AppImage قابلًا للتنفيذ (انظر أدناه).

ابتداءً من 0.1.0-alpha.4 يحدّث IPAForge نفسه: انظر [التحديث والإزالة](#updating-and-uninstalling).

## قبل أن تبدأ

1. **حساب Apple ID.** يكفي حساب مجاني. استخدم حسابًا تستطيع مصادقته الثنائية (2FA) عرض رمز على جهاز Apple (iPhone أو iPad أو Mac). ترفض Apple حاليًا التحقق عبر الرسائل النصية فقط للتطبيقات الخارجية.
2. **جهاز iPhone أو iPad يعمل بنظام iOS 15 أو أحدث مع تعيين رمز مرور**، وكابل USB ينقل البيانات.
3. **ما يحتاجه حاسوبك للتواصل مع الجهاز:**

| النظام | ما تحتاج إليه |
|---|---|
| **Windows** | **Apple Devices** من Microsoft Store (أو iTunes من apple.com)، الذي يثبّت Apple Mobile Device Service |
| **macOS** | لا شيء إضافي |
| **Linux** | `usbmuxd`، مثل `sudo apt install usbmuxd` / `sudo dnf install usbmuxd`؛ ويبدأ عند توصيل جهاز |

**Wi-Fi:** بعد توصيل الجهاز بكابل مرة واحدة، يستطيع IPAForge التثبيت عليه عبر Wi-Fi على الشبكة نفسها، حتى دون تشغيل usbmuxd. على macOS، اسمح لـ **IPAForge** بالعثور على الأجهزة في شبكتك المحلية عند الطلب (System Settings ‹ Privacy & Security ‹ Local Network). على Windows، اسمح لـ IPAForge بالمرور عبر جدار الحماية إذا طُلب منك ذلك.

## التثبيت

### Windows
1. شغّل `IPAForge-<version>-win-x64.exe` واتبع المثبّت (في المرة الأولى، **More info ‹ Run anyway**).
2. شغّل IPAForge من قائمة Start.

### macOS
1. افتح `IPAForge-<version>-mac-<arch>.dmg` واسحب **IPAForge** إلى **Applications**.
2. شغّله من Applications (في المرة الأولى، اسمح به كما هو موضح أعلاه).

### Linux
- **AppImage:** `chmod +x IPAForge-<version>-linux-*.AppImage`، ثم شغّله.
- **Debian/Ubuntu:** `sudo apt install ./IPAForge-<version>-linux-amd64.deb`
- **Fedora/openSUSE:** `sudo dnf install ./IPAForge-<version>-linux-x86_64.rpm`

## التشغيل الأول

ابدأ من **التثبيت**: يخبرك بما يجب إصلاحه أولًا، شيئًا واحدًا في كل مرة (سيأتي إعداد أول تشغيل موجَّه في إصدار لاحق):

1. **وصّل جهازك** واضغط **Trust** عليه. افتح قفله أولًا.
2. **Developer Mode** (iOS 16 وما بعده): يجعل IPAForge المفتاح يظهر في **Settings ‹ Privacy & Security**. فعّله وسيُعاد تشغيل الجهاز.
3. **سجّل الدخول بحساب Apple ID** وأدخل الرمز الظاهر على جهازك الموثوق.
4. **اختر فريقك**، إذا كان لحساب Apple ID أكثر من فريق.
5. **اختر ما تريد تثبيته:** SideStore، أو LiveContainer + SideStore، أو ملفات `.ipa` الخاصة بك.

بعد تثبيت SideStore:
- **ثق بملف تعريف المطوّر:** **Settings ‹ General ‹ VPN & Device Management**.
- **ثبّت LocalDevVPN** من App Store؛ يستخدمه SideStore لتجديد التطبيقات.
- افتح SideStore وسجّل الدخول.

يضع IPAForge تلقائيًا ملف الاقتران (pairing) والشهادة اللذين يحتاج إليهما SideStore.

## التحديث والإزالة

- **التحديثات:** يتحقق IPAForge من وجود نسخة جديدة في كل مرة يُفتح فيها.
  - **تطبيق macOS وملف Windows `.exe` وAppImage تحدّث نفسها.** أثناء تنزيل النسخة الجديدة وتثبيتها يعرض IPAForge مدى التقدم، ثم يُفتح من جديد من تلقاء نفسه، وتوضح **ما الجديد** ما الذي تغيّر. إذا كان بلا اتصال فإنه يُفتح كما هو ويتحقق مجددًا في المرة التالية. إذا فشل التنزيل يمكنك اختيار **حاول مرة أخرى**، أو فتح صفحة الإصدار، أو استخدام النسخة الحالية في الوقت الراهن.
  - **حزم `.msi` و`.deb` و`.rpm` لا تستطيع تحديث نفسها.** يخبرك IPAForge بصدور نسخة جديدة ويذكر اسم الملف المطلوب تنزيله. ثبّته فوق النسخة الحالية: تبقى حسابات Apple ID وتطبيقاتك وإعداداتك.
  - **يُفحص كل تحديث قبل تثبيته.** يجب أن يحمل ملفه توقيع Sigstore الذي أنشأه سير عمل إصدارات IPAForge لتلك النسخة. أي ملف تغيّر بعد الإصدار أو لم ينشره السير نفسه يُرفض.
  - **ما الجديد** في أسفل الشريط الجانبي يسرد التغييرات في كل نسخة. ملاحظات الإصدار بالإنجليزية.
- **الوكلاء (proxies) في الشركات وخوادمك الخاصة:** يثق IPAForge بالشهادات التي يثق بها نظامك، إضافة إلى شهاداته. إذا كانت شركتك تفحص HTTPS، أو كنت تشغّل خادم anisette بسلطة شهادات خاصة بك، فأضف شهادتها إلى مخزن النظام (Keychain Access على macOS، ومدير الشهادات على Windows، و`/usr/local/share/ca-certificates` على Linux).
- **الإزالة:**
  - **Windows:** Settings ‹ Apps؛
  - **macOS:** اسحب IPAForge إلى سلة المهملات؛
  - **Linux:** احذف AppImage أو الحزمة.
- **حساباتك المحفوظة** مخزّنة في سلسلة مفاتيح النظام. سجّل خروجها في **الإدارة ← الحسابات** قبل الإزالة إذا أردت حذفها.

## مشكلات؟

- يشرح [Device](../../device.md) أخطاء الأجهزة، ويشرح [Apple Account](../../apple-account.md) أخطاء تسجيل الدخول. تذكر كل رسالة خطأ رمزها.
- ما زلت عالقًا؟ [افتح بلاغًا](https://github.com/IPAForge/ipaforge/issues/new/choose) مع رمز الخطأ. **لا تنشر أبدًا** كلمة مرور Apple ID أو رموز التحقق أو ملفات الاقتران أو الشهادات أو UDID الخاص بالجهاز.
