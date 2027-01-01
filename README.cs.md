<!-- BOOKOMX_LANG_BAR_START -->
<p align="center"><a href="./README.md">English</a> &middot; <a href="./README.uk.md">Українська</a> &middot; <a href="./README.ru.md">Русский</a> &middot; <a href="./README.de.md">Deutsch</a> &middot; <a href="./README.es.md">Español</a> &middot; <a href="./README.fr.md">Français</a> &middot; <a href="./README.pt.md">Português</a> &middot; <a href="./README.it.md">Italiano</a> &middot; <a href="./README.pl.md">Polski</a> &middot; <a href="./README.ja.md">日本語</a> &middot; <a href="./README.zh-Hans.md">简体中文</a> &middot; <a href="./README.ko.md">한국어</a> &middot; <a href="./README.ar.md">العربية</a> &middot; <a href="./README.he.md">עברית</a> &middot; <a href="./LANGUAGES.md">🌐 Všech 40 jazyků</a></p>
<!-- BOOKOMX_LANG_BAR_END -->

<div align="center">

# #Gr3y's BooKomX — Book Kommander eXtended

**Kompletní offline ekosystém pro digitální knihovny na Androidu**  
**Vícepanelový správce · Metadata a OCR · Katalog a Graf znalostí · Vestavěná čtečka**

*Bez reklam · Bez účtu · 20+ formátů knih a komiksů · 40 jazyků (vč. RTL) · E-Ink*

> **Stav vydání:** BooKomX (`com.bookomx.app`, v1.0.0) a lehký doplněk AeBRen (`com.aebren.app`, v1.0.3) dokončily testování a čekají na potvrzení publikace na Google Play.  
> **Podpora a zpětná vazba:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

![01. Vícepanelový správce souborů](./assets/screenshots/01-commander-dual-pane.webp)

</div>

---

## Obsah

