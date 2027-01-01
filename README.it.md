[English](README.md) · **Italiano**

# HoloCortex

**Scopri come far girare un’AI sul PC che hai già.**

HoloCortex è un’app per Windows che ti aiuta a scegliere un modello di intelligenza artificiale, a misurarne le prestazioni sul tuo computer e a usarlo in chat. Puoi partire da un file GGUF che possiedi oppure descrivere cosa devi fare e farti guidare nella scelta.

**Demo 2.0.3 · Windows 10 e 11 x64 · Interfaccia in italiano · Nessuna scadenza automatica**

**[Scarica HoloCortex per Windows x64](https://github.com/Alien14793/HoloCortex/releases/download/v2.0.3/HoloCortex_Demo_2.0.3_Setup_Auto_x64.exe)** · [Guida illustrata in italiano (PDF)](https://github.com/Alien14793/HoloCortex/releases/download/v2.0.3/HoloCortex_Guida_Demo.pdf) · [Release 2.0.3](https://github.com/Alien14793/HoloCortex/releases/tag/v2.0.3)

> L’installer della beta pesa circa 1,4 MB ed è privo di firma digitale. Scarica i componenti durante la configurazione. Il modello AI è facoltativo e si scarica separatamente.

![Schermata iniziale della demo con i sei tipi di attività](immagini/inizio.png)

La prima cosa che ti consiglio di provare è l’**autotaratura**. Se hai già un modello che ti piace, puoi scoprire se lo stesso file risponde più velocemente cambiando il modo in cui il tuo PC lo esegue. Alla fine puoi vedere le prove e capire perché HoloCortex ha scelto una configurazione.

[Installazione](#installazione) · [Prima chat](#prima-chat) · [Autotaratura](#autotaratura) · [Progetti](#progetti) · [Documenti](#documenti) · [Compressione](#compressione) · [Problemi frequenti](#problemi-frequenti) · [La mia storia](#la-mia-storia)

## Cosa puoi fare

| Se vuoi… | Parti da qui |
| --- | --- |
| Capire quale AI può girare sul tuo computer | **Le AI** per i modelli e **Regolazioni → Il tuo PC** per le risorse disponibili |
| Scrivere una lettera, tradurre o studiare | **Abilità** per scegliere un personaggio o crearne uno |
| Parlare subito con un modello già scaricato | **Le AI → Altro → Chat veloce** |
| Trovare impostazioni più veloci | **Le AI → Autotaratura → Comincia** |
| Cercare una risposta in una fattura o in un manuale | **Regolazioni → Documenti → Carica un file** |
| Creare una pagina web e controllare la versione mobile | **Inizio → Creare un sito** |
| Scrivere e provare un programma Python | **Inizio → Programmare** oppure **Abilità → Programmatore** |
| Dividere un lavoro tra più aiutanti | **Inizio → Crea il primo progetto** oppure **Porta in un progetto** da una chat |
| Preparare una copia più piccola di un modello | **Le AI → Altro → Rendila più leggera** |
| Esaminare i livelli di un GGUF o copiare i parametri di avvio | **Regolazioni → Per esperti** |

## Installazione

Serve un PC Windows 10 o 11 con processore Intel o AMD a 64 bit. Puoi partire anche dalla sola CPU. RAM, memoria video e spazio necessari dipendono dal modello e dalla quantità di testo che vuoi mantenere in memoria.

1. **Apri il programma di installazione.** Se hai già la demo, chiudila prima di aggiornarla. La prima schermata, **Il tuo PC**, mostra processore, RAM, scheda video, memoria video rilevata e spazio libero.
2. **Lascia Automatico** per la prima prova. HoloCortex seleziona una versione di llama.cpp in base all’hardware e al driver. Puoi anche scegliere manualmente NVIDIA CUDA, Vulkan o Solo CPU.
3. **Decidi se scaricare un modello.** La casella **Scarica anche** indica nome e dimensione approssimativa del modello consigliato. È facoltativa e parte deselezionata. Se hai già un GGUF, puoi risparmiarti il download.
4. **Premi Installa.** Tieni attiva la connessione e lascia aperta la finestra di configurazione. Il programma prepara Python 3.12, le librerie e il motore nella cartella della demo. Con NVIDIA il download dei componenti può superare 800 MB. Un modello può richiedere diversi GB aggiuntivi.
5. **Controlla l’esito.** La schermata finale indica quale motore ha superato la prova di avvio. Se hai richiesto il modello, controlla anche se il download è riuscito. Seleziona **Apri HoloCortex Demo** per cominciare.

### Quale motore usa

| Variante di llama.cpp | Quando entra in gioco |
| --- | --- |
| **NVIDIA CUDA** | Per schede NVIDIA e driver compatibili. Il pacchetto prevede le varianti CUDA 12.4 e 13.5. |
| **Vulkan** | Per GPU compatibili, incluse schede AMD, Intel e NVIDIA. Viene provato anche se il test di avvio CUDA fallisce. |
| **Solo CPU** | Per PC senza accelerazione grafica utilizzabile o come alternativa se il test di Vulkan fallisce. |

L’installer sceglie una variante alla volta. Durante l’uso, la variante GPU può dividere il lavoro tra processore e scheda video. La ripartizione dipende dal modello, dalla memoria disponibile e dalle funzioni che il motore supporta. Questa demo usa la versione `b13876` di llama.cpp.

## Prima chat

**Hai già un file?** Apri **Le AI → Apri un file** e seleziona il modello `.gguf`. Se è diviso in più parti, tienile tutte nella stessa cartella. Dalla vista tecnica puoi anche aggiungere una cartella di modelli.

**Vuoi scaricarne uno?** Entra in **Le AI → AI consigliate** oppure cerca un modello su Hugging Face. Apri le versioni disponibili, verifica dimensioni e licenza e scegli il file. Per la prima prova scegli un modello piccolo preparato per la chat, spesso indicato come *Instruct*. Se interrompi un download, l’app può riprenderlo quando il server lo consente.

1. Nella scheda del modello premi **Accendi**. Attendi che sia pronto.
2. Apri **Chat → Nuova chat**. Se vuoi scegliere un modello diverso, usa **Cambia AI**.
3. Scrivi una richiesta di cui puoi controllare la risposta. Per esempio, «Ho tre appuntamenti alle 14, alle 9 e alle 11. Riordinali e dimmi quanto tempo passa tra il primo e l’ultimo».
4. Controlla che la risposta sia 9, 11, 14 e che l’intervallo sia di cinque ore. Osserva anche quanto aspetti prima della risposta e la velocità mostrata al termine.
5. Per liberare memoria premi **Spegni**. Puoi riprendere, rinominare, esportare in Markdown o eliminare le chat salvate.

## Autotaratura

È una prova sul computer che userai davvero. L’installazione ha già selezionato il motore. L’autotaratura si avvia dall’app, sul modello che scegli tu.

1. Chiudi giochi e altri programmi pesanti. Salva il lavoro in corso. La prova ferma l’AI attiva e riavvia il modello più volte.
2. Se vuoi usare un contesto preciso, sceglilo prima in **Regolazioni → Quanto testo ricorda**. Per iniziare puoi lasciare **Automatico**.
3. In **Le AI** premi **Autotaratura** sulla scheda del modello, poi **Comincia**. Puoi annullare la prova. Su modelli grandi possono servire diversi minuti.
4. Apri **Mostra le prove** e confronta le righe. Quando riaccendi il modello, HoloCortex applica automaticamente la taratura compatibile salvata.
5. Se hai cambiato hardware, motore o contesto, verifica la taratura disponibile. Per rifarla usa **Altro → Ripeti l’autotaratura**. Una prova fatta con un contesto più grande può essere riutilizzata con uno più piccolo.

### Come leggere i risultati

- **Legge** misura quanti token al secondo il modello elabora in ingresso. Conta molto quando alleghi un documento lungo.
- **Scrive** misura quanti token al secondo genera. Un token può essere una parola, parte di parola o un segno.
- **Risposta tipo** stima il tempo per leggere 800 token e scriverne 400 usando le due velocità misurate. Qui vince il tempo più basso. Il caricamento iniziale del modello è separato.

Ecco un esempio ottenuto con il backend della demo su Linux, solo CPU, con SmolLM2 135M e un contesto impostato a 16.384 token. Serve a spiegare la scelta. Le prestazioni su Windows, su altre CPU e con modelli diversi vanno misurate di nuovo.

| Configurazione | Legge, token/s | Scrive, token/s | Risposta tipo |
| --- | ---: | ---: | ---: |
| Impostazioni iniziali | 329,0 | 13,73 | 31,6 s |
| **7 thread della CPU** | **579,7** | **66,20** | **7,4 s** |
| 7 thread e blocchi da 1.024 | 752,6 | 33,82 | 12,9 s |

L’ultima configurazione legge più in fretta. Quella centrale scrive quasi il doppio dei token al secondo e conclude prima il lavoro complessivo. Per questo l’app ha scelto la riga centrale. Se la configurazione di partenza funziona e il miglioramento stimato è inferiore al 5%, l’app conserva quella iniziale.

A seconda del PC, l’autotaratura può provare il numero di thread della CPU, la dimensione dei blocchi di lettura e la divisione dei livelli tra GPU e RAM. Per i modelli **MoE**, che attivano solo alcuni gruppi di parametri detti *esperti* a ogni token, può provare anche dove tenere gli esperti. Alcune strategie richiedono opzioni specifiche del motore.

**Il file GGUF rimane invariato.** La taratura ottimizza l’esecuzione. Per vedere se il modello sa fare il tuo lavoro, confronta anche le risposte alle stesse domande.

## Progetti

Dalla pagina **Inizio** scegli **Crea il primo progetto** o **Nuovo progetto**. La procedura ti chiede che cosa vuoi fare, quanto conta la velocità e quali dettagli deve rispettare il lavoro. Puoi anche scrivere l’attività a parole tue.

![Scelta del compito in un nuovo progetto](immagini/progetto.png)

Per esempio, se vuoi creare un sito per un laboratorio di riparazioni, scegli **Creare un sito**, poi **Una via di mezzo**. Descrivi il lavoro, allega un file se serve e premi **Trova l’AI giusta**. L’app esamina i modelli disponibili e può suggerirne uno da scaricare. Puoi cambiare scelta prima di confermare con **Crea il progetto**.

### Un aiutante o una squadra

Puoi affidare il lavoro a un solo aiutante oppure dividerlo in più ruoli. Per un sito, un aiutante può scrivere i testi e un altro costruire la pagina. Un coordinatore facoltativo può organizzare e controllare il lavoro. Gli aiutanti lavorano in sequenza. HoloCortex mantiene acceso un solo modello alla volta e può cambiarlo tra un compito e il successivo.

- Premi il nome di un aiutante per cambiare le sue istruzioni, l’AI o le regolazioni.
- Con **Aggiungi** puoi affidare un altro compito a un nuovo aiutante. I documenti del progetto sono condivisi tra gli aiutanti.
- Hai già iniziato in chat? Scegli **Porta in un progetto** per proseguire da lì.

### Dal testo a una pagina web

In un progetto oppure in **Abilità → Creatore di siti**, prova a scrivere questo messaggio.

> Crea una pagina per un laboratorio che ripara telefoni e computer. Mostra tre servizi, gli orari e un pulsante per chiedere un preventivo. Su telefono il pulsante deve essere subito visibile. Usa un solo file HTML, con stile e script inclusi. Usa soltanto dati di esempio.

Quando l’app riconosce il codice HTML, puoi aprire l’**Anteprima sito**, controllarla nelle viste computer, tablet e telefono, ingrandirla e copiare il codice. Chiedi una modifica precisa, per esempio «Sul telefono metti gli orari sopra i servizi e restituisci l’intera pagina aggiornata». **Salva il sito** scarica il file HTML sul PC. Per metterlo online serve un passaggio separato.

![Un esempio per creare la pagina di un laboratorio di riparazioni](immagini/sito.png)

## Documenti

Carica un documento in **Regolazioni → Documenti → Carica un file** e spuntalo nella chat a cui deve servire. Puoi anche aggiungerlo durante la creazione di un progetto.

- Puoi utilizzare PDF, Word `.docx`, testo, Markdown, CSV, JSON, log e diversi formati di codice. Il limite di questa versione è 40 MB per file.
- Per un PDF scansionato l’app può tentare di riconoscere il testo con l’OCR di Windows. Controlla nomi, importi e date sull’originale.
- Se il testo è molto lungo, l’app seleziona localmente i passaggi più pertinenti alla domanda. Una ricerca può tralasciare informazioni, specialmente con termini diversi da quelli del documento.

**Una prova senza dati personali.** Carica il [file di esempio](esempi/laboratorio.txt) oppure salva queste tre righe in un file `laboratorio.txt` e caricalo.

```text
Il laboratorio è aperto dal lunedì al venerdì dalle 09 alle 18.
La diagnosi costa 25 franchi e viene scalata dal costo della riparazione se accetti il preventivo.
Il sabato si effettuano ritiri soltanto su appuntamento.
```

Chiedi «Posso passare sabato senza prenotazione? Quanto costa la diagnosi? In quanti giorni riparate il telefono? Cita la frase che giustifica ogni risposta». Le prime due risposte sono verificabili. Il tempo di riparazione manca e una buona risposta dovrebbe dirtelo.

## Chat, personaggi e regolazioni

In **Abilità** trovi Assistente, Programmatore, Traduttore, Insegnante, Creatore di siti e Fatti verificati (prudente). Puoi creare un personaggio con **Creane uno** e scrivere le tue istruzioni. Ogni personaggio dà indicazioni al modello. Anche quello prudente può sbagliare.

In **Regolazioni** scegli se applicare le modifiche alle chat nuove o alla conversazione aperta. In un progetto puoi regolare i singoli aiutanti.

| Controllo | A cosa serve |
| --- | --- |
| **Quanto ragiona** | Spento, Medio, Alto o Molto alto. L’effetto dipende dal modello e può aumentare l’attesa. |
| **Quanto testo ricorda** | Imposta il contesto, cioè lo spazio disponibile per richiesta, conversazione, documenti e risposta. Un valore maggiore può occupare più memoria. |
| **Fantasia** | Regola la temperatura. Prova un valore basso per estrarre dati e uno più alto per trovare idee. |
| **Come si comporta** | Scegli o modifica le istruzioni del personaggio. |
| **Prova veloce** | Con l’AI accesa, esegue una breve prova di generazione, velocità e ripetizioni. Mostra anche la latenza. Per valutare l’affidabilità servono esempi del tuo lavoro. |

Le chat vengono salvate sul PC. La cronologia che puoi riaprire può essere più lunga del testo che il modello riesce a considerare in una singola risposta.

## Programmare e provare codice

In **Abilità → Programmatore** chiedi, per esempio, «Scrivi una funzione Python che somma i prezzi 12,50 e 7,50 e verifica con un test che il totale sia 20». Puoi copiare il codice. Per i blocchi Python riconosciuti, **Avvia** apre il terminale integrato.

Il terminale è dedicato a programmi e test Python. Permette di leggere il risultato, fornire input, interrompere con **Ferma** e aprire la cartella del lavoro. Se mancano librerie l’app può proporne l’installazione. Nei progetti gli aiutanti possono predisporre prove e tentare correzioni in base agli errori.

**Leggi il codice e le richieste di installazione prima di autorizzarle.** Per le prime prove usa dati fittizi, mantieni la conferma manuale e scegli **Non provarlo** se hai dubbi. I limiti del terminale non garantiscono che un programma sia innocuo.

## Compressione

La compressione, chiamata anche *quantizzazione*, riduce lo spazio usato per rappresentare i numeri del modello. Può far entrare in memoria un file troppo grande, ma può anche peggiorare le risposte. Se il modello funziona già, ti suggerisco di provare prima l’autotaratura.

1. Apri **Le AI → Altro → Rendila più leggera**. Conserva il file originale e verifica di avere spazio per la copia e i file temporanei.
2. Guarda la **Radiografia GGUF** e confronta le modalità **Normale**, **Più Veloce** e **Ultra-Leggera**. Le dimensioni, la velocità e la qualità indicate come stime vanno verificate.
3. Inizia con **Automatico**. Se vuoi controllare la compressione, puoi forzare la misura della sensibilità con *imatrix*, scegliere **Massima precisione (AutoBit esatto)** o usare **Rapido (senza calibrazione)**.
4. Premi **Ottimizza e salva modello**. Segui l’avanzamento e, se serve, apri **Mostra log tecnico**. Puoi avviare la copia dal risultato.
5. Quando l’originale associato e lo strumento sono disponibili, usa **Misura la perdita reale** o **Misura la qualità reale**. Confronta poi i due file sulle stesse richieste e ripeti l’autotaratura per la copia.

**Come funziona GPS-AutoBit.** Alcuni livelli del modello tollerano meglio la compressione di altri. HoloCortex può assegnare più precisione alle parti delicate, come i livelli iniziali e finali, l’attenzione e il sistema che sceglie gli esperti. La tecnica GPS-Bookend usa la posizione e il tipo dei componenti. Con *imatrix* il programma può anche misurare la sensibilità su un testo di calibrazione. Trovi il dettaglio in **Mappa dei livelli**.

**Come leggere la qualità.** Lo strumento confronta la perplessità dei due file sullo stesso testo di prova. In genere un valore più basso indica che il modello prevede meglio quel testo. La percentuale ricavata dalla perplessità descrive quel confronto e non misura tutte le capacità del modello. Verifica sempre anche il risultato di un compito reale.

### Altri strumenti per esperti

- **Il tuo PC** mostra l’uso della memoria e le risorse disponibili. **PC di destinazione** permette di simulare profili da 4, 6, 8, 12, 16, 24 o 32 GB di RAM per pianificare una copia destinata a un altro computer.
- **Parametri di avvio** mostra scelte come livelli sulla GPU, contesto, cache KV e Flash Attention, dove supportati. La cache KV conserva dati utili a elaborare il testo già letto.
- **Comando e Ollama** permette di copiare il comando `llama-server` e il `Modelfile` per Ollama. Controlla percorsi, compatibilità e strumenti installati prima di riutilizzarli altrove.

![Pannello Regolazioni e strumenti per esperti](immagini/regolazioni.png)

## Dati e connessione

Il modello viene eseguito localmente. Dopo aver scaricato i componenti e il modello, per la normale chat locale puoi lavorare senza connessione. Installazione, catalogo online, download di modelli e librerie richiedono Internet. Anche il codice eseguito e le pagine create possono richiedere risorse esterne.

La demo usa `%LOCALAPPDATA%\Programs\HoloCortexDemo203`, separata dall’app principale. In `data` salva dati di lavoro, chat, testo estratto dai documenti e tarature in file locali leggibili. Chi ha accesso a quei file può leggerli. Le cartelle `models` e `optimized_models` ospitano i modelli scaricati e le copie create dall’app. La disinstallazione conserva i dati personali e i modelli.

Per le condizioni dei componenti e dei modelli consulta **Regolazioni → Crediti e licenze** e la pagina dell’autore di ogni modello. Le regole d’uso possono variare da un modello all’altro. Consulta anche gli [avvisi sui componenti di terzi](THIRD_PARTY_NOTICES.md).

## Problemi frequenti

| Cosa succede | Cosa provare |
| --- | --- |
| Il setup si interrompe | Controlla rete e spazio libero. Riprova o apri **Start → HoloCortex Demo 2.0.3 → Ripara**. Il registro si trova in `logs\install.log` nella cartella della demo. |
| L’app si apre ma manca il modello | Se è fallito solo il download facoltativo, vai in **Le AI** e scarica un modello o apri un GGUF locale. |
| La scheda video non viene utilizzata | Controlla il motore indicato alla fine dell’installazione e le risorse in **Il tuo PC**. Per isolare un problema GPU puoi usare **Configura solo CPU** dal menu Start. **Ripara** riattiva la scelta automatica. |
| Il modello si blocca o esaurisce la memoria | Chiudi i programmi pesanti, riduci **Quanto testo ricorda** e prova un modello più piccolo. |
| La prima parola tarda ad arrivare | Distingui il caricamento del file e la lettura della richiesta dalla successiva velocità di scrittura. Confronta anche una seconda domanda breve. |
| Il modello ripete parole o sbaglia spesso | Prova una nuova chat e confronta il risultato con un modello meno compresso. Una velocità elevata, da sola, dice poco sulla risposta. |

## Stato della demo

**Prova sul mio PC.** Ho provato la demo con l’installer **2.0.3.2** su **Windows 11 x64**, con un AMD Ryzen 7 8700F, 32 GB di RAM e una NVIDIA GeForce RTX 5060 Ti da 8 GB. Ho completato l’installazione automatica, controllato il rilevamento dell’hardware, eseguito l’autotaratura e usato il modello in chat. La prova riguarda un solo PC. L’uso effettivo di CUDA e le prestazioni su altre configurazioni restano da verificare.

**Altre verifiche.** La selezione del motore e del modello è stata provata su dieci configurazioni simulate. Le prove del backend compilato su Linux hanno incluso apertura di un GGUF, autotaratura, generazione di testo e salvataggio delle chat. Le schermate della guida provengono dall’ambiente di prova Linux.

**L’installer della beta è privo di firma digitale.**

La versione 2.0.3 non include il motore sperimentale B24 per GPT-OSS, l’assistente vocale con osservazione continua dello schermo o le funzioni indicate come **In arrivo**. Il pacchetto pubblico contiene il programma compilato e la documentazione. I pesi dei modelli si scelgono separatamente.

### Verifica del file

Nella cartella in cui hai salvato l’installer puoi calcolare l’impronta con PowerShell.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\HoloCortex_Demo_2.0.3_Setup_Auto_x64.exe"
```

L’impronta SHA-256 di questo installer, versione 2.0.3.2, è la seguente.

```text
c490e8fb2e99b1f38f5ba1823797cd56905512a831becbf9817b3723f9a432f6
```

## Come puoi aiutarmi

Se provi la demo, mi interessa soprattutto capire dove si ferma e dove ti fa risparmiare tempo. Puoi riportare i risultati in una [segnalazione su GitHub](https://github.com/Alien14793/HoloCortex/issues/new) usando questo schema. Prima di allegare schermate o registri, togli nomi, percorsi personali, conversazioni e documenti privati.

```text
Versione di Windows e versione di HoloCortex
Processore, RAM, scheda video e VRAM
Motore effettivamente avviato
Nome completo del modello GGUF, quantizzazione e contesto
Velocità e tempo della risposta tipo prima e dopo l’autotaratura
Compito provato e qualità del risultato
Eventuali errori e passaggi per riprodurli
```

## La mia storia

### Perché ho creato HoloCortex

**Come posso mantenere la mia famiglia ed essere più presente per mia moglie e i nostri figli?**

Vivo in Svizzera e sono papà di due bambini. Mia moglie ha la sclerosi multipla. Con i turni di pranzo e cena in cucina facevo fatica a starle vicino nei giorni delle cure e a occuparmi dei bambini.

Ho lasciato la ristorazione per cercare orari più adatti alla nostra vita. Ho fatto anche lavori temporanei come aiuto elettricista. Intanto cercavo un modo per costruirmi un lavoro mio, da poter fare anche da casa.

Riparando telefoni e computer ho preso un’abitudine. Prima di cambiare un pezzo cerco di capire dove sta il problema. Con l’AI ho fatto lo stesso.

Avevo un Ryzen 7 8700F, 32 GB di RAM e una RTX 5060 Ti con 8 GB di memoria video. Comprare un altro computer era una spesa importante. Volevo scoprire fin dove potevo arrivare con quello che avevo.

Volevo far girare un modello da oltre 100 miliardi di parametri a **20 token al secondo** e ottenere risposte utili.

In una prova sperimentale con GPT-OSS-120B ho visto quasi **37 token al secondo**. Poi ho guardato il testo. Dopo le prime parole l’AI continuava a ripetere due asterischi senza fermarsi.

**Da allora, prima leggo la risposta. Poi guardo la velocità.**

Con Qwen 35B in formato Q4_XL ho visto circa **34 token al secondo** solo dopo la taratura. Stesso PC, stesso file. Ecco perché ho voluto due pulsanti, **Autotaratura** e **Mostra le prove**.

Sono risultati delle mie prove personali. Il motore sperimentale usato con GPT-OSS-120B è separato dalla demo. Ogni computer va provato con il suo modello.

Spero che HoloCortex diventi il mio lavoro e mi permetta di esserci per mia moglie e i nostri figli. Spero anche che a qualcuno risparmi la spesa di un computer nuovo.

**Cosa sei riuscito a fare con il PC che hai già?**
