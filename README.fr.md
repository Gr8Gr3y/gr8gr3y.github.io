<!-- BOOKOMX_LANG_BAR_START -->
<p align="center"><a href="./README.md">English</a> &middot; <a href="./README.uk.md">Українська</a> &middot; <a href="./README.ru.md">Русский</a> &middot; <a href="./README.de.md">Deutsch</a> &middot; <a href="./README.es.md">Español</a> &middot; <strong>Français</strong> &middot; <a href="./README.pt.md">Português</a> &middot; <a href="./README.it.md">Italiano</a> &middot; <a href="./README.pl.md">Polski</a> &middot; <a href="./README.ja.md">日本語</a> &middot; <a href="./README.zh-Hans.md">简体中文</a> &middot; <a href="./README.ko.md">한국어</a> &middot; <a href="./README.ar.md">العربية</a> &middot; <a href="./README.he.md">עברית</a> &middot; <a href="./LANGUAGES.md">🌐 Les 40 langues</a></p>
<!-- BOOKOMX_LANG_BAR_END -->

<div align="center">

# #Gr3y's BooKomX — Book Kommander eXtended

**Écosystème hors ligne complet pour bibliothèques numériques sur Android**  
**Gestionnaire multi-panneaux · Métadonnées & OCR · Catalogue & Graphe · Lecteur intégré**

*Sans pub · Sans compte · 20+ formats livres & BD · 40 langues (incl. RTL) · Prêt pour E-Ink*

> **Statut de sortie:** BooKomX (`com.bookomx.app`, v1.0.0) et son compagnon léger AeBRen (`com.aebren.app`, v1.0.3) ont terminé leurs tests et attendent la confirmation de publication sur Google Play.  
> **Support & retours:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

![01. Gestionnaire de fichiers multi-panneaux](./assets/screenshots/01-commander-dual-pane.webp)

</div>

---

## Table des matières

