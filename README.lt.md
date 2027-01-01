<!-- BOOKOMX_LANG_BAR_START -->
<p align="center"><a href="./README.md">English</a> &middot; <a href="./README.uk.md">Українська</a> &middot; <a href="./README.ru.md">Русский</a> &middot; <a href="./README.de.md">Deutsch</a> &middot; <a href="./README.es.md">Español</a> &middot; <a href="./README.fr.md">Français</a> &middot; <a href="./README.pt.md">Português</a> &middot; <a href="./README.it.md">Italiano</a> &middot; <a href="./README.pl.md">Polski</a> &middot; <a href="./README.ja.md">日本語</a> &middot; <a href="./README.zh-Hans.md">简体中文</a> &middot; <a href="./README.ko.md">한국어</a> &middot; <a href="./README.ar.md">العربية</a> &middot; <a href="./README.he.md">עברית</a> &middot; <a href="./LANGUAGES.md">🌐 Visos 40 kalbų</a></p>
<!-- BOOKOMX_LANG_BAR_END -->

<div align="center">

# #Gr3y's BooKomX — Book Kommander eXtended

**Visapusiška neprisijungus veikianti skaitmeninių bibliotekų ekosistema „Android“**  
**Daugiaskydis failų tvarkytuvas · Metaduomenys ir OCR · Katalogas ir Žinių grafas · Skaityklė**

*Be reklamų · Be paskyrų · 20+ knygų ir komiksų formatų · 40 kalbų (įsk. RTL) · E-Ink*

> **Išleidimo būsena:** „BooKomX“ (`com.bookomx.app`, v1.0.0) ir lengvas palydovas „AeBRen“ (`com.aebren.app`, v1.0.3) baigė testavimą ir laukia publikavimo patvirtinimo „Google Play“.  
> **Pagalba ir atsiliepimai:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

![01. Daugiaskydis failų tvarkytuvas](./assets/screenshots/01-commander-dual-pane.webp)

</div>

---

## Turinys

