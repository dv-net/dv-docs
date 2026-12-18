# التثبيت

يثبّت البرنامج النصي PostgreSQL وRedis و`dv-signer` و`dv-processing` و`dv-merchant` و`dv-updater`.

إذا كان `dv-processing` مثبتًا مسبقًا على الخادم، فإن البرنامج النصي لا يعيد تثبيته بل يرقّيه: انظر [الترقية إلى dv-signer](./upgrade.md).

## التثبيت على خادم واحد

```bash
sudo bash -c "$(curl -fsSL https://dv.net/install.sh)"
```

يحتفظ `dv-signer` بمفاتيح المالكين ويوقّع المعاملات. على نفس الخادم مع `dv-processing` يستمع فقط على `127.0.0.1` ولا يمكن الوصول إليه من الخارج.

أثناء التثبيت يطلب البرنامج النصي إنشاء **كلمة المرور الرئيسية لـ `dv-signer`** (12 حرفًا على الأقل). بها تُشفَّر جميع مفاتيح المالكين.

::: danger كلمة المرور الرئيسية لا تُخزَّن في أي مكان ولا يمكن استعادتها
احفظها في مكان آمن. بدونها لا يمكن فتح المفاتيح في `dv-signer` ولا في نسخه الاحتياطية.
:::

إذا كان جدار الحماية مفعّلًا، فافتح المنفذين 80 و443.

## dv-signer على خادم منفصل {#separate-signer}

يمكن حفظ المفاتيح على خادم منفصل لا يتصل به إلا `dv-processing`.

1. على خادم `dv-signer` نفّذ الأمر أدناه. سيتصل به `dv-processing` عبر أول عنوان IP للخادم. لاستخدام عنوان آخر (مثل اسم DNS) أضف `DV_SIGNER_HOST=<المضيف>` قبل `bash -c`.

   ```bash
   sudo DV_SIGNER_ONLY=1 bash -c "$(curl -fsSL https://dv.net/install.sh)"
   ```

   يثبّت البرنامج النصي `dv-signer`، ويطلب كلمة المرور الرئيسية، ويطبع الأمر الخاص بالخادم الثاني مع رمز اتصال لمرة واحدة (`dvs1-…`). الرمز صالح لمدة ساعتين.

2. على خادم `dv-processing` و`dv-merchant` نفّذ الأمر المطبوع:

   ```bash
   sudo DV_SIGNER_JOIN=<الرمز> bash -c "$(curl -fsSL https://dv.net/install.sh)"
   ```

يحتوي الرمز على عنوان `dv-signer` وبصمة شهادته وسرّ لمرة واحدة. لا تُنسخ أي مفاتيح أو شهادات بين الخوادم.

افتح منفذ `dv-signer` (9443 افتراضيًا) في جدار الحماية **لخادم `dv-processing` فقط**. يُغيَّر المنفذ بالمتغير `DV_SIGNER_PORT`.

إذا انتهت صلاحية الرمز، فأنشئ رمزًا جديدًا على خادم `dv-signer`:

```bash
sudo dv-signer admin join-token --addr signer.example.com:9443 --replace
```

## ربط dv-processing بـ dv-signer يدويًا {#manual-join}

بدءًا من الإصدار 0.10 لا يبدأ `dv-processing` بدون `dv-signer`. يمكن تثبيت حزمتي `dv-processing` و`dv-merchant` مسبقًا، لكن `dv-processing` لا يعمل إلا بعد ربطه بـ `dv-signer` مثبت ومفتوح. يصدر `dv-merchant` المحافظ وينفذ عمليات السحب عبر `dv-processing`، لذلك لا يعمل هو أيضًا إلا بعد ذلك.

عادةً يربط البرنامج النصي `dv-processing` بنفسه. اربطه يدويًا إذا انتهى البرنامج النصي بالرسالة:

```
Installation completed, but dv-processing is not connected to dv-signer yet
```

يحدث ذلك مثلًا عندما يعمل البرنامج النصي بدون طرفية فلا يستطيع طلب كلمة المرور الرئيسية، أو عندما تنتهي صلاحية رمز الاتصال.

1. جهّز `dv-signer`. على خادم جديد أنشئ الخزنة (سيُطلب منك كلمة المرور الرئيسية)، وعلى خادم قائم افتحها:

   ```bash
   sudo dv-signer admin init      # خزنة جديدة
   sudo dv-signer admin unlock    # خزنة قائمة
   ```

