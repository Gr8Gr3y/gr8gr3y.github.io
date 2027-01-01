<!-- BOOKOMX_LANG_BAR_START -->
<p align="center"><a href="./README.md">English</a> &middot; <a href="./README.uk.md">Українська</a> &middot; <a href="./README.ru.md">Русский</a> &middot; <a href="./README.de.md">Deutsch</a> &middot; <a href="./README.es.md">Español</a> &middot; <a href="./README.fr.md">Français</a> &middot; <a href="./README.pt.md">Português</a> &middot; <a href="./README.it.md">Italiano</a> &middot; <a href="./README.pl.md">Polski</a> &middot; <a href="./README.ja.md">日本語</a> &middot; <a href="./README.zh-Hans.md">简体中文</a> &middot; <a href="./README.ko.md">한국어</a> &middot; <a href="./README.ar.md">العربية</a> &middot; <a href="./README.he.md">עברית</a> &middot; <a href="./LANGUAGES.md">🌐 Kaikki 40 kieltä</a></p>
<!-- BOOKOMX_LANG_BAR_END -->

<div align="center">

# #Gr3y's BooKomX — Book Kommander eXtended

**Kattava offline-ekosysteemi digitaalisille kirjastoille Androidilla**  
**Monipaneelinen tiedostonhallinta · Metatiedot & OCR · Luettelo & Tietograafi · Sisäinen lukija**

*Mainokseton · Ei tiliä · 20+ kirja- & sarjakuvaformaattia · 40 kieltä (myös RTL) · E-Ink*

> **Julkaisutila:** BooKomX (`com.bookomx.app`, v1.0.0) ja kevyt rinnakkaissovellus AeBRen (`com.aebren.app`, v1.0.3) ovat läpäisseet testauksen ja odottavat Google Play -julkaisuvahvistusta.  
> **Tuki ja palaute:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

![01. Monipaneelinen tiedostonhallinta](./assets/screenshots/01-commander-dual-pane.webp)

</div>

---

## Sisällysluettelo

