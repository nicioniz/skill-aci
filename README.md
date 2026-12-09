# `skill-aci`
Una skill per aiutarti nel fare brainstorming e preparare incontri parrocchiali e AC. Non scrive lezioni né scalette preconfezionate: affianca chi prepara l'incontro come un altro educatore che ragiona insieme a lui.

Lavoriamoci insieme!

> Questo repository è un progetto personale e non è un prodotto ufficiale di Azione Cattolica.

## Comandi
Poi puoi attivare in qualsiasi momento uno dei comandi qui sotto.

| Comando | Cosa fa | Esempio |
|---|---|---|
| `/confronto` | Ragiona con te da pari: una mossa alla volta, restituisce quello che hai detto, mette sul tavolo anche i suoi dubbi, non dà verdetti e chiude con una domanda aperta. | `/confronto vorrei un incontro sulla fiducia ma non so da dove partire` |
| `/facilitatore` | Propone attivazioni e dinamiche con tempo, materiali poveri, consegna e debriefing, partendo dalla funzione che serve al gruppo. | `/facilitatore proponi un'attivazione sul tema dell'ascolto` |
| `/esegeta` | Legge un brano facendo emergere tensioni narrative, il legame con la vita di un educatore oggi e 3 domande aperte. | `/esegeta Gv 21, 1-19` |
| `/diavolo` | Mette alla prova la proposta come farebbe un educatore stanco a fine giornata e suggerisce una modifica concreta. | `/diavolo valuta questa scaletta` |
| `/sintesi` | Distilla il lavoro fatto in una scheda di una pagina. | `/sintesi` |

### La scheda di `/sintesi`

In quest'ordine:

1. **Icona biblica**, solo se durante il lavoro si è fissato con chiarezza un brano guida.
2. **Obiettivo e impronta**: l'obiettivo dice dove si vuole arrivare; l'impronta racconta in 3-5 righe il percorso dell'incontro e il segno che vuole lasciare.
3. **Blocchi temporali**, con minutaggio, obiettivo della fase, dinamica e messaggio chiave.

## Installazione
### Claude.ai (web, desktop, mobile)
 
1. Scarica il file `.skill`.
2. In Claude vai su **Customize > Skills**, premi **+**, poi **Create skill** e **Upload a skill**, e carica il file.
3. Attiva la skill con l'interruttore. Per le persone con piano Free, Pro o Max serve che sia attiva l'opzione "Code execution and file creation" in **Settings > Capabilities**; sui piani Team ed Enterprise vanno attivate dall'amministratore le impostazioni dell'organizzazione.
 
I nomi dei menu e i requisiti possono cambiare: la guida aggiornata è nel [Centro assistenza di Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
 
### Claude Code
 
Copia la cartella `skill-aci/` in una di queste posizioni:
 
| Dove | Percorso | Disponibile |
|---|---|---|
| Personale | `~/.claude/skills/skill-aci/` | in tutti i tuoi progetti |
| Progetto | `.claude/skills/skill-aci/` | solo nel progetto |
 
La skill si invoca con `/skill-aci` oppure viene caricata da Claude quando la richiesta corrisponde alla descrizione. Documentazione: [Extend Claude with skills](https://code.claude.com/docs/en/skills).
 
Nota: `/confronto`, `/facilitatore` e gli altri sono parole chiave che la skill interpreta, non comandi registrati in Claude Code. Se il terminale li intercetta, scrivili come argomento della skill (`/skill-ac /confronto ...`) o in linguaggio naturale ("usa skill-ac in modalità confronto: ...").

### Gemini (web)
La strada è caricare `skill-aci` come skill.

1. Vai su [gemini.google.com](https://gemini.google.com), nella barra laterale apri **Customize** e poi **Skills** (se non trovi "Customize", prima clicca **More**). A seconda della versione la voce può chiamarsi **Settings > Skills**.
2. Premi **Create** e poi **Upload**.
3. Seleziona lo ZIP.
4. Controlla la skill caricata e salva.

Per usarla, in una chat scrivi `/` seguito dal nome (presto `@`) e scegli `skill-aci`.

Limiti da tenere presenti:
- Caricare una skill insieme ai file di riferimento è possibile per ora solo da Gemini web e dall'app per Mac, non dall'app mobile.
- Le skill non funzionano ancora con Canvas e Deep Research.
- Dato che `/` serve a richiamare le skill, scrivi i comandi di `skill-aci` senza barra: `confronto: ...`, `facilitatore: ...`, `sintesi`.

Guida di riferimento: [Dai Gems alle skill](https://support.google.com/gemini/answer/18560919).

### ChatGPT (web)
Su chatgpt.com esiste la funzione **Skills**, ma secondo la guida di OpenAI è disponibile per gli utenti idonei dei piani Business, Enterprise, Healthcare ed Edu, in base alle impostazioni dello spazio di lavoro. Con un piano personale (Free, Go, Plus, Pro) potresti non vederla.

Se la vedi:

1. Nella barra laterale apri **Plugins**, poi nel Plugin Directory la scheda **Skills**.
2. Premi **Create** (o **Add**) e scegli **Upload from your computer**, poi carica la cartella o lo ZIP di `skill-aci`.
3. ChatGPT scansiona la skill prima di renderla disponibile. Se il caricamento è bloccato, chiedi all'amministratore di attivare "Enable skill uploading".

Per usarla, ChatGPT la richiama da solo quando serve, oppure la scegli scrivendo `@skill-aci` nel messaggio. Come per Gemini, scrivi i comandi senza barra: `@skill-aci confronto: ...`.

Se Skills non è disponibile nel tuo piano:
- I GPT personalizzati non si possono creare con un account personale e OpenAI ha annunciato che verranno ritirati in favore dei plugin, quindi non sono una base solida.
- Il metodo che funziona sempre è aprire una nuova chat, incollare il contenuto di `skill-aci/SKILL.md` come primo messaggio e allegare i due file di `references/`. Ripetilo a ogni nuova conversazione.

Guida di riferimento: [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).


### Compatibilità
La skill segue il formato aperto delle skill (una cartella con `SKILL.md` e file di supporto), quindi la stessa cartella funziona sulle piattaforme che lo supportano. Quello che cambia è dove si carica e come si richiama. Le funzioni e i piani cambiano spesso: se un passaggio non corrisponde, controlla la guida ufficiale della piattaforma.

[^1]
[^1]: [Qua](https://it.wikipedia.org/wiki/Salvatore_Schillaci)
