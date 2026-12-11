# Ciclofficina Vincenzo

Sito ufficiale di Ciclofficina Vincenzo, officina bici a Marcianise (CE). Il progetto è realizzato con Next.js 16, Tailwind CSS 4 e TypeScript.

## Il progetto

Il sito presenta il lavoro dell’officina: manutenzione, riparazioni, ricambi e accessori per bici muscolari ed e-bike. I contenuti sono gestibili dal pannello admin e pubblicati tramite API.

## Stack

- Next.js 16 (App Router)
- React 19, TypeScript
- Tailwind CSS 4
- GSAP e Framer Motion per le animazioni
- MongoDB per i dati dinamici
- Cloudinary per le immagini

## Avvio in locale

```bash
git clone https://github.com/bolognacarmine-cell/bici.git
cd bici
npm install
npm run dev
```

Apri `http://localhost:3000`. Il pannello admin è disponibile su `http://localhost:3000/admin`.

## Comandi utili

| Comando | Descrizione |
| --- | --- |
| `npm run dev` | Avvia il server di sviluppo |
| `npm run build` | Crea la build di produzione |
| `npm run start` | Avvia la build di produzione |
| `npm run lint` | Esegue ESLint |

## Panoramica delle cartelle

- `src/app`: pagine, layout e fogli di stile globali
- `src/components`: componenti React (navbar, gallery, chatbot, banner cookie)
- `src/components/voltbike`: homepage e relativi componenti
- `src/lib`: utility, schema dei dati e contatti
- `admin-panel`: interfaccia di amministrazione
- `controllers`, `routes`, `services`, `middleware`: logica lato server
- `public`: immagini, loghi e file statici

## Deployment

Il repository contiene `render.yaml` per il deploy automatico su Render. A ogni push su GitHub il servizio viene ricostruito e ripubblicato.

Variabili d’ambiente principali:

| Variabile | Note |
| --- | --- |
| `ADMIN_PASSWORD` | Obbligatoria per accedere all’admin |
| `ADMIN_SESSION_SECRET` | Consigliata; se assente viene usata `ADMIN_PASSWORD` |
| `ADMIN_USER` | Opzionale, predefinito `admin` |

## Contatti

Ciclofficina Vincenzo — Via Novelli, 51 — Marcianise (CE).

---

© 2026 Ciclofficina Vincenzo. Tutti i diritti riservati.
