# trovaMasto.app — demo web interattiva

Community della Penisola Sorrentina, da Vico Equense a Massa Lubrense:
**«Una mano tira l'altra, da Vico a Massa»**.

Due anime, una sola bacheca:

- **Aiuto tra vicini** — piccoli lavoretti e favori scambiati con le **Stelle della community**.
- **Masti professionisti** — artigiani verificati (idraulica, elettricità, falegnameria)
  con recensioni da 1 a 5 stelle.

## Cos'è questa demo

Una web app statica mobile-first (HTML/CSS/JS vanilla, nessun backend, nessun build step)
per testare l'esperienza prima del lancio. **Nomi, annunci, recensioni e Stelle sono dati di
esempio**: non esiste nessun account reale e niente viene inviato a un server.

Schermate interattive: **Home hub** con 3 card-menu (Bacheca annunci, Bacheca Masti,
Vicini che si prestano), onboarding in 3 passi e blocco informativo indicizzabile;
**Bacheca annunci** con ricerca («Di cosa hai bisogno?» scritto come in casa, problemi
più cercati toccabili, 4 macro-gruppi, catalogo sfogliabile per categoria, comune a
foglio, «Disponibili oggi») e feed unico di annunci tra vicini e richieste ai Masti;
**Bacheca Masti** con la stessa logica e «Solo verificati»; **Vicini che si prestano**
(nuova) con ricerca, filtro comune/oggi e i 4 vicini di esempio (Giulia N., Rosa D.,
Luca F., Anna B.) con competenze, rating, disponibilità e chat diretta.
In più: scheda servizio, Pubblica (precompilabile dal catalogo), Chat protetta con
flusso di accordo, Agenda anti-sovrapposizioni, Recensione, Segnala un problema,
Profilo con regole e FAQ, **Conversazioni (inbox)** con non letti e notifiche.
Dettaglio annuncio, profilo Masto e dettaglio appuntamento toccando le card.
Barra inferiore a 5 voci: Annunci, Masti, Pubblica (centrale), Agenda, Profilo.
**Hamburger menu** in alto (mobile e desktop) apre un drawer con Home, Bacheca annunci,
Bacheca Masti, Vicini che si prestano, Pubblica, Agenda, Conversazioni e Profilo
(Esc o tocco sul velo per chiudere).

## Come si apre in locale

Serve un piccolo server statico (per `localStorage` e gli asset):

```bash
cd trovamasto.app
python3 -m http.server 8000
# poi apri http://localhost:8000
```

Su telefono si vede a schermo intero; su desktop usa tutta la larghezza (contenitore
~1180px, griglie 2–3 colonne, chat a due pannelli con le conversazioni a sinistra).

## Come si pubblica su GitHub Pages

1. Carica nella repository `index.html`, `catalogo.js`, la cartella `assets/`, `.nojekyll`,
   `robots.txt` e `sitemap.xml`.
2. In **Settings → Pages**: *Deploy from a branch*, branch `main`, cartella `/ (root)`.
3. La demo sarà raggiungibile all'indirizzo Pages della repository.
   Il dominio `trovamasto.app` si collega dopo, da **Settings → Pages → Custom domain**
   e con i record DNS dal registrar.

## SEO (17/12/2026)

- `canonical`, Open Graph, Twitter e JSON-LD puntano a `https://trovamasto.app/`
  (dominio ufficiale; aggiornare se si cambia dominio).
- JSON-LD `@graph`: `Organization`, `WebSite`, `WebApplication` e `FAQPage` con le
  stesse domande mostrate in Home.
