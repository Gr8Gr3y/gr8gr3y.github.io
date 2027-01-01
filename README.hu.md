<!-- BOOKOMX_LANG_BAR_START -->
<p align="center"><a href="./README.md">English</a> &middot; <a href="./README.uk.md">Українська</a> &middot; <a href="./README.ru.md">Русский</a> &middot; <a href="./README.de.md">Deutsch</a> &middot; <a href="./README.es.md">Español</a> &middot; <a href="./README.fr.md">Français</a> &middot; <a href="./README.pt.md">Português</a> &middot; <a href="./README.it.md">Italiano</a> &middot; <a href="./README.pl.md">Polski</a> &middot; <a href="./README.ja.md">日本語</a> &middot; <a href="./README.zh-Hans.md">简体中文</a> &middot; <a href="./README.ko.md">한국어</a> &middot; <a href="./README.ar.md">العربية</a> &middot; <a href="./README.he.md">עברית</a> &middot; <a href="./LANGUAGES.md">🌐 Mind a 40 nyelv</a></p>
<!-- BOOKOMX_LANG_BAR_END -->

<div align="center">

# #Gr3y's BooKomX — Book Kommander eXtended

**Teljes körű offline digitális könyvtár-ökoszisztéma Androidra**  
**Többpaneles fájlkezelő · Metaadatok és OCR · Katalógus és Tudásgráf · Beépített olvasó**

*Reklámmentes · Fiók nélkül · 20+ könyv- és képregényformátum · 40 nyelv (RTL is) · E-Ink*

> **Kiadási állapot:** A BooKomX (`com.bookomx.app`, v1.0.0) és a könnyű társalkalmazás AeBRen (`com.aebren.app`, v1.0.3) befejezte a tesztelést, és a Google Play jóváhagyására vár.  
> **Támogatás és visszajelzés:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

![01. Többpaneles fájlkezelő](./assets/screenshots/01-commander-dual-pane.webp)

</div>

---

## Tartalomjegyzék