1. [Kas yra „BooKomX“ ir pagrindinės galimybės](#sec-overview)
2. [1 modulis: Daugiaskydis failų tvarkytuvas ir paketinis tvarkymas](#sec-files)
3. [2 modulis: Bibliotekos katalogas ir „Knowledge Engine“](#sec-catalog)
4. [Interaktyvus Žinių grafas pavyzdyje](#sec-graph)
5. [3 modulis: Integruota skaityklė, komiksai ir Citatų centras](#sec-reader)
6. [Palaikomi formatai (20+ knygų, komiksų ir dokumentų tipų)](#sec-formats)
7. [Skaidrus licencijavimas (Be reklamų)](#sec-pricing)
8. [Plėtros planas (Roadmap)](#sec-roadmap)
9. [Lengvas palydovas: „AeBRen“ (Nemokama)](#sec-companion)
10. [Privatumas, saugumas ir DRM politika](#sec-privacy)
11. [Dažniausi klausimai (DUK) ir pagalba](#sec-faq)

---

<a id="sec-overview"></a>
## 1. Kas yra „BooKomX“ ir pagrindinės galimybės

**Visiškai, 100 % neprisijungus valdykite savo skaitmeninę biblioteką su #Gr3y’s BooKomX (Book Kommander eXtended) — specialia el. knygų failų tvarkykle, daugiaskydžiu komanderiu, masiniu pervadintoju ir metaduomenų studija Android telefonams, planšetėms ir E-Ink skaityklėms.**

Sukurtas didelėms kolekcijoms vidinėje atmintyje, SD kortelėse ir USB OTG, BooKomX tvarko el. knygų formatus (FB2, FB3, EPUB 2/3, KEPUB, MOBI, AZW/AZW3, nešifruoti AZW8/KFX, Markdown YAML, PDF, DjVu, komiksai ir manga (CBZ, CBR per read-only UnRAR, CB7, CBT, CBA) ir *.zip archyvai) lokaliai — nulis reklamų, jokio sekimo, jokių paskyrų ir jokio debesies.

### FAILŲ VALDYMAS IR DAUGIASKYDIS KOMANDERIS

- Daugiaskydis valdymas telefone: Rinkitės 2–5 braukiamas korteles ARBA reguliuojamą Viršus/Apačia padalijimą su bendra iškarpine ir išmaniuoju įklijavimu į bet kurį skydelį ar Sąrašą.
- 2 skydelių planšetės režimas: Kiekvieną skydelį perjunkite tarp Failų (du aplankai šalia), Sąrašo ir Peržiūros (integruota skaityklė su visu ekranu vienu bakstelėjimu), plius vilkimas, laikmenos ir mėgstami.
- Kompaktiška mobilioji juosta: Numatytai tik piktogramos (užrašai pasirinktinai), sutraukiama paieška, patarimai palaikius ant kiekvieno mygtuko, Veiksmų konsolė ir Visas ekranas.
- Masinis pervadinimas ir if() formulės: Išplėstinės žymės ({authors}, {title}, {series}, {series_num}, {year}, {year_origin}, {translators}, {publisher}, {isbn}, {lang}, {genre}, {version}), Regex Workbench, transliteracija ir konfliktų eilė.
- Daugiapakopis aplankų rūšiavimas: Tvarkykite tūkstančius knygų vietoje į įdėtus aplankus (pvz. /{authors}/{series}/{title} ({year})).
- Tiesioginė metaduomenų ir viršelių studija: Redaguokite žymes ir keiskite viršelius tiesiai FB2, FB3, EPUB, KEPUB, MOBI, AZW3, Markdown, PDF ir CBZ (ComicInfo.xml) failuose.
- Vietinis OCR ir atviri katalogai: Teksto išgavimas, offline OCR antraštiniams puslapiams ir paieška atviruose kataloguose (SRU / OAI-PMH / Open Library).
- SHA-256 dublikatai ir vietinė Šiukšlinė (.BooKomXTrash): Raskite 100 % vienodas kopijas išsaugant ≥ 1 kopiją grupėje; šalinkite į .BooKomXTrash (.nomedia) su tiksliu atkūrimu.
- 6 režimų paieška be interneto (14 laukų): Standartinė, Tiksli, Apytikslė, Panašumo, Semantinė (40 kalbų) ir Hibridinė.
- Integruota skaityklė, temos, E-Ink ir 40 kalbų: Skaitykite su StarDict/DSL žodynais, TTS ir komiksai/manga (Manga RTL, Webtoon); šviesios, tamsios, Green Metal ir E-Ink temos; 40 kalbų (įsk. RTL) ir JSON kopija.
- Senovinis ritinys (6 stiliai) ir Citatų bazė: 3 sluoksnių procedūrinis pergamentas (įsk. Naktinį ir E-Ink), paieška paryškinimuose, greitas redagavimas, #žymos, PNG/SVG Citatų kortelės ir Katalogo „Žymės ir citatos“ su šuoliu į knygą.

Su BooKomX nereikia rinktis tarp patikimos failų tvarkyklės, išsamaus katalogo ir patogios skaityklės. Kiekvienas modulis veikia savarankiškai, prisimena jūsų vietą ir dirba visiškai neprisijungus.

### Perjunkite modulius arba atverkite knygą tiesiogiai

Viršutinė juosta perjungia Failus, Katalogą ir Skaityklę neprarandant aplanko ar puslapio, o knygos veiksmai perduoda tiksliai pasirinktą leidimą.

### Pritaikykite įrankių juostas, temas ir E-Ink

Rečiau naudojamus mygtukus perkelkite į meniu (⋮) arba paslėpkite. Dvylika temų, įskaitant Green Metal ir E-Ink, užtikrina aiškų kontrastą.

> 💡 **Patarimas:** Mygtukų išdėstymas saugomas atskirai kiekvienam moduliui.

### Viena piktograma pagal numatymą, papildomos — jūsų pasirinkimu

Įdiegus matoma viena BooKomX piktograma. Palaikykite ją norėdami pasiekti Skaityklės ir Katalogo nuorodas, arba įjunkite atskiras piktogramas Nustatymai → Tema.

### 20+ formatų, privatumas be interneto, palydovas AeBRen ir pagalba

BooKomX veikia 100 % be interneto, reklamų, registracijos ir sekimo su 20+ knygų bei komiksų formatų ir gerbia DRM. Paprastam pervadinimui yra nemokamas palydovas AeBRen.

**Kaip atlikti:**
1. Dirbkite neprisijungę su EPUB, KEPUB, FB2/FB2.ZIP, FB3, MOBI, AZW/AZW3, KFX/AZW8, PDF, DjVu, CBZ/CBR/CB7/CBT/CBA, DOC/DOCX/ODT/RTF, HTML/MHTML, MD ir TXT.
2. Kurkite šablonų, RegEx ir nustatymų JSON atsarginę kopiją.
3. Pagalba el. paštu: gr8gr3y@gmail.com.

> 💡 **Patarimas:** Visi failai, katalogas, užrašai ir OCR lieka tik jūsų įrenginyje.

---

<a id="sec-files"></a>
## 2. 1 modulis: Daugiaskydis failų tvarkytuvas ir paketinis tvarkymas

Tvarkykite atsisiuntimus, SD korteles ir archyvus keliuose skydeliuose. BooKomX visada parodo peržiūrą prieš pervardydama nors vieną failą.

### Išmanieji šablonai ir automatinis rūšiavimas

Paverskite netvarkingus failų pavadinimus tvarkinga biblioteka iš metaduomenų su if() sąlygomis.

> **Pavyzdys:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")  →  Shelley M./Frankenstein [1818].epub

### Keli skydeliai ir Paketinis sąrašas

Atverkite 2–5 skydelius ir rinkite knygas iš skirtingų aplankų į Paketinį sąrašą nekopijuodami failų.

> 💡 **Patarimas:** Pašalinus iš sąrašo ištrinama tik nuoroda — failas diske lieka nepaliestas.

### Tikslūs SHA-256 dublikatai ir Šiukšlinė

Raskite identiškas kopijas nerizikuodami ištrinti kito vertimo ir saugiai perkelkite perteklių į Šiukšlinę.

### Metaduomenys, viršeliai, neprisijungęs OCR ir sidecar

Redaguokite autorius, serijas, žanrus ir viršelius EPUB, FB2, MOBI, AZW3, KFX ir PDF failuose, o skenuotoms knygoms naudokite offline OCR.

### Vizualus formulių kūrėjas ir bibliografijos išgavimas

Kurkite formules vilkdami spalvotus blokus (14 žymių, /, if(), Atšaukti/Pakartoti, 240 baitų UTF-8 riba ir transliteracija) arba paimkite duomenis iš titulinių puslapių.

**Kaip atlikti:**
1. Atidarykite Šablonų kūrėją, sudėliokite blokus ir patikrinkite tiesioginę peržiūrą.
2. Knygos savybėse atidarykite bibliografijos išgavimą PDF, DjVu, EPUB, FB2, MOBI, AZW3, KFX ar MD puslapiams.
3. Pažymėkite tekstą arba skenuotą sritį offline OCR, patikrinkite Open Library / Crossref / Wikidata ir paspauskite „Išsaugoti ir pervadinti“.

> **Pavyzdys:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")

> 💡 **Patarimas:** Šablonų žymės vienodos visose 40 kalbų.

### RegEx dirbtuvė (Reguliariosios išraiškos)

Išvalykite svetainių prierašus, dvigubus tarpus ir raidžių registrą šimtuose failų: 4 sritys, 14 knygų šablonų, Unicode (/u), raštų paletė ir modifikatoriai (\U, \L, \T, \A...\E).

**Kaip atlikti:**
1. Atidarykite Nustatymai → RegEx dirbtuvė ir pasirinkite sritį.
2. Pasirinkite šabloną arba sukurkite savo taisyklę.
3. Patikrinkite rezultatą tiesioginiame Prieš → Po lange.

> **Pavyzdys:** Šablonas: \s*\[(?:sample|raw)\]  →  išvaloma prieš formulę

> 💡 **Patarimas:** Sritis „Metaduomenų laukai“ pašalina triukšmą prieš if() sąlygas.

### Paieška be interneto 14 laukų (6 režimai + NLU) ir Laikmenos

Ieškokite 100 % neprisijungę 14 laukų 6 režimais (Standartinis, Tikslus, Netikslus, Semantinis BM25 40 kalbų, Panašumo, Hibridinis) su NLU filtrais ir „Laikmenų“ ekranu.

**Kaip atlikti:**
1. Atidarykite Išplėstinę paiešką, pasirinkite režimą ir laukus bei peržiūrėkite % atitiktį.
2. Rašykite filtrus užklausoje: išimtys (-vampyras), kalba (lang:lt), metai (1980-1995, >2015).
3. Šakniniame aplanke spauskite Aukštyn vidinei atminčiai, SD kortelėms ir USB OTG.

> **Pavyzdys:** fantastika -vampyras 1980-1995 lang:lt  →  rezultatai be interneto

> 💡 **Patarimas:** Netikslus režimas atleidžia rašybos klaidas be ryšio.

### Komiksai ir manga (CBZ, CBR, CB7, CBT, CBA)

Tvarkykite ir masiškai pervadinkite komiksų bei mangos kolekcijas greta knygų tiek „AeBRen“, tiek „BooKomX“. Metaduomenys skaitomi iš ComicInfo.xml, MetronInfo.xml ir ComicBookInfo komentarų.

**Kaip atlikti:**
1. Pridėkite CBZ, CBR (RAR4/RAR5 per tik skaitymo UnRAR), CB7 (7-Zip), CBT / CBT.GZ (TAR) arba CBA failus.
2. Patikrinkite Seriją, Numerį, Pavadinimą, Autorių/Dailininką, Leidėją, Metus ir Viršelį (FrontCover).
3. „BooKomX“ leidžia išsaugoti ComicInfo.xml tiesiai į .CBZ neperspaudžiant paveikslėlių; CBR, CB7, CBT ir CBA išlieka tik skaitymo.

> **Pavyzdys:** {series}/{series} #{series_num} — {title} ({year}).{ext} → „Sandman/Sandman #01 — Sleep of the Just (1989).cbz“

> 💡 **Patarimas:** Redaguojamoms žymoms naudokite .CBZ. Seni .CBA (ACE) atpažįstami pervadinimui; skaitymui perkelkite į .CBZ.

### OPDS 1.2/2.0 katalogai, tinklo saugyklos ir nustatymų paieška 40 kalbų

Naršykite OPDS katalogus, WebDAV/Calibre/LAN ir tiesiogines nuorodas iš Commander arba skaityklės centro ir akimirksniu raskite bet kurį nustatymą.

**Kaip atlikti:**
1. Atidarykite OPDS / Tinklas skydelį arba OPDS ir šaltiniai ir pridėkite OPDS 1.2/2.0, WebDAV ar URL.
2. Spustelėkite Kopijuoti (arba Iškarpinė → vietinis aplankas → Įklijuoti), pasirinkite formatus ir Autorius/Serija poaplankius.
3. Nustatymuose įveskite raktažodį (pvz., „paraštės“, „E-Ink“, „OPDS“) ir pereikite prie paryškintos parinkties.

> **Pavyzdys:** Pažymėkite 5 knygas OPDS kataloge, pasirinkite EPUB + FB2 ir automatiškai sukurkite Autorius/Serija aplankus.

> 💡 **Patarimas:** OPDS skydeliai saugumo sumetimais yra tik skaitomi; nukopijuotos knygos iškart indeksuojamos vietiniame kataloge.

<details>
<summary><strong>Atidaryti sąlyginės formulės if() pavyzdį</strong></summary>

Sąlyginiai `if()` blokai automatiškai praleidžia tuščius skirtukus, kai knyga nepriklauso serijai:

```text
{authors} / if({series}, "{series} / {series_num} - ", "") + {title} ({year})
```

| Pradinis pavadinimas | Rezultatas |
| --- | --- |
| `download_book_0491_final.fb2.zip` | `Frank Herbert/Dune/01 - Dune (1965).fb2.zip` |
| `standalone_novel_scan_2021.epub` | `Andy Weir/Project Hail Mary (2021).epub` |
| `78231_asimov_foundation2.pdf` | `Isaac Asimov/Foundation/02 - Foundation and Empire (1952).pdf` |

</details>

<figure>
  <img src="./assets/screenshots/02-template-builder.webp" alt="02. Vaizdinis if() formulių kūrėjas" />
  <figcaption><strong>02. Vaizdinis if() formulių kūrėjas</strong> — Kurkite sąlyginius pavadinimų ir aplankų šablonus su tiesiogine peržiūra be perteklinių ženklų.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/03-metadata-and-biblio.webp" alt="03. Metaduomenų studija ir neprisijungus OCR" />
  <figcaption><strong>03. Metaduomenų studija ir neprisijungus OCR</strong> — Redaguokite žymas ir viršelius tiesiai faile, ieškokite bibliografijos arba naudokite neprisijungus OCR.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/04-batch-preview.webp" alt="04. Saugi Prieš / Po peržiūra ir konfliktų eilė" />
  <figcaption><strong>04. Saugi Prieš / Po peržiūra ir konfliktų eilė</strong> — Patikrinkite kiekvieną naują pavadinimą ir kelią prieš pritaikant — be perrašymo rizikos.</figcaption>
</figure>

---

<a id="sec-catalog"></a>
## 3. 2 modulis: Bibliotekos katalogas ir „Knowledge Engine“

Aplankas gali laikyti knygą tik vienoje vietoje. BooKomX Katalogas atskiria Kūrinį nuo vertimų, leidimų ir popierinių ar skaitmeninių egzempliorių.

### Kūriniai, vertimai, leidimai ir popierinės knygos

Sujunkite originalą, vertimus, el. knygas ir lentynos popierinius leidimus vienoje Kūrinio kortelėje.

### Vienas asmuo, daug vardų, kalbų ir vaidmenų

Saugokite slapyvardžius ir skirtingų abėcėlių rašybą vienoje Asmens kortelėje su tiksliais vaidmenimis (Autorius, Vertėjas, Iliustratorius, Redaktorius).

> **Pavyzdys:** Mary Shelley · Mary Wollstonecraft Godwin · Merė Šeli → viena kortelė.

### Tipizuoti ryšiai, Grafas, Laiko juosta ir Geografija

Fiksuokite šeimos ryšius, literatūrinius būrelius ir įtakas, tada tyrinėkite biblioteką Grafe, Laiko juostoje ar Geografijoje.

### Išmaniosios kolekcijos, semantinės pastabos ir Bibliotekos gydytojas

Išsaugokite dinaminius filtrus, sekite atgalines nuorodas (Backlinks) ir tikrinkite katalogą Bibliotekos gydytoju.

### Katalogo skiltis „Žymės ir citatos“, visi leidimai ir ryškūs viršeliai

Visos žymės ir citatos pasiekiamos 4-ojoje skaityklės kortelėje „Citatos“ ir Katalogo skiltyje „Žymės ir citatos“. Rodomi visi leidimai, o maži viršeliai neišplaukia.

**Kaip atlikti:**
1. Atidarykite Katalogas → Žymės ir citatos paieškai pagal žodžius, spalvas ir #žymas.
2. Perjunkite Srauto / Pagal knygas rodinį ir eksportuokite į Markdown, HTML, TXT arba JSON.
3. Palieskite „Atidaryti knygoje“, kad šoktumėte tiesiai į tikslią vietą.

<figure>
  <img src="./assets/screenshots/05-catalog-shelf.webp" alt="05. Bibliotekos katalogas ir išmaniosios lentynos" />
  <figcaption><strong>05. Bibliotekos katalogas ir išmaniosios lentynos</strong> — Sujunkite el. knygas, komiksus, vertimus, leidimus ir popierines knygas viename kataloge.</figcaption>
</figure>

---

<a id="sec-graph"></a>
## 4. Interaktyvus Žinių grafas pavyzdyje

### Vilos Diodati būrelis ir tiltas į mokslinę fantastiką (1792–1912 · Ženeva · Londonas · Paryžius · Baltimorė)

Audringą 1816 m. birželį — „Metais be vasaros“ — būrelis jaunų draugų žvakių šviesoje susirinko Viloje Diodati prie Ženevos ežero ir susilažino parašyti vaiduoklių istorijas. Per savaitę gimė „Frankenšteinas“ ir „Vampyras“, užmezgę šeimos ryšių, vertimų ir įtakų tinklą iki pat „Drakulos“, Charleso Baudelaire’o ir Juleso Verne’o.

**Interaktyvus literatūrinių ryšių grafas** — Bakstelėkite bet kurį rašytoją, kad pamatytumėte ryšius, pagrindinį kūrinį, vietą ir vaidmenį BooKomX.

```mermaid
graph LR
  godwin["W. Godwin ir M. Wollstonecraft (1756–1836)"]
  mary["Mary Shelley (1797–1851)"]
  percy["Percy B. Shelley (1792–1822)"]
  byron["Lordas Baironas (1788–1824)"]
  polidori["John Polidori (1795–1821)"]
  stoker["Bram Stoker (1847–1912)"]
  poe["Edgar Allan Poe (1809–1849)"]
  baudelaire["Ch. Baudelaire (1821–1867)"]
  verne["Jules Verne (1828–1905)"]
  godwin ---|"Tėvai"| mary
  mary ---|"Vyras ir redaktorius"| percy
  byron -->|"Vila Diodati, 1816"| mary
  byron -->|"Vila Diodati, 1816"| percy
  byron -->|"Gydytojas ir įkvėpimas"| polidori
  polidori -.->|"Drakulos pirmtakas"| stoker
  mary -.->|"Mokslinės fantastikos linija"| verne
  poe -->|"Išvertė į prancūzų k."| baudelaire
  poe -.->|"Įkvėpė tęsinį"| verne
```

| # | Tiesioginiai ryšiai | Pagrindinis kūrinys | Vieta |
| --- | --- | --- | --- |
| 1 | **William Godwin ir Mary Wollstonecraft** (1756–1836) — Filosofai · Tėvai | Moterų teisių gynimas (1792) | Londonas |
| 2 | **Mary Wollstonecraft Shelley** (1797–1851) — Rašytoja · Sci-fi pradininkė | Frankenšteinas (1818) | Ženeva (Vila Diodati) · Londonas |
| 3 | **Percy Bysshe Shelley** (1792–1822) — Poetas · Vyras · Redaktorius | Išvaduotasis Prometėjas (1820) | Ženeva · Italija |
| 4 | **George Gordon, Lordas Baironas** (1788–1824) — Poetas · Vilos Diodati šeimininkas | Čaildo Haroldo klajonės (1812–1818) | Ženeva · Venecija · Mesolongis |
| 5 | **John William Polidori** (1795–1821) — Gydytojas · Rašytojas | Vampyras (1819) | Ženeva · Londonas |
| 6 | **Abraham „Bram“ Stoker** (1847–1912) — Romanistas | Drakula (1897) | Dublinas · Londonas |
| 7 | **Edgar Allan Poe** (1809–1849) — Rašytojas · Poetas · Kritikas | Grotesko ir arabeskos pasakojimai (1840) | Baltimorė · Niujorkas |
| 8 | **Charles Baudelaire** (1821–1867) — Poetas · Poe vertėjas | Pikto gėlės (1857) · Histoires extraordinaires (vert., 1856) | Paryžius |
| 9 | **Jules Gabriel Verne** (1828–1905) — Rašytojas · Nuotykių fantastikos tėvas | 20 000 mylių po vandeniu (1870) | Nantas · Paryžius · Amjenas |

### Kaip visa ši lentyna veikia BooKomX per 4 žingsnius

### 1. Sutvarkykite atsisiųstą klasiką Failų tvarkyklėje

Sudėkite EPUB, FB2 ir PDF į Paketinį sąrašą, pašalinkite SHA-256 dublikatus ir pervardykite vienu šablonu.

> **Pavyzdys:** pg84-images.epub  →  Shelley M. - Frankenstein [1818].epub

### 2. Sugrupuokite leidimus ir sujunkite autorius Kataloge

Sujunkite Poe originalą ir Baudelaire’o vertimą viename Kūrinyje, pridėkite popierinį „Drakulą“ ir įveskite grafo ryšius.

### 3. Skaitykite, cituokite ir susiekite paminėjimus Skaityklėje

Atverkite „Frankenšteiną“ Sepijos ar E-Ink temoje, pažymėkite Vilą Diodati ir Lordą Baironą bei susiekite su Bairono kortele.

### 4. Atraskite ryšius po mėnesių

Skaitydami Verne’ą ar „Drakulą“, atverkite Grafą arba Backlinks pas Mary Shelley — citatos, vertimai ir 1816 metai pasiekiami akimirksniu neprisijungus.

<figure>
  <img src="./assets/screenshots/06-knowledge-graph.webp" alt="06. Interaktyvus Žinių grafas" />
  <figcaption><strong>06. Interaktyvus Žinių grafas</strong> — Vizualiai tyrinėkite ryšius tarp autorių, kūrinių, vertėjų, vietų ir epochų.</figcaption>
</figure>

---

<a id="sec-reader"></a>
## 5. 3 modulis: Integruota skaityklė, komiksai ir Citatų centras

Skaitykite EPUB, FB2/FB3, MOBI, AZW3, KFX, PDF, DjVu, DOCX, ODT, RTF, Markdown, TXT, HTML ir CBZ vienoje vietoje. Žymės ir citatos išlieka tiksliai pritvirtintos.

### Tipografija, 12 temų ir 3×3 lietimo zonos

Derinkite šriftą, tarpus, paraštes, PDF/DjVu apkarpymą ir 3×3 lietimo tinklelį.

> 💡 **Patarimas:** Skaityklės tema nepriklausoma, o mygtukų pritaikymas automatiškai dera prie puslapio spalvų.

### Pastabų sluoksniai ir paruoštos citatos

Atskirkite asmenines pastabas, studijų užrašus ir žodyną skirtinguose sluoksniuose bei eksportuokite citatas APA, MLA, Chicago, Markdown, BibTeX ar RIS formatu.

### Neprisijungę žodynai (StarDict/DSL), vertimas ir TTS

Tikrinkite žodžius vietiniuose StarDict/ABBYY DSL žodynuose be interneto ir klausykitės knygų per TTS.

### Tiesioginis tiltas į Katalogą ir Žinių grafą

Pažymėkite rašytojo vardą ar miestą tekste ir per „Esybė / Žinios“ peržiūrėkite kortelę arba prisegkite semantinę pastabą nekeisdami failo.

### Komiksų, Mangos RTL ir Webtoon skaitymas

Atidarykite CBZ, CBR (oficialus tik skaitymo UnRAR), CB7 ir CBT/CBT.GZ skaityklėje su masteliu, skyriais bei Manga RTL ir Webtoon juostos režimais.

**Kaip atlikti:**
1. Jei ComicInfo.xml nurodo <Manga>YesAndRightToLeft</Manga>, vertimas iš dešinės į kairę įjungiamas automatiškai.
2. Nustatymuose perjunkite Puslapius ↔ Webtoon juostą arba pasirinkite Auto / LTR / Manga RTL.
3. Įjunkite dvilapį su „Viršelis atskirai“, kad atvartai sutaptų su spausdintu leidiniu.

> 💡 **Patarimas:** CBR išpakavimui naudojama oficiali tik skaitymo RARLAB UnRAR biblioteka (Nustatymai → Atvirojo kodo licencijos).

### Tema „Senovinis ritinys“ ir saugus gestas Atgal

Paverskite skaityklę 3 sluoksnių procedūriniu pergamento ritiniu su 6 potemėmis: Klasikinis pergamentas, Viduramžių rankraštis, Senas žemėlapis, Naktinis pergamentas, Aukso iliustracija ir E-Ink ritinys.

**Kaip atlikti:**
1. Atidarykite Skaityklės nustatymai → Tema ir palieskite „Senovinis ritinys“, kad pasirinktumėte iš 6 potemių.
2. Bet kada perjunkite dienos, naktinio pergamento arba E-Ink stilių.
3. Kai atidaryti nustatymai ar skydeliai, mygtukas/gestas Atgal pirmiausia uždaro skydelį, o ne knygą.

### Paieška paryškinimuose, prasmės spalvos, #žymos ir Citatų kortelės

Perjunkite paiešką tarp „Visas tekstas“ ir „Paryškinimai“, palieskite paryškinimą greitam redagavimui, naudokite #žymas bei 5 spalvas ir kurkite Citatų korteles (PNG/SVG).

**Kaip atlikti:**
1. Paryškinkite tekstą viena iš 5 spalvų ir įrašykite #žymas pastaboje.
2. Palieskite paryškinimą puslapyje, kad pakeistumėte spalvą, pastabą arba sukurtumėte Citatų kortelę.
3. Paieškoje pasirinkite „Paryškinimai“ arba išsaugokite Citatų kortelę PNG/SVG formatu.

### Momentinis srautinis skaitymas ir adaptyvus fono šalinimas (PDF, DjVu ir komiksai)

Atidarykite šimtų MB PDF, DjVu, CBZ, CBT ir CB7 failus per milisekundes naudodami O(1) srautinį perdavimą ir valykite pageltusius skenus hibridiniu GPU/Worker varikliu.

**Kaip atlikti:**
1. Atidarykite bet kurį PDF, DjVu ar komiksą — puslapiai įkeliami pagal poreikį neužpildant RAM.
2. Naudokite mastelio profilius (Plotis, Aukštis, Puslapis, 100%).
3. Fono šalinime pasirinkite Išjungta, Švelnus arba Griežtas, sureguliuokite slenkstį ir režimą (Auto, Greitas GPU, Tikslus).
4. Tamsiose temose popieriaus fonas susilieja su tema, o tamsus tekstas automatiškai invertuojamas.

> **Pavyzdys:** 180 MB DjVu vadovėlio skenas iškart atidaro 1 puslapį; Švelnus + Auto (GPU) pašalina pilką triukšmą Sepijoje ar Tamsioje temoje.

> 💡 **Patarimas:** Senuose E-Ink įrenginiuose filtras automatiškai išjungiamas dėl ryškaus kontrasto ir greito vertimo.

### Knygų dizaino ir GlyphArt studija, Art Core 7.0 bei įtaisytas .DOC

Kurkite 3D inicialus ir puslapių rėmelius su Rust/WASM Art Core 7.0, importuokite lokalizuotas abėcėles, nustatykite vienodas procentines paraštes ir skaitykite .doc / .doc.zip be interneto.

**Kaip atlikti:**
1. Atidarykite Dizaino ir GlyphArt studiją skaityklėje 3D apipynimui, brangakmenių optikai ir 10 dekoro vaidmenų.
2. Pasirinkite Klasikinis SVG, 3D PBR arba Sezoninis (10 motyvų) ir dalinkitės stiliais BKA1/BKT1 raktais.
3. Importuokite .alphabet.bookomx.zip paketus abėcėlių tvarkyklėje.
4. Nustatykite vienodas procentines paraštes (0–25%) EPUB, FB2, DOC, PDF, DjVu ir Pergamentui.

> **Pavyzdys:** Įjunkite Gotiką + Sniegas 40% Art Core 7.0, nukopijuokite BKA1 raktą ir pritaikykite kitame planšetiniame kompiuteryje.

> 💡 **Patarimas:** Seni Word .doc ir .doc.zip failai atidaromi visiškai be interneto įtaisytu OLE2 analizatoriumi.

<figure>
  <img src="./assets/screenshots/07-reader-main.webp" alt="07. Integruota skaityklė ir Senovinis ritinys" />
  <figcaption><strong>07. Integruota skaityklė ir Senovinis ritinys</strong> — Skaitykite EPUB, FB2, PDF, DjVu, komiksus ir mangą su 12 temų (įsk. Ritinį ir E-Ink), žodynais ir TTS.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/08-reader-quotes-hub.webp" alt="08. Žymės, #grotelės ir Citatų kortelės" />
  <figcaption><strong>08. Žymės, #grotelės ir Citatų kortelės</strong> — Ieškokite pažymėjimų visoje bibliotekoje, kurkite PNG/SVG korteles ir grįžkite į puslapį vienu bakstelėjimu.</figcaption>
</figure>

---

<a id="sec-formats"></a>
## 6. Palaikomi formatai (20+ knygų, komiksų ir dokumentų tipų)

<details>
<summary><strong>Atidaryti visą formatų suderinamumo lentelę</strong></summary>

| Formatas | Skaitymas ir pervadinimas | Žymų ir viršelio redagavimas | Integruota skaityklė |
| --- | :---: | :---: | :---: |
| `EPUB 2 / 3, KEPUB` | Taip | Taip | Taip |
| `FB2, FB2.ZIP, FB3` | Taip | Taip | Taip |
| `MOBI, AZW, AZW3, AZW8 / KFX (unencrypted)` | Taip | Taip | Taip |
| `PDF` | Taip | Taip | Taip |
| `DjVu` | Taip | Tik skaitymas | Taip |
| `CBZ (ComicInfo.xml)` | Taip | Taip | Taip |
| `CBR (official UnRAR), CB7, CBT, CBA` | Taip | Tik skaitymas | Taip |
| `Markdown (.md, YAML Frontmatter)` | Taip | Taip | Taip |
| `TXT, RTF, HTML, DOC, DOCX, ODT` | Taip | Tik skaitymas | Taip |
| `ZIP archives (*.zip)` | Taip | Taip | Taip |

</details>

---

<a id="sec-pricing"></a>
## 7. Skaidrus licencijavimas (Be reklamų)

- Nemokamas atsisiuntimas ir peržiūra: Naršykite aplankus, apžiūrėkite viršelius ir žymes, išbandykite pervadinimo peržiūrą ir atidarykite knygas išorinėse skaityklėse nemokamai.
- Atrakinkite visas neribotas priemones per Google Play Billing:
- — Lanksti prenumerata (mėnesinė ar metinė su 3 dienų nemokamu bandymu — atšaukite bet kada), ARBA
- — Vienkartinė neterminuota licencija (Lifetime) be pasikartojančių mokesčių.

### BooKomX v1.0.0

- Daugiaskydis valdymas (2–5 skydeliai, kortelės/padalijimas, Failai/Sąrašas/Peržiūra) + išmanus įklijavimas.
- Kompaktiška juosta, skaityklė, žodynai, E-Ink, žymių/viršelių studija ir vietinis OCR.
- Komiksai ir manga (CBZ, CBR/UnRAR, CB7, CBT, CBA): ComicInfo.xml įrašymas, Manga RTL ir Webtoon.
- SHA-256 dublikatai, .BooKomXTrash ir 40 kalbų (RTL).
- Senovinis ritinys (6 stiliai), paieška paryškinimuose, #žymos, PNG/SVG Citatų kortelės ir Katalogo Citatos.

---

<a id="sec-roadmap"></a>
## 8. Plėtros planas (Roadmap)

„BooKomX“ ilgalaikėje perspektyvoje kuriama kaip nepriklausoma neprisijungus veikianti bibliotekos platforma:

- „Knowledge Engine“ plėtra: išsamesni Grafo filtrai, laiko juostos ir eksportas.
- Papildomi tipografijos stiliai, Senovinio ritinio stiliai ir „Art Core“ 3D inicialai.
- OPDS katalogų, tinklo aplankų ir atsarginių kopijų tobulinimas.
- Žingsnis po žingsnio vaizdo pamokos „YouTube“ (po „Google Play“ publikavimo).
- Nuolatinis formatų analizatorių ir 40 kalbų vertimų tobulinimas.

---

<a id="sec-companion"></a>
## 9. Lengvas palydovas: „AeBRen“ (Nemokama)

Jei jums reikia tik lengvo nemokamo įrankio greitam paketiniam failų pervadinimui, naudokite **AeBRen** (`com.aebren.app`). Jūsų „AeBRen“ šablonai į „BooKomX“ perkeliami vienu bakstelėjimu.

> **AeBRen (`com.aebren.app`, v1.0.3):** #Gr3y’s Advanced eBook ReNamer (AeBRen) yra lengva failų tvarkyklė neprisijungus ir masinio pervadinimo įrankis el. knygoms. Jis nuskaito knygų metaduomenis ir kuria tvarkingus pavadinimus pagal sąlygines if() formules.

<details>
<summary><strong>Palyginti „BooKomX“ (Pagrindinė) ir „AeBRen“ (Nemokamas palydovas)</strong></summary>

| Galimybė | BooKomX (Pagrindinė) | AeBRen (Nemokamas palydovas) |
| --- | --- | --- |
| **Reklama** | Be reklamų (3 d. bandymas arba vienkartinė licencija) | Nemokama su neįkyria „AdMob“ reklama |
| **Failų tvarkytuvas** | 2–5 skydeliai, „Drag & Drop“, vietinė šiukšlinė | Vieno skydelio neprisijungus tvarkytuvas |
| **Paketinis pervadinimas** | Visos žymos, „RegEx“ dirbtuvė, aplankų medžiai | 6 pagrindinės žymos, if() formulės, autorių aplankai |
| **Metaduomenys, viršeliai ir OCR** | Redagavimas tiesiai faile, viršelių studija, neprisijungus OCR | Tik skaitymo peržiūra + rankinis pervadinimas |
| **Katalogas ir Žinių grafas** | Kūriniai/Leidimai/Asmenys/Vietos/Laiko juosta/Grafas + Citatos | Neįtraukta |
| **Integruota skaityklė** | EPUB/FB2/PDF/DjVu/Komiksai/Manga, Ritinys, TTS, „StarDict“ | Atidaro knygas išorinėse skaityklėse |

</details>

---

<a id="sec-privacy"></a>
## 10. Privatumas, saugumas ir DRM politika

- 100 % lokaliai. Veikia tik su failais be DRM ir niekada neapeina DRM apsaugos.

📄 [Skaityti visą Privatumo politiką ir Naudojimo sąlygas (EULA)](./TERMS_AND_PRIVACY.md)

---

<a id="sec-faq"></a>
## 11. Dažniausi klausimai (DUK) ir pagalba

<details open>
<summary><strong>Išskleisti DUK atsakymus</strong></summary>

**Ar „BooKomX“ reikia interneto ar paskyros?**  
Ne. Visos failų operacijos, pervadinimas, metaduomenys, OCR, katalogas, Grafas ir skaitymas veikia 100 % lokaliai.

**Ar „BooKomX“ pašalina DRM apsaugą?**  
Niekada. DRM apsaugoti failai saugiai praleidžiami.

**Ar „BooKomX“ tinka „E-Ink“ skaityklėms ir planšetėms?**  
Taip. Yra kontrastingos „E-Ink“ temos be animacijų ir 2–5 skydelių išdėstymas planšetėms.

**Ar galiu perkelti šablonus iš „AeBRen“ į „BooKomX“?**  
Taip. „BooKomX“ lokaliai importuoja jūsų „AeBRen“ šablonus vienu bakstelėjimu.

**Kur pranešti apie klaidą ar vertimo pataisymą?**  
Rašykite tiesiogiai kūrėjui el. paštu gr8gr3y@gmail.com.

</details>

**Pagalba ir atsiliepimai:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

---

*Pastaba dėl vertimo: atsiprašome už galimus netikslumus — lietuviška lokalizacija sukurta mašininio vertimo būdu (oficialios lokalizacijos yra ukrainiečių, rusų, JAV anglų ir Indijos anglų).*
