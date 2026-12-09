---
title: Creazione di Adobe Workfront Planning Unified Request Forms
description: Le richieste unificate rappresentano un’unica esperienza di modulo di richiesta in Workfront Planning. Utilizzalo per raccogliere le richieste di lavoro, indirizzarle al posto giusto e controllare chi può vedere, condividere e agire su ogni richiesta.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T16:16:12.330Z'
TQID: 'https://experienceleague.adobe.com/NIO9f8e9U7PgCBZ-jItYK-mo4LtyJLM-voXD8tKyTDs'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '974'
ht-degree: 5%
---

# Creazione di moduli di richiesta unificati Adobe Workfront Planning

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">Le informazioni contenute in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti. Dopo il rilascio in anteprima, le stesse funzioni sono disponibili mensilmente nell’ambiente di produzione per i clienti che hanno abilitato i rilasci rapidi. </span>

<span class="preview">Per informazioni sulle versioni rapide, vedere [Abilitare o disabilitare le versioni rapide per l&#39;organizzazione](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

Crea un modulo di richiesta che raccoglie le richieste e crea un progetto, un’attività o un problema in base alle impostazioni di indirizzamento. Per informazioni generali, vedere [Panoramica delle richieste unificate di Adobe Workfront Planning](/help/quicksilver/planning/requests/planning-unified-requests/planning-unified-requests-overview.md).

## Requisiti di accesso

È necessario effettuare una delle seguenti operazioni:

- Accesso amministratore di sistema
- Una licenza standard con autorizzazione per la creazione di moduli (per Planning, Gestisci accesso al tipo di record)

Gli utenti Light/Team e Free non possono creare moduli.

## Prima di iniziare

- Decidere a quale modulo si riferisce il modulo: Workflow o Planning.
- Decidi cosa deve creare una richiesta inviata: un progetto, un’attività o un problema.
- Se il modulo crea un’attività o un problema, identifica il progetto di destinazione.
- Se si prevede di condividere il modulo pubblicamente, non utilizzare campi calcolati, ricerche, riferimenti a campi nativi, campi di connessione o campi privati. Consulta Condividere il modulo (#4-share-the-form).

## &#x200B;1. Creare il modulo

1. Avvia un nuovo modulo di richiesta.
2. Select il modulo: **Flusso di lavoro** o **Pianificazione**.

   Scegli il modulo qui, non il tipo di oggetto. È possibile scegliere il tipo di oggetto nelle impostazioni di instradamento.
3. Denomina il modulo.

## &#x200B;2. Aggiungere e configurare i campi

1. Nel generatore di moduli di assegnazione aggiungere campi al modulo. Per creare un nuovo campo, utilizza l’opzione di creazione del campo nel generatore. Nuovi campi vengono aggiunti anche alla libreria dei campi nel generatore di moduli personalizzati.
2. Apri le impostazioni di ciascun campo per configurarlo, ad esempio le etichette e lo stato richiesto.
3. Evitare questi tipi di campo, che non sono supportati: connessione Planning, rollup, rollup a riga singola e Documenti.

### Aggiungi logica (facoltativo)

Utilizza il generatore di logica per aggiungere condizioni senza scrivere espressioni.

| Tipo di logica | Come impostarla |
| --- | --- |
| Convalida | Definisci le condizioni e inserisci il messaggio di errore visualizzato quando non sono soddisfatte |
| Modificabilità | Scegli **Modificabile** o **Sola lettura** quando vengono soddisfatte le condizioni |
| Valore predefinito | Select dalle opzioni di valore predefinite offerte per il tipo di campo |
| Formattazione | Scegliere uno stato del colore (Negativo, Positivo, Informativo, Avviso) e gli stili di testo (Grassetto, Corsivo, Sottolineato) |
| Visualizza/Ignora | Definisci le condizioni per mostrare o saltare il campo |

La logica è supportata sui campi di scelta, data e completamento automatico.

## &#x200B;3. Impostazione della creazione e dell&#39;instradamento degli oggetti

1. Passare a **Impostazioni → creazione e routing dell&#39;oggetto**.
2. Nel menu a discesa **Azione**, selezionare una delle opzioni seguenti. Le impostazioni seguenti dipendono dalla scelta.

### Crea un progetto singolo

| Impostazione | Note |
| --- | --- |
| Modello di progetto | Modello utilizzato per creare il progetto |
| Moduli personalizzati | Moduli personalizzati da allegare |
| Proprietario del progetto | Proprietario del nuovo progetto |
| Selettore moduli | Flusso di lavoro o pianificazione di Select |

- Se selezioni **Flusso di lavoro** nel selettore dei moduli, puoi facoltativamente impostare **Portfolio** e **Program**.
- Se si seleziona **Planning**, è necessario impostare il campo **Workspace**, **Tipo di record**, **Record** e **Connessione progetto**.

### Crea un’attività singola

| Impostazione | Note |
| --- | --- |
| Progetto di destinazione | Obbligatorio |
| Assegnatario | |
| Moduli personalizzati | |
| Priorità | |
| Attività principale | |

### Crea un progetto singolo

| Impostazione | Note |
| --- | --- |
| Progetto di destinazione | Obbligatorio |
| Tipo di problema | |
| Assegnatario | |
| Moduli personalizzati | |
| Priorità | |

> **Nota:** la modifica di **Azione** comporta la cancellazione di tutti i campi già configurati e la visualizzazione solo dei campi per la nuova selezione. Scegli l’azione prima di inserire le altre impostazioni.

## &#x200B;4. Condivisione del modulo

Decidere chi può inviare il modulo.

- **Condivisione interna:** Condivisione con utenti, team, ruoli, gruppi o società specifici. Questo è sempre disponibile.
- **Collegamento pubblico (moduli flusso di lavoro):** Attiva l&#39;opzione pubblico (&quot;Chiunque abbia il collegamento&quot;) nella finestra di dialogo Condividi, quindi salva. Se l&#39;opzione pubblica non viene visualizzata, non è abilitata per l&#39;ambiente in uso.

### Correzione di un messaggio di tipo &quot;Impossibile condividere&quot; o &quot;Impossibile salvare&quot;

Workfront blocca una condivisione pubblica o un salvataggio se il modulo include campi che gli utenti esterni non possono utilizzare. Il messaggio elenca i nomi dei campi.

- **Condivisione:** &quot;Impossibile condividere il modulo pubblicamente perché contiene i campi seguenti non disponibili per gli utenti esterni: {fields}. Rimuovi questi campi e riprova.&quot;
- **Salvataggio di un modulo già pubblico:** &quot;Impossibile salvare o pubblicare il modulo perché è condiviso pubblicamente e contiene i campi seguenti non disponibili per gli utenti esterni: {fields}. Rimuovi questi campi e riprova.&quot;

Per correggerlo, rimuovi i campi elencati, quindi condividi o salva di nuovo. I campi all’interno di una sezione Solo amministratore hanno restrizioni, anche se non sono contrassegnati come privati.

## &#x200B;5. Impostare le autorizzazioni di richiesta

1. Scegliere l&#39;autorizzazione predefinita che i mittenti ricevono per le loro richieste:
   - **Visualizza:** può visualizzare e commentare
   - **Contribute:** può visualizzare, modificare e commentare
   - **Gestisci:** tutto ciò che Contribute consente, oltre all&#39;eliminazione
2. È possibile aggiungere approvatori. Ogni richiesta inviata tramite il modulo viene inviata al cliente per l’approvazione.

## &#x200B;6. Pubblicare il modulo

1. Rivedi i campi, la logica, il routing e le impostazioni di condivisione.
2. Pubblica il modulo.

È necessario pubblicare prima di poter condividere il modulo per l’invio.

## &#x200B;7. Verifica il modulo

1. Aprire il modulo come mittente e inviare una richiesta di test.
2. Conferma la creazione del progetto, dell’attività o del problema corretto.
3. Nell’elenco delle richieste inviate, conferma che la richiesta venga visualizzata con lo stato previsto.

## Risoluzione dei problemi

| Problema | Probabile causa e risoluzione del problema |
| --- | --- |
| Opzione di condivisione pubblica mancante | La condivisione pubblica non è abilitata per il tuo ambiente |
| Impossibile salvare un modulo | Il modulo è condiviso pubblicamente e contiene un campo che gli utenti esterni non possono utilizzare. Rimuovi i campi elencati |
| I campi di indirizzamento sono scomparsi | Hai modificato **Azione**. Riconfigura i campi per la nuova selezione |
| Tipo di campo non disponibile | Connessione Planning, Aggregazione, Aggregazione riga singola e Documenti non sono supportati |
| I mittenti non riescono a trovare il modulo | Gli utenti Light/Team e Free possono trovare solo i moduli condivisi con loro. Gli utenti esterni possono inviare messaggi solo tramite un collegamento pubblico |


