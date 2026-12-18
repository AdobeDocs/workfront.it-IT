---
title: Migrazione da Airtable a Workfront Planning con CX Enterprise Coworker
description: È possibile spostare una base Airtable in Adobe Workfront Planning utilizzando Adobe CX Enterprise Coworker. Collaboratore legge la base, propone come la sua struttura si associa a Planning, crea un'area di lavoro corrispondente e vi carica i dati. Esaminare il piano e approvare ogni modifica prima di apportarla.
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-14T20:15:30.359Z'
TQID: 'https://experienceleague.adobe.com/sbbvb1V9vuwmJI88eASryDKMy2m-e48IY34u8K5qFiI'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 4957f3f7f5c299a052244809ed80d805a24c2a99
workflow-type: tm+mt
source-wordcount: '1043'
ht-degree: 0%
---

# Migrazione da Airtable a Workfront Planning con CX Enterprise Coworker

<!-- add to TOC and miniTOC-->
<!--below - from Claude, not edited yet, as of D ec 18, 2026-->

## Panoramica

È possibile spostare una base Airtable in Adobe Workfront Planning utilizzando il plugin Airtable Migration per Adobe CX Enterprise Coworker. Collaboratore legge la base, propone come la sua struttura si associa a Planning, crea un&#39;area di lavoro corrispondente e vi carica i dati. Esaminare il piano e approvare ogni modifica prima di apportarla.

Il collaboratore converte il contenuto di Airtable in Planning nel modo seguente:

* **Base:** diventa un&#39;area di lavoro di Planning.
* **Le tabelle** diventano tipi di record.
* **I campi:** diventano campi nel tipo di record corrispondente. I campi a selezione singola mantengono le opzioni originali. Le date diventano campi data, il budget diventa un campo valuta, le ore stimate diventano un campo numero e i campi di testo lungo, ad esempio il testo dell&#39;obiettivo, rimangono lunghi.
* **Record:** caricati nei tipi di record corrispondenti.
* **I record collegati:** diventano connessioni Planning. Airtable memorizza ogni collegamento su entrambe le tabelle, in modo che Coworker crei ogni relazione una sola volta e salti i campi inverso duplicati.

I dati vengono caricati in questo ordine: area di lavoro, tipi di record e campi, record e quindi connessioni. Al termine dell&#39;operazione, vengono confrontati i conteggi dei record per ogni tabella e i record dei controlli a campione.

Il collega ha accesso in sola lettura alla tua base Airtable. Non modifica o elimina nulla in Airtable.

L’esempio riportato in questo articolo migra una base di lancio primaverile del prodotto con quattro tabelle (Team, Canali, Campagne e Deliverables) e 33 record.

### Requisiti di accesso

* Un amministratore di Workfront deve completare la configurazione una tantum descritta in questo articolo.
* Devi disporre di un account Airtable che possa accedere alla base di cui vuoi eseguire la migrazione e che possa creare un token di accesso personale.
* È necessaria l&#39;autorizzazione per creare aree di lavoro in Workfront Planning.

### Limitazioni

* Airtable è l&#39;unica fonte supportata. La migrazione da monday.com è elencata come prossima.
* Coworker non effettua un confronto record per record separato rispetto a Airtable. Rivedi i dati al termine della migrazione.
* I campi Valuta utilizzano USD se Collaboratore non è in grado di determinare il codice valuta dall’impostazione della tabella di velocità.

## Completare la configurazione una tantum

Completa questi due passaggi prima della prima migrazione. Non è necessario ripeterli per le migrazioni successive.

### Consenti strumenti di scrittura

Un amministratore completa questo passaggio una volta per ogni istanza di Workfront. Senza gli strumenti di scrittura, Coworker è in grado di leggere Workfront ma non di creare nulla.

1. In Workfront, vai a **Configurazione** > **Sistema** > **Preferenze**.
2. Nella sezione **Preferenze Coworker &amp; MCP**, attiva **Strumenti MCP di scrittura**.
3. Seleziona **Salva**.

### Installare il plug-in Airtable Migration

Ogni utente installa il plug-in una volta. In alternativa, un amministratore può installarlo una sola volta per l’intera organizzazione.

1. In Workfront, apri il commutatore dell&#39;app e seleziona **Collaboratore**.
2. Vai a **Personalizzazioni** > **Plug-in**.
3. Cerca **Airtable**.
4. Installare il plug-in **Airtable Migration**. Una volta installata, la scheda mostra un pulsante **Rimuovi**.
5. (Facoltativo) Per installare il plug-in per l&#39;intera organizzazione, un amministratore seleziona la scheda **Organizzazione** nella parte superiore della pagina e la installa al suo posto della scheda **Utente**.

