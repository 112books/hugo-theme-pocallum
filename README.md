# hugo-theme-pocallum

Tema [Hugo](https://gohugo.io) per a un blog personal de fotografia, en català.
És el tema del blog [blog.pocallum.cat](https://blog.pocallum.cat), extret com a
tema reutilitzable.

**Llicència:** MIT (vegeu [LICENSE](LICENSE) i [NOTICE.md](NOTICE.md)).
El **codi** és lliure; la marca i els continguts del blog original **no** hi són.

## Vista prèvia

![Portada del lloc d'exemple: mosaic cronològic de les últimes entrades](images/screenshot.png)

*El lloc d'exemple (`exampleSite/`): portada amb el mosaic cronològic de les últimes entrades.*

## Què inclou

- Portada amb **mosaic cronològic** de les últimes 8 entrades + comptadors animats
  (posts, paraules, càmeres, etiquetes).
- **Arxiu** «túnel del temps» per anys i mesos (`/arxiu/`).
- **Taxonomies** de primera classe: categories (càmeres i òptiques) i etiquetes,
  amb índexs a `/categories/` i `/tags/`, i termes a `/category/<slug>/` i `/tag/<slug>/`.
- **Cerca** amb [Pagefind](https://pagefind.app) a `/cerca/`.
- **Single** amb hero, tira de miniatures de les altres entrades, enllaç a àlbum,
  CTA de contacte, **lightbox** i vídeos incrustats automàticament (Vimeo i
  YouTube — només enganxant la URL).
- **SEO** centralitzat (`partials/seo.html`): títol, description, robots,
  canonical, Open Graph, Twitter Cards, JSON-LD (`WebSite`, `BlogPosting`,
  `BreadcrumbList`, `Organization`, `Person`, `CollectionPage`, `ItemList`).
- **`llms.txt`** i **`llms-full.txt`** (conveni per a cercadors d'IA).
- RSS a `/feed.xml`, `robots.txt` propi (amb crawlers d'IA permesos),
  `sitemap.xml` i **pàgina 404** amb les 3 últimes entrades.
- Suport de **comentaris giscus**, **analítica GoatCounter** i un **dashboard
  d'estadístiques** (plantilles a `layouts/home.statstitles.json`).
- Accessibilitat: skip-link, `aria-*`, focus visible, `prefers-reduced-motion`.

## Instal·lació

Requisits: **Hugo extended ≥ 0.158** (provat amb 0.164 i 0.168). El tema fa
servir `hugo.Data` (des de 0.156) i la clau de configuració `locale` (des de
0.158) perquè el build surti sense cap avís de depreciació.

```bash
# A) submòdul de git (recomanat)
git submodule add https://github.com/112books/hugo-theme-pocallum.git themes/hugo-theme-pocallum

# B) copiar la carpeta
git clone https://github.com/112books/hugo-theme-pocallum.git themes/hugo-theme-pocallum
```

Al `hugo.toml` del teu lloc:

```toml
theme = "hugo-theme-pocallum"
```

Pots arrencar amb el lloc d'exemple:

```bash
hugo server -D -s exampleSite --themesDir ../..
```

## Configuració (`hugo.toml`)

### Estructura mínima

```toml
baseURL = "https://el-meu-blog.cat/"
title   = "El meu blog"
theme   = "hugo-theme-pocallum"
locale  = "ca"            # Hugo >= 0.158 (abans: languageCode)
defaultContentLanguage = "ca"
timeZone = "Europe/Madrid"
summaryLength = 70
enableRobotsTXT = true

[pagination]
  pagerSize = 12

[taxonomies]
  category = "categories"
  tag      = "tags"

[permalinks]
  posts = "/:year/:month/:day/:slug/"
  [permalinks.term]
    tags       = "/tag/:slug"
    categories = "/category/:slug"
  [permalinks.taxonomy]
    tags       = "/tags"
    categories = "/categories"

[markup.goldmark.renderer]   # necessari si els posts porten HTML incrustat
  unsafe = true
```

Per tenir `llms.txt`, `llms-full.txt` i `/stats/titles.json`, afegeix:

```toml
[outputs]
  home    = ["HTML", "RSS", "llms", "llmsfull", "statstitles"]
  section = ["HTML", "RSS"]
  taxonomy = ["HTML"]

[outputFormats]
  [outputFormats.RSS]
    baseName = "feed"
  [outputFormats.llms]
    baseName   = "llms"
    mediaType  = "text/plain"
    isPlainText = true
  [outputFormats.llmsfull]
    baseName   = "llms-full"
    mediaType  = "text/plain"
    isPlainText = true
  [outputFormats.statstitles]
    mediaType  = "application/json"
    baseName   = "titles"
    path       = "stats"
    isPlainText = true
    notAlternative = true
```

### Paràmetres (`[params]`)

| Paràmetre | Què és | Exemple |
|-----------|--------|---------|
| `author` | Nom complet (schema, peu, RSS) | `"Nom Cognom"` |
| `description` | Descripció del lloc (meta description per defecte) | `"Fotografia i viatges"` |
| `brand` | Nom curt (peu, descripcions SEO, schema, llms) | `"El meu blog"` |
| `brandDomain` | Text del logotip tipogràfic (capçalera, peu, 404, portada) | `"el-meu-blog.cat"` |
| `tagline` | Lema del peu | `"Fotografia i viatges"` |
| `heroEyebrow` | Text sobre el títol gran de la portada | `"Fotografia des del 2026"` |
| `heroSub` | Subtítol gran de la portada (pot portar HTML) | `'Foto<span class="home-hero-amp">&amp;</span>viatges<span class="home-hero-bang">!</span>'` |
| `authorShort` | Nom curt del CTA final dels posts | `"Nom"` |
| `authorRole` | Rol al CTA i a llms | `"fotògraf"` |
| `authorBio` | Biografia curta per a `llms-full.txt` | `"fotògraf a Barcelona"` |
| `contactEmail` | Correu del CTA i de la pàgina de contacte (obfuscat) | `"hola@exemple.cat"` |
| `webPare` | URL del web principal/professional (schema, llms, contacte) | `"https://exemple.cat"` |
| `webPareLabel` | Etiqueta de l'enllaç al web principal | `"exemple.cat"` |
| `webPareContact` | Ruta de contacte dins del web principal | `"contacte/"` |
| `defaultOgImage` | Imatge per defecte (OG i fons de pàgines si no hi ha `imatgeFons`) | `"/media/portada.jpg"` |
| `imatgesWebp` | Serveix variants `.webp` adjacents si existeixen | `true` |
| `legacyImageBase` | Prefix d'imatges antigues (llegat WordPress); buit = desactivat | `"https://antic.cat/wp-content/"` |
| `goatcounterSite` | Codi de lloc de GoatCounter; buit = sense analítica | `"meu-blog"` |
| `giscusRepo`, `giscusRepoId`, `giscusCategoryId` | Comentaris giscus; buits = sense comentaris | — |
| `instagram`, `facebook` | Xarxes (peu i `sameAs`) | `"https://instagram.com/…"` |
| `poweredBy`, `poweredByUrl`, `poweredByServices` | Crèdit del peu; `poweredBy` buit = no surt | `"La meva empresa"` |
| `llmsIntro` | Entradeta de `llms.txt` / `llms-full.txt` | — |

### Menús

```toml
[[menus.main]]
  name   = "Inici"
  url    = "/"
  weight = 1
[[menus.main]]
  name   = "Arxiu"
  url    = "/arxiu/"
  weight = 2
[[menus.main]]
  name   = "Càmeres"
  url    = "/categories/"
  weight = 3
```

## Contingut

### Posts (`content/posts/*.md`)

```yaml
---
title: "Títol de l'entrada"
date: 2026-10-08T10:11:00+01:00    # l'hora ordena posts del mateix dia
slug: "titol-de-lentrada"          # opcional: es genera del títol
description: "Breu descripció per a Google (màx. 155 caràcters)."
categories: ["la-meva-camera"]
tags: ["analògica", "Barcelona"]
thumbnail: "/media/foto-miniatura.jpg"      # llistats i mosaic
thumbnail_alt: "Descripció de la miniatura"
image: "/media/foto-principal.jpg"          # capçalera del post
image_alt: "Descripció de la foto de capçalera"
album_url: "https://photos.app.goo.gl/…"    # opcional
draft: false
---

Text en Markdown. Imatges: ![descripció](/media/foto.jpg)

Vídeos: enganxa la URL de Vimeo o YouTube tota sola en una línia.
```

### Pàgines

| Fitxer | `layout` | Què fa |
|--------|----------|--------|
| `content/about.md` | `about` | Pàgina amb fons a pantalla completa |
| `content/contact.md` | `contact` | Correu + enllaç al formulari del web principal |
| `content/cerca.md` | `cerca` | Cercador Pagefind + núvol de categories |
| `content/arxiu/_index.md` | (per defecte) | Activa `/arxiu/` (túnel del temps) |
| `content/_index.md` | (per defecte) | Portada (camp `imatgeFons`) |

Les pàgines porten `imatgeFons:` al frontmatter per triar la foto de fons
(si no n'hi ha, s'usa `params.defaultOgImage`).

### Imatges

- Posa les imatges a `static/media/` → es publiquen a `/media/`.
- El tema anuncia `<picture>` amb WebP `-800.webp` / `-2500.webp` **només si els
  fitxers existeixen**; si no, serveix el JPG original. Per generar-los:
  `cwebp -q 85 -resize 2500 0 foto.jpg -o foto-2500.webp`.
- Opcional: `data/imatges_dim.json` amb `{"/media/foto.jpg": [amplada, alçada]}`
  per al `srcset`.
- Pàgina 404: posa una foto a `static/images/404.jpg`.
- Favicon i logotip: `static/favicon.ico` i `static/images/logo.svg`.

## Cerca (Pagefind)

```bash
hugo --minify
npx --yes pagefind@1.5.2 --site public   # crea public/pagefind/
```

## Comentaris (giscus) i analítica (GoatCounter)

- **giscus:** activa Discussions al repo, instal·la l'app a giscus.app i omple
  `giscusRepo`, `giscusRepoId` i `giscusCategoryId`.
- **GoatCounter:** crea el lloc a goatcounter.com i posa el codi a
  `params.goatcounterSite`. El tema no carrega cap altra eina de tercers.

## Publicació

Qualsevol hosting estàtic (GitHub Pages, Netlify, un Apache amb rsync…):

```bash
hugo --minify && npx pagefind --site public
# puja public/ al docroot
```

Si el servidor és Apache, pots copiar les regles útils (redirect HTTP→HTTPS,
`ErrorDocument 404`, MIME de `.webp`, headers de seguretat) del repositori del
blog original: `static/.htaccess`.

## Llicència i crèdits

- Codi: **MIT** ([LICENSE](LICENSE)).
- Tipografies: Inter, Syne i IBM Plex Sans Condensed (**SIL OFL 1.1**) i
  ChicagoFLF (**domini públic**) — [`static/fonts/OFL.txt`](static/fonts/OFL.txt).
- Eines: Hugo (Apache 2.0), Pagefind (MIT), giscus (MIT), GoatCounter (EUPL 1.2
  modificada). Vegeu [NOTICE.md](NOTICE.md).

Fet per [Joan Linux Martínez](https://pocallum.cat) ·
[LinuxBCN.com](https://linuxbcn.com) a partir del blog
[blog.pocallum.cat](https://blog.pocallum.cat).
