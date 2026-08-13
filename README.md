# RS-SITE — Viaggio di Nozze

Sito statico (HTML/CSS puro, nessun build) per organizzare il viaggio di nozze:
copertina con mappa, info generali (documenti/visto/assicurazione/patente
internazionale), e una pagina per ogni giorno. Pensato per essere consultato
da smartphone durante il viaggio **e** stampato in A4 prima della partenza.

## Struttura

```
index.html             copertina + mappa del viaggio (Google My Maps)
info-generali.html      documenti, voli, alloggi, noleggi, checklist
giorni/
  giorno-template.html  modello da duplicare per nuovi giorni (non cancellare)
  giorno-01.html
  giorno-02.html
assets/
  css/style.css         stile a schermo
  css/print.css         stile di stampa (formato A4, interruzioni di pagina)
  img/                  mappa statica per la stampa (mappa-viaggio.png)
```

## Come vederlo in locale

Basta aprire `index.html` nel browser (doppio click), non serve un server.

## Come aggiungere un giorno

1. Copia `giorni/giorno-template.html` e rinominalo, es. `giorno-03.html`.
2. Compila i campi tra `[ ]`.
3. Aggiungi il link alla nuova pagina nel menu (`<nav>`) di **tutte** le altre
   pagine e nel riquadro "Indice del viaggio" in `index.html`.

## Come impostare la mappa (Google My Maps)

1. Vai su [google.com/maps/d](https://www.google.com/maps/d/) e crea una
   nuova mappa.
2. Aggiungi un segnaposto per ogni tappa/notte e disegna le linee dei
   trasferimenti tra una tappa e l'altra (icona "Aggiungi indicazioni").
3. Menu (&#8942;) → **"Incorpora nel mio sito"** → copia l'URL dentro
   `src="..."` e incollalo nell'`<iframe>` in `index.html` (cerca
   `REPLACE_WITH_YOUR_MAP_ID`).
4. Per la versione stampabile, dallo stesso menu usa **"Stampa mappa"**,
   salva l'immagine come `assets/img/mappa-viaggio.png` (compare
   automaticamente solo quando la pagina viene stampata).

## Stampa in A4

Ogni pagina ha un pulsante "Stampa questa pagina" (Ctrl/Cmd+P funziona
comunque su tutte). Il foglio di stile `print.css` nasconde menu/bottoni,
forza il formato A4 con margini di 15mm ed evita che le sezioni si spezzino
a metà pagina. Per un fascicolo completo: apri ogni pagina e scegli
"Salva come PDF", poi unisci i PDF (es. con uno strumento online o
`pdftk`/anteprima su Mac).

## Dove tenere i documenti reali (biglietti, prenotazioni, scan)

**Non nel sito/repository** — passaporti, biglietti e conferme sono dati
sensibili e Git conserva la cronologia per sempre anche se cancelli un file.

Usa **Google Drive**: una cartella dedicata al viaggio, con sottocartelle
per voli / alloggi / noleggi / assicurazione / documenti. Nelle pagine del
sito ci sono già dei link placeholder (`<a href="#">[link Drive]</a>`) da
sostituire con i link ai singoli file o cartelle condivise.

## Come rendere il sito privato

Il sito **deve restare privato**. Due livelli:

1. **Repository GitHub privato**: su GitHub → Settings → General → Danger
   Zone → *Change visibility* → **Private** (se non lo è già).
   Nota: GitHub Pages con repo privato richiede un piano GitHub Pro/Team,
   quindi per l'hosting conviene il servizio al punto 2.

2. **Hosting con accesso ristretto — Cloudflare Pages + Cloudflare Access**
   (entrambi gratuiti per un uso come questo):
   - Crea un progetto su [Cloudflare Pages](https://pages.cloudflare.com/)
     collegato a questo repository GitHub (branch di produzione a scelta).
     Nessun comando di build: è un sito statico, "Build command" vuoto e
     "Output directory" = `/`.
   - Vai su **Cloudflare Zero Trust → Access → Applications**, crea
     un'applicazione che punta al dominio `*.pages.dev` generato, e imposta
     una policy che consente l'accesso **solo alle vostre email** (login via
     codice monouso mandato via email, nessuna password da gestire). Il
     piano gratuito di Access copre fino a 50 utenti, più che sufficiente.
   - Risultato: il sito è raggiungibile solo da chi accede con una delle
     email autorizzate; per chiunque altro l'URL restituisce una pagina di
     login, non il contenuto.

   In alternativa più semplice ma meno sicura: Netlify/GitHub Pages con un
   URL "non indicizzato" (meta `robots noindex` già presente in tutte le
   pagine) — sconsigliato se nel sito finiscono dati sensibili, va bene se
   resta solo un itinerario generico.

## Prossimi passi

- Sostituire tutti i placeholder `[...]` con i dati reali (nomi, date,
  destinazioni, voli, hotel).
- Duplicare `giorno-template.html` per tutti i giorni del viaggio.
- Creare la mappa Google My Maps e collegarla in `index.html`.
- Attivare l'hosting privato (Cloudflare Pages + Access) come sopra.
