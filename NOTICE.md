# NOTICE — Llicències i components de tercers

## Codi del tema — MIT

**MIT** — vegeu [LICENSE](LICENSE). © 2026 Joan Linux Martínez.

Cobreix tot el que hi ha en aquest repositori: les plantilles de Hugo
(`layouts/**`), els fulls d'estil i scripts (`assets/**`), les metadades del
tema (`theme.toml`), el lloc d'exemple (`exampleSite/**`) i la documentació.

**No** cobreix, i no es distribueix aquí:

- el contingut del blog original (textos, cròniques i pàgines);
- les fotografies i imatges del blog original;
- la marca ni la identitat visual originals: el nom «Pocallum»,
  «blog.pocallum.cat», el logotip i el favicon.

Els textos que el tema genera per defecte (peu, descripcions SEO, `llms.txt`,
pàgina 404…) són parametritzables a `[params]` — vegeu el README.

## Codi del tema

**MIT** — vegeu [LICENSE](LICENSE). © 2026 Joan Linux Martínez.

## Tipografies (`static/fonts/`)

Es distribueixen amb el tema perquè funcioni d'entrada, amb les seves
llicències originals (text complet a [`static/fonts/OFL.txt`](static/fonts/OFL.txt)):

| Fitxer | Família | Autor / copyright | Llicència |
|--------|---------|-------------------|-----------|
| `inter-400/500/600/700.woff2` | Inter | © 2020 The Inter Project Authors | SIL OFL 1.1 |
| `syne-variable.woff2` | Syne | © 2019 The Syne Project Authors | SIL OFL 1.1 |
| `ibm-plex-sans-condensed-regular/bold.woff2` | IBM Plex Sans Condensed | © 2019 IBM Corp. (IBM Plex és marca d'IBM Corp.) | SIL OFL 1.1 |
| `chicago-flf.woff2` | ChicagoFLF | Robin Casady | Domini públic |

Si no les vols, esborra la carpeta: el tema funciona igual amb les fonts del
sistema (perdràs la tipografia de disseny).

## Serveis i eines que el tema *usa* però **no** inclou

| Eina | Llicència | Ús |
|------|-----------|-----|
| [Hugo](https://gohugo.io) (extended) | Apache 2.0 | Generador del lloc |
| [Pagefind](https://pagefind.app) | MIT | Índex de cerca (`npx pagefind --site public`) |
| [giscus](https://giscus.app) | MIT | Comentaris (servei extern, opcional — `params.giscus*`) |
| [GoatCounter](https://www.goatcounter.com) | EUPL 1.2 modificada | Analítica sense cookies (opcional — `params.goatcounterSite`; el `count.js` es carrega del CDN `gc.zgo.at`) |

## Imatges d'exemple (`exampleSite/`)

Totes les imatges d'`exampleSite/static/` són **degradats generats per al
projecte** (placeholders) i es poden fer servir o esborrar lliurement.

## Marques

El nom «Pocallum» i «blog.pocallum.cat», el logotip i el favicon originals del
blog **no** formen part d'aquest tema ni es poden reutilitzar. El lloc
d'exemple fa servir un logotip i un favicon de mostra.