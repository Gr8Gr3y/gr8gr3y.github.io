<!-- BOOKOMX_LANG_BAR_START -->
<p align="center"><a href="./README.md">English</a> &middot; <a href="./README.uk.md">Українська</a> &middot; <a href="./README.ru.md">Русский</a> &middot; <a href="./README.de.md">Deutsch</a> &middot; <a href="./README.es.md">Español</a> &middot; <a href="./README.fr.md">Français</a> &middot; <a href="./README.pt.md">Português</a> &middot; <a href="./README.it.md">Italiano</a> &middot; <a href="./README.pl.md">Polski</a> &middot; <a href="./README.ja.md">日本語</a> &middot; <a href="./README.zh-Hans.md">简体中文</a> &middot; <a href="./README.ko.md">한국어</a> &middot; <a href="./README.ar.md">العربية</a> &middot; <a href="./README.he.md">עברית</a> &middot; <a href="./LANGUAGES.md">🌐 Kõik 40 keelt</a></p>
<!-- BOOKOMX_LANG_BAR_END -->

<div align="center">

# #Gr3y's BooKomX — Book Kommander eXtended

**Terviklik võrguühenduseta digiraamatukogu ökosüsteem Androidile**  
**Mitmepaneeliline failihaldur · Metaandmed ja OCR · Kataloog ja Teadmusgraaf · Sisseehitatud lugeja**

*Reklaamivaba · Kontota · 20+ raamatu- ja koomiksivormingut · 40 keelt (sh RTL) · E-Ink*

> **Avaldamise staatus:** BooKomX (`com.bookomx.app`, v1.0.0) ja kerge kaasrakendus AeBRen (`com.aebren.app`, v1.0.3) on testimise lõpetanud ning ootavad Google Play avaldamiskinnitust.  
> **Tugi ja tagasiside:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

![01. Mitmepaneeliline failihaldur](./assets/screenshots/01-commander-dual-pane.webp)

</div>

---

## Sisukord

