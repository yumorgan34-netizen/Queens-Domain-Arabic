<div dir="rtl" align="center">

# تعريب Queen's Domain — سهول الملكة

تعريب عربي كامل لِـ **Queen's Domain** (Steam AppID 1799840): القوائم والإعدادات والحوارات والنصوص السردية والترجمات الفرعية بالعربية، مع خطوط عربية مضمّنة داخل رقعة اللعبة.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Queens-Domain-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.0.2**](https://github.com/yumorgan34-netizen/Queens-Domain-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Queens-Domain-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Queens-Domain-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

**Queen's Domain** لعبة على Steam بأسلوب فني مميز. يعرّب هذا المشروع نصوصها إلى العربية الفصحى: القوائم الرئيسية، الإعدادات، الحوارات، النصوص السردية، والترجمات الفرعية للمشاهد التمهيدية.

**جديد v1.0.2:** تصحيح نص زر الإنهاء في القائمة الرئيسية (`إنهاء`)، وإعادة تجميع الحزمة النهائية مع الرقعة الكاملة.

| | |
|---|---|
| **اللعبة** | Queen's Domain |
| **المعرّف على Steam** | [1799840](https://store.steampowered.com/app/1799840) |
| **المنصة** | Steam · Windows |
| **المحرك** | Unreal Engine 4 |
| **الإصدار** | v1.0.2 — 2026-12-28 |
| **نصوص معرّبة** | 2,300 نصًا |
| **حجم حزمة ZIP** | 39.6 م.ب (41,528,895 بايت) |
| **صيغة التوزيع** | لانشر مستقل `QueensDomainArabic.exe` + حزمة ZIP |

## ما الذي يشمله

- القوائم الرئيسية والإعدادات ورسائل اللعب.
- الحوارات والنصوص السردية والترجمات الفرعية.
- **خطوط عربية مضمّنة (Vazirmatn)** داخل رقعة اللعبة `QueensDomain-WindowsNoEditor_P.pak`: 14 خطًا عربيًا (`.ufont`) مع جداول الترجمة `ar` و`en` و`en-US-POSIX`.
- **لانشر عربي مستقل:** يكتشف اللعبة تلقائيًا من Steam، يتحقق من ملفات الحزمة، يأخذ نسخة احتياطية، يثبّت الرقعة، ويزيلها بضغطة.
- لا يلمس ملفات الحفظ أو تقدم اللاعب، ولا يحتاج Python ولا اتصالًا بالإنترنت.

## لقطات من الإصدار

<table>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/01-launcher.png"><img src="docs/screenshots/01-launcher.png" width="420"></a><br><sub>واجهة اللانشر — الإصدار 1.0.2</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/02-main-menu.png"><img src="docs/screenshots/02-main-menu.png" width="420"></a><br><sub>القائمة الرئيسية بالعربية</sub></td>
</tr>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/03-intro.png"><img src="docs/screenshots/03-intro.png" width="420"></a><br><sub>المشهد الافتتاحي بترجمة عربية سفلية</sub></td>
<td align="center" width="50%"><sub>الرقعة تُثبّت داخل مجلد اللعبة فقط، ولا تلمس ملفات الحفظ.</sub></td>
</tr>
</table>

## قبل التثبيت

- نسخة أصلية من **Queen's Domain** على Steam (رقم اللعبة 1799840) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت أو الإزالة.
- ملفات اللعبة الأصلية يجب أن تكون غير معدّلة. إن جرّبت تعريبًا قديمًا فأزله أولًا.

## التثبيت

1. نزّل الحزمة `Queen_s_Domain_ar_v1.0.2.zip` وفك ضغطها في مجلد فارغ.
2. شغّل `QueensDomainArabic.exe`.
3. تأكّد من مجلد اللعبة (يُكتشف تلقائيًا من Steam عادةً)، وإن لم يظهر اضغط **«استعراض»**.
4. اضغط **«ثبّت التعريب»**، ثم افتح اللعبة واستمتع بالعربية.

### بديل بسطر الأوامر

```bat
QueensDomainArabic.exe --install   --game "مسار مجلد اللعبة"
QueensDomainArabic.exe --check     --game "مسار مجلد اللعبة"
QueensDomainArabic.exe --uninstall --game "مسار مجلد اللعبة"
```

## الإزالة والاستعادة

- من اللانشر: اضغط **«أزل التعريب»** — يعيد اللعبة إلى حالتها الأصلية.
- أو Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

## التحقق من الحزمة

```bat
certutil -hashfile Queen_s_Domain_ar_v1.0.2.zip SHA256
```

البصمة في `SHA256SUMS.txt`: `1787f03ed78539293f9d47f247650ca3b95124528ef30bacd22766fb245c7c4f`

## ملاحظات

- بعد أي تحديث للعبة من Steam قد تتغيّر ملفاتها؛ أعد تثبيت الحزمة أو حدّثها عند الحاجة.
- اللانشر لا يحتاج Python ولا اتصالًا بالإنترنت، ولا يرسل أي بيانات.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.

## الحقوق

- **اللعبة:** Queen's Domain — جميع الحقوق لأصحابها ومطوّريها وناشريها.
- **الخط:** Vazirmatn — رخصة SIL Open Font License 1.1 (مضمّن داخل رقعة اللعبة).
- **التعريب والقناة:** The Missing Level — ألعبني بالعربي.
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.

التفاصيل الكاملة في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for **Queen's Domain** (Steam AppID 1799840): menus, settings, dialogues, narrative texts and intro subtitles — 2,300 strings translated into Modern Standard Arabic. The patch installs a single `.pak` (`QueensDomain-WindowsNoEditor_P.pak`) containing the Arabic/English locres tables and 14 embedded Arabic `.ufont` faces based on Vazirmatn (SIL OFL 1.1). A standalone Arabic launcher (`QueensDomainArabic.exe`) detects the Steam install, backs up, installs, verifies and removes the patch. No save files are touched; no Python or network connection is required. Unofficial fan localization by The Missing Level. All game assets and names belong to their owners.