## Migrare la base Airtable

### Passaggio 1: avviare la migrazione

1. In Workfront Planning, passare alla pagina **Aree di lavoro** e selezionare **Crea area di lavoro**.
2. Select **Esegui migrazione dati**.
3. Nella finestra di dialogo **Esegui migrazione dati da un altro strumento**, selezionare **Airtable**, quindi selezionare **Start**.

Il collaboratore si apre in un pannello accanto alla pagina.

### Passaggio 2: Collegare Airtable

Il collega ha bisogno di un token di accesso personale che gli consenta l’accesso in sola lettura alla tua base.

1. Nella finestra di dialogo **Connetti Airtable**, seleziona **Crea un token in Airtable**. Airtable Builder Hub si apre in una nuova scheda.
2. Nell&#39;hub Builder selezionare **Crea token**.
3. Nel campo **Nome** immettere un nome per il token, ad esempio `Workfront Planning read access`.
4. In **Accesso**, selezionare **Aggiungi una base** e aggiungere solo la base di cui si desidera eseguire la migrazione.
5. In **Ambiti**, selezionare **Aggiungi un ambito** e aggiungere entrambi gli ambiti:
   * `data.records:read` per leggere i tuoi record
   * `schema.bases:read` per leggere la struttura della tua base
6. Select **Crea token** e copia il token.
7. Torna a Workfront, incolla il token nel campo **Token di accesso personale**, quindi seleziona **Connetti e avvia**.

Il token viene salvato nei segreti di Coworker e inizia a leggere la base.

### Passaggio 3: rivedere il piano

Il collaboratore elenca le basi delle tabelle aeree, compila un inventario delle tabelle e dei conteggi dei record e quindi propone un piano. Nell&#39;esempio sono stati trovati tutte e quattro le tabelle e 33 i record.

Prima di apportare qualsiasi modifica, Collaboratore riepiloga come la base verrà mappata a Planning e chiede dove caricare i dati.

1. Esaminare la mappatura proposta di tabelle, campi e collegamenti.
2. Nella domanda **Workspace**, seleziona una delle seguenti opzioni:
   * **Nuova area di lavoro:** crea un&#39;area di lavoro denominata in base e utilizza la mappatura come mostrato.
   * **Area di lavoro esistente:** carica i dati in un&#39;area di lavoro denominata.
   * **Modifica mappatura:** consente di descrivere le modifiche apportate alla mappatura.
3. Select **Invia**.

Puoi anche digitare una domanda chiarificatrice o chiedere a Collaboratore di eseguire un&#39;operazione diversa nella finestra di messaggio.

### Passaggio 4: Approvare le modifiche

Dopo l’invio della risposta, il collaboratore crea l’area di lavoro. Richiede l&#39;autorizzazione una volta per ogni nuovo tipo di modifica, ad esempio la creazione di tipi di record e la creazione di record.

1. Quando un collaboratore di **richiede l&#39;autorizzazione per eseguire l&#39;operazione seguente** viene visualizzata la scheda, controlla l&#39;operazione.
2. Select il segno di spunta per approvarla o seleziona la X per rifiutarla.
3. Ripetere l&#39;operazione per ogni scheda visualizzata fino al termine di Collaborator.

Se un passaggio non riesce, Collaboratore lo tenta nuovamente. Nell’esempio, i campi della data non sono formattati correttamente, quindi Collaboratore li ha ritentati insieme ai campi di connessione.

## Verifica i risultati

Al termine della migrazione, Collaboratore segnala gli spostamenti. Il riepilogo include una tabella che confronta il conteggio dei record di ogni tabella Airtable con il numero di record creati in Planning e note sul mapping di campi e collegamenti.

1. Nel riepilogo, selezionare **Apri area di lavoro**.
2. Aprire ogni tipo di record e verificare che i record, i valori dei campi e le connessioni siano corretti. Ad esempio, nel tipo di record Campagne, verifica che lo stato, il budget, l’obiettivo, la data di lancio, il proprietario, i canali e i risultati finali siano stati generati.
3. Confrontare i conteggi con la base Airtable. Nell’esempio, il team aveva 6 record, Canali 7, Campagne 5 e Deliverables 15, e sono stati creati tutti.

La tua base Airtable è ora pronta per la pianificazione in Workfront.