1. [Co je BooKomX a hlavní možnosti](#sec-overview)
2. [Modul 1: Vícepanelový správce souborů a hromadná organizace](#sec-files)
3. [Modul 2: Katalog knihovny a Knowledge Engine](#sec-catalog)
4. [Interaktivní Graf znalostí na příkladu](#sec-graph)
5. [Modul 3: Vestavěná čtečka, komiksy a Centrum citátů](#sec-reader)
6. [Podporované formáty (20+ typů knih, komiksů a dokumentů)](#sec-formats)
7. [Transparentní licencování (Bez reklam)](#sec-pricing)
8. [Plán rozvoje (Roadmap)](#sec-roadmap)
9. [Lehký doplněk: AeBRen (Zdarma)](#sec-companion)
10. [Soukromí, bezpečnost a politika DRM](#sec-privacy)
11. [Časté dotazy (FAQ) a podpora](#sec-faq)

---

<a id="sec-overview"></a>
## 1. Co je BooKomX a hlavní možnosti

**Získejte úplnou, 100% offline kontrolu nad svou digitální knihovnou s #Gr3y’s BooKomX (Book Kommander eXtended) — specializovaným správcem e-knih, vícepanelovým commanderem, hromadným přejmenovávačem a studiem metadat pro telefony, tablety a E-Ink čtečky Android.**

Navržen pro velké knihovny v interní paměti, na SD kartách i USB OTG, BooKomX spravuje formáty e-knih (FB2, FB3, EPUB 2/3, KEPUB, MOBI, AZW/AZW3, nešifrované AZW8/KFX, Markdown YAML, PDF, DjVu, komiksy a manga (CBZ, CBR přes UnRAR jen pro čtení, CB7, CBT, CBA) a *.zip archivy) přímo v zařízení — nula reklam, bez sledování, bez účtů a bez cloudu.

### SPRÁVA SOUBORŮ A VÍCEPANELOVÝ COMMANDER

- Vícepanelový správce na telefonu: Volte mezi 2–5 posuvnými kartami NEBO nastavitelným dělením Nahoře/Dole, se sdílenou schránkou a chytrým vkládáním do libovolného panelu či Seznamu.
- 2panelový commander na tabletu a na šířku: Přepínejte každý panel mezi Soubory (dvě složky vedle sebe), Seznamem a Náhledem (vestavěná čtečka s celoobrazovkovým režimem na klepnutí), plus přetahování, úložiště a oblíbené.
- Kompaktní mobilní lišta: Výchozí režim pouze ikon (popisky volitelně), sbalitelné hledání, nápovědy při podržení na každém tlačítku, Konzole akcí na vyžádání a Celá obrazovka.
- Hromadné přejmenování a vzorce if(): Rozšířené tagy ({authors}, {title}, {series}, {series_num}, {year}, {year_origin}, {translators}, {publisher}, {isbn}, {lang}, {genre}, {version}), Regex Workbench, transliterace a fronta konfliktů.
- Víceúrovňové třídění složek: Přeskupujte tisíce knih přímo na místě do vnořených adresářů (např. /{authors}/{series}/{title} ({year})).
- Přímé studio metadat a obálek: Upravujte tagy a vkládejte obálky přímo do FB2, FB3, EPUB, KEPUB, MOBI, AZW3, Markdown, PDF a CBZ (ComicInfo.xml).
- Offline OCR a otevřené katalogy: Extrakce textu, lokální OCR titulních stran a vyhledávání v otevřených katalozích (SRU / OAI-PMH / Open Library).
- Přesné duplicity SHA-256 a lokální Koš (.BooKomXTrash): Najděte 100% shodné kopie s ochranou ≥ 1 kopie ve skupině; bezpečně mažte do .BooKomXTrash (.nomedia) s obnovením na původní cestu.
- 6režimové offline hledání (14 polí): Standardní, Přesné, Přibližné, Podobnost, Sémantické (40 jazyků) a Hybridní.
- Vestavěná čtečka, motivy, E-Ink a 40 jazyků: Čtěte přes celou obrazovku nebo v Náhledu se slovníky StarDict/DSL, TTS a komiksy/manga (Manga RTL, Webtoon pás); světlé, tmavé, Green Metal a E-Ink motivy; 40 jazyků (vč. RTL) a záloha JSON.
- Starobylý svitek (6 stylů) a Znalostní báze citátů: 3vrstvý procedurální pergamen (vč. Nočního a E-Ink), hledání ve zvýrazněních, rychlá úprava, #štítky, Karty citátů PNG/SVG a sekce „Záložky a citáty“ v Katalogu se skokem do knihy.

S BooKomX nemusíte volit mezi spolehlivým správcem souborů, podrobným katalogem a pohodlnou čtečkou. Každý modul se spouští zvlášť, pamatuje si poslední stav a funguje zcela offline.

### Přepínejte moduly nebo otevřete konkrétní knihu

Horní lišta přepíná mezi Soubory, Katalogem a Čtečkou bez ztráty otevřené složky či stránky. Kontextová tlačítka („Číst“, „Otevřít v Katalogu“) předají přesně vybrané vydání.

**Postup:**
1. Klepněte na horní lištu modulů pro okamžitý přechod.
2. Z kontextové akce u knihy ji rovnou otevřete ve Čtečce nebo v Katalogu.
3. Tlačítko Zpět vás vrátí přesně tam, kde jste skončili.

### Upravte lišty, motivy i režim E-Ink

Méně používané ikony přesuňte do menu (⋮) nebo je skryjte. Dvanáct motivů včetně Green Metal a vysoce kontrastních režimů E-Ink šetří oči a vypíná rušivé animace.

> 💡 **Tip:** Rozvržení lišt se ukládá zvlášť pro Soubory, Katalog i Čtečku.

### Jedna hlavní ikona, volitelné ikony modulů

Po instalaci má BooKomX jedinou čistou ikonu. Dlouhým podržením získáte zkratky pro Čtečku a Katalog, případně si v Nastavení → Motiv zapnete samostatné ikony v menu aplikací.

### 20+ formátů, offline soukromí, společník AeBRen a podpora

BooKomX funguje 100% offline bez reklam, registrace a sledování s více než 20 formáty knih a komiksů a respektuje DRM. Pro jednoduché přejmenování je tu lehký společník AeBRen.

**Postup:**
1. Pracujte offline s EPUB, KEPUB, FB2/FB2.ZIP, FB3, MOBI, AZW/AZW3, KFX/AZW8, PDF, DjVu, CBZ/CBR/CB7/CBT/CBA, DOC/DOCX/ODT/RTF, HTML/MHTML, MD a TXT.
2. Zálohujte a přenášejte šablony, RegEx i nastavení pomocí JSON.
3. Podpora e-mailem: gr8gr3y@gmail.com.

> 💡 **Tip:** Všechny soubory, katalog, poznámky i OCR zůstávají čistě ve vašem zařízení.

---

<a id="sec-files"></a>
## 2. Modul 1: Vícepanelový správce souborů a hromadná organizace

Uspořádejte stažené soubory, SD karty a vnořené archivy ve více nezávislých panelech. BooKomX vždy ukáže náhled přejmenování dříve, než se dotkne jediného souboru.

### Chytré šablony a třídění do složek

Proměňte nepřehledné názvy souborů v čistou knihovnu podle metadat uvnitř knih — včetně podmínek if(), aby samostatné tituly nevytvářely prázdné složky sérií.

> **Příklad:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")  →  Shelley M./Frankenstein [1818].epub

### Více panelů a Seznam dávkového zpracování

Otevřete 2–5 panelů vedle sebe a sbírejte knihy z různých složek do Seznamu dávkového zpracování bez kopírování dat.

> 💡 **Tip:** Odebrání položky ze Seznamu smaže jen odkaz — soubor na disku zůstává nedotčený.

### Přesné duplikáty SHA-256 a Koš

Najděte bajtově shodné kopie bez rizika, že omylem smažete jiný překlad či vydání. Přebytečné soubory bezpečně přesuňte do Koše s možností obnovení.

### Editor metadat, obálek, offline OCR a sidecar soubory

Upravujte autory, série, žánry, anotace a obálky v EPUB, FB2, MOBI, AZW3, KFX i PDF. U skenovaných PDF/DjVu použijte offline OCR na titulní straně.

### Vizuální tvůrce šablon ze štítků a extrakce bibliografie

Skládejte formule přetahováním barevných štítků (14 značek vč. {translators}, {editors}, {year_origin}, {version}, oddělovač / a if()) s Zpět/Znovu, limitem 240 bajtů UTF-8 a přepisem, nebo získejte údaje z titulních stran.

**Postup:**
1. Otevřete Tvůrce šablon, přetáhněte štítky a zkontrolujte živý náhled.
2. Ve vlastnostech knihy otevřete extrakci bibliografie ze souboru (PDF, DjVu, EPUB, FB2, MOBI, AZW3, KFX, MD).
3. Označte text nebo oblast skenu pro offline OCR, ověřte v Open Library / Crossref / Wikidata a klepněte na „Uložit a přejmenovat“.

> **Příklad:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")

> 💡 **Tip:** Značky šablon jsou stejné ve všech 40 jazycích rozhraní.

### Dílna RegEx (Regulární výrazy)

Vyčistěte popisky webů, dvojité mezery a velikost písmen ve stovkách souborů: 4 rozsahy, 14 knižních předvoleb, Unicode (/u), písma světa a modifikátory (\U, \L, \T, \A...\E).

**Postup:**
1. Otevřete Nastavení → Dílna RegEx a zvolte rozsah (Pole metadat, Soubory + složky, Jen název, Jen složky).
2. Použijte jednu ze 14 předvoleb nebo vytvořte vlastní pravidlo.
3. Otestujte výsledek v živém náhledu Před → Po.

> **Příklad:** Vzor: \s*\[(?:sample|raw)\]  →  vyčištěno před sestavením šablony

> 💡 **Tip:** Rozsah „Pole metadat“ odstraní nepořádek ještě před podmínkami if().

### Offline hledání ve 14 polích (6 režimů + NLU) a Úložiště

Hledejte 100% offline ve 14 polích v 6 režimech (Standardní, Přesný, Přibližný, Sémantický BM25 ve 40 jazycích, Podobnost, Hybridní) s NLU filtry a obrazovkou „Úložiště“.

**Postup:**
1. Otevřete Pokročilé hledání, vyberte režim a pole a prohlédněte si % shody.
2. Zadávejte filtry přímo do dotazu: vyloučení (-upír), jazyk (lang:cs), roky (1980-1995, >2015).
3. V kořenové složce klepněte na Nahoru pro přehled interní paměti, SD karet a USB OTG.

> **Příklad:** sci-fi -upír 1980-1995 lang:cs  →  offline výsledky s vyznačenými poli

> 💡 **Tip:** Přibližný režim odpouští překlepy a Sémantický najde příbuzné žánry bez internetu.

### Komiksy a Manga (CBZ, CBR, CB7, CBT, CBA)

Třiďte a hromadně přejmenovávejte komiksy a mangu spolu s knihami v AeBRen i BooKomX. Metadata se čtou z ComicInfo.xml, MetronInfo.xml a komentářů ComicBookInfo.

**Postup:**
1. Přidejte soubory CBZ, CBR (RAR4 a RAR5 přes UnRAR jen pro čtení), CB7 (7-Zip), CBT / CBT.GZ (TAR) nebo CBA.
2. Zkontrolujte Sérii, Číslo, Název, Autora/Kreslíře, Vydavatele, Rok a Obálku (FrontCover).
3. V BooKomX lze ukládat ComicInfo.xml přímo do .CBZ bez rekomprese obrázků; CBR, CB7, CBT a CBA zůstávají jen pro čtení.

> **Příklad:** {series}/{series} #{series_num} — {title} ({year}).{ext} → „Sandman/Sandman #01 — Sleep of the Just (1989).cbz“

> 💡 **Tip:** Pro úpravu tagů použijte .CBZ. Starší archivy .CBA (ACE) se rozpoznávají pro přejmenování; pro čtení je přebalte do .CBZ.

### Katalogy OPDS 1.2/2.0, síťová úložiště a vyhledávání v nastavení (40 jazyků)

Procházejte katalogy OPDS, WebDAV/Calibre/LAN a přímé URL přímo v Commanderu či startovacím hubu a najděte libovolné nastavení jedním slovem.

**Postup:**
1. Otevřete panel OPDS / Síť nebo Hub → OPDS a zdroje a přidejte OPDS 1.2/2.0, WebDAV nebo URL.
2. Klepněte na Kopírovat (nebo Schránka → místní složka → Vložit), vyberte formáty a podsložky Autor/Série.
3. V Nastavení zadejte klíčové slovo (např. „okraje“, „E-Ink“, „OPDS“) pro okamžitý skok na zvýrazněnou volbu.

> **Příklad:** Vyberte 5 knih z OPDS, zvolte EPUB + FB2 a nechte automaticky vytvořit složky Autor/Série.

> 💡 **Tip:** OPDS panely jsou bezpečně jen pro čtení; zkopírované knihy se ihned indexují v místním katalogu.

<details>
<summary><strong>Otevřít příklad podmínkového vzorce if()</strong></summary>

Podmínkové bloky `if()` automaticky skryjí prázdné oddělovače, pokud kniha nemá sérii:

```text
{authors} / if({series}, "{series} / {series_num} - ", "") + {title} ({year})
```

| Původní název | Výsledek |
| --- | --- |
| `download_book_0491_final.fb2.zip` | `Frank Herbert/Dune/01 - Dune (1965).fb2.zip` |
| `standalone_novel_scan_2021.epub` | `Andy Weir/Project Hail Mary (2021).epub` |
| `78231_asimov_foundation2.pdf` | `Isaac Asimov/Foundation/02 - Foundation and Empire (1952).pdf` |

</details>

<figure>
  <img src="./assets/screenshots/02-template-builder.webp" alt="02. Vizuální tvůrce vzorců if()" />
  <figcaption><strong>02. Vizuální tvůrce vzorců if()</strong> — Sestavte chytré šablony názvů a složek s živým náhledem bez přebytečných znaků.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/03-metadata-and-biblio.webp" alt="03. Studio metadat a offline OCR" />
  <figcaption><strong>03. Studio metadat a offline OCR</strong> — Upravujte tagy a obálky přímo v souboru, vyhledávejte bibliografii nebo použijte offline OCR.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/04-batch-preview.webp" alt="04. Náhled Před / Po a fronta konfliktů" />
  <figcaption><strong>04. Náhled Před / Po a fronta konfliktů</strong> — Zkontrolujte každý nový název a cestu před spuštěním — bez rizika přepsání.</figcaption>
</figure>

---

<a id="sec-catalog"></a>
## 3. Modul 2: Katalog knihovny a Knowledge Engine

Složka na disku pojme knihu jen na jednom místě. Katalog BooKomX odděluje literární Dílo od jeho překladů, vydání i jednotlivých výtisků — tištěných v polici i elektronických v telefonu.

### Díla, překlady, vydání a tištěné knihy

Sdružte originál, překlady, e-knihy i papírové výtisky pod jednu kartu Díla včetně ISBN/MDT a rychlého spuštění čtení.

### Jedna osoba, více jmen, jazyků a rolí

Ukládejte pseudonymy a vícejazyčné přepisy na jedné kartě Osoby a rozlišujte role (Autor, Překladatel, Ilustrátor, Editor).

> **Příklad:** Mary Shelley · Mary Wollstonecraft Godwin · Мэри Шелли → jedna sjednocená karta.

### Typované vztahy, Graf, Časová osa a Geografie

Zapisujte rodinné vazby, literární kruhy, vlivy i místa a prozkoumávejte knihovnu jako interaktivní Graf, Časovou osu nebo geografický přehled.

### Chytré kolekce, sémantické poznámky a Doktor knihovny

Ukládejte dynamické filtry, procházejte zpětné odkazy (Backlinks) v poznámkách a nechte Doktora knihovny bezpečně odhalit možné duplicity.

### Sekce „Záložky a citáty“ v katalogu, všechna vydání a ostré obálky

Všechny záložky a citáty napříč knihovnou najdete na 4. kartě „Citáty“ čtečky a v sekci „Záložky a citáty“ v Katalogu. Katalog zobrazuje všechna vydání a omezuje rozmazané zvětšování malých obálek.

**Postup:**
1. Otevřete Katalog → Záložky a citáty a filtrujte podle textu, barvy nebo mraku #štítků.
2. Přepínejte zobrazení Proud / Podle knih a exportujte do Markdown, HTML, TXT nebo JSON.
3. Klepněte na „Otevřít v knize“ pro přesný skok na danou pasáž.

<figure>
  <img src="./assets/screenshots/05-catalog-shelf.webp" alt="05. Katalog knihovny a chytré police" />
  <figcaption><strong>05. Katalog knihovny a chytré police</strong> — Sjednoťte e-knihy, komiksy, překlady, vydání a papírové knihy v jednom katalogu.</figcaption>
</figure>

---

<a id="sec-graph"></a>
## 4. Interaktivní Graf znalostí na příkladu

### Kruh z Vily Diodati a most k science fiction (1792–1912 · Ženeva · Londýn · Paříž · Baltimore)

V bouřlivém červnu 1816 — „Roce bez léta“ — se u Ženevského jezera ve Vile Diodati sešli mladí přátelé a vsadili se, kdo napíše nejlepší strašidelný příběh. Během jednoho týdne vznikl Frankenstein i Upír a zrodila se síť rodinných vazeb, překladů a vlivů sahající až k Draculovi, Charlesi Baudelairovi a Julesi Vernovi.

**Interaktivní graf literárních souvislostí** — Klepněte na libovolného autora a zobrazte jeho vazby, hlavní dílo, místo i roli v BooKomX.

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
  godwin ---|"Rodiče"| mary
  mary ---|"Manžel a editor"| percy
  byron -->|"Vila Diodati, 1816"| mary
  byron -->|"Vila Diodati, 1816"| percy
  byron -->|"Lékař a inspirace"| polidori
  polidori -.->|"Předchůdce Draculy"| stoker
  mary -.->|"Linie science fiction"| verne
  poe -->|"Přeložil do francouzštiny"| baudelaire
  poe -.->|"Inspiroval pokračování"| verne
```

| # | Přímé vazby | Klíčové dílo | Místo |
| --- | --- | --- | --- |
| 1 | **William Godwin a Mary Wollstonecraft** (1756–1836) — Filozofové · Rodiče | Obhajoba práv žen (1792) | Londýn |
| 2 | **Mary Wollstonecraft Shelley** (1797–1851) — Spisovatelka · Průkopnice sci-fi | Frankenstein (1818) | Ženeva (Vila Diodati) · Londýn |
| 3 | **Percy Bysshe Shelley** (1792–1822) — Básník · Manžel · Editor | Odpoutaný Prométheus (1820) | Ženeva · Itálie |
| 4 | **George Gordon, Lord Byron** (1788–1824) — Básník · Hostitel Vily Diodati | Childe Haroldova pouť (1812–1818) | Ženeva · Benátky · Messolonghi |
| 5 | **John William Polidori** (1795–1821) — Lékař · Spisovatel | Upír (1819) | Ženeva · Londýn |
| 6 | **Abraham „Bram“ Stoker** (1847–1912) — Spisovatel | Dracula (1897) | Dublin · Londýn |
| 7 | **Edgar Allan Poe** (1809–1849) — Spisovatel · Básník · Kritik | Povídky groteskní a arabeskní (1840) | Baltimore · New York |
| 8 | **Charles Baudelaire** (1821–1867) — Básník · Překladatel Poea | Květy zla (1857) · Histoires extraordinaires (překl., 1856) | Paříž |
| 9 | **Jules Gabriel Verne** (1828–1905) — Spisovatel · Otec dobrodružné sci-fi | Dvacet tisíc mil pod mořem (1870) | Nantes · Paříž · Amiens |

### Jak celá tato police funguje v BooKomX ve 4 krocích

### 1. Ukliďte stažené klasiky ve Správci souborů

Vložte soubory EPUB, FB2 a PDF do Seznamu dávkového zpracování, odstraňte přesné duplikáty SHA-256 a přejmenujte je jednou šablonou.

> **Příklad:** pg84-images.epub  →  Shelley M. - Frankenstein [1818].epub

### 2. Sdružte vydání a propojte autory v Katalogu

Spojte anglický originál Poea s Baudelairovým překladem pod jedno Dílo, přidejte tištěného Draculu a zadejte vztahy z grafu.

### 3. Čtěte, citujte a propojujte zmínky ve Čtečce

Otevřete Frankensteina v motivu Sépie nebo E-Ink, zvýrazněte zmínku o Vile Diodati a Byronovi a připojte ji k Byronově kartě.

### 4. Objevujte souvislosti i po měsících

Při čtení Verna nebo Draculy otevřete Graf či Zpětné odkazy u Mary Shelley — všechny citáty, překlady i rok 1816 máte okamžitě k dispozici offline.

<figure>
  <img src="./assets/screenshots/06-knowledge-graph.webp" alt="06. Interaktivní Graf znalostí" />
  <figcaption><strong>06. Interaktivní Graf znalostí</strong> — Prozkoumávejte vizuálně vztahy mezi autory, díly, překladateli, místy a obdobími.</figcaption>
</figure>

---

<a id="sec-reader"></a>
## 5. Modul 3: Vestavěná čtečka, komiksy a Centrum citátů

Čtěte EPUB, FB2/FB3, MOBI, AZW3, KFX, PDF, DjVu, DOCX, ODT, RTF, Markdown, TXT, HTML i CBZ bez přepínání aplikací. Záložky a citáty zůstávají přesně ukotvené i při změně písma.

### Typografie, 12 motivů a dotykové zóny 3×3

Dolaďte písmo, řádkování, okraje, dělení slov a ořez okrajů PDF/DjVu. Nastavte mřížku 3×3 i tlačítka hlasitosti pro pohodlné čtení jednou rukou.

> 💡 **Tip:** Motiv čtečky je nezávislý na hlavní aplikaci a přizpůsobení tlačítek se automaticky sladí s barvou stránky.

### Vrstvy poznámek a citace k okamžitému exportu

Oddělte osobní zápisky, studijní poznámky a slovíčka do vlastních vrstev a exportujte citace v APA, MLA, Chicago, Markdown, BibTeX nebo RIS.

### Offline slovníky (StarDict/DSL), překlad a předčítání TTS

Hledejte výrazy v lokálních slovnících StarDict a ABBYY DSL bez internetu a poslouchejte knihy s předčítáním TTS, zvýrazňováním vět a časovačem spánku.

### Přímý most do Katalogu a Grafu znalostí

Označte během čtení jméno spisovatele nebo město a přes „Entita / Znalosti“ otevřete jeho kartu či připněte sémantickou poznámku bez zásahu do souboru knihy.

### Čtení komiksů, Mangy RTL a Webtoonů

Otevírejte CBZ, CBR (oficiální UnRAR jen pro čtení), CB7 a CBT/CBT.GZ v čtečce BooKomX s plynulým zoomem, kapitolami a režimy Manga RTL a Pás Webtoon.

**Postup:**
1. Při <Manga>YesAndRightToLeft</Manga> v ComicInfo.xml se směr zprava doleva zapne automaticky.
2. V nastavení přepínejte Stránky ↔ Pás Webtoon nebo zvolte Auto / LTR / Manga RTL.
3. Zapněte dvoustranu s volbou „Obálka samostatně“ pro správné zarovnání dvoustran.

> 💡 **Tip:** Rozbalování CBR používá oficiální knihovnu RARLAB UnRAR jen pro čtení (Nastavení → Open-source licence).

### Motiv „Starobylý svitek“ a bezpečné gesto Zpět

Proměňte čtečku v procedurální pergamenový svitek se 3 vrstvami a 6 podmotivy: Klasický pergamen, Středověký rukopis, Stará mapa, Noční pergamen, Iluminované zlato a E-Ink svitek.

**Postup:**
1. Otevřete Nastavení čtečky → Motiv a klepněte na „Starobylý svitek“ pro výběr ze 6 podmotivů.
2. Přepínejte mezi denním, nočním pergamenem a kontrastním E-Ink režimem.
3. Jsou-li otevřena nastavení, hledání nebo panely, tlačítko či gesto Zpět nejprve zavře aktivní panel místo opuštění knihy.

### Hledání ve zvýrazněních, významové barvy, #štítky a Karty citátů

Přepínejte hledání čtečky mezi „Celý text“ a „Zvýraznění“, klepněte na zvýrazněný úsek pro rychlou úpravu přímo na stránce, organizujte pomocí #štítků a 5 barev a vytvářejte Karty citátů (PNG/SVG).

**Postup:**
1. Zvýrazněte pasáž jednou z 5 významových barev a doplňte #štítky do poznámky.
2. Klepnutím na zvýraznění v textu změníte barvu, poznámku, vytvoříte Kartu citátu nebo jej smažete.
3. V hledání zvolte rozsah „Zvýraznění“ nebo uložte Kartu citátu jako PNG/SVG.

### Okamžité streamování a adaptivní odstranění pozadí (PDF, DjVu a komiksy)

Otevírejte velké soubory PDF, DjVu, CBZ, CBT a CB7 během milisekund pomocí O(1) streamování na canvas a čistěte zažloutlé skeny hybridním motorem GPU/Worker.

**Postup:**
1. Otevřete libovolný PDF, DjVu nebo komiks — stránky se načítají průběžně bez zaplnění RAM.
2. Použijte předvolby měřítka (Na šířku, Na výšku, Celá stránka, 100 %).
3. V Odstranění pozadí zvolte Vypnuto, Jemné nebo Silné, upravte práh a režim (Auto, Rychlý GPU, Přesný).
4. V tmavých motivech se pozadí papíru přizpůsobí motivu a tmavý inkoust se automaticky invertuje.

> **Příklad:** 180MB sken učebnice DjVu otevře 1. stranu okamžitě; Jemné + Auto (GPU) odstraní šedý šum v Sépia i Tmavém režimu.

> 💡 **Tip:** Na starších zařízeních E-Ink je filtr výchozí vypnutý pro ostrý kontrast a okamžité otáčení.

### Studio designu a iniciál, Art Core 7.0 a nativní .DOC

Vytvářejte 3D iniciály a rámy stránek s Rust/WASM Art Core 7.0, instalujte lokalizované abecedy, nastavte jednotné procentuální okraje a čtěte starší soubory .doc / .doc.zip offline.

**Postup:**
1. Otevřete Studio designu a GlyphArt v nastavení čtečky pro 3D ovinutí, drahokamy a 10 rolí dekoru.
2. Zvolte Klasický SVG, 3D PBR nebo Sezónní (10 motivů) a sdílejte styly pomocí tokenů BKA1/BKT1.
3. Importujte balíčky .alphabet.bookomx.zip ve správci abeced.
4. Nastavte jednotné procentuální okraje (0–25 %) pro EPUB, FB2, DOC, PDF, DjVu i Pergamen.

> **Příklad:** Zapněte Gotiku + Sníh 40 % v Art Core 7.0, zkopírujte token BKA1 a použijte styl na druhém tabletu.

> 💡 **Tip:** Starší dokumenty Word .doc a .doc.zip se otevírají zcela offline vestavěným parserem OLE2.

<figure>
  <img src="./assets/screenshots/07-reader-main.webp" alt="07. Vestavěná čtečka a Starověký svitek" />
  <figcaption><strong>07. Vestavěná čtečka a Starověký svitek</strong> — Čtěte EPUB, FB2, PDF, DjVu, komiksy a mangu s 12 motivy (vč. Svitku a E-Ink), slovníky a TTS.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/08-reader-quotes-hub.webp" alt="08. Záložky, #tagy a Karty citátů" />
  <figcaption><strong>08. Záložky, #tagy a Karty citátů</strong> — Hledejte zvýraznění v celé knihovně, vytvářejte PNG/SVG karty a vracejte se na stránku jedním klepnutím.</figcaption>
</figure>

---

<a id="sec-formats"></a>
## 6. Podporované formáty (20+ typů knih, komiksů a dokumentů)

<details>
<summary><strong>Otevřít úplnou tabulku kompatibility formátů</strong></summary>

| Formát | Čtení a přejmenování | Úprava tagů a obálky | Vestavěná čtečka |
| --- | :---: | :---: | :---: |
| `EPUB 2 / 3, KEPUB` | Ano | Ano | Ano |
| `FB2, FB2.ZIP, FB3` | Ano | Ano | Ano |
| `MOBI, AZW, AZW3, AZW8 / KFX (unencrypted)` | Ano | Ano | Ano |
| `PDF` | Ano | Ano | Ano |
| `DjVu` | Ano | Jen pro čtení | Ano |
| `CBZ (ComicInfo.xml)` | Ano | Ano | Ano |
| `CBR (official UnRAR), CB7, CBT, CBA` | Ano | Jen pro čtení | Ano |
| `Markdown (.md, YAML Frontmatter)` | Ano | Ano | Ano |
| `TXT, RTF, HTML, DOC, DOCX, ODT` | Ano | Jen pro čtení | Ano |
| `ZIP archives (*.zip)` | Ano | Ano | Ano |

</details>

---

<a id="sec-pricing"></a>
## 7. Transparentní licencování (Bez reklam)

- Zdarma ke stažení a vyzkoušení: Procházejte složky, prohlížejte obálky a metadata, testujte náhled přejmenování a otevírejte knihy v externích čtečkách zdarma.
- Odemkněte plný neomezený přístup přes Google Play Billing:
- — Flexibilní předplatné (měsíční či roční s 3denní zkušební dobou zdarma — kdykoli zrušitelné), NEBO
- — Jednorázová doživotní licence (Lifetime) bez opakovaných plateb.

### BooKomX v1.0.0

- Vícepanelový správce telefonu: 2–5 posuvných karet nebo dělení Nahoře/Dole + chytré vkládání.
- Kompaktní lišta: ikony jako výchozí, sbalitelné hledání, Konzole akcí a tipy při podržení.
- 3režimový tablet (Soubory / Seznam / Náhled), vestavěná čtečka, slovníky a E-Ink jedním klepnutím.
- Přímá úprava metadat/obálek, offline OCR, duplicity SHA-256, .BooKomXTrash a 40 jazyků (RTL).
- Starobylý svitek (6 stylů), hledání zvýraznění, #štítky, Karty citátů PNG/SVG a Katalog citátů.

---

<a id="sec-roadmap"></a>
## 8. Plán rozvoje (Roadmap)

BooKomX se dlouhodobě rozvíjí jako nezávislá offline platforma pro osobní knihovny:

- Rozšíření Knowledge Engine: hlubší filtry Grafu, časové osy a exporty.
- Další typografické styly, Starověký svitek a balíčky 3D iniciál Art Core.
- Rozvoj OPDS katalogů, síťových složek a zálohování.
- Videonávody krok za krokem na YouTube (po spuštění na Google Play).
- Průběžné vylepšování parserů formátů a překladů ve 40 jazycích.

---

<a id="sec-companion"></a>
## 9. Lehký doplněk: AeBRen (Zdarma)

Pokud potřebujete jen rychlý bezplatný nástroj pro hromadné přejmenování, použijte doprovodnou aplikaci **AeBRen** (`com.aebren.app`). Vlastní šablony z AeBRen přenesete do BooKomX jedním klepnutím.

> **AeBRen (`com.aebren.app`, v1.0.3):** #Gr3y’s Advanced eBook ReNamer (AeBRen) je lehký offline správce souborů a hromadný přejmenovávač e-knih. Čte interní metadata knih a vytváří čisté názvy pomocí podmíněných vzorců if().

<details>
<summary><strong>Porovnat BooKomX (Vlajková loď) vs AeBRen (Zdarma)</strong></summary>

| Funkce | BooKomX (Vlajková loď) | AeBRen (Doplněk zdarma) |
| --- | --- | --- |
| **Reklamy** | Bez reklam (3denní zkušební verze nebo jednorázová licence) | Zdarma s nenápadnými reklamami AdMob |
| **Správce souborů** | Vícepanelový (2–5 panelů), Drag & Drop, místní Koš | Jednopanelový offline správce |
| **Hromadné přejmenování** | Všechny tagy, dílna RegEx, vlastní stromy složek | 6 základních tagů, vzorce if(), složky autorů |
| **Metadata, obálky a OCR** | Přímá úprava v souboru, studio obálek, offline OCR | Pouze čtení + ruční přejmenování souboru |
| **Katalog a Graf znalostí** | Díla/Vydání/Osoby/Místa/Časová osa/Graf + Citáty | Neobsahuje |
| **Vestavěná čtečka** | EPUB/FB2/PDF/DjVu/Komiksy/Manga, Svitek, TTS, StarDict | Otevírá knihy v externích čtečkách |

</details>

---

<a id="sec-privacy"></a>
## 10. Soukromí, bezpečnost a politika DRM

- 100 % lokálně. Pracuje výhradně se soubory bez DRM a nikdy neobchází DRM ochranu.

📄 [Přečíst úplné Zásady soukromí a Podmínky použití (EULA)](./TERMS_AND_PRIVACY.md)

---

<a id="sec-faq"></a>
## 11. Časté dotazy (FAQ) a podpora

<details open>
<summary><strong>Rozbalit odpovědi FAQ</strong></summary>

**Potřebuje BooKomX internet nebo účet?**  
Ne. Všechny operace se soubory, přejmenování, metadata, OCR, katalog, Graf i čtení běží 100% lokálně v Androidu.

**Odstraňuje nebo prolamuje BooKomX DRM?**  
Nikdy. Soubory chráněné DRM se bezpečně přeskočí.

**Je BooKomX vhodný pro E-Ink čtečky a tablety?**  
Ano. Obsahuje kontrastní E-Ink motivy bez animací a adaptivní 2–5panelové zobrazení pro tablety.

**Lze přenést šablony z AeBRen do BooKomX?**  
Ano. BooKomX načte uložené šablony z AeBRen lokálně jedním klepnutím.

**Kam nahlásit chybu nebo navrhnout opravu překladu?**  
Napište vývojáři na gr8gr3y@gmail.com.

</details>

**Podpora a zpětná vazba:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

---

*Upozornění k překladu: omlouváme se za případné nepřesnosti — česká lokalizace byla vytvořena strojovým překladem (oficiální lokalizace jsou ukrajinština, ruština, angličtina US a angličtina Indie).*
