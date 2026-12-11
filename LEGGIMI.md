# Contrail: guida all'installazione

Web app in stile Flighty per iPhone, iPad, Mac e PC Windows: globo 3D con le tue rotte, Passport con statistiche, dettaglio completo di ogni volo. I dati in tempo reale arrivano da AeroDataBox.

Ti servono 3 cose, tutte gratuite: una chiave API AeroDataBox, un account GitHub per pubblicare l'app, un browser (Safari su iPhone e Mac, Edge o Chrome su Windows) per installarla.

---

## 1. Chiave API AeroDataBox

1. Apri https://rapidapi.com/aedbx-aedbx/api/aerodatabox e crea un account RapidAPI.
2. Vai su **Pricing** e iscriviti al piano **Basic** (gratuito, senza carta di credito).
3. Vai su **Endpoints**: nel riquadro a destra trovi `X-RapidAPI-Key`. Copia quel valore.

**Quanto puoi usarla gratis.** Il piano gratuito ha qualche centinaio di "unità" al mese (il numero esatto è nella pagina Pricing). Ogni ricerca o aggiornamento di un volo costa 2 unità. Le statistiche di puntualità ("Previsione arrivo") sono di livello Tier 3 e costano di più. L'app risparmia unità da sola: aggiorna solo i voli delle prossime 36 ore, al massimo ogni 10 minuti, e carica la previsione da sola solo per i voli dei prossimi 3 giorni.

Se finisci le unità, l'app te lo dice. I voli importati o aggiunti a mano non usano unità.

---

## 2. Pubblica l'app su GitHub Pages

### Dal Mac (più comodo)

1. Fai doppio clic sullo zip per estrarlo.
2. Su https://github.com crea un account, poi **New repository**: nome `contrail`, visibilità **Public**, poi **Create repository**.
3. Nella pagina del repository clicca **uploading an existing file** (oppure **Add file → Upload files**).
4. Trascina dentro **tutti i 9 file** della cartella:
   `index.html`, `sw.js`, `manifest.webmanifest`, `airports.json`, `earth.jpg`, `globe.gl.min.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`
   (Il file `LEGGIMI.md` non serve, ma puoi caricarlo.)
5. Clicca **Commit changes**.
6. Vai su **Settings → Pages**. In *Build and deployment*, sotto *Branch*, scegli `main` e `/ (root)`, poi **Save**.
7. Dopo 1–2 minuti l'app è online su `https://TUONOME.github.io/contrail/` (TUONOME è il tuo nome utente GitHub).

### Dall'iPhone

Stessi passaggi in Safari. Prima estrai lo zip toccandolo nell'app File, poi al punto 3 tocca **uploading an existing file** e scegli i 9 file dall'app File.

### Aggiornare a una nuova versione

Carica i nuovi file nello stesso repository: GitHub sostituisce quelli con lo stesso nome. I voli salvati sui tuoi dispositivi restano. Se dopo qualche minuto vedi ancora la versione vecchia, chiudi e riapri l'app.

---

## 3. Installa su iPhone e iPad

1. Apri `https://TUONOME.github.io/contrail/` in **Safari**.
2. Tocca **Condividi**, poi **Aggiungi alla schermata Home**. Se non la vedi, scorri l'elenco verso il basso.
3. Apri l'app dall'icona sulla schermata Home.
4. Tocca il cerchio blu in alto a destra (il tuo profilo). Scrivi il tuo nome, incolla la chiave API e tocca **Salva**.
5. Sempre nel profilo, tocca **Attiva notifiche** e consenti. Funziona solo con l'app aperta dalla schermata Home e su iOS/iPadOS 16.4 o successivo.

### Su Mac e PC (vista dashboard)

Apri lo stesso indirizzo nel browser. Con una finestra larga almeno 1100 pixel l'app diventa una dashboard: elenco dei voli o Passport a sinistra, globo al centro con i numeri principali sopra, e a destra la panoramica con le statistiche oppure il dettaglio del volo che hai selezionato. Se restringi la finestra, torna la vista da telefono.

- **Mac**: in Safari usa **File → Aggiungi al Dock**.
- **Windows con Edge** (già installato su Windows): apri l'indirizzo, poi clicca l'icona "Installa" nella barra degli indirizzi oppure **Impostazioni e altro (…) → App → Installa questo sito come app**, conferma con **Installa**. Contrail si apre nella sua finestra; alla domanda successiva spunta **Aggiungi alla barra delle applicazioni** e **Aggiungi a Start**.
- **Windows con Chrome**: **⋮ → Trasmetti, salva e condividi → Installa pagina come app…** (o "Installa Contrail"), poi **Installa**.
- Per disinstallarla: in Edge vai su `edge://apps`; in Chrome apri l'app, menu **⋮ → Disinstalla Contrail**.

---

## 4. Porta i tuoi voli da Flighty

