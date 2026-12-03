---
title: Inviare richieste di Adobe Workfront Planning
description: Dopo che un utente ha condiviso un collegamento a un modulo di richiesta da una pagina di tipo di record in Adobe Workfront Planning, è possibile aggiungere una richiesta per la creazione di record per il tipo di record associato al modulo di richiesta.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 635045c5-17e6-483e-912b-4e9617571137
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/-ksnbkmFi7s42lp3Fnb6uVaO3JCseU48W9VSacVY-GI'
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '3300'
ht-degree: 1%
---
# Inviare richieste di Pianificazione di Adobe Workfront per creare record

<!--update title when there will be more functionality added to the Planning requests, besides creating records-->


<span class="preview">Le informazioni evidenziate in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti. Dopo il rilascio in anteprima, le stesse funzioni sono disponibili mensilmente nell’ambiente di produzione per i clienti che hanno abilitato i rilasci rapidi. </span>

<span class="preview">Per informazioni sulle versioni rapide, vedere [Abilitare o disabilitare le versioni rapide per l&#39;organizzazione](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Dopo che un responsabile dell&#39;area di lavoro crea un modulo di richiesta per un tipo di record in Adobe Workfront Planning, è possibile utilizzare il modulo per inviare richieste che creeranno record per il tipo di record associato al modulo.

È possibile inviare una richiesta di Workfront Planning dalle aree seguenti:

* Dall’area Richieste di Workfront o dal widget Richieste personali nella Home.
* Da un collegamento diretto al modulo di richiesta condiviso.
* Dalla pagina del tipo di record, quando si aggiunge un nuovo record inviando una richiesta. Per informazioni, vedere [Creare record](/help/quicksilver/planning/records/create-records.md).

Questo articolo descrive come inviare una richiesta per aggiungere nuovi record a un tipo di record dall’area Richieste di Workfront o da un collegamento condiviso.

I responsabili Workspace possono creare moduli di richiesta che è possibile utilizzare come utente o come persona esterna per inviare richieste ai tipi di record di Planning. Le richieste creano record per il tipo di record associato al modulo di richiesta.

Per informazioni su come un manager area di lavoro può creare un modulo di richiesta e associarlo a un tipo di record, vedere [Creare e gestire un modulo di richiesta in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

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
<p>Qualsiasi Workfront o flusso di lavoro con un pacchetto Planning</p> 
Oppure
<p>Qualsiasi programma Workfront Planning acquistato come prodotto standalone</p> 
 </tr> 
  <tr> 
   <td role="rowheader"><p>Licenza di Adobe Workfront</p></td> 
   <td><p>Qualsiasi</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licenza Adobe Planning</p></td> 
   <td><p>Qualsiasi</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Configurazione del livello di accesso</p></td> 
   <td> <p>È necessario aggiungere sia un flusso di lavoro che un tipo di licenza Planning al livello di accesso quando si dispone sia di un flusso di lavoro che di un pacchetto Planning</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Autorizzazioni sugli oggetti</p></td> 
   <td>   <p>Visualizza o autorizzazioni superiori per un’area di lavoro e un tipo di record, se sei un utente di Workfront</p>  </td> 
  </tr>  
</tbody> 
</table>

Per ulteriori informazioni sui requisiti di accesso a Workfront, vedere [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Prerequisiti

Prima di inviare una richiesta a un modulo di richiesta Workfront Planning, è necessario disporre dei seguenti elementi:

* In Workfront Planning devono esistere gli elementi seguenti:

  * Un’area di lavoro
  * Un tipo di record
  * Modulo di richiesta associato a un tipo di record.

    Per informazioni, vedere [Creare un modulo di richiesta in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

* Il modulo di richiesta deve essere condiviso in modo da potervi accedere. Esistono i seguenti scenari:

  * Internamente, il modulo deve essere condiviso con utenti che dispongono di autorizzazioni di visualizzazione o di livello superiore per l&#39;area di lavoro.

    Gli utenti di Workfront possono accedere al modulo da un collegamento o trovare il modulo di richiesta nell’area Richieste di Workfront.

  * Esternamente, condividendo un collegamento al modulo record con utenti esterni che non dispongono di un account Workfront.

    Gli utenti di Workfront possono anche accedere al collegamento condiviso con persone esterne.

* Se condiviso con un collegamento, il collegamento al modulo non deve essere scaduto.

## Considerazioni sull&#39;invio di richieste a Workfront Planning

* È possibile modificare una richiesta inviata solo prima di creare un record da essa. Una volta creato il record, non è più possibile modificare la richiesta inviata.
* Ogni richiesta sottomessa crea un record per il tipo di record associato al modulo utilizzato, se il modulo non è associato a un&#39;approvazione o se l&#39;approvazione è stata concessa da tutti gli approvatori.
* I record creati mediante l&#39;invio di moduli di richiesta sono identici ai record aggiunti tramite qualsiasi altro metodo in Workfront Planning.

  Per informazioni, vedere [Creare record](/help/quicksilver/planning/records/create-records.md).
* I record creati mediante l’invio di moduli di richiesta sono collegati alla richiesta originale. Impossibile rimuovere la connessione.
* Puoi visualizzare sia i record creati che le richieste utilizzate per crearli nelle seguenti aree:
  * Area Richieste in Workfront.
  * In un campo connesso di una pagina del tipo di record in Workfront Planning quando si aggiunge la richiesta come record connesso.
  * In un campo connesso dell&#39;area Dettagli di un record in Workfront Planning quando si aggiunge la richiesta come record connesso.

  >[!TIP]
  >
  >È possibile visualizzare il nome della richiesta nel campo Oggetto nell&#39;area Richieste di Workfront o nel campo Richiesta originale di connessione in Workfront Planning.

* Le richieste Planning inviate sono visibili solo nella nuova esperienza di richiesta. Non è possibile visualizzare le richieste Planning nell’esperienza di richiesta legacy.

  Per informazioni, vedere [Creare e inviare richieste](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).
* Esistono limitazioni nella visualizzazione di determinati tipi di campo in un modulo di richiesta o nella pagina dei dettagli della richiesta dopo l’invio di un modulo.

  Per informazioni, vedere [Creare e gestire un modulo di richiesta in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

* Quando si sottomette un modulo di richiesta per creare record da un tipo di record globale, i nuovi record vengono salvati nel tipo di record principale o secondario, a seconda della posizione da cui li si sottomette.

  <!--
   Depending on which environment you use to submit requests and create records,
   -->
  Quando si inviano moduli per moduli di richiesta associati a tipi di record globali, si verificano gli scenari seguenti:

  * Quando si sottomette un modulo di richiesta dalla pagina di un tipo di record globale secondario, il record viene visualizzato nella pagina del tipo di record secondario. Gli utenti visualizzeranno inoltre il nuovo record nella pagina del tipo di record principale, se dispongono dell&#39;accesso per visualizzare l&#39;area di lavoro secondaria.
  * Quando si invia un modulo di richiesta dalla pagina del tipo di record principale o si utilizza qualsiasi altro metodo descritto in questo articolo, i record vengono visualizzati nella pagina del tipo di record principale.
  * Se il campo **Workspace** è disponibile nel modulo di richiesta e l&#39;utente sceglie manualmente un&#39;area di lavoro specifica in cui aggiungere il record, il record viene salvato in tale spazio, indipendentemente dal fatto che il modulo sia stato selezionato dalle pagine del tipo di record principale o secondario.

  <!--
   * In the Production environment:
        * If you submit a request form associated with a global record type using any method described in this article, the records display in the primary record type's page. 
   -->

  Per ulteriori informazioni, vedere [Panoramica del tipo di record tra aree di lavoro](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md).

* Puoi condividere una richiesta con altri dopo averla inviata.

  Per informazioni, vedere [Condividi richieste Planning](/help/quicksilver/planning/requests/share-requests.md).


<!--
Not sure how to change the request status, but dev also said: Changing the names of the statuses might lead to some inconsistency between unified-approvals-service and intake-approvals-flow.
-->

## Inviare una richiesta a Workfront Planning nell&#39;area Richieste di Workfront

{{step1-to-requests}}

1. Attiva l&#39;impostazione **Usa nuova esperienza** nell&#39;angolo superiore destro dello schermo.
L&#39;attivazione di questa impostazione rende disponibili i moduli di richiesta di Workfront Planning nell&#39;area **Richieste** di Workfront.

   >[!TIP]
   >
   >
   >Per poter inviare richieste di Workfront Planning in quest&#39;area, è necessario soddisfare le seguenti condizioni:
   >
   >* La società ha acquistato una licenza Workfront Planning.
   >
   >* Puoi accedere alla visualizzazione di almeno un’area di lavoro.

1. Fai clic all&#39;interno di **Quale richiesta desideri inviare?** finestra di dialogo per aprire un elenco di moduli di richiesta

   Oppure

   <span class="preview">Nell&#39;ambiente di anteprima, fare clic su **Richiesta** nella casella di conversazione. </span>
1. Select un modulo di richiesta dall’elenco oppure inizia a digitare il nome del modulo di richiesta, quindi selezionalo quando viene visualizzato nell’elenco.

   Viene visualizzata una finestra con il nome del modulo di richiesta nella parte superiore.

   >[!TIP]
   >
   >Le code di richieste di Workfront contengono il nome della coda e il nome del modulo nell’elenco delle richieste. I moduli delle richieste di Planning visualizzano solo il nome del modulo nell&#39;elenco delle richieste.

1. Aggiorna il campo **Oggetto**. Questo è il nome della richiesta. Questo è un campo obbligatorio.
1. Aggiorna il campo **Name**. Questo è il nome del record futuro.

   >[!TIP]
   >
   >Il campo **Name** è univoco per la tua organizzazione e potrebbe contenere un&#39;etichetta diversa nella tua istanza di Workfront. Il campo è il campo principale del record.

1. Aggiorna i campi rimanenti nel modulo di richiesta. I campi con un asterisco rosso sono obbligatori.

   >[!TIP]
   >
   >I valori dei campi dei record dipendenti collegati sono limitati dalle regole di dipendenza tra i record. Per ulteriori informazioni, vedere [Gestire le connessioni dipendenti](/help/quicksilver/planning/architecture/manage-dependent-connections.md).
   >
   ><span class="preview">Quando si verifica un conflitto nei valori selezionati di un campo dipendente nel modulo di richiesta, è necessario risolvere il conflitto prima di salvare il modulo.</span>

1. (Facoltativo e condizionale) Fai clic su **Compila modulo** per allegare un file e chiedere ad AI di compilare il modulo con le informazioni all&#39;interno del file. <!--Workfront fills in the fields on the form based on information from previous requests.-->

   >[!TIP]
   >
   >* Per utilizzare la funzionalità Compila modulo, la tua organizzazione deve consentire **Compilazione modulo AI** nell&#39;area Preferenze di sistema.
   >
   >     Per istruzioni, consulta [Utilizzare il riempimento del modulo basato su IA per compilare una richiesta utilizzando prompt o documenti](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).
   >
   >* <span class="preview">Se il gestore dell&#39;area di lavoro ha aggiunto un prompt predefinito al modulo di richiesta, AI compila il modulo con informazioni basate sulle regole stabilite nel prompt predefinito.
   >
   >     Per ulteriori informazioni, vedere [Creare e gestire un modulo di richiesta in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).



1. (Condizionale) Se la tua organizzazione consente il **riempimento modulo AI**, puoi caricare i documenti come prompt. IA utilizza questi documenti per compilare il modulo e puoi accettare o rifiutare i suggerimenti di IA prima di inviare la richiesta.


   Per istruzioni, consulta [Utilizzare il riempimento del modulo basato su IA per compilare una richiesta utilizzando prompt o documenti](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).
1. Fai clic su **Invia**.

   Il modulo di richiesta si chiude e si torna all&#39;area **Richieste**.

   Il modulo viene inviato e si verificano gli eventi seguenti:

   * Se il modulo di richiesta non è stato associato a un’approvazione, la richiesta viene aggiunta all’elenco Richieste nell’area Richieste Workfront e al widget Richieste personali nella Home e viene aggiunto un nuovo record al tipo di record associato al modulo.

     I campi seguenti visualizzano le informazioni sulle richieste e sui record nell&#39;area Richieste e nel widget Richieste personali nella Home:

     * **Oggetto**: nome della richiesta originale aggiunto nell&#39;area Richieste. Impossibile nascondere o rimuovere il campo **Oggetto** dall&#39;elenco delle richieste. Il nome include un collegamento che apre la pagina della richiesta in Planning.
     * **Oggetto creato**: nome del record creato dalla richiesta visualizzato in Planning. Il nome dell’oggetto creato presenta un collegamento che apre il record creato dalla richiesta.
     * **Tipo di oggetto**: nome dell&#39;area di lavoro e del tipo di record in cui sono stati creati i record dalla richiesta in Planning.
     * **Stato**: lo stato dell&#39;oggetto della richiesta. Per ulteriori informazioni sugli stati delle richieste, vedere [Visualizza richieste inviate](/help/quicksilver/manage-work/requests/create-requests/locate-submitted-requests.md).
     * **Modulo di richiesta**: nome del modulo di richiesta associato al tipo di record in Planning.
     * **Stato oggetto creato**: lo stato del record creato.

   * Se il modulo di richiesta è stato associato a un&#39;approvazione, la richiesta viene aggiunta all&#39;elenco Richieste nell&#39;area Richieste Workfront e al widget Richieste personali con stato **Revisione in sospeso**. Un nuovo record viene aggiunto alla pagina del tipo di record solo dopo che è stato approvato dagli approvatori.

     Per informazioni, vedere [Aggiungere un&#39;approvazione a un modulo di richiesta](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

   * È possibile aggiungere il campo di connessione **Richiesta originale** a un tipo di record in Planning per visualizzare il nome della richiesta originale che ha creato un record. Per informazioni, vedere [Tipi di record di connessione](/help/quicksilver/planning/architecture/connect-record-types.md).
   * La richiesta è visibile solo al proprietario, all&#39;approvatore e agli utenti che dispongono almeno delle autorizzazioni di visualizzazione per l&#39;area di lavoro. Gli amministratori di Workfront possono visualizzare tutte le richieste inviate a qualsiasi area di lavoro del sistema.
   * Ricevi una notifica in-app e un messaggio e-mail che informa che la richiesta è stata inviata correttamente o è stata inviata per la revisione.
   * Se il modulo di richiesta era associato a un’approvazione, gli approvatori ricevono una notifica in-app e un messaggio e-mail per rivedere e approvare la richiesta.

     L’e-mail di conferma o di notifica dell’approvazione contiene un collegamento alla richiesta.

1. (Facoltativo) Fai clic su **Visualizza la richiesta** nel messaggio di conferma o sul nome della richiesta nell&#39;elenco per aprire la richiesta, oppure fai clic sull&#39;icona **X** per chiudere la conferma.
1. (Facoltativo) Per gestire la modalità di visualizzazione delle informazioni nell’elenco delle richieste, aggiorna i seguenti elementi di visualizzazione per l’elenco:

   * Visualizzazione
   * Filtro
   * Colonne
   * Raggruppamento
   * Formatta celle
   * Altezza riga

   Per informazioni, vedere [Utilizzare elenchi avanzati](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

1. Fai clic sul nome di una richiesta nell’elenco.

   Viene visualizzata la pagina dei dettagli della richiesta.

   ![Pagina di richiesta con commento](assets/new-request-page-with-comment.png)

1. (Facoltativo) Immetti un commento nell&#39;area **Commenti**.
1. (Facoltativo e condizionale) Se la richiesta è in attesa di approvazione e hai aperto la richiesta, fai clic sull&#39;icona **Altro** ![Altro menu](assets/more-menu.png) a destra del nome della richiesta, quindi fai clic su **Modifica** o fai doppio clic sui campi nella richiesta per modificarli.

   >[!NOTE]
   >
   >
   >* La modifica di una richiesta è possibile solo quando un record non è ancora stato creato e la richiesta è in attesa di approvazione.
   >* Alcuni campi sono di sola lettura e non è possibile modificarli.
   >* Non è più possibile modificare una richiesta dopo la creazione di un record.
   >* <span class="preview">Quando si verifica un conflitto nei valori selezionati di un campo dipendente nella richiesta, è necessario risolvere il conflitto prima di salvare la richiesta.</span>

1. (Facoltativo) Dopo aver modificato la richiesta, fai clic su **Invia modifiche**.
1. (Condizionale) Se il modulo di richiesta non è associato a un&#39;approvazione o se la richiesta è stata approvata, fare clic sul nome della richiesta, quindi sul nome del record nel campo **Oggetto creato**.

   La pagina del record viene visualizzata in Workfront Planning.

   >[!TIP]
   >
   >* Se il campo principale del record non è stato aggiornato nel modulo di richiesta, il nome del record nel campo Record della richiesta viene visualizzato come **Senza titolo**.
   >
   >* Se il modulo di richiesta è associato a un’approvazione, questa deve essere concessa prima di poter accedere al record dalla pagina della richiesta. Il record viene creato solo dopo la concessione dell’approvazione.
   >  Per informazioni sull&#39;approvazione delle richieste, vedere [Approvare una richiesta in Adobe Workfront Planning](/help/quicksilver/planning/requests/approve-request.md).

1. (Facoltativo) Fare clic sul nome del tipo di record **&#x200B;**.

   La pagina del tipo di record viene visualizzata in Workfront Planning.

<!-- 
Moved from line 223, just after the "For information, see [Use enhanced lists]..." This is due to rendering bug.
Removing this as this is covered at a higher level in the Use enhanced lists article: 
1. (Optional) From the requests list, do any of the following:
   * Click **Filters** and start adding conditions for what requests you want to view in the Requests list. 
      ![Editing filters in the Requests area](assets/filters-editing-box-in-requests-planning-tab.png)
      You can filter by the following fields:  
      * **Workspace**: The workspace the request form is associated with.
      * **Object type**: The record type the request form is associated with.
      * **Entry date**: The date when the request was submitted.
      * **Request form**: The name of the request form used to submit the request.
      * **Status**: The status of the request.
      * **Entered by**: The name of the user who added the request. If the request was added by someone outside of Workfront, the **Entered by** field shows `N/A`.
      You can have multiple filters joined by either **And** or **Or**.
      The request list is filtered automatically, as you add the filter conditions.  
   * Click **Columns** to open the **Fields visibility and order** box, then hide, show, or rearrange the columns in the request list. 
      >[!TIP]
      >
      >You cannot add any more columns. 
      ![Columns editing box in Requests area](assets/columns-editing-box-in-requests-planning-tab.png)
   * Click the **+** icon in the upper-right corner of the request list to open the **Column manager** and add or remove columns in the requests list. 
-->

## Sottomettere una richiesta Planning da una pagina di tipo record

È possibile inviare una richiesta quando si aggiungono nuovi record da una pagina del tipo di record.

{{step1-to-planning}}

1. Fare clic sulla scheda per un&#39;area di lavoro, quindi sulla scheda per un tipo di record a cui si ha accesso per creare i record.
1. In qualsiasi visualizzazione della pagina del tipo di record, fare clic su Nuovo record, quindi su **Invia una richiesta**.

   >[!TIP]
   >
   >I moduli di richiesta devono essere creati e pubblicati prima che l&#39;opzione **Invia una richiesta** venga aggiunta alla funzionalità **Nuovo record**.

1. Fai clic su **Continue** (Continua).

1. (Condizionale) Se il tipo di record include più moduli di richiesta, fare clic sul modulo di richiesta che si desidera utilizzare nella casella **Nuova richiesta**.

   Viene aperto il modulo di richiesta.
1. Inizia a immettere tutte le informazioni in tutti i campi disponibili

   Oppure fai clic su **Compila modulo** per fare in modo che AI compili il modulo. Workfront compila i campi del modulo in base alle informazioni contenute nelle richieste precedenti.

   >[!TIP]
   >
   >Se la tua organizzazione consente il **riempimento modulo AI** nell&#39;area Preferenze di sistema, puoi caricare i documenti come prompt. IA utilizza questi documenti per compilare il modulo e puoi accettare o rifiutare i suggerimenti di IA prima di inviare la richiesta.
   >
   >Per istruzioni, consulta [Utilizzare il riempimento del modulo basato su IA per compilare una richiesta utilizzando prompt o documenti](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).


1. Fai clic su **Invia richiesta**.

   La richiesta viene inviata.

1. (Facoltativo) Fai clic su una delle seguenti opzioni:

   * **Invia un&#39;altra richiesta** per aprire un nuovo modulo.
   * **Visualizza la richiesta** per aprire la nuova richiesta.
   * L&#39;icona **X** nell&#39;angolo superiore destro della casella per tornare alla pagina del tipo di record.

   Se alla richiesta non è associata alcuna approvazione, è stato aggiunto un record al tipo di record selezionato al passaggio 2. <!--accurate??-->


## Inviare una richiesta a Workfront Planning da un collegamento condiviso a un modulo di richiesta

Le informazioni in questa sezione sono valide solo per gli utenti che inviano una richiesta da un collegamento condiviso e che potrebbero non disporre di un account Workfront.

Gli utenti esterni non possono accedere alle aree interne di Workfront, ad esempio **Richieste** o **Home**.

1. Passare al collegamento condiviso con l&#39;utente da un tipo di record di Workfront Planning.

1. Aggiorna i campi disponibili nel modulo. I campi con un asterisco sono obbligatori.

   >[!TIP]
   >
   >   Se il campo **Oggetto** è disponibile, non sarà visibile in Workfront Planning dopo l&#39;invio della richiesta.
   >
   >È consigliabile aggiornare il maggior numero possibile di campi nella richiesta per rendere il nuovo record identificabile quando viene aggiunto al tipo di record in Workfront Planning.

1. Fai clic su **Invia**.

   Il modulo viene inviato e si ottiene una conferma.

   Se il modulo è associato a un&#39;approvazione, è necessario approvarlo prima di creare un record.

1. (Facoltativo) Fai clic su **Invia un&#39;altra richiesta** per aggiungere un&#39;altra richiesta utilizzando lo stesso collegamento condiviso.

   * Se il modulo di richiesta non è stato associato a un’approvazione, la richiesta viene aggiunta all’elenco Richieste nell’area Richieste Workfront e al widget Richieste personali nella Home e viene aggiunto un nuovo record al tipo di record associato al modulo. Questa opzione è disponibile solo quando si accede a Workfront.

   * Se il modulo di richiesta era associato a un&#39;approvazione, la richiesta viene aggiunta all&#39;elenco Richieste nell&#39;area Richieste Workfront e nel widget Richieste personali con lo stato In attesa di revisione. Un nuovo record viene aggiunto alla pagina del tipo di record solo dopo l&#39;approvazione di tutti gli approvatori. Questa opzione è disponibile solo quando si accede a Workfront.

     Per informazioni, vedere [Aggiungere un&#39;approvazione a un modulo di richiesta](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

     >[!IMPORTANT]
     >
     >Puoi visualizzare solo le richieste inviate da te o da altri utenti alle aree di lavoro per le quali disponi almeno delle autorizzazioni di visualizzazione. Gli amministratori di Workfront possono visualizzare tutte le richieste inviate a qualsiasi area di lavoro del sistema.

   * Ricevi una notifica in-app e un messaggio e-mail che informa che la richiesta è stata inviata correttamente o è stata inviata per la revisione.
   * Se il modulo di richiesta era associato a un’approvazione, gli approvatori ricevono una notifica in-app e un messaggio e-mail per rivedere e approvare la richiesta.

     Dopo l’approvazione della richiesta e la creazione del record, nei campi Approvato da e Data approvata vengono visualizzate le informazioni relative all’approvazione nel record.

1. (Facoltativo) Fai clic su **Visualizza la richiesta** per aprire la richiesta in Workfront.

   Oppure

   Fai clic su [Invia un&#39;altra richiesta](https://pulsar.devtest.workfront-dev.com/intake/6740a1ff44bf3a5600cf4481/request) per aprire il modulo di richiesta e aggiungere una nuova richiesta.

   Viene visualizzata la pagina dei dettagli della richiesta.

   ![Pagina di richiesta con commento](assets/new-request-page-with-comment.png)

1. (Facoltativo) Immetti un commento nell&#39;area **Commenti**.
1. (Condizionale) Se il modulo di richiesta non è associato a un&#39;approvazione o se la richiesta è stata approvata, fare clic sul nome della richiesta, quindi sul nome del record nel campo **Oggetto creato**.

   La pagina del record viene visualizzata in Workfront Planning.

   >[!TIP]
   >
   >* Se il nome del record non è stato aggiunto al modulo di richiesta, il nome del record nel campo Record della richiesta viene visualizzato come **Senza titolo**.
   >
   >* Se il modulo di richiesta è associato a un’approvazione, questa deve essere concessa prima di poter accedere al record dalla pagina della richiesta.

1. (Facoltativo) Fare clic sul nome del **tipo di oggetto**.

   La pagina del tipo di record viene visualizzata in Workfront Planning.

## Creare una richiesta copiando una richiesta esistente

È possibile copiare una richiesta nell’elenco delle richieste in Workfront, quindi modificarne i dettagli e inviarla come nuova richiesta.

Questa funzione è disponibile solo nella nuova esperienza di richiesta.

Copiare una richiesta Planning esistente e inviarla come nuova è simile a copiare una richiesta Workfront esistente.

Per ulteriori informazioni, vedere [Copiare e inviare richieste](/help/quicksilver/manage-work/requests/create-requests/copy-and-submit-requests.md).

## Creare bozze e richieste da bozze esistenti

Puoi creare una bozza di una richiesta, quindi tornare alla bozza e inviarla come richiesta in un secondo momento.

Questa funzione è disponibile solo nella nuova esperienza di richiesta. La creazione di bozze e richieste da bozze esistenti in Workfront Planning è identica alla creazione di bozze da Adobe Workfront.

Per ulteriori informazioni, vedere [Creare richieste dalle bozze](/help/quicksilver/manage-work/requests/create-requests/create-requests-from-drafts.md).

## Eliminare bozze o richieste inviate

È possibile eliminare le richieste inviate o le relative bozze quando si utilizza la nuova esperienza di richiesta.

Quando si elimina una richiesta di Planning, si verificano gli eventi seguenti:

* Impossibile recuperare la richiesta.
* Il record creato dalla richiesta non viene eliminato.
* Non è possibile recuperare le bozze eliminate. Nessun record associato alle bozze.

L&#39;eliminazione di richieste Planning da un elenco è simile all&#39;eliminazione di richieste Workfront.

Per informazioni, vedere [Eliminare una richiesta inviata o una bozza di richiesta](/help/quicksilver/manage-work/requests/create-requests/delete-request-draft.md).

Per eliminare una richiesta di Planning dopo l&#39;apertura della richiesta:

1. Aprire una richiesta di Planning facendo clic sul relativo nome nell&#39;elenco Richieste.
1. Fai clic sull&#39;icona **Altro** ![Altro menu](assets/more-menu.png) a destra del nome della richiesta, quindi fai clic su **Elimina**.
1. Fai clic su **Elimina** nella casella **Elimina definitivamente** per confermare.

   La richiesta viene eliminata e non può essere recuperata.







