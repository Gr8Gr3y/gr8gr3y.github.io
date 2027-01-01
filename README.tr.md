<!-- BOOKOMX_LANG_BAR_START -->
<p align="center"><a href="./README.md">English</a> &middot; <a href="./README.uk.md">Українська</a> &middot; <a href="./README.ru.md">Русский</a> &middot; <a href="./README.de.md">Deutsch</a> &middot; <a href="./README.es.md">Español</a> &middot; <a href="./README.fr.md">Français</a> &middot; <a href="./README.pt.md">Português</a> &middot; <a href="./README.it.md">Italiano</a> &middot; <a href="./README.pl.md">Polski</a> &middot; <a href="./README.ja.md">日本語</a> &middot; <a href="./README.zh-Hans.md">简体中文</a> &middot; <a href="./README.ko.md">한국어</a> &middot; <a href="./README.ar.md">العربية</a> &middot; <a href="./README.he.md">עברית</a> &middot; <a href="./LANGUAGES.md">🌐 Tüm 40 Dil</a></p>
<!-- BOOKOMX_LANG_BAR_END -->

<div align="center">

# #Gr3y's BooKomX — Book Kommander eXtended

**Android için hepsi bir arada çevrimdışı dijital kütüphane ekosistemi**  
**Çok Panelli Dosya Yöneticisi · Meta Veri & OCR · Katalog & Bilgi Grafı · Dahili Okuyucu**

*Reklamsız · Hesapsız · 20+ Kitap & Çizgi Roman Biçimi · 40 Dil (RTL dahil) · E-Ink Hazır*

> **Yayın Durumu:** BooKomX (`com.bookomx.app`, v1.0.0) ve hafif eşlikçi AeBRen (`com.aebren.app`, v1.0.3) test aşamasını tamamladı ve Google Play yayın onayını bekliyor.  
> **Destek ve Geri Bildirim:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

![01. Çok Panelli Dosya Yöneticisi](./assets/screenshots/01-commander-dual-pane.webp)

</div>

---

## İçindekiler

