# Ottimizzatore di Taglio SINDEN — Manuale utente

**Lingua:** [English](./MANUAL.md) | [Español](./MANUAL.es.md) | [Português](./MANUAL.pt.md) | [Français](./MANUAL.fr.md) | [Deutsch](./MANUAL.de.md) | **Italiano**

_Guida completa a ogni schermata, pulsante, casella, avviso e impostazione_

## Indice

- [1. Area di lavoro e avvio rapido](#primeros-pasos) — Come è organizzata la schermata a 3 colonne, divisori ridimensionabili, unità e primo piano di taglio.
- [2. Barra superiore e menu principale](#barra-superior) — Ogni pulsante dell'intestazione e tutte le azioni nel menu a tre puntini (⋮).
- [3. Tabelle Pezzi e Pannelli](#tablas-entradas) — Inserimento rapido misure, caselle di selezione, riordino, colonne nascoste (+N) e menu di riga e tabella.
- [4. Pannello Opzioni di taglio](#opciones-corte) — Spessore lama (kerf) e tutti i 6 interruttori del progetto.
- [5. Avvisi, colori delle righe e convalida](#avisos-y-colores) — Significato di ogni colore, triangolo di avviso, icona e banner — prima e dopo il calcolo.
- [6. Schema di taglio e lucchetti](#visor-y-candados) — Zoom, spostamento, Vedi tutti, rotazione, tavolozze e blocco con lucchetto degli schemi migliori prima di ricalcolare.
- [7. Riepilogo e Sequenza di taglio guidata](#resumen-y-cortes) — Lettura delle metriche di resa, dettaglio ritagli e tagli a ghigliottina passo dopo passo.
- [8. Finestra Impostazioni](#configuracion) — Guida dettagliata alle schede Generali, Ottimizzazione e Prestazioni.
- [9. Importazione, Esportazione ed Etichette QR](#importar-exportar-etiquetas) — Importare da Excel/CSV, generare schede di laboratorio PDF/PNG/SVG/Excel e stampare etichette QR calibrate.
- [10. Scorciatoie da tastiera, privacy e aggiornamenti](#atajos-y-soporte) — Tutte le scorciatoie da tastiera, garanzie di lavoro offline, log diagnostico e verifica aggiornamenti.

---

<a id="primeros-pasos"></a>
## 1. Area di lavoro e avvio rapido

_Come è organizzata la schermata a 3 colonne, divisori ridimensionabili, unità e primo piano di taglio._

Ottimizzatore di Taglio SINDEN calcola schemi di taglio 2D a ghigliottina per pannelli e lastre (legno, MDF, nobilitato, acrilico, vetro, metallo) 100% offline sul tuo computer. Ogni progetto viene salvato internamente in millimetri (mm), ma puoi lavorare liberamente in millimetri (mm), centimetri (cm) o pollici (in).

> **Area di lavoro a tre colonne con divisori regolabili** — Sinistra: Pezzi, Pannelli e Opzioni di taglio. Centro: Schema di taglio interattivo. Destra: Riepilogo e Sequenza di taglio.

| Area | Cosa contiene | Come regolarla |
| --- | --- | --- |
| Colonna sinistra (Dati) | Pannelli comprimibili per Pezzi, Pannelli e Opzioni. | Trascina il divisore verticale tra Sinistra e Centro. Fai doppio clic sul divisore (o premi Invio con il focus) per ripristinare. |
| Colonna centrale (Schema) | Barra strumenti, pannelli in scala, quote, etichette, ritagli e taglio attivo evidenziato. | Mantiene sempre una larghezza minima visibile affinché lo schema non scompaia mai. |
| Colonna destra (Risultati) | Pannelli comprimibili per Riepilogo (schede Totale / Impostazioni) e Sequenza di taglio. | Trascina il divisore verticale tra Centro e Destra. Le larghezze delle colonne vengono ricordate automaticamente. |

- Avvio rapido in 3 passaggi: (1) Inserisci le misure dei tuoi fogli in Pannelli, (2) Inserisci i pezzi necessari in Pezzi, (3) Premi il pulsante verde Calcola nella barra superiore.
- Vuoi provare subito il programma? Fai clic su Carica esempio nello schema centrale vuoto per aprire un caso di prova con 40 pezzi.
- Le nuove installazioni si aprono in inglese per impostazione predefinita e in mm. Sia la lingua che l'unità scelta (mm, cm o in) vengono ricordate alla riapertura del programma.

> [!TIP]
> **Lavorare in pollici (in):** Quando selezioni i pollici in Impostazioni, puoi digitare decimali (24.5 o 0.125) oppure frazioni (24 1/2, 24-1/2, 3/8, 5/16"). Le frazioni vengono convertite automaticamente uscendo dalla cella e le aree nel Riepilogo passano a in² e ft².

---

<a id="barra-superior"></a>
## 2. Barra superiore e menu principale

_Ogni pulsante dell'intestazione e tutte le azioni nel menu a tre puntini (⋮)._

> **Disposizione della barra superiore** — Sinistra: Nome del progetto e azioni principali. Destra: Annulla/Ripeti, Lingua, Tema, Impostazioni, Manuale (?) e Menu principale (⋮).

### Pulsanti della barra superiore

| Pulsante / Controllo | Descrizione |
| --- | --- |
| **Calcola (verde)** | Avvia l'ottimizzatore da zero usando tutti i pezzi attivi, i pannelli attivi, le opzioni e le impostazioni. Se esistono schemi con lucchetto, chiede conferma prima di rimuoverli. |
| **Ricalcola (N liberi)** | Appare solo quando almeno uno schema di taglio è bloccato con il lucchetto. Mantiene intatti gli schemi bloccati e riottimizza solo i pezzi rimanenti sugli schemi liberi. |
| **Salva / Salva con nome…** (`Ctrl+S / Ctrl+Maiusc+S`) | Salva il file di progetto aperto .json (pezzi, pannelli, opzioni di taglio, impostazioni di ottimizzazione e ultimo calcolo). Un piccolo punto accanto al nome indica modifiche non salvate. Fai clic sulla freccia per Salva con nome… |
| **Annulla** (`Ctrl+Z`) | Annulla l'ultima modifica del progetto (fino a 100 passaggi), comprese modifiche di celle, riordino righe, importazioni, svuotamento tabelle e Nuovo progetto vuoto. |
| **Ripeti** (`Ctrl+Y / Ctrl+Maiusc+Z`) | Riapplica una modifica appena annullata. |
| **Lingua (IT / EN / ES)** | Cambia all'istante tutta l'interfaccia, le scritte dello schema, le esportazioni e questo manuale tra le lingue disponibili. |
| **Tema (Chiaro / Scuro / Windows)** | Alterna tra tema Chiaro, tema Scuro oppure segue automaticamente l'aspetto di Windows. |
| **Impostazioni (ingranaggio)** | Apre la finestra Impostazioni (Unità, Ordine dimensioni, Decimali, Regole di ottimizzazione, Disposizione pezzi, Rifilatura e Core CPU). |
| **Manuale utente (?)** (`F1`) | Apre in qualsiasi momento questo manuale offline integrato. |
| **Menu principale (⋮)** | Apre le opzioni per file, importa/esporta, etichette, diagnostica, aggiornamenti e sostegno. |

| Voce del menu principale (⋮) | A cosa serve |
| --- | --- |
| Nuovo progetto vuoto | Pulisce il progetto attuale per ricominciare da capo. Chiede conferma se ci sono modifiche non salvate e resta comunque annullabile con Ctrl+Z. |
| Apri progetto (Ctrl+O) | Apre un file di progetto SINDEN .json salvato, ripristinando pezzi, pannelli, opzioni, impostazioni di ottimizzazione e risultati salvati (azzera la cronologia Annulla). |
| Importa… | Apre lo strumento di importazione da Excel (.xlsx), CSV/TSV o copia-incolla da Excel per Pezzi o Pannelli. |
| Esporta… | Apre la finestra Esporta per salvare report PDF, immagini PNG, grafica vettoriale SVG o cartelle Excel (.xlsx). |
| Stampa etichette pezzi | Apre il generatore di etichette adesive con codice QR (fogli PDF + pagina di prova calibrazione al 100%). |
| Manuale utente (F1) | Apre questo manuale integrato. |
| Segnala un problema | Esporta un file di testo diagnostico locale (ultime azioni ed errori tecnici) utile per analizzare eventuali guasti. Nulla viene inviato su internet in automatico. |
| Informazioni | Mostra la versione del programma, le note di licenza e il pulsante Verifica aggiornamenti (si collega a GitHub solo quando lo premi). |
| ♥ Sostieni il progetto | Apre una breve finestra di ringraziamento con un link per una donazione volontaria su PayPal (si apre nel browser). Ogni 100 avvii del programma appare un promemoria discreto che non blocca mai il lavoro. |

---

<a id="tablas-entradas"></a>
## 3. Tabelle Pezzi e Pannelli

_Inserimento rapido misure, caselle di selezione, riordino, colonne nascoste (+N) e menu di riga e tabella._

Sia Pezzi sia Pannelli funzionano come tabelle rapide in stile foglio di calcolo. Premi Invio per passare agevolmente alla cella successiva; premendo Invio sull'ultima riga ne viene aggiunta automaticamente una nuova. Il contatore nell'intestazione di ciascun pannello indica il totale delle unità attive (somma delle quantità delle righe spuntate e valide).

| Colonna / Controllo | Dove si trova | Funzione |
| --- | --- | --- |
| Casella intestazione | Pezzi e Pannelli | Attiva o disattiva tutte le righe della tabella in un solo clic. |
| Casella di riga | Pezzi e Pannelli | Include (spuntata) o esclude temporaneamente (deselezionata) la riga dal calcolo senza eliminarla. Le righe disattivate non mostrano colori di risultato. |
| Lungh. / Largh. | Pezzi e Pannelli | Dimensioni nell'unità attiva (mm, cm o in). L'ordine può essere invertito in Larghezza × Lunghezza in Impostazioni. Accetta punto o virgola decimale, più le frazioni in pollici. |
| Qtà (Quantità) | Pezzi e Pannelli | Numero intero (minimo 1). Passando il mouse o entrando nel campo compaiono le frecce su/giù; funzionano anche i tasti freccia Su/Giù. La rotella del mouse è bloccata per evitare modifiche accidentali. |
| Prio. (Priorità) | Solo Pezzi (se attiva) | Numero intero da 1 a 99 dove 1 è la priorità PIÙ ALTA (posizionato per primo sui primi pannelli). Usa le stesse frecce su/giù. |
| Etichetta | Solo Pezzi (se attiva) | Nome personalizzato (es. Fianco sin., Anta A) visibile nello schema, nella sequenza di taglio, nelle esportazioni e nelle etichette QR. |
| Materiale | Pezzi e Pannelli (se attiva) | Nome del materiale con completamento automatico dai valori già usati nel progetto. I pezzi vengono posizionati SOLO su pannelli con lo stesso identico materiale. |
| Bordi | Solo Pezzi (se attiva) | Selettore bordatura sui 4 lati (Sup, Des, Inf, Sin). Disegnati con tratti spessi sullo schema, nei PDF e nelle etichette QR. |
| Venatura | Solo Pezzi (se attiva) | Controlla se il pezzo può essere ruotato di 90°: Libera (rotazione libera), Lungo la lunghezza (venatura orizzontale) o Lungo la larghezza (venatura verticale). |

### Pulsanti di azione per tabella e righe

| Pulsante / Controllo | Descrizione |
| --- | --- |
| **Aggiungi riga (+)** | Aggiunge una nuova riga vuota in fondo a Pezzi o Pannelli. |
| **Importazione rapida** | Apre la finestra Importa già impostata su quella tabella (Pezzi o Pannelli). |
| **Svuota tabella (cestino)** | Elimina tutte le righe dopo aver mostrato una finestra di conferma con il numero di righe interessate. Sempre annullabile con Ctrl+Z. |
| **Maniglia di trascinamento** | Trascina verticalmente per riordinare le righe. Puoi anche usare Sposta riga su / Sposta riga giù nel menu di riga. |
| **Duplica riga** | Crea una copia identica della riga subito sotto (nel menu ⋮ della riga). |
| **Scambia Lungh. ↔ Largh.** | Inverte Lunghezza e Larghezza di quella riga in un clic (nel menu ⋮ della riga). |

> [!NOTE]
> **Colonne nascoste (indicatore +N) quando la colonna sinistra è stretta:** Ogni riga rimane sempre su una singola linea pulita. Se stringi la colonna sinistra mentre sono attive opzioni extra, le colonne si nascondono in quest'ordine: Venatura → Bordi → Etichetta → Materiale → Priorità (casella, Lungh., Largh. e Qtà non si nascondono mai). Nell'intestazione compare il badge +N e su ogni riga appare un puntino (evidenziato se un campo nascosto contiene un valore). Fai clic sul puntino o sul menu ⋮ della riga per modificare i campi nascosti senza allargare il pannello.

---

<a id="opciones-corte"></a>
## 4. Pannello Opzioni di taglio

_Spessore lama (kerf) e tutti i 6 interruttori del progetto._

Il pannello Opzioni, in fondo alla colonna sinistra, raccoglie le regole di taglio salvate all'interno di ogni file di progetto.

> **Bordatura (4 lati) e Direzione venatura** — Bordi indica quali lati ricevono il bordo; Venatura vincola l'orientamento del pezzo rispetto alla venatura del pannello.

| Opzione | Predefinito | Cosa fa |
| --- | --- | --- |
| Spessore lama (kerf) | 0 mm | Spessore asportato dalla lama a ogni taglio (es. 3 mm o 1/8 in). Salvato in mm e convertito nell'unità attiva. |
| Adatta a un solo pannello | Disattivo | Limita l'ottimizzazione a un massimo di 1 pannello totale. I pezzi che non entrano in quell'unico pannello vengono segnalati come non posizionati. |
| Etichette pezzi | Disattivo | Mostra la colonna Etichetta in Pezzi per dare un nome ai pezzi e vederlo su schemi, esportazioni ed etichette QR. |
| Materiali | Disattivo | Mostra la colonna Materiale sia in Pezzi sia in Pannelli. Ogni materiale viene ottimizzato separatamente e indicato accanto al titolo di ogni pannello. |
| Bordatura | Disattivo | Mostra il selettore bordi sui 4 lati in Pezzi così i lati bordati vengono segnati su schema, PDF ed etichette. |
| Direzione venatura | Disattivo | Mostra il selettore Venatura in Pezzi (Libera / Lungo la lunghezza / Lungo la larghezza). I pezzi con venatura fissa non possono ruotare rispetto al pannello. |
| Priorità per pezzo | Disattivo | Mostra la colonna Prio. (1 = massima, 99 = minima). Se disattiva, tutti i pezzi hanno pari priorità e lavora il motore principale più rapido (PackingSolver). Se attiva con priorità diverse, posiziona prima i pezzi con priorità 1 e riempie gli spazi restanti. |

> [!WARNING]
> **Convenzione priorità (1 = per primo):** I numeri più bassi hanno priorità PIÙ ALTA: i pezzi con priorità 1 vengono posizionati per primi sui primi pannelli, poi 2, 3 e così via. Lascia Priorità per pezzo disattiva se non ti serve forzare un ordine specifico, perché a pari priorità il motore principale ottiene la resa migliore.

---

<a id="avisos-y-colores"></a>
## 5. Avvisi, colori delle righe e convalida

_Significato di ogni colore, triangolo di avviso, icona e banner — prima e dopo il calcolo._

> **Stati visivi delle righe nella tabella Pezzi** — Avviso preliminare (bordo tratteggiato) rispetto agli esiti del calcolo (verde, ambra, rosso oppure neutro se disattivata).

### Spiegazione di icone e stati delle righe

| Pulsante / Controllo | Descrizione |
| --- | --- |
| **Avviso preliminare al calcolo (bordo tratteggiato + triangolo giallo)** | Compare in tempo reale PRIMA di premere Calcola quando un pezzo attivo ha un problema evidente: misura mancante/zero, nessun pannello attivo di quel materiale oppure pezzo più grande dell'area utile di tutti i pannelli (considerando rotazione, venatura e rifilatura). Passa il mouse per leggere il motivo esatto. Il calcolo resta comunque avviabile. |
| **Riga verde (tutti posizionati, es. 4/4)** | Tutte le unità richieste di questo pezzo sono state posizionate nel calcolo corrente. |
| **Riga ambra (posizionati parzialmente, es. 2/4)** | Alcune unità sono entrate e altre sono rimaste fuori. Passa il mouse o leggi la nota in linea per il motivo. |
| **Riga rossa (nessuno posizionato, es. 0/4)** | Nessuna unità di questo pezzo è stata posizionata. Passa il mouse o fai clic sull'avviso nel Riepilogo per vedere il motivo. |
| **Barra di avanzamento calcolo e Annulla** | Compare sotto la barra superiore durante l'ottimizzazione. Mostra l'avanzamento reale (%) e i core CPU attivi. Premendo Annulla il calcolo si ferma subito senza perdere il precedente risultato valido. |

| Motivo pezzo non posizionato | Causa | Come risolvere |
| --- | --- | --- |
| Più grande del pannello | Il pezzo supera l'area utile di tutti i pannelli attivi (sottraendo la rifilatura sui 4 lati e rispettando la venatura). | Aggiungi un pannello più grande, riduci la rifilatura in Impostazioni o consenti la rotazione (Venatura = Libera). |
| Nessun pannello del materiale | Materiali è attivo e nessun pannello attivo ha esattamente lo stesso nome di materiale. | Aggiungi un pannello attivo con quel materiale o correggi eventuali differenze di scrittura. |
| Non entra in un solo pannello | Adatta a un solo pannello è attivo e lo spazio su quel pannello è terminato. | Disattiva Adatta a un solo pannello in Opzioni o riduci le quantità. |
| Pannelli disponibili esauriti | Tutti i pannelli a magazzino inseriti nella tabella Pannelli sono stati utilizzati. | Aumenta la Qtà dei pannelli nella tabella Pannelli. |

> [!NOTE]
> **Perché i colori delle righe scompaiono appena modifichi un dato:** Appena modifichi un pezzo, un pannello, un'opzione o una regola di calcolo, tutti i colori verde/ambra/rosso scompaiono subito e Schema/Riepilogo mostrano l'avviso che i dati sono cambiati. Così non confondi mai un vecchio risultato con le misure appena modificate. Premi Calcola per aggiornare.

Suggerimento: quando nel pannello Riepilogo appare l'avviso «N pezzi non posizionati», fai clic su qualsiasi pezzo dell'elenco per espandere automaticamente Pezzi (se compresso), scorrere dritto alla sua riga ed evidenziarla.

---

<a id="visor-y-candados"></a>
## 6. Schema di taglio e lucchetti

_Zoom, spostamento, Vedi tutti, rotazione, tavolozze e blocco con lucchetto degli schemi migliori prima di ricalcolare._

### Controlli barra strumenti dello schema

| Pulsante / Controllo | Descrizione |
| --- | --- |
| **Blocca / Sblocca vista** | Blocca zoom e spostamento del foglio così clic o movimenti involontari della rotella non spostano la vista. NON blocca gli schemi durante il calcolo (per quello usa il lucchetto di ogni pannello). |
| **Ripristina vista** | Ripristina lo zoom predefinito e centra lo schema del pannello. |
| **Vedi tutti gli schemi** | Mostra tutti gli schemi di taglio distinti insieme in una griglia scorrevole. Fai clic su una scheda o usa le frecce per concentrarti su un singolo schema. |
| **Adatta alla larghezza** | Ridimensiona lo schema in modo che i pannelli riempiano tutta la larghezza disponibile della finestra. |
| **Ingrandisci (+) / Riduci (−)** | Regola l'ingrandimento. Puoi usare anche Ctrl + rotella del mouse per fare zoom verso il cursore, oppure la sola rotella per scorrere tra gli schemi. |
| **Dimensione testo (+ / −)** | Aumenta o riduce la dimensione dei caratteri di quote ed etichette nello schema. |
| **Tavolozza colori** | Scorre tra le tavolozze colori integrate per i pezzi (adattate a modalità chiara e scura). |
| **Mostra / Nascondi quote** | Attiva o nasconde le misure dei pezzi e le quote esterne di taglio in rosso. |
| **Mostra / Nascondi etichette** | Mostra o nasconde le etichette dei pezzi sullo schema (utile con molti pezzi piccoli ravvicinati). |
| **Ruota vista 90°** | Ruota il pannello visualizzato tra orientamento orizzontale e verticale. Tutte le quote, le etichette e i testi dei ritagli restano dritti e leggibili. |
| **Esportazione rapida** | Accesso diretto alla finestra Esporta (PDF, PNG, SVG, Excel). |
| **Etichette rapide** | Accesso diretto alla finestra Stampa etichette pezzi con QR. |

> **Bloccare gli schemi con il lucchetto e ricalcolare quelli liberi** — Gli schemi con lucchetto restano fissi; Ricalcola riottimizza solo i pezzi rimanenti sugli schemi sbloccati.

### Lucchetti sugli schemi (proteggere gli schemi riusciti)

| Pulsante / Controllo | Descrizione |
| --- | --- |
| **Schema libero** | Fai clic sull'icona del lucchetto su qualsiasi scheda per fissare esattamente quello schema di taglio. |
| **Schema con lucchetto** | Protetto dalle modifiche. Quando premi Ricalcola (N liberi) nella barra superiore, gli schemi bloccati restano intatti e vengono riottimizzati solo i pezzi restanti. |

> [!NOTE]
> **Schemi identici (badge ×N) e avviso risparmio senza lucchetti:** Quando Impila pannelli identici è attivo, gli schemi uguali vengono raggruppati in un'unica scheda con il badge ×N (es. ×3 significa tagliare questo identico schema 3 volte). Dopo aver usato Ricalcola con dei lucchetti, SINDEN confronta in background il risultato con un'ottimizzazione completamente libera: se togliendo i lucchetti si potrebbero risparmiare pannelli o molto scarto, appare un avviso in alto per farti decidere se mantenerli o premere Calcola da zero.

---

<a id="resumen-y-cortes"></a>
## 7. Riepilogo e Sequenza di taglio guidata

_Lettura delle metriche di resa, dettaglio ritagli e tagli a ghigliottina passo dopo passo._

La colonna destra contiene due pannelli comprimibili: Riepilogo (con le schede Totale e Impostazioni) e Sequenza di taglio.

| Metrica del Riepilogo | Significato |
| --- | --- |
| Barra e percentuale di resa (%) | Percentuale della superficie totale dei pannelli trasformata in pezzi utili rispetto a ritagli/scarto. |
| Pannelli utilizzati | Numero totale di pannelli fisici necessari (incluse le ripetizioni ×N). |
| Area pezzi | Area complessiva di tutti i pezzi posizionati in mm², cm² o in². Passa il mouse per l'equivalente in m² (o ft² se lavori in pollici). |
| Area avanzi / scarto | Superficie del pannello non occupata dai pezzi, suddivisa sotto in Ritagli riutilizzabili (oltre la misura minima), Ritagli stretti (scarto) e Lama e rifilatura. |
| Tagli totali e Lunghezza di taglio | Numero di tagli a ghigliottina e distanza lineare totale percorsa dalla lama. |
| Pezzi tagliati | Pezzi posizionati sul totale richiesto (es. 40 / 40). |
| Ritagli generati | Conteggio dei rettangoli di avanzo prodotti su tutti i pannelli. |

> **Sequenza guidata dei tagli passo dopo passo** — Selezionando una riga di taglio — oppure premendo Avvia — la linea tratteggiata #N si evidenzia direttamente sullo schema.

- Ogni riga di Sequenza di taglio mostra: # (numero del passo), Pezzo (dimensioni in taglio), Taglio (asse e posizione esatta dal bordo) e Risultato (pezzo o ritaglio ottenuto).
- Fai clic su qualsiasi riga della tabella per evidenziare esattamente quella linea di taglio sullo schema centrale con il badge #N.
- Premi Avvia per entrare nella modalità guidata passo dopo passo: una scheda compatta mostra il taglio attivo con i pulsanti Precedente, Successivo e Ferma, passando automaticamente al pannello successivo al termine di quello corrente.
- La scheda Impostazioni dentro Riepilogo offre un quadro rapido di sola lettura dell'unità attiva, dello spessore lama, della disposizione e delle regole applicate al calcolo.

---

<a id="configuracion"></a>
## 8. Finestra Impostazioni

_Guida dettagliata alle schede Generali, Ottimizzazione e Prestazioni._

| Scheda | Impostazione | Opzioni ed effetto |
| --- | --- | --- |
| Generali | Unità di visualizzazione e inserimento | Millimetri (mm), Centimetri (cm) o Pollici (in). Il salvataggio interno è sempre in mm esatti. L'unità scelta viene ricordata al riavvio. In pollici sono ammessi sia decimali sia frazioni (24 1/2, 3/8). |
| Generali | Ordine dimensioni | Lunghezza × Larghezza o Larghezza × Lunghezza. Aggiorna le colonne delle tabelle, le diciture nello schema e le esportazioni. |
| Generali | Decimali visibili | 0, 1, 2 o 3 decimali per visualizzare quote e aree calcolate (i campi editabili conservano fino a 4 decimali per non troncare mai i valori digitati). |
| Generali | Lingua | Cambia subito la lingua dell'interfaccia e del manuale (inglese predefinito su nuove installazioni; predisposto per più lingue). |
| Generali | Aspetto (Tema) | Chiaro, Scuro o Segui il tema di Windows. |
| Ottimizzazione | Impila pannelli con lo stesso schema | Automatico (raggruppa schemi identici sotto ×N), Sì oppure No (mostra ogni singolo pannello separatamente). |
| Ottimizzazione | Priorità di ottimizzazione | Minor scarto (privilegia meno pannelli e ritagli grandi riutilizzabili) o Meno tagli (privilegia alberi di taglio più semplici con meno passate di lama). |
| Ottimizzazione | Disposizione pezzi | Automatica (lascia il ritaglio più grande possibile, su qualsiasi lato), Accosta al lato lungo (lascia una fascia lunga di ritaglio lungo il lato lungo opposto) o Accosta al lato corto (lascia un grande blocco rettangolare contro il lato corto opposto). |
| Ottimizzazione | Dimensione minima ritaglio | Lato più corto che un avanzo deve avere per essere conteggiato come ritaglio riutilizzabile anziché scarto stretto. |
| Ottimizzazione | Rifilatura bordi (Sup. / Inf. / Sin. / Des.) | Margine rifilato da ogni bordo dei pannelli grezzi prima di tagliare i pezzi (utile per bordi di fabbrica rovinati). Viene sottratto automaticamente dall'area utile. |
| Prestazioni | Core per il calcolo | Numero di thread paralleli usati durante l'ottimizzazione (predefinito: metà dei core disponibili). Più core provano in parallelo diversi ordini di taglio sui lavori complessi. |

> **Modalità Disposizione pezzi (lati fisici del pannello)** — Lato lungo e Lato corto si riferiscono sempre ai bordi fisici del pannello, indipendentemente dalla rotazione della vista.

> [!TIP]
> **La Disposizione pezzi non spreca mai pannelli extra:** In tutte e tre le modalità (Automatica, lato lungo e lato corto) il programma calcola prima il numero di pannelli e poi riorganizza solo il pannello con più avanzo di ogni materiale (e le eventuali copie ×N): cambiare modalità non cambia il numero di pannelli. La modalità Automatica tiene il ritaglio più grande; con la priorità «meno tagli» contano prima i tagli.

Usa Ripristina predefiniti in basso a sinistra in Impostazioni per riportare tutte le preferenze ai valori di fabbrica.

---

<a id="importar-exportar-etiquetas"></a>
## 9. Importazione, Esportazione ed Etichette QR

_Importare da Excel/CSV, generare schede di laboratorio PDF/PNG/SVG/Excel e stampare etichette QR calibrate._

### Formati file supportati

| Pulsante / Controllo | Descrizione |
| --- | --- |
| **Importa (Excel .xlsx, CSV/TSV o Incolla)** | Scegli la destinazione (Pezzi o Pannelli) e l'unità di origine (mm, cm o in). Trascina un file o incolla celle direttamente da Excel. Le colonne vengono riconosciute in automatico e sono modificabili in anteprima. |
| **Esporta report PDF** | PDF vettoriale pronto per la stampa: intestazione personalizzabile, logo opzionale (PNG/JPG), pagina Riepilogo opzionale, 1 / 2 / 4 / 6 pannelli per pagina, orientamento (Automatico / Orizzontale / Verticale), disegno in alto o centrato, dimensione carattere, tabelle tagli, data e numeri di pagina. |
| **Esporta immagine PNG** | Immagine nitida su sfondo bianco dello schema attivo o di tutti gli schemi a risoluzione Normale (1600 px) o Alta (2400 px). |
| **Esporta vettoriale SVG** | Schema vettoriale scalabile del pannello attivo o di tutti, ideale per CAD, editor vettoriali o stampe nitide in qualsiasi formato. |
| **Esporta Excel (.xlsx)** | Cartella di lavoro formattata con fino a 3 fogli selezionabili: Riepilogo generale, elenco Pezzi e pannelli, e Sequenza numerata dei tagli con ritagli. |
| **Stampa etichette pezzi (PDF con QR)** | Genera un'etichetta adesiva per ogni pezzo tagliato con codice QR vettoriale nitido, dimensioni, numero pannello, materiale, schema bordatura e ordine di lavoro opzionale. |
| **Pagina di prova calibrazione stampante (100%)** | Disponibile anche prima di eseguire il calcolo. Stampa la griglia delle etichette con croci di allineamento agli angoli e righelli di verifica esatti da 100 mm × 50 mm. |

> [!NOTE]
> **Importare in una tabella già compilata: Unisci o Sostituisci:** Se la tabella di destinazione contiene già delle righe, premendo Importa il programma chiede se vuoi Unire (aggiungere le nuove righe in coda), Sostituire (svuotare le righe esistenti mantenendo solo i dati importati) o Annullare. Le colonne aggiuntive rilevate (Etichette, Materiali, Bordatura, Venatura, Priorità) si attivano da sole e l'intera importazione si può annullare in un passo con Ctrl+Z.

> **Calibrazione fogli adesivi con la Pagina di prova (100%)** — Stampa in scala 100% (Dimensioni reali), sovrapponi controluce la pagina di prova al foglio di etichette e correggi lo scostamento X/Y a passi di 0.5 mm.

- I modelli preimpostati includono 7 formati standard A4 e Letter Avery (3×7, 3×8, 2×7, 2×4, 3×10, 2×5, Letter 3×7) più una griglia completamente Personalizzata.
- Fai clic su qualsiasi casella nella disposizione del primo foglio per iniziare la stampa dall'etichetta #N (così riutilizzi fogli adesivi parzialmente usati senza sprechi).
- Scegli l'ordine di stampa delle etichette: Pannello per pannello, Per pezzo, Per materiale o Per dimensione.
- Lo scostamento di allineamento X/Y della stampante (in mm, accetta valori negativi) viene salvato automaticamente sul computer.

---

<a id="atajos-y-soporte"></a>
## 10. Scorciatoie da tastiera, privacy e aggiornamenti

_Tutte le scorciatoie da tastiera, garanzie di lavoro offline, log diagnostico e verifica aggiornamenti._

| Scorciatoia | Azione |
| --- | --- |
| F1 | Apre o chiude questo Manuale utente. |
| Ctrl + S | Salva il progetto corrente (o apre Salva con nome… se è nuovo). |
| Ctrl + Maiusc + S | Salva il progetto come nuovo file .json. |
| Ctrl + O | Apre un file di progetto .json esistente. |
| Ctrl + Z | Annulla l'ultima modifica al progetto (fino a 100 passaggi). |
| Ctrl + Y  o  Ctrl + Maiusc + Z | Ripete una modifica annullata. |
| Ctrl + Rotella mouse | Ingrandisce o riduce lo schema di taglio centrato sul cursore. |
| Rotella mouse (schema) | Scorre fluidamente tra gli schemi di taglio. |
| Invio (nelle tabelle) | Passa alla cella successiva; sull'ultima riga aggiunge una nuova riga. |
| Frecce Su / Giù (Qtà / Prio.) | Aumenta o diminuisce di 1 il valore intero. |
| Esc | Chiude qualsiasi finestra di dialogo o menu a discesa aperto. |

> [!NOTE]
> **100% Offline e Privacy:** Tutti i calcoli di taglio, le importazioni, le esportazioni PDF/Excel e la generazione di etichette QR avvengono localmente sul tuo PC. Nulla viene caricato nel cloud. L'app si connette a internet SOLO quando fai clic esplicitamente su Verifica aggiornamenti (in Informazioni) oppure su Dona con PayPal (che apre il browser).

| Strumento di supporto | Posizione | Cosa sapere |
| --- | --- | --- |
| Esporta log diagnostico | Menu principale (⋮) → Segnala un problema | Salva sul tuo PC un file di testo semplice con le azioni recenti nell'interfaccia e gli errori tecnici. Omette etichette dei pezzi e nomi di progetto, ma include le dimensioni dei calcoli recenti: controllalo prima di condividerlo. |
| Verifica aggiornamenti | Menu principale (⋮) → Informazioni | Controlla la pagina ufficiale pubblica GitHub Releases per un nuovo programma di installazione Windows firmato. Salva sempre il progetto prima di installare un aggiornamento. |
| Sostegno volontario | Menu principale (⋮) → ♥ Sostieni il progetto | Ottimizzatore di Taglio SINDEN è gratuito e resterà gratuito. Le donazioni sono del tutto volontarie tramite PayPal nel browser. |