- Blocco testuale statico nella Home (cos'è, come funziona, comuni serviti, FAQ):
  contenuto leggibile senza interazione, così i crawler vedono testo reale e non solo
  la schermata attiva dell'app.
- `robots.txt` con `Allow: /` e riferimento alla sitemap; `sitemap.xml` con la Home.
- Meta `geo.region` (`IT-NA`) e `geo.placename` (Penisola Sorrentina), `og:image:alt`
  e `twitter:image:alt`.

Densità (feedback di Michele, 17/12/2026): spazi ottimizzati tagliando padding e
gap, non il font — corpo 16,5px, testo card/chat ~16px, target touch min 44px,
header e bottom nav compatti, suggerimenti a scorrimento orizzontale, bolle chat
compatte con composer fisso in basso e conversazioni seed realistiche (persiana,
trasloco, armadio, rubinetto). Suggerimenti hero e «Trova il Masto giusto» in mobile: ultimo chip tagliato
(peek), fade ai bordi e hint swipe animato «Scorri» con piccolo nudge (3 volte,
poi sparisce per la sessione; i due hint sono coordinati, parte solo quello in
vista e mai due insieme; con `prefers-reduced-motion` resta freccia statica,
su desktop niente hint). Stato demo in `localStorage` chiave
`trovamasto-demo-2persone-v3` (la v3 riparte pulita con le nuove conversazioni).

Onboarding in home (scelta di Michele, 17/12/2026): striscia compatta
«Come funziona, in 3 passi» sotto la ricerca — Cerca il problema, Accordati
in chat, Mettilo in agenda — con passi azionabili (focus ricerca, chat
Marco↔Antonio, Agenda), progresso onesto segnato solo quando l'azione avviene
davvero, chiusura persistita in `localStorage` e ripristinata da «Azzera la
demo»; in ricerca attiva si nasconde per lasciare i risultati in vista.

## Modalità 2 persone (stesso telefono, due ruoli veri)

Su richiesta di Michele (17/12/2026): niente pulsanti «Simula: accetta/contropropone»
né risposte automatiche finte. Si giocano **due persone sullo stesso telefono** —
**Marco Esposito** (vicino, ★ 12) e **Antonio R.** (Masto falegname verificato, ★ 8,
di cui 3 impegnate nel suo annuncio in bacheca) — con selettore sempre visibile in
alto («Stai usando come Marco / Antonio») e pulsante inbox con badge non letti.
Al cambio ruolo tutta l'app si aggiorna: saldo Stelle, agenda, conversazioni,
annunci propri, profilo e notifiche.

Il giro da provare: Marco risponde all'annuncio di Antonio («Una mano a spostare un
armadio in bottega», ★ 3) e propone **domani 10:30** → conflitto vero con entrambe
le agende (Marco aiuta Maria 10:00–11:00, Antonio monta un armadio da Giuseppe
10:30–11:30) → passa ad Antonio: notifica in inbox, accettazione **bloccata** con
motivo, controproposta su uno slot libero per entrambi → Marco accetta →
appuntamento in agenda a tutti e due con ruoli opposti → Marco segna «Lavoro
finito» → Antonio conferma e recensisce → ★ 3 passano da Antonio a Marco
(Marco 12→15). Per i lavori da Masto professionista: accordo in chat, nessuna Stella.

Regole della modalità: ogni messaggio/proposta lo scrive la persona attiva, l'altra
lo trova cambiando ruolo (badge non letti, notifica in app, spunte «✓✓ letto»);
solo il destinatario accetta o contropropone, chi propone vede «In attesa di
risposta» con guida «Ora passa a … per rispondere»; conflitti controllati su
**entrambe** le agende, durata inclusa, slot suggeriti liberi per tutti e due;
riprogramma = nuova proposta da accettare (l'appuntamento resta finché l'altro non
accetta), annulla da una parte si riflette dall'altra con messaggio di sistema e
notifica, Stelle impegnate restituite a chi le aveva impegnate; `.ics` scaricabile
per ciascuna persona. Annunci pubblicati da Marco sono visibili ad Antonio e
viceversa. I personaggi terzi (Maria, Giuseppe, gli altri Masti/vicini) restano di
esempio e **non rispondono da soli**: la chat lo dichiara, nella demo rispondono
solo Marco e Antonio.

## Cosa è simulato (e le scelte fatte)

