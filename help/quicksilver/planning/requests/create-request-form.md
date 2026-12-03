---
title: Creazione e gestione di un modulo di richiesta in Adobe Workfront Planning
description: Dopo aver selezionato un tipo di record nell'area Adobe Workfront Planning, è possibile creare un modulo di richiesta e associarlo a tale tipo di record. Puoi quindi condividere un collegamento con altri utenti interni o esterni. Gli utenti con un collegamento al modulo possono compilare i valori dei campi e, inviandolo, possono aggiungere un nuovo record per il tipo di record ad esso associato.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 49f25b03-90bb-4317-9e48-289fd61df791
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/j4ZFzyPot9XkML8u1-kmO6x4lRR3X2SGBwfthepmir0'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '3468'
ht-degree: 2%
---
# Creare e gestire un modulo di richiesta in Pianificazione di Adobe Workfront

<!--update the metadata with real information when making this available in TOC and in the left nav-->

<!--this article needs to be re-built - the structure is odd; some of the information needs to move to other articles - like the approval information - there is a standalone approval article - move there-->

<!--take Preview and Production references at Production time-->


<span class="preview">Le informazioni evidenziate in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti. Dopo il rilascio in anteprima, le stesse funzioni sono disponibili mensilmente nell’ambiente di produzione per i clienti che hanno abilitato i rilasci rapidi. </span>

