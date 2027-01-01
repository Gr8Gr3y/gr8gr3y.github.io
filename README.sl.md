<!-- BOOKOMX_LANG_BAR_START -->
<p align="center"><a href="./README.md">English</a> &middot; <a href="./README.uk.md">Українська</a> &middot; <a href="./README.ru.md">Русский</a> &middot; <a href="./README.de.md">Deutsch</a> &middot; <a href="./README.es.md">Español</a> &middot; <a href="./README.fr.md">Français</a> &middot; <a href="./README.pt.md">Português</a> &middot; <a href="./README.it.md">Italiano</a> &middot; <a href="./README.pl.md">Polski</a> &middot; <a href="./README.ja.md">日本語</a> &middot; <a href="./README.zh-Hans.md">简体中文</a> &middot; <a href="./README.ko.md">한국어</a> &middot; <a href="./README.ar.md">العربية</a> &middot; <a href="./README.he.md">עברית</a> &middot; <a href="./LANGUAGES.md">🌐 Vseh 40 jezikov</a></p>
<!-- BOOKOMX_LANG_BAR_END -->

<div align="center">

# #Gr3y's BooKomX — Book Kommander eXtended

**Celovit zunanji ekosistem brez povezave za digitalne knjižnice na Androidu**  
**Večpanelni upravljalnik · Metapodatki in OCR · Katalog in Graf znanja · Vgrajeni bralnik**

*Brez oglasov · Brez računa · 20+ formatov knjig in stripov · 40 jezikov (tudi RTL) · E-Ink*

> **Status izdaje:** BooKomX (`com.bookomx.app`, v1.0.0) in lahki spremljevalec AeBRen (`com.aebren.app`, v1.0.3) sta zaključila testiranje in čakata na potrditev objave v Google Play.  
> **Podpora in povratne informacije:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

![01. Večpanelni upravljalnik datotek](./assets/screenshots/01-commander-dual-pane.webp)

</div>

---

## Kazalo vsebine