2. أنشئ رمز اتصال على خادم `dv-signer`. في `--addr` حدّد العنوان الذي يتصل عبره `dv-processing`:

   ```bash
   # dv-signer على نفس الخادم
   sudo dv-signer admin join-token --addr 127.0.0.1:9443 --replace

   # dv-signer على خادم منفصل
   sudo dv-signer admin join-token --addr signer.example.com:9443 --replace
   ```

   يطبع الأمر رمزًا لمرة واحدة `dvs1-…`.

3. اربط `dv-processing` على خادمه وأعد تشغيله:

   ```bash
   cd /home/dv/processing && sudo ./dv-processing signer join -c config.yaml <الرمز>
   sudo chown -R dv:dv /home/dv/processing/signer
   sudo systemctl restart dv-processing
   ```

يتحقق `signer join` من `dv-signer` ببصمة الشهادة الموجودة في الرمز، ويسجّل `dv-processing` فيه، ويضيف القسم `signer:` إلى `config.yaml`. بقية الإعدادات لا تتغير.

## بعد التثبيت

افتح في المتصفح `http://<IP الخادم>` أو نطاقًا مرتبطًا بهذا العنوان وأكمل الإعداد. كيفية ربط نطاق: [ربط النطاق](./domain-linking.md).

## فتح dv-signer بعد إعادة التشغيل

بعد كل إعادة تشغيل لـ `dv-signer` أو للخادم تكون خزنة المفاتيح مقفلة. ما دامت مقفلة، لا يستطيع `dv-processing` توقيع المعاملات وتنتظر عمليات السحب. افتحها بكلمة المرور الرئيسية:

```bash
sudo dv-signer admin unlock
```

حالة الخزنة:

```bash
sudo dv-signer admin status
```

## النسخ الاحتياطية لـ dv-signer

```bash
sudo dv-signer admin backup
```

النسخة مشفرة بكلمة المرور الرئيسية وتُحفظ في `/var/lib/dv-signer/backup`. انسخ النسخ الاحتياطية بانتظام إلى خادم أو وسيط تخزين آخر.

## المدفوعات من محفظة المعالجة {#processing-payout}

افتراضيًا لا يوقّع `dv-signer` التحويلات من محفظة المعالجة إلى عناوين عشوائية: لا يمكن تأكيد هذه المدفوعات برمز 2FA، لذلك تُرفض. إذا كنت تجري مدفوعات من محفظة المعالجة، فاسمح بها في إعدادات `dv-signer` على خادمه.

::: warning مدفوعات بدون رمز 2FA
مع هذا الإعداد يوقّع `dv-signer` أي تحويل من محفظة المعالجة دون رمز 2FA. إذا اختُرق خادم `dv-processing`، يستطيع المهاجم سحب كل ما في محفظة المعالجة. لا يؤثر ذلك على المحافظ الساخنة والباردة. احتفظ في محفظة المعالجة فقط بالمبلغ اللازم للمدفوعات.
:::

أضف القسم `policy` إلى `/etc/dv-signer/config.yaml`، وتحقق من الإعدادات، وأعد تشغيل `dv-signer`. بعد إعادة التشغيل تكون الخزنة مقفلة، فافتحها:

```bash
sudo nano /etc/dv-signer/config.yaml
```

```yaml
policy:
  external:
    processing_payout: true
```

```bash
sudo dv-signer config validate -c /etc/dv-signer/config.yaml
sudo systemctl restart dv-signer
sudo dv-signer admin unlock
```

يسمح الإعداد نفسه أيضًا بتفعيل عناوين Tron خارجية من محفظة المعالجة. أما محافظك الخاصة فتُفعَّل حتى بدونه.

## معاملات البرنامج النصي

تُحدَّد المعاملات كمتغيرات بيئة قبل `bash -c`:

| المتغير | المعنى |
|---|---|
| `DV_SIGNER_ONLY=1` | تثبيت `dv-signer` فقط |
| `DV_SIGNER_HOST=<المضيف>` | اسم DNS أو عنوان IP لخادم `dv-signer`، مع `DV_SIGNER_ONLY` |
| `DV_SIGNER_PORT=<المنفذ>` | منفذ `dv-signer`، الافتراضي 9443 |
| `DV_SIGNER_JOIN=<الرمز>` | الاتصال بـ `dv-signer` على خادم آخر |
| `DV_UPGRADE=1` | الترقية دون طلب التأكيد |

عند التشغيل بدون طرفية (مثلًا من نظام أتمتة) لا يستطيع البرنامج النصي طلب كلمة المرور الرئيسية. تبقى الخزنة حينها غير مهيأة، ويطبع البرنامج النصي الأوامر التي يجب تنفيذها يدويًا.