1. [BooKomX Nedir & Temel Yetenekler](#sec-overview)
2. [Modül 1: Çok Panelli Dosya Yöneticisi & Toplu Düzenleme](#sec-files)
3. [Modül 2: Kütüphane Kataloğu & Knowledge Engine](#sec-catalog)
4. [Etkileşimli Bilgi Grafı Örneği](#sec-graph)
5. [Modül 3: Dahili Okuyucu, Çizgi Roman & Alıntı Merkezi](#sec-reader)
6. [Desteklenen Biçimler (20+ Kitap, Çizgi Roman & Belge Türü)](#sec-formats)
7. [Şeffaf Lisanslama (Reklamsız)](#sec-pricing)
8. [Yol Haritası & Gelecek Planları](#sec-roadmap)
9. [Hafif Eşlikçi: AeBRen (Ücretsiz)](#sec-companion)
10. [Gizlilik, Güvenlik & DRM Politikası](#sec-privacy)
11. [Sıkça Sorulan Sorular (SSS) & Destek](#sec-faq)

---

<a id="sec-overview"></a>
## 1. BooKomX Nedir & Temel Yetenekler

**#Gr3y’s BooKomX (Book Kommander eXtended) ile dijital kitaplığınızın tam ve %100 çevrimdışı kontrolünü elinize alın — Android telefonlar, tabletler ve E-Ink okuyucular için özel e-kitap dosya yöneticisi, çok panelli komutan, toplu yeniden adlandırıcı ve meta veri stüdyosu.**

Dahili depolama, SD kartlar ve USB OTG’deki büyük arşivler için geliştirilen BooKomX, medya dışı e-kitap biçimlerini (FB2, FB3, EPUB 2/3, KEPUB, MOBI, AZW/AZW3, şifresiz AZW8/KFX, Markdown YAML, PDF, DjVu, çizgi roman & manga (CBZ, salt okunur UnRAR CBR, CB7, CBT, CBA) ve *.zip arşivleri) cihazda yerel olarak yönetir — sıfır reklam, sıfır takip, hesap yok, bulut yok.

### DOSYA YÖNETİMİ VE ÇOK PANELLİ KOMUTAN

- Telefon Çok Panelli Yönetici: 2–5 kaydırılabilir sekme VEYA ayarlanabilir Üst/Alt bölünmüş ekran arasında seçim yapın; ortak pano ve Akıllı Yapıştır ile herhangi bir panele ya da Listeye yapıştırın.
- Tablet 2 Bölmeli Komutan: Her bölmeyi Dosyalar (iki klasör yan yana), Liste ve Önizleme (tek dokunuş tam ekranlı yerleşik okuyucu) arasında bağımsız değiştirin; sürükle-bırak, depolama seçici ve favoriler.
- Kompakt Mobil Araç Çubuğu: Telefonda varsayılan simge modu (etiketler isteğe bağlı), katlanabilir arama, her düğmede basılı tutma ipuçları, açılır İşlem Konsolu ve Tam Ekran.
- Toplu Adlandırma ve if() Formülleri: Genişletilmiş etiketler ({authors}, {title}, {series}, {series_num}, {year}, {year_origin}, {translators}, {publisher}, {isbn}, {lang}, {genre}, {version}), Regex Workbench, harf çevirisi ve çakışma kuyruğu.
- Çok Düzeyli Klasör Sıralama: Binlerce kitabı yerinde iç içe klasör ağaçlarına (örn. /{authors}/{series}/{title} ({year})) düzenleyin.
- Doğrudan Meta Veri ve Kapak Stüdyosu: FB2, FB3, EPUB, KEPUB, MOBI, AZW3, Markdown, PDF ve CBZ (ComicInfo.xml) içinde etiketleri ve kapakları doğrudan düzenleyin.
- Çevrimdışı OCR ve Açık Kataloglar: Metin çıkarma, başlık sayfalarında yerel OCR ve açık katalog araması (SRU / OAI-PMH / Open Library).
- SHA-256 Tam Kopya Bulucu ve Çöp Kutusu (.BooKomXTrash): Grup başına ≥ 1 kopya korumasıyla %100 aynı dosyaları bulun; .BooKomXTrash (.nomedia) klasöründen özgün yoluna geri yükleyin.
- 6 Modlu Çevrimdışı Arama (14 Alan): Standart, Tam, Bulanık, Benzerlik, Anlamsal (40 dil) ve Hibrit.
- Yerleşik Okuyucu, Temalar, E-Ink ve 40 Dil: StarDict/DSL sözlükleri, TTS ve çizgi roman/manga (Manga RTL, Webtoon) ile okuyun; açık, koyu, Green Metal ve tek dokunuş E-Ink temaları; 40 dil (RTL dahil) ve JSON yedekleme.
- Antik Parşömen Tomarı (6 Stil) ve Alıntı Bilgi Tabanı: 3 katmanlı prosedürel tomar (Gece ve E-Ink dahil), vurgu araması, dokunarak düzenleme, #etiketler, PNG/SVG Alıntı Kartları ve Katalog “Yer İmleri ve Alıntılar” merkezinden kitaba doğrudan geçiş.

BooKomX ile güçlü bir dosya yöneticisi, kapsamlı bir katalog ve rahat bir e-kitap okuyucu arasında seçim yapmak zorunda kalmazsınız. Her modül ayrı açılır, kaldığınız yeri hatırlar ve tamamen çevrimdışı çalışır.

### Modüller arası geçin veya kitabı doğrudan açın

Üst çubuk klasörünüzü veya sayfanızı kaybetmeden Dosyalar, Katalog ve Okuyucu arasında geçiş yapar; kitap üzerindeki düğmeler seçilen baskıyı doğrudan aktarır.

### Araç çubuklarını, temaları ve E-Ink konforunu ayarlayın

Az kullanılan düğmeleri (⋮) menüsüne taşıyın veya gizleyin. Green Metal ve E-Ink dâhil 12 tema net kontrast sunar.

> 💡 **İpucu:** Düğme düzeni her modül için ayrı ayrı kaydedilir.

### Varsayılan tek simge, isteğe bağlı ayrı modül simgeleri

Kurulumda yalnızca tek bir sade BooKomX simgesi görünür. Okuyucu ve Katalog kısayolları için uzun basın veya Ayarlar → Tema’dan ayrı simgeleri açın.

### 20+ Biçim, Çevrimdışı Gizlilik, AeBRen Eşlikçisi ve Destek

BooKomX 20+ kitap ve çizgi roman biçimiyle reklamsız, hesapsız ve izlemesiz %100 çevrimdışı çalışır ve DRM’ye saygı duyar. Hafif yeniden adlandırma için ücretsiz AeBRen mevcuttur.

**Nasıl yapılır:**
1. EPUB, KEPUB, FB2/FB2.ZIP, FB3, MOBI, AZW/AZW3, KFX/AZW8, PDF, DjVu, CBZ/CBR/CB7/CBT/CBA, DOC/DOCX/ODT/RTF, HTML/MHTML, MD ve TXT ile çevrimdışı çalışın.
2. Şablonları, RegEx kurallarını ve ayarları JSON yedeğiyle taşıyın.
3. Destek ve geri bildirim e-postası: gr8gr3y@gmail.com.

> 💡 **İpucu:** Tüm dosyalar, katalog, notlar ve OCR yalnızca cihazınızda kalır.

---

<a id="sec-files"></a>
## 2. Modül 1: Çok Panelli Dosya Yöneticisi & Toplu Düzenleme

İndirmeleri, SD kartları ve arşivleri birden fazla bağımsız panelde düzenleyin. BooKomX tek bir dosyaya dokunmadan önce daima tam önizleme gösterir.

### Akıllı adlandırma şablonları ve otomatik klasörleme

Kitap içi üstveriler ve if() koşullarıyla karmaşık dosya adlarını tutarlı bir kütüphaneye dönüştürün.

> **Örnek:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")  →  Shelley M./Frankenstein [1818].epub

### Çoklu panel ve Toplu İşlem Listesi

2–5 paneli yan yana açın, farklı klasörlerdeki kitapları kopyalamadan Toplu İşlem Listesi’nde toplayın.

> 💡 **İpucu:** Listeden çıkarmak yalnızca bağlantıyı siler; diskteki dosya korunur.

### Kesin SHA-256 yinelenen bulucu ve Çöp Kutusu

Farklı çevirileri silme riski olmadan birebir kopyaları bulun ve fazlalıkları güvenle Çöp Kutusu’na taşıyın.

### Üstveri, kapak düzenleyici, çevrimdışı OCR ve sidecar

EPUB, FB2, MOBI, AZW3, KFX ve PDF etiketlerini ve kapaklarını düzenleyin; tarama kitaplarda çevrimdışı OCR kullanın.

### Görsel Blok Şablon Oluşturucu ve Bibliyografya Çıkarma

Renkli blokları sürükleyerek adlandırma formülleri oluşturun (14 etiket, /, if(), Geri Al/Yinele, 240 bayt UTF-8 koruması ve harf çevirisi) veya kapak/künye sayfalarından doğrudan bibliyografya çıkarın.

**Nasıl yapılır:**
1. Şablon Oluşturucuyu açın, blokları dizin ve canlı önizlemeyi kontrol edin.
2. Kitap özelliklerinden PDF, DjVu, EPUB, FB2, MOBI, AZW3, KFX veya MD için bibliyografya çıkarmayı açın.
3. Metin seçin veya çevrimdışı OCR için tarama alanını çerçeveleyin, Open Library / Crossref / Wikidata ile doğrulayın ve «Kaydet ve Yeniden Adlandır»a dokunun.

> **Örnek:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")

> 💡 **İpucu:** Şablon etiketleri 40 arayüz dilinin tamamında aynıdır.

### RegEx Atölyesi (Düzenli İfadeler)

Yüzlerce dosyadaki site eklerini, çift boşlukları ve büyük/küçük harfleri temizleyin: 4 kapsam, 14 kitap hazır ayarı, Unicode (/u), dünya alfabeleri ve Türkçe İ/ı uyumlu değiştiriciler (\U, \L, \T, \A...\E).

**Nasıl yapılır:**
1. Ayarlar → RegEx Atölyesini açın ve kapsam seçin.
2. 14 hazır ayardan birini seçin veya kendi kuralınızı yazın.
3. Önce → Sonra canlı test alanında sonucu doğrulayın.

> **Örnek:** Desen: \s*\[(?:sample|raw)\]  →  şablondan önce otomatik temizlenir

> 💡 **İpucu:** «Üstveri Alanları» kapsamı if() koşullarından önce kirliliği temizler.

### 14 Alanda Çevrimdışı Arama (6 Mod + NLU) ve Depolama Birimleri

14 alanda %100 çevrimdışı 6 modla (Standart, Tam, Bulanık, 40 Dilli Anlamsal BM25, Benzerlik, Hibrit) ve NLU filtreleriyle arayın; Depolama ekranından dahili/SD/USB OTG sürücüleri görün.

**Nasıl yapılır:**
1. Gelişmiş Aramayı açın, mod ve alanları seçin; eşleşen alanları ve % alaka düzeyini inceleyin.
2. Sorguya filtre ekleyin: hariç tutma (-vampir), dil (lang:tr), yıllar (1980-1995, >2015).
3. Kök klasörde Yukarı dokunarak dahili bellek, SD kart ve USB OTG listesini açın.

> **Örnek:** bilimkurgu -vampir 1980-1995 lang:tr  →  çevrimdışı sıralı sonuçlar

> 💡 **İpucu:** Bulanık mod yazım hatalarını tolere eder, Anlamsal mod internetsiz ilgili türleri bulur.

### Çizgi Roman ve Manga (CBZ, CBR, CB7, CBT, CBA)

Hem AeBRen hem BooKomX’te kitaplarınızla birlikte çizgi roman ve manga arşivlerini düzenleyip toplu yeniden adlandırın. Meta veriler ComicInfo.xml, MetronInfo.xml ve ComicBookInfo yorumlarından okunur.

**Nasıl yapılır:**
1. CBZ, CBR (salt okunur UnRAR ile RAR4/RAR5), CB7 (7-Zip), CBT / CBT.GZ (TAR) veya CBA dosyaları ekleyin.
2. Seri, Sayı, Başlık, Yazar/Çizer, Yayınevi, Yıl ve Kapak (FrontCover) bilgilerini kontrol edin.
3. BooKomX’te ComicInfo.xml’i görselleri yeniden sıkıştırmadan doğrudan .CBZ içine kaydedin; CBR, CB7, CBT ve CBA salt okunur kalır.

> **Örnek:** {series}/{series} #{series_num} — {title} ({year}).{ext} → "Sandman/Sandman #01 — Sleep of the Just (1989).cbz"

> 💡 **İpucu:** Düzenlenebilir etiketler için .CBZ tercih edin. Eski .CBA (ACE) dosyaları yeniden adlandırmada tanınır; okumak için .CBZ’ye çevirin.

### OPDS 1.2/2.0 Katalogları, Ağ Depolama ve 40 Dilde Ayar Arama

Commander veya Okuyucu Merkezi’nden OPDS, WebDAV/Calibre/LAN ve doğrudan bağlantılara göz atın, çoklu format kopyalayın ve 40 dilde ayar aramasıyla her seçeneğe anında ulaşın.

**Nasıl yapılır:**
1. OPDS / Ağ panelini veya OPDS ve Kaynaklar sekmesini açıp OPDS 1.2/2.0, WebDAV veya URL ekleyin.
2. Kopyala’ya dokunun (veya Pano → yerel klasör → Yapıştır), formatları ve Yazar/Seri alt klasörlerini seçin.
3. Ayarlar arama çubuğuna bir kelime yazın (ör. “kenar”, “E-Ink”, “OPDS”) ve vurgulanan ayara anında gidin.

> **Örnek:** OPDS kataloğundan 5 kitap seçip EPUB + FB2 işaretleyin ve Yazar/Seri klasörlerine otomatik indirin.

> 💡 **İpucu:** OPDS panelleri güvenlik için salt okunurdur; kopyalanan kitaplar hemen yerel katalogda indekslenir.

<details>
<summary><strong>Koşullu if() formül örneğini aç</strong></summary>

Koşullu `if()` blokları, kitabın serisi olmadığında boş ayırıcıları otomatik olarak gizler:

```text
{authors} / if({series}, "{series} / {series_num} - ", "") + {title} ({year})
```

| Özgün ad | Sonuç |
| --- | --- |
| `download_book_0491_final.fb2.zip` | `Frank Herbert/Dune/01 - Dune (1965).fb2.zip` |
| `standalone_novel_scan_2021.epub` | `Andy Weir/Project Hail Mary (2021).epub` |
| `78231_asimov_foundation2.pdf` | `Isaac Asimov/Foundation/02 - Foundation and Empire (1952).pdf` |

</details>

<figure>
  <img src="./assets/screenshots/02-template-builder.webp" alt="02. Görsel if() Formül Oluşturucu" />
  <figcaption><strong>02. Görsel if() Formül Oluşturucu</strong> — Boş ayırıcılar olmadan canlı önizlemeli koşullu dosya adı ve klasör şablonları oluşturun.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/03-metadata-and-biblio.webp" alt="03. Meta Veri Stüdyosu & Çevrimdışı OCR" />
  <figcaption><strong>03. Meta Veri Stüdyosu & Çevrimdışı OCR</strong> — Etiketleri ve kapakları doğrudan dosyada düzenleyin veya çevrimdışı OCR kullanın.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/04-batch-preview.webp" alt="04. Güvenli Önce / Sonra Önizleme" />
  <figcaption><strong>04. Güvenli Önce / Sonra Önizleme</strong> — Uygulamadan önce her yeni adı ve yolu doğrulayın — yanlışlıkla üzerine yazma riski olmadan.</figcaption>
</figure>

---

<a id="sec-catalog"></a>
## 3. Modül 2: Kütüphane Kataloğu & Knowledge Engine

Bir klasör kitabı yalnızca tek bir yere koyabilir. BooKomX Katalog, Eseri çevirilerinden, baskılarından ve basılı/dijital kopyalarından ayırarak birbirine bağlar.

### Eserler, çeviriler, baskılar ve basılı kitaplar

Özgün metni, çevirileri, e-kitapları ve rafınızdaki basılı ciltleri tek Eser kartında toplayın.

### Tek kişi, çoklu ad, dil ve roller

Takma adları ve farklı alfabe yazımlarını tek Kişi kartında saklayın; Yazar, Çevirmen, Çizer, Editör rollerini ayırın.

> **Örnek:** Mary Shelley · Mary Wollstonecraft Godwin · Мэри Шелли → tek kart.

### Tipli ilişkiler, Graf, Zaman Çizelgesi ve Coğrafya

Aile bağlarını, edebi çevreleri ve etkileri kaydedin; kütüphanenizi Graf, Zaman Çizelgesi veya Coğrafya görünümünde keşfedin.

### Akıllı koleksiyonlar, anlamsal notlar ve Kütüphane Doktoru

Dinamik filtreler kaydedin, geri bağlantıları (Backlinks) izleyin ve Kütüphane Doktoru ile güvenli birleştirme kontrolü yapın.

### Katalogda “Yer İmleri ve Alıntılar”, Tüm Basımlar ve Net Kapaklar

Tüm kitaplardaki yer imleri ve alıntılar okuyucunun 4. “Alıntılar” sekmesinde ve Katalogdaki “Yer İmleri ve Alıntılar” bölümünde toplanır. Tüm basımlar görünür ve küçük kapaklar bulanıklaşmaz.

**Nasıl yapılır:**
1. Katalog → Yer İmleri ve Alıntılar bölümünden kelime, renk veya #etiket bulutu ile arama yapın.
2. Akış / Kitaba Göre görünümleri değiştirip Markdown, HTML, TXT veya JSON olarak dışa aktarın.
3. Doğrudan ilgili pasaja gitmek için “Kitapta Aç” düğmesine dokunun.

<figure>
  <img src="./assets/screenshots/05-catalog-shelf.webp" alt="05. Kütüphane Kataloğu & Akıllı Raflar" />
  <figcaption><strong>05. Kütüphane Kataloğu & Akıllı Raflar</strong> — E-kitapları, çizgi romanları, çevirileri, baskıları ve basılı kitapları tek yerel katalogda birleştirin.</figcaption>
</figure>

---

<a id="sec-graph"></a>
## 4. Etkileşimli Bilgi Grafı Örneği

### Villa Diodati Çevresi ve Bilimkurguya Köprü (1792–1912 · Cenevre · Londra · Paris · Baltimore)

Fırtınalı Haziran 1816’da—“Yazsız Yıl”—genç dostlar Cenevre Gölü kıyısındaki Villa Diodati’de mum ışığında toplanıp hayalet öyküsü yazma yarışına girdiler. Tek bir haftada Frankenstein ve Vampir doğdu; aile bağları, çeviriler ve etkiler Drakula’ya, Charles Baudelaire’e ve Jules Verne’e kadar uzandı.

**Etkileşimli Edebi Bağlantı Grafı** — Bağlantılarını, temel eserini, yerini ve BooKomX rolünü görmek için herhangi bir yazara dokunun.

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
  godwin ---|"Ebeveynleri"| mary
  mary ---|"Eş ve editör"| percy
  byron -->|"Villa Diodati, 1816"| mary
  byron -->|"Villa Diodati, 1816"| percy
  byron -->|"Hekim ve ilham"| polidori
  polidori -.->|"Drakula’nın öncüsü"| stoker
  mary -.->|"Bilimkurgu çizgisi"| verne
  poe -->|"Fransızcaya çevirdi"| baudelaire
  poe -.->|"Devam romanına ilham"| verne
```

| # | Doğrudan Bağlantılar | Temel Eser | Yer |
| --- | --- | --- | --- |
| 1 | **William Godwin ve Mary Wollstonecraft** (1756–1836) — Filozoflar · Ebeveynler | Kadın Haklarının Gerekçelendirilmesi (1792) | Londra |
| 2 | **Mary Wollstonecraft Shelley** (1797–1851) — Yazar · Bilimkurgunun Öncüsü | Frankenstein (1818) | Cenevre (Villa Diodati) · Londra |
| 3 | **Percy Bysshe Shelley** (1792–1822) — Şair · Eş · Editör | Zincirlerinden Kurtulmuş Prometheus (1820) | Cenevre · İtalya |
| 4 | **George Gordon, Lord Byron** (1788–1824) — Şair · Villa Diodati Ev Sahibi | Childe Harold’ın Gezileri (1812–1818) | Cenevre · Venedik · Mesolongi |
| 5 | **John William Polidori** (1795–1821) — Hekim · Yazar | Vampir (1819) | Cenevre · Londra |
| 6 | **Abraham “Bram” Stoker** (1847–1912) — Romancı | Drakula (1897) | Dublin · Londra |
| 7 | **Edgar Allan Poe** (1809–1849) — Yazar · Şair · Eleştirmen | Grotesk ve Arabesk Öyküler (1840) | Baltimore · New York |
| 8 | **Charles Baudelaire** (1821–1867) — Şair · Poe Çevirmeni | Kötülük Çiçekleri (1857) · Histoires extraordinaires (çev., 1856) | Paris |
| 9 | **Jules Gabriel Verne** (1828–1905) — Yazar · Macera Bilimkurgusunun Babası | Denizler Altında Yirmi Bin Fersah (1870) | Nantes · Paris · Amiens |

### Bu rafın tamamı BooKomX’te 4 adımda nasıl işler

### 1. İndirilen klasikleri Dosya Yöneticisi’nde düzenleyin

EPUB, FB2 ve PDF dosyalarını Toplu İşlem Listesi’ne alın, SHA-256 yinelenenleri ayıklayın ve tek şablonla adlandırın.

> **Örnek:** pg84-images.epub  →  Shelley M. - Frankenstein [1818].epub

### 2. Baskıları gruplayıp yazarları Katalog’da bağlayın

Poe’nun özgün metni ile Baudelaire çevirisini aynı Eser altında birleştirin, basılı Drakula’yı ekleyin ve graf ilişkilerini kurun.

### 3. Okuyucu’da okuyun, alıntılayın ve değinileri bağlayın

Frankenstein’ı Sepya veya E-Ink temasında açın, Villa Diodati ve Lord Byron bölümünü işaretleyip Byron kartına bağlayın.

### 4. Aylar sonra bağlantıları yeniden keşfedin

Verne veya Drakula okurken Mary Shelley’de Graf’ı veya Geri Bağlantıları açın—alıntılar, çeviriler ve 1816 yılı çevrimdışı olarak anında karşınızda.

<figure>
  <img src="./assets/screenshots/06-knowledge-graph.webp" alt="06. Etkileşimli Bilgi Grafı" />
  <figcaption><strong>06. Etkileşimli Bilgi Grafı</strong> — Yazarlar, eserler, çevirmenler, yerler ve dönemler arasındaki bağları görsel olarak keşfedin.</figcaption>
</figure>

---

<a id="sec-reader"></a>
## 5. Modül 3: Dahili Okuyucu, Çizgi Roman & Alıntı Merkezi

EPUB, FB2/FB3, MOBI, AZW3, KFX, PDF, DjVu, DOCX, ODT, RTF, Markdown, TXT, HTML ve CBZ biçimlerini tek uygulamada okuyun. Yer imleri ve alıntılar yerini korur.

### Tipografi, 12 tema ve 3×3 dokunma bölgeleri

Yazı tipi, satır aralığı, kenar boşluğu, PDF/DjVu kenar kırpma ve 3×3 dokunma ızgarasını ayarlayın.

> 💡 **İpucu:** Okuyucu teması ana uygulamadan bağımsızdır ve düğme özelleştiricisi otomatik olarak aktif sayfa paletine uyar.

### Not katmanları ve hazır alıntılar

Kişisel notlar, çalışma notları ve sözcük listesini katmanlara ayırıp APA, MLA, Chicago, Markdown, BibTeX veya RIS olarak dışa aktarın.

### Çevrimdışı sözlükler (StarDict/DSL), çeviri ve TTS

İnternetsiz StarDict/ABBYY DSL sözlüklerine bakın ve uyku zamanlayıcılı TTS ile kitap dinleyin.

### Katalog ve Bilgi Grafı’na canlı köprü

Okurken bir yazar veya şehir adını seçip “Varlık / Bilgi” ile kartını inceleyin ya da dosyayı değiştirmeden anlamsal not bağlayın.

### Çizgi Roman, Manga RTL ve Webtoon Okuma

CBZ, CBR (resmî salt okunur UnRAR), CB7 ve CBT/CBT.GZ arşivlerini yerleşik okuyucuda akıcı yakınlaştırma, bölüm klasörleri, Manga RTL ve Webtoon şeridiyle okuyun.

**Nasıl yapılır:**
1. ComicInfo.xml içinde <Manga>YesAndRightToLeft</Manga> varsa sağdan sola okuma otomatik açılır.
2. Ayarlardan Sayfalar ↔ Webtoon Şeridi ve Otomatik / LTR / Manga RTL yönünü seçin.
3. Çift sayfada “Kapağı tek göster” seçeneğiyle iç sayfaları basılı dergi gibi hizalayın.

> 💡 **İpucu:** CBR açma işlemi resmî salt okunur RARLAB UnRAR kütüphanesini kullanır (Ayarlar → Açık Kaynak Lisansları).

### “Antik Parşömen Tomarı” Teması ve Güvenli Geri Hareketi

Okuyucuyu 3 katmanlı prosedürel parşömen tomarına dönüştürün; 6 alt tema: Klasik Parşömen, Ortaçağ El Yazması, Eski Harita, Gece Parşömeni, Altın Tezhip ve E-Ink Tomarı.

**Nasıl yapılır:**
1. Okuyucu Ayarları → Tema menüsünden “Antik Tomar” seçeneğine dokunup 6 alt temadan birini seçin.
2. Gündüz, Gece Parşömeni veya E-Ink stilleri arasında dilediğiniz zaman geçiş yapın.
3. Ayarlar, arama veya çekmeceler açıkken Geri tuşu/hareketi kitaptan çıkmak yerine önce açık paneli kapatır.

### Vurgu Araması, Anlamsal Renkler, #Etiketler ve Alıntı Kartları

Okuyucu aramasını “Tam Metin / Vurgular” arasında değiştirin, sayfadaki herhangi bir vurguya dokunarak anında düzenleyin, #etiketler ve 5 renk anlamıyla düzenleyip PNG/SVG Alıntı Kartları oluşturun.

**Nasıl yapılır:**
1. Metni 5 anlamsal renkten biriyle vurgulayın ve notunuza #etiketler ekleyin.
2. Renk değiştirmek, not düzenlemek veya Alıntı Kartı oluşturmak için sayfadaki vurguya dokunun.
3. Aramada “Vurgular” kapsamını seçin veya PNG/SVG Alıntı Kartı kaydedin.

### Anında Akış ve Uyarlanabilir Arka Plan Temizleme (PDF, DjVu ve Çizgi Roman)

Yüzlerce MB boyutundaki PDF, DjVu, CBZ, CBT ve CB7 dosyalarını O(1) akış ve doğrudan canvas çizimiyle milisaniyeler içinde açın, sararmış taramaları hibrit GPU/Worker motoruyla temizleyin.

**Nasıl yapılır:**
1. Herhangi bir PDF, DjVu veya çizgi roman açın — sayfalar tüm dosyayı RAM’e yüklemeden isteğe bağlı açılır.
2. Hızlı çubukta ölçek ön ayarlarını (Genişliğe Sığdır, Yüksekliğe Sığdır, Tam Sayfa, %100) kullanın.
3. Arka Plan Temizleme’de Kapalı, Yumuşak veya Güçlü seçin; eşiği ve modu (Oto, Hızlı GPU, Hassas) ayarlayın.
4. Koyu temalarda kağıt zemini temaya karışır ve koyu metin otomatik ters çevrilir.

> **Örnek:** 180 MB taranmış DjVu ders kitabı 1. sayfayı anında açar; Yumuşak + Oto (GPU) Sepya veya Koyu temada gri dokuyu siler.

> 💡 **İpucu:** Eski E-Ink cihazlarda keskin kontrast ve hızlı sayfa çevirme için filtre varsayılan olarak kapatılır.

### Kitap Tasarım & GlyphArt Stüdyosu, Art Core 7.0 ve Yerleşik .DOC

Rust/WASM Art Core 7.0 ile 3D baş harfler ve sayfa çerçeveleri tasarlayın, yerel alfabe paketleri ekleyin, birleşik yüzdelik kenar boşlukları ayarlayın ve .doc / .doc.zip dosyalarını çevrimdışı okuyun.

**Nasıl yapılır:**
1. Okuyucu ayarlarından Kitap Tasarım & GlyphArt Stüdyosu’nu açıp 3D sarma, kristal optik ve 10 dekor rolünü özelleştirin.
2. Klasik SVG, 3D PBR veya Mevsimsel (10 motif) seçin ve BKA1/BKT1 kodlarıyla stilleri paylaşın.
3. Alfabe paketi yöneticisinde .alphabet.bookomx.zip paketlerini içe aktarın.
4. EPUB, FB2, DOC, PDF, DjVu ve Parşömen için birleşik yüzdelik kenar boşluklarını (%0–25) tek yerden ayarlayın.

> **Örnek:** Art Core 7.0’da Gotik + Kar %40 açın, BKA1 kodunu kopyalayın ve başka bir tablette tek dokunuşla uygulayın.

> 💡 **İpucu:** Eski Microsoft Word .doc ve .doc.zip belgeleri yerleşik OLE2 ayrıştırıcıyla tamamen çevrimdışı açılır.

<figure>
  <img src="./assets/screenshots/07-reader-main.webp" alt="07. Dahili Okuyucu & Antik Parşömen" />
  <figcaption><strong>07. Dahili Okuyucu & Antik Parşömen</strong> — EPUB, FB2, PDF, DjVu, çizgi roman ve mangaları 12 tema (Parşömen ve E-Ink dahil), sözlükler ve TTS ile okuyun.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/08-reader-quotes-hub.webp" alt="08. Yer İmleri, #Etiketler & Alıntı Kartları" />
  <figcaption><strong>08. Yer İmleri, #Etiketler & Alıntı Kartları</strong> — Tüm kütüphanede vurguları arayın, PNG/SVG alıntı kartları oluşturun ve tek dokunuşla sayfaya dönün.</figcaption>
</figure>

---

<a id="sec-formats"></a>
## 6. Desteklenen Biçimler (20+ Kitap, Çizgi Roman & Belge Türü)

<details>
<summary><strong>Tam biçim uyumluluk tablosunu aç</strong></summary>

| Biçim | Oku & Yeniden Adlandır | Etiket & Kapak Düzenle | Dahili Okuyucu |
| --- | :---: | :---: | :---: |
| `EPUB 2 / 3, KEPUB` | Evet | Evet | Evet |
| `FB2, FB2.ZIP, FB3` | Evet | Evet | Evet |
| `MOBI, AZW, AZW3, AZW8 / KFX (unencrypted)` | Evet | Evet | Evet |
| `PDF` | Evet | Evet | Evet |
| `DjVu` | Evet | Salt okunur | Evet |
| `CBZ (ComicInfo.xml)` | Evet | Evet | Evet |
| `CBR (official UnRAR), CB7, CBT, CBA` | Evet | Salt okunur | Evet |
| `Markdown (.md, YAML Frontmatter)` | Evet | Evet | Evet |
| `TXT, RTF, HTML, DOC, DOCX, ODT` | Evet | Salt okunur | Evet |
| `ZIP archives (*.zip)` | Evet | Evet | Evet |

</details>

---

<a id="sec-pricing"></a>
## 7. Şeffaf Lisanslama (Reklamsız)

- İndirmek ve keşfetmek ücretsiz: Klasörlere göz atın, kapak/meta verileri inceleyin, adlandırma önizlemelerini test edin ve harici okuyucularda ücretsiz açın.
- Google Play Billing ile sınırsız tam erişimin kilidini açın:
- — Esnek abonelik (aylık veya yıllık, 3 günlük ücretsiz deneme dahil — istediğiniz zaman iptal edin), VEYA
- — Tek seferlik Ömür Boyu Lisans (Lifetime), yinelenen ücret yok.

### BooKomX v1.0.0

- Çok Panelli Yönetici (2–5 panel, sekme/bölme, Dosyalar/Liste/Önizleme) + Akıllı Yapıştır.
- Kompakt çubuk, yerleşik okuyucu, sözlükler, E-Ink, etiket/kapak stüdyosu ve çevrimdışı OCR.
- Çizgi roman & manga (CBZ, CBR/UnRAR, CB7, CBT, CBA): ComicInfo.xml yazma, Manga RTL & Webtoon.
- SHA-256 kopyalar, .BooKomXTrash ve 40 dil (RTL).
- Antik Parşömen Tomarı (6 stil), vurgu araması, #etiketler, PNG/SVG Alıntı Kartları ve Katalog Alıntıları.

---

<a id="sec-roadmap"></a>
## 8. Yol Haritası & Gelecek Planları

BooKomX uzun vadeli bağımsız bir çevrimdışı kütüphane platformu olarak gelişmeye devam ediyor:

- Knowledge Engine genişlemesi: daha zengin Graf filtreleri, zaman çizelgeleri ve dışa aktarma.
- Ek tipografi ön ayarları, Antik Parşömen stilleri ve Art Core 3D baş harf paketleri.
- OPDS katalogları, ağ klasörleri ve yedekleme araçlarında geliştirmeler.
- YouTube’da adım adım video rehberler (Google Play yayını sonrasında).
- Biçim ayrıştırıcılarında ve 40 dildeki çevirilerde sürekli iyileştirmeler.

---

<a id="sec-companion"></a>
## 9. Hafif Eşlikçi: AeBRen (Ücretsiz)

Yalnızca hızlı çevrimdışı toplu yeniden adlandırma için hafif ve ücretsiz bir araç arıyorsanız eşlikçi uygulamamız **AeBRen**’i (`com.aebren.app`) kullanın. AeBRen şablonlarınız tek dokunuşla BooKomX’e aktarılır.

> **AeBRen (`com.aebren.app`, v1.0.3):** #Gr3y’s Advanced eBook ReNamer (AeBRen), e-kitaplar için hafif bir çevrimdışı dosya yöneticisi ve toplu yeniden adlandırıcıdır. Kitapların iç meta verilerini okur ve koşullu if() formülleriyle temiz dosya adları oluşturur.

<details>
<summary><strong>BooKomX (Amiral Gemisi) vs AeBRen (Ücretsiz Eşlikçi) karşılaştır</strong></summary>

| Özellik | BooKomX (Amiral Gemisi) | AeBRen (Ücretsiz Eşlikçi) |
| --- | --- | --- |
| **Reklamlar** | Sıfır reklam (3 gün ücretsiz deneme veya tek seferlik ömür boyu lisans) | Ücretsiz, rahatsız etmeyen Google AdMob reklamları |
| **Dosya Yöneticisi** | Çok panelli (2–5 panel), Sürükle & Bırak, yerel Çöp Kutusu | Tek panelli çevrimdışı dosya yöneticisi |
| **Toplu Yeniden Adlandırma** | Tüm etiketler, RegEx Atölyesi, özel klasör ağaçları | 6 temel etiket, if() formülleri, yazar klasörleri |
| **Meta Veri, Kapak & OCR** | Dosyada doğrudan düzenleme, kapak stüdyosu, çevrimdışı OCR | Salt okunur görüntüleme + elle yeniden adlandırma |
| **Katalog & Bilgi Grafı** | Eserler/Baskılar/Kişiler/Yerler/Zaman Çizelgesi/Graf + Alıntılar | Dahil değil |
| **Dahili Okuyucu** | EPUB/FB2/PDF/DjVu/Çizgi Roman/Manga, Parşömen, TTS, StarDict | Kitapları harici okuyucuda açar |

</details>

---

<a id="sec-privacy"></a>
## 10. Gizlilik, Güvenlik & DRM Politikası

- %100 yerel. Yalnızca DRM’siz dosyalarla çalışır, DRM’yi asla kaldırmaz veya aşmaz.

📄 [Tam Gizlilik Politikası ve Kullanım Koşullarını (EULA) Oku](./TERMS_AND_PRIVACY.md)

---

<a id="sec-faq"></a>
## 11. Sıkça Sorulan Sorular (SSS) & Destek

<details open>
<summary><strong>SSS yanıtlarını genişlet</strong></summary>

**BooKomX internet veya hesap gerektirir mi?**  
Hayır. Tüm dosya işlemleri, yeniden adlandırma, meta veri, OCR, katalog, Bilgi Grafı ve okuma %100 yerel olarak Android’de çalışır.

**BooKomX DRM kaldırır veya kırar mı?**  
Asla. DRM korumalı dosyalar güvenle atlanır.

**E-Ink okuyucular ve tabletler için uygun mu?**  
Evet. Animasyonsuz yüksek kontrastlı E-Ink temaları ve tabletler için 2–5 panelli uyarlanabilir düzen sunar.

**AeBRen şablonlarımı BooKomX’e aktarabilir miyim?**  
Evet, tek dokunuşla yerel olarak aktarılır.

**Hata bildirimi veya çeviri önerisini nereye göndermeliyim?**  
Doğrudan gr8gr3y@gmail.com adresine e-posta gönderin.

</details>

**Destek ve Geri Bildirim:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

---

*Çeviri notu: olası eksiklikler için özür dileriz — Türkçe yerelleştirme makine çevirisi ile oluşturulmuştur (resmî diller Ukraynaca, Rusça, ABD İngilizcesi ve Hindistan İngilizcesidir).*