1. [Kaj je BooKomX in ključne zmogljivosti](#sec-overview)
2. [Modul 1: Večpanelni upravljalnik datotek in paketno urejanje](#sec-files)
3. [Modul 2: Knjižnični katalog in Knowledge Engine](#sec-catalog)
4. [Interaktivni Graf znanja na primeru](#sec-graph)
5. [Modul 3: Vgrajeni bralnik, stripi in Središče citatov](#sec-reader)
6. [Podprti formati (20+ vrst knjig, stripov in dokumentov)](#sec-formats)
7. [Pregledno licenciranje (Brez oglasov)](#sec-pricing)
8. [Načrt razvoja (Roadmap)](#sec-roadmap)
9. [Lahki spremljevalec: AeBRen (Brezplačno)](#sec-companion)
10. [Zasebnost, varnost in politika DRM](#sec-privacy)
11. [Pogosta vprašanja (FAQ) in podpora](#sec-faq)

---

<a id="sec-overview"></a>
## 1. Kaj je BooKomX in ključne zmogljivosti

**Prevzemite popoln 100 % nadzor brez povezave nad svojo digitalno knjižnico z #Gr3y’s BooKomX (Book Kommander eXtended) — namenskim upraviteljem e-knjig, večpanelnim commanderjem, orodjem za paketno preimenovanje in studiem metapodatkov za Android telefone, tablice in E-Ink bralnike.**

Zasnovan za velike zbirke v notranjem pomnilniku, na SD-karticah in USB OTG, BooKomX upravlja formate e-knjig (FB2, FB3, EPUB 2/3, KEPUB, MOBI, AZW/AZW3, nešifrirani AZW8/KFX, Markdown YAML, PDF, DjVu, stripi in manga (CBZ, CBR z UnRAR samo za branje, CB7, CBT, CBA) in *.zip arhive) lokalno — nič oglasov, brez sledenja, brez računov in brez oblaka.

### UPRAVLJANJE DATOTEK IN VEČPANELNI COMMANDER

- Večpanelni upravitelj na telefonu: Izbirajte med 2–5 drsnimi zavihki ALI nastavljivo delitvijo Zgoraj/Spodaj, s skupnim odložiščem in pametnim lepljenjem v katero koli ploščo ali Seznam.
- Dvopanelni tablični način: Neodvisno preklapljajte vsako ploščo med Datotekami (dve mapi druga ob drugi), Seznamom in Predogledom (vgrajen bralnik s celim zaslonom na dotik), z vlečenjem, pomnilniki in priljubljenimi.
- Kompaktna mobilna vrstica: Privzeto samo ikone (napisi opcijsko), zložljivo iskanje, namigi ob pridržanju na vsakem gumbu, Konzola dejanj na zahtevo in Cel zaslon.
- Paketno preimenovanje in formule if(): Razširjene oznake ({authors}, {title}, {series}, {series_num}, {year}, {year_origin}, {translators}, {publisher}, {isbn}, {lang}, {genre}, {version}), Regex Workbench, prečrkovanje in vrsta sporov.
- Večnivojsko razvrščanje map: Uredite tisoče knjig na mestu v vgnezdene mape (npr. /{authors}/{series}/{title} ({year})).
- Neposredni studio metapodatkov in naslovnic: Urejanje oznak in zamenjava naslovnic neposredno v FB2, FB3, EPUB, KEPUB, MOBI, AZW3, Markdown, PDF in CBZ (ComicInfo.xml).
- Lokalni OCR in odprti katalogi: Izvleček besedila, offline OCR naslovnic in iskanje v odprtih katalogih (SRU / OAI-PMH / Open Library).
- Točni dvojniki SHA-256 in lokalni Koš (.BooKomXTrash): Poiščite 100 % enake kopije z zaščito ≥ 1 kopije na skupino; brišite v .BooKomXTrash (.nomedia) z obnovitvijo na izvirno pot.
- 6-načinsko iskanje brez povezave (14 polj): Standardno, Natančno, Mehko, Podobnost, Semantično (40 jezikov) in Hibridno.
- Vgrajen bralnik, teme, E-Ink in 40 jezikov: Branje na celem zaslonu ali v Predogledu s slovarji StarDict/DSL, TTS ter stripi/manga (Manga RTL, Webtoon trak); svetle, temne, Green Metal in E-Ink teme; 40 jezikov (vklj. z RTL) in JSON varnostna kopija.
- Starodavni zvitek (6 slogov) in Baza citatov: 3-slojni proceduralni pergament (vklj. Nočni in E-Ink), iskanje po označbah, hitro urejanje, #oznake, Kartice citatov PNG/SVG in razdelek „Zaznamki in citati“ v Katalogu s skokom v knjigo.

Z BooKomX vam ni treba izbirati med zanesljivim upravljalnikom datotek, bogatim katalogom in prijetnim bralnikom. Vsak modul deluje samostojno, si zapomni vaše mesto in deluje povsem brez povezave.

### Preklapljajte module ali neposredno odprite knjigo

Zgornja vrstica preklaplja med Datotekami, Katalogom in Bralnikom brez izgube mape ali strani, kontekstni gumbi pa predajo točno izbrano izdajo.

### Prilagodite orodne vrstice, teme in E-Ink

Redkejše gumbe premaknite v meni (⋮) ali skrijte. Dvanajst tem vključno z Green Metal in E-Ink skrbi za čist kontrast.

> 💡 **Nasvet:** Razporeditev gumbov se shrani ločeno za vsak modul.

### Ena ikona privzeto, dodatne ikone modulov po želji

Po namestitvi vidite eno ikono BooKomX. Z dolgim pritiskom odprete bližnjici Bralnika in Kataloga ali pa v Nastavitve → Tema vklopite ločene ikone.

### 20+ formatov, zasebnost brez povezave, spremljevalec AeBRen in podpora

BooKomX deluje 100 % brez povezave brez oglasov, prijave in sledenja za 20+ formatov knjig in stripov ter spoštuje DRM. Za preprosto preimenovanje je tu brezplačni spremljevalec AeBRen.

**Postopek:**
1. Delajte brez povezave z EPUB, KEPUB, FB2/FB2.ZIP, FB3, MOBI, AZW/AZW3, KFX/AZW8, PDF, DjVu, CBZ/CBR/CB7/CBT/CBA, DOC/DOCX/ODT/RTF, HTML/MHTML, MD in TXT.
2. Izvozite in uvozite predloge, RegEx ter nastavitve v JSON.
3. Podpora po e-pošti: gr8gr3y@gmail.com.

> 💡 **Nasvet:** Vse datoteke, katalog, zapiski in OCR ostanejo izključno v vaši napravi.

---

<a id="sec-files"></a>
## 2. Modul 1: Večpanelni upravljalnik datotek in paketno urejanje

Uredite prenose, kartice SD in arhive v več neodvisnih ploščah. BooKomX pred preimenovanjem vedno prikaže natančen predogled.

### Pametne predloge in samodejno razvrščanje

Spremenite neurejena imena v pregledno knjižnico s pomočjo metapodatkov in pogojev if().

> **Primer:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")  →  Shelley M./Frankenstein [1818].epub

### Več plošč in Seznam paketne obdelave

Odprite 2–5 plošč in zbirajte knjige iz različnih map na Seznam brez kopiranja.

> 💡 **Nasvet:** Odstranitev s Seznama zbriše le povezavo — datoteka ostane nedotaknjena.

### Natančni dvojniki SHA-256 in Koš

Poiščite enake kopije brez tveganja za druge prevode in odvečne varno premaknite v Koš.

### Urejevalnik metapodatkov, naslovnic, OCR brez povezave in sidecar

Popravljajte avtorje, zbirke, žanre in naslovnice v EPUB, FB2, MOBI, AZW3, KFX in PDF ter uporabite OCR na skeniranih knjigah.

### Vizualni graditelj formul in zajem bibliografije

Sestavljajte formule z vlečenjem barvnih blokov (14 oznak, /, if(), Razveljavi/Ponovi, 240-bajtni UTF-8 limit in prečrkovanje) ali zajemite podatke neposredno z naslovnih strani.

**Postopek:**
1. Odprite Graditelj predlog, razporedite bloke in preverite predogled v živo.
2. V lastnostih knjige odprite zajem bibliografije za PDF, DjVu, EPUB, FB2, MOBI, AZW3, KFX ali MD.
3. Označite besedilo ali območje skena za OCR brez povezave, preverite v Open Library / Crossref / Wikidata in tapnite »Shrani in preimenuj«.

> **Primer:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")

> 💡 **Nasvet:** Oznake predlog so enake v vseh 40 jezikih.

### Delavnica RegEx (Regularni izrazi)

Očistite priponke spletnih mest, dvojne presledke in velikost črk v stotinah datotek: 4 obsegi, 14 knjižnih prednastavitev, Unicode (/u), svetovne pisave in modifikatorji (\U, \L, \T, \A...\E).

**Postopek:**
1. Odprite Nastavitve → Delavnica RegEx in izberite obseg.
2. Izberite prednastavitev ali sestavite lastno pravilo.
3. Preverite rezultat v živo na plošči Prej → Potem.

> **Primer:** Vzorec: \s*\[(?:sample|raw)\]  →  očiščeno pred predlogo

> 💡 **Nasvet:** Obseg »Polja metapodatkov« odstrani šum še pred pogoji if().

### Iskanje brez povezave v 14 poljih (6 načinov + NLU) in Shramba

Iščite 100 % brez povezave v 14 poljih v 6 načinih (Standardno, Natančno, Mehko, Semantično BM25 v 40 jezikih, Podobnost, Hibridno) z NLU filtri in zaslonom »Shramba«.

**Postopek:**
1. Odprite Napredno iskanje, izberite način in polja ter preverite % ujemanja.
2. Dodajte filtre v poizvedbo: izključitve (-vampir), jezik (lang:sl), leta (1980-1995, >2015).
3. V korenu pojdite Gor za notranji pomnilnik, SD kartice in USB OTG.

> **Primer:** znanstvena fantastika -vampir 1980-1995  →  rezultati brez povezave

> 💡 **Nasvet:** Mehki način odpusti zatipke brez interneta.

### Stripi in Manga (CBZ, CBR, CB7, CBT, CBA)

Urejajte in množično preimenujte zbirke stripov in mang skupaj s knjigami v aplikacijah AeBRen in BooKomX. Metapodatki se berejo iz ComicInfo.xml, MetronInfo.xml in komentarjev ComicBookInfo.

**Postopek:**
1. Dodajte datoteke CBZ, CBR (RAR4 in RAR5 prek UnRAR samo za branje), CB7 (7-Zip), CBT / CBT.GZ (TAR) ali CBA.
2. Preverite Serijo, Številko, Naslov, Avtorja/Risarja, Založnika, Leto in Naslovnico (FrontCover).
3. V BooKomX lahko ComicInfo.xml shranite neposredno v .CBZ brez ponovnega stiskanja slik; CBR, CB7, CBT in CBA so samo za branje.

> **Primer:** {series}/{series} #{series_num} — {title} ({year}).{ext} → »Sandman/Sandman #01 — Sleep of the Just (1989).cbz«

> 💡 **Nasvet:** Za urejanje oznak uporabite .CBZ. Starejše arhive .CBA (ACE) prepoznamo za preimenovanje; za branje jih prepakirajte v .CBZ.

### OPDS 1.2/2.0 katalogi, omrežna shramba in iskanje nastavitev v 40 jezikih

Brskajte po OPDS katalogih, WebDAV/Calibre/LAN in neposrednih URL-jih iz Commanderja ali središča bralnika ter takoj poiščite katerokoli nastavitev.

**Postopek:**
1. Odprite ploščo OPDS / Omrežje ali OPDS in viri ter dodajte OPDS 1.2/2.0, WebDAV ali URL.
2. Tapnite Kopiraj (ali Odložišče → lokalna mapa → Prilepi), izberite oblike in podmape Avtor/Serija.
3. V Nastavitvah vpišite ključno besedo (npr. »robovi«, »E-Ink«, »OPDS«) za takojšen skok na označeno možnost.

> **Primer:** Izberite 5 knjig iz OPDS, označite EPUB + FB2 in samodejno ustvarite mape Avtor/Serija.

> 💡 **Nasvet:** OPDS plošče so zaradi varnosti samo za branje; kopirane knjige se takoj indeksirajo lokalno.

<details>
<summary><strong>Odpri primer pogojne formule if()</strong></summary>

Pogojni bloki `if()` samodejno izpustijo prazna ločila, kadar knjiga ne pripada seriji:

```text
{authors} / if({series}, "{series} / {series_num} - ", "") + {title} ({year})
```

| Izvorno ime | Rezultat |
| --- | --- |
| `download_book_0491_final.fb2.zip` | `Frank Herbert/Dune/01 - Dune (1965).fb2.zip` |
| `standalone_novel_scan_2021.epub` | `Andy Weir/Project Hail Mary (2021).epub` |
| `78231_asimov_foundation2.pdf` | `Isaac Asimov/Foundation/02 - Foundation and Empire (1952).pdf` |

</details>

<figure>
  <img src="./assets/screenshots/02-template-builder.webp" alt="02. Vizualni graditelj formul if()" />
  <figcaption><strong>02. Vizualni graditelj formul if()</strong> — Sestavite pogojne predloge imen in map s predogledom v živo brez odvečnih znakov.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/03-metadata-and-biblio.webp" alt="03. Studio metapodatkov in offline OCR" />
  <figcaption><strong>03. Studio metapodatkov in offline OCR</strong> — Urejajte oznake in naslovnice neposredno v datoteki ali uporabite offline OCR.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/04-batch-preview.webp" alt="04. Predogled Prej / Potem in vrsta sporov" />
  <figcaption><strong>04. Predogled Prej / Potem in vrsta sporov</strong> — Preverite vsako novo ime in pot pred uporabo — brez tveganja prepisa.</figcaption>
</figure>

---

<a id="sec-catalog"></a>
## 3. Modul 2: Knjižnični katalog in Knowledge Engine

Mapa shrani knjigo le na enem mestu. Katalog BooKomX loči Delo od prevodov, izdaj in tiskanih ali digitalnih izvodov.

### Dela, prevodi, izdaje in tiskane knjige

Združite izvirnik, prevode, e-knjige in tiskane knjige s police pod eno kartico Dela.

### Ena oseba, več imen, jezikov in vlog

Shranite psevdonime in zapise v različnih pisavah na eni kartici Osebe z vlogami Avtor, Prevajalec, Ilustrator, Urednik.

> **Primer:** Mary Shelley · Mary Wollstonecraft Godwin · Мэри Шелли → ena kartica.

### Tipizirane povezave, Graf, Časovnica in Geografija

Beležite družinske vezi, literarne kroge in vplive ter jih raziskujte v Grafu, na Časovnici ali v Geografiji.

### Pametne zbirke, semantične opombe in Doktor knjižnice

Shranjujte dinamične filtre, sledite povratnim povezavam (Backlinks) in preverjajte katalog z Doktorjem knjižnice.

### Razdelek „Zaznamki in citati“ v katalogu, vse izdaje in ostre naslovnice

Vsi zaznamki in citati iz celotne knjižnice so zbrani v 4. zavihku „Citati“ bralnika in razdelku „Zaznamki in citati“ Kataloga. Prikazane so vse izdaje, majhne naslovnice pa ostanejo ostre.

**Postopek:**
1. Odprite Katalog → Zaznamki in citati za iskanje po besedah, barvah in #oznakah.
2. Preklapljajte med pogledom Vir / Po knjigah in izvozite v Markdown, HTML, TXT ali JSON.
3. Tapnite „Odpri v knjigi“ za neposreden skok na točen odlomek.

<figure>
  <img src="./assets/screenshots/05-catalog-shelf.webp" alt="05. Knjižnični katalog in pametne police" />
  <figcaption><strong>05. Knjižnični katalog in pametne police</strong> — Združite e-knjige, stripe, prevode, izdaje in tiskane knjige v enem lokalnem katalogu.</figcaption>
</figure>

---

<a id="sec-graph"></a>
## 4. Interaktivni Graf znanja na primeru

### Krog iz Vile Diodati in most do znanstvene fantastike (1792–1912 · Ženeva · London · Pariz · Baltimore)

V viharnem juniju 1816 — »Letu brez poletja« — so se mladi prijatelji ob svečah zbrali v Vili Diodati ob Ženevskem jezeru in se pomerili v pisanju zgodb o duhovih. V enem tednu sta nastala Frankenstein in Vampir, ki sta sprožila mrežo družinskih vezi, prevodov in vplivov vse do Drakule, Charlesa Baudelaira in Julesa Verna.

**Interaktivni graf literarnih povezav** — Tapnite katerega koli pisatelja za prikaz povezav, glavnega dela, kraja in vloge v BooKomX.

```mermaid
graph LR
  godwin["W. Godwin in M. Wollstonecraft (1756–1836)"]
  mary["Mary Shelley (1797–1851)"]
  percy["Percy B. Shelley (1792–1822)"]
  byron["Lord Byron (1788–1824)"]
  polidori["John Polidori (1795–1821)"]
  stoker["Bram Stoker (1847–1912)"]
  poe["Edgar Allan Poe (1809–1849)"]
  baudelaire["Ch. Baudelaire (1821–1867)"]
  verne["Jules Verne (1828–1905)"]
  godwin ---|"Starša"| mary
  mary ---|"Mož in urednik"| percy
  byron -->|"Vila Diodati, 1816"| mary
  byron -->|"Vila Diodati, 1816"| percy
  byron -->|"Zdravnik in navdih"| polidori
  polidori -.->|"Predhodnik Drakule"| stoker
  mary -.->|"Linija znanstvene fantastike"| verne
  poe -->|"Prevedel v francoščino"| baudelaire
  poe -.->|"Navdihnil nadaljevanje"| verne
```

| # | Neposredne povezave | Ključno delo | Kraj |
| --- | --- | --- | --- |
| 1 | **William Godwin in Mary Wollstonecraft** (1756–1836) — Filozofa · Starša | Zagovor pravic žensk (1792) | London |
| 2 | **Mary Wollstonecraft Shelley** (1797–1851) — Pisateljica · Pionirka ZF | Frankenstein (1818) | Ženeva (Vila Diodati) · London |
| 3 | **Percy Bysshe Shelley** (1792–1822) — Pesnik · Mož · Urednik | Osvobojeni Prometej (1820) | Ženeva · Italija |
| 4 | **George Gordon, Lord Byron** (1788–1824) — Pesnik · Gostitelj Vile Diodati | Romanje grofiča Harolda (1812–1818) | Ženeva · Benetke · Misolongi |
| 5 | **John William Polidori** (1795–1821) — Zdravnik · Pisatelj | Vampir (1819) | Ženeva · London |
| 6 | **Abraham »Bram« Stoker** (1847–1912) — Romanopisec | Drakula (1897) | Dublin · London |
| 7 | **Edgar Allan Poe** (1809–1849) — Pisatelj · Pesnik · Kritik | Groteske in arabeske (1840) | Baltimore · New York |
| 8 | **Charles Baudelaire** (1821–1867) — Pesnik · Prevajalec Poeja | Rože zla (1857) · Histoires extraordinaires (prev., 1856) | Pariz |
| 9 | **Jules Gabriel Verne** (1828–1905) — Pisatelj · Oče pustolovske ZF | Dvajset tisoč milj pod morjem (1870) | Nantes · Pariz · Amiens |

### Kako celotna polica deluje v BooKomX v 4 korakih

### 1. Uredite prenesene klasike v Upravljalniku datotek

Dodajte EPUB, FB2 in PDF na Seznam paketne obdelave, odstranite SHA-256 dvojnike in preimenujte z eno predlogo.

> **Primer:** pg84-images.epub  →  Shelley M. - Frankenstein [1818].epub

### 2. Združite izdaje in povežite avtorje v Katalogu

Postavite Poejev izvirnik in Baudelairov prevod pod isto Delo, dodajte tiskanega Drakulo in vnesite povezave iz grafa.

### 3. Berite, citirajte in povežite omembe v Bralniku

Odprite Frankensteina v temi Sepija ali E-Ink, označite Vilo Diodati in Lorda Byrona ter povežite z Byronovo kartico.

### 4. Ponovno odkrijte povezave mesece pozneje

Med branjem Verna ali Drakule odprite Graf ali Povratne povezave pri Mary Shelley — citati, prevodi in leto 1816 so takoj na voljo brez povezave.

<figure>
  <img src="./assets/screenshots/06-knowledge-graph.webp" alt="06. Interaktivni Graf znanja" />
  <figcaption><strong>06. Interaktivni Graf znanja</strong> — Vizualno raziščite povezave med avtorji, deli, prevajalci, kraji in obdobji.</figcaption>
</figure>

---

<a id="sec-reader"></a>
## 5. Modul 3: Vgrajeni bralnik, stripi in Središče citatov

Berite EPUB, FB2/FB3, MOBI, AZW3, KFX, PDF, DjVu, DOCX, ODT, RTF, Markdown, TXT, HTML in CBZ na enem mestu. Zaznamki in citati ostanejo natančno zasidrani.

### Tipografija, 12 tem in 3×3 območja dotika

Prilagodite pisavo, razmik, robove, obrezovanje robov PDF/DjVu in mrežo 3×3.

> 💡 **Nasvet:** Tema Bralnika je neodvisna, prilagoditev gumbov pa samodejno sledi paleti aktivne strani.

### Sloji zapiskov in pripravljeni citati

Ločite osebne zapiske, študijske opombe in besedišče po slojih ter izvozite citate v APA, MLA, Chicago, Markdown, BibTeX ali RIS.

### Slovarji brez povezave (StarDict/DSL), prevod in TTS

Iščite besede v lokalnih slovarjih StarDict/ABBYY DSL brez interneta in poslušajte knjige z glasovnim branjem TTS.

### Neposreden most do Kataloga in Grafa znanja

Označite ime pisatelja ali kraja med branjem in prek »Entiteta / Znanje« odprite kartico ali pripnite semantično opombo brez spreminjanja datoteke.

### Branje stripov, Mange RTL in Webtoonov

Odpirajte CBZ, CBR (uradni UnRAR samo za branje), CB7 in CBT/CBT.GZ v bralniku BooKomX z gladko povečavo, poglavji ter načinoma Manga RTL in Webtoon trak.

**Postopek:**
1. Ob <Manga>YesAndRightToLeft</Manga> v ComicInfo.xml se branje od desne proti levi vklopi samodejno.
2. V nastavitvah preklapljajte med Stranmi in neprekinjenim Webtoon trakom ter smerjo Samod. / LTR / Manga RTL.
3. Vklopite dvostranski prikaz z »Naslovnica sama« za pravilno poravnavo dvojnih strani.

> 💡 **Nasvet:** Razpakiranje CBR uporablja uradno knjižnico RARLAB UnRAR samo za branje (Nastavitve → Odprtokodne licence).

### Tema „Starodavni zvitek“ in varna gesta Nazaj

Spremenite bralnik v proceduralni pergamentni zvitek v 3 slojih s 6 podtemami: Klasični pergament, Srednjeveški rokopis, Stari zemljevid, Nočni pergament, Iluminirano zlato in E-Ink zvitek.

**Postopek:**
1. Odprite Nastavitve bralnika → Tema in tapnite „Starodavni zvitek“ za izbiro 6 podtem.
2. Preklapljajte med dnevnim, nočnim pergamentom in načinom E-Ink.
3. Ko so odprte nastavitve ali predali, gumb ali gesta Nazaj najprej zapre ploščo namesto izhoda iz knjige.

### Iskanje po označbah, pomenske barve, #oznake in Kartice citatov

Preklapljajte iskanje med „Celotno besedilo“ in „Označbe“, tapnite označeno mesto za hitro urejanje, dodajte #oznake in 5 pomenskih barv ter ustvarite Kartice citatov (PNG/SVG).

**Postopek:**
1. Označite besedilo z eno od 5 barv in v opombo dodajte #oznake.
2. Tapnite označbo na strani za spremembo barve, urejanje ali izdelavo Kartice citata.
3. V iskanju izberite „Označbe“ ali izvozite Kartico citata v PNG/SVG.

### Takojšnje pretakanje in prilagodljivo odstranjevanje ozadja (PDF, DjVu in stripi)

Odpirajte velike datoteke PDF, DjVu, CBZ, CBT in CB7 v milisekundah s pretakanjem O(1) na canvas ter čistite porumenele skene s hibridnim pogonom GPU/Worker.

**Postopek:**
1. Odprite katerikoli PDF, DjVu ali strip — strani se nalagajo sproti brez zapolnitve RAM-a.
2. Uporabite prednastavitve povečave (Širina, Višina, Stran, 100 %).
3. V Odstranjevanju ozadja izberite Izklopljeno, Mehko ali Strogo, prilagodite prag in način (Samodejno, Hiter GPU, Natančen).
4. V temnih temah se ozadje papirja zlije s temo, temno besedilo pa se samodejno invertira.

> **Primer:** 180 MB skeniran učbenik DjVu takoj odpre 1. stran; Mehko + Samodejno (GPU) odstrani siv šum v Sepiji ali Temni temi.

> 💡 **Nasvet:** Na starejših E-Ink napravah je filter privzeto izklopljen za oster kontrast in hitro listanje.

### Studio oblikovanja in začetnic, Art Core 7.0 ter izvorni .DOC

Ustvarjajte 3D začetnice in okvire strani z Rust/WASM Art Core 7.0, uvozite lokalne abecedne pakete, nastavite enotne odstotne robove in berite .doc / .doc.zip brez povezave.

**Postopek:**
1. Odprite Studio oblikovanja in GlyphArt v bralniku za 3D ovitek, dragulje in 10 vlog okrasja.
2. Izberite Klasični SVG, 3D PBR ali Sezonski (10 motivov) in delite sloge z žetoni BKA1/BKT1.
3. Uvozite pakete .alphabet.bookomx.zip v upravitelju abeced.
4. Nastavite enotne odstotne robove (0–25 %) za EPUB, FB2, DOC, PDF, DjVu in Pergament.

> **Primer:** Vklopite Gotiko + Sneg 40 % v Art Core 7.0, kopirajte žeton BKA1 in ga uporabite na drugi tablici.

> 💡 **Nasvet:** Starejše Word .doc in .doc.zip datoteke se odpirajo popolnoma brez povezave z vgrajenim razčlenjevalnikom OLE2.

<figure>
  <img src="./assets/screenshots/07-reader-main.webp" alt="07. Vgrajeni bralnik in Starodavni zvitek" />
  <figcaption><strong>07. Vgrajeni bralnik in Starodavni zvitek</strong> — Berite EPUB, FB2, PDF, DjVu, stripe in mango z 12 temami (vklj. Zvitek in E-Ink), slovarji in TTS.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/08-reader-quotes-hub.webp" alt="08. Zaznamki, #oznake in Kartice citatov" />
  <figcaption><strong>08. Zaznamki, #oznake in Kartice citatov</strong> — Iščite poudarke po vsej knjižnici, ustvarjajte PNG/SVG kartice in skočite nazaj na stran z enim dotikom.</figcaption>
</figure>

---

<a id="sec-formats"></a>
## 6. Podprti formati (20+ vrst knjig, stripov in dokumentov)

<details>
<summary><strong>Odpri celotno tabelo združljivosti formatov</strong></summary>

| Format | Branje in preimenovanje | Urejanje oznak in naslovnice | Vgrajeni bralnik |
| --- | :---: | :---: | :---: |
| `EPUB 2 / 3, KEPUB` | Da | Da | Da |
| `FB2, FB2.ZIP, FB3` | Da | Da | Da |
| `MOBI, AZW, AZW3, AZW8 / KFX (unencrypted)` | Da | Da | Da |
| `PDF` | Da | Da | Da |
| `DjVu` | Da | Samo za branje | Da |
| `CBZ (ComicInfo.xml)` | Da | Da | Da |
| `CBR (official UnRAR), CB7, CBT, CBA` | Da | Samo za branje | Da |
| `Markdown (.md, YAML Frontmatter)` | Da | Da | Da |
| `TXT, RTF, HTML, DOC, DOCX, ODT` | Da | Samo za branje | Da |
| `ZIP archives (*.zip)` | Da | Da | Da |

</details>

---

<a id="sec-pricing"></a>
## 7. Pregledno licenciranje (Brez oglasov)

- Brezplačen prenos in ogled: Brskajte po mapah, pregledujte naslovnice in metapodatke, testirajte predoglede preimenovanja in odpirajte knjige v zunanjih bralnikih brezplačno.
- Odklenite neomejen dostop prek Google Play Billing:
- — Prilagodljiva naročnina (mesečna ali letna s 3-dnevnim brezplačnim preizkusom — preklic kadar koli), ALI
- — Enkratna doživljenjska licenca (Lifetime) brez ponavljajočih stroškov.

### BooKomX v1.0.0

- Večpanelni upravitelj (2–5 plošč, zavihki/delitev, Datoteke/Seznam/Predogled) + pametno lepljenje.
- Kompaktna vrstica, bralnik, slovarji, E-Ink, urejanje oznak/naslovnic in offline OCR.
- Stripi in manga (CBZ, CBR/UnRAR, CB7, CBT, CBA): zapis ComicInfo.xml, Manga RTL in Webtoon.
- Dvojniki SHA-256, .BooKomXTrash in 40 jezikov (RTL).
- Starodavni zvitek (6 slogov), iskanje označb, #oznake, Kartice citatov PNG/SVG in Citati v Katalogu.

---

<a id="sec-roadmap"></a>
## 8. Načrt razvoja (Roadmap)

BooKomX se dolgoročno razvija kot neodvisna platforma brez povezave za osebne knjižnice:

- Širitev Knowledge Engine: bogatejši filtri Grafa, časovnice in izvoz.
- Dodatni tipografski slogi, Starodavni zvitek in paketi 3D inicialk Art Core.
- Izboljšave katalogov OPDS, omrežnih map in varnostnih kopij.
- Video vodiči po korakih na YouTubu (po objavi v Google Play).
- Stalne izboljšave razčlenjevalnikov formatov in prevodov v 40 jezikov.

---

<a id="sec-companion"></a>
## 9. Lahki spremljevalec: AeBRen (Brezplačno)

Če potrebujete le lahek brezplačen program za hitro paketno preimenovanje, uporabite **AeBRen** (`com.aebren.app`). Predloge iz AeBRena se v BooKomX prenesejo z enim dotikom.

> **AeBRen (`com.aebren.app`, v1.0.3):** #Gr3y’s Advanced eBook ReNamer (AeBRen) je lahek upravitelj datotek brez povezave in orodje za paketno preimenovanje e-knjig. Prebere notranje metapodatke in zgradi čista imena s pogojnimi formulami if().

<details>
<summary><strong>Primerjaj BooKomX (Glavna) vs AeBRen (Brezplačni spremljevalec)</strong></summary>

| Funkcija | BooKomX (Glavna) | AeBRen (Brezplačni spremljevalec) |
| --- | --- | --- |
| **Oglasi** | Brez oglasov (3-dnevni preizkus ali enkratna doživljenjska licenca) | Brezplačno z nemotečimi oglasi AdMob |
| **Upravljalnik datotek** | Večpanelni (2–5 panelov), Drag & Drop, lokalni Koš | Enopanelni upravljalnik brez povezave |
| **Paketno preimenovanje** | Vse oznake, delavnica RegEx, drevesa map | 6 osnovnih oznak, formule if(), mape avtorjev |
| **Metapodatki, naslovnice in OCR** | Neposredno urejanje v datoteki, studio naslovnic, offline OCR | Samo branje + ročno preimenovanje |
| **Katalog in Graf** | Dela/Izdaje/Osebe/Kraji/Časovnica/Graf + Citati | Ni vključeno |
| **Vgrajeni bralnik** | EPUB/FB2/PDF/DjVu/Stripi/Manga, Zvitek, TTS, StarDict | Odpira knjige v zunanjih bralnikih |

</details>

---

<a id="sec-privacy"></a>
## 10. Zasebnost, varnost in politika DRM

- 100 % lokalno. Deluje izključno z datotekami brez DRM in nikoli ne odstranjuje DRM zaščite.

📄 [Preberi celotno Politiko zasebnosti in Pogoje uporabe (EULA)](./TERMS_AND_PRIVACY.md)

---

<a id="sec-faq"></a>
## 11. Pogosta vprašanja (FAQ) in podpora

<details open>
<summary><strong>Razširi odgovore FAQ</strong></summary>

**Ali BooKomX potrebuje internet ali račun?**  
Ne. Vse operacije z datotekami, preimenovanje, metapodatki, OCR, katalog, Graf in branje potekajo 100 % lokalno na Androidu.

**Ali BooKomX odstranjuje zaščito DRM?**  
Nikoli. Datoteke z zaščito DRM se varno preskočijo.

**Ali je BooKomX primeren za bralnike E-Ink in tablice?**  
Da. Ponuja kontrastne teme E-Ink brez animacij in prilagodljiv prikaz 2–5 panelov za tablice.

**Ali lahko prenesem predloge iz AeBRena v BooKomX?**  
Da. BooKomX lokalno uvozi shranjene predloge iz AeBRena z enim dotikom.

**Kam lahko sporočim napako ali predlog prevoda?**  
Pišite neposredno razvijalcu na gr8gr3y@gmail.com.

</details>

**Podpora in povratne informacije:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

---

*Opomba glede prevoda: opravičujemo se za morebitne netočnosti — slovenska lokalizacija je bila ustvarjena s strojnim prevajanjem (uradne lokalizacije so ukrajinščina, ruščina, angleščina ZDA in angleščina Indija).*