1. In Flighty apri le **Impostazioni** (icona dell'ingranaggio), scegli **Esporta voli** e il formato **CSV**. Flighty ti manda il file per email.
2. Apri l'email sull'iPhone e salva l'allegato CSV nell'app File.
3. In Contrail tocca la lente in basso a destra, poi **Importa** e **Scegli file CSV di Flighty**.

L'app ti dice quanti voli ha importato e quali non ha riconosciuto. Gli aeroporti vengono riconosciuti con un archivio interno di circa 5.700 aeroporti, senza usare unità API. Se reimporti lo stesso file, i voli già presenti vengono saltati.

---

## 5. Sincronizzare tutti i dispositivi

Contrail salva i voli in un file su GitHub (un "Gist segreto" del tuo account), così iPhone, iPad, Mac e PC vedono gli stessi voli, le stesse note, posti, foto e la chiave AeroDataBox.

**Una volta sola: crea il token GitHub**
1. Da PC o Mac, con l'account `albiago-lab` aperto, vai su https://github.com/settings/tokens/new?scopes=gist&description=Contrail
2. In **Expiration** scegli **No expiration** (oppure una scadenza lunga, ma poi andrà rinnovato).
3. Controlla che sia spuntato solo **gist**, poi in fondo clicca **Generate token**.
4. Copia il token (inizia con `ghp_`). GitHub lo mostra una volta sola: salvalo anche in un posto sicuro, per esempio nel portachiavi o nel gestore password.

**Su ogni dispositivo**
1. Apri Contrail → profilo (cerchio in alto a destra) → **Sincronizzazione tra dispositivi**.
2. Incolla il token e tocca **Collega e sincronizza**.
3. Il cerchio del profilo diventa verde: la sincronizzazione è attiva.

Parti dal dispositivo che ha già i voli (per esempio il PC con l'import di Flighty), poi collega gli altri: i voli arrivano da soli. Se hai importato gli stessi voli su due dispositivi, Contrail riconosce i doppioni e ne tiene uno.

**Come funziona**
- Sincronizza all'apertura, ogni 2 minuti mentre l'app è aperta e pochi secondi dopo ogni modifica. Puoi forzarla con **Sincronizza ora**.
- Se modifichi lo stesso volo su due dispositivi, vince la modifica più recente. Anche le eliminazioni si propagano.
- Il cerchio del profilo è verde se tutto va bene, rosso se c'è un problema (il messaggio è nel profilo), azzurro mentre sincronizza.

**Sicurezza**
- Il token permette solo di leggere e scrivere i tuoi Gist, non tocca i repository. Resta salvato solo sul dispositivo.
- Il Gist è "segreto": non compare nel tuo profilo né nelle ricerche, ma chi conoscesse il suo indirizzo esatto potrebbe aprirlo. Contiene i tuoi voli e la chiave AeroDataBox, non il token GitHub.
- Se perdi un dispositivo, revoca il token su https://github.com/settings/tokens e creane uno nuovo.

**Backup manuale**: nel profilo c'è sempre **Esporta backup**, e la lente → **Importa** accetta il file .json.

---

## 6. Voli nel calendario

**Un volo alla volta.** Quando aggiungi un volo futuro, Contrail ti chiede se metterlo in calendario (puoi anche premere "Non chiedermelo più"). Puoi farlo dopo dal dettaglio del volo (riquadro **Aggiungi al calendario**) o dal menu **···**. Scegli:
- **Calendario del dispositivo**: su PC si apre Outlook o Calendario di Windows, sul Mac Calendario; su iPhone Safari mostra "Aggiungi a Calendario" (serve il server delle notifiche collegato).
- **Google Calendar**: si apre con l'evento già compilato.

L'evento ha orari, terminal, codice di prenotazione e un promemoria 3 ore prima. Se poi l'orario cambia, il riquadro diventa arancione ("Orario cambiato"): aggiungilo di nuovo e l'evento vecchio viene sostituito (Calendario e Outlook; su Google va cancellato a mano).

**Calendario automatico (consigliato).** Con il server delle notifiche collegato, apri Profilo → **Calendario automatico**:
- **iPhone / Mac**: premi **Iscriviti con Calendario** e conferma. Tutti i voli futuri compaiono da soli e si aggiornano con ritardi, gate e cancellazioni. Basta farlo su un dispositivo: iCloud lo porta sugli altri.
- **Outlook (PC)**: premi **Iscriviti con Outlook / Calendario**, oppure **Copia indirizzo** e in Outlook: Aggiungi calendario → **Sottoscrivi dal Web** → incolla.
- **Google Calendar**: dal computer, calendar.google.com → Altri calendari → **+** → **Da URL** → incolla l'indirizzo. Google aggiorna più lentamente (anche diverse ore).

L'indirizzo del calendario contiene un codice segreto: non condividerlo. Se rigeneri il token GitHub, l'indirizzo cambia e va ricopiato.

## Icona dell'app

L'icona predefinita è "Mappa": una mappa scura con la rotta luminosa e l'aereo in un anello. Nel file **Icone alternative.zip** trovi anche "Globo" e "Radar".

**Per cambiare icona:**
1. Scegli la cartella dell'icona che preferisci (`mappa`, `globo` o `radar`).
2. Carica i 3 file che contiene (`apple-touch-icon.png`, `icon-192.png`, `icon-512.png`) nel repository GitHub, sostituendo quelli esistenti.
3. Sull'iPhone/iPad elimina l'app dalla schermata Home e aggiungila di nuovo da Safari: iOS legge l'icona solo quando aggiungi l'app. Prima di eliminarla, fai **Esporta backup** dal profilo, per sicurezza.

---

## Cosa trovi nell'app

- **I miei voli**: prossimi voli con stato, orari, ritardi, terminal, gate e posto; sotto, i voli recenti. Il globo mostra le rotte e l'aereo in volo.
- **Passport**: filtro per anno; card con voli, km, voli a lungo raggio, tempo in volo, aeroporti e paesi; lista ordinabile per data, partenza, arrivo, compagnia, aereo e registrazione, con ricerca; "Tutte le statistiche".
- **Dettaglio volo** (tocca un volo):
  - stato in alto (per esempio "Arrivato con 44m di ritardo"), orari grandi con ritardo, gate e terminal, +1 se arrivi il giorno dopo;
  - codice prenotazione (con Incolla) e posto;
  - previsione arrivo: quanto spesso il volo è arrivato in ritardo nei mesi recenti;
  - buono a sapersi: coincidenza con il volo successivo, cambio di fuso orario, volo notturno;
  - orari dettagliati: partenza dal gate, rullaggio, decollo, atterraggio, arrivo al gate;
  - compagnia (alleanza, sito, nominativo ATC, ICAO, IATA), aereo, la tua storia su questa rotta, aggiornamenti, note;
  - in basso: matita per modificare, ··· per aggiornare o eliminare, Condividi.
- **Aggiungi** (lente):
  - **Cerca → Per numero di volo**: numero e data (2 unità API);
  - **Cerca → Per tratta**: scrivi città o aeroporto (anche in italiano: Milano, Londra, Monaco…) e scegli dall'elenco, poi la data; mostra tutti i voli diretti di quel giorno. Usa 4 unità API per ogni aeroporto di partenza: "Milano · tutti gli aeroporti" cerca su Linate, Malpensa e Bergamo (12 unità);
  - **A mano** oppure **Importa**.
- **Aeroporti sul globo**: ogni aeroporto dei tuoi voli ha la sua sigla (LIN, MUC…). Toccala, o tocca il nome dell'aeroporto nel dettaglio di un volo, per vedere tutti i voli da e per quell'aeroporto, con partenze, arrivi, destinazioni collegate (anch'esse toccabili) e compagnie. Quando le sigle sono troppo vicine, quelle meno importanti si nascondono: avvicina il globo per vederle tutte.
- **Foto dell'aereo** nel dettaglio del volo, quando si conosce la registrazione (per esempio D-AIZA). Per i voli futuri si carica da sola; per gli altri tocca **Mostra foto** (2 unità API, poi resta salvata). Le foto arrivano da fonti esterne con licenza libera: l'autore è indicato sotto la foto e a volte l'aereo può non corrispondere.

---

## Limiti da sapere

- **Notifiche**: senza server arrivano solo con l'app aperta. Con il server delle notifiche (guida `SERVER-NOTIFICHE.md`) arrivano anche con l'app chiusa e il telefono bloccato. Dynamic Island e Live Activities richiedono invece un'app nativa.
- **Orari dettagliati**: completi per i voli importati da Flighty. Per i voli cercati con l'API, AeroDataBox non fornisce gli orari previsti di decollo e atterraggio, quindi alcune righe restano vuote.
- **Coincidenze**: il tempo minimo usato (60 minuti) è indicativo, non è il minimo ufficiale dell'aeroporto.
- **Compagnie**: al posto dei loghi ci sono cerchi colorati con il codice della compagnia. Alleanza, sito e nominativo ATC sono disponibili per circa 60 compagnie principali.
- **Statistiche di puntualità**: AeroDataBox le ha solo per i voli seguiti in tempo reale negli ultimi 90 giorni.

---

## Se qualcosa non va

- **"Chiave API non valida"**: controlla di aver copiato tutta la chiave e di esserti iscritto al piano Basic di AeroDataBox (non basta l'account RapidAPI).
- **"Limite di richieste raggiunto"**: hai finito le unità del mese. Aspetta il rinnovo, oppure nel profilo imposta l'aggiornamento automatico su "Disattivato".
- **Il globo non compare**: serve la connessione la prima volta; poi l'app funziona anche offline con i voli già salvati.
- **Vedo ancora la versione vecchia**: chiudi l'app dalla schermata multitasking e riaprila.
