# महाभारतस्तोत्रसुधा

The stutis of the Mahābhārata, one folder for each parva. `mahabharata-stotra-sudha.tex` is the book, in the order of the text.

The text is the Kumbhakoṇam edition (southern recension), from the e-text of SARIT in [Mahabharatam](https://github.com/stotrasamhita/Mahabharatam); it is itself not proofread outside Virāṭaparva. The places below, and the `%` after each verse, are its adhyāyas and verses, not those of Gita Press. The marks of the edition for passages of particular recensions (quotation marks, square brackets) are dropped. Every line was compared with the critical edition (GRETIL): plain misprints were corrected, each with a line `% e-text: …` under the verse, and variants were left as they are, with `% ?` where the reading is in doubt.

**Not proofread yet.** Doubtful readings are marked `% ?` in the files, and counted in the last column below.

## Building

```bash
latexmk -xelatex mahabharata-stotra-sudha.tex
```

It needs XeLaTeX and the fonts Sanskrit 2003 and Candara. `shloka.sty`, `autocols.sty`, `devata.sty`, `preamble.tex` and `devata-images/` are copies from [stotra-sangrahah](https://github.com/stotrasamhita/stotra-sangrahah), so that this folder builds by itself.

## Stotras shared with स्तोत्रमहोदधिः

This repository has the complete collection. [स्तोत्रमहोदधिः](https://github.com/stotrasamhita/stotra-sangrahah) has only a selection from it, as copies. `shared.tsv` lists the stotras kept in both places, and with the two repositories side by side,

```bash
python3 check_shared.py
```

shows any whose text differs. **Correct a shared stotra in both.** When another one is taken into स्तोत्रमहोदधिः, add its line to `shared.tsv`.

## The stotras

| Mahābhārata | Stuti | File | `% ?` |
|---|---|---|---|
| 1.3.57–68 | उपमन्युकृत-अश्विनीस्तुतिः | `parva-01/UpamanyuKrtaAshviniStuti.tex` | 1 |
| 1.3.134b–142 | उत्तङ्ककृत-नागस्तुतिः | `parva-01/UttankaKrtaNagaStuti.tex` |  |
| 1.3.146–149 | उत्तङ्ककृत-इन्द्रस्तुतिः | `parva-01/UttankaKrtaIndraStuti.tex` |  |
| 1.23.15b–26 | देवकृत-गरुडस्तुतिः | `parva-01/DevaKrtaGarudaStuti.tex` |  |
| 1.25.7b–17 | कद्रूकृत-इन्द्रस्तुतिः | `parva-01/KadruKrtaIndraStuti.tex` |  |
| 1.189.24–27 | वसिष्ठकृत-सूर्यस्तुतिः | `parva-01/VasishthaKrtaSuryaStuti.tex` |  |
| 1.255.23b–31a | मन्दपालकृत-अग्निस्तुतिः | `parva-01/MandapalaKrtaAgniStuti.tex` |  |
| 1.258.7–19 | शार्ङ्गककृत-अग्निस्तुतिः | `parva-01/SharngakaKrtaAgniStuti.tex` | 1 |
| 2.32.43–52 | सहदेवकृत-अग्निस्तुतिः | `parva-02/SahadevaKrtaAgniStuti.tex` |  |
| 2.90.43–47 | द्रौपदीकृत-कृष्णप्रार्थना | `parva-02/DraupadiKrtaKrishnaPrarthana.tex` |  |
| 3.3.17–50 | युधिष्ठिरकृत-सूर्यस्तुतिः | `parva-03/YudhishthiraKrtaSuryaStuti.tex` | 2 |
| 3.3 | सूर्याष्टोत्तरशतनामस्तोत्रम् | `parva-03/SuryaAshtottaraShatanamaStotram.tex` |  |
| 3.12.11–44 | अर्जुनकृत-कृष्णस्तुतिः | `parva-03/ArjunaKrtaKrishnaStuti.tex` |  |
| 3.12.52–62 | द्रौपदीकृत-कृष्णस्तुतिः | `parva-03/DraupadiKrtaKrishnaStuti.tex` |  |
| 3.39.74–82 | अर्जुनकृत-शिवस्तुतिः | `parva-03/ArjunaKrtaShivaStuti.tex` | 1 |
| 3.101.21–26; 3.102.1–5 | देवकृत-विष्णुस्तुतिः (कालेयवधे) | `parva-03/DevaKrtaVishnuStuti-Kaleya.tex` |  |
| 3.204.14–23 | उदङ्ककृत-विष्णुस्तुतिः | `parva-03/UdankaKrtaVishnuStuti.tex` |  |
| 3.233.3–9 | स्कन्दनामस्तोत्रम् | `parva-03/SkandaNamaStotram.tex` | 1 |
| 3.233.10–21 | मार्कण्डेयकृत-स्कन्दस्तुतिः | `parva-03/MarkandeyaKrtaSkandaStuti.tex` |  |
| 3.264.8–15 | द्रौपदीकृत-कृष्णस्तुतिः (दुर्वासआगमने) | `parva-03/DraupadiKrtaKrishnaStuti-Durvasas.tex` |  |
| 4.8 | दुर्गास्तोत्रम् (युधिष्ठिरकृतम्) | `parva-04/YudhishthiraKrtaDurgaStotram.tex` |  |
| 5.10.6b–9 | देवकृत-विष्णुस्तुतिः (वृत्रवधे) | `parva-05/DevaKrtaVishnuStuti-Vrtra.tex` |  |
| 5.16.1–8 | बृहस्पतिकृत-अग्निस्तुतिः | `parva-05/BrihaspatiKrtaAgniStuti.tex` |  |
| 5.16.14–18a | बृहस्पतिकृत-इन्द्रस्तुतिः | `parva-05/BrihaspatiKrtaIndraStuti.tex` |  |
| 6.23 | दुर्गास्तुतिः (अर्जुनकृता) | `parva-06/ArjunaKrtaDurgaStuti.tex` |  |
| 6.35 (Gītā 11.15–31, 36–46) | अर्जुनकृत-विश्वरूपस्तुतिः | `parva-06/ArjunaKrtaVishvarupaStuti.tex` |  |
| 6.65.47–75 | ब्रह्मकृत-वासुदेवस्तुतिः | `parva-06/BrahmaKrtaVasudevaStuti.tex` | 2 |
| 6.68.2–11 | ब्रह्मर्षिकृत-कृष्णस्तवः | `parva-06/BrahmarshiKrtaKrishnaStavah.tex` |  |
| 7.80 | श्रीकृष्णार्जुनकृत-रुद्रस्तोत्रम् | `parva-07/RudraStotram.tex` |  |
| 7.202.76–83 | नारायणकृत-रुद्रस्तुतिः | `parva-07/NarayanaKrtaRudraStuti.tex` | 2 |
| 7.203.9–18, 29–50, 148–152 | शतरुद्रीयम् (व्यासप्रोक्तम्) | `parva-07/Shatarudriyam-Vyasa.tex` | 1 |
| 8.24.60–66 | देवकृत-शिवस्तुतिः (त्रिपुरवधे) | `parva-08/DevaKrtaShivaStuti-Tripura.tex` | 1 |
| 9.43.30–32 | वसिष्ठकृत-सरस्वतीस्तुतिः | `parva-09/VasishthaKrtaSarasvatiStuti.tex` |  |
| 10.7.2–12 | अश्वत्थामकृत-शिवस्तुतिः | `parva-10/AshvatthamaKrtaShivaStuti.tex` | 1 |
| 12.42.2–16, 18 | युधिष्ठिरकृत-कृष्णनामस्तुतिः | `parva-12/YudhishthiraKrtaKrishnaNamaStuti.tex` |  |
| 12.46 | भीष्मस्तवराजः | `parva-12/BhishmaStavaraja.tex` |  |
| 12.50.2–9 | भीष्मकृत-कृष्णस्तुतिः | `parva-12/BhishmaKrtaKrishnaStuti.tex` |  |
| 12.210.10–87 | अनुस्मृतिस्तोत्रम् | `parva-12/AnusmritiStotram.tex` |  |
| 12.290.74–185, 197–208 | दक्षकृत-शिवसहस्रनामस्तुतिः | `parva-12/DakshaKrtaShivaSahasranamaStuti.tex` | 4 |
| 12.346.4 | नारदकृत-नारायणनामस्तोत्रम् (श्वेतद्वीपे) | `parva-12/NaradaKrtaNarayanaNamaStotram.tex` | 1 |
| 12.357.38–45 | ब्रह्मकृत-हयग्रीवस्तुतिः | `parva-12/BrahmaKrtaHayagrivaStuti.tex` |  |
| 13.42.33–53 | गरुडकृत-विष्णुस्तुतिः | `parva-13/GarudaKrtaVishnuStuti.tex` | 1 |
| 13.45.275–318 | उपमन्युकृत-शिवस्तुतिः | `parva-13/UpamanyuKrtaShivaStuti.tex` |  |
| 13.45.395–411 | कृष्णकृत-शिवस्तुतिः | `parva-13/KrishnaKrtaShivaStuti.tex` |  |
| 13.47.12–65 | तण्डिकृत-शिवस्तुतिः | `parva-13/TandiKrtaShivaStuti.tex` | 1 |
| 13.48 | शिवसहस्रनामस्तोत्रम् | `parva-13/ShivaSahasranamaStotram.tex` |  |
| 13.207.35–39 | मुनिकृत-शिवस्तुतिः | `parva-13/MuniKrtaShivaStuti.tex` |  |
| 13.254 | विष्णुसहस्रनामस्तोत्रम् | `parva-13/VishnuSahasranamaStotram.tex` |  |
| 14.52.8–16 | अर्जुनकृत-कृष्णस्तुतिः (अनुगीतापर्वणि) | `parva-14/ArjunaKrtaKrishnaStuti-Anugita.tex` |  |
| 14.55.7–14 | उदङ्ककृत-विश्वरूपस्तुतिः | `parva-14/UdankaKrtaVishvarupaStuti.tex` |  |
| 14.114.37–44 | युधिष्ठिरकृत-कृष्णस्तुतिः | `parva-14/YudhishthiraKrtaKrishnaStuti.tex` |  |
