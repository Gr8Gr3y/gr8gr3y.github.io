<!-- BOOKOMX_LANG_BAR_START -->
<p align="center"><a href="./README.md">English</a> &middot; <a href="./README.uk.md">Українська</a> &middot; <a href="./README.ru.md">Русский</a> &middot; <a href="./README.de.md">Deutsch</a> &middot; <a href="./README.es.md">Español</a> &middot; <a href="./README.fr.md">Français</a> &middot; <a href="./README.pt.md">Português</a> &middot; <a href="./README.it.md">Italiano</a> &middot; <a href="./README.pl.md">Polski</a> &middot; <a href="./README.ja.md">日本語</a> &middot; <a href="./README.zh-Hans.md">简体中文</a> &middot; <a href="./README.ko.md">한국어</a> &middot; <a href="./README.ar.md">العربية</a> &middot; <a href="./README.he.md">עברית</a> &middot; <a href="./LANGUAGES.md">🌐 全部 40 種語言</a></p>
<!-- BOOKOMX_LANG_BAR_END -->

<div align="center">

# #Gr3y's BooKomX — Book Kommander eXtended

**專為 Android 打造的全方位離線數位圖書館生態系**  
**多面板檔案管理員 · 中繼資料與 OCR · 藏書目錄與知識圖譜 · 內建閱讀器**

*零廣告 · 免帳號 · 20+ 電子書與漫畫格式 · 40 種語言（含 RTL） · 墨水螢幕最佳化*

> **發佈狀態:** BooKomX（`com.bookomx.app`，v1.0.0）與輕量夥伴 AeBRen（`com.aebren.app`，v1.0.3）已完成測試，正等待 Google Play 上架確認。  
> **支援與回饋:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

![01. 多面板檔案管理員](./assets/screenshots/01-commander-dual-pane.webp)

</div>

---

## 目錄