1. [Présentation de BooKomX et fonctions clés](#sec-overview)
2. [Module 1 : Gestionnaire multi-panneaux et organisation par lots](#sec-files)
3. [Module 2 : Catalogue de bibliothèque et Knowledge Engine](#sec-catalog)
4. [Graphe de connaissances interactif : étude de cas](#sec-graph)
5. [Module 3 : Lecteur intégré, BD/Mangas et Hub de citations](#sec-reader)
6. [Formats pris en charge (20+ types de livres, BD et documents)](#sec-formats)
7. [Licence transparente (Sans publicité)](#sec-pricing)
8. [Feuille de route et perspectives](#sec-roadmap)
9. [Compagnon léger : AeBRen (Gratuit)](#sec-companion)
10. [Confidentialité, sécurité et politique DRM](#sec-privacy)
11. [Foire aux questions (FAQ) et support](#sec-faq)

---

<a id="sec-overview"></a>
## 1. Présentation de BooKomX et fonctions clés

**Prenez le contrôle total et 100 % hors ligne de votre bibliothèque numérique avec #Gr3y’s BooKomX (Book Kommander eXtended) — gestionnaire de fichiers eBook, commandeur multi-volets, renommeur par lots et studio de métadonnées pour téléphones, tablettes et liseuses Android.**

Conçu pour les grandes collections sur mémoire interne, cartes SD et USB OTG, BooKomX gère les formats non multimédias (FB2, FB3, EPUB 2/3, KEPUB, MOBI, AZW/AZW3, AZW8/KFX non chiffrés, Markdown YAML, PDF, DjVu, BD & mangas (CBZ, CBR via UnRAR lecture seule, CB7, CBT, CBA) et archives *.zip) directement sur l’appareil — sans pub, sans suivi, sans compte et sans envoi cloud.

### GESTION DE FICHIERS ET COMMANDEUR MULTI-VOLETS 

- Commandeur multi-volets sur téléphone : Choisissez entre 2–5 onglets parallèles par glissement OU un écran scindé Haut/Bas ajustable, avec presse-papiers partagé et Collage intelligent vers tout panneau ou la Liste.
- Commandeur 2 volets sur tablette et paysage : Basculez chaque volet entre Fichiers (deux dossiers côte à côte), Liste (file par lots) et Aperçu (liseuse intégrée avec plein écran en un geste), plus glisser-déposer, stockages et favoris.
- Barre mobile compacte : Icônes seules par défaut sur mobile (libellés optionnels), recherche repliable, info-bulles par appui long sur chaque bouton, Console d’actions à la demande et mode Plein écran.
- Renommage par lots et formules if() : Balises étendues ({authors}, {title}, {series}, {series_num}, {year}, {year_origin}, {translators}, {publisher}, {isbn}, {lang}, {genre}, {version}), Regex Workbench, translittération et file de conflits.
- Tri automatique multi-niveaux : Réorganisez des milliers de livres sur place en arborescences personnalisées (ex. /{authors}/{series}/{title} ({year})).
- Édition directe des métadonnées et couvertures : Modifiez les balises et remplacez les couvertures directement dans FB2, FB3, EPUB, KEPUB, MOBI, AZW3, Markdown, PDF et CBZ (ComicInfo.xml).
- OCR hors ligne et catalogues ouverts : Extraction de texte, OCR local sur pages de titre et interrogation de catalogues ouverts (SRU / OAI-PMH / Open Library).
- Doublons exacts SHA-256 et Corbeille locale (.BooKomXTrash) : Détectez les copies 100 % identiques en protégeant au moins un exemplaire par groupe ; supprimez vers .BooKomXTrash (.nomedia) et restaurez au chemin exact.
- Recherche hors ligne 6 modes (14 champs) : Standard, Exacte, Floue, Similarité, Sémantique (40 langues) et Hybride.
- Liseuse intégrée, thèmes, E-Ink et 40 langues : Lecture plein écran ou en Aperçu avec dictionnaires StarDict/DSL, TTS & BD/mangas (Manga RTL, bande Webtoon) ; thèmes clairs, sombres, Green Metal et E-Ink en un geste ; 40 langues (dont RTL) et sauvegarde JSON.
- Parchemin ancien (6 styles) & Base de citations : Parchemin procédural 3 couches (Nuit et E-Ink inclus), recherche de surlignages, édition directe, #tags, Cartes de citation PNG/SVG et hub « Marque-pages & citations » du Catalogue avec saut précis.

BooKomX vous évite de choisir entre un vrai gestionnaire de fichiers, un catalogue savant et une liseuse confortable. Chaque module s’ouvre séparément, conserve votre position et fonctionne entièrement hors ligne.

### Passer d’un module à l’autre ou transmettre un livre

La barre supérieure bascule entre Fichiers, Catalogue et Lecteur sans perdre votre dossier, votre recherche ni votre page. Les boutons contextuels (« Lire », « Catalogue », « Ajouter à la liste ») ouvrent exactement le livre sélectionné.

**Comment faire:**
1. Touchez la barre supérieure pour naviguer entre les trois modules.
2. Utilisez « Lire » ou « Catalogue » sur un livre précis pour ouvrir cette édition.
3. Appuyez sur Retour pour revenir exactement où vous vous étiez arrêté.

> 💡 **Astuce:** Un appui long sur n’importe quel bouton affiche une infobulle claire.

### Barres d’outils, 12 thèmes et confort E-Ink

Déplacez les outils secondaires dans le menu « ⋮ » ou masquez-les. Douze thèmes — dont Green Metal et des modes E-Ink monochromes sans animation — protègent vos yeux.

**Comment faire:**
1. Ouvrez Paramètres → Barres d’outils ou « Personnaliser les boutons » dans tout menu « ⋮ ».
2. Sur liseuse E-Ink, activez E-Ink Mono ou E-Ink Gris dans Paramètres → Thème.

### Une seule icône par défaut, raccourcis de modules au choix

À l’installation, seule l’icône principale BooKomX apparaît. Un appui long révèle Lecteur et Catalogue via App Shortcuts, et vous pouvez activer des icônes séparées à tout moment.

**Comment faire:**
1. Maintenez l’icône BooKomX enfoncée pour lancer Lecteur ou Catalogue ou les glisser sur l’écran d’accueil.
2. Activez ou masquez les icônes séparées dans Paramètres → Thème → Icônes de l’application et des modules.

### 20+ formats, confidentialité hors ligne, compagnon AeBRen et support

BooKomX fonctionne 100 % hors ligne sans publicité, sans compte ni suivi sur 20+ formats de livres et bandes dessinées, en respectant les DRM. Pour un renommage léger, découvrez le compagnon gratuit AeBRen.

**Comment faire:**
1. Organisez et lisez EPUB, KEPUB, FB2/FB2.ZIP, FB3, MOBI, AZW/AZW3, KFX/AZW8, PDF, DjVu, CBZ/CBR/CB7/CBT/CBA, DOC/DOCX/ODT/RTF, HTML/MHTML, MD et TXT.
2. Sauvegardez et transférez vos modèles, règles RegEx et réglages en JSON.
3. Support et retours par e-mail : gr8gr3y@gmail.com.

> 💡 **Astuce:** Fichiers, catalogue, notes et OCR restent strictement sur votre appareil.

---

<a id="sec-files"></a>
## 2. Module 1 : Gestionnaire multi-panneaux et organisation par lots

Rangez vos Téléchargements, cartes SD et sous-dossiers grâce à plusieurs panneaux indépendants. BooKomX affiche un aperçu exact avant tout renommage et protège vos originaux.

### Renommage par modèles et conditions if()

Transformez « 18492_final_scan.fb2 » en nom clair à partir des métadonnées internes, avec des règles if() évitant de créer des dossiers de série vides.

> **Exemple:** if({authors}, {authors} + "/")if({series}, {series} + "/"){title}if({year}, " [" + {year} + "]")  →  Shelley M./Frankenstein [1818].epub

### Multi-panneaux et Liste de traitement

Ouvrez 2 à 5 panneaux indépendants et rassemblez des livres depuis plusieurs dossiers dans la Liste de traitement sans dupliquer les fichiers.

> 💡 **Astuce:** Retirer un élément de la liste supprime uniquement le lien ; le fichier reste intact sur le stockage.

### Doublons exacts SHA-256 et Corbeille sécurisée

Repérez les copies identiques octet par octet grâce au hachage SHA-256 sans jamais confondre deux traductions ou éditions, et restaurez au besoin depuis la Corbeille.

### Métadonnées, couvertures, OCR hors ligne et fichiers sidecar

Modifiez tags et couvertures directement dans EPUB, FB2, MOBI, AZW3, KFX et PDF, appliquez l’OCR hors ligne sur les pages de titre scannées et enregistrez un fichier .bookomx.json pour les autres formats.

### Éditeur visuel par blocs et extraction bibliographique

Assemblez vos formules en glissant des blocs colorés (14 balises dont {translators}, {editors}, {year_origin}, {version}, séparateur / et if()) avec Annuler/Rétablir, limite UTF-8 de 240 octets et translittération, ou extrayez la bibliographie des pages de titre.

**Comment faire:**
1. Ouvrez l’Éditeur de modèles, glissez les blocs et vérifiez l’aperçu en direct.
2. Depuis les propriétés du livre, ouvrez l’extraction bibliographique pour PDF, DjVu, EPUB, FB2, MOBI, AZW3, KFX ou MD.
3. Surlignez le texte ou cadrez une zone pour l’OCR hors ligne, interrogez Open Library / Crossref / Wikidata / Archive.org / SRU / OpenAlex / OAI-PMH puis touchez « Enregistrer et renommer ».

> **Exemple:** if({authors}, {authors} + "/")if({series}, {series} + "/" + if({series_num}, {series_num} + " - ")){title}if({year}, " [" + {year} + "]")

> 💡 **Astuce:** Les balises système sont identiques dans les 40 langues de l’interface.

### Atelier RegEx (Expressions régulières)

Nettoyez les mentions de sites, doubles espaces et casses sur des centaines de fichiers : 4 portées, 14 préréglages de livres, Unicode (/u), palette d’écritures du monde et modificateurs (\U, \L, \T, \A...\E).

**Comment faire:**
1. Ouvrez Paramètres → Atelier RegEx et choisissez la portée : Métadonnées, Fichiers + dossiers, Nom seul ou Dossiers seuls.
2. Sélectionnez un des 14 préréglages ou composez votre règle avec la palette.
3. Testez le résultat en direct sur le banc Avant → Après.

> **Exemple:** Motif : \s*\[(?:sample|raw)\]  →  nettoyé avant la formule

> 💡 **Astuce:** La portée « Métadonnées » supprime le bruit avant l’évaluation de if().

### Recherche hors ligne sur 14 champs (6 modes + NLU) et Stockages

Recherchez 100 % hors ligne dans 14 champs selon 6 modes (Standard, Exact, Flou, Sémantique BM25 en 40 langues, Similarité, Hybride) avec filtres NLU et écran dédié « Supports de stockage ».

**Comment faire:**
1. Ouvrez la Recherche avancée, choisissez mode et champs, et consultez le % de pertinence.
2. Ajoutez des filtres dans la requête : exclusions (-vampire), langue (lang:fr) et années (1980-1995, >2015).
3. Remontez à la racine pour afficher la mémoire interne, les cartes SD et l’USB OTG.

> **Exemple:** space opera -vampire 1980-1995 lang:fr  →  résultats hors ligne classés

> 💡 **Astuce:** Le mode Flou tolère les fautes de frappe et le mode Sémantique relie les thèmes sans internet.

### BD & Manga (CBZ, CBR, CB7, CBT, CBA)

Organisez et renommez par lots vos BD et mangas aux côtés de vos livres dans AeBRen et BooKomX. Les métadonnées proviennent de ComicInfo.xml, MetronInfo.xml et des commentaires ComicBookInfo.

**Comment faire:**
1. Ajoutez des archives CBZ, CBR (RAR4/RAR5 via UnRAR en lecture seule), CB7 (7-Zip), CBT / CBT.GZ (TAR) ou CBA.
2. Vérifiez Série, Numéro, Titre, Scénariste/Dessinateur, Éditeur, Année et Couverture (FrontCover).
3. Dans BooKomX, enregistrez ComicInfo.xml directement dans les .CBZ sans recompresser les images ; CBR, CB7, CBT et CBA restent en lecture seule.

> **Exemple:** {series}/{series} #{series_num} — {title} ({year}).{ext} → « Sandman/Sandman #01 — Sleep of the Just (1989).cbz »

> 💡 **Astuce:** Privilégiez .CBZ pour éditer ComicInfo.xml. Les anciennes archives .CBA (ACE) sont reconnues pour le renommage ; reconvertissez-les en .CBZ pour la lecture.

### Catalogues OPDS 1.2/2.0, stockage réseau et recherche dans les paramètres (40 langues)

Parcourez les flux OPDS, serveurs WebDAV/Calibre/LAN et URL directes depuis le Commander ou l’accueil du lecteur, copiez plusieurs formats et retrouvez tout réglage instantanément.

**Comment faire:**
1. Ouvrez le panneau OPDS / Réseau ou Accueil lecteur → OPDS et sources pour ajouter OPDS 1.2/2.0, WebDAV ou une URL.
2. Appuyez sur Copier (ou Presse-papiers → dossier local → Coller), choisissez vos formats et les sous-dossiers Auteur/Série.
3. Dans Paramètres, saisissez un mot-clé (« marges », « E-Ink », « OPDS ») pour accéder directement à l’option surlignée.

> **Exemple:** Sélectionnez 5 livres dans un catalogue OPDS, cochez EPUB + FB2 et activez les sous-dossiers Auteur/Série.

> 💡 **Astuce:** Les panneaux OPDS restent en lecture seule par sécurité ; les fichiers copiés rejoignent aussitôt votre catalogue local.

<details>
<summary><strong>Ouvrir un exemple de formule conditionnelle if()</strong></summary>

Les blocs conditionnels `if()` masquent automatiquement les séparateurs vides lorsqu’un livre n’a pas de série :

```text
{authors} / if({series}, "{series} / {series_num} - ", "") + {title} ({year})
```

| Nom d’origine | Résultat |
| --- | --- |
| `download_book_0491_final.fb2.zip` | `Frank Herbert/Dune/01 - Dune (1965).fb2.zip` |
| `standalone_novel_scan_2021.epub` | `Andy Weir/Project Hail Mary (2021).epub` |
| `78231_asimov_foundation2.pdf` | `Isaac Asimov/Foundation/02 - Foundation and Empire (1952).pdf` |

</details>

<figure>
  <img src="./assets/screenshots/02-template-builder.webp" alt="02. Constructeur visuel de formules if()" />
  <figcaption><strong>02. Constructeur visuel de formules if()</strong> — Créez des règles conditionnelles de nommage et de dossiers avec aperçu instantané sans séparateurs superflus.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/03-metadata-and-biblio.webp" alt="03. Studio de métadonnées et OCR hors ligne" />
  <figcaption><strong>03. Studio de métadonnées et OCR hors ligne</strong> — Modifiez tags et couvertures directement dans le fichier, consultez la bibliographie ou utilisez l’OCR hors ligne.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/04-batch-preview.webp" alt="04. Aperçu Avant / Après et gestion des conflits" />
  <figcaption><strong>04. Aperçu Avant / Après et gestion des conflits</strong> — Vérifiez chaque nom et chemin avant le renommage par lots, sans risque d’écrasement.</figcaption>
</figure>

---

<a id="sec-catalog"></a>
## 3. Module 2 : Catalogue de bibliothèque et Knowledge Engine

Un dossier n’offre qu’un seul emplacement. Le Catalogue BooKomX distingue Œuvre → Traduction → Édition → Fichier ou livre papier, reliés aux auteurs, traducteurs et villes.

### Œuvres, traductions, éditions et exemplaires papier

Recensez vos livres papier aux côtés de vos EPUB et PDF sous une même Œuvre afin de voir traductions, ISBN et copies disponibles au même endroit.

### Une personne, plusieurs noms, langues et rôles

Regroupez pseudonymes et graphies étrangères sur une seule fiche et distinguez les rôles (Auteur, Traducteur, Illustrateur, Éditeur).

> **Exemple:** Mary Shelley · Mary Wollstonecraft Godwin · Мэри Шелли → une seule fiche unifiée.

### Relations typées, Graphe, Chronologie et Géographie

Enregistrez liens familiaux, amitiés, influences, traductions et lieux historiques, puis parcourez-les visuellement sur le Graphe, la Chronologie ou par lieu.

### Collections intelligentes, Backlinks et Library Doctor

Créez des vues dynamiques, retrouvez chaque note citant un auteur et lancez Library Doctor pour vérifier les liens et doublons en toute sécurité.

### Hub « Marque-pages & citations » du catalogue, toutes les éditions et couvertures nettes

Retrouvez tous vos marque-pages et citations de la bibliothèque dans le 4e onglet « Citations » de la liseuse et dans la section « Marque-pages & citations » du Catalogue. Toutes les éditions sont affichées et l’agrandissement excessif des petites couvertures est limité.

**Comment faire:**
1. Ouvrez Catalogue → Marque-pages & citations pour rechercher dans tous vos livres par mot-clé, couleur ou nuage de #tags.
2. Alternez entre Fil chronologique et Par livre, ou exportez en Markdown, HTML, TXT ou JSON.
3. Touchez « Ouvrir dans le livre » pour revenir directement au passage exact dans la liseuse.

<figure>
  <img src="./assets/screenshots/05-catalog-shelf.webp" alt="05. Catalogue et étagères intelligentes" />
  <figcaption><strong>05. Catalogue et étagères intelligentes</strong> — Réunissez e-books, BD, traductions, éditions et livres papier dans un même catalogue local.</figcaption>
</figure>

---

<a id="sec-graph"></a>
## 4. Graphe de connaissances interactif : étude de cas

### Le cercle de la Villa Diodati et le pont vers la science-fiction (1792–1912 · Genève · Londres · Paris · Baltimore)

En juin 1816 — « l’année sans été » — de jeunes amis réunis à la bougie à la Villa Diodati, au bord du lac Léman, se mirent au défi d’écrire des histoires de fantômes. En une semaine naquirent Frankenstein et Le Vampire, tissant des liens de famille, de traduction et d’influence jusqu’à Dracula, Charles Baudelaire et Jules Verne.

**Graphe interactif des liens littéraires** — Touchez un écrivain pour afficher ses liens directs, son œuvre clé, ses lieux et son rôle dans BooKomX.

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
  godwin ---|"Parents"| mary
  mary ---|"Époux & éditeur"| percy
  byron -->|"Villa Diodati, 1816"| mary
  byron -->|"Villa Diodati, 1816"| percy
  byron -->|"Médecin & inspiration"| polidori
  polidori -.->|"Précurseur de Dracula"| stoker
  mary -.->|"Filiation science-fiction"| verne
  poe -->|"Traduit en français par"| baudelaire
  poe -.->|"A inspiré une suite"| verne
```

| # | Liens directs | Œuvre clé | Lieux |
| --- | --- | --- | --- |
| 1 | **William Godwin & Mary Wollstonecraft** (1756–1836) — Philosophes · Parents | Défense des droits de la femme (1792) | Londres |
| 2 | **Mary Wollstonecraft Shelley** (1797–1851) — Autrice · Pionnière de la SF | Frankenstein (1818) | Genève (Villa Diodati) · Londres |
| 3 | **Percy Bysshe Shelley** (1792–1822) — Poète · Époux · Éditeur | Prométhée délivré (1820) | Genève · Italie |
| 4 | **George Gordon, Lord Byron** (1788–1824) — Poète · Hôte de la Villa Diodati | Le Pèlerinage de Childe Harold (1812–1818) | Genève · Venise · Missolonghi |
| 5 | **John William Polidori** (1795–1821) — Médecin · Écrivain | Le Vampire (1819) | Genève · Londres |
| 6 | **Abraham « Bram » Stoker** (1847–1912) — Romancier | Dracula (1897) | Dublin · Londres |
| 7 | **Edgar Allan Poe** (1809–1849) — Écrivain · Poète · Critique | Contes grotesques et arabesques (1840) | Baltimore · New York |
| 8 | **Charles Baudelaire** (1821–1867) — Poète · Traducteur de Poe | Les Fleurs du mal (1857) · Histoires extraordinaires (trad., 1856) | Paris |
| 9 | **Jules Gabriel Verne** (1828–1905) — Auteur · Aventures & SF | Vingt mille lieues sous les mers (1870) | Nantes · Paris · Amiens |

### Comment cette étagère fonctionne dans BooKomX en 4 étapes

### 1. Nettoyez vos classiques dans Fichiers

Placez vos EPUB, FB2 et PDF dans la Liste de traitement, éliminez les doublons SHA-256 et renommez tout proprement en une passe.

> **Exemple:** poe_fr_1856_scan.pdf  →  Poe E. A. - Histoires extraordinaires (trad. Baudelaire) [1856].pdf

### 2. Regroupez les éditions et reliez les auteurs

Placez l’original anglais de Poe et la traduction de Baudelaire sous la même Œuvre, ajoutez votre Dracula papier et créez les liens du graphe.

### 3. Lisez, citez et reliez les mentions dans le Lecteur

Ouvrez Frankenstein en thème Sépia ou E-Ink, surlignez le passage sur la Villa Diodati et Lord Byron, puis reliez-le à la fiche de Byron.

### 4. Retrouvez tout des mois plus tard

En lisant Jules Verne ou Dracula, ouvrez le Graphe ou les Backlinks de Mary Shelley : citations, traductions et repères de 1816 s’affichent aussitôt hors ligne.

<figure>
  <img src="./assets/screenshots/06-knowledge-graph.webp" alt="06. Graphe de connaissances interactif" />
  <figcaption><strong>06. Graphe de connaissances interactif</strong> — Explorez visuellement les liens entre auteurs, œuvres, traducteurs, lieux et époques.</figcaption>
</figure>

---

<a id="sec-reader"></a>
## 5. Module 3 : Lecteur intégré, BD/Mangas et Hub de citations

Lisez EPUB, FB2/FB3, MOBI, AZW3, KFX, PDF, DjVu, DOCX, ODT, RTF, MD, TXT, HTML et CBZ sans changer d’application. Signets, citations et liens restent ancrés même si vous changez de police.

### Typographie, 12 thèmes de lecture et gestes 3×3

Réglez police, interligne, marges, rognage PDF/DjVu et zones tactiles 3×3 pour lire aisément d’une seule main.

> 💡 **Astuce:** La personnalisation des boutons dans le Lecteur adopte automatiquement la palette de votre thème de lecture actif.

### Couches d’annotations et export de citations

Classez notes personnelles, d’étude et de langue par couches indépendantes et exportez vos citations en APA, MLA, Chicago, Markdown, BibTeX ou RIS.

### Dictionnaires hors ligne (StarDict/DSL), traduction et TTS

Consultez des dictionnaires locaux, traduisez des passages et écoutez vos livres en synthèse vocale TTS avec minuteur de veille.

### Passerelle directe vers le Catalogue et le Graphe

Sélectionnez un écrivain ou un lieu dans votre lecture pour ouvrir sa fiche Catalogue et ancrer une note sémantique sans modifier le fichier du livre.

### Lecture BD, Manga RTL et Bande Webtoon

Lisez CBZ, CBR (UnRAR officiel en lecture seule), CB7 et CBT/CBT.GZ dans le lecteur intégré avec zoom fluide, chapitres par sous-dossiers et modes Manga RTL et Webtoon.

**Comment faire:**
1. Si ComicInfo.xml indique <Manga>YesAndRightToLeft</Manga>, la lecture de droite à gauche s’active automatiquement.
2. Passez dans les réglages de Pages à Bande Webtoon verticale sans coupure, ou forcez Auto / LTR / Manga RTL.
3. Activez la double page paysage avec « Couverture seule » pour respecter l’alignement imprimé.

> 💡 **Astuce:** Le décodage CBR repose sur la bibliothèque officielle RARLAB UnRAR en lecture seule (Paramètres → Licences open source).

### Thème « Parchemin ancien » et geste Retour sécurisé

Transformez votre liseuse en parchemin procédural à 3 couches (rouleau supérieur, feuille texturée, rouleau inférieur) avec 6 sous-thèmes : Parchemin classique, Manuscrit médiéval, Carte ancienne, Parchemin nocturne, Or enluminé et Parchemin E-Ink.

**Comment faire:**
1. Ouvrez Paramètres de la liseuse → Thème et touchez « Parchemin ancien » pour afficher les 6 sous-thèmes.
2. Passez d’un style lumineux au Parchemin nocturne ou au contraste E-Ink à tout moment.
3. Lorsque les paramètres, la recherche ou un tiroir sont ouverts, le bouton ou geste Retour ferme d’abord le panneau actif sans quitter votre livre.

> 💡 **Astuce:** La texture du parchemin défile naturellement avec le texte tandis que les rouleaux restent parfaitement alignés.

### Recherche de surlignages, couleurs sémantiques, #tags et cartes de citation

Exploitez vos marque-pages et surlignages comme une base de connaissances. Basculez la recherche entre « Texte intégral » et « Surlignages », touchez un passage surligné pour l’éditer sur place, classez par #tags et 5 couleurs sémantiques, et créez des Cartes de citation (PNG/SVG).

**Comment faire:**
1. Surlignez un extrait dans l’une des 5 couleurs sémantiques et ajoutez des #tags dans votre note.
2. Touchez un surlignage sur la page pour changer sa couleur, modifier la note, générer une Carte de citation ou le supprimer.
3. Basculez la recherche sur « Surlignages » ou exportez une Carte de citation visuelle en PNG ou SVG.

> 💡 **Astuce:** La recherche couvre à la fois les passages cités, vos notes et vos #tags, 100 % hors ligne.

### Streaming instantané et suppression adaptative de fond (PDF, DjVu & BD)

Ouvrez des fichiers PDF, DjVu, CBZ, CBT et CB7 de plusieurs centaines de Mo en quelques millisecondes grâce au streaming O(1) et nettoyez les scans jaunis via le moteur hybride GPU/Worker.

**Comment faire:**
1. Ouvrez un PDF, DjVu ou archive BD : chaque page est chargée à la demande sans saturer la mémoire.
2. Utilisez les préréglages d’échelle (Largeur, Hauteur, Page entière, 100 %) adaptés au téléphone ou à la tablette.
3. Activez Suppression du fond (Désactivé, Doux ou Strict), réglez le seuil et choisissez Auto, Rapide (GPU) ou Précis.
4. En thème sombre, le papier s’efface dans le fond et l’encre s’inverse automatiquement pour un confort nocturne optimal.

> **Exemple:** Un manuel DjVu scanné de 180 Mo affiche la page 1 immédiatement ; Doux + Auto (GPU) élimine le grain gris en Sépia ou Sombre.

> 💡 **Astuce:** Sur les liseuses E-Ink anciennes, le filtre est désactivé par défaut pour préserver la netteté et la réactivité.

### Studio Design & Lettrines, Art Core 7.0 et .DOC natif

Créez des lettrines 3D et cadres de page via Rust/WASM Art Core 7.0, importez des packs d’alphabets localisés, unifiez vos marges en pourcentage et lisez les anciens fichiers .doc / .doc.zip hors ligne.

**Comment faire:**
1. Ouvrez le Studio Design & GlyphArt dans le lecteur pour régler l’enroulement 3D, les gemmes optiques et 10 rôles décoratifs.
2. Choisissez SVG classique, 3D PBR ou Saisonnier (10 motifs) et échangez vos préréglages par jetons BKA1/BKT1.
3. Importez des packs .alphabet.bookomx.zip pour des lettrines adaptées à votre écriture.
4. Réglez les marges unifiées (0–25 %) pour EPUB, FB2, DOC, PDF, DjVu et Parchemin.

> **Exemple:** Activez Gothique + Neige 40 % dans Art Core 7.0, copiez le jeton BKA1 et appliquez-le sur une autre tablette en un geste.

> 💡 **Astuce:** Les fichiers Word .doc et .doc.zip s’ouvrent hors ligne grâce au parseur OLE2 intégré sans suite bureautique externe.

<figure>
  <img src="./assets/screenshots/07-reader-main.webp" alt="07. Lecteur intégré et Parchemin Ancien" />
  <figcaption><strong>07. Lecteur intégré et Parchemin Ancien</strong> — Lisez EPUB, FB2, PDF, DjVu, BD et mangas avec 12 thèmes (dont Parchemin et E-Ink), dictionnaires et synthèse vocale TTS.</figcaption>
</figure>

<figure>
  <img src="./assets/screenshots/08-reader-quotes-hub.webp" alt="08. Signets, #tags et Cartes de citations" />
  <figcaption><strong>08. Signets, #tags et Cartes de citations</strong> — Recherchez vos surlignages dans toute la bibliothèque, générez des cartes PNG/SVG et revenez à la page en un clic.</figcaption>
</figure>

---

<a id="sec-formats"></a>
## 6. Formats pris en charge (20+ types de livres, BD et documents)

<details>
<summary><strong>Ouvrir la matrice complète des formats</strong></summary>

| Format | Lecture et renommage | Édition tags & couverture | Lecteur intégré |
| --- | :---: | :---: | :---: |
| `EPUB 2 / 3, KEPUB` | Oui | Oui | Oui |
| `FB2, FB2.ZIP, FB3` | Oui | Oui | Oui |
| `MOBI, AZW, AZW3, AZW8 / KFX (unencrypted)` | Oui | Oui | Oui |
| `PDF` | Oui | Oui | Oui |
| `DjVu` | Oui | Lecture seule | Oui |
| `CBZ (ComicInfo.xml)` | Oui | Oui | Oui |
| `CBR (official UnRAR), CB7, CBT, CBA` | Oui | Lecture seule | Oui |
| `Markdown (.md, YAML Frontmatter)` | Oui | Oui | Oui |
| `TXT, RTF, HTML, DOC, DOCX, ODT` | Oui | Lecture seule | Oui |
| `ZIP archives (*.zip)` | Oui | Oui | Oui |

</details>

---

<a id="sec-pricing"></a>
## 7. Licence transparente (Sans publicité)

- Gratuit à installer et explorer : Parcourez vos dossiers, consultez métadonnées et couvertures, testez les aperçus de renommage et ouvrez dans des liseuses externes gratuitement.
- Débloquez tous les outils illimités via Google Play Billing :
- — Abonnement flexible (mensuel ou annuel avec essai gratuit de 3 jours — résiliable à tout moment), OU
- — Licence à vie (Lifetime) en paiement unique sans frais récurrents.

### BooKomX v1.0.0

- Commandeur multi-volets (2–5 volets, onglets/scindé, Fichiers/Liste/Aperçu) + Collage intelligent.
- Barre compacte, liseuse intégrée, dictionnaires, E-Ink, édition métadonnées/couvertures et OCR local.
- BD & mangas (CBZ, CBR/UnRAR, CB7, CBT, CBA) : écriture ComicInfo.xml, Manga RTL & Webtoon.
- Doublons SHA-256, .BooKomXTrash et 40 langues (RTL).
- Parchemin ancien (6 styles), recherche de surlignages, #tags, Cartes de citation PNG/SVG & hub Citations du Catalogue.

---

<a id="sec-roadmap"></a>
## 8. Feuille de route et perspectives

BooKomX est développé sur le long terme comme plateforme de bibliothèque 100 % hors ligne :

- Enrichissement du Knowledge Engine : filtres de graphe avancés, frises chronologiques et exports.
- Nouveaux réglages typographiques, styles Parchemin et packs de lettrines 3D Art Core.
- Amélioration des catalogues OPDS, dossiers réseau et outils de sauvegarde.
- Tutoriels vidéo pas à pas sur YouTube (disponibles après la publication Google Play).
- Améliorations continues des analyseurs de formats et des traductions dans 40 langues.

---

<a id="sec-companion"></a>
## 9. Compagnon léger : AeBRen (Gratuit)

Si vous n’avez besoin que d’un renommeur par lots hors ligne gratuit et léger, utilisez notre compagnon **AeBRen** (`com.aebren.app`). Vos modèles AeBRen se transfèrent vers BooKomX en un geste.

> **AeBRen (`com.aebren.app`, v1.0.3):** #Gr3y’s Advanced eBook ReNamer (AeBRen) est un gestionnaire de fichiers hors ligne léger et un renommeur par lots conçu pour les livres numériques. Il lit les métadonnées internes et crée des noms propres grâce aux formules conditionnelles if().

<details>
<summary><strong>Comparer BooKomX (Phare) et AeBRen (Compagnon gratuit)</strong></summary>

| Fonctionnalité | BooKomX (Application phare) | AeBRen (Compagnon gratuit) |
| --- | --- | --- |
| **Publicité** | Sans pub (essai 3 jours ou licence à vie unique) | Gratuit avec publicité discrète AdMob |
| **Gestionnaire de fichiers** | Multi-panneaux (2 à 5), Glisser-déposer, Corbeille locale | Gestionnaire hors ligne simple panneau |
| **Renommage par lots** | Toutes les balises, atelier RegEx, arborescences personnalisées | 6 balises clés, formules if(), dossiers d’auteurs |
| **Métadonnées, couvertures & OCR** | Édition directe dans le fichier, studio couverture, OCR hors ligne | Lecture seule + renommage manuel du fichier |
| **Catalogue & Graphe** | Œuvres/Éditions/Personnes/Lieux/Chronologie/Graphe + Citations | Non inclus |
| **Lecteur intégré** | EPUB/FB2/PDF/DjVu/BD/Manga, Parchemin, TTS, StarDict | Ouvre les livres dans un lecteur externe |

</details>

---

<a id="sec-privacy"></a>
## 10. Confidentialité, sécurité et politique DRM

- 100 % local. Fonctionne uniquement avec des fichiers sans DRM et ne contourne jamais les DRM.

📄 [Lire la Politique de confidentialité et les Conditions (EULA)](./TERMS_AND_PRIVACY.md)

---

<a id="sec-faq"></a>
## 11. Foire aux questions (FAQ) et support

<details open>
<summary><strong>Afficher les réponses de la FAQ</strong></summary>

**BooKomX nécessite-t-il une connexion Internet ou un compte ?**  
Non. Toutes les opérations fichiers, renommages, métadonnées, OCR, catalogue, graphe et lecture fonctionnent 100 % localement sur Android.

**BooKomX supprime-t-il les protections DRM ?**  
Jamais. Les fichiers protégés par DRM sont détectés et ignorés en toute sécurité.

**BooKomX est-il adapté aux liseuses E-Ink et tablettes ?**  
Oui. Des thèmes E-Ink à fort contraste sans animations et un mode multi-panneaux (2–5) sont intégrés.

**Puis-je transférer mes modèles depuis AeBRen ?**  
Oui. BooKomX importe localement vos modèles AeBRen en un tap.

**Comment signaler un bug ou proposer une correction de traduction ?**  
Écrivez directement au développeur à gr8gr3y@gmail.com.

</details>

**Support & retours:** [gr8gr3y@gmail.com](mailto:gr8gr3y@gmail.com)

---

*Avertissement sur la traduction : nous nous excusons pour d’éventuelles imprécisions ; la localisation française a été générée par traduction automatique (les localisations officielles sont l’ukrainien, le russe, l’anglais US et l’anglais d’Inde).*