1. [Mis on BooKomX ja peamised võimalused](#sec-overview)
2. [Moodul 1: Mitmepaneeliline failihaldur ja hulgitöötlus](#sec-files)
3. [Moodul 2: Raamatukogu kataloog ja Knowledge Engine](#sec-catalog)
4. [Interaktiivne Teadmusgraaf näitel](#sec-graph)
5. [Moodul 3: Sisseehitatud lugeja, koomiksid ja Tsitaadikeskus](#sec-reader)
6. [Toetatud vormingud (20+ raamatu-, koomiksi- ja dokumenditüüpi)](#sec-formats)
7. [Läbipaistev litsents (Reklaamivaba)](#sec-pricing)
8. [Arendusplaan (Roadmap)](#sec-roadmap)
9. [Kerge kaasrakendus: AeBRen (Tasuta)](#sec-companion)
10. [Privaatsus, turvalisus ja DRM-poliitika](#sec-privacy)
11. [Korduma kippuvad küsimused (KKK) ja tugi](#sec-faq)

---

<a id="sec-overview"></a>
## 1. Mis on BooKomX ja peamised võimalused

**Võta täielik, 100% võrguühenduseta kontroll oma digiraamatukogu üle #Gr3y’s BooKomX-iga (Book Kommander eXtended) — spetsiaalne e-raamatute failihaldur, mitmepaaniline komandör, hulgiümbernimetaja ja metaandmete stuudio Android telefonidele, tahvlitele ja E-Ink lugeritele.**

Loodud suurtele kogudele sisemälus, SD-kaartidel ja USB OTG ketastel, haldab BooKomX raamatuformaate (FB2, FB3, EPUB 2/3, KEPUB, MOBI, AZW/AZW3, krüpteerimata AZW8/KFX, Markdown YAML, PDF, DjVu, koomiksid ja manga (CBZ, CBR kirjutuskaitstud UnRAR, CB7, CBT, CBA) ja *.zip arhiivid) kohalikult — null reklaami, ilma jälgimise, kontode ja pilveta.

### FAILIHALDUS JA MITMEPAANILINE KOMANDÖR

- Telefoni mitmepaaniline haldur: Vali 2–5 libistatava vahelehe VÕI muudetava Ülemine/Alumine jaotuse vahel, jagatud lõikelaua ja nutika kleepimisega mis tahes paneeli või Loendisse.
- 2-paaniline tahvlirežiim: Lülita iga paneel Failide (kaks kausta kõrvuti), Loendi ja Eelvaate (sisseehitatud lugeja ühe puudutusega täisekraaniks) vahel, pluss lohistamine, kettad ja lemmikud.
- Kompaktne mobiiliriba: Vaikimisi ainult ikoonid (sildid valikuliselt), kokkupandav otsing, pika vajutuse vihjed igal nupul, Toimingukonsool ja Täisekraan.
- Hulgiümbernimetamine ja if()-valemid: Laiendatud sildid ({authors}, {title}, {series}, {series_num}, {year}, {year_origin}, {translators}, {publisher}, {isbn}, {lang}, {genre}, {version}), Regex Workbench, transliteratsioon ja konfliktijärjekord.
- Mitmetasandiline kaustasorteerimine: Korrasta tuhanded raamatud kohapeal alamkaustadesse (nt /{authors}/{series}/{title} ({year})).
- Otsene metaandmete ja kaante stuudio: Muuda silte ja vaheta kaasi otse FB2, FB3, EPUB, KEPUB, MOBI, AZW3, Markdown, PDF ja CBZ (ComicInfo.xml) failides.
- Kohalik OCR ja avatud kataloogid: Teksti eraldamine, võrguühenduseta OCR tiitellehtedelt ja otsing avatud kataloogidest (SRU / OAI-PMH / Open Library).
- SHA-256 duplikaadid ja kohalik Prügikast (.BooKomXTrash): Leia 100% identsed koopiad ≥ 1 koopia kaitsega grupis; kustuta .BooKomXTrash (.nomedia) kausta täpse taastamisega.
- 6 režiimiga võrguühenduseta otsing (14 välja): Tavaline, Täpne, Hägus, Sarnasus, Semantiline (40 keelt) ja Hübriid.
- Sisseehitatud lugeja, teemad, E-Ink ja 40 keelt: Loe StarDict/DSL sõnastike, TTS-i ja koomiksid/manga (Manga RTL, Webtoon) toega; heledad, tumedad, Green Metal ja E-Ink teemad; 40 keelt (sh RTL) ja JSON-varundus.
- Iidne pärgamendirull (6 stiili) ja Tsitaadibaas: 3-kihiline protseduuriline pärgament (sh Öö ja E-Ink), esiletõstude otsing, kiirmuutmine, #sildid, PNG/SVG Tsitaadikaardid ja Kataloogi „Järjehoidjad ja tsitaadid“ otsese hüppega.

BooKomX-iga ei pea sa valima korraliku failihalduri, põhjaliku kataloogi ja mugava e-raamatulugeja vahel. Iga moodul avaneb iseseisvalt, mäletab su järge ja töötab täielikult võrguühenduseta.

### Vaheta mooduleid või ava kindel raamat otse

Ülariba lülitab Failide, Kataloogi ja Lugeja vahel kausta või lehte kaotamata ning raamatu tegevused annavad edasi täpselt valitud väljaande.

### Kohanda tööriistaribasid, teemasid ja E-Ink-i

Tõsta harva kasutatavad nupud (⋮)-menüüsse või peida need. Kaksteist teemat — sh Green Metal ja E-Ink — pakuvad puhast kontrasti.

> 💡 **Nipp:** Nuppude paigutus salvestub igale moodulile eraldi.

### Vaikimisi üks ikoon, eraldi mooduliikoonid soovi korral

Pärast paigaldamist näed üht puhast BooKomX-i ikooni. Hoia seda all Lugeja ja Kataloogi otseteede jaoks või lülita eraldi ikoonid sisse Seaded → Teema alt.

### 20+ vormingut, võrguvaba privaatsus, kaaslane AeBRen ja tugi

BooKomX töötab 100% võrguvabalt ilma reklaamide, konto ja jälgimiseta 20+ raamatu- ja koomiksivorminguga ning austab DRM-i. Lihtsaks ümbernimetamiseks on tasuta kaaslane AeBRen.

**Kuidas teha:**
1. Kasuta võrguvabalt EPUB, KEPUB, FB2/FB2.ZIP, FB3, MOBI, AZW/AZW3, KFX/AZW8, PDF, DjVu, CBZ/CBR/CB7/CBT/CBA, DOC/DOCX/ODT/RTF, HTML/MHTML, MD ja TXT.
2. Varunda mallid, RegEx ja seaded JSON-faili.
3. Tugi e-postiga: gr8gr3y@gmail.com.

> 💡 **Nipp:** Kõik failid, kataloog, märkmed ja OCR jäävad ainult sinu seadmesse.

---

<a id="sec-files"></a>
## 2. Moodul 1: Mitmepaneeliline failihaldur ja hulgitöötlus

Korrasta allalaadimisi, SD-kaarte ja arhiive mitmel sõltumatul paneelil. BooKomX näitab alati eelvaadet enne ühegi faili ümbernimetamist.

### Nutikad mallid ja automaatne kaustadesse sortimine

Muuda segased failinimed ühtlaseks raamatukoguks metaandmete ja if()-tingimuste abil.

> **Näide:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")  →  Shelley M./Frankenstein [1818].epub

### Mitmepaneeliline vaade ja Pakktöötluse loend

Ava 2–5 paneeli ja kogu raamatud eri kaustadest Pakktöötluse loendisse faile kopeerimata.

> 💡 **Nipp:** Loendist eemaldamine kustutab ainult viite — fail kettal jääb puutumata.

### Täpsed SHA-256 duplikaadid ja Prügikast

Leia baiditäpsusega koopiad teisi tõlkeid ohustamata ning tõsta ülejäägid turvaliselt Prügikasti.

### Metaandmed, kaaned, võrguühenduseta OCR ja sidecar-failid

Muuda autoreid, sarju, žanre ja kaasi EPUB-, FB2-, MOBI-, AZW3-, KFX- ja PDF-failides ning kasuta skannitud raamatutel võrguühenduseta OCR-i.

### Visuaalne plokkmalliredaktor ja bibliograafia lugemine

Koosta ümbernimetamise valemeid värvilisi plokke lohistades (14 silti, /, if(), Tagasi/Edasi, 240-baidine UTF-8 piir ja translitereerimine) või loe andmed tiitellehtedelt.

**Kuidas teha:**
1. Ava Malliredaktor, lohista plokid paika ja kontrolli reaalajas eelvaadet.
2. Raamatu omadustes ava bibliograafia lugemine PDF, DjVu, EPUB, FB2, MOBI, AZW3, KFX või MD lehtedelt.
3. Märgi tekst või skannitud ala võrguvaba OCR-i jaoks, kontrolli Open Library / Crossref / Wikidata kaudu ja vali „Salvesta ja nimeta ümber“.

> **Näide:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")

> 💡 **Nipp:** Mallisildid on kõigis 40 keeles ühesugused.

### RegEx töökoda (Regulaaravaldised)

Puhasta veebilisandid, topelttühikud ja suurtähed sadadest failidest: 4 ulatust, 14 raamatueelseadet, Unicode (/u), kirjasüsteemid ja muutjad (\U, \L, \T, \A...\E).

**Kuidas teha:**
1. Ava Seaded → RegEx töökoda ja vali ulatus.
2. Kasuta eelseadet või loo oma reegel.
3. Testi tulemust reaalajas Enne → Pärast vaates.

> **Näide:** Muster: \s*\[(?:sample|raw)\]  →  eemaldatakse enne malli

> 💡 **Nipp:** Metaandmete väljade ulatus eemaldab müra enne if()-tingimusi.

### Võrguvaba otsing 14 väljal (6 režiimi + NLU) ja Salvestuskohad

Otsi 100% võrguvabalt 14 väljalt 6 režiimis (Tavaline, Täpne, Hägus, Semantiline BM25 40 keeles, Sarnasus, Hübriid) NLU-filtrite ja „Salvestuskohad“ ekraaniga.

**Kuidas teha:**
1. Ava Täpsem otsing, vali režiim ja väljad ning vaata vaste %.
2. Lisa päringusse filtrid: välistused (-vampiir), keel (lang:et), aastad (1980-1995, >2015).
3. Juurkaustas vajuta Üles sisemälu, SD-kaartide ja USB OTG vaatamiseks.

> **Näide:** ulme -vampiir 1980-1995 lang:et  →  võrguvabad tulemused

> 💡 **Nipp:** Hägus režiim andestab trükivead ilma internetita.

### Koomiksid ja manga (CBZ, CBR, CB7, CBT, CBA)

Korrasta ja nimeta koomiksi- ja mangakogusid hulgi ümber koos e-raamatutega nii AeBRenis kui ka BooKomX-is. Metaandmed loetakse failidest ComicInfo.xml, MetronInfo.xml ja ComicBookInfo.

**Kuidas teha:**
1. Lisa CBZ, CBR (RAR4/RAR5 ainult loetava UnRAR-iga), CB7 (7-Zip), CBT / CBT.GZ (TAR) või CBA faile.
2. Kontrolli Sarja, Numbrit, Pealkirja, Autorit/Kunstnikku, Kirjastajat, Aastat ja Kaant (FrontCover).
3. BooKomX salvestab ComicInfo.xml otse .CBZ-faili pilte uuesti pakkimata; CBR, CB7, CBT ja CBA jäävad ainult loetavaks.

> **Näide:** {series}/{series} #{series_num} — {title} ({year}).{ext} → „Sandman/Sandman #01 — Sleep of the Just (1989).cbz“

> 💡 **Nipp:** Muudetavate siltide jaoks kasuta .CBZ-vormingut. Vanad .CBA (ACE) arhiivid tuntakse ümbernimetamisel ära; lugemiseks paki ümber .CBZ-ks.

### OPDS 1.2/2.0 kataloogid, võrgusalvestus ja seadete otsing 40 keeles

Sirvi OPDS-katalooge, WebDAV/Calibre/LAN-i ja otselinke Commanderist või lugeri avalehelt ning leia iga säte otsinguga hetkega.

**Kuidas teha:**
1. Ava OPDS / Võrk paneel või OPDS ja allikad ning lisa OPDS 1.2/2.0, WebDAV või URL.
2. Puuduta Kopeeri (või Lõikelaud → kohalik kaust → Kleebi), vali vormingud ja Autor/Sari alamkaustad.
3. Sisesta Seadete otsingusse märksõna (nt „veerised“, „E-Ink“, „OPDS“), et hüpata kohe esiletõstetud valikule.

> **Näide:** Vali OPDS-kataloogist 5 raamatut, märgi EPUB + FB2 ja loo automaatselt Autor/Sari kaustad.

> 💡 **Nipp:** OPDS-paneelid on turvalisuse huvides kirjutuskaitstud; kopeeritud raamatud indekseeritakse kohe kohapeal.

<details>
<summary><strong>Ava tingimusliku valemi if() näide</strong></summary>

Tingimuslikud `if()`-plokid jätavad tühjad eraldajad automaatselt vahele, kui raamatul puudub sari:

```text
{authors} / if({series}, "{series} / {series_num} - ", "") + {title} ({year})
```

| Algne nimi | Tulemus |
| --- | --- |
| `download_book_0491_final.fb2.zip` | `Frank Herbert/Dune/01 - Dune (1965).fb2.zip` |
| `standalone_novel_scan_2021.epub` | `Andy Weir/Project Hail Mary (2021).epub` |
| `78231_asimov_foundation2.pdf` | `Isaac Asimov/Foundation/02 - Foundation and Empire (1952).pdf` |

</details>

<figure>
  <img src="./assets/screenshots/02-template-builder.webp" alt="02. Visuaalne if()-valemikoostaja" />
  <figcaption><strong>02. Visuaalne if()-valemikoostaja</strong> — Loo tingimuslikke nime- ja kaustamalle reaalajas eelvaatega ilma üleliigsete märkideta.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/03-metadata-and-biblio.webp" alt="03. Metaandmete stuudio ja võrguühenduseta OCR" />
  <figcaption><strong>03. Metaandmete stuudio ja võrguühenduseta OCR</strong> — Muuda silte ja kaasi otse failis, otsi bibliograafiat või kasuta võrguühenduseta OCR-i.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/04-batch-preview.webp" alt="04. Turvaline Enne / Pärast eelvaade" />
  <figcaption><strong>04. Turvaline Enne / Pärast eelvaade</strong> — Kontrolli iga uut nime ja teed enne käivitamist — ilma ülekirjutamise ohuta.</figcaption>
</figure>

---

<a id="sec-catalog"></a>
## 3. Moodul 2: Raamatukogu kataloog ja Knowledge Engine

Kaust mahutab raamatu vaid ühte kohta. BooKomX Kataloog hoiab Teose lahus tõlgetest, väljaannetest ning paber- ja digieksemplaridest.

### Teosed, tõlked, väljaanded ja paberraamatud

Koonda originaal, tõlked, e-raamatud ja riiuli paberraamatud ühe Teose kaardi alla.

### Üks isik, mitu nime, keelt ja rolli

Salvesta pseudonüümid ja eri tähestike kirjapildid ühele Isiku kaardile täpsete rollidega (Autor, Tõlkija, Illustraator, Toimetaja).

> **Näide:** Mary Shelley · Mary Wollstonecraft Godwin · Мэри Шелли → üks kaart.

### Tüübiga seosed, Graaf, Ajajoon ja Geograafia

Talleta peresidemed, kirjandusringid ja mõjutused ning uuri raamatukogu Graafi, Ajajoone või Geograafia vaates.

### Nutikogud, semantilised märkmed ja Raamatukoguarst

Salvesta dünaamilisi filtreid, järgi tagasiviiteid (Backlinks) ja kontrolli kataloogi Raamatukoguarstiga.

### Kataloogi „Järjehoidjad ja tsitaadid“, kõik väljaanded ja teravad kaaned

Kõik järjehoidjad ja tsitaadid on koondatud lugeja 4. vahekaardile „Tsitaadid“ ning Kataloogi jaotisse „Järjehoidjad ja tsitaadid“. Kuvatakse kõik väljaanded ja väikeseid kaasi ei venitata uduseks.

**Kuidas teha:**
1. Ava Kataloog → Järjehoidjad ja tsitaadid üle kogu kogu otsimiseks sõnade, värvide ja #siltide järgi.
2. Vaheta Voog / Raamatute kaupa vaadet ja ekspordi Markdowni, HTML-i, TXT-sse või JSON-i.
3. Puuduta „Ava raamatus“, et hüpata täpsesse kohta.

<figure>
  <img src="./assets/screenshots/05-catalog-shelf.webp" alt="05. Raamatukogu kataloog ja nutiriiulid" />
  <figcaption><strong>05. Raamatukogu kataloog ja nutiriiulid</strong> — Koonda e-raamatud, koomiksid, tõlked, väljaanded ja paberraamatud ühte kohalikku kataloogi.</figcaption>
</figure>

---

<a id="sec-graph"></a>
## 4. Interaktiivne Teadmusgraaf näitel

### Villa Diodati ring ja sild ulmekirjandusse (1792–1912 · Genf · London · Pariis · Baltimore)

Tormisel 1816. aasta juunil — „suveta aastal“ — kogunesid noored sõbrad küünlavalgel Genfi järve äärsesse Villa Diodatisse ja võtsid ette kummituslugude võistluse. Ühe nädalaga sündisid „Frankenstein“ ja „Vampiir“, käivitades peresidemete, tõlgete ja mõjutuste võrgustiku kuni „Dracula“, Charles Baudelaire’i ja Jules Verne’ini.

**Interaktiivne kirjandusseoste graaf** — Puuduta ükskõik millist kirjanikku, et näha tema seoseid, põhiteost, paika ja rolli BooKomX-is.

```mermaid
graph LR
  godwin["W. Godwin ja M. Wollstonecraft (1756–1836)"]
  mary["Mary Shelley (1797–1851)"]
  percy["Percy B. Shelley (1792–1822)"]
  byron["Lord Byron (1788–1824)"]
  polidori["John Polidori (1795–1821)"]
  stoker["Bram Stoker (1847–1912)"]
  poe["Edgar Allan Poe (1809–1849)"]
  baudelaire["Ch. Baudelaire (1821–1867)"]
  verne["Jules Verne (1828–1905)"]
  godwin ---|"Vanemad"| mary
  mary ---|"Abikaasa ja toimetaja"| percy
  byron -->|"Villa Diodati, 1816"| mary
  byron -->|"Villa Diodati, 1816"| percy
  byron -->|"Arst ja inspiratsioon"| polidori
  polidori -.->|"Dracula eelkäija"| stoker
  mary -.->|"Ulmekirjanduse liin"| verne
  poe -->|"Tõlkis prantsuse keelde"| baudelaire
  poe -.->|"Inspireeris järje"| verne
```

| # | Otsesed seosed | Põhiteos | Paik |
| --- | --- | --- | --- |
| 1 | **William Godwin ja Mary Wollstonecraft** (1756–1836) — Filosoofid · Vanemad | Naiste õiguste õigustus (1792) | London |
| 2 | **Mary Wollstonecraft Shelley** (1797–1851) — Kirjanik · Ulme pioneer | Frankenstein (1818) | Genf (Villa Diodati) · London |
| 3 | **Percy Bysshe Shelley** (1792–1822) — Luuletaja · Abikaasa · Toimetaja | Vabastatud Prometheus (1820) | Genf · Itaalia |
| 4 | **George Gordon, Lord Byron** (1788–1824) — Luuletaja · Villa Diodati võõrustaja | Childe Haroldi palverännak (1812–1818) | Genf · Veneetsia · Mesolongi |
| 5 | **John William Polidori** (1795–1821) — Arst · Kirjanik | Vampiir (1819) | Genf · London |
| 6 | **Abraham „Bram“ Stoker** (1847–1912) — Romaanikirjanik | Dracula (1897) | Dublin · London |
| 7 | **Edgar Allan Poe** (1809–1849) — Kirjanik · Luuletaja · Kriitik | Grotesksed ja arabesksed lood (1840) | Baltimore · New York |
| 8 | **Charles Baudelaire** (1821–1867) — Luuletaja · Poe tõlkija | Kurja lilled (1857) · Histoires extraordinaires (tõlk., 1856) | Pariis |
| 9 | **Jules Gabriel Verne** (1828–1905) — Kirjanik · Seiklusulme isa | Kakskümmend tuhat ljööd vee all (1870) | Nantes · Pariis · Amiens |

### Kuidas kogu see riiul toimib BooKomX-is 4 sammuga

### 1. Korrasta allalaaditud klassika Failihalduris

Lisa EPUB-, FB2- ja PDF-failid Pakktöötluse loendisse, eemalda täpsed SHA-256 duplikaadid ja nimeta ümber ühe malliga.

> **Näide:** pg84-images.epub  →  Shelley M. - Frankenstein [1818].epub

### 2. Koonda väljaanded ja seo autorid Kataloogis

Pane Poe originaal ja Baudelaire’i tõlge ühe Teose alla, lisa paberist „Dracula“ ja loo graafi seosed.

### 3. Loe, tsiteeri ja seo mainimised Lugejas

Ava „Frankenstein“ Seepia või E-Ink teemas, tõsta esile Villa Diodati ja Lord Byron ning seo Byroni kaardiga.

### 4. Avasta seosed uuesti kuude pärast

Lugedes Verne’i või „Draculat“, ava Graaf või Backlinks Mary Shelley juures — tsitaadid, tõlked ja 1816. aasta on kohe võrguühenduseta käepärast.

<figure>
  <img src="./assets/screenshots/06-knowledge-graph.webp" alt="06. Interaktiivne Teadmusgraaf" />
  <figcaption><strong>06. Interaktiivne Teadmusgraaf</strong> — Uuri visuaalselt seoseid autorite, teoste, tõlkijate, kohtade ja ajastute vahel.</figcaption>
</figure>

---

<a id="sec-reader"></a>
## 5. Moodul 3: Sisseehitatud lugeja, koomiksid ja Tsitaadikeskus

Loe EPUB, FB2/FB3, MOBI, AZW3, KFX, PDF, DjVu, DOCX, ODT, RTF, Markdown, TXT, HTML ja CBZ faile ühes rakenduses. Järjehoidjad ja tsitaadid püsivad kindlalt paigal.

### Tüpograafia, 12 teemat ja 3×3 puutetsoonid

Kohanda fonti, reavahet, veeriseid, PDF/DjVu servade kärpimist ja 3×3 puuteruudustikku.

> 💡 **Nipp:** Lugeja teema on põhirakendusest sõltumatu ja nuppude kohandamine järgib automaatselt lehe värvipaletti.

### Märkmekihid ja valmis viited

Hoia isiklikud mõtted, õpimärkmed ja sõnavara eri kihtides ning ekspordi viiteid APA, MLA, Chicago, Markdown, BibTeX või RIS vormingus.

### Võrguühenduseta sõnastikud (StarDict/DSL), tõlge ja TTS

Otsi sõnu kohalikest StarDict/ABBYY DSL sõnastikest ilma internetita ja kuula raamatuid TTS-iga.

### Otsene sild Kataloogi ja Teadmusgraafi

Vali tekstis kirjaniku nimi või linn ja ava „Olem / Teadmus“, et näha kaarti või siduda semantiline märge faili muutmata.

### Koomiksite, Manga RTL ja Webtooni lugemine

Ava CBZ, CBR (ametlik ainult loetav UnRAR), CB7 ja CBT/CBT.GZ lugejas sujuva suumi, peatükkide ning Manga RTL ja Webtoon-riba režiimidega.

**Kuidas teha:**
1. Kui ComicInfo.xml sisaldab <Manga>YesAndRightToLeft</Manga>, lülitub paremalt vasakule lehitsemine automaatselt sisse.
2. Vaheta seadetes Lehed ↔ Webtoon-riba või vali Auto / LTR / Manga RTL.
3. Lülita paarislehel sisse „Kaas eraldi“, et siselehed joonduksid trükiväljaande järgi.

> 💡 **Nipp:** CBR lahtipakkimine kasutab ametlikku ainult loetavat RARLAB UnRAR teeki (Seaded → Avatud lähtekoodiga litsentsid).

### Teema „Iidne pärgamendirull“ ja turvaline Tagasi-žest

Muuda lugeja 3-kihiliseks protseduuriliseks pärgamendirulliks 6 alamteemaga: Klassikaline pärgament, Keskaegne käsikiri, Vana kaart, Ööpärgament, Kuldilluminatsioon ja E-Ink rull.

**Kuidas teha:**
1. Ava Lugeja seaded → Teema ja puuduta „Iidne rull“, et valida 6 alamteema hulgast.
2. Vaheta igal ajal päeva-, ööpärgamendi või E-Ink stiili vahel.
3. Kui seaded, otsing või paneelid on avatud, sulgeb Tagasi-nupp/žest esmalt paneeli ega välju raamatust.

### Esiletõstude otsing, tähendusvärvid, #sildid ja Tsitaadikaardid

Lülita otsing „Täistekst“ ja „Esiletõstud“ vahel, puuduta esiletõstu kiireks muutmiseks, lisa #silte ja 5 värvi ning loo Tsitaadikaarte (PNG/SVG).

**Kuidas teha:**
1. Tõsta tekst esile ühega 5 värvist ja lisa märkmesse #sildid.
2. Puuduta esiletõstu lehel, et muuta värvi, märkust või luua Tsitaadikaart.
3. Vali otsingus „Esiletõstud“ või salvesta Tsitaadikaart PNG/SVG-na.

### Kohene voogedastus ja kohanduv tausta eemaldamine (PDF, DjVu ja koomiksid)

Ava sadade MB suurused PDF-, DjVu-, CBZ-, CBT- ja CB7-failid millisekunditega O(1) voogedastusega ning puhasta kolletunud skaneeringud hübriidse GPU/Worker mootoriga.

**Kuidas teha:**
1. Ava mis tahes PDF, DjVu või koomiks — lehti laetakse vastavalt vajadusele ilma RAM-i koormamata.
2. Kasuta suumieelseadeid (Laius, Kõrgus, Leht, 100%) telefoni või tahvli jaoks.
3. Vali Tausta eemaldamisel Väljas, Pehme või Range, reguleeri läve ja režiimi (Auto, Kiire GPU, Täpne).
4. Tumedates teemades sulandub paberitaust teemaga ning tume tekst pööratakse automaatselt ümber.

> **Näide:** 180 MB DjVu õpik avab 1. lehe kohe; Pehme + Auto (GPU) eemaldab halli müra Seepias ja Tumedas teemas.

> 💡 **Nipp:** Vanematel E-Ink seadmetel lülitatakse filter teravuse ja kiire lehevahetuse jaoks automaatselt välja.

### Raamatudisaini ja GlyphArt stuudio, Art Core 7.0 ja sisseehitatud .DOC

Loo 3D-initsiaale ja leheraame Rust/WASM Art Core 7.0 abil, kasuta kohalikke tähestikupakke, ühtseid protsentveeriseid ja loe .doc / .doc.zip faile võrguühenduseta.

**Kuidas teha:**
1. Ava Disaini ja GlyphArt stuudio lugeris 3D-mustrite, vääriskivioptika ja 10 dekoorirolli seadistamiseks.
2. Vali Klassikaline SVG, 3D PBR või Hooajaline (10 motiivi) ja jaga stiile BKA1/BKT1 võtmetega.
3. Impordi .alphabet.bookomx.zip pakke tähestikuhalduris.
4. Sea ühtsed protsentveerised (0–25%) EPUB, FB2, DOC, PDF, DjVu ja Pärgamendi jaoks.

> **Näide:** Lülita sisse Gootika + Lumi 40% Art Core 7.0-s, kopeeri BKA1 võti ja rakenda teises tahvlis.

> 💡 **Nipp:** Vanemad Word .doc ja .doc.zip failid avanevad täielikult võrguühenduseta sisseehitatud OLE2 parseriga.

<figure>
  <img src="./assets/screenshots/07-reader-main.webp" alt="07. Sisseehitatud lugeja ja Iidne pärgamendirull" />
  <figcaption><strong>07. Sisseehitatud lugeja ja Iidne pärgamendirull</strong> — Loe EPUB-, FB2-, PDF-, DjVu-, koomiksi- ja mangafaile 12 teemaga (sh Pärgament ja E-Ink), sõnastike ja TTS-iga.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/08-reader-quotes-hub.webp" alt="08. Järjehoidjad, #sildid ja Tsitaadikaardid" />
  <figcaption><strong>08. Järjehoidjad, #sildid ja Tsitaadikaardid</strong> — Otsi esiletõsteid kogu raamatukogust, loo PNG/SVG-kaarte ja hüppa ühe puudutusega lehele tagasi.</figcaption>
</figure>

---

<a id="sec-formats"></a>
## 6. Toetatud vormingud (20+ raamatu-, koomiksi- ja dokumenditüüpi)

<details>
<summary><strong>Ava täielik vormingute ühilduvustabel</strong></summary>

| Vorming | Lugemine ja nimetamine | Siltide ja kaane muutmine | Sisseehitatud lugeja |
| --- | :---: | :---: | :---: |
| `EPUB 2 / 3, KEPUB` | Jah | Jah | Jah |
| `FB2, FB2.ZIP, FB3` | Jah | Jah | Jah |
| `MOBI, AZW, AZW3, AZW8 / KFX (unencrypted)` | Jah | Jah | Jah |
| `PDF` | Jah | Jah | Jah |
| `DjVu` | Jah | Ainult lugemine | Jah |
| `CBZ (ComicInfo.xml)` | Jah | Jah | Jah |
| `CBR (official UnRAR), CB7, CBT, CBA` | Jah | Ainult lugemine | Jah |
| `Markdown (.md, YAML Frontmatter)` | Jah | Jah | Jah |
| `TXT, RTF, HTML, DOC, DOCX, ODT` | Jah | Ainult lugemine | Jah |
| `ZIP archives (*.zip)` | Jah | Jah | Jah |

</details>

---

<a id="sec-pricing"></a>
## 7. Läbipaistev litsents (Reklaamivaba)

- Tasuta allalaadimine ja tutvumine: Sirvi kaustu, vaata kaasi ja metaandmeid, testi ümbernimetamise eelvaadet ja ava raamatuid välistes lugejates tasuta.
- Ava piiramatu ligipääs Google Play Billing kaudu:
- — Paindlik tellimus (kuine või aastane, 3-päevase tasuta prooviperioodiga — tühista igal ajal), VÕI
- — Ühekordne eluaegne litsents (Lifetime) ilma korduvate tasudeta.

### BooKomX v1.0.0

- Mitmepaaniline haldur (2–5 paneeli, vahelehed/jaotus, Failid/Loend/Eelvaade) + nutikas kleepimine.
- Kompaktne riba, lugeja, sõnastikud, E-Ink, metaandmete/kaante stuudio ja kohalik OCR.
- Koomiksid ja manga (CBZ, CBR/UnRAR, CB7, CBT, CBA): ComicInfo.xml kirjutamine, Manga RTL ja Webtoon.
- SHA-256 duplikaadid, .BooKomXTrash ja 40 keelt (RTL).
- Iidne rull (6 stiili), esiletõstude otsing, #sildid, PNG/SVG Tsitaadikaardid ja Kataloogi Tsitaadid.

---

<a id="sec-roadmap"></a>
## 8. Arendusplaan (Roadmap)

BooKomX areneb pikaajalise iseseisva võrguühenduseta raamatukoguplatvormina:

- Knowledge Engine’i laiendamine: põhjalikumad graafifiltrid, ajajooned ja eksport.
- Rohkem tüpograafiastiile, Pärgamendirulli stiile ja Art Core 3D-initsiaale.
- OPDS-kataloogide, võrgukaustade ja varunduse täiustamine.
- Samm-sammulised videojuhendid YouTube’is (pärast Google Play avaldamist).
- Pidev vorminguparserite ja 40 keele tõlgete täiustamine.

---

<a id="sec-companion"></a>
## 9. Kerge kaasrakendus: AeBRen (Tasuta)

Kui vajad vaid kerget tasuta tööriista kiireks failide hulgimbernimetamiseks, kasuta kaasrakendust **AeBRen** (`com.aebren.app`). AeBReni mallid kanduvad BooKomX-i ühe puudutusega.

> **AeBRen (`com.aebren.app`, v1.0.3):** #Gr3y’s Advanced eBook ReNamer (AeBRen) on kerge võrguühenduseta failihaldur ja hulgiümbernimetaja e-raamatutele. See loeb raamatute sisemisi metaandmeid ja loob puhtad failinimed tingimuslike if()-valemitega.

<details>
<summary><strong>Võrdle BooKomX (Lipulaev) vs AeBRen (Tasuta kaasrakendus)</strong></summary>

| Funktsioon | BooKomX (Lipulaev) | AeBRen (Tasuta kaasrakendus) |
| --- | --- | --- |
| **Reklaamid** | Reklaamivaba (3-päevane proov või ühekordne eluaegne litsents) | Tasuta tagasihoidlike AdMob-reklaamidega |
| **Failihaldur** | 2–5 paneeli, Drag & Drop, kohalik prügikast | Ühe paneeliga võrguühenduseta haldur |
| **Hulgimbernimetamine** | Kõik sildid, RegEx-töökoda, kohandatud kaustapuud | 6 põhisilti, if()-valemid, autorikaustad |
| **Metaandmed, kaaned ja OCR** | Muutmine otse failis, kaanestuudio, võrguühenduseta OCR | Ainult lugemine + käsitsi nimetamine |
| **Kataloog ja Teadmusgraaf** | Teosed/Väljaanded/Isikud/Kohad/Ajajoon/Graaf + Tsitaadid | Ei sisaldu |
| **Sisseehitatud lugeja** | EPUB/FB2/PDF/DjVu/Koomiksid/Manga, Pärgament, TTS, StarDict | Avab raamatud välistes lugejates |

</details>

---

<a id="sec-privacy"></a>
## 10. Privaatsus, turvalisus ja DRM-poliitika

- 100% kohalik. Töötab ainult DRM-vabade failidega ega eemalda kunagi DRM-kaitset.

📄 [Loe täielikku Privaatsuspoliitikat ja Kasutustingimusi (EULA)](./TERMS_AND_PRIVACY.md)

---

<a id="sec-faq"></a>
## 11. Korduma kippuvad küsimused (KKK) ja tugi

<details open>
<summary><strong>Ava KKK vastused</strong></summary>

**Kas BooKomX vajab internetti või kontot?**  
Ei. Kõik failitoimingud, ümbernimetamine, metaandmed, OCR, kataloog, Graaf ja lugemine töötavad 100% lokaalselt Androidis.

**Kas BooKomX eemaldab DRM-kaitse?**  
Mitte kunagi. DRM-kaitsega failid jäetakse turvaliselt vahele.

**Kas BooKomX sobib E-Ink-lugeritele ja tahvlitele?**  
Jah. Sisaldab suure kontrastsusega animatsioonideta E-Ink-teemasid ja 2–5 paneeliga tahvlivaadet.

**Kas saan mallid AeBRenist BooKomX-i tuua?**  
Jah. BooKomX impordib sinu salvestatud AeBReni mallid lokaalselt ühe puudutusega.

**Kuhu teatada veast või tõlkeparandusest?**  
Kirjuta otse arendajale aadressil gr8gr3y@gmail.com.

</details>

**Tugi ja tagasiside:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

---

*Tõlkemärkus: vabandame võimalike ebatäpsuste pärast — eestikeelne lokaliseerimine on loodud masintõlkega (ametlikud lokaliseerimised on ukraina, vene, USA inglise ja India inglise keel).*
