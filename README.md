# giuseppefrattura.com

Sorgente del sito personale e blog di **Giuseppe Frattura**, disponibile online all'indirizzo [https://www.giuseppefrattura.com](https://www.giuseppefrattura.com).

Il sito raccoglie articoli su sviluppo software, intelligenza artificiale, homelab e fotografia, oltre a una sezione dedicata ai progetti personali e ai collegamenti principali.

## Caratteristiche principali

- Sito statico sviluppato con **Astro 7** (`output: "static"`).
- Blog in Markdown con paginazione, feed RSS ([`/feed.xml`](https://www.giuseppefrattura.com/feed.xml)), `sitemap.xml` e indice JSON statico (`/api/posts.json`).
- Sezione dedicata ai **Progetti** (`src/data/projects/`).
- Tema chiaro/scuro gestito senza runtime di framework client-side.
- Supporto sperimentale a **WebMCP** (`document.modelContext` e form dichiarativo di ricerca sul blog).
- Ottimizzazione automatica delle immagini in WebP tramite `astro:assets`.
- Deploy automatizzato su **AWS S3 + CloudFront** tramite GitHub Actions (`.github/workflows/astro.yml`), con controlli pre-deploy su HTML, metadati, redirect e link.

## Struttura del progetto

```text
/
├── public/                 # Asset statici serviti direttamente (favicon, robots.txt, ecc.)
├── scripts/                # Script di verifica build e regole CloudFront
├── src/
│   ├── components/         # Componenti Astro riutilizzabili
│   ├── data/
│   │   ├── assets/         # Immagini locali ottimizzate in build
│   │   ├── blog-posts/     # Articoli del blog in Markdown
│   │   └── projects/       # Schede dei progetti personali
│   ├── layouts/            # Layout base delle pagine
│   ├── lib/                # Utility (query post, remark plugin, WebMCP)
│   └── pages/              # Route del sito (home, blog, progetti, links, uauaua, feed, sitemap)
└── package.json
```

## Comandi principali

Tutti i comandi vanno eseguiti dalla radice del repository:

| Comando | Descrizione |
| :--- | :--- |
| `npm install` | Installa le dipendenze |
| `npm run dev` | Avvia il server di sviluppo locale |
| `npm run build` | Compila il sito statico nella cartella `./dist/` |
| `npm run preview` | Avvia l'anteprima locale della build generata |
| `npm run check:site` | Valida pagine generate, metadati, sitemap, feed RSS e asset locali |
| `npm run check:infra` | Esegue i test sulla configurazione CloudFront/redirect |

## Aggiornamento di Astro

```bash
npx @astrojs/upgrade
```