- **Stelle**: saldi separati per persona. Pubblicando una richiesta tra vicini le
  Stelle vengono *impegnate* subito (escono dal saldo disponibile) e trasferite a
  chi aiuta solo dopo che chi aiuta segna «Lavoro finito» e chi ha chiesto conferma
  con recensione.
- **Persistenza**: stato a due (persone, saldi, annunci, conversazioni, proposte,
  appuntamenti, notifiche) nel `localStorage` del browser, chiave
  `trovamasto-demo-2persone-v2`. Dal Profilo «Azzera la demo» ripristina persone,
  saldi, chat e agende iniziali.
- **Chat protetta**: messaggi solo in locale, nessuna risposta automatica.
  «Segnala problema» mostra una conferma con protocollo demo, senza inviare nulla.
- **Accordo in chat**: step Contatto → Quando viene → Appuntamento → Lavoro e
  recensione. La card «Concordiamo quando» propone giorno (prossimi 7, date reali),
  ora, durata, comune e nota; accetta/contropropone solo il destinatario.
- **Agenda anti-conflitti**: appuntamenti seed condivisi con ruoli opposti
  (persiana Marco↔Antonio) più impegni con terzi per conflitti veri da provare.
  Accettare uno slot sovrapposto (durata inclusa) è bloccato, con motivo e slot
  liberi per entrambi. Dal dettaglio: chat, riprogramma, annulla, promemoria demo
  per persona e **«Calendario (.ics)»** vero.
- **Scoperta rapida**: risultati ordinati per vicinanza al comune scelto e primo orario
  libero; distanze, tempi e disponibilità nelle card sono **dati demo dichiarati**
  (posizione simulata, nessun GPS).
- **Foto**: l'upload mostra solo un'anteprima sul dispositivo, non carica file da nessuna parte.
- **Avatar**: iniziali curate e mascotte ufficiale, nessuna foto stock o volto AI
  spacciato per persona reale.

## Catalogo lavoretti

Dal catalogo di Michele (16/12/2026): **296 servizi reali in 21 categorie** in
`catalogo.js` (il messaggio ne elencava circa 300 con doppioni: termostato, SPID/CIE
e stampanti/scanner sono stati uniti, quindi il conteggio in UI è quello vero).
Quattro macro-gruppi come grandi scorciatoie: **Tuttofare** (70),
**Tecnico specializzato** (114), **Servizi di vicinato** (47), **Tecnico digitale** (65).

Ogni servizio ha categoria, macro-gruppo, sinonimi colloquiali («mi perde il
rubinetto», «schermo rotto», «mi serve SPID»), tipo di esecutore, durata stimata
indicativa e cosa preparare. La ricerca è istantanea, insensibile ad accenti e
maiuscole, e raggruppa servizi, chi può farlo, annunci e Masti pertinenti, con
risultati limitati e «Mostra altri».

Regole di sicurezza nel catalogo:

- **«Serve tecnico abilitato»** (13 servizi: salvavita/differenziale, circuito e
  guasti elettrici, citofoni/videocitofoni, luci esterne e sensori, ventilatore a
  soffitto, installazione climatizzatore, controllo caldaia, autoclave e pompe):
  mai assegnabili a un vicino con le Stelle, in scheda compaiono solo esecutori
  demo marcati abilitati.
- **Apertura porte**: solo con verifica di identità e legittimità.
- **SPID/CIE/PagoPA/PEC e bollettini**: assistenza guidata, password/PIN/OTP li
  inserisce solo l'utente, avviso esplicito in scheda.
- **Anziani e animali**: identità verificata e accordi in chat/agenda in evidenza.

