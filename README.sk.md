<!-- BOOKOMX_LANG_BAR_START -->
<p align="center"><a href="./README.md">English</a> &middot; <a href="./README.uk.md">Українська</a> &middot; <a href="./README.ru.md">Русский</a> &middot; <a href="./README.de.md">Deutsch</a> &middot; <a href="./README.es.md">Español</a> &middot; <a href="./README.fr.md">Français</a> &middot; <a href="./README.pt.md">Português</a> &middot; <a href="./README.it.md">Italiano</a> &middot; <a href="./README.pl.md">Polski</a> &middot; <a href="./README.ja.md">日本語</a> &middot; <a href="./README.zh-Hans.md">简体中文</a> &middot; <a href="./README.ko.md">한국어</a> &middot; <a href="./README.ar.md">العربية</a> &middot; <a href="./README.he.md">עברית</a> &middot; <a href="./LANGUAGES.md">🌐 Všetkých 40 jazykov</a></p>
<!-- BOOKOMX_LANG_BAR_END -->

<div align="center">

# #Gr3y's BooKomX — Book Kommander eXtended

**Kompletný offline ekosystém pre digitálne knižnice na Androide**  
**Viacpanelový správca · Metadáta a OCR · Katalóg a Graf znalostí · Vstavaná čítačka**

*Bez reklám · Bez účtu · 20+ formátov kníh a komiksov · 40 jazykov (vrát. RTL) · E-Ink*

> **Stav vydania:** BooKomX (`com.bookomx.app`, v1.0.0) a ľahký doplnok AeBRen (`com.aebren.app`, v1.0.3) ukončili testovanie a čakajú na potvrdenie publikácie na Google Play.  
> **Podpora a spätná väzba:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

![01. Viacpanelový správca súborov](./assets/screenshots/01-commander-dual-pane.webp)

</div>

---

## Obsah

