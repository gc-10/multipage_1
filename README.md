# Sito Multipage Statico

Questo progetto e una base di partenza per creare un sito web statico multipage, leggero e facile da personalizzare.

Non usa framework, build tool o package manager: basta aprire i file nel browser oppure pubblicarli su un hosting statico.

## Pagine presenti

- `index.html`: pagina principale "Chi siamo"
- `pages/services.html`: pagina "Cosa facciamo"
- `pages/contacts.html`: pagina "Contattaci"
- `pages/location.html`: pagina "Dove trovarci"

## Cosa include

- navigazione desktop e mobile
- menu mobile con apertura e chiusura animate
- layout responsive con foglio di stile dedicato al mobile
- form contatti collegato a FormSubmit
- pagina posizione con mappa incorporata
- footer con contatti, social e link utili

## Struttura del progetto

```text
landing_1_private/
|-- index.html
|-- README.md
|-- .htaccess
|-- images/
|   |-- favicon.png
|   |-- logo.png
|   |-- logo_footer.png
|   `-- social/
|-- pages/
|   |-- services.html
|   |-- contacts.html
|   `-- location.html
|-- scripts/
|   |-- pageLoaded.js
|   |-- toggleMenu.js
|   `-- notifyForm.js
`-- styles/
    |-- style.css
    `-- style-mobile.css
```

## File principali

- `styles/style.css`: stile principale del sito
- `styles/style-mobile.css`: adattamenti per smartphone e tablet
- `scripts/pageLoaded.js`: rende visibili navbar e contenuto all'avvio
- `scripts/toggleMenu.js`: gestisce il menu mobile
- `scripts/notifyForm.js`: gestisce il messaggio di conferma del form contatti

## Come usare il progetto

1. Apri `index.html` nel browser.
2. Controlla che i link della navbar portino alle pagine corrette.
3. Sostituisci testi, loghi, immagini e contatti con i contenuti reali.
4. Aggiorna il form contatti con l'indirizzo email corretto.
5. Verifica il sito sia da desktop sia da mobile.

## Personalizzazioni consigliate

Prima della pubblicazione conviene aggiornare:

- titolo pagina e meta description
- logo principale, logo footer e favicon
- contenuti testuali di tutte le pagine
- numeri di telefono, email e indirizzo
- link social
- indirizzo della mappa in `pages/location.html`
- oggetto e destinatario del form in `pages/contacts.html`

## Note importanti

- Il file `.htaccess` contiene regole pensate per Apache.
- Se lavori in locale senza HTTPS, alcune regole di redirect potrebbero richiedere attenzione.
- I link a privacy e cookies nel footer vanno completati creando le relative pagine, se necessarie.

## Pubblicazione

Essendo un sito statico, puoi pubblicarlo copiando i file su un hosting compatibile con HTML, CSS, JavaScript e, se serve, `.htaccess` per Apache.

## Obiettivo del progetto

Questo repository non rappresenta un sito finito, ma una base multipage pronta da adattare a un'azienda, a un professionista o a una piccola attivita.