I 9 Masti di esempio hanno competenze dal catalogo (tag in card e profilo, badge
abilitato dove previsto) e si aggiungono 6 vicini/tecnici demo (tuttofare, digitale,
elettrodomestici, pulizie/cucito, trasporti/animali, anziani/commissioni). Se nessun
esecutore demo copre un servizio, la scheda lo dice onestamente e spinge su
«Pubblica richiesta», già precompilata con titolo, categoria, Stelle suggerite
(solo lavoretti da vicino) e cosa preparare. Da lì il flusso resta quello vero:
chat-accordo, agenda anti-conflitti, .ics, conferma, recensione e Stelle.

Limiti demo del catalogo: durate e Stelle suggerite sono indicative, disponibilità
e distanze simulate, nessun preventivo o prezzo (accordo in chat per i professionisti).

## Idee integrate da Google Stitch

Dal progetto Stitch «All-in-One Manager» (stesso brief e mockup) sono state integrate,
adattandole al brief: ricerca testuale in Bacheca e Masti con stato vuoto e reset,
chip filtro per zona/comune combinabili con ricerca e categoria, filtro «Solo verificati»
(2 profili di esempio sono «In verifica», con badge distinto e contatori coerenti),
dettaglio annuncio, profilo Masto con servizi e recensioni di esempio, testi e pulsanti
più grandi e leggibili (senior-friendly), banner sicurezza in chat rafforzato
(«resta in chat, non condividere telefono o email») e FAQ/regole brevi nel Profilo.

Scartate perché deviazioni dal brief: barra di navigazione con Chat come voce
(la quinta voce è Agenda, su feedback diretto di Michele), categorie extra oltre a
Idraulica/Elettricità/Falegnameria, foto di persone inventate, colori spostati
dal brand, slogan errato e budget/prezzi (restano le Stelle, niente pagamenti).

## Brand

Blu Tirreno `#0F4C81` · Giallo Limone `#F4A900` · Bianco Calce `#FAF9F6` ·
Azzurro Maiolica `#E6F0F8` — Outfit per i titoli, Plus Jakarta Sans per i testi.
Asset in `assets/` (mascotte e logo ritagliati dal materiale originale, WebP).

## Versione vera su due telefoni: cosa serve

La modalità 2 persone è una prova sullo stesso telefono: lo stato vive nel
`localStorage` di un solo browser, quindi Marco e Antonio «si passano il telefono».
Per la versione vera, con ognuno sul proprio telefono, servono:

1. **Account e identità** — registrazione/login (email o telefono + verifica),
   profilo vicino/Masto, verifica professionisti (documenti/P.IVA) prima del badge.
2. **Backend con database** — utenti, annunci, conversazioni, proposte,
   appuntamenti, saldi Stelle e recensioni su server (es. Postgres + API),
   con regole anti-conflitto e trasferimento Stelle eseguiti lato server.
3. **Tempo reale e notifiche** — messaggi e proposte consegnati subito
   (WebSocket o polling) e notifiche push su Android/iOS per proposte,
   accettazioni, annullamenti e «lavoro finito».
4. **Sicurezza e moderazione** — chat protetta senza contatti esterni, segnalazioni
   con coda di moderazione, privacy/GDPR, backup e log.
5. **Calendario** — sincronizzazione opzionale con Google/Apple Calendar
   (l'`.ics` della demo è il primo passo, manuale).

La demo resta il riferimento di esperienza: stessi flussi, stessi testi, ma con
account veri al posto del selettore persona.

## Critique portali-locali/impeccable (17/12/2026)

Fix prioritari applicati: risultati di ricerca subito visibili (in ricerca si
nascondono macro/demo-note/scorciatoie), prima card Masti più visibile, toast in
alto che non copre composer e CTA, contrasti rafforzati (testo secondario,
badge Verificato, spunte letto), persona-bar e bottom nav stabili a font
sistema 125%, guida utile in inbox, testo recensioni demo onesto, meta
description/OG/Twitter/canonical + JSON-LD WebApplication (URL github.io
temporaneo: da spostare su trovamasto.app all'acquisto del dominio), favicon
alleggerita e pesi font ridotti. Rimandati: dominio proprio, pagine SEO
paese×categoria e backend/account (decisioni e costi di Michele).