1. [Čo je BooKomX a kľúčové možnosti](#sec-overview)
2. [Modul 1: Viacpanelový správca súborov a hromadná organizácia](#sec-files)
3. [Modul 2: Katalóg knižnice a Knowledge Engine](#sec-catalog)
4. [Interaktívny Graf znalostí na príklade](#sec-graph)
5. [Modul 3: Vstavaná čítačka, komiksy a Centrum citátov](#sec-reader)
6. [Podporované formáty (20+ typov kníh, komiksov a dokumentov)](#sec-formats)
7. [Transparentné licencovanie (Bez reklám)](#sec-pricing)
8. [Plán rozvoja (Roadmap)](#sec-roadmap)
9. [Ľahký doplnok: AeBRen (Zadarmo)](#sec-companion)
10. [Súkromie, bezpečnosť a politika DRM](#sec-privacy)
11. [Časté otázky (FAQ) a podpora](#sec-faq)

---

<a id="sec-overview"></a>
## 1. Čo je BooKomX a kľúčové možnosti

**Získajte úplnú, 100 % offline kontrolu nad svojou digitálnou knižnicou s #Gr3y’s BooKomX (Book Kommander eXtended) — špecializovaným správcom e-kníh, viacpanelovým commanderom, hromadným premenovávačom a štúdiom metadát pre telefóny, tablety a E-Ink čítačky Android.**

Navrhnutý pre veľké knižnice v internom úložisku, na SD kartách aj USB OTG, BooKomX spravuje formáty e-kníh (FB2, FB3, EPUB 2/3, KEPUB, MOBI, AZW/AZW3, nešifrované AZW8/KFX, Markdown YAML, PDF, DjVu, komiksy a manga (CBZ, CBR cez UnRAR len na čítanie, CB7, CBT, CBA) a *.zip archívy) priamo v zariadení — nula reklám, bez sledovania, bez účtov a bez cloudu.

### SPRÁVA SÚBOROV A VIACPANELOVÝ COMMANDER

- Viacpanelový správca na telefóne: Vyberte si medzi 2–5 posuvnými kartami ALEBO nastaviteľným delením Hore/Dole, so zdieľanou schránkou a chytrým vkladaním do ľubovoľného panelu či Zoznamu.
- Viacpanelový commander (2–5 panelov): Používajte 2–5 nezávislých panelov na tabletoch a telefónoch s presúvaním, posunom o 1 panel a 3 režimami — Súbory, Zoznam a Náhľad (vstavaná čítačka), plus ťahanie, úložiská a obľúbené.
- Kompaktný mobilný panel: Predvolene len ikony (popisy voliteľne), zbaliteľné hľadanie, tipy pri podržaní na každom tlačidle, Konzola akcií na požiadanie a Celá obrazovka.
- Hromadné premenovanie a vzorce if(): Rozšírené tagy ({authors}, {title}, {series}, {series_num}, {year}, {year_origin}, {translators}, {publisher}, {isbn}, {lang}, {genre}, {version}), Regex Workbench, transliterácia a front konfliktov.
- Viacúrovňové triedenie priečinkov: Zoraďujte tisíce kníh priamo na mieste do vnorených priečinkov (napr. /{authors}/{series}/{title} ({year})).
- Priame štúdio metadát a obálok: Upravujte tagy a vkladajte obálky priamo do FB2, FB3, EPUB, KEPUB, MOBI, AZW3, Markdown, PDF a CBZ (ComicInfo.xml).
- Offline OCR a otvorené katalógy: Extrakcia textu, lokálne OCR titulných strán a vyhľadávanie v otvorených katalógoch (SRU / OAI-PMH / Open Library).
- Presné duplicity SHA-256 a lokálny Kôš (.BooKomXTrash): Nájdite 100 % zhodné kópie s ochranou ≥ 1 kópie v skupine; bezpečne mažte do .BooKomXTrash (.nomedia) s obnovou na pôvodnú cestu.
- 6-režimové offline hľadanie (14 polí): Štandardné, Presné, Približné, Podobnosť, Sémantické (40 jazykov) a Hybridné.
- Vstavaná čítačka, motívy, E-Ink a 40 jazykov: Čítajte na celú obrazovku alebo v Náhľade so slovníkmi StarDict/DSL, TTS a komiksy/manga (Manga RTL, Webtoon pás); svetlé, tmavé, Green Metal a E-Ink motívy; 40 jazykov (vrátane RTL) a záloha JSON.
- Starobylý zvitok (6 štýlov) a Báza citátov: 3-vrstvový procedurálny pergamen (vrátane Nočného a E-Ink), hľadanie vo zvýrazneniach, rýchla úprava, #tagy, Karty citátov PNG/SVG a sekcia „Záložky a citáty“ v Katalógu so skokom do knihy.

S BooKomX si nemusíte vyberať medzi spoľahlivým správcom súborov, detailným katalógom a pohodlnou čítačkou. Každý modul sa otvára samostatne, pamätá si vaše miesto a funguje úplne offline.

### Prepínajte moduly alebo otvorte konkrétnu knihu

Horná lišta prepína medzi Súbormi, Katalógom a Čítačkou bez straty priečinka alebo strany. Kontextové akcie („Čítať“, „Otvoriť v Katalógu“) odovzdajú presne vybrané vydanie.

**Ako na to:**
1. Klepnite na hornú lištu modulov pre rýchly prechod.
2. Kontextovým tlačidlom pri knihe ju ihneď otvoríte v Čítačke alebo Katalógu.

### Prispôsobte lišty, témy a režim E-Ink

Menej používané nástroje presuňte do ponuky (⋮) alebo ich skryte. Dvanásť tém vrátane Green Metal a E-Ink zabezpečuje vysoký kontrast bez rušivých animácií.

> 💡 **Tip:** Rozloženie lišt sa ukladá samostatne pre Súbory, Katalóg aj Čítačku.

### Jedna ikona štandardne, voliteľné ikony modulov

Po inštalácii vidíte len jednu ikonu BooKomX. Dlhým podržaním otvoríte skratky Čítačky a Katalógu, alebo si samostatné ikony zapnete v Nastaveniach → Téma.

### 20+ formátov, offline súkromie, spoločník AeBRen a podpora

BooKomX funguje 100 % offline bez reklám, registrácie a sledovania pre 20+ formátov kníh a komiksov a rešpektuje DRM. Na ľahké premenovanie slúži bezplatný spoločník AeBRen.

**Ako na to:**
1. Pracujte offline s EPUB, KEPUB, FB2/FB2.ZIP, FB3, MOBI, AZW/AZW3, KFX/AZW8, PDF, DjVu, CBZ/CBR/CB7/CBT/CBA, DOC/DOCX/ODT/RTF, HTML/MHTML, MD a TXT.
2. Prenášajte šablóny, RegEx aj nastavenia cez JSON zálohu.
3. Podpora e-mailom: gr8gr3y@gmail.com.

> 💡 **Tip:** Všetky súbory, katalóg, poznámky a OCR ostávajú výlučne vo vašom zariadení.

---

<a id="sec-files"></a>
## 2. Modul 1: Viacpanelový správca súborov a hromadná organizácia

Usporiadajte priečinky, SD karty a archívy vo viacerých paneloch. BooKomX vždy ukáže náhľad zmien skôr, než premenuje jediný súbor.

### Inteligentné šablóny a triedenie priečinkov

Premeňte chaotické názvy na prehľadnú knižnicu podľa metadát v knihách vrátane podmienok if(), aby samostatné romány nevytvárali prázdne priečinky sérií.

> **Príklad:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")  →  Shelley M./Frankenstein [1818].epub

### Viac panelov a Zoznam dávkového spracovania

Otvorte 2–5 nezávislých panelov a zbierajte knihy z rôznych priečinkov do spoločného Zoznamu bez kopírovania súborov.

> 💡 **Tip:** Odstránenie zo Zoznamu zmaže iba odkaz — súbor na disku zostane nedotknutý.

### Presné duplikáty SHA-256 a Kôš

Nájdite bajtovo zhodné kópie bez obáv zo zmazania iného prekladu a nadbytočné súbory bezpečne presuňte do Koša.

### Editor metadát, obálok, offline OCR a sidecar súbory

Upravujte autorov, série, žánre a obálky v EPUB, FB2, MOBI, AZW3, KFX a PDF. Pri skenoch využite offline OCR na titulnej strane.

### Vizuálny tvorca šablón zo štítkov a extrakcia bibliografie

Skladajte vzorce presúvaním farebných štítkov (14 značiek vrátane {translators}, {editors}, {year_origin}, {version}, / a if()) s Späť/Znovu, limitom 240 bajtov UTF-8 a prepisom, alebo načítajte údaje z titulných strán.

**Ako na to:**
1. Otvorte Tvorcu šablón, poskladajte štítky a skontrolujte živý náhľad.
2. Vo vlastnostiach knihy otvorte extrakciu bibliografie zo súboru pre PDF, DjVu, EPUB, FB2, MOBI, AZW3, KFX či MD.
3. Označte text alebo sken pre offline OCR, overte v Open Library / Crossref / Wikidata a ťuknite na „Uložiť a premenovať“.

> **Príklad:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")

> 💡 **Tip:** Značky šablón sú rovnaké vo všetkých 40 jazykoch rozhrania.

### Dielňa RegEx (Regulárne výrazy)

Vyčistite prípony webov, zdvojené medzery a veľkosť písmen v stovkách súborov: 4 rozsahy, 14 knižných predvolieb, Unicode (/u), písma sveta a modifikátory (\U, \L, \T, \A...\E).

**Ako na to:**
1. Otvorte Nastavenia → Dielňa RegEx a vyberte rozsah.
2. Zvoľte jednu zo 14 predvolieb alebo vytvorte vlastné pravidlo.
3. Otestujte výsledok naživo v náhľade Pred → Po.

> **Príklad:** Vzor: \s*\[(?:sample|raw)\]  →  odstránené pred šablónou

> 💡 **Tip:** Rozsah „Polia metadát“ vyčistí text ešte pred podmienkami if().

### Offline hľadanie v 14 poliach (6 režimov + NLU) a Úložiská

Hľadajte 100 % offline v 14 poliach v 6 režimoch (Štandardný, Presný, Približný, Sémantický BM25, Podobnosť, Hybridný) s NLU filtrami a obrazovkou „Úložiská“.

**Ako na to:**
1. Otvorte Rozšírené hľadanie, zvoľte režim a polia a skontrolujte % zhody.
2. Používajte filtre v dotaze: vylúčenia (-upír), jazyk (lang:sk), roky (1980-1995, >2015).
3. V koreni ťuknite na Hore pre prehľad internej pamäte, SD kariet a USB OTG.

> **Príklad:** sci-fi -upír 1980-1995 lang:sk  →  offline výsledky podľa relevancie

> 💡 **Tip:** Približný režim odpúšťa preklepy a Sémantický nájde príbuzné žánre bez siete.

### Komiksy a Manga (CBZ, CBR, CB7, CBT, CBA)

Usporiadajte a hromadne premenúvajte komiksy a mangu spolu s knihami v AeBRen aj BooKomX. Metadáta sa čítajú z ComicInfo.xml, MetronInfo.xml a komentárov ComicBookInfo.

**Ako na to:**
1. Pridajte súbory CBZ, CBR (RAR4 a RAR5 cez UnRAR len na čítanie), CB7 (7-Zip), CBT / CBT.GZ (TAR) alebo CBA.
2. Skontrolujte Sériu, Číslo, Názov, Autora/Kresliara, Vydavateľa, Rok a Obálku (FrontCover).
3. V BooKomX uložíte ComicInfo.xml priamo do .CBZ bez rekompresie obrázkov; CBR, CB7, CBT a CBA sú len na čítanie.

> **Príklad:** {series}/{series} #{series_num} — {title} ({year}).{ext} → „Sandman/Sandman #01 — Sleep of the Just (1989).cbz“

> 💡 **Tip:** Pre úpravu tagov používajte .CBZ. Staršie archívy .CBA (ACE) sú rozpoznané na premenovanie; na čítanie ich prebaľte do .CBZ.

### Katalógy OPDS 1.2/2.0, sieťové úložiská a vyhľadávanie v nastaveniach (40 jazykov)

Prehliadajte OPDS katalógy, WebDAV/Calibre/LAN a priame URL priamo v Commanderi alebo hube čítačky a nájdite akékoľvek nastavenie okamžite.

**Ako na to:**
1. Otvorte panel OPDS / Sieť alebo Hub → OPDS a zdroje a pridajte OPDS 1.2/2.0, WebDAV alebo URL.
2. Ťuknite na Kopírovať (alebo Schránka → lokálny priečinok → Vložiť), vyberte formáty a podpriečinky Autor/Séria.
3. V Nastaveniach zadajte kľúčové slovo (napr. „okraje“, „E-Ink“, „OPDS“) a preskočte na zvýraznenú voľbu.

> **Príklad:** Vyberte 5 kníh v OPDS, zvoľte EPUB + FB2 a vytvorte automaticky priečinky Autor/Séria.

> 💡 **Tip:** OPDS panely sú bezpečne len na čítanie; skopírované knihy sa ihneď zaradia do lokálneho katalógu.

<details>
<summary><strong>Otvoriť príklad podmienkového vzorca if()</strong></summary>

Podmienkové bloky `if()` automaticky skryjú prázdne oddeľovače, ak kniha nepatrí do série:

```text
{authors} / if({series}, "{series} / {series_num} - ", "") + {title} ({year})
```

| Pôvodný názov | Výsledok |
| --- | --- |
| `download_book_0491_final.fb2.zip` | `Frank Herbert/Dune/01 - Dune (1965).fb2.zip` |
| `standalone_novel_scan_2021.epub` | `Andy Weir/Project Hail Mary (2021).epub` |
| `78231_asimov_foundation2.pdf` | `Isaac Asimov/Foundation/02 - Foundation and Empire (1952).pdf` |

</details>

<figure>
  <img src="./assets/screenshots/02-template-builder.webp" alt="02. Vizuálny tvorca vzorcov if()" />
  <figcaption><strong>02. Vizuálny tvorca vzorcov if()</strong> — Vytvárajte šikovné šablóny názvov a priečinkov so živým náhľadom bez nadbytočných znakov.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/03-metadata-and-biblio.webp" alt="03. Štúdio metadát a offline OCR" />
  <figcaption><strong>03. Štúdio metadát a offline OCR</strong> — Upravujte tagy a obálky priamo v súbore, hľadajte bibliografiu alebo použite offline OCR.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/04-batch-preview.webp" alt="04. Náhľad Pred / Po a front konfliktov" />
  <figcaption><strong>04. Náhľad Pred / Po a front konfliktov</strong> — Skontrolujte každý nový názov a cestu pred spustením — bez rizika prepísania.</figcaption>
</figure>

---

<a id="sec-catalog"></a>
## 3. Modul 2: Katalóg knižnice a Knowledge Engine

Priečinok uloží knihu len na jedno miesto. Katalóg BooKomX oddeľuje literárne Dielo od jeho prekladov, vydaní a konkrétnych výtlačkov — papierových aj digitálnych.

### Diela, preklady, vydania a tlačené knihy

Uchovávajte originál, preklady, e-knihy aj papierové knihy z poličky pod jednou kartou Diela.

### Jedna osoba, viac mien, jazykov a rolí

Zapisujte pseudonymy a cudzojazyčné podoby mena na jednu kartu Osoby a rozlišujte roly Autor, Prekladateľ, Ilustrátor a Editor.

> **Príklad:** Mary Shelley · Mary Wollstonecraft Godwin · Мэри Шелли → jedna jednotná karta.

### Typované vzťahy, Graf, Časová os a Geografia

Zaznamenávajte rodinné putá, literárne kruhy a vplyvy a skúmajte ich v interaktívnom Grafe, na Časovej osi aj v Geografii.

### Inteligentné kolekcie, sémantické poznámky a Doktor knižnice

Ukladajte dynamické filtre, sledujte spätné odkazy (Backlinks) a nechajte Doktora knižnice bezpečne kontrolovať prípadné duplicity.

### Sekcia „Záložky a citáty“ v katalógu, všetky vydania a ostré obálky

Všetky záložky a citáty z celej knižnice nájdete na 4. karte „Citáty“ čítačky a v sekcii „Záložky a citáty“ Katalógu. Katalóg zobrazuje všetky vydania a zabraňuje rozmazaniu malých obálok.

**Ako na to:**
1. Otvorte Katalóg → Záložky a citáty pre vyhľadávanie podľa slova, farby alebo #tagov.
2. Prepínajte zobrazenie Prúd / Podľa kníh a exportujte do Markdown, HTML, TXT alebo JSON.
3. Ťuknite na „Otvoriť v knihe“ pre okamžitý prechod na presné miesto.

<figure>
  <img src="./assets/screenshots/05-catalog-shelf.webp" alt="05. Katalóg knižnice a šikovné police" />
  <figcaption><strong>05. Katalóg knižnice a šikovné police</strong> — Zjednoťte e-knihy, komiksy, preklady, vydania a papierové knihy v jednom katalógu.</figcaption>
</figure>

---

<a id="sec-graph"></a>
## 4. Interaktívny Graf znalostí na príklade

### Kruh z Vily Diodati a most k science fiction (1792–1912 · Ženeva · Londýn · Paríž · Baltimore)

V búrlivom júni 1816 — „Roku bez leta“ — sa vo Vile Diodati pri Ženevskom jazere stretli mladí priatelia a stavili sa, že napíšu strašidelné príbehy. Za jeden týždeň vznikol Frankenstein aj Upír a zrodila sa sieť rodinných vzťahov, prekladov a vplyvov až po Draculu, Charlesa Baudelaira a Julesa Verna.

**Interaktívny graf literárnych väzieb** — Klepnite na spisovateľa a zobrazte jeho väzby, kľúčové dielo, miesto a rolu v BooKomX.

```mermaid
graph LR
  godwin["W. Godwin a M. Wollstonecraft (1756–1836)"]
  mary["Mary Shelley (1797–1851)"]
  percy["Percy B. Shelley (1792–1822)"]
  byron["Lord Byron (1788–1824)"]
  polidori["John Polidori (1795–1821)"]
  stoker["Bram Stoker (1847–1912)"]
  poe["Edgar Allan Poe (1809–1849)"]
  baudelaire["Ch. Baudelaire (1821–1867)"]
  verne["Jules Verne (1828–1905)"]
  godwin ---|"Rodičia"| mary
  mary ---|"Manžel a editor"| percy
  byron -->|"Vila Diodati, 1816"| mary
  byron -->|"Vila Diodati, 1816"| percy
  byron -->|"Lekár a inšpirácia"| polidori
  polidori -.->|"Predchodca Draculu"| stoker
  mary -.->|"Línia science fiction"| verne
  poe -->|"Preložil do francúzštiny"| baudelaire
  poe -.->|"Inšpiroval pokračovanie"| verne
```

| # | Priame väzby | Kľúčové dielo | Miesto |
| --- | --- | --- | --- |
| 1 | **William Godwin a Mary Wollstonecraft** (1756–1836) — Filozofi · Rodičia | Obhajoba práv žien (1792) | Londýn |
| 2 | **Mary Wollstonecraft Shelley** (1797–1851) — Spisovateľka · Priekopníčka sci-fi | Frankenstein (1818) | Ženeva (Vila Diodati) · Londýn |
| 3 | **Percy Bysshe Shelley** (1792–1822) — Básnik · Manžel · Editor | Odpútaný Prometeus (1820) | Ženeva · Taliansko |
| 4 | **George Gordon, Lord Byron** (1788–1824) — Básnik · Hostiteľ Vily Diodati | Putovanie Childe Harolda (1812–1818) | Ženeva · Benátky · Messolonghi |
| 5 | **John William Polidori** (1795–1821) — Lekár · Spisovateľ | Upír (1819) | Ženeva · Londýn |
| 6 | **Abraham „Bram“ Stoker** (1847–1912) — Spisovateľ | Dracula (1897) | Dublin · Londýn |
| 7 | **Edgar Allan Poe** (1809–1849) — Spisovateľ · Básnik · Kritik | Groteskné a arabeskné poviedky (1840) | Baltimore · New York |
| 8 | **Charles Baudelaire** (1821–1867) — Básnik · Prekladateľ Poea | Kvety zla (1857) · Histoires extraordinaires (prekl., 1856) | Paríž |
| 9 | **Jules Gabriel Verne** (1828–1905) — Spisovateľ · Otec dobrodružnej sci-fi | Dvadsaťtisíc míľ pod morom (1870) | Nantes · Paríž · Amiens |

### Ako celá táto polička funguje v BooKomX v 4 krokoch

### 1. Upracte stiahnuté klasiky v Správcovi súborov

Pridajte súbory EPUB, FB2 a PDF do Zoznamu dávkového spracovania, odstráňte duplikáty SHA-256 a premenujte ich jednou šablónou.

> **Príklad:** pg84-images.epub  →  Shelley M. - Frankenstein [1818].epub

### 2. Zoskupte vydania a prepojte autorov v Katalógu

Spojte anglický originál Poea s Baudelairovým prekladom pod jedno Dielo, pridajte tlačeného Draculu a zadajte vzťahy z grafu.

### 3. Čítajte, citujte a prepájajte zmienky v Čítačke

Otvorte Frankensteina v téme Sépia alebo E-Ink, zvýraznite zmienku o Vile Diodati a Byronovi a pripojte ju k Byronovej karte.

### 4. Objavujte súvislosti aj po mesiacoch

Pri čítaní Verna či Draculu otvorte Graf alebo Spätné odkazy pri Mary Shelley — citáty, preklady aj rok 1816 sú pripravené offline.

<figure>
  <img src="./assets/screenshots/06-knowledge-graph.webp" alt="06. Interaktívny Graf znalostí" />
  <figcaption><strong>06. Interaktívny Graf znalostí</strong> — Preskúmajte vizuálne vzťahy medzi autormi, dielami, prekladateľmi, miestami a obdobiami.</figcaption>
</figure>

---

<a id="sec-reader"></a>
## 5. Modul 3: Vstavaná čítačka, komiksy a Centrum citátov

Čítajte EPUB, FB2/FB3, MOBI, AZW3, KFX, PDF, DjVu, DOCX, ODT, RTF, Markdown, TXT, HTML aj CBZ na jednom mieste. Záložky a citáty držia svoje miesto aj pri zmene písma.

### Typografia, 12 tém a dotykové zóny 3×3

Prispôsobte písmo, riadkovanie, okraje, delenie slov a orezanie okrajov PDF/DjVu. Nastavte zóny 3×3 a tlačidlá hlasitosti.

> 💡 **Tip:** Téma čítačky je nezávislá od hlavnej aplikácie a prispôsobenie tlačidiel preberá paletu aktívnej strany.

### Vrstvy poznámok a hotové citácie

Rozdeľte poznámky do vrstiev a exportujte citácie v APA, MLA, Chicago, Markdown, BibTeX alebo RIS.

### Offline slovníky (StarDict/DSL), preklad a hlasové čítanie TTS

Vyhľadávajte slová v lokálnych slovníkoch StarDict a ABBYY DSL bez internetu a počúvajte knihy cez TTS so zvýrazňovaním viet a časovačom.

### Priamy most do Katalógu a Grafu znalostí

Označte meno autora alebo mesto počas čítania a cez „Entita / Znalosti“ otvorte kartu alebo pripnite sémantickú poznámku bez úpravy súboru knihy.

### Čítanie komiksov, Mangy RTL a Webtoonov

Otvárajte CBZ, CBR (oficiálny UnRAR len na čítanie), CB7 a CBT/CBT.GZ v čítačke BooKomX s plynulým zoomom, kapitolami a režimami Manga RTL a Pás Webtoon.

**Ako na to:**
1. Pri <Manga>YesAndRightToLeft</Manga> v ComicInfo.xml sa smer sprava doľava aktivuje automaticky.
2. V nastaveniach prepínajte Strany ↔ Pás Webtoon alebo vyberte Auto / LTR / Manga RTL.
3. Zapnite dvojstranu s voľbou „Obálka samostatne“ pre správne zarovnanie dvojstrán.

> 💡 **Tip:** Rozbaľovanie CBR využíva oficiálnu knižnicu RARLAB UnRAR len na čítanie (Nastavenia → Open-source licencie).

### Téma „Starobylý zvitok“ a bezpečné gesto Späť

Premeňte čítačku na procedurálny pergamenový zvitok s 3 vrstvami a 6 podtémami: Klasický pergamen, Stredoveký rukopis, Stará mapa, Nočný pergamen, Iluminované zlato a E-Ink zvitok.

**Ako na to:**
1. Otvorte Nastavenia čítačky → Téma a ťuknite na „Starobylý zvitok“ pre výber zo 6 podtém.
2. Prepínajte medzi denným, nočným pergamenom a režimom E-Ink.
3. Keď sú otvorené nastavenia alebo panely, tlačidlo či gesto Späť najskôr zatvorí panel bez odchodu z knihy.

### Hľadanie vo zvýrazneniach, významové farby, #tagy a Karty citátov

Prepínajte hľadanie medzi „Celý text“ a „Zvýraznenia“, ťuknite na zvýraznený text pre rýchlu úpravu priamo na strane, používajte #tagy a 5 farieb a exportujte Karty citátov (PNG/SVG).

**Ako na to:**
1. Zvýraznite úryvok jednou z 5 významových farieb a pridajte #tagy do poznámky.
2. Ťuknutím na zvýraznenie zmeníte farbu, poznámku, vytvoríte Kartu citátu alebo ho zmažete.
3. V hľadaní prepnite na „Zvýraznenia“ alebo vytvorte Kartu citátu v PNG/SVG.

### Okamžité streamovanie a adaptívne odstránenie pozadia (PDF, DjVu a komiksy)

Otvárajte veľké súbory PDF, DjVu, CBZ, CBT a CB7 v milisekundách cez O(1) streamovanie na canvas a čistite zažltnuté skeny hybridným enginom GPU/Worker.

**Ako na to:**
1. Otvorte ľubovoľný PDF, DjVu alebo komiks — strany sa načítavajú na požiadanie bez preplnenia RAM.
2. Použite predvoľby mierky (Šírka, Výška, Strana, 100 %).
3. V Odstránení pozadia zvoľte Vypnuté, Jemné alebo Silné, upravte prah a režim (Auto, Rýchly GPU, Presný).
4. V tmavých motívoch sa pozadie papiera zlúči s motívom a tmavý text sa automaticky invertuje.

> **Príklad:** 180 MB sken učebnice DjVu otvorí 1. stranu okamžite; Jemné + Auto (GPU) odstráni sivý šum v Sépia aj Tmavom režime.

> 💡 **Tip:** Na starších E-Ink zariadeniach je filter automaticky vypnutý pre ostrý kontrast a rýchle otáčanie.

### Štúdio dizajnu a iniciál, Art Core 7.0 a natívny .DOC

Tvorte 3D iniciály a rámy strán s Rust/WASM Art Core 7.0, inštalujte lokalizované abecedy, nastavte jednotné percentuálne okraje a čítajte .doc / .doc.zip offline.

**Ako na to:**
1. Otvorte Štúdio dizajnu a GlyphArt v nastaveniach čítačky pre 3D ovinutie, drahokamy a 10 rolí dekoru.
2. Vyberte Klasický SVG, 3D PBR alebo Sezónny (10 motívov) a zdieľajte štýly tokenmi BKA1/BKT1.
3. Importujte balíky .alphabet.bookomx.zip v správcovi abecied.
4. Nastavte jednotné percentuálne okraje (0–25 %) pre EPUB, FB2, DOC, PDF, DjVu aj Pergamen.

> **Príklad:** Zapnite Gotiku + Sneh 40 % v Art Core 7.0, skopírujte token BKA1 a preneste štýl na iný tablet.

> 💡 **Tip:** Staršie súbory Word .doc a .doc.zip sa otvárajú plne offline vstavaným OLE2 parserom.

<figure>
  <img src="./assets/screenshots/07-reader-main.webp" alt="07. Vstavaná čítačka a Staroveký zvitok" />
  <figcaption><strong>07. Vstavaná čítačka a Staroveký zvitok</strong> — Čítajte EPUB, FB2, PDF, DjVu, komiksy a mangu s 12 motívmi (vrát. Zvitku a E-Ink), slovníkmi a TTS.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/08-reader-quotes-hub.webp" alt="08. Záložky, #tagy a Karty citátov" />
  <figcaption><strong>08. Záložky, #tagy a Karty citátov</strong> — Hľadajte zvýraznenia v celej knižnici, tvorte PNG/SVG karty a vracajte sa na stránku jedným ťuknutím.</figcaption>
</figure>

---

<a id="sec-formats"></a>
## 6. Podporované formáty (20+ typov kníh, komiksov a dokumentov)

<details>
<summary><strong>Otvoriť úplnú tabuľku kompatibility formátov</strong></summary>

| Formát | Čítanie a premenovanie | Úprava tagov a obálky | Vstavaná čítačka |
| --- | :---: | :---: | :---: |
| `EPUB 2 / 3, KEPUB` | Áno | Áno | Áno |
| `FB2, FB2.ZIP, FB3` | Áno | Áno | Áno |
| `MOBI, AZW, AZW3, AZW8 / KFX (unencrypted)` | Áno | Áno | Áno |
| `PDF` | Áno | Áno | Áno |
| `DjVu` | Áno | Len na čítanie | Áno |
| `CBZ (ComicInfo.xml)` | Áno | Áno | Áno |
| `CBR (official UnRAR), CB7, CBT, CBA` | Áno | Len na čítanie | Áno |
| `Markdown (.md, YAML Frontmatter)` | Áno | Áno | Áno |
| `TXT, RTF, HTML, DOC, DOCX, ODT` | Áno | Len na čítanie | Áno |
| `ZIP archives (*.zip)` | Áno | Áno | Áno |

</details>

---

<a id="sec-pricing"></a>
## 7. Transparentné licencovanie (Bez reklám)

- Zadarmo na stiahnutie a vyskúšanie: Prehliadajte priečinky, obálky a metadáta, testujte náhľad premenovania a otvárajte knihy v externých čítačkách zadarmo.
- Odomknite plný neobmedzený prístup cez Google Play Billing:
- — Flexibilné predplatné (mesačné alebo ročné s 3-dňovým bezplatným skúšobným obdobím — zrušiteľné kedykoľvek), ALEBO
- — Jednorazová doživotná licencia (Lifetime) bez opakovaných platieb.

### BooKomX v1.0.0

- Viacpanelový správca (2–5 panelov, karty/delenie, Súbory/Zoznam/Náhľad) + chytré vkladanie.
- Kompaktný panel, čítačka, slovníky, E-Ink, priama úprava metadát/obálok a offline OCR.
- Komiksy a manga (CBZ, CBR/UnRAR, CB7, CBT, CBA): zápis ComicInfo.xml, Manga RTL a Webtoon.
- Duplicity SHA-256, .BooKomXTrash a 40 jazykov (RTL).
- Starobylý zvitok (6 štýlov), hľadanie zvýraznení, #tagy, Karty citátov PNG/SVG a Katalóg citátov.

---

<a id="sec-roadmap"></a>
## 8. Plán rozvoja (Roadmap)

BooKomX sa dlhodobo rozvíja ako nezávislá offline platforma pre osobné knižnice:

- Rozšírenie Knowledge Engine: hlbšie filtre Grafu, časové osi a exporty.
- Ďalšie typografické štýly, Staroveký zvitok a balíčky 3D iniciál Art Core.
- Rozvoj OPDS katalógov, sieťových priečinkov a zálohovania.
- Videonávody krok za krokom na YouTube (po publikácii na Google Play).
- Priebežné zlepšovanie parserov formátov a prekladov v 40 jazykoch.

---

<a id="sec-companion"></a>
## 9. Ľahký doplnok: AeBRen (Zadarmo)

Ak potrebujete len rýchly bezplatný nástroj na hromadné premenovanie, použite aplikáciu **AeBRen** (`com.aebren.app`). Vlastné šablóny z AeBRen prenesiete do BooKomX jedným ťuknutím.

> **AeBRen (`com.aebren.app`, v1.0.3):** #Gr3y’s Advanced eBook ReNamer (AeBRen) je ľahký offline správca súborov a hromadný premenovávač e-kníh. Číta vnútorné metadáta kníh a tvorí čisté názvy pomocou podmienených vzorcov if().

<details>
<summary><strong>Porovnať BooKomX (Vlajková loď) vs AeBRen (Zadarmo)</strong></summary>

| Funkcia | BooKomX (Vlajková loď) | AeBRen (Doplnok zadarmo) |
| --- | --- | --- |
| **Reklamy** | Bez reklám (3-dňová skúšobná verzia alebo jednorazová licencia) | Zadarmo s nenápadnými reklamami AdMob |
| **Správca súborov** | Viacpanelový (2–5 panelov), Drag & Drop, lokálny Kôš | Jednopanelový offline správca |
| **Hromadné premenovanie** | Všetky tagy, dielňa RegEx, vlastné stromy priečinkov | 6 základných tagov, vzorce if(), priečinky autorov |
| **Metadáta, obálky a OCR** | Priama úprava v súbore, štúdio obálok, offline OCR | Len čítanie + ručné premenovanie súboru |
| **Katalóg a Graf znalostí** | Diela/Vydania/Osoby/Miesta/Časová os/Graf + Citáty | Neobsahuje |
| **Vstavaná čítačka** | EPUB/FB2/PDF/DjVu/Komiksy/Manga, Zvitok, TTS, StarDict | Otvára knihy v externých čítačkách |

</details>

---

<a id="sec-privacy"></a>
## 10. Súkromie, bezpečnosť a politika DRM

- 100 % lokálne. Pracuje výhradne so súbormi bez DRM a nikdy neobchádza DRM ochranu.

📄 [Prečítať úplné Zásady súkromia a Podmienky (EULA)](./TERMS_AND_PRIVACY.md)

---

<a id="sec-faq"></a>
## 11. Časté otázky (FAQ) a podpora

<details open>
<summary><strong>Rozbaliť odpovede FAQ</strong></summary>

**Potrebuje BooKomX internet alebo účet?**  
Nie. Všetky operácie so súbormi, premenovanie, metadáta, OCR, katalóg, Graf aj čítanie bežia 100 % lokálne v Androide.

**Odstraňuje BooKomX ochranu DRM?**  
Nikdy. Súbory chránené DRM sa bezpečne preskočia.

**Je BooKomX vhodný pre E-Ink čítačky a tablety?**  
Áno. Obsahuje kontrastné E-Ink motívy bez animácií a adaptívne 2–5panelové zobrazenie pre tablety.

**Dajú sa preniesť šablóny z AeBRen do BooKomX?**  
Áno. BooKomX načíta uložené šablóny z AeBRen lokálne jedným ťuknutím.

**Kam nahlásiť chybu alebo opravu prekladu?**  
Napíšte vývojárovi na gr8gr3y@gmail.com.

</details>

**Podpora a spätná väzba:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

---

*Upozornenie k prekladu: ospravedlňujeme sa za prípadné nepresnosti — slovenská lokalizácia bola vytvorená strojovým prekladom (oficiálne lokalizácie sú ukrajinčina, ruština, angličtina US a angličtina India).*
