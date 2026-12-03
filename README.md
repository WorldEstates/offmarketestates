# offmarketestates.it

Sito statico per GitHub Pages.

## Pubblicazione
1. Crea un nuovo repository su GitHub e carica `index.html` e `CNAME`.
2. Settings → Pages → Source: branch `main`, cartella `/ (root)`.
3. Dal registrar del dominio imposta i DNS:
   - 4 record **A** su `@`: 185.199.108.153 · 185.199.109.153 · 185.199.110.153 · 185.199.111.153
   - 1 record **CNAME** su `www` → `<tuo-utente>.github.io`
4. In Settings → Pages attiva **Enforce HTTPS** (appena disponibile).

## Modifiche rapide
- **Immobili**: array `LISTINGS` in fondo a `index.html` (togli `demo:true` per gli immobili veri; foto opzionali in `img/`).
- **Foto hero**: nel CSS `.hero-visual` sostituisci lo sfondo con `background:url('img/hero.jpg') center/cover;`.
- **Testi inglesi**: oggetto `EN` nello script.
- **Modulo**: per ora solo grafico, da collegare a un servizio di invio.