<span class="preview">Per informazioni sulle versioni rapide, vedere [Abilitare o disabilitare le versioni rapide per l&#39;organizzazione](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

È possibile creare un modulo di richiesta e associarlo a un tipo di record in Adobe Workfront Planning. È quindi possibile condividere il modulo con altri utenti, che possono inviare richieste per creare record di quel tipo.

In questo articolo viene descritto come un manager area di lavoro può creare un modulo di richiesta associato a un tipo di record.

Per informazioni sull&#39;invio di una richiesta a un tipo di record per la creazione di un record, vedere [Inviare richieste di Adobe Workfront Planning per la creazione di record](/help/quicksilver/planning/requests/submit-requests.md).

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Pacchetto Adobe Workfront</p></td> 
   <td> 
<ul> 
<li><p>Qualsiasi Workfront o flusso di lavoro con un pacchetto Planning</p></li>
   Oppure
<li><p>Qualsiasi pacchetto Planning acquistato come prodotto standalone</p></li></ul>
   </td> </tr>
  <tr> 
   <td role="rowheader"><p>Licenza di Adobe Workfront</p></td> 
   <td><p>Standard flusso di lavoro</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Licenza Adobe Planning</p></td> 
   <td><p>Standard di pianificazione</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Configurazione del livello di accesso</p></td> 
   <td> <p>È necessario aggiungere sia un flusso di lavoro che un tipo di licenza Planning al livello di accesso quando si dispone sia di un flusso di lavoro che di un pacchetto Planning</p>   
</td> 
  </tr>  
  <tr> 
   <td role="rowheader"><p>Autorizzazioni sugli oggetti</p></td> 
   <td>   <p>Gestire le autorizzazioni per un’area di lavoro o un tipo di record</p>  
   <p>Gli amministratori di sistema dispongono delle autorizzazioni per tutte le aree di lavoro, incluse quelle non create</p>  </td> 
  </tr>  
</tbody> 
</table>

Per ulteriori informazioni sui requisiti di accesso a Workfront, vedere [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Limitazioni della visualizzazione di campi e valori nei moduli di richiesta

Dopo l’invio di una richiesta, la visualizzazione di determinati campi nel modulo di richiesta e la successiva visualizzazione dei relativi valori nei record o nella pagina dei dettagli della richiesta sono soggette a limitazioni.

Per informazioni sull&#39;invio di richieste Workfront Planning, vedere [Inviare richieste Adobe Workfront Planning per la creazione di record](/help/quicksilver/planning/requests/submit-requests.md).

* Di seguito sono riportate le limitazioni relative alla visualizzazione di determinati campi nei moduli di richiesta, nei record creati da un modulo di richiesta o nella pagina dei dettagli della richiesta:

  * Non è possibile aggiungere campi dei tipi seguenti a un modulo di richiesta:

    * Creato da, Ultima modifica da, Approvato da
    * Data di creazione, Data ultima modifica, Data approvazione
    * ID record
    * Campi di ricerca di oggetti Workfront
    * Campi di ricerca dei record connessi di Workfront Planning

* Di seguito sono riportate le differenze tra la visualizzazione dei formati dei campi nel generatore di moduli di richiesta e la formattazione dei valori dei campi nel record o nella pagina dei dettagli della richiesta:

  * I campi Valuta, Numero e Percentuale vengono visualizzati come un tipo di campo di testo a riga singola nel generatore di moduli.

    Tuttavia, il formato del campo viene mantenuto e i valori del campo vengono visualizzati come valuta, numeri e percentuali dopo l’invio della richiesta, nel tipo di record e nella pagina dei dettagli della richiesta.

* Di seguito viene descritto come alcuni valori di campo vengono visualizzati nei moduli di richiesta e nelle pagine dei dettagli della richiesta:

  * La formattazione speciale per i campi Valuta, Numero e Percentuale non viene mantenuta. Ad esempio, la precisione decimale non viene mantenuta per i valori di questi campi in queste aree.
  * I valori dei campi Persone vengono visualizzati come ID.
  * I campi formula che non fanno riferimento ad altri campi o calcoli non visualizzano alcun valore. Ad esempio, un campo con una formula `STRING` visualizza un valore &quot;N/D&quot;.
  * I campi formula che fanno riferimento ai campi Valuta visualizzano i valori senza tenere conto dei tassi di cambio.
  * I valori dei campi Paragrafo visualizzano un valore &quot;N/A&quot; nel modulo di richiesta e visualizzano tag HTML invece del testo formattato nella pagina dei dettagli della richiesta.

* Non è possibile aggiungere moduli di richiesta a tipi di record globali nell&#39;area di lavoro secondaria.

  Per ulteriori informazioni, vedere [Panoramica del tipo di record tra aree di lavoro](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md).

## Creare un modulo di richiesta

Per creare un modulo di richiesta, è necessario completare le operazioni seguenti:

* Aggiungere un nuovo modulo e configurarne i campi e gli elementi di contenuto
* Configura le impostazioni del modulo per aggiungere approvazioni e opzioni di completamento per le richieste future
* Pubblica modulo

### Aggiungere un nuovo modulo

{{step1-to-planning}}

1. Fare clic sull&#39;area di lavoro in cui si desidera aggiungere i record.

   Viene aperto il workspace e i tipi di record vengono visualizzati come schede.

1. Fare clic su una scheda del tipo di record. Per informazioni sulla creazione di un tipo di record, vedere [Creare tipi di record](/help/quicksilver/planning/architecture/create-record-types.md).

   La pagina del tipo di record viene visualizzata nella visualizzazione a cui si è effettuato l&#39;ultimo accesso. Per impostazione predefinita, nella vista a elenco viene visualizzata una pagina del tipo di record.

1. Fai clic sul menu **Altro** ![Altro menu](assets/more-menu.png) a destra del nome del tipo di record nell&#39;intestazione della pagina, quindi fai clic su **Crea modulo di richiesta** se stai creando il modulo per la prima volta. Fai clic su **Moduli di richiesta**.

   Viene aperta la pagina **Moduli di richiesta** e le richieste vengono visualizzate nella vista a elenco.

   ![Pagina moduli di richiesta](assets/request-forms-in-list-view.png)

1. Fai clic su **Nuovo modulo di richiesta** per aggiungere un nuovo modulo.

   Viene visualizzata la casella **Crea modulo di richiesta**.

1. Nella casella **Crea modulo di richiesta**, aggiorna il nome del modulo di richiesta. Per impostazione predefinita, il nome del modulo è **Modulo senza titolo**. <!--check this; you logged a bug to rename it to 'Untitled request form' but was it fixed?-->
1. (Consigliato) Fai clic sul menu **Altro** accanto al nome del modulo di richiesta, quindi fai clic su **Rinomina** per aggiornarne il nome

   Oppure

   <span class="preview">Nell&#39;ambiente di anteprima, fare clic all&#39;interno del campo del nome del modulo nel modulo di richiesta per aggiornare il nome.</span>
1. (Facoltativo) Aggiungi una **Descrizione** per il modulo di richiesta.

   <!--Not possible yet: The Description is visible when you access the request form from the Requests area of Workfront.-->

1. Fai clic su **Crea**.

   Il generatore di moduli di richiesta per il tipo di record selezionato viene aperto nella scheda **Modulo**.

   ![Modalità di modifica modulo richiesta campagne](assets/campaigns-request-form-edit-mode.png)

   Per impostazione predefinita, il modulo di richiesta contiene le seguenti informazioni:

   * Campi record disponibili nella vista tabella del tipo di record selezionato.

     I campi contenuti nel modulo di richiesta saranno visibili a tutti coloro che inviano una richiesta a questo tipo di record.

   * **Sezione predefinita**: questa è l&#39;interruzione di sezione predefinita che Workfront applica al modulo di richiesta. Tutti i campi record vengono visualizzati nell&#39;area **Sezione predefinita**.
   * Campo **Oggetto**: campo che identificherà la richiesta in Workfront. La configurazione e il valore del campo **Subject** non sono modificabili.

     >[!NOTE]
     >
     >* Il campo **Subject** richiede un valore quando è visibile nel modulo di richiesta. Tuttavia, è possibile rimuovere il campo **Oggetto**, se necessario, e i richiedenti non lo visualizzeranno nel modulo al momento dell&#39;invio della richiesta.
     >* Quando in un modulo di richiesta manca il campo **Oggetto** ma è presente un campo Nome per il nome del record futuro, al nome della richiesta viene automaticamente assegnato lo stesso nome del record creato.
     >* Quando nel modulo di richiesta mancano i campi **Subject** e **Name**, la richiesta viene denominata in base al seguente pattern: `< Request form name > < Entry date of the request >`; il record è denominato **Untitled**.
     >* Per visualizzare le informazioni del campo **Oggetto** in Workfront Planning, è possibile aggiungere il campo di connessione **Richiesta originale** al tipo di record associato al modulo di richiesta. Per informazioni, vedere [Tipi di record di connessione](/help/quicksilver/planning/architecture/connect-record-types.md).


1. (Facoltativo) Passa il puntatore del mouse su tutti i campi del modulo che desideri rimuovere, quindi fai clic sull&#39;icona **x** per rimuoverli. Vengono aggiunti alla scheda **Campi** a sinistra del modulo.

1. (Facoltativo) Per rimuovere la **sezione predefinita** dal modulo, eseguire le operazioni seguenti:

   1. Rimuovi tutti i campi dalla **sezione predefinita**.
   1. Fai clic sulla scheda **Elementi di contenuto** e aggiungi una nuova sezione, quindi aggiungi un nome per la sezione.
   1. Aggiungi campi alla nuova sezione.
   1. Fai clic sull&#39;icona **x** per rimuovere la **sezione predefinita**.
1. Fare clic su un campo qualsiasi, quindi utilizzare i controlli nel pannello destro del modulo per definirne le dimensioni o una delle seguenti informazioni:

   * **Dimensioni**: controlla lo spazio occupato dal campo nel modulo. Non disponibile per tutti i tipi di campo.
   * **Etichetta**: questo è il nome del campo che verrà visualizzato nel modulo di richiesta. Questo non modifica il nome del campo record.
   * **Istruzioni**: aggiungere ulteriori informazioni sul campo.

   * **Scelte**: disponibile solo per i campi selezionati. Esegui una delle operazioni seguenti:

     * Fare clic su **Ordina scelte dalla A alla Z** per ordinarle automaticamente.
     * Trascinare e rilasciare le scelte o ordinarle manualmente.
     * Fai clic sull&#39;icona **Impostazioni** ![Icona Impostazioni](assets/settings-icon.png), quindi **Select per impostazione predefinita** per indicare quale scelta è l&#39;opzione predefinita, oppure **Nascondi scelta** per nasconderla.

   >[!TIP]
   >
   >Non è possibile rinominare o rimuovere scelte in un modulo di richiesta Planning. È necessario modificare le scelte dei campi nella vista a tabella del tipo di record.

1. Nell&#39;area **Impostazioni avanzate**, selezionare una delle opzioni elencate di seguito. Non tutte le opzioni sono disponibili per tutti i tipi di campo.

   * **Imposta un campo obbligatorio**: se selezionata, il campo deve avere un valore. In caso contrario, il modulo non può essere inviato.
   * **Aggiungi logica**: definisci quali condizioni devono essere soddisfatte affinché il campo venga visualizzato o nascosto. La logica di aggiunta è disponibile solo quando i campi sono o sono preceduti da campi a selezione singola e multipla. Le regole di convalida e di valore predefinito non sono disponibili per tutti i tipi di campo.

   Selezionare una delle opzioni seguenti:

   * **Visualizzazione**
   * **Ignora**
   * **Valore predefinito**
   * **Convalida**
   * **Formattazione**
   * **Modificabilità**

   Per ulteriori informazioni, vedere [Aggiungere regole di logica a campi e moduli personalizzati](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md).

   >[!TIP]
   >
   >Il tipo di campo di ciascun campo viene visualizzato nella parte superiore del pannello di destra, dopo aver selezionato il campo nel modulo.

1. (Facoltativo) Fare clic con il pulsante lungo del mouse su un campo, trascinarlo e rilasciarlo in un&#39;altra posizione del modulo.
1. (Facoltativo) Fai clic sulla scheda **Elementi di contenuto** sul lato sinistro del modulo e aggiungi i seguenti elementi:

   * **Testo descrittivo**: aggiungere istruzioni per una nuova sezione, ad esempio.
   * **Interruzione di sezione**: area del modulo contenente diversi campi.

     >[!TIP]
     >
     >La creazione di un modulo di richiesta Planning è simile alla creazione di un modulo personalizzato Workfront. Per ulteriori informazioni, vedere [Creare un modulo personalizzato](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

1. (Facoltativo) Fare clic su **Anteprima** per visualizzare la modalità di visualizzazione del modulo per gli altri utenti che lo utilizzeranno per inviare una richiesta.
1. Continuare con una delle operazioni seguenti:

   * [Configurare le impostazioni del modulo](#configure-form-settings) per configurare ulteriori dettagli per il modulo
   * [Pubblica modulo](#publish-form) per pubblicare il modulo in modo che gli utenti possano inviarvi richieste
   * [Condividi un modulo di richiesta](#share-a-request-form) per condividere il modulo con altri o pubblicamente

### Configurare le impostazioni del modulo

Nella scheda Impostazioni è possibile impostare le regole di approvazione, configurare quando una richiesta creata da questo modulo verrà contrassegnata come Completata e assegnare le autorizzazioni predefinite agli utenti che interagiscono con richieste future inviate tramite il modulo.

Le regole di approvazione definiscono il processo di approvazione in base ai valori dei campi nelle richieste inviate.

Ad esempio, se un modulo di richiesta ha il campo &quot;Tipo di campagna&quot;, è possibile creare una regola che invia la richiesta a una persona quando il campo ha il valore &quot;Digitale&quot; e a una persona diversa quando ha il valore &quot;Stampa&quot;.

Nel processo di approvazione sono supportate più fasi. Quando vengono prese tutte le decisioni necessarie in una fase, inizia la fase successiva e gli approvatori della nuova fase ricevono una notifica e-mail.

Per ulteriori informazioni sull&#39;aggiunta di approvazioni, vedere [Aggiungere l&#39;approvazione a un modulo di richiesta](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

Le opzioni di completamento consentono di impostare se una richiesta è contrassegnata come completata al momento della creazione dell&#39;oggetto richiesto o al momento del completamento dell&#39;oggetto creato. È possibile definire quando l&#39;oggetto viene completato in base a una condizione specificata.

Utilizzare la sezione Autorizzazioni nell&#39;area Impostazioni di un modulo di richiesta per definire le autorizzazioni predefinite dei richiedenti <span class="preview">e dei non richiedenti</span> per le richieste create utilizzando il modulo.

Per configurare le impostazioni del modulo:

1. Inizia a creare o modificare un modulo di richiesta, come descritto nella sezione [Inizia a creare un modulo di richiesta](#begin-creating-a-request-form).

   Il modulo di richiesta per il tipo di record selezionato viene aperto nella scheda Modulo.
1. (Facoltativo) Configura i dettagli del modulo come descritto in [Configura dettagli modulo](#set-up-form-details).

1. Per iniziare a configurare le regole di approvazione, fai clic su **Approvazioni** ![Icona Approvazioni](assets/approvals-icon-on-form.png) nell&#39;area di navigazione a sinistra.

   Puoi creare regole di approvazione in una o più fasi e assegnare utenti o team a un’approvazione.

   Per ulteriori informazioni sull&#39;aggiunta di approvazioni, vedere [Aggiungere l&#39;approvazione a un modulo di richiesta](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

1. Fai clic su **Richiedi opzioni di completamento** nel pannello a sinistra.
1. Selezionare una delle opzioni seguenti:

   * **La richiesta è stata completata al momento della creazione dell&#39;oggetto richiesto**. La richiesta verrà completata al momento della creazione del record.
   * **La richiesta è stata completata quando l&#39;oggetto richiesto è stato completato**: questa operazione completerà la richiesta quando il record verrà contrassegnato come completato.

1. (Condizionale) Se hai selezionato che la richiesta venga contrassegnata come completata quando l’oggetto richiesto è completato, seleziona il campo e il valore che indica quando l’oggetto è completo. Ad esempio, è possibile selezionare il campo Stato e il valore Completo per completare la richiesta quando lo stato dell&#39;oggetto creato è impostato su Completo.

1. Fai clic su **Autorizzazioni** nel pannello a sinistra per configurare le autorizzazioni di cui disporranno gli utenti per le richieste inviate utilizzando questo modulo per impostazione predefinita. Le autorizzazioni concesse qui avranno effetto immediato per le richieste future e non influiranno sulle richieste esistenti.
1. <span class="preview">Nella sezione **Accesso richiedente**,</span> Select indica il livello di autorizzazione per le richieste inviate a questo modulo per gli utenti che inviano le richieste utilizzando questo modulo:

   * **Visualizza**: tutti i richiedenti possono aggiungere commenti e condividere il modulo.
   * **Contribuisci**: tutti i richiedenti possono aggiungere commenti, condividere e modificare il modulo.
   * **Gestisci**: tutti i richiedenti possono aggiungere commenti, condividere, modificare ed eliminare il modulo. Questa è l’autorizzazione predefinita.

1. (Facoltativo) <span class="preview">Nella sezione **Accesso richiedente**,</span> Deseleziona le autorizzazioni granulari per ogni livello di autorizzazione per impedire a **Chiunque invii questa richiesta** di eseguire le azioni seguenti:

   * Commento
   * Condividi
   * Modifica. Non disponibile per la visualizzazione.
   * Elimina. Non disponibile per Contribute e View.

     >[!TIP]
     >
     >L’autorizzazione granulare deselezionata qui risulterà inattiva quando condividi la richiesta con tali utenti dalla pagina della richiesta.

1. <span class="preview">Nella sezione **Accesso di altri utenti**, selezionare il livello di autorizzazione per le richieste inviate a questo modulo per **Tutti in questa area di lavoro**: </span>

   <div class="preview">

   * **Nessun accesso**: nessun utente nell&#39;area di lavoro può accedere alle richieste inviate utilizzando questo modulo.
   * **Visualizzazione**: gli utenti di Workspace possono aggiungere commenti e condividere il modulo. Questa è l’autorizzazione predefinita.
   * **Contribute**: gli utenti di Workspace possono aggiungere commenti, condividere e modificare il modulo.
   * **Gestione**: gli utenti di Workspace possono aggiungere commenti, condividere, modificare ed eliminare il modulo.

   </div>

1. <span class="preview">(Facoltativo) Nell&#39;elenco delle autorizzazioni possibili, deselezionare le autorizzazioni granulari per ogni livello di autorizzazione per impedire agli utenti dell&#39;area di lavoro di eseguire le azioni seguenti:</span>

   <div class="preview">

   * Commento
   * Condividi
   * Modifica. Non disponibile per la visualizzazione.
   * Elimina. Non disponibile per Contribute e View.

   </div>

1. <span class="preview"> Aggiungi persone, gruppi, team e ruoli di aziende nella casella fornita nella parte inferiore di questa sezione, per indicare gli utenti che non hanno inviato la richiesta che disporranno delle autorizzazioni specificate. </span>

1. <span class="preview"> Nel campo **Cerca persone, gruppi, team, ruoli e aziende**, inizia ad aggiungere entità e concedi loro le autorizzazioni Visualizza, Contribuisci o Gestisci.</span>
   >[!TIP]
   >
   ><span class="preview">L&#39;autorizzazione granulare deselezionata qui verrà disabilitata quando si condivide la richiesta con tali utenti dalla pagina della richiesta.</span>

1. <span class="preview">Fare clic su **compilazione modulo AI** per configurare un prompt personalizzato quando si utilizza la funzionalità **Compila modulo** durante l&#39;invio delle richieste. </span>

   >[!TIP]
   >
   ><span class="preview">Per rendere effettiva la richiesta, è necessario allegare un file quando si utilizza AI per compilare il modulo di richiesta. </span>

1. <span class="preview">Attiva **Abilita impostazione prompt predefinito**, quindi aggiungi un prompt predefinito. </span>

   <span class="preview">Visualizzare la richiesta nel modo più dettagliato possibile. Ad esempio, se si utilizzano sempre file con date in essi quando si utilizza il modulo di riempimento, è possibile aggiungere al prompt &quot;Memorizza sempre date in formato europeo&quot;. </span>

   <span class="preview">Quando si utilizza la funzionalità **Compila modulo** e si allega un file quando si invia una richiesta utilizzando questo modulo, AI eseguirà le modifiche prescritte in questo prompt predefinito per la nuova richiesta. Dovrai rivedere le modifiche prima di inviarle. </span>

   ![Esempio di prompt predefinito per compilazione modulo IA](assets/ai-form-fill-with-default-prompt-example.png)

1. Continua con [Pubblica modulo](#publish-form).

1. Fai clic su **Salva**.

### Pubblica modulo

1. Dopo aver creato il modulo e averlo salvato, fai clic su **Pubblica** per pubblicare il modulo e ottenere un collegamento univoco.

   Si verificano le seguenti situazioni:

   * Il pulsante **Pubblica** è stato rimosso.

     Il modulo diventa disponibile nell’area Richieste del menu Principale in Workfront.
   * Il pulsante **Annulla pubblicazione** sostituisce il pulsante **Pubblica**. Facendo clic su di esso, il modulo non sarà accessibile.
   * Un pulsante **Condividi** è stato aggiunto al modulo.

1. Fai clic su **Condividi** per condividere il modulo con altri.

   Per informazioni sulla condivisione di un modulo di richiesta, vedere la sezione [Condividere un modulo di richiesta](#share-a-request-form) in questo articolo
1. Fare clic sulla freccia rivolta a sinistra a sinistra del nome della maschera nell&#39;intestazione per chiudere la maschera.

   Viene aperto l&#39;elenco **Moduli di richiesta** e il modulo viene visualizzato nell&#39;elenco.

## Condivisione di un modulo di richiesta

1. Passare a un elenco di moduli di richiesta ed eseguire una delle operazioni seguenti:

   * Fai clic sul menu **Altro** ![Altro menu](assets/more-menu.png) a destra del nome del modulo di richiesta nella pagina del tipo di record.
   * Fare clic sul nome di un modulo di richiesta nell&#39;elenco per aprirlo.

1. Fai clic su **Condividi** per condividere il modulo con altri.

1. Per condividere il modulo internamente, selezionare la scheda **Condivisione interna**, cercare il nome di un utente, team, mansione, gruppo o società nel campo **Concedi l&#39;accesso per inviare il modulo**, quindi selezionarlo quando viene visualizzato nell&#39;elenco. L&#39;autorizzazione **Invia** è selezionata per impostazione predefinita per ogni entità.

1. (Facoltativo) Fai clic sul menu a discesa dopo il nome di un&#39;entità, quindi fai clic su **Rimuovi** per rimuoverli dall&#39;elenco e interrompere la condivisione del modulo con loro.

   >[!NOTE]
   >
   >Oltre a team, gruppi, aziende e ruoli, puoi condividere solo con gli utenti che sono stati aggiunti al Adobe Admin Console. Non è possibile aggiungere utenti solo Workfront. Per informazioni, vedere [Gestione degli utenti in Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md).

1. Nella sezione **Chi può inviare richieste tramite questo modulo**, selezionare una delle opzioni seguenti per indicare i tipi di utenti che possono accedere al modulo:

   * Possono accedere solo le persone invitate
   * Chiunque con accesso alla visualizzazione, o superiore, all’area di lavoro
   * Chiunque con accesso per contribuire, o superiore, all’area di lavoro

   ![Casella di condivisione per il modulo di richiesta](assets/share-box-for-request-form.png)

1. (Facoltativo) Fai clic su **Copia collegamento** per condividere il collegamento al modulo con gli utenti che hanno accesso al modulo e inviare richieste. Il collegamento viene copiato negli Appunti e puoi condividerlo con altri utenti.
1. Per condividere il modulo pubblicamente, seleziona la scheda **Condivisione pubblica**, quindi attiva l&#39;impostazione **Crea collegamento pubblico**. È disattivata per impostazione predefinita.

   ![Condivisione pubblica per modulo di richiesta](assets/share-request-form-publicly-tab.png)

   >[!WARNING]
   >
   >* Quando si abilita l&#39;impostazione **Crea collegamento pubblico**, chiunque può accedere al modulo e inviare un nuovo record, anche persone esterne all&#39;organizzazione che non dispongono di un account Workfront.
   >
   >* Un modulo contenente i seguenti tipi di campi non può essere condiviso pubblicamente:
   >
   >     * Connessioni Workfront o Adobe Experience Manager
   >     * People
   >

1. Scegli una **data di scadenza collegamento**.

   È possibile selezionare date future entro 180 giorni dalla data corrente.

   >[!TIP]
   >
   >Dopo la scadenza della data di condivisione, il modulo di richiesta non è più disponibile nell’area Richieste di Workfront e i collegamenti condivisi con altri utenti non sono più accessibili.

   Gli utenti riceveranno un errore dopo la scadenza del collegamento e, prima di poter accedere nuovamente al modulo, è necessario aggiornare la data del collegamento e generare un nuovo collegamento da condividere.

1. (Facoltativo e condizionale) Fare clic su **Salva** per salvare i dettagli di condivisione per il modulo.
1. (Condizionale) Se il modulo è stato salvato in precedenza, fare clic su **Copia collegamento**.

   Le opzioni di condivisione del modulo vengono salvate e il collegamento viene copiato negli Appunti. Ora puoi condividerlo con altri utenti.

   Per informazioni sulla creazione di record mediante un collegamento a un modulo di richiesta, vedere [Inviare richieste Adobe Workfront Planning](/help/quicksilver/planning/requests/submit-requests.md).

1. (Condizionale) Se hai aperto il modulo, fai clic su **Salva** nell&#39;angolo inferiore destro della scheda **Modulo** per salvare il modulo.

## Gestire i moduli di richiesta esistenti

1. Fare clic sull&#39;area di lavoro in cui si desidera gestire i moduli di richiesta.

   Viene aperto il workspace e i tipi di record vengono visualizzati come schede.

1. Fare clic su una scheda del tipo di record. Per informazioni sulla creazione di un tipo di record, vedere [Creare tipi di record](/help/quicksilver/planning/architecture/create-record-types.md).

1. Fai clic sul menu **Altro** ![Altro menu](assets/more-menu.png) a destra del nome del tipo di record nell&#39;intestazione della pagina, quindi fai clic su **Moduli di richiesta**.

   Viene aperta la pagina **Moduli di richiesta** e tutti i moduli di richiesta associati al tipo di record vengono visualizzati in una vista a elenco.
1. (Facoltativo) Aggiorna i seguenti elementi di visualizzazione nella pagina **Moduli di richiesta** per modificare la modalità di visualizzazione delle informazioni nella tabella:

   * Colonne
   * Raggruppamento
   * Altezza righe

   Per ulteriori informazioni, vedere [Gestire la visualizzazione elenco](/help/quicksilver/planning/views/manage-the-list-view.md).

1. (Facoltativo) Passa il puntatore del mouse sul nome di un modulo di richiesta nella visualizzazione elenco, quindi fai clic sul menu **Altro** ![Altro menu](assets/more-menu.png) a destra del nome del modulo e fai clic su una delle seguenti opzioni:

   * **Modifica modulo**: fare clic qui per modificare ulteriormente le informazioni nel modulo.
   * **Annulla pubblicazione**: fare clic qui per annullare la pubblicazione del modulo che lo rimuove dall&#39;area Richieste di Workfront.
   * **Condividi**: fare clic qui per modificare gli utenti che hanno accesso al modulo.
   * **Copia collegamento**: fare clic qui per copiare rapidamente il collegamento del modulo di richiesta senza aprire il modulo.
   * **Elimina**: fare clic qui per eliminare il modulo. Tutte le richieste e i record aggiunti utilizzando il modulo non vengono eliminati. Impossibile recuperare il modulo.

   ![Altro menu nel modulo di richiesta dall&#39;elenco dei moduli di richiesta](assets/more-menu-on-request-form-from-request-forms-list.png)

1. Fare clic sulla freccia rivolta a sinistra a sinistra di **Moduli di richiesta** nell&#39;intestazione per chiudere l&#39;elenco dei moduli di richiesta.

   <!--
   Not possible anymore: 
      The record type page opens. 
   1. (Optional and conditional) Click the **More** menu ![More menu](assets/more-menu.png) to the right of the record type name in the header, then do one of the following: 
      
      1. Click **Update request form** to make any changes to the request form, then click a request form to open and edit it.
      1. Click **Copy link to request form**  to share the link to the form with others. 
   -->

1. (Facoltativo) Vai all&#39;area **Richieste** in Workfront e trova il modulo condiviso per inviare una richiesta. Per informazioni, vedere [Inviare le richieste di Adobe Workfront Planning per la creazione di record](/help/quicksilver/planning/requests/submit-requests.md).

<!--

This information is for unified intake process: 

<div class="preview">

#### Create a request form from the Requests area of Workfront

1. Click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon.png) in the upper-right corner of Adobe Workfront, or (if available), click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon-left-nav.png) in the upper-left corner, then click **Requests**.
1. In the upper-right corner of the screen, click **Request forms**.
1. (Conditional) If you are editing an existing request form, select it from the list, then continue to [Configure the form](#confgure-the-form).
1. If you are creating a new request form, in the upper-right corner of the screen, click **New request form**.

   The Create request form box opens

1. In the Create request form box, update the name of the request form. By default, the name of the form is **Untitled form**. 
1. In the Object types field, select the record type that the request form will be associated with. Record types are grouped into the workspace that they exist within.
1. (Optional) Add a **Description** for the request form. 

1. Click **Create**. 

   The request form for the selected record type opens in the Form tab.
1. Continue to [Set up details for the request form](#set-up-details-for-the-request-form).

</div>

-->

<!--
#### Set up Configuration details

>[!NOTE]
>
>This tab is available only in the Production environment.

On the Configuration tab, you can set the approval process and configure when a request created from this form will be marked as Completed.

1. Begin creating or editing a request form, as described in the section [Begin creating a request form](#begin-creating-a-request-form).
   
    The request form for the selected record type opens in the Form tab. 
1. (Optional) Set up any form details, as described in [Set up Form details](#set-up-form-details).    

1. (Optional) If you want to add approvers, click the **Configuration** tab, then add at least one user or team to the **Approvers** field to approve new requests for this record form. 

   ![Configuration tab](assets/configuration-tab.png)

   (******)-below bullet list is duplicated in the Add approval to a request form article(****)

   * You can add one or several approvers to a request form.
   * If at least one approver rejects the request, the request is rejected and the record is not created. The request remains in the Requests area of Workfront.
   * If you add more than one approver, and the Only one decision is required option is not enabled, all approvers must make a decision before a request is either approved or rejected.
   * If a team is set as an approver, only one decision is required from the team.

   For more information about adding approvals to request forms, see [Add approval to a request form](/help/quicksilver/planning/requests/add-approval-to-request-form.md). 

1. (Conditional) If you want the record to be created after any one of the approvers has approved it, check the **Only one decision is required** checkbox.

1. Select whether you want a request created from this form to be marked complete when the requested object is created, or when the requested object is completed.
1. (Conditional) If you have selected for the request to be marked complete when the requested object is completed, select the field and value that indicate when the object is complete. For example, you could select the field Status and the value Complete to complete the request when the created object's status is set to Complete.
1. Continue to [Set up Automations details](#set-up-configuration-details) if you want to configure more details for the form, or go to [Complete request form creation](#complete-request-form-creation).

-->

<!--
 
<div class="preview">

#### Set up Automations

You can configure automations in Adobe Workfront Planning that, when activated, create objects in Workfront or records in Workfront Planning when triggered from a Planning record. 

For information on creating automations in other areas of Workfront Planning, see [Configure Adobe Workfront Planning automations](/help/quicksilver/planning/records/configure-automations-to-create-records.md).

1. On the automation's details page, update the following fields in the **Triggers** section: 

   * **Trigger**: Select the action that will trigger the automation. Currently, the only available trigger for request form automation is `When request object status equals pending creation`.

1. Update the following fields in the **Actions** section: 

   * **Actions**: Select the action that you want Workfront to perform when triggering the automation. This is a required field. 
   Currently, the only available Action for request form automation is `Create record`.

     >[!TIP]
     >
     >After you saved the automation, you can no longer change the action selected in this field.
1. Continue to  [Complete request form creation](#complete-request-form-creation).


</div>

-->




