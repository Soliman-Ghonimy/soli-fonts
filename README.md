<div dir="rtl">

# خطوط Soli

[![DOI](https://zenodo.org/badge/github/1502379041.svg)](https://doi.org/10.5281/zenodo.25394682)

عائلة خطوط عربية مفتوحة المصدر لكتب الرياضيات والإحصاء، أعدّها سليمان غنيمي. في كل خط حروف يونانية ورموز رياضية وأرقام عربية وغربية، والحروف اللاتينية فيه مصغّرة لتناسب حجم النص العربي.

| الخط | الإصدار | الأساس | يناسب |
|---|---|---|---|
| Soli Naskh | 0.402 | Noto Naskh Arabic | النص العربي العام، ولاتيني مذيّل بنسبة 80% |
| Soli Kutub | 0.501 | Soli Naskh | الأحجام الصغيرة، ولاتيني وأرقام غير مذيّلة، وعريض أخف |
| Soli Amiri | 0.102 | Amiri 1.003 | الطابع الأميري التقليدي، ولاتيني بنسبة 90% |

لكل خط وزنان: عادي (Regular) وعريض (Bold). وصفحات العرض في مجلد `specimens`.

## التحميل والتثبيت على Windows

1. افتح صفحة **Releases** في هذا المستودع، ونزّل الملف المضغوط للخط الذي تريده.
2. فك الضغط، وحدّد ملفي `.ttf`، ثم انقر بالزر الأيمن واختر **Install for all users**.
3. إن كان عندك إصدار أقدم من الخط نفسه، فأغلق Word واحذفه أولًا من Settings > Personalization > Fonts.

## الاستخدام في Word

- اختر الخط للنص العربي (Complex) واللاتيني (Latin) معًا، من مربع الخط أو من نمط Normal.
- المعادلات المكتوبة بمحرر المعادلات تبقى بخط Cambria Math، وهذا مقصود.
- الخطوط تسمح بالتضمين، فيمكنك تفعيل File > Options > Save > Embed fonts in the file، وتظهر كما هي في PDF.

## الاستخدام في LuaLaTeX

```latex
\usepackage[bidi=basic]{babel}
\babelprovide[import,main]{arabic}
\babelfont{rm}[Renderer=HarfBuzz,BoldFont=SoliNaskh-Bold.ttf]{SoliNaskh-Regular.ttf}
```

يُفضّل LuaLaTeX على XeLaTeX، لأن XeLaTeX قد يعكس الأرقام العشرية داخل الجداول العربية.

## حدود معروفة

- لا يوجد خط مائل (Italic).
- علامات التشكيل اللاتينية المركّبة لا تُضبط دائمًا فوق الحروف اليونانية والرموز؛ اكتب مثل θ̂ وX̄ بمحرر المعادلات.

## الاستشهاد

إن استعملت هذه الخطوط في كتاب أو بحث، فيمكنك الاستشهاد بها هكذا:

> Ghonimy, S. (2026). *Soli fonts: Arabic fonts for mathematics and statistics books* [Font family]. Zenodo. https://doi.org/10.5281/zenodo.25394682

هذا الرقم يشير دائمًا إلى أحدث إصدار. أما الإصدار v2026.12.18 وحده فرقمه 10.5281/zenodo.25394685.

## الرخصة

الخطوط مرخّصة برخصة SIL Open Font License 1.1 (ملف `OFL.txt`). يحق لك استعمالها وتضمينها في أي مستند، وبيع الكتب والملفات المكتوبة بها دون قيد. ويحق لك تعديلها وإعادة توزيعها بالرخصة نفسها. ولا يجوز بيع الخطوط وحدها.

## الحقوق

هذه الخطوط نسخ معدّلة من خطوط مفتوحة، وحقوق أصحابها الأصليين محفوظة:

- Noto Naskh Arabic وNoto Serif وNoto Sans وNoto Sans Math: The Noto Project Authors.
- Amiri: The Amiri Project Authors.
- STIX Two: The STIX Fonts Project Authors.

التعديلات: سليمان غنيمي، 2026. تفاصيل كل إصدار في ملف `FONTLOG.txt` داخل مجلد الخط.

للأسئلة والاقتراحات افتح **Issue** في هذا المستودع: https://github.com/Soliman-Ghonimy/soli-fonts/issues

</div>

---

# Soli fonts

[![DOI](https://zenodo.org/badge/github/1502379041.svg)](https://doi.org/10.5281/zenodo.25394682)

An open-source family of Arabic fonts for mathematics and statistics books, made by Soliman Ghonimy. Each font has Greek letters, math symbols, and Arabic and Western digits, with Latin letters scaled to match the Arabic text.

| Font | Version | Based on | Best for |
|---|---|---|---|
| Soli Naskh | 0.402 | Noto Naskh Arabic | General Arabic text; serif Latin at 80% |
| Soli Kutub | 0.501 | Soli Naskh | Smaller sizes; sans-serif Latin and digits, lighter Bold |
| Soli Amiri | 0.102 | Amiri 1.003 | Traditional Amiri style; Latin at 90% |

Each font comes in Regular and Bold. Specimens are in the `specimens` folder.

## Download and install on Windows

1. Open the **Releases** page of this repository and download the zip for the font you want.
2. Unzip it, select the two `.ttf` files, right-click and choose **Install for all users**.
3. If an older version of the same font is installed, close Word and remove it first in Settings > Personalization > Fonts.

## Word

- Set the font for both Arabic (Complex) and Latin text, in the font dialog or in the Normal style.
- Equations made with the equation editor stay in Cambria Math; this is intended.
- The fonts allow embedding: turn on File > Options > Save > Embed fonts in the file. PDFs keep the font.

## LuaLaTeX

```latex
\usepackage[bidi=basic]{babel}
\babelprovide[import,main]{arabic}
\babelfont{rm}[Renderer=HarfBuzz,BoldFont=SoliNaskh-Bold.ttf]{SoliNaskh-Regular.ttf}
```

LuaLaTeX is recommended over XeLaTeX, which can reverse decimal numbers in Arabic tables.

## Known limitations

- No Italic.
- Combining accents are not always placed well over Greek letters and symbols; write θ̂ or X̄ with the equation editor.

## Citation

If you use these fonts in a book or paper, please cite:

> Ghonimy, S. (2026). *Soli fonts: Arabic fonts for mathematics and statistics books* [Font family]. Zenodo. https://doi.org/10.5281/zenodo.25394682

This DOI always resolves to the latest release. Release v2026.12.18 alone has DOI 10.5281/zenodo.25394685.

## License

Licensed under the SIL Open Font License 1.1 (`OFL.txt`). You may use and embed the fonts in any document, and sell books and files set in them without restriction. You may modify and redistribute them under the same license. The fonts may not be sold by themselves.

## Credits

These fonts are Modified Versions of open fonts; the original authors keep their copyright:

- Noto Naskh Arabic, Noto Serif, Noto Sans and Noto Sans Math: The Noto Project Authors.
- Amiri: The Amiri Project Authors.
- STIX Two: The STIX Fonts Project Authors.

Modifications: Soliman Ghonimy, 2026. Each font's `FONTLOG.txt` lists the changes in every version.

For questions and suggestions, open an **Issue** in this repository: https://github.com/Soliman-Ghonimy/soli-fonts/issues