1. [Mikä BooKomX on & pääominaisuudet](#sec-overview)
2. [Moduuli 1: Monipaneelinen tiedostonhallinta & eräjärjestely](#sec-files)
3. [Moduuli 2: Kirjastoluettelo & Knowledge Engine](#sec-catalog)
4. [Interaktiivinen Tietograafi käytännössä](#sec-graph)
5. [Moduuli 3: Sisäinen lukija, sarjakuvat & Sitaattikeskus](#sec-reader)
6. [Tuetut formaatit (20+ kirja-, sarjakuva- & asiakirjatyyppiä)](#sec-formats)
7. [Läpinäkyvä lisensointi (Mainokseton)](#sec-pricing)
8. [Tiekartta & tulevaisuuden suunnitelmat](#sec-roadmap)
9. [Kevyt rinnakkaissovellus: AeBRen (Ilmainen)](#sec-companion)
10. [Tietosuoja, turvallisuus & DRM-käytäntö](#sec-privacy)
11. [Usein kysytyt kysymykset (FAQ) & tuki](#sec-faq)

---

<a id="sec-overview"></a>
## 1. Mikä BooKomX on & pääominaisuudet

**Ota täydellinen, 100 % offline-hallinta digitaalisesta kirjastostasi #Gr3y’s BooKomX (Book Kommander eXtended) -sovelluksella — e-kirjojen tiedostonhallinta, moniruutukomentaja, eränimeäjä ja metatietostudio Android-puhelimille, tableteille ja E-Ink-lukulaitteille.**

Suurille kokoelmille sisäisessä muistissa, SD-korteilla ja USB OTG -asemilla rakennettu BooKomX hallitsee kirjamuotoja (FB2, FB3, EPUB 2/3, KEPUB, MOBI, AZW/AZW3, salaamattomat AZW8/KFX, Markdown YAML, PDF, DjVu, sarjakuvat & manga (CBZ, CBR vain luku -UnRAR, CB7, CBT, CBA) ja *.zip-arkistot) paikallisesti — nolla mainosta, ei seurantaa, ei tilejä eikä pilveä.

### TIEDOSTONHALLINTA & MONIRUUTUKOMENTAJA

- Puhelimen moniruutuhallinta: Valitse 2–5 pyyhkäistävää välilehteä TAI säädettävä Ylä/Ala-jako, jaettu leikepöytä ja Älykäs liittäminen haluttuun ruutuun tai Listaan.
- Tabletin 2-ruutuinen tila: Vaihda kukin ruutu vapaasti Tiedostot (kaksi kansiota rinnakkain), Lista ja Esikatselu (sisäänrakennettu lukija yhden napautuksen koko näytöllä) välillä, mukana veto-ja-pudotus ja suosikit.
- Tiivis mobiilipalkki: Oletuksena vain kuvakkeet (tekstit asetuksista), taitettava haku, pitkän painalluksen vihjeet jokaisessa painikkeessa, avattava Toimintokonsoli ja Koko näyttö.
- Eränimeäminen & if()-kaavat: Laajennetut tunnisteet ({authors}, {title}, {series}, {series_num}, {year}, {year_origin}, {translators}, {publisher}, {isbn}, {lang}, {genre}, {version}), Regex Workbench, translitterointi ja ristiriitajono.
- Monitasoinen kansiolajittelu: Järjestä tuhansia kirjoja suoraan sisäkkäisiin kansioihin (esim. /{authors}/{series}/{title} ({year})).
- Suora metatieto- & kansistudio: Muokkaa tunnisteita ja vaihda kansikuvia suoraan FB2-, FB3-, EPUB-, KEPUB-, MOBI-, AZW3-, Markdown-, PDF- ja CBZ (ComicInfo.xml) -tiedostoissa.
- Offline OCR & avoimet luettelot: Tekstikerroksen poiminta, paikallinen OCR kansilehdistä ja haku avoimista luetteloista (SRU / OAI-PMH / Open Library).
- SHA-256 kaksoiskappalehaku & Roskakori (.BooKomXTrash): Etsi 100 % identtiset kopiot säilyttäen ≥ 1 kopion ryhmää kohden; siirrä .BooKomXTrash (.nomedia) -koriin ja palauta alkuperäiseen polkuun.
- 6 tilan offline-haku (14 kenttää): Normaali, Tarkka, Sumea, Samankaltaisuus, Semanttinen (40 kieltä) ja Hybridi.
- Sisäänrakennettu lukija, teemat, E-Ink & 40 kieltä: Lue StarDict/DSL-sanakirjoilla, TTS:llä & sarjakuvat/manga (Manga RTL, Webtoon); vaaleat, tummat, Green Metal ja 1-napautuksen E-Ink-teemat; 40 kieltä (ml. RTL) ja JSON-varmuuskopio.
- Muinainen pergamenttikäärö (6 tyyliä) & Lainauskanta: 3-kerroksinen käärö (myös Yö & E-Ink), korostushaku, pikamuokkaus, #tunnisteet, PNG/SVG-Lainauskortit & Luettelon ”Kirjanmerkit ja lainaukset” tarkalla hypyllä.

BooKomX:n ansiosta sinun ei tarvitse valita tehokkaan tiedostonhallinnan, tarkan luettelon ja mukavan lukijan välillä. Jokainen moduuli avautuu erikseen, muistaa kohtasi ja toimii täysin offline-tilassa.

### Vaihda moduulia tai avaa tietty kirja suoraan

Yläpalkki vaihtaa Tiedostojen, Luettelon ja Lukijan välillä kadottamatta kansiota tai sivua. Kirjan pikatoiminnot välittävät juuri valitun painoksen.

### Mukauta työkalupalkit, teemat ja E-Ink-tila

Siirrä harvoin tarvittavat painikkeet (⋮)-valikkoon tai piilota ne. Kaksitoista teemaa — mukana Green Metal ja E-Ink — pitävät kontrastin selkeänä.

> 💡 **Vinkki:** Painikeasettelu tallentuu erikseen jokaiselle moduulille.

### Yksi kuvake oletuksena, erilliset moduulikuvakkeet valinnaisina

Asennuksen jälkeen näkyy vain yksi siisti BooKomX-kuvake. Pitkällä painalluksella saat pikavalinnat Lukijaan ja Luetteloon, tai ota erilliset kuvakkeet käyttöön Asetukset → Teema.

### 20+ muotoa, offline-tietosuoja, AeBRen-kumppani ja tuki

BooKomX toimii 100 % offline ilman mainoksia, tiliä tai seurantaa yli 20 kirja- ja sarjakuvamuodossa DRM:ää kunnioittaen. Kevyeen nimeämiseen on ilmainen AeBRen.

**Näin toimit:**
1. Käytä offline EPUB, KEPUB, FB2/FB2.ZIP, FB3, MOBI, AZW/AZW3, KFX/AZW8, PDF, DjVu, CBZ/CBR/CB7/CBT/CBA, DOC/DOCX/ODT/RTF, HTML/MHTML, MD ja TXT -tiedostoja.
2. Varmuuskopioi mallit, RegEx ja asetukset JSON-muodossa.
3. Tuki sähköpostitse: gr8gr3y@gmail.com.

> 💡 **Vinkki:** Kaikki tiedostot, luettelo, muistiinpanot ja OCR pysyvät laitteellasi.

---

<a id="sec-files"></a>
## 2. Moduuli 1: Monipaneelinen tiedostonhallinta & eräjärjestely

Järjestä lataukset, SD-kortit ja arkistot useissa erillisissä paneeleissa. BooKomX näyttää aina esikatselun ennen yhdenkään tiedoston nimeämistä.

### Älykkäät nimeämismallit ja automaattinen lajittelu

Muuta sekavat tiedostonimet siistiksi kirjastoksi kirjojen metatietojen ja if()-ehtojen avulla.

> **Esimerkki:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")  →  Shelley M./Frankenstein [1818].epub

### Monipaneelinäkymä ja Eräkäsittelylista

Avaa 2–5 paneelia rinnakkain ja kerää kirjoja eri kansioista Erälistalle kopioimatta tiedostoja.

> 💡 **Vinkki:** Poistaminen Erälistalta poistaa vain linkin — tiedosto levyllä pysyy koskemattomana.

### Tarkat SHA-256-kaksoiskappaleet ja Roskakori

Löydä täysin identtiset kopiot vaarantamatta muita käännöksiä ja siirrä ylimääräiset turvallisesti Roskakoriin.

### Metatiedot, kannet, offline-OCR ja sidecar-tiedostot

Muokkaa kirjailijoita, sarjoja, genrejä ja kansia EPUB-, FB2-, MOBI-, AZW3-, KFX- ja PDF-tiedostoissa. Käytä skannattuihin kirjoihin offline-OCR:ää.

### Visuaalinen palikkamallieditori ja bibliografian poiminta

Rakenna nimeämiskaavoja vetämällä väripalikoita (14 tunnistetta, /, if(), Kumoa/Tee uudelleen, 240 tavun UTF-8-raja ja translitterointi) tai poimi tiedot suoraan nimiösivuilta.

**Näin toimit:**
1. Avaa Mallieditori, järjestä palikat ja tarkista live-esikatselu.
2. Avaa kirjan ominaisuuksista bibliografian poiminta PDF-, DjVu-, EPUB-, FB2-, MOBI-, AZW3-, KFX- tai MD-sivuilta.
3. Korosta tekstiä tai rajaa skannausalue offline-OCR:lle, hae Open Library / Crossref / Wikidata -luetteloista ja valitse ”Tallenna ja nimeä uudelleen”.

> **Esimerkki:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")

> 💡 **Vinkki:** Kaavatunnisteet ovat samat kaikilla 40 kielellä.

### RegEx-työpaja (Säännölliset lausekkeet)

Siivoa sivustomerkinnät, tuplavälit ja kirjainkoko sadoista tiedostoista: 4 kohdealuetta, 14 kirjamallia, Unicode (/u), kirjoitusjärjestelmät ja muokkaimet (\U, \L, \T, \A...\E).

**Näin toimit:**
1. Avaa Asetukset → RegEx-työpaja ja valitse kohdealue.
2. Valitse esiasetus tai luo oma sääntö.
3. Testaa tulos heti Ennen → Jälkeen -näkymässä.

> **Esimerkki:** Kaava: \s*\[(?:sample|raw)\]  →  poistetaan ennen mallia

> 💡 **Vinkki:** Metatietokentät-alue poistaa roskat ennen if()-ehtoja.

### Offline-haku 14 kentästä (6 tilaa + NLU) ja Tallennusvälineet

Hae 100 % offline 14 kentästä 6 tilassa (Perus, Tarkka, Sumea, Semanttinen BM25 40 kielellä, Samankaltaisuus, Hybridi) NLU-suodattimilla ja Tallennusvälineet-näkymällä.

**Näin toimit:**
1. Avaa Tarkennettu haku, valitse tila ja kentät ja tarkastele osumien %:a.
2. Lisää suodattimia hakuun: poissulut (-vampyyri), kieli (lang:fi), vuodet (1980-1995, >2015).
3. Paina Ylös juurikansiossa nähdäksesi sisäisen muistin, SD-kortit ja USB OTG -asemat.

> **Esimerkki:** scifi -vampyyri 1980-1995 lang:fi  →  offline-hakutulokset

> 💡 **Vinkki:** Sumea tila sietää kirjoitusvirheitä ilman internetiä.

### Sarjakuvat & Manga (CBZ, CBR, CB7, CBT, CBA)

Järjestä ja nimeä sarjakuva- ja mangakokoelmat eräajona kirjojen rinnalla sekä AeBRenissä että BooKomX:ssä. Metatiedot luetaan ComicInfo.xml-, MetronInfo.xml- ja ComicBookInfo-kentistä.

**Näin toimit:**
1. Lisää CBZ-, CBR- (RAR4/RAR5 vain luku -UnRAR), CB7- (7-Zip), CBT / CBT.GZ- (TAR) tai CBA-tiedostoja.
2. Tarkista Sarja, Numero, Nimi, Käsikirjoittaja/Piirtäjä, Kustantaja, Vuosi ja Kansi (FrontCover).
3. BooKomX tallentaa ComicInfo.xml:n suoraan .CBZ-arkistoon kuvia uudelleenpakkaamatta; CBR, CB7, CBT ja CBA ovat vain luku -tilassa.

> **Esimerkki:** {series}/{series} #{series_num} — {title} ({year}).{ext} → ”Sandman/Sandman #01 — Sleep of the Just (1989).cbz”

> 💡 **Vinkki:** Valitse .CBZ muokattaville tageille. Vanhat .CBA (ACE) tunnistetaan nimeämisessä; pakkaa uudelleen .CBZ:ksi lukemista varten.

### OPDS 1.2/2.0 -luettelot, verkkotallennus ja asetushaku 40 kielellä

Selaa OPDS-luetteloita, WebDAV/Calibre/LAN-jakoja ja suoria verkko-osoitteita Commanderista tai lukijan aloitushubista ja löydä mikä tahansa asetus hetkessä.

**Näin toimit:**
1. Avaa OPDS / Verkko -paneeli tai OPDS ja lähteet ja lisää OPDS 1.2/2.0, WebDAV tai suora URL.
2. Napauta Kopioi (tai Leikepöytä → paikallinen kansio → Liitä), valitse tiedostomuodot ja Tekijä/Sarja-alikansiot.
3. Kirjoita Asetusten hakuun hakusana (esim. ”marginaali”, ”E-Ink”, ”OPDS”) siirtyäksesi suoraan korostettuun valintaan.

> **Esimerkki:** Valitse 5 kirjaa OPDS-luettelosta, merkitse EPUB + FB2 ja luo Tekijä/Sarja-kansiot automaattisesti.

> 💡 **Vinkki:** OPDS-paneelit ovat turvallisuussyistä vain luku -tilassa; kopioidut kirjat indeksoidaan heti paikallisesti.

<details>
<summary><strong>Avaa esimerkki ehdollisesta if()-kaavasta</strong></summary>

Ehdolliset `if()`-lohkot jättävät tyhjät erottimet automaattisesti pois, jos kirjalla ei ole sarjaa:

```text
{authors} / if({series}, "{series} / {series_num} - ", "") + {title} ({year})
```

| Alkuperäinen nimi | Tulos |
| --- | --- |
| `download_book_0491_final.fb2.zip` | `Frank Herbert/Dune/01 - Dune (1965).fb2.zip` |
| `standalone_novel_scan_2021.epub` | `Andy Weir/Project Hail Mary (2021).epub` |
| `78231_asimov_foundation2.pdf` | `Isaac Asimov/Foundation/02 - Foundation and Empire (1952).pdf` |

</details>

<figure>
  <img src="./assets/screenshots/02-template-builder.webp" alt="02. Visuaalinen if()-kaavanrakentaja" />
  <figcaption><strong>02. Visuaalinen if()-kaavanrakentaja</strong> — Luo ehdollisia tiedostonimi- ja kansiomalleja reaaliaikaisella esikatselulla ilman turhia merkkejä.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/03-metadata-and-biblio.webp" alt="03. Metatietostudio & Offline-OCR" />
  <figcaption><strong>03. Metatietostudio & Offline-OCR</strong> — Muokkaa tunnisteita ja kansia suoraan tiedostossa, hae bibliografiaa tai käytä offline-OCR:ää.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/04-batch-preview.webp" alt="04. Turvallinen Ennen / Jälkeen -esikatselu" />
  <figcaption><strong>04. Turvallinen Ennen / Jälkeen -esikatselu</strong> — Tarkista jokainen uusi nimi ja polku ennen ajoa — interaktiivisella ristiriitajonolla.</figcaption>
</figure>

---

<a id="sec-catalog"></a>
## 3. Moduuli 2: Kirjastoluettelo & Knowledge Engine

Kansio mahtuu vain yhteen paikkaan. BooKomX Luettelo erottaa Teoksen sen käännöksistä, painoksista sekä painetuista ja digitaalisista kappaleista.

### Teokset, käännökset, painokset ja painetut kirjat

Kokoa alkuteos, käännökset, e-kirjat ja kirjahyllyn paperikirjat saman Teoskortin alle.

### Yksi henkilö, monta nimeä, kieltä ja roolia

Tallenna salanimet ja eri aakkostojen kirjoitusasut yhdelle Henkilökortille tarkkoine rooleineen (Kirjailija, Kääntäjä, Kuvittaja, Toimittaja).

> **Esimerkki:** Mary Shelley · Mary Wollstonecraft Godwin · Мэри Шелли → yksi kortti.

### Tyypitetyt suhteet, Graafi, Aikajana ja Maantiede

Kirjaa perhesiteet, kirjallisuuspiirit ja vaikutteet ja tutki kirjastoasi Graafina, Aikajanana tai Maantieteessä.

### Älykokoelmat, semanttiset muistiinpanot ja Kirjastotohtori

Tallenna dynaamisia suodattimia, seuraa takaisinlinkkejä (Backlinks) ja tarkista eheys Kirjastotohtorilla.

### Luettelon ”Kirjanmerkit ja lainaukset”, kaikki painokset ja terävät kannet

Kaikki kirjanmerkit ja lainaukset löytyvät lukijan 4. ”Lainaukset”-välilehdeltä sekä Luettelon ”Kirjanmerkit ja lainaukset” -osiosta. Kaikki painokset näkyvät, eikä pieniä kansia suurenneta sumeiksi.

**Näin toimit:**
1. Avaa Luettelo → Kirjanmerkit ja lainaukset hakeaksesi sanoilla, väreillä tai #tunnisteilla.
2. Vaihda Syöte- ja Kirjoittain-näkymän välillä ja vie Markdown-, HTML-, TXT- tai JSON-muotoon.
3. Napauta ”Avaa kirjassa” siirtyäksesi suoraan tarkkaan kohtaan.

<figure>
  <img src="./assets/screenshots/05-catalog-shelf.webp" alt="05. Kirjastoluettelo & Älyhyllyt" />
  <figcaption><strong>05. Kirjastoluettelo & Älyhyllyt</strong> — Yhdistä e-kirjat, sarjakuvat, käännökset, painokset ja paperikirjat yhteen paikalliseen luetteloon.</figcaption>
</figure>

---

<a id="sec-graph"></a>
## 4. Interaktiivinen Tietograafi käytännössä

### Villa Diodatin piiri ja silta tieteiskirjallisuuteen (1792–1912 · Geneve · Lontoo · Pariisi · Baltimore)

Myrskyisänä kesäkuuna 1816 — ”vuonna ilman kesää” — joukko nuoria ystäviä kokoontui kynttilänvaloon Villa Diodatiin Genevejärvelle ja haastoi toisensa kirjoittamaan kummitustarinoita. Yhdessä viikossa syntyivät Frankenstein ja Vampyyri, ja niistä lähti perhesiteiden, käännösten ja vaikutteiden verkko aina Draculaan, Charles Baudelaireen ja Jules Verneen saakka.

**Interaktiivinen kirjallisten yhteyksien graafi** — Napauta kirjailijaa nähdäksesi hänen yhteytensä, pääteoksensa, paikkansa ja roolinsa BooKomX:ssä.

```mermaid
graph LR
  godwin["W. Godwin & M. Wollstonecraft (1756–1836)"]
  mary["Mary Shelley (1797–1851)"]
  percy["Percy B. Shelley (1792–1822)"]
  byron["Lordi Byron (1788–1824)"]
  polidori["John Polidori (1795–1821)"]
  stoker["Bram Stoker (1847–1912)"]
  poe["Edgar Allan Poe (1809–1849)"]
  baudelaire["Ch. Baudelaire (1821–1867)"]
  verne["Jules Verne (1828–1905)"]
  godwin ---|"Vanhemmat"| mary
  mary ---|"Puoliso & toimittaja"| percy
  byron -->|"Villa Diodati, 1816"| mary
  byron -->|"Villa Diodati, 1816"| percy
  byron -->|"Lääkäri & innoitus"| polidori
  polidori -.->|"Draculan edelläkävijä"| stoker
  mary -.->|"Scifin jatkumo"| verne
  poe -->|"Käänsi ranskaksi"| baudelaire
  poe -.->|"Innoitti jatko-osan"| verne
```

| # | Suorat yhteydet | Avainteos | Paikka |
| --- | --- | --- | --- |
| 1 | **William Godwin & Mary Wollstonecraft** (1756–1836) — Filosofit · Vanhemmat | Naisten oikeuksien puolustus (1792) | Lontoo |
| 2 | **Mary Wollstonecraft Shelley** (1797–1851) — Kirjailija · Scifin pioneeri | Frankenstein (1818) | Geneve (Villa Diodati) · Lontoo |
| 3 | **Percy Bysshe Shelley** (1792–1822) — Runoilija · Puoliso · Toimittaja | Kahleista päästetty Prometheus (1820) | Geneve · Italia |
| 4 | **George Gordon, Lordi Byron** (1788–1824) — Runoilija · Villa Diodatin isäntä | Childe Haroldin pyhiinvaellus (1812–1818) | Geneve · Venetsia · Mesolóngi |
| 5 | **John William Polidori** (1795–1821) — Lääkäri · Kirjailija | Vampyyri (1819) | Geneve · Lontoo |
| 6 | **Abraham ”Bram” Stoker** (1847–1912) — Romaanikirjailija | Dracula (1897) | Dublin · Lontoo |
| 7 | **Edgar Allan Poe** (1809–1849) — Kirjailija · Runoilija · Kriitikko | Groteskeja ja arabeskeja (1840) | Baltimore · New York |
| 8 | **Charles Baudelaire** (1821–1867) — Runoilija · Poen kääntäjä | Pahan kukkia (1857) · Histoires extraordinaires (suom./käänn., 1856) | Pariisi |
| 9 | **Jules Gabriel Verne** (1828–1905) — Kirjailija · Seikkailuscifin isä | Sukelluslaivalla maapallon ympäri (1870) | Nantes · Pariisi · Amiens |

### Näin koko tämä hylly toimii BooKomX:ssä 4 vaiheessa

### 1. Siisti ladatut klassikot Tiedostonhallinnassa

Lisää EPUB-, FB2- ja PDF-tiedostot Erälistalle, poista tarkat SHA-256-kaksoiskappaleet ja nimeä yhdellä mallilla.

> **Esimerkki:** pg84-images.epub  →  Shelley M. - Frankenstein [1818].epub

### 2. Ryhmittele painokset ja yhdistä tekijät Luettelossa

Laita Poen alkuteos ja Baudelairen käännös saman Teoksen alle, lisää painettu Dracula ja luo graafin yhteydet.

### 3. Lue, lainaa ja linkitä maininnat Lukijassa

Avaa Frankenstein Seepia- tai E-Ink-teemassa, korosta Villa Diodati ja Lordi Byron ja linkitä Byronin korttiin.

### 4. Löydä yhteydet uudelleen kuukausien päästä

Lukiessasi Verneä tai Draculaa avaa Graafi tai Backlinks Mary Shelleyltä — lainaukset, käännökset ja kesä 1816 avautuvat heti offline-tilassa.

<figure>
  <img src="./assets/screenshots/06-knowledge-graph.webp" alt="06. Interaktiivinen Tietograafi" />
  <figcaption><strong>06. Interaktiivinen Tietograafi</strong> — Tutki visuaalisesti tekijöiden, teosten, kääntäjien, paikkojen ja aikakausien yhteyksiä.</figcaption>
</figure>

---

<a id="sec-reader"></a>
## 5. Moduuli 3: Sisäinen lukija, sarjakuvat & Sitaattikeskus

Lue EPUB, FB2/FB3, MOBI, AZW3, KFX, PDF, DjVu, DOCX, ODT, RTF, Markdown, TXT, HTML ja CBZ yhdessä sovelluksessa. Kirjanmerkit ja lainaukset pysyvät paikoillaan.

### Typografia, 12 teemaa ja 3×3 kosketusalueet

Säädä fontti, riviväli, marginaalit, PDF/DjVu-reunojen rajaus sekä 3×3-kosketusalueet.

> 💡 **Vinkki:** Lukijan teema on riippumaton pääsovelluksesta, ja painikkeiden mukautus seuraa automaattisesti sivun värejä.

### Muistiinpanotasot ja valmiit lähdeviitteet

Erottele omat huomiot, opiskelumuistiinpanot ja sanasto eri tasoihin ja vie viitteet APA-, MLA-, Chicago-, Markdown-, BibTeX- tai RIS-muodossa.

### Offline-sanakirjat (StarDict/DSL), käännös ja TTS

Hae sanoja paikallisista StarDict/ABBYY DSL -sanakirjoista ilman nettiä ja kuuntele kirjoja TTS-ääneenluvulla.

### Suora silta Luetteloon ja Tietograafiin

Valitse nimi tai kaupunki tekstistä ja avaa ”Entiteetti / Tieto” tarkastellaksesi korttia tai kiinnittääksesi semanttisen muistiinpanon tiedostoa muuttamatta.

### Sarjakuvien, Manga RTL:n ja Webtoonin luku

Avaa CBZ, CBR (virallinen vain luku -UnRAR), CB7 ja CBT/CBT.GZ lukulaitteessa sujuvalla zoomilla, luvuilla sekä Manga RTL- ja Webtoon-nauhatiloilla.

**Näin toimit:**
1. Jos ComicInfo.xml sisältää <Manga>YesAndRightToLeft</Manga>, oikealta vasemmalle -selaus käynnistyy automaattisesti.
2. Vaihda asetuksissa Sivut ↔ Webtoon-nauha tai valitse Auto / LTR / Manga RTL.
3. Ota aukeamanäkymässä käyttöön ”Kansi yksin”, jotta aukeamat kohdistuvat oikein.

> 💡 **Vinkki:** CBR-purku käyttää virallista vain luku -RARLAB UnRAR -kirjastoa (Asetukset → Avoimen lähdekoodin lisenssit).

### ”Muinainen pergamenttikäärö” -teema ja turvallinen Takaisin-ele

Muuta lukija 3-kerroksiseksi proseduraaliseksi pergamenttikääröksi 6 alateemalla: Klassinen pergamentti, Keskiaikainen käsikirjoitus, Vanha kartta, Yöpergamentti, Kultakoristeltu ja E-Ink-käärö.

**Näin toimit:**
1. Avaa Lukijan asetukset → Teema ja napauta ”Muinainen käärö” valitaksesi 6 alateemasta.
2. Vaihda päivä-, yöpergamentin tai E-Ink-tilan välillä milloin tahansa.
3. Kun asetukset, haku tai paneelit ovat auki, Takaisin-painike tai -ele sulkee ensin paneelin poistumatta kirjasta.

### Korostushaku, merkitysvärit, #tunnisteet ja Lainauskortit

Vaihda haku tilojen ”Koko teksti” ja ”Korostukset” välillä, napauta korostusta muokataksesi sitä heti, käytä #tunnisteita ja 5 väriä sekä luo Lainauskortteja (PNG/SVG).

**Näin toimit:**
1. Korosta kohta yhdellä 5 merkitysväristä ja lisää #tunnisteita muistiinpanoon.
2. Napauta korostusta sivulla vaihtaaksesi väriä, muokataksesi muistiinpanoa tai luodaksesi Lainauskortin.
3. Valitse haussa ”Korostukset” tai tallenna Lainauskortti PNG/SVG-muodossa.

### Välitön suoratoisto ja mukautuva taustan poisto (PDF, DjVu ja sarjakuvat)

Avaa satojen megatavujen PDF-, DjVu-, CBZ-, CBT- ja CB7-tiedostot millisekunneissa O(1)-suoratoistolla ja puhdista kellastuneet skannaukset hybridillä GPU/Worker-moottorilla.

**Näin toimit:**
1. Avaa mikä tahansa PDF, DjVu tai sarjakuva — sivut latautuvat tarpeen mukaan ilman RAM-muistin täyttymistä.
2. Käytä skaalauksen esivalintoja (Leveys, Korkeus, Sivu, 100 %) puhelimelle tai tabletille.
3. Valitse Taustan poisto (Pois, Pehmeä tai Tarkka), säädä kynnysarvoa ja valitse Auto, Nopea (GPU) tai Tarkka.
4. Tummissa teemoissa paperitausta sulautuu teemaan ja tumma teksti kääntyy automaattisesti vaaleaksi.

> **Esimerkki:** 180 Mt:n skannattu DjVu-oppikirja avaa 1. sivun heti; Pehmeä + Auto (GPU) poistaa harmaan kohinan Seepiassa ja Tummassa.

> 💡 **Vinkki:** Vanhoilla E-Ink-laitteilla suodatin poistetaan automaattisesti käytöstä terävän kontrastin ja nopean sivunkäännön vuoksi.

### Kirjasuunnittelu- ja GlyphArt-studio, Art Core 7.0 ja sisäänrakennettu .DOC

Luo 3D-alkukirjaimia ja sivukehyksiä Rust/WASM Art Core 7.0 -moottorilla, tuo paikallisia aakkospaketteja, aseta yhtenäiset prosenttimarginaalit ja lue .doc / .doc.zip -tiedostot offline-tilassa.

**Näin toimit:**
1. Avaa Kirjasuunnittelu- ja GlyphArt-studio lukijasta 3D-köynnöksiä, jalokivioptiikkaa ja 10 koristeroolia varten.
2. Valitse Klassinen SVG, 3D PBR tai Kausi (10 aihetta) ja jaa tyylejä BKA1/BKT1-tunnisteilla.
3. Tuo .alphabet.bookomx.zip-paketteja aakkoshallinnassa.
4. Säädä yhtenäiset prosenttimarginaalit (0–25 %) EPUB-, FB2-, DOC-, PDF-, DjVu- ja Pergamenttitiloihin.

> **Esimerkki:** Ota käyttöön Goottilainen + Lumi 40 % Art Core 7.0:ssa, kopioi BKA1-tunniste ja liitä se toisella tabletilla.

> 💡 **Vinkki:** Vanhat Microsoft Word .doc- ja .doc.zip-tiedostot avautuvat täysin offline-tilassa sisäänrakennetulla OLE2-jäsentimellä.

<figure>
  <img src="./assets/screenshots/07-reader-main.webp" alt="07. Sisäinen lukija & Muinainen pergamenttikäärö" />
  <figcaption><strong>07. Sisäinen lukija & Muinainen pergamenttikäärö</strong> — Lue EPUB-, FB2-, PDF-, DjVu-, sarjakuva- ja mangatiedostoja 12 teemalla (myös Pergamentti & E-Ink), sanakirjoilla ja TTS:llä.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/08-reader-quotes-hub.webp" alt="08. Kirjanmerkit, #tunnisteet & Sitaattikortit" />
  <figcaption><strong>08. Kirjanmerkit, #tunnisteet & Sitaattikortit</strong> — Hae korostuksia koko kirjastosta, luo PNG/SVG-sitaattikortteja ja hyppää heti takaisin sivulle.</figcaption>
</figure>

---

<a id="sec-formats"></a>
## 6. Tuetut formaatit (20+ kirja-, sarjakuva- & asiakirjatyyppiä)

<details>
<summary><strong>Avaa täydellinen formaattien yhteensopivuustaulukko</strong></summary>

| Formaatti | Luku & uudelleennimeäminen | Tunnisteiden & kannen muokkaus | Sisäinen lukija |
| --- | :---: | :---: | :---: |
| `EPUB 2 / 3, KEPUB` | Kyllä | Kyllä | Kyllä |
| `FB2, FB2.ZIP, FB3` | Kyllä | Kyllä | Kyllä |
| `MOBI, AZW, AZW3, AZW8 / KFX (unencrypted)` | Kyllä | Kyllä | Kyllä |
| `PDF` | Kyllä | Kyllä | Kyllä |
| `DjVu` | Kyllä | Vain luku | Kyllä |
| `CBZ (ComicInfo.xml)` | Kyllä | Kyllä | Kyllä |
| `CBR (official UnRAR), CB7, CBT, CBA` | Kyllä | Vain luku | Kyllä |
| `Markdown (.md, YAML Frontmatter)` | Kyllä | Kyllä | Kyllä |
| `TXT, RTF, HTML, DOC, DOCX, ODT` | Kyllä | Vain luku | Kyllä |
| `ZIP archives (*.zip)` | Kyllä | Kyllä | Kyllä |

</details>

---

<a id="sec-pricing"></a>
## 7. Läpinäkyvä lisensointi (Mainokseton)

- Ilmainen lataus & tutustuminen: Selaa kansioita, tarkastele kansia ja metatietoja, testaa nimeämisen esikatselua ja avaa kirjoja ulkoisissa lukijoissa maksutta.
- Avaa kaikki työkalut rajattomasti Google Play Billingillä:
- — Joustava tilaus (kuukausi tai vuosi, 3 päivän maksuton kokeilu — peruuta milloin tahansa), TAI
- — Kertamaksullinen elinikäinen lisenssi (Lifetime) ilman toistuvia maksuja.

### BooKomX v1.0.0

- Moniruutuhallinta (2–5 paneelia, välilehdet/jako, Tiedostot/Lista/Esikatselu) + Älykäs liittäminen.
- Tiivis palkki, lukija, sanakirjat, E-Ink, metatieto-/kansistudio ja paikallinen OCR.
- Sarjakuvat & manga (CBZ, CBR/UnRAR, CB7, CBT, CBA): ComicInfo.xml-tallennus, Manga RTL & Webtoon.
- SHA-256 kopiot, .BooKomXTrash & 40 kieltä (RTL).
- Muinainen käärö (6 tyyliä), korostushaku, #tunnisteet, PNG/SVG-Lainauskortit & Luettelon Lainaukset.

---

<a id="sec-roadmap"></a>
## 8. Tiekartta & tulevaisuuden suunnitelmat

BooKomX:ää kehitetään pitkäjänteisesti itsenäisenä offline-kirjastoalustana:

- Knowledge Engine -laajennukset: monipuolisemmat graafisuodattimet, aikajanat ja vienti.
- Lisää typografiatyylejä, Pergamenttikäärö-teemoja ja Art Core 3D -alkukirjaimia.
- OPDS-luetteloiden, verkkokansioiden ja varmuuskopioinnin parannukset.
- Vaiheittaiset YouTube-video-oppaat (Google Play -julkaisun jälkeen).
- Jatkuvat formaattijäsentimien ja 40 kielen käännösten parannukset.

---

<a id="sec-companion"></a>
## 9. Kevyt rinnakkaissovellus: AeBRen (Ilmainen)

Jos tarvitset vain kevyen, ilmaisen offline-eränimeäjän, käytä rinnakkaissovellusta **AeBRen** (`com.aebren.app`). Omat AeBRen-mallisi siirtyvät BooKomX:ään yhdellä napautuksella.

> **AeBRen (`com.aebren.app`, v1.0.3):** #Gr3y’s Advanced eBook ReNamer (AeBRen) on kevyt offline-tiedostonhallinta ja eränimeämistyökalu e-kirjoille. Se lukee kirjojen metatiedot ja rakentaa siistit tiedostonimet ehdollisilla if()-kaavoilla.

<details>
<summary><strong>Vertaa BooKomX (Lippulaiva) vs AeBRen (Ilmainen rinnakkaisversio)</strong></summary>

| Ominaisuus | BooKomX (Lippulaiva) | AeBRen (Ilmainen rinnakkaisversio) |
| --- | --- | --- |
| **Mainokset** | Ei mainoksia (3 päivän kokeilu tai kertamaksuinen elinikäinen lisenssi) | Ilmainen, huomaamaton Google AdMob |
| **Tiedostonhallinta** | Monipaneeli (2–5 paneelia), Vedä ja pudota, paikallinen Roskakori | Yksipaneelinen offline-hallinta |
| **Eränimeäminen** | Kaikki tunnisteet, RegEx-työpaja, omat kansiopuut | 6 perustunnistetta, if()-kaavat, tekijäkansiot |
| **Metatiedot, kannet & OCR** | Suora muokkaus tiedostoon, kansistudio, offline-OCR | Vain luku -katselu + käsin nimeäminen |
| **Luettelo & Tietograafi** | Teokset/Painokset/Henkilöt/Paikat/Aikajana/Graafi + Sitaatit | Ei sisälly |
| **Sisäinen lukija** | EPUB/FB2/PDF/DjVu/Sarjakuvat/Manga, Pergamentti, TTS, StarDict | Avaa kirjat ulkoisessa lukijassa |

</details>

---

<a id="sec-privacy"></a>
## 10. Tietosuoja, turvallisuus & DRM-käytäntö

- 100 % paikallinen. Toimii vain DRM-vapailla tiedostoilla eikä koskaan kierrä DRM-suojausta.

📄 [Lue täydellinen Tietosuojaseloste ja Käyttöehdot (EULA)](./TERMS_AND_PRIVACY.md)

---

<a id="sec-faq"></a>
## 11. Usein kysytyt kysymykset (FAQ) & tuki

<details open>
<summary><strong>Laajenna UKK-vastaukset</strong></summary>

**Tarvitseeko BooKomX internetiä tai tiliä?**  
Ei. Kaikki tiedostotoiminnot, nimeäminen, metatiedot, OCR, luettelo, Tietograafi ja lukeminen toimivat 100 % paikallisesti Androidilla.

**Poistaako tai murtaako BooKomX DRM-suojauksen?**  
Ei koskaan. DRM-suojatut tiedostot ohitetaan turvallisesti.

**Sopiiko BooKomX E-Ink-lukulaitteille ja tableteille?**  
Kyllä. Mukana on korkeakontrastisia E-Ink-teemoja ilman animaatioita sekä mukautuva 2–5 paneelin tablettinäkymä.

**Voinko tuoda mallini AeBRenistä BooKomX:ään?**  
Kyllä. BooKomX tuo tallennetut AeBRen-mallisi paikallisesti yhdellä napautuksella.

**Minne ilmoitan virheestä tai käännösehdotuksesta?**  
Lähetä sähköpostia suoraan osoitteeseen gr8gr3y@gmail.com.

</details>

**Tuki ja palaute:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

---

*Käännöshuomautus: pahoittelemme mahdollisia epätarkkuuksia — suomenkielinen lokalisointi on tehty konekäännöksellä (viralliset lokalisoinnit ovat ukraina, venäjä, amerikanenglanti ja intianenglanti).*