1. [什麼是 BooKomX 與核心能力](#sec-overview)
2. [模組 1：多面板檔案管理員與批次整理](#sec-files)
3. [模組 2：藏書目錄與 Knowledge Engine](#sec-catalog)
4. [互動式知識圖譜實例](#sec-graph)
5. [模組 3：內建閱讀器、漫畫與金句中心](#sec-reader)
6. [支援格式（20+ 種電子書、漫畫與文件）](#sec-formats)
7. [透明授權（零廣告）](#sec-pricing)
8. [發展藍圖（Roadmap）](#sec-roadmap)
9. [輕量夥伴：AeBRen（免費）](#sec-companion)
10. [隱私、安全與 DRM 政策](#sec-privacy)
11. [常見問題（FAQ）與支援](#sec-faq)

---

<a id="sec-overview"></a>
## 1. 什麼是 BooKomX 與核心能力

**透過 #Gr3y’s BooKomX（Book Kommander eXtended）完全 100% 離線掌控您的數位書庫——專為 Android 手機、平板與 E-Ink 閱讀器打造的電子書檔案管理員、多面板指揮官、批次重新命名工具與中繼資料工作室。**

針對內建儲存空間、SD 卡與 USB OTG 大型書庫打造，BooKomX 直接在本機管理非媒體電子書格式（FB2、FB3、EPUB 2/3、KEPUB、MOBI、AZW/AZW3、未加密 AZW8/KFX、Markdown YAML、PDF、DjVu、漫畫（CBZ、唯讀 UnRAR 的 CBR、CB7、CBT、CBA） 與 *.zip 書籍壓縮檔）——零廣告、零追蹤、免帳號、不上傳雲端。

### 核心檔案管理與多面板指揮官

- 手機多面板指揮官：自由選擇 2–5 個滑動平行分頁，或可調高度的上下分割視窗，支援共用剪貼簿與智慧貼上（貼至任一開啟面板或加入處理清單）。
- 平板與橫向雙欄模式：兩欄各自獨立切換「檔案」（雙資料夾並列瀏覽）、「清單」（批次佇列）與「預覽」（內建即時閱讀器，一鍵全螢幕），支援拖放、儲存裝置切換與最愛。
- 手機精簡工具列：預設純圖示（設定中可開啟文字標籤）、可收合搜尋、全按鈕長按提示、按需展開的操作主控台與全螢幕模式。
- 智慧批次重新命名與 if() 公式：進階標籤（{authors}, {title}, {series}, {series_num}, {year}, {year_origin}, {translators}, {publisher}, {isbn}, {lang}, {genre}, {version}）、Regex Workbench、音譯與互動衝突佇列。
- 多層資料夾自動分類：原地將數千本書籍整理成自訂巢狀目錄樹（如 /{authors}/{series}/{title} ({year})），不重複佔用空間且不靜默覆寫。
- 原地中繼資料與封面工作室：直接在 FB2、FB3、EPUB、KEPUB、MOBI、AZW3、Markdown、PDF 與 CBZ（ComicInfo.xml）檔內編輯標籤、搜尋並替換封面。
- 離線 OCR 與公開書目查詢：擷取文字層、本機扉頁片段 OCR 辨識，或查詢開放書目閘道（SRU / OAI-PMH / Open Library）。
- SHA-256 精確重複搜尋與本機回收筒（.BooKomXTrash）：跨子目錄找出 100% 相同檔案（每組自動保留 ≥ 1 份）；安全移入 .BooKomXTrash（.nomedia）並可依原路徑還原。
- 6 模式離線搜尋（14 欄位）：標準、精確、模糊、相似度、語意（40 語言本體）與混合搜尋。
- 內建閱讀器、主題、E-Ink 與 40 種語言：支援 StarDict/DSL 離線詞典、TTS 與漫畫閱讀（日漫 RTL、條漫長圖）；淺色、深色、招牌 Green Metal 與一鍵 E-Ink 主題；40 種語言（含 RTL）與 JSON 設定備份。
- 古代羊皮紙卷軸（6款風格）與引文知識庫：三層無縫古卷（含夜間與E-Ink）、劃線專屬搜尋、輕點即編、#標籤、PNG/SVG金句卡片，以及目錄「書籤與引文」中心跨書檢索並一鍵跳回原段落。

使用 BooKomX，您不必在專業檔案管理員、嚴謹藏書目錄與舒適閱讀器之間妥協。每個模組皆可獨立開啟、記住上次位置，並完全離線運作。

### 自由切換模組，或直接將書籍送入目標模組

頂部導覽列可在檔案、目錄與閱讀器之間無縫切換，保留資料夾與頁碼；書籍操作鈕會直接開啟該版本。

### 自訂工具列、主題與電子紙閱讀體驗

將少用按鈕移入 (⋮) 選單或隱藏。內建 12 套主題（含 Green Metal 與高對比 E-Ink 模式），減少閃爍與干擾。

> 💡 **小技巧:** 檔案、目錄與閱讀器的按鈕配置各自獨立儲存。

### 預設單一圖示，依需求開啟獨立模組圖示

安裝後僅顯示一個簡潔的 BooKomX 圖示。長按即可使用閱讀器與目錄捷徑，也可隨時於「設定 → 主題」開啟獨立圖示。

### 20+ 格式、離線隱私、輕量夥伴 AeBRen 與支援

BooKomX 100% 離線運作，無廣告、無帳號與追蹤，支援 20+ 種書籍與漫畫格式並尊重 DRM。輕量免費重新命名另提供夥伴應用 AeBRen。

**操作步驟:**
1. 離線支援 EPUB、KEPUB、FB2/FB2.ZIP、FB3、MOBI、AZW/AZW3、KFX/AZW8、PDF、DjVu、CBZ/CBR/CB7/CBT/CBA、DOC/DOCX/ODT/RTF、HTML/MHTML、MD 與 TXT。
2. 透過 JSON 備份匯出或匯入範本、RegEx 與設定。
3. 支援與建議信箱：gr8gr3y@gmail.com。

> 💡 **小技巧:** 所有檔案、目錄、筆記與 OCR 皆嚴格留在您的裝置內。

---

<a id="sec-files"></a>
## 2. 模組 1：多面板檔案管理員與批次整理

在多面板工作區整理下載資料夾、SD 卡與壓縮檔。每次重新命名皆先顯示完整預覽，絕不盲目更動檔案。

### 智慧命名範本與自動分類資料夾

直接讀取電子書內部中繼資料，搭配 if() 條件規則將雜亂檔名整理一致。

> **範例:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")  →  Shelley M./Frankenstein [1818].epub

### 多面板檢視與批次處理清單

同時開啟 2–5 個獨立面板，將分散在不同資料夾的書籍收集到批次清單一次處理，無需複製檔案。

> 💡 **小技巧:** 從批次清單移除只會取消參照，磁碟原檔完好無損。

### SHA-256 精確查重與資源回收筒

以位元組校驗找出完全重複檔案，絕不誤刪不同譯本；多餘副本可安全移至回收筒隨時還原。

### 中繼資料與封面編輯、離線 OCR 與附屬檔

直接編輯 EPUB、FB2、MOBI、AZW3、KFX、PDF 的作者、系列與封面；掃描版支援封面頁離線 OCR。

### 視覺化積木範本編輯器與書目擷取

拖曳彩色積木組合重新命名公式（14 個標籤，含 {translators}、{editors}、{year_origin}、{version}、資料夾分隔 / 與 if() 條件），支援復原/重做、240 位元組 UTF-8 保護與轉寫，或直接從扉頁/版權頁擷取書目。

**操作步驟:**
1. 開啟「視覺化範本編輯器」，拖放積木並檢視即時預覽。
2. 在書籍屬性開啟「從檔案擷取書目」，自動顯示 PDF、DjVu、EPUB、FB2、MOBI、AZW3、KFX 或 MD 扉頁與版權頁。
3. 選取文字或框選掃描區進行離線 OCR，核對 Open Library / Crossref / Wikidata 後點選「儲存並重新命名」。

> **範例:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")

> 💡 **小技巧:** 範本標籤在全部 40 種介面語言中完全一致。

### RegEx 工作台（正規表示式）

批次清除數百個檔案中的網站標記、重複空格與大小寫：4 種範圍、14 個書籍預設、預設 Unicode (/u)、世界文字面板與修飾子（\U、\L、\T、\A...\E）。

**操作步驟:**
1. 開啟 設定 → RegEx 工作台並選擇作用範圍。
2. 套用 14 個預設之一或自行撰寫規則。
3. 在「修改前 → 修改後」即時測試台確認結果。

> **範例:** 規則: \s*\[(?:sample|raw)\]  →  套用範本前自動清除

> 💡 **小技巧:** 「中繼資料欄位」範圍可在 if() 判斷前清除雜訊。

### 14 欄位離線搜尋（6 種模式 + NLU）與儲存裝置

100% 離線搜尋 14 個欄位，提供 6 種模式（標準、精確、模糊、40 語語意本體+BM25、相似、混合）、NLU 篩選與「儲存裝置」清單頁面。

**操作步驟:**
1. 開啟進階搜尋，選擇模式與欄位並檢視命中欄位與相關度 %。
2. 直接在搜尋列輸入條件：排除（-吸血鬼）、語言（lang:zh）、年份（1980-1995、>2015）。
3. 在根目錄點「向上」檢視內部空間、SD 卡與 USB OTG。

> **範例:** 科幻 -吸血鬼 1980-1995 lang:zh  →  離線排序結果

> 💡 **小技巧:** 模糊模式可容忍拼字錯誤，語意模式免聯網即可找到相關題材。

### 漫畫與條漫封存檔 (CBZ / CBR / CB7 / CBT / CBA)

在 AeBRen 與 BooKomX 兩款應用程式中皆可批量整理與重新命名漫畫。支援讀取 ComicInfo.xml、MetronInfo.xml 與 ComicBookInfo 註解，缺少時自動從檔名智慧解析。

**操作步驟:**
1. 加入 CBZ、CBR（內建官方唯讀 UnRAR，支援 RAR4/RAR5）、CB7 (7-Zip)、CBT / CBT.GZ (TAR) 或 CBA 檔案。
2. 確認自動擷取的系列、集數/卷號、標題、作者/繪師、出版社、年份與封面 (FrontCover)。
3. 在 BooKomX 中可直接將 ComicInfo.xml 寫回 .CBZ 且不重壓圖片；CBR、CB7、CBT、CBA 保持唯讀。

> **範例:** {series}/{series} #{series_num} — {title} ({year}).{ext} → 「睡魔/睡魔 #01 — 義人之夢 (1989).cbz」

> 💡 **小技巧:** 需要編輯標籤建議使用 .CBZ。舊式專有 .CBA (ACE) 支援重新命名與查重，閱讀前建議改打包為 .CBZ。

### OPDS 1.2/2.0 書庫、網路儲存與 40 語言設定搜尋

在檔案管理員或閱讀器啟動中心瀏覽 OPDS、WebDAV/Calibre/區網與直連網址，一次複製多種格式，並以 40 語言設定搜尋秒速找到任何選項。

**操作步驟:**
1. 開啟 OPDS / 網路面板或「OPDS 與外部來源」，新增 OPDS 1.2/2.0、WebDAV 或書籍直連網址。
2. 點選「複製」（或複製到剪貼簿 → 開啟本地資料夾 → 貼上），勾選格式與作者/系列子資料夾。
3. 在設定頁搜尋欄輸入關鍵字（例如「邊距」「E-Ink」「OPDS」），立即高亮跳轉至對應項目。

> **範例:** 在 OPDS 書庫選取 5 本書，勾選 EPUB + FB2 並啟用作者/系列子資料夾，自動建立整齊書架。

> 💡 **小技巧:** OPDS 面板採用唯讀安全設計；複製至本地的書籍將立即納入目錄索引與進度追蹤。

<details>
<summary><strong>開啟條件公式 if() 範例</strong></summary>

條件區塊 `if()` 會在書籍沒有系列資訊時自動略過空白括號與分隔符：

```text
{authors} / if({series}, "{series} / {series_num} - ", "") + {title} ({year})
```

| 原始檔名 | 更名結果 |
| --- | --- |
| `download_book_0491_final.fb2.zip` | `Frank Herbert/Dune/01 - Dune (1965).fb2.zip` |
| `standalone_novel_scan_2021.epub` | `Andy Weir/Project Hail Mary (2021).epub` |
| `78231_asimov_foundation2.pdf` | `Isaac Asimov/Foundation/02 - Foundation and Empire (1952).pdf` |

</details>

<figure>
  <img src="./assets/screenshots/02-template-builder.webp" alt="02. 視覺化 if() 公式建構器" />
  <figcaption><strong>02. 視覺化 if() 公式建構器</strong> — 即時預覽條件命名與資料夾樹範本，不殘留空分隔符。</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/03-metadata-and-biblio.webp" alt="03. 中繼資料工作室與離線 OCR" />
  <figcaption><strong>03. 中繼資料工作室與離線 OCR</strong> — 直接寫回檔案標籤與封面，支援書目查詢與離線 OCR。</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/04-batch-preview.webp" alt="04. 安全的更名前後預覽與衝突佇列" />
  <figcaption><strong>04. 安全的更名前後預覽與衝突佇列</strong> — 套用前逐一核對新檔名與路徑，避免誤覆寫。</figcaption>
</figure>

---

<a id="sec-catalog"></a>
## 3. 模組 2：藏書目錄與 Knowledge Engine

資料夾只能將一本書放進一處，而 BooKomX 目錄將「作品」與譯本、版本及紙本／電子藏本分開管理。

### 作品、譯本、版本與紙本藏書整合建檔

將原著、多語譯本、電子檔與書架上的紙本精裝書納入同一張作品卡。

### 一人多別名、多語拼法與多重角色

將筆名與不同語文譯名合併於單一人物卡，並精確記錄作者、譯者、插畫師、編者等角色。

> **範例:** Mary Shelley · 瑪麗·雪萊 · Мэри Шелли → 同一張卡片，零重複。

### 類型化關聯、圖譜探索、時間軸與地理檢視

記錄親屬、文學圈與創作影響，透過互動圖譜、時間軸與地理地圖探索整座藏書庫。

### 智慧合集、語意筆記與書庫醫生

儲存動態篩選、追蹤反向連結（Backlinks），並以書庫醫生安全檢查合併建議。

### 目錄「書籤與引文」中心、完整版本顯示與清晰封面控制

跨書檢視所有書籤與劃線，於閱讀器第4個「引文」分頁與目錄「書籤與引文」專區同步提供；目錄完整顯示全部版本，並防止低解析度封面過度放大失真。

**操作步驟:**
1. 開啟目錄 → 書籤與引文，透過關鍵字、顏色或 #標籤雲跨書檢索。
2. 切換動態流與依書籍分組檢視，並匯出為 Markdown、HTML、TXT 或 JSON。
3. 點擊「在書中開啟」即可精準跳轉至原章節與段落。

<figure>
  <img src="./assets/screenshots/05-catalog-shelf.webp" alt="05. 藏書目錄與智慧書架" />
  <figcaption><strong>05. 藏書目錄與智慧書架</strong> — 將電子書、漫畫、譯本、各版本與紙本書整合在同一本機目錄。</figcaption>
</figure>

---

<a id="sec-graph"></a>
## 4. 互動式知識圖譜實例

### 迪奧達蒂別墅文學圈與科幻橋樑 (1792–1912 · 日內瓦 · 倫敦 · 巴黎 · 巴爾的摩)

1816 年風雨交加的「無夏之年」六月，幾位年輕友人在日內瓦湖畔的迪奧達蒂別墅燭光夜談，相約各自創作鬼故事。短短一週便誕生了《科學怪人》與《吸血鬼》，延伸出親情、翻譯與靈感之網，一路連結至《德古拉》、波特萊爾與儒勒·凡爾納。

**互動式文學關聯圖譜** — 點選任一作家節點，即可查看其關聯人物、代表作、地點與在 BooKomX 中的記錄方式。

```mermaid
graph LR
  godwin["葛德文與沃斯通克拉夫特 (1756–1836)"]
  mary["瑪麗·雪萊 (1797–1851)"]
  percy["珀西·雪萊 (1792–1822)"]
  byron["拜倫勳爵 (1788–1824)"]
  polidori["約翰·波利多里 (1795–1821)"]
  stoker["布萊姆·斯托克 (1847–1912)"]
  poe["愛倫·坡 (1809–1849)"]
  baudelaire["波特萊爾 (1821–1867)"]
  verne["儒勒·凡爾納 (1828–1905)"]
  godwin ---|"父母"| mary
  mary ---|"伴侶與編校"| percy
  byron -->|"迪奧達蒂別墅 1816"| mary
  byron -->|"迪奧達蒂別墅 1816"| percy
  byron -->|"醫師與靈感"| polidori
  polidori -.->|"開啟德古拉先河"| stoker
  mary -.->|"早期科幻脈絡"| verne
  poe -->|"法語翻譯"| baudelaire
  poe -.->|"啟發續作"| verne
```

| # | 直接關聯 | 代表作 | 地點 |
| --- | --- | --- | --- |
| 1 | **威廉·葛德文與瑪麗·沃斯通克拉夫特** (1756–1836) — 思想家 · 父母 | 女權辯護 (1792) | 倫敦 |
| 2 | **瑪麗·沃斯通克拉夫特·雪萊** (1797–1851) — 作家 · 科幻先驅 | 科學怪人 (1818) | 日內瓦(迪奧達蒂別墅) · 倫敦 |
| 3 | **珀西·比希·雪萊** (1792–1822) — 詩人 · 伴侶 · 編者 | 解放了的普羅米修斯 (1820) | 日內瓦 · 義大利 |
| 4 | **喬治·戈登·拜倫** (1788–1824) — 詩人 · 別墅主人 | 恰爾德·哈羅爾德遊記 (1812–1818) | 日內瓦 · 威尼斯 · 邁索隆吉翁 |
| 5 | **約翰·威廉·波利多里** (1795–1821) — 醫生 · 作家 | 吸血鬼 (1819) | 日內瓦 · 倫敦 |
| 6 | **亞伯拉罕·「布萊姆」·斯托克** (1847–1912) — 小說家 | 德古拉 (1897) | 都柏林 · 倫敦 |
| 7 | **愛德嘉·愛倫·坡** (1809–1849) — 作家 · 詩人 · 評論家 | 怪誕與阿拉伯風格故事集 (1840) | 巴爾的摩 · 紐約 |
| 8 | **夏爾·波特萊爾** (1821–1867) — 詩人 · 愛倫·坡譯者 | 惡之華 (1857) · 奇異故事集 (譯, 1856) | 巴黎 |
| 9 | **儒勒·加布里埃爾·凡爾納** (1828–1905) — 作家 · 冒險科幻之父 | 海底兩萬里 (1870) | 南特 · 巴黎 · 亞眠 |

### 四步驟在 BooKomX 整理整架經典

### 1. 在檔案管理員批次整理經典電子書

把 EPUB、FB2、PDF 加入批次清單，以 SHA-256 清除完全重複檔，再依範本統一命名。

> **範例:** pg84-images.epub  →  Shelley M. - Frankenstein [1818].epub

### 2. 在目錄中整合版本並建立人物關聯

將愛倫·坡原著與波特萊爾法譯本歸於同一作品，新增紙本《德古拉》，並建立圖譜關聯。

### 3. 在閱讀器批註摘錄並連結人物

以懷舊棕或電子紙主題閱讀《科學怪人》，標記迪奧達蒂別墅與拜倫段落並連結拜倫卡片。

### 4. 數月後輕鬆重溫整條脈絡

日後閱讀凡爾納或《德古拉》時，開啟瑪麗·雪萊的圖譜或反向連結，摘錄、譯本與 1816 年表離線即現。

<figure>
  <img src="./assets/screenshots/06-knowledge-graph.webp" alt="06. 互動式知識圖譜" />
  <figcaption><strong>06. 互動式知識圖譜</strong> — 以視覺化圖譜探索作者、作品、譯者、地點與時代關聯。</figcaption>
</figure>

---

<a id="sec-reader"></a>
## 5. 模組 3：內建閱讀器、漫畫與金句中心

無需切換應用即可閱讀 EPUB、FB2/FB3、MOBI、AZW3、KFX、PDF、DjVu、DOCX、ODT、RTF、Markdown、TXT、HTML 與 CBZ。調整字級後書籤與摘錄依然精準對位。

### 精細排版、12 套閱讀主題與 3×3 觸控區

微調字體、行距、邊界、PDF/DjVu 裁邊與 3×3 觸控區域及音量鍵翻頁。

> 💡 **小技巧:** 閱讀器主題獨立於主程式，按鈕自訂面板也會自動搭配目前頁面色盤。

### 分層批註與學術引用匯出

將心得、研究筆記與生字分層管理，並匯出 APA、MLA、Chicago、Markdown、BibTeX 或 RIS 引用。

### 離線辭典 (StarDict/DSL)、翻譯與 TTS 朗讀

選字即查本機 StarDict/ABBYY DSL 辭典，並支援附睡眠定時器的 TTS 語音朗讀。

### 直通目錄與知識圖譜

閱讀時選取作家或城市名稱並點選「實體 / 知識」，即可查看卡片或連結語意筆記，不更動原書檔案。

### 漫畫、日漫右翻 (RTL) 與條漫閱讀

在內建閱讀器直接開啟 CBZ、CBR（官方唯讀 UnRAR）、CB7 與 CBT/CBT.GZ，支援滑順縮放、子資料夾章節目錄、日漫由右至左翻頁與無縫條漫捲動。

**操作步驟:**
1. 當 ComicInfo.xml 標記 <Manga>YesAndRightToLeft</Manga> 時，自動啟用由右至左翻頁。
2. 在閱讀設定切換「翻頁模式」↔「條漫捲動」及「自動 / 由左至右 / 日漫由右至左」。
3. 橫向雙頁模式開啟「封面單獨顯示」，讓內頁跨頁與實體書一致。

> 💡 **小技巧:** CBR 解壓縮採用官方唯讀 RARLAB UnRAR 函式庫並完整署名（見 設定 → 開放原始碼授權）。

### 「古代羊皮紙卷軸」主題與安全返回手勢

以三層無縫程序化渲染呈現古卷質感，內建6款子主題：經典羊皮紙、中世紀手抄本、古地圖、夜間羊皮紙、鎏金飾邊與 E-Ink 墨水卷軸。

**操作步驟:**
1. 開啟閱讀器設定 → 主題，點擊「古代卷軸」展開6款子主題。
2. 隨時於日間、夜間羊皮紙或 E-Ink 模式間切換。
3. 當設定、搜尋或抽屜面板開啟時，返回鍵與返回手勢會先關閉面板，不會直接退出書籍。

### 劃線專屬搜尋、語意色彩、#標籤與金句卡片

將書籤與劃線化為知識庫。閱讀器搜尋支援「全文 / 劃線」切換；輕點頁面劃線即可就地編輯；以 #標籤與5種語意色彩分類，並匯出 PNG/SVG 金句卡片。

**操作步驟:**
1. 選取文字以5種語意色彩劃線，並在筆記加入 #標籤。
2. 輕點內文中的劃線即可換色、編輯筆記、製作金句卡片或刪除。
3. 將搜尋切至「劃線」，或輸出 PNG/SVG 金句卡片分享保存。

### 即時串流載入與自適應去背景（PDF、DjVu 與漫畫）

透過 O(1) 分段串流讀取與零複製 canvas 直繪，毫秒級開啟數百 MB 的 PDF、DjVu、CBZ、CBT、CB7 檔案，並以 GPU/Worker 混合引擎清除泛黃掃描底色。

**操作步驟:**
1. 開啟任意 PDF、DjVu 或漫畫壓縮檔，頁面按需載入，無須將整本書解壓至記憶體。
2. 在快捷列切換縮放預設（符合寬度、符合高度、整頁、100%），適配手機、平板或雙頁檢視。
3. 於「移除背景」選擇關閉、柔和或強力，微調閾值並切換處理模式（自動、快速 GPU 或精確）。
4. 切換深色或夜間主題時，紙張背景自動融入主題底色，深色文字自動反相顯示。

> **範例:** 180 MB 的 DjVu 掃描教材瞬間開啟第 1 頁；啟用「柔和 + 自動 (GPU)」可去除灰底雜訊並融入棕褐或深色主題。

> 💡 **小技巧:** 在舊款墨水螢幕（E-Ink）裝置上預設自動停用去背景，以保持銳利對比與極速翻頁。

### 書籍裝幀與藝術首字工作室、Art Core 7.0 與原生 .DOC 支援

使用 Rust/WASM Art Core 7.0 製作 3D 裝飾首字與頁面邊框，匯入在地化字母包，統一調整百分比邊距，並離線閱讀傳統 .doc / .doc.zip 文件。

**操作步驟:**
1. 從閱讀器設定開啟「書籍裝幀與 GlyphArt 工作室」，自訂 3D 藤蔓纏繞、寶石光學與 10 種頁面裝飾角色。
2. 選擇經典 SVG、3D PBR 或季節主題（10 種紋樣），複製/貼上精簡的 BKA1/BKT1 令牌即可跨裝置同步設計。
3. 於字母包管理器匯入 .alphabet.bookomx.zip 套件。
4. 一次調整統一百分比邊距（0–25%），同步套用於 EPUB、FB2、DOC、PDF、DjVu 與古卷模式。

> **範例:** 在 Art Core 7.0 啟用「哥德 + 積雪 40%」，複製 BKA1 令牌即可於另一台平板一鍵套用。

> 💡 **小技巧:** 內建純淨 OLE2 解析器，無須外部辦公軟體即可離線開啟經典 Word .doc 與 .doc.zip 檔案。

<figure>
  <img src="./assets/screenshots/07-reader-main.webp" alt="07. 內建閱讀器與古羊皮卷" />
  <figcaption><strong>07. 內建閱讀器與古羊皮卷</strong> — 閱讀 EPUB、FB2、PDF、DjVu、漫畫與日漫，支援 12 主題（含羊皮卷與 E-Ink）、辭典與 TTS。</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/08-reader-quotes-hub.webp" alt="08. 書籤、#標籤與金句卡片中心" />
  <figcaption><strong>08. 書籤、#標籤與金句卡片中心</strong> — 跨書搜尋畫線筆記，製作 PNG/SVG 金句卡片並一鍵跳回原頁。</figcaption>
</figure>

---

<a id="sec-formats"></a>
## 6. 支援格式（20+ 種電子書、漫畫與文件）

<details>
<summary><strong>開啟完整格式相容性矩陣</strong></summary>

| 格式 | 讀取與更名 | 編輯標籤與封面 | 內建閱讀器 |
| --- | :---: | :---: | :---: |
| `EPUB 2 / 3, KEPUB` | 支援 | 支援 | 支援 |
| `FB2, FB2.ZIP, FB3` | 支援 | 支援 | 支援 |
| `MOBI, AZW, AZW3, AZW8 / KFX (unencrypted)` | 支援 | 支援 | 支援 |
| `PDF` | 支援 | 支援 | 支援 |
| `DjVu` | 支援 | 唯讀 | 支援 |
| `CBZ (ComicInfo.xml)` | 支援 | 支援 | 支援 |
| `CBR (official UnRAR), CB7, CBT, CBA` | 支援 | 唯讀 | 支援 |
| `Markdown (.md, YAML Frontmatter)` | 支援 | 支援 | 支援 |
| `TXT, RTF, HTML, DOC, DOCX, ODT` | 支援 | 唯讀 | 支援 |
| `ZIP archives (*.zip)` | 支援 | 支援 | 支援 |

</details>

---

<a id="sec-pricing"></a>
## 7. 透明授權（零廣告）

- 免費下載與探索：免費瀏覽資料夾、檢視封面與中繼資料、測試重命名預覽並以外部閱讀器開啟書籍。
- 透過 Google Play Billing 解鎖全部無限功能：
- — 彈性自動續訂方案（月繳或年繳，享 3 天免費試用，隨時可於 Google Play 取消），或
- — 一次性終身授權（Lifetime），無任何續費支出。

### BooKomX v1.0.0

- 手機多面板指揮官：2–5 滑動分頁或上下分割＋智慧貼上目標選擇。
- 精簡手機工具列：預設純圖示、可收合搜尋、操作主控台切換與全按鈕長按提示。
- 平板雙欄三模式（檔案 / 清單 / 預覽）、內建閱讀器、離線詞典與一鍵 E-Ink 模式。
- 原地中繼資料/封面編輯、離線 OCR、SHA-256 重複搜尋、.BooKomXTrash 與 40 語言（含 RTL）。
- 漫畫支援（CBZ/CBR/CB7/CBT/CBA，唯讀 UnRAR）：CBZ ComicInfo.xml 寫回、日漫 RTL 與條漫模式。
- 古代羊皮紙卷軸（6款）、劃線搜尋、#標籤、PNG/SVG金句卡片及目錄書籤與引文中心。

---

<a id="sec-roadmap"></a>
## 8. 發展藍圖（Roadmap）

BooKomX 將持續以長期獨立離線圖書館平台的方向演進：

- 擴展 Knowledge Engine：更豐富的圖譜篩選、時間軸與匯出功能。
- 更多排版預設、古羊皮卷風格與 Art Core 3D 首字放大組。
- 強化 OPDS 書庫、網路資料夾與備份還原工具。
- YouTube 步驟教學影片（將於 Google Play 上架後推出）。
- 持續改進各格式解析器與 40 種語言在地化品質。

---

<a id="sec-companion"></a>
## 9. 輕量夥伴：AeBRen（免費）

若您只需要輕量免費的離線批次更名工具，可使用夥伴應用 **AeBRen**（`com.aebren.app`）。AeBRen 的命名範本可一鍵轉移至 BooKomX。

> **AeBRen (`com.aebren.app`, v1.0.3):** #Gr3y’s Advanced eBook ReNamer (AeBRen) 是專為電子書打造的輕量離線檔案管理員與批次重新命名工具。它讀取書籍內部中繼資料，並用條件公式 if() 組合整齊乾淨的檔名。

<details>
<summary><strong>比較 BooKomX（旗艦版）與 AeBRen（免費夥伴）</strong></summary>

| 功能 | BooKomX（旗艦應用） | AeBRen（免費夥伴） |
| --- | --- | --- |
| **廣告** | 零廣告（3 天免費試用或一次性終身授權） | 免費，含克制的 Google AdMob 廣告 |
| **檔案管理** | 多面板（2–5 面板）、拖放、本機回收桶 | 單面板離線檔案管理員 |
| **批次更名** | 完整標籤、RegEx 工坊、自訂多層資料夾樹 | 6 個核心標籤、if() 公式、作者資料夾 |
| **中繼資料、封面與 OCR** | 直接寫回檔案、封面工作室、離線 OCR 與書目查詢 | 唯讀檢視＋手動更名 |
| **藏書目錄與知識圖譜** | 作品/版本/人物/地點/時間軸/圖譜＋金句中心 | 不含 |
| **內建閱讀器** | EPUB/FB2/PDF/DjVu/漫畫/日漫、古羊皮卷、TTS、StarDict | 使用外部閱讀器開啟 |

</details>

---

<a id="sec-privacy"></a>
## 10. 隱私、安全與 DRM 政策

- 100% 本機優先。僅支援無 DRM 保護檔案，絕不移除或繞過 DRM 保護。

📄 [閱讀完整隱私權政策與使用條款（EULA）](./TERMS_AND_PRIVACY.md)

---

<a id="sec-faq"></a>
## 11. 常見問題（FAQ）與支援

<details open>
<summary><strong>展開常見問題解答</strong></summary>

**使用 BooKomX 需要網路或帳號嗎？**  
不需要。所有檔案操作、更名、中繼資料、OCR、目錄、知識圖譜與閱讀皆 100% 於本機離線執行。

**BooKomX 會破解或移除 DRM 嗎？**  
絕不。受 DRM 保護的檔案會安全略過。

**適合 E-Ink 閱讀器與平板嗎？**  
非常適合，內建無動畫高對比 E-Ink 主題與平板 2–5 面板配置。

**可以把 AeBRen 的範本轉移到 BooKomX 嗎？**  
可以，一鍵於本機匯入。

**如何回報錯誤或翻譯建議？**  
請直接寄信至 gr8gr3y@gmail.com。

</details>

**支援與回饋:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

---

*翻譯提示與致歉：繁體中文介面由機器翻譯建立，對於可能包含的不準確之處我們深感抱歉（官方在地化為烏克蘭文、俄文、美式英文與印度英文）。*