1. [Mi az a BooKomX és főbb képességek](#sec-overview)
2. [1. modul: Többpaneles fájlkezelő és csoportos rendezés](#sec-files)
3. [2. modul: Könyvtárkatalógus és Knowledge Engine](#sec-catalog)
4. [Interaktív Tudásgráf gyakorlati példán](#sec-graph)
5. [3. modul: Beépített olvasó, képregények és Idézetközpont](#sec-reader)
6. [Támogatott formátumok (20+ könyv-, képregény- és dokumentumtípus)](#sec-formats)
7. [Átlátható licencelés (Reklámmentes)](#sec-pricing)
8. [Ütemterv és jövőbeli tervek](#sec-roadmap)
9. [Könnyű társalkalmazás: AeBRen (Ingyenes)](#sec-companion)
10. [Adatvédelem, biztonság és DRM-irányelv](#sec-privacy)
11. [Gyakori kérdések (GYIK) és támogatás](#sec-faq)

---

<a id="sec-overview"></a>
## 1. Mi az a BooKomX és főbb képességek

**Vedd át a teljes, 100%-ban offline irányítást digitális könyvtárad felett a #Gr3y’s BooKomX (Book Kommander eXtended) alkalmazással — a kifejezetten e-könyvekhez készült fájlkezelővel, többpaneles commanderrel, csoportos átnevezővel és metaadat-stúdióval Android telefonokra, tabletekre és E-Ink olvasókra.**

Nagy gyűjteményekhez tervezve belső tárhelyen, SD-kártyán és USB OTG meghajtókon: a BooKomX helyben kezeli a könyvformátumokat (FB2, FB3, EPUB 2/3, KEPUB, MOBI, AZW/AZW3, titkosítatlan AZW8/KFX, Markdown YAML, PDF, DjVu, képregények és manga (CBZ, CBR csak olvasható UnRAR, CB7, CBT, CBA) és *.zip archívumok) — nulla reklám, nulla követés, fiók és felhő nélkül.

### FÁJLKEZELÉS ÉS TÖBBPANELES COMMANDER

- Többpaneles telefonos commander: Válassz 2–5 lapozható fül VAGY állítható Fent/Lent osztott nézet között, közös vágólappal és okos beillesztéssel bármely panelbe vagy a Listába.
- 2 paneles táblagép commander: Kapcsold külön mindkét panelt Fájlok (két mappa egymás mellett), Lista és Előnézet (beépített olvasó 1 érintéses teljes képernyővel) között, húzd-és-ejtsd móddal és kedvencekkel.
- Kompakt telefonos sáv: Alapértelmezetten csak ikonok (feliratok opcionálisan), összecsukható kereső, nyomva tartásos tippek minden gombon, előhívható Műveletkonzol és Teljes képernyő.
- Csoportos átnevezés és if() képletek: Bővített címkék ({authors}, {title}, {series}, {series_num}, {year}, {year_origin}, {translators}, {publisher}, {isbn}, {lang}, {genre}, {version}), Regex Workbench, átírás és ütközéskezelő.
- Többszintű mapparendezés: Rendezz több ezer könyvet helyben többszintű mappákba (pl. /{authors}/{series}/{title} ({year})).
- Közvetlen metaadat- és borítóstúdió: Szerkeszd a címkéket és cseréld a borítókat közvetlenül FB2, FB3, EPUB, KEPUB, MOBI, AZW3, Markdown, PDF és CBZ (ComicInfo.xml) fájlokban.
- Offline OCR és nyílt katalógusok: Szövegkinyerés, helyi OCR címlapokon és keresés nyílt katalógusokban (SRU / OAI-PMH / Open Library).
- SHA-256 duplikátumkereső és helyi Lomtár (.BooKomXTrash): Keress 100%-ban azonos fájlokat ≥ 1 példány védelemmel; törölj biztonságosan a .BooKomXTrash (.nomedia) mappába eredeti helyre visszaállítással.
- 6 módú offline keresés (14 mező): Normál, Pontos, Elmosódott, Hasonlóság, Szemantikus (40 nyelv) és Hibrid.
- Beépített olvasó, témák, E-Ink és 40 nyelv: Teljes képernyős vagy osztott olvasás StarDict/DSL szótárakkal, TTS-sel és képregény/manga (RTL, Webtoon) móddal; világos, sötét, Green Metal és 1 érintéses E-Ink témák; 40 nyelv (RTL-lel) és JSON mentés.
- Ősi pergamentekercs (6 stílus) és Idézet-tudásbázis: 3 rétegű procedurális pergamen (Éjszakai és E-Ink is), kiemelés-keresés, azonnali szerkesztés, #címkék, PNG/SVG Idézetkártyák és „Könyvjelzők és idézetek” a Katalógusban pontos ugrással.

A BooKomX-szel nem kell választania egy komoly fájlkezelő, egy alapos katalógus és egy kényelmes e-könyv olvasó között. Mindhárom modul külön nyitható, megjegyzi, hol tartott, és teljesen offline működik.

### Váltson modulok között vagy nyisson meg egy könyvet közvetlenül

A felső sávval a mappa vagy az olvasott oldal elvesztése nélkül válthat a Fájlkezelő, a Katalógus és az Olvasó között. A könyv melletti műveletek pontosan azt a kiadást adják át.

**Lépések:**
1. Koppintson a felső modulsávra az azonnali váltáshoz.
2. Az „Olvasás” vagy „Megnyitás a Katalógusban” gombbal ugorjon közvetlenül a kiválasztott példányra.

### Eszköztárak, témák és E-Ink kényelem

A ritkábban használt gombokat tegye a (⋮) menübe vagy rejtse el. Tizenkét téma — köztük a Green Metal és az E-Ink módok — gondoskodik a tiszta kontrasztról.

> 💡 **Tipp:** Az eszköztár elrendezése modulonként külön mentődik.

### Alapból egyetlen ikon, igény szerint külön modulikonok

Telepítés után csak egyetlen BooKomX ikon jelenik meg. Hosszan nyomva elérheti az Olvasó és a Katalógus gyorsindítóit, vagy a Beállítások → Téma menüben bekapcsolhat külön ikonokat is.

### 20+ formátum, offline adatvédelem, AeBRen társalkalmazás és támogatás

A BooKomX 100%-ban offline, reklám-, fiók- és követésmentesen működik 20+ könyv- és képregényformátummal, tiszteletben tartva a DRM-et. Egyszerű átnevezéshez elérhető a könnyű AeBRen.

**Lépések:**
1. Kezeljen offline EPUB, KEPUB, FB2/FB2.ZIP, FB3, MOBI, AZW/AZW3, KFX/AZW8, PDF, DjVu, CBZ/CBR/CB7/CBT/CBA, DOC/DOCX/ODT/RTF, HTML/MHTML, MD és TXT fájlokat.
2. Mentse és vigye át a sablonokat, RegEx-szabályokat és beállításokat JSON-ban.
3. Kapcsolat és támogatás: gr8gr3y@gmail.com.

> 💡 **Tipp:** Minden fájl, katalógus, jegyzet és OCR kizárólag az Ön készülékén marad.

---

<a id="sec-files"></a>
## 2. 1. modul: Többpaneles fájlkezelő és csoportos rendezés

Rendezze a letöltéseket, SD-kártyákat és tömörített archívumokat több független panelen. A BooKomX minden átnevezést előnézetben mutat meg, mielőtt bármit megváltoztatna.

### Okos sablonok és automatikus mapparendezés

Alakítsa át a kusza fájlneveket tiszta könyvtárszerkezetté a könyvek metaadataiból, if() feltételekkel, hogy az önálló regények ne hozzanak létre üres sorozatmappát.

> **Példa:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")  →  Shelley M./Frankenstein [1818].epub

### Többpanelos munkaterület és Kötegelt feldolgozási lista

Nyisson meg 2–5 panelt egymás mellett, és gyűjtsön össze könyveket különböző mappákból másolás nélkül a Kötegelt listába.

> 💡 **Tipp:** A listából való eltávolítás csak a hivatkozást törli, a lemezen lévő fájl érintetlen marad.

### Pontos SHA-256 duplikátumkereső és Lomtár

Szűrje ki a bájtra azonos másolatokat anélkül, hogy különböző fordításokat veszítene el, a felesleget pedig biztonságosan tegye a Lomtárba.

### Metaadat- és borítószerkesztő, offline OCR és kísérőfájlok

Szerkessze a szerzőket, sorozatokat, műfajokat és borítókat EPUB, FB2, MOBI, AZW3, KFX és PDF fájlokban, szkennelt könyveknél pedig használjon offline OCR-t a címlapon.

### Vizuális blokkos sablonszerkesztő és bibliográfia-kinyerés

Állítson össze átnevezési képleteket színes blokkok húzásával (14 címke, /, if(), Visszavonás/Újra, 240 bájtos UTF-8 korlát és átírás), vagy nyerje ki a könyv adatait közvetlenül a címlapokról.

**Lépések:**
1. Nyissa meg a Sablonszerkesztőt, rendezze a blokkokat, és ellenőrizze az élő előnézetet.
2. A könyv tulajdonságainál indítsa el a bibliográfia-kinyerést PDF, DjVu, EPUB, FB2, MOBI, AZW3, KFX vagy MD oldalakról.
3. Jelöljön ki szöveget vagy szkennelt területet offline OCR-hez, keressen Open Library / Crossref / Wikidata forrásokban, majd válassza a „Mentés és átnevezés” gombot.

> **Példa:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")

> 💡 **Tipp:** A sabloncímkék mind a 40 felületi nyelven azonosak.

### RegEx műhely (Reguláris kifejezések)

Tisztítsa meg a webes toldalékokat, dupla szóközöket és kis-/nagybetűket több száz fájlon: 4 hatókör, 14 könyves sablon, Unicode (/u), világírások paletta és módosítók (\U, \L, \T, \A...\E).

**Lépések:**
1. Nyissa meg a Beállítások → RegEx műhely lapot, és válasszon hatókört.
2. Válasszon a 14 sablonból vagy írjon saját szabályt.
3. Ellenőrizze az eredményt az élő Előtte → Utána tesztelőben.

> **Példa:** Minta: \s*\[(?:sample|raw)\]  →  automatikusan törölve a sablon előtt

> 💡 **Tipp:** A „Metaadat mezők” hatókör még az if() kiértékelése előtt eltávolítja a zajt.

### Offline keresés 14 mezőben (6 mód + NLU) és Tárolóeszközök

Keressen 100%-ban offline 14 mezőben 6 móddal (Normál, Pontos, Elírás-tűrő, Szemantikus BM25 40 nyelven, Hasonlóság, Hibrid), NLU-szűrőkkel és külön Tárolóeszközök képernyővel.

**Lépések:**
1. Nyissa meg a Speciális keresést, válasszon módot és mezőket, és tekintse meg a találati %-ot.
2. Írjon szűrőket a lekérdezésbe: kizárások (-vámpír), nyelv (lang:hu), évek (1980-1995, >2015).
3. A gyökérmappában lépjen feljebb a belső tárhely, SD-kártyák és USB OTG listájához.

> **Példa:** sci-fi -vámpír 1980-1995 lang:hu  →  offline találatok mezőjelvényekkel

> 💡 **Tipp:** Az elírás-tűrő mód kijavítja a gépelési hibákat, a szemantikus mód pedig internet nélkül talál rokon témákat.

### Képregények és Manga (CBZ, CBR, CB7, CBT, CBA)

Rendszerezze és nevezze át tömegesen képregény- és mangagyűjteményét a könyvek mellett az AeBRen és a BooKomX alkalmazásban is. A metaadatok a ComicInfo.xml, MetronInfo.xml és ComicBookInfo mezőkből érkeznek.

**Lépések:**
1. Adjon hozzá CBZ, CBR (RAR4/RAR5 csak olvasható UnRAR-ral), CB7 (7-Zip), CBT / CBT.GZ (TAR) vagy CBA fájlokat.
2. Ellenőrizze a Sorozatot, Számot, Címet, Szerzőt/Rajzolót, Kiadót, Évet és Borítót (FrontCover).
3. A BooKomX a .CBZ fájlokba közvetlenül visszaírja a ComicInfo.xml-t újratömörítés nélkül; a CBR, CB7, CBT és CBA csak olvasható.

> **Példa:** {series}/{series} #{series_num} — {title} ({year}).{ext} → „Sandman/Sandman #01 — Sleep of the Just (1989).cbz”

> 💡 **Tipp:** Szerkeszthető címkékhez használjon .CBZ-t. A régi .CBA (ACE) fájlok átnevezéshez felismerhetők; olvasáshoz csomagolja át .CBZ-be.

### OPDS 1.2/2.0 katalógusok, hálózati tárhely és 40 nyelvű beállításkereső

Böngésszen OPDS-katalógusokat, WebDAV/Calibre/LAN tárhelyeket és közvetlen linkeket a Commanderből vagy az olvasó kezdőhubjából, és találjon meg bármely beállítást pillanatok alatt.

**Lépések:**
1. Nyissa meg az OPDS / Hálózat panelt vagy az OPDS és források fület, és adjon hozzá OPDS 1.2/2.0, WebDAV vagy URL forrást.
2. Koppintson a Másolás gombra (vagy Vágólap → helyi mappa → Beillesztés), válasszon formátumokat és Szerző/Sorozat almappákat.
3. A Beállítások keresősávjában gépeljen be bármilyen kulcsszót (pl. „margó”, „E-Ink”, „OPDS”) a kiemelt opcióhoz ugráshoz.

> **Példa:** Jelöljön ki 5 könyvet egy OPDS-katalógusban, válassza az EPUB + FB2 formátumot, és rendeztesse őket Szerző/Sorozat mappákba.

> 💡 **Tipp:** Az OPDS panelek biztonsági okból csak olvashatók; a lemásolt könyvek azonnal bekerülnek a helyi katalógusba.

<details>
<summary><strong>Feltételes if() képlet példa megnyitása</strong></summary>

A feltételes `if()` blokkok automatikusan elhagyják az üres elválasztókat, ha a könyv nem tartozik sorozathoz:

```text
{authors} / if({series}, "{series} / {series_num} - ", "") + {title} ({year})
```

| Eredeti fájlnév | Eredmény |
| --- | --- |
| `download_book_0491_final.fb2.zip` | `Frank Herbert/Dune/01 - Dune (1965).fb2.zip` |
| `standalone_novel_scan_2021.epub` | `Andy Weir/Project Hail Mary (2021).epub` |
| `78231_asimov_foundation2.pdf` | `Isaac Asimov/Foundation/02 - Foundation and Empire (1952).pdf` |

</details>

<figure>
  <img src="./assets/screenshots/02-template-builder.webp" alt="02. Vizuális if() képletszerkesztő" />
  <figcaption><strong>02. Vizuális if() képletszerkesztő</strong> — Készítsen feltételes fájlnév- és mappasablonokat élő előnézettel, felesleges jelek nélkül.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/03-metadata-and-biblio.webp" alt="03. Metaadat-stúdió és offline OCR" />
  <figcaption><strong>03. Metaadat-stúdió és offline OCR</strong> — Szerkessze a címkéket és borítókat közvetlenül a fájlban, keressen bibliográfiát vagy használjon offline OCR-t.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/04-batch-preview.webp" alt="04. Biztonságos Előtte / Utána előnézet" />
  <figcaption><strong>04. Biztonságos Előtte / Utána előnézet</strong> — Ellenőrizzen minden új nevet és útvonalat a futtatás előtt — véletlen felülírás nélkül.</figcaption>
</figure>

---

<a id="sec-catalog"></a>
## 3. 2. modul: Könyvtárkatalógus és Knowledge Engine

Egy mappa csak egyetlen helyre tud tenni egy könyvet. A BooKomX Katalógus külön kezeli a Művet, a fordításokat, a kiadásokat és a fizikai vagy digitális példányokat.

### Művek, fordítások, kiadások és nyomtatott könyvek

Tartsa egy Mű kártyája alatt az eredetit, a fordításokat, az e-könyveket és a könyvespolcon álló papírkiadásokat is.

### Egy személy, több név, nyelv és szerep

Tárolja az álneveket és más ábécés névváltozatokat egyetlen Személy kártyán, pontos szerepekkel (Szerző, Fordító, Illusztrátor, Szerkesztő).

> **Példa:** Mary Shelley · Mary Wollstonecraft Godwin · Мэри Шелли → egyetlen kártya duplikáció nélkül.

### Típusos kapcsolatok, Gráf, Idővonal és Földrajz

Rögzítsen családi kötelékeket, baráti köröket és hatásokat, majd fedezze fel könyvtárát Gráfként, Idővonalon vagy Földrajzi nézetben.

### Okos gyűjtemények, szemantikus jegyzetek és Könyvtárdoktor

Készítsen dinamikus szűrőket, kövesse a visszahivatkozásokat (Backlinks), és ellenőrizze a könyvtár épségét a Könyvtárdoktorral.

### „Könyvjelzők és idézetek” a katalógusban, minden kiadás és éles borítók

Minden könyvjelző és idézet elérhető az olvasó 4. „Idézetek” fülén és a Katalógus „Könyvjelzők és idézetek” szekciójában. A katalógus minden kiadást megjelenít, és megakadályozza a kis borítók elmosódott nagyítását.

**Lépések:**
1. Nyissa meg a Katalógus → Könyvjelzők és idézetek nézetet szó-, szín- és #címke-szűréshez.
2. Váltson Hírfolyam és Könyvenként nézet között, vagy exportáljon Markdown, HTML, TXT vagy JSON formátumba.
3. Érintse meg a „Megnyitás a könyvben” gombot a pontos ugráshoz.

<figure>
  <img src="./assets/screenshots/05-catalog-shelf.webp" alt="05. Könyvtárkatalógus és okospolcok" />
  <figcaption><strong>05. Könyvtárkatalógus és okospolcok</strong> — Egyesítse az e-könyveket, képregényeket, fordításokat, kiadásokat és papírkönyveket egy helyi katalógusban.</figcaption>
</figure>

---

<a id="sec-graph"></a>
## 4. Interaktív Tudásgráf gyakorlati példán

### A Villa Diodati köre és híd a sci-fihez (1792–1912 · Genf · London · Párizs · Baltimore)

1816 viharos júniusában — a „nyár nélküli évben” — fiatal barátok gyűltek össze gyertyafénynél a Genfi-tó partján álló Villa Diodatiban, és rémtörténet-író versenyt hirdettek. Egyetlen hét alatt megszületett a Frankenstein és A vámpír, elindítva egy családi kötelékekből, fordításokból és hatásokból álló hálót egészen Drakuláig, Charles Baudelaire-ig és Jules Verne-ig.

**Interaktív irodalmi kapcsolati gráf** — Koppintson bármelyik íróra a kapcsolatai, fő műve, helyszíne és BooKomX-szerepe megtekintéséhez.

```mermaid
graph LR
  godwin["W. Godwin & M. Wollstonecraft (1756–1836)"]
  mary["Mary Shelley (1797–1851)"]
  percy["Percy B. Shelley (1792–1822)"]
  byron["Lord Byron (1788–1824)"]
  polidori["John Polidori (1795–1821)"]
  stoker["Bram Stoker (1847–1912)"]
  poe["Edgar Allan Poe (1809–1849)"]
  baudelaire["Ch. Baudelaire (1821–1867)"]
  verne["Jules Verne (1828–1905)"]
  godwin ---|"Szülők"| mary
  mary ---|"Házastárs és szerkesztő"| percy
  byron -->|"Villa Diodati, 1816"| mary
  byron -->|"Villa Diodati, 1816"| percy
  byron -->|"Orvos és ihlet"| polidori
  polidori -.->|"Drakula előfutára"| stoker
  mary -.->|"A sci-fi vonala"| verne
  poe -->|"Franciára fordította"| baudelaire
  poe -.->|"Folytatást ihletett"| verne
```

| # | Közvetlen kapcsolatok | Fő mű | Helyszín |
| --- | --- | --- | --- |
| 1 | **William Godwin és Mary Wollstonecraft** (1756–1836) — Filozófusok · Szülők | A nők jogainak védelmében (1792) | London |
| 2 | **Mary Wollstonecraft Shelley** (1797–1851) — Írónő · A sci-fi úttörője | Frankenstein (1818) | Genf (Villa Diodati) · London |
| 3 | **Percy Bysshe Shelley** (1792–1822) — Költő · Házastárs · Szerkesztő | A megszabadított Prométheusz (1820) | Genf · Olaszország |
| 4 | **George Gordon, Lord Byron** (1788–1824) — Költő · A Villa Diodati házigazdája | Childe Harold zarándokútja (1812–1818) | Genf · Velence · Meszolóngi |
| 5 | **John William Polidori** (1795–1821) — Orvos · Író | A vámpír (1819) | Genf · London |
| 6 | **Abraham „Bram” Stoker** (1847–1912) — Regényíró | Drakula (1897) | Dublin · London |
| 7 | **Edgar Allan Poe** (1809–1849) — Író · Költő · Kritikus | Groteszk és arabeszk elbeszélések (1840) | Baltimore · New York |
| 8 | **Charles Baudelaire** (1821–1867) — Költő · Poe fordítója | A romlás virágai (1857) · Histoires extraordinaires (ford., 1856) | Párizs |
| 9 | **Jules Gabriel Verne** (1828–1905) — Író · A kaland-sci-fi atyja | Húszezer mérföld a tenger alatt (1870) | Nantes · Párizs · Amiens |

### Így működik ez az egész polc a BooKomX-ben 4 lépésben

### 1. Tegye rendbe a letöltött klasszikusokat a Fájlkezelőben

Dobja az EPUB, FB2 és PDF fájlokat a Kötegelt listába, szűrje ki az SHA-256 duplikátumokat, és nevezze át őket egy sablonnal.

> **Példa:** pg84-images.epub  →  Shelley M. - Frankenstein [1818].epub

### 2. Csoportosítsa a kiadásokat és kapcsolja össze a szerzőket a Katalógusban

Tegye egy Mű alá Poe eredetijét és Baudelaire fordítását, vegye fel a papír Drakulát, és rögzítse a gráf kapcsolatait.

### 3. Olvasson, idézzen és kösse össze az említéseket az Olvasóban

Nyissa meg a Frankensteint Szépia vagy E-Ink témában, emelje ki a Villa Diodati és Byron említését, és csatolja Byron kártyájához.

### 4. Fedezze fel újra az összefüggéseket hónapokkal később

Verne vagy Drakula olvasása közben nyissa meg a Gráfot vagy a Visszahivatkozásokat Mary Shelley-nél — minden idézet, fordítás és 1816-os esemény azonnal kéznél van offline.

<figure>
  <img src="./assets/screenshots/06-knowledge-graph.webp" alt="06. Interaktív Tudásgráf" />
  <figcaption><strong>06. Interaktív Tudásgráf</strong> — Fedezze fel vizuálisan a szerzők, művek, fordítók, helyszínek és korszakok kapcsolatait.</figcaption>
</figure>

---

<a id="sec-reader"></a>
## 5. 3. modul: Beépített olvasó, képregények és Idézetközpont

Olvasson EPUB, FB2/FB3, MOBI, AZW3, KFX, PDF, DjVu, DOCX, ODT, RTF, Markdown, TXT, HTML és CBZ könyveket egy helyen. A könyvjelzők és idézetek betűméret-váltásnál is a helyükön maradnak.

### Tipográfia, 12 téma és 3×3 érintési zóna

Állítsa be a betűtípust, sorközt, margókat, elválasztást és PDF/DjVu margóvágást, valamint szabja testre a 3×3-as érintőrácsot.

> 💡 **Tipp:** Az Olvasó témája független a fő alkalmazástól, és a gombok testreszabása automatikusan igazodik az oldal színeihez.

### Jegyzetrétegek és kész hivatkozások

Válassza szét a személyes gondolatokat, tanulmányi jegyzeteket és szókincset külön rétegekbe, és exportáljon idézeteket APA, MLA, Chicago, Markdown, BibTeX vagy RIS formátumban.

### Offline szótárak (StarDict/DSL), fordítás és TTS felolvasás

Keressen szavakat helyi StarDict és ABBYY DSL szótárakban internet nélkül, és hallgassa könyveit mondatkiemeléses TTS felolvasással.

### Élő híd a Katalógushoz és Tudásgráfhoz

Jelöljön ki egy írónevet vagy várost olvasás közben, és az „Entitás / Tudás” menüből nyissa meg a kártyáját vagy rögzítsen szemantikus hivatkozást a fájl módosítása nélkül.

### Képregény, Manga RTL és Webtoon olvasás

Nyisson meg CBZ, CBR (hivatalos csak olvasható UnRAR), CB7 és CBT/CBT.GZ fájlokat a beépített olvasóban sima nagyítással, fejezetekkel, Manga RTL és Webtoon csík móddal.

**Lépések:**
1. Ha a ComicInfo.xml <Manga>YesAndRightToLeft</Manga> jelölést tartalmaz, a jobbról balra lapozás automatikus.
2. A beállításokban válthat Oldalak ↔ Webtoon csík, illetve Auto / LTR / Manga RTL irány között.
3. Kapcsolja be a kétoldalas nézetet „Borító külön” opcióval a nyomtatott elrendezéshez.

> 💡 **Tipp:** A CBR kicsomagolás a hivatalos, csak olvasható RARLAB UnRAR könyvtárat használja (Beállítások → Nyílt forráskódú licencek).

### „Ősi pergamentekercs” téma és biztonságos Vissza gesztus

Alakítsa át az olvasót 3 rétegű procedurális pergamentekerccsé 6 altémával: Klasszikus pergamen, Középkori kézirat, Régi térkép, Éjszakai pergamen, Aranyozott kódex és E-Ink tekercs.

**Lépések:**
1. Nyissa meg az Olvasó beállításai → Téma menüt, majd érintse meg az „Ősi tekercs” elemet a 6 altémához.
2. Váltson nappali, éjszakai pergamen vagy E-Ink stílusra bármikor.
3. Nyitott beállítások, keresés vagy panelek esetén a Vissza gomb/gesztus előbb a panelt zárja be a könyvből való kilépés helyett.

### Kiemelés-keresés, jelentésszínek, #címkék és Idézetkártyák

Váltson keresést a „Teljes szöveg” és a „Kiemelések” között, érintsen meg bármely kiemelést azonnali szerkesztéshez, rendszerezzen #címkékkel és 5 színnel, és készítsen PNG/SVG Idézetkártyákat.

**Lépések:**
1. Emeljen ki szöveget 5 jelentésszín egyikével, és írjon #címkéket a jegyzetbe.
2. Érintse meg a kiemelt részt színváltáshoz, szerkesztéshez, Idézetkártyához vagy törléshez.
3. Válassza a „Kiemelések” keresési módot vagy mentse el az Idézetkártyát PNG/SVG formátumban.

### Azonnali streamelés és adaptív háttéreltávolítás (PDF, DjVu és képregények)

Nyisson meg több száz MB-os PDF, DjVu, CBZ, CBT és CB7 fájlokat ezredmásodpercek alatt O(1) streameléssel, és tisztítsa meg a sárgult szkenneket hibrid GPU/Worker szűrővel.

**Lépések:**
1. Nyisson meg bármely PDF-, DjVu- vagy képregényfájlt — az oldalak igény szerint töltődnek RAM-túlterhelés nélkül.
2. Használja a nagyítási módokat (Szélesség, Magasság, Teljes oldal, 100%).
3. A Háttéreltávolításnál válassza a Ki, Enyhe vagy Erős módot, hangolja a küszöböt és a feldolgozást (Auto, Gyors GPU, Pontos).
4. Sötét témában a papír háttere beleolvad a témába, a sötét betűk pedig automatikusan invertálódnak.

> **Példa:** Egy 180 MB-os DjVu szkennelt tankönyv 1. oldala azonnal megnyílik; Enyhe + Auto (GPU) eltünteti a szürke szemcsét.

> 💡 **Tipp:** Régi E-Ink eszközökön a háttéreltávolítás alapból ki van kapcsolva az éles kontraszt és gyors lapozás érdekében.

### Könyvdizájn és GlyphArt Stúdió, Art Core 7.0 és natív .DOC

Készítsen 3D iniciálékat és oldalkereteket a Rust/WASM Art Core 7.0 motorral, használjon helyi ábécécsomagokat, egységes százalékos margókat és nyissa meg a .doc / .doc.zip fájlokat offline.

**Lépések:**
1. Nyissa meg a Könyvdizájn és GlyphArt Stúdiót az olvasó beállításaiból 3D fonatokhoz, drágakő-optikához és 10 dekorációs szerephez.
2. Válasszon Klasszikus SVG, 3D PBR vagy Szezonális (10 motívum) módot, és ossza meg BKA1/BKT1 tokennel.
3. Importáljon .alphabet.bookomx.zip csomagokat az ábécékezelőben.
4. Állítson be egységes százalékos margókat (0–25%) EPUB, FB2, DOC, PDF, DjVu és Pergamen módhoz.

> **Példa:** Kapcsolja be a Gótikus + Hó 40% stílust az Art Core 7.0-ban, másolja a BKA1 tokent, és illessze be másik tableten.

> 💡 **Tipp:** A régi Microsoft Word .doc és .doc.zip fájlok teljesen offline megnyílnak a beépített OLE2 értelmezővel.

<figure>
  <img src="./assets/screenshots/07-reader-main.webp" alt="07. Beépített olvasó és Ősi Pergamentekercs" />
  <figcaption><strong>07. Beépített olvasó és Ősi Pergamentekercs</strong> — Olvasson EPUB, FB2, PDF, DjVu, képregény és manga fájlokat 12 témával (Pergamen és E-Ink is), szótárakkal és TTS-sel.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/08-reader-quotes-hub.webp" alt="08. Könyvjelzők, #címkék és Idézetkártyák" />
  <figcaption><strong>08. Könyvjelzők, #címkék és Idézetkártyák</strong> — Keressen kiemeléseket a teljes könyvtárban, készítsen PNG/SVG kártyákat és ugorjon vissza az oldalra egy érintéssel.</figcaption>
</figure>

---

<a id="sec-formats"></a>
## 6. Támogatott formátumok (20+ könyv-, képregény- és dokumentumtípus)

<details>
<summary><strong>Teljes formátumtáblázat megnyitása</strong></summary>

| Formátum | Olvasás és átnevezés | Címke- és borítószerkesztés | Beépített olvasó |
| --- | :---: | :---: | :---: |
| `EPUB 2 / 3, KEPUB` | Igen | Igen | Igen |
| `FB2, FB2.ZIP, FB3` | Igen | Igen | Igen |
| `MOBI, AZW, AZW3, AZW8 / KFX (unencrypted)` | Igen | Igen | Igen |
| `PDF` | Igen | Igen | Igen |
| `DjVu` | Igen | Csak olvasható | Igen |
| `CBZ (ComicInfo.xml)` | Igen | Igen | Igen |
| `CBR (official UnRAR), CB7, CBT, CBA` | Igen | Csak olvasható | Igen |
| `Markdown (.md, YAML Frontmatter)` | Igen | Igen | Igen |
| `TXT, RTF, HTML, DOC, DOCX, ODT` | Igen | Csak olvasható | Igen |
| `ZIP archives (*.zip)` | Igen | Igen | Igen |

</details>

---

<a id="sec-pricing"></a>
## 7. Átlátható licencelés (Reklámmentes)

- Ingyenes letöltés és kipróbálás: Böngéssz mappákat, nézd meg a borítókat és metaadatokat, teszteld az átnevezés előnézetét és nyiss meg könyveket külső olvasókban díjmentesen.
- Korlátlan feloldás Google Play Billing segítségével:
- — Rugalmas előfizetés (havi vagy éves, 3 napos ingyenes próbaidővel — bármikor lemondható), VAGY
- — Egyszeri élettartam-licenc (Lifetime) ismétlődő díjak nélkül.

### BooKomX v1.0.0

- Többpaneles commander (2–5 panel, fülek/osztás, Fájlok/Lista/Előnézet) + okos beillesztés.
- Kompakt sáv, beépített olvasó, szótárak, E-Ink, metaadat-/borítószerkesztés és offline OCR.
- Képregény és manga (CBZ, CBR/UnRAR, CB7, CBT, CBA): ComicInfo.xml írás, Manga RTL & Webtoon.
- SHA-256 duplikátumok, .BooKomXTrash és 40 nyelv (RTL).
- Ősi pergamentekercs (6 stílus), kiemelés-keresés, #címkék, PNG/SVG Idézetkártyák és Katalógus idézetek.

---

<a id="sec-roadmap"></a>
## 8. Ütemterv és jövőbeli tervek

A BooKomX hosszú távú, független offline könyvtári platformként fejlődik tovább:

- A Knowledge Engine bővítése: gazdagabb gráfszűrők, idővonalak és exportálás.
- További tipográfiai beállítások, Pergamen stílusok és Art Core 3D iniciálék.
- OPDS-katalógusok, hálózati mappák és biztonsági mentések fejlesztése.
- Lépésről lépésre bemutató YouTube-videók (a Google Play megjelenés után).
- Folyamatos formátumfeldolgozó- és fordításfejlesztés 40 nyelven.

---

<a id="sec-companion"></a>
## 9. Könnyű társalkalmazás: AeBRen (Ingyenes)

Ha csak egy könnyű, ingyenes offline csoportos átnevezőre van szüksége, használja az **AeBRen** (`com.aebren.app`) társalkalmazást. Sablonjai egy koppintással átvihetők a BooKomX-be.

> **AeBRen (`com.aebren.app`, v1.0.3):** A #Gr3y’s Advanced eBook ReNamer (AeBRen) könnyű offline fájlkezelő és csoportos átnevező e-könyvekhez. Kiolvassa a könyvek belső metaadatait, és feltételes if() képletekkel készít letisztult fájlneveket.

<details>
<summary><strong>BooKomX (Csúcsmodell) vs AeBRen (Ingyenes társ) összehasonlítása</strong></summary>

| Funkció | BooKomX (Csúcsmodell) | AeBRen (Ingyenes társ) |
| --- | --- | --- |
| **Reklámok** | Reklámmentes (3 napos próba vagy egyszeri örök licenc) | Ingyenes, visszafogott AdMob reklámokkal |
| **Fájlkezelő** | Többpaneles (2–5 panel), Drag & Drop, helyi Lomtár | Egypaneles offline fájlkezelő |
| **Csoportos átnevezés** | Minden címke, RegEx műhely, egyedi mappafák | 6 alapcímke, if() képletek, szerzői mappák |
| **Metaadatok, borítók és OCR** | Közvetlen fájlszerkesztés, borítóstúdió, offline OCR | Csak olvasható nézet + kézi átnevezés |
| **Katalógus és Tudásgráf** | Művek/Kiadások/Személyek/Helyek/Idővonal/Gráf + Idézetek | Nem tartalmazza |
| **Beépített olvasó** | EPUB/FB2/PDF/DjVu/Képregény/Manga, Pergamen, TTS, StarDict | Külső olvasóban nyitja meg a könyveket |

</details>

---

<a id="sec-privacy"></a>
## 10. Adatvédelem, biztonság és DRM-irányelv

- 100% helyi működés. Kizárólag DRM-mentes fájlokkal működik, és soha nem kerüli meg a DRM-et.

📄 [Teljes Adatvédelmi irányelvek és Felhasználási feltételek (EULA)](./TERMS_AND_PRIVACY.md)

---

<a id="sec-faq"></a>
## 11. Gyakori kérdések (GYIK) és támogatás

<details open>
<summary><strong>GYIK válaszok lenyitása</strong></summary>

**Szükséges internet vagy fiók a BooKomX-hez?**  
Nem. Minden fájlművelet, átnevezés, metaadat-szerkesztés, OCR, katalógus, Tudásgráf és olvasás 100%-ban helyben fut Androidon.

**Eltávolítja vagy feltöri a BooKomX a DRM-et?**  
Soha. A DRM-védett fájlokat biztonságosan átugorja.

**Alkalmas E-Ink olvasókra és tabletekre?**  
Igen. Kontrasztos, animációmentes E-Ink témákat és adaptív 2–5 paneles tablet elrendezést kínál.

**Átvihetők a sablonjaim az AeBRenből a BooKomX-be?**  
Igen. A BooKomX egyetlen koppintással helyben átveszi az AeBRen sablonokat.

**Hol jelezhetek hibát vagy fordítási javaslatot?**  
Írjon közvetlenül a fejlesztőnek: gr8gr3y@gmail.com.

</details>

**Támogatás és visszajelzés:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

---

*Fordítási megjegyzés: elnézést kérünk az esetleges pontatlanságokért — a magyar lokalizáció gépi fordítással készült (a hivatalos lokalizációk az ukrán, az orosz, az amerikai angol és az indiai angol).*
