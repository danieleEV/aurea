# Aurea

Generatore di **mandala** e forme astratte nel browser: un clic e ottieni un disegno unico, con simmetria regolabile al tocco. Funziona offline ed è installabile come app (PWA) su telefono e desktop.

Nessuna dipendenza, nessuna build: è un singolo file HTML.

**[Apri Aurea →](https://danieleev.github.io/aurea/)**

<p align="center">
  <img src="docs/screenshot-desktop.png" alt="Aurea su desktop" width="720">
</p>
<p align="center">
  <img src="docs/screenshot-mobile.png" alt="Aurea su telefono" width="300">
</p>

Pannello **Regola**: ogni manopola aggiorna il disegno in tempo reale, e il link che copi lo riproduce identico.

<p align="center">
  <img src="docs/screenshot-panel.png" alt="Pannello dei parametri" width="720">
</p>

## Cosa fa

- **Genera casuale** — un disegno nuovo, con seme e parametri tutti diversi (anche `Spazio`/`N`)
- **Da colorare** — versione solo contorno, pensata per la stampa e le matite
- **Forma → Astratto** (nel pannello) — composizioni geometriche non radiali
- **Trascina** con il dito/mouse per cambiare la simmetria (due dita sul touch)
- **PNG** — esporta il disegno in alta risoluzione
- **Stampa** — apre il dialogo di stampa (anche "Salva come PDF")
- **⚙︎ Parametri** — pannello con: settori, bande, ripetizioni, pieni, specchio, merletto, intreccio, raggi, cornice, tratto, stile dei motivi e palette
- **Colori** — rileva sfondo e inchiostri realmente usati nel disegno e mostra un color picker per ciascuno; **Cambia colori** (anche `C`) propone una variante armoniosa con contrasto garantito
- **Link** — URL condivisibile che riapre esattamente lo stesso disegno (seme e parametri nell'URL)
- Installabile come app, con service worker per l'uso offline

Tutto avviene in locale: nessun server, nessun dato inviato, nessun tracciamento.

## Uso

Apri `index.html` nel browser. In alternativa servilo con un qualsiasi server statico:

```bash
python3 -m http.server 8000
# poi visita http://localhost:8000
```

Per installarlo come app serve HTTPS (o `localhost`): il service worker non si registra su `file://`.

## File

```
index.html               app completa (canvas, UI, export)
manifest.webmanifest     metadati PWA
sw.js                    service worker per l'offline
icon-*.png               icone 192/512 e maskable
docs/                    screenshot per il README
```

## Licenza

MIT — vedi [LICENSE](LICENSE).
