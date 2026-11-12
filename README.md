# RUNTS Roma – Atlante degli Enti del Terzo Settore

Mappa web statica degli enti RUNTS con sede legale a Roma, sviluppata nell'ambito del progetto CIVIC Fond Roma.

## Consultazione

Una volta attivato GitHub Pages, il sito è consultabile all’indirizzo fornito in **Settings → Pages**.

## Contenuto e limiti del dataset

- **7.301 enti** censiti nel database RUNTS di riferimento.
- **7.298** enti con coordinate disponibili.
- **360** record con coordinate da verificare, più **3** senza coordinate.
- Filtri per sezione RUNTS, ricerca testuale e segnalazione delle localizzazioni dubbie.
- Le coordinate indicano la **sede legale dichiarata**, non necessariamente la sede operativa.
- La verifica rispetto ai confini ufficiali del Comune di Roma non è conclusa.

La mappa è una rappresentazione preliminare per consultazione e ricerca, non un registro ufficiale aggiornato in tempo reale.

## Tecnologie e attribuzione

Il sito è un unico `index.html`; contiene i dati necessari alla visualizzazione e non richiede Python, Geoapify o un database esterno. Il fondo cartografico è caricato online da OpenStreetMap (alternativa: OpenTopoMap-R). Le attribuzioni ai fornitori cartografici sono visibili nella mappa. La visualizzazione richiede connessione Internet.

## Pubblicazione e aggiornamento

Attivare GitHub Pages per il ramo `main` e la cartella `/(root)`. Per aggiornare gli enti o la mappa, sostituire `index.html` e fare commit: il link pubblico resta invariato.

**Prima della pubblicazione pubblica**, verificare l'autorizzazione del responsabile del repository e la diffusibilità degli indirizzi delle sedi legali (alcune possono coincidere con abitazioni private). Evitare di includere Excel, CSV integrali, file Geoapify, credenziali e chiavi API.
