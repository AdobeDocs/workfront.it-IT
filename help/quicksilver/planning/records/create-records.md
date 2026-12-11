---
title: Crea record
description: Quando si utilizza Adobe Workfront Planning, un record è un'istanza di un tipo di record. È possibile creare record univoci per ogni tipo di record in Workfront Planning aggiungendoli manualmente alla vista tabella, importandoli da un elenco, duplicandoli o creandoli durante la connessione ad altri record. Ogni record può essere associato a una miniatura, un'immagine di copertina e un colore univoco.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: c7de4b1f-674b-424b-af64-a6df62fb738f
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/6kEg5JYAO9pilVnKb5eGZbhPeAdbt-g-8SMteodoqP8'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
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
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '3784'
ht-degree: 1%
---
# Creare record

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

In Adobe Workfront Planning, un record è un&#39;istanza di un tipo di record.

È possibile creare record eseguendo una delle operazioni seguenti:

* [Utilizzare il pulsante Nuovo record o Richiedi record da qualsiasi visualizzazione del tipo di record](#create-records-using-the-new-record-or-request-record-button-from-any-record-type-view)
* [Aggiungerli in linea dalla vista tabella del tipo di record](#create-records-by-adding-them-inline-from-the-record-type-table-view)
* [Aggiungerli nella visualizzazione timeline del tipo di record](#create-records-by-adding-them-in-the-record-type-timeline-view)
* [Aggiungerli nella visualizzazione calendario del tipo di record](#create-records-by-adding-them-in-the-record-type-calendar-view)
* [Copiare e incollare un elenco di record da un elenco esterno](#create-records-by-copying-and-pasting-them-from-an-external-list)
* [Duplicare record da una vista tabella](#create-records-by-duplicating-them)
* [Connettili da altri record](#create-records-as-you-connect-them)
* [Inviare un modulo di richiesta a un tipo di record](#create-records-by-submitting-a-request-form-to-a-record-type)
* [Importare informazioni da un file CSV o Excel](#create-records-by-importing-records-from-a-csv-or-excel-file)
* [Creare record con CX Enterprise Coworker](#create-records-using-cx-enterprise-coworker)
* [Utilizzare le automazioni](#create-records-by-using-automations)

Per informazioni sulla gestione dei record nelle viste tabella o sequenza temporale, vedere gli articoli seguenti:

* [Gestire la vista tabella](/help/quicksilver/planning/views/manage-the-table-view.md)
* [Gestire la vista timeline](/help/quicksilver/planning/views/manage-the-timeline-view.md)

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità in questo articolo. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr>   
<tr> 
   <td role="rowheader"><p>Pacchetto Adobe Workfront</p></td> 
   <td> 
<ul> 
<li><p>Qualsiasi Workfront o flusso di lavoro con un pacchetto Planning</p></li>
Oppure
<li><p>Qualsiasi pacchetto Planning acquistato come prodotto standalone</p></li></ul>
   </td> 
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
   <td> <p>Autorizzazioni Contribute o superiori per l'area di lavoro e il tipo di record in cui si desidera aggiungere record. </p>
   <p>Visualizza o autorizzazioni superiori per l'area di lavoro e il tipo di record per creare record utilizzando il pulsante Richiedi record nella pagina record</p>
   <p>Gli amministratori di sistema dispongono delle autorizzazioni per tutte le aree di lavoro, incluse quelle non create</p>
   <p>Gestisci le autorizzazioni per gli oggetti Workfront (portfolio) per aggiungere oggetti figlio (progetti).</p>
   </td> 
  </tr>  
</tbody> 
</table>

Per ulteriori informazioni sui requisiti di accesso a Workfront, vedere [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++   

<!--
Old:
<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
<td> 
   <p> Products</p> </td> 
   <td> 
   <ul><li><p> Adobe Workfront</p></li> 
   <li><p> Adobe Workfront Planning<p></li></ul></td> 
  </tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront plan*</p></td> 
   <td> 
<p>Any of the following Workfront plans:</p> 
<ul><li>Select</li> 
<li>Prime</li> 
<li>Ultimate</li></ul> 
<p>Workfront Planning is not available for legacy Workfront plans</p> 
   </td> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront Planning package*</p></td> 
   <td> 
<p>Any </p> 
<p>For more information about what is included in each Workfront Planning plan, contact your Workfront account manager. </p> 
   </td> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront platform</p></td> 
   <td> 
<p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p> 
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td> Standard
   <p>Workfront Planning is not available for legacy Workfront licenses</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p> 
   <p>Edit access in Workfront for the object types that you want to create (projects, programs, and portfolios) as you connect the records to them. </p>  
</td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td> <p>Contribute or higher permissions to the workspace and record type where you want to add records. </p>
   <p>View or higher permissions to the workspace and record type to create records using the Request record button on the record page</p>
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p>
   <p>Manage permissions to Workfront objects (portfolios) to add children objects (projects).</p>
   </td> 
  </tr> 

</tbody> 
</table>
-->

## Considerazioni durante la creazione di record

* A seconda dell&#39;area di lavoro da cui vengono aggiunti, i record aggiunti ai tipi di record globali sono visibili dai seguenti tipi di utenti:

  * I record aggiunti all&#39;area di lavoro originale di un tipo di record globale sono visibili dall&#39;area di lavoro originale.
  * I record aggiunti a un&#39;area di lavoro secondaria di un tipo di record globale sono visibili solo dall&#39;area di lavoro in cui sono stati creati e dall&#39;area di lavoro originale del tipo di record globale.
    Per ulteriori informazioni, vedere [Panoramica del tipo di record tra aree di lavoro](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md).

* A seconda delle autorizzazioni di cui dispongono per l&#39;area di lavoro e i tipi di record, gli utenti possono creare i record nei modi seguenti:

  * Gli utenti con autorizzazioni di visualizzazione per l&#39;area di lavoro e il tipo di record possono creare record solo utilizzando il pulsante Richiedi record nella pagina Tipo di record.
  * Gli utenti con le autorizzazioni Contribute e Manage per l&#39;area di lavoro e il tipo di record possono creare record utilizzando il pulsante Nuovo record nella pagina del tipo di record.

  >[!IMPORTANT]
  >
  >Un manager dell&#39;area di lavoro deve creare un modulo di richiesta per il tipo di record affinché gli utenti con autorizzazioni di visualizzazione possano aggiungere record utilizzando un modulo di richiesta. In caso contrario, gli utenti con autorizzazioni di visualizzazione non potranno creare record.

* Tutti i record vengono automaticamente codificati con colori al momento della creazione, indipendentemente dal metodo utilizzato per crearli.

  Per ulteriori informazioni, vedere la sezione [Record di codifica colore](#color-coding-records) in questo articolo.

## Creare record utilizzando il pulsante Nuovo record o Richiedi record da qualsiasi visualizzazione del tipo di record

{{step1-to-planning}}

1. Fare clic sull&#39;area di lavoro in cui si desidera aggiungere i record.

   Viene aperto il workspace e i tipi di record vengono visualizzati come schede.

1. Fare clic su una scheda del tipo di record. Per informazioni sulla creazione di un tipo di record, vedere [Creare tipi di record](/help/quicksilver/planning/architecture/create-record-types.md).

   La pagina del tipo di record viene visualizzata nella visualizzazione a cui si è effettuato l&#39;ultimo accesso. Per impostazione predefinita, nella vista tabella viene visualizzata una pagina del tipo di record.
   Tutti i record del tipo selezionato vengono visualizzati nella vista.

1. (Condizionale) Da qualsiasi vista, fai clic su quanto segue nell’angolo superiore destro dello schermo, a seconda dell’area di lavoro e delle autorizzazioni per il tipo di record:

   * Fare clic su **Nuovo record** se si dispone delle autorizzazioni Contribute o di livello superiore per l&#39;area di lavoro e il tipo di record

     Oppure

   * Fare clic su **Richiedi record** se si dispone delle autorizzazioni di visualizzazione per l&#39;area di lavoro e il tipo di record.

1. (Condizionale) Se hai fatto clic su **Nuovo record**, effettua le seguenti operazioni:

   1. Fare clic su uno dei modi seguenti per creare un record, quindi fare clic su **Continua**:

      * **Aggiungi manualmente**. Viene visualizzata la casella di anteprima del record.\
        Aggiungere informazioni sul record come descritto in [Creare i record aggiungendoli in linea dalla sezione della tabella dei tipi di record](#create-records-by-adding-them-inline-from-the-record-type-table-view) in questo articolo, a partire dal passaggio 6. <!--insure this stays accurate-->
      * **Carica da file**
        Aggiungere record come descritto nell&#39;articolo [Creare record importando informazioni da un file CSV o Excel](/help/quicksilver/planning/records/import-file-to-create-records.md), a partire dal passaggio 6. <!--ensure this stays accurate-->
      * **Invia una richiesta**
        Viene aperto il modulo di richiesta del tipo di record.

        Per poter aggiungere un record utilizzando un modulo di richiesta, il manager dell’area di lavoro deve creare un modulo di richiesta.

        >[!TIP]
        >
        >Alcuni tipi di record possono avere più maschere. Fai clic su uno per aprirlo.

        Aggiungere il record, come descritto nell&#39;articolo [Inviare le richieste di Adobe Workfront Planning per la creazione dei record](/help/quicksilver/planning/requests/submit-requests.md), a partire dal passaggio 6. <!--ensure this stays accurate-->

      ![Tre modi per creare record a scelta modale](assets/three-ways-to-create-records-choice-modal.png)

1. (Condizionale) Se hai fatto clic su **Record richiesta**, effettua le seguenti operazioni:

   1. (Condizionale) Se il tipo di record dispone di più moduli di richiesta, fare clic su uno per selezionarlo.
   2. Continuare ad aggiungere informazioni nel modulo per creare il record, come descritto nell&#39;articolo [Inviare richieste di Adobe Workfront Planning per la creazione di record](/help/quicksilver/planning/requests/submit-requests.md), a partire dal passaggio 6. <!--ensure this stays accurate-->

1. (Condizionale) Esamina i nuovi record.

   A seconda della modalità di aggiunta del record, possono verificarsi alcuni degli eventi seguenti:

   * Al tipo di record viene aggiunto un nuovo record, a meno che non si sia scelto di aggiungerlo utilizzando un modulo di richiesta con un processo di approvazione. L&#39;approvazione deve essere concessa da tutti gli approvatori prima della creazione del record.
   * Se si aggiungono record utilizzando un foglio di calcolo CSV o Excel, al tipo di record verranno aggiunti più record.
   * Se hai aggiunto la richiesta inviando un modulo di richiesta, viene aggiunta una nuova richiesta nell’area Richieste di Workfront.

<!--
 this is not possible anymore: 

## Create records by connecting them from another application

You can import records from other applications by linking them to existing records. This creates a linked record for the other application's connected object. 

1. Create a record type, as described in the [Create record types](/help/quicksilver/planning/architecture/create-record-types.md).

1. Create records for the record type you created in the previous step. For information, see the section [Create records by manually adding them to a record type](#create-records-by-manually-adding-them-to-a-record-type) in this article. 

1. Create a connection to an object type from another application for the record type you created. For information, see [Connect record types](/help/quicksilver/planning/architecture/connect-record-types.md).

1. Add objects from another application to the records you created above using the linked record field you created in the previous step. For information, see [Connect records](/help/quicksilver/planning/records/connect-records.md). 

    The following items are created in Workfront Planning:

    * A read-only record type that refers to the other application's record type you linked to in the connected record field. 

      For example, if you connect a Planning record type to Workfront project, a read-only record type named "Workfront project" is created in the same workspace. You can access the read-only Workfront record types from the table view of the Planning records you're linking from. 
   
-->

## Creare record aggiungendoli in linea dalla vista tabella del tipo di record

È possibile creare record nella vista tabella di una pagina del tipo di record quando vengono aggiunti in linea.

Per informazioni sulla modifica delle informazioni sui record, vedere [Modifica record](/help/quicksilver/planning/records/edit-records.md).

{{step1-to-planning}}

1. Fare clic sull&#39;area di lavoro in cui si desidera aggiungere i record.

   Viene aperto il workspace e i tipi di record vengono visualizzati come schede.

1. Fare clic su una scheda del tipo di record. Per informazioni sulla creazione di un tipo di record, vedere [Creare tipi di record](/help/quicksilver/planning/architecture/create-record-types.md).

   La pagina del tipo di record viene visualizzata nella visualizzazione a cui si è effettuato l&#39;ultimo accesso. Per impostazione predefinita, nella vista tabella viene visualizzata una pagina del tipo di record.
   I record del tipo selezionato vengono visualizzati nella vista.

1. (Condizionale) Nella vista a tabella, effettuate una delle seguenti operazioni:

   * Fare clic su **Nuovo record** nell&#39;ultima riga della tabella o dopo l&#39;ultimo record di un raggruppamento

     >[!TIP]
     >
     >Quando si aggiunge un nuovo record dopo l&#39;ultimo record di un raggruppamento o di un sottogruppo, Workfront compila automaticamente i campi inclusi nei raggruppamenti. Se necessario, è possibile modificare manualmente questi campi e i record potrebbero essere rimossi dal raggruppamento.

   * Fai clic su **Maiusc + Invio** sulla tastiera da qualsiasi colonna o riga della tabella. In questo modo viene aggiunta una riga vuota sotto il record iniziale.
   * Passa il puntatore del mouse sul campo principale di un record, fai clic sul menu **Altro** ![Altro menu](assets/more-menu.png) a destra del campo, quindi fai clic su **Inserisci record sopra** o **Inserisci record sotto**.

   ![Aggiunta di una nuova campagna nella riga della tabella](assets/adding-a-new-campaign-in-table-row.png)

   Workfront carica automaticamente una miniatura in ogni nuovo record. In seguito sarà possibile modificare queste immagini. Per informazioni, vedere [Aggiungere un&#39;immagine di copertina a un record](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md).

   Nella tabella viene aggiunto un nuovo record.

1. Fare clic sul campo principale del nuovo record

   Oppure

   Fai clic sull&#39;icona **Apri dettagli** ![Apri icona dettagli nel campo nome tabella](assets/open-details-icon-in-table-name-field.png) a sinistra del nome del record.

   Nella tabella viene visualizzata la casella di anteprima.

1. Iniziare a digitare informazioni sul nuovo record nei campi visualizzati nella casella di anteprima.

   >[!NOTE]
   >
   >  * Non esistono campi obbligatori per i record. È tuttavia consigliabile aggiungere informazioni per il campo principale di un record, in quanto è utile identificare i record quando si collegano tra loro record. Per ulteriori informazioni sui campi primari, vedere [Gestire la visualizzazione tabella](/help/quicksilver/planning/views/manage-the-table-view.md) e [Panoramica campo primario](/help/quicksilver/planning/fields/primary-field-overview.md).
   >
   >  * I campi che fanno riferimento ad altri tipi di record o campi calcolati sono campi di sola lettura.

1. (Condizionale) Quando si aggiungono record nella tabella, prima di aprire la casella di anteprima del record, continuare ad aggiungere informazioni su ogni riga, quindi fare clic su **Invio** sulla tastiera per salvare le modifiche.

   Oppure

   Fare clic sul nome del nuovo record o sull&#39;icona **Apri dettagli** ![Apri icona dettagli nel campo nome tabella](assets/open-details-icon-in-table-name-field.png) a sinistra del nome del record per aprire la casella di anteprima e modificare le informazioni del record nell&#39;area dei dettagli.

   >[!TIP]
   >
   >Puoi accedere all&#39;icona **Apri dettagli** solo dal campo del nome del record quando il campo Nome è un campo primario.

1. (Facoltativo) Dalla casella di anteprima del record, fare clic sull&#39;icona **Apri in una nuova scheda** ![Apri i dettagli in una nuova scheda icona](assets/open-details-in-a-new-tab-icon.png) nell&#39;angolo superiore destro per aprire la pagina del record in una nuova scheda. Continuare a modificare il record nella pagina record. Per informazioni, vedere [Modifica record](/help/quicksilver/planning/records/edit-records.md).

   Workfront salva automaticamente le modifiche.

1. (Facoltativo) Se si apre la pagina del record, chiudere la casella di anteprima o fare clic sulla freccia indietro a sinistra del nome del record.

1. (Facoltativo) Nella vista tabella, utilizzare le seguenti scelte rapide da tastiera per annullare o ripristinare l&#39;aggiunta di nuovi record o delle relative informazioni durante l&#39;aggiunta nella vista tabella:

   * CTRL + Z (⌘ + Z per Mac) per annullare una modifica
   * CTRL + MAIUSC + Z (⌘ + MAIUSC + Z per Mac) per ripristinare una modifica


## Creare i record aggiungendoli nella visualizzazione timeline del tipo di record

È possibile creare record nella visualizzazione timeline di una pagina del tipo di record facendo doppio clic sulla timeline.

Per informazioni sulla creazione di una visualizzazione della sequenza temporale, vedere [Gestire la visualizzazione della sequenza temporale](/help/quicksilver/planning/views/manage-the-timeline-view.md).

{{step1-to-planning}}

1. Fare clic sull&#39;area di lavoro in cui si desidera aggiungere i record.

   Viene aperto il workspace e i tipi di record vengono visualizzati come schede.

1. Fare clic su una scheda del tipo di record.

   La pagina del tipo di record viene visualizzata nella visualizzazione a cui si è effettuato l&#39;ultimo accesso.

1. Fate clic su per aprire una vista timeline, oppure create una vista timeline.

   >[!NOTE]
   >
   >È possibile creare una visualizzazione timeline solo se al tipo di record sono associati almeno due campi data.
1. Fate doppio clic in un punto qualsiasi della timeline.

   Viene visualizzata la casella **Nuovo record**. <!--might need a new screen shot for Production - might add a title etc-->

   ![Nuova casella record nella sequenza temporale con barra dei record senza nome](assets/new-record-small-box-on-timeline.png)

   >[!NOTE]
   >
   >Non è possibile creare record nella visualizzazione timeline quando le barre dei record vengono visualizzate in un raggruppamento denominato.
1. Aggiorna le seguenti informazioni:


   * **Nome**: immettere il nome del record. Se lo lasci vuoto, per impostazione predefinita Workfront lo nomina **Senza titolo**.

     >[!TIP]
     >
     >Se il nome del record viene visualizzato nelle barre dei record in base alle impostazioni della sequenza temporale, se viene lasciato vuoto, non sarà visibile nella barra dei record.

   * **Campi data record**: aggiorna le date del record.

     I nomi dei campi data vengono personalizzati in base ai campi selezionati per le date di inizio e di fine al momento della creazione della visualizzazione della sequenza temporale.

     Per impostazione predefinita, i valori di data vengono preselezionati a seconda della modalità di visualizzazione della timeline. Esistono i seguenti scenari:

     * Entro **Anno**: le date di inizio e fine del record si estendono su un mese.
     * Entro **Trimestre**: le date di inizio e fine del record si estendono su una settimana.
     * Entro **Mese**: le date di inizio e di fine del record sono di tre giorni.

1. (Facoltativo) Fai clic su una delle icone seguenti:

   * **Espandi** ![Icona Espandi](assets/expand-icon.png) per aprire i dettagli del record nella finestra di anteprima.
   * **Elimina** ![Icona Elimina](assets/delete-icon.png) per eliminare il record.
   * **Chiudi** ![Chiudi icona](assets/close-icon.png) per chiudere la nuova casella del record.

   Il record viene aggiunto immediatamente alla timeline, alla tabella e alle visualizzazioni del calendario, a meno che non si sia fatto clic sull&#39;icona **Elimina**.

1. (Facoltativo) Passa il puntatore del mouse su uno dei margini della barra dei record nella timeline, quindi trascina le estremità della barra su una data diversa. In questo modo vengono automaticamente modificate le date di inizio e di fine del record.

   Per informazioni, vedere [Modifica record](/help/quicksilver/planning/records/edit-records.md).

1. (Facoltativo) Fare clic sulla barra dei record nella timeline per aprire la finestra dei dettagli del record e aggiornarne le informazioni, eliminarla o aggiungere commenti.

   >[!TIP]
   >
   >Per impostazione predefinita, Workfront associa il record a una miniatura e a una copertina.
   >
   >La miniatura viene visualizzata nella vista timeline solo se è attivata in Impostazioni della vista.



## Creare record aggiungendoli nella visualizzazione calendario del tipo di record

È possibile creare record nella visualizzazione calendario di una pagina del tipo di record facendo doppio clic in un punto qualsiasi del calendario.

Per informazioni sulla creazione di una visualizzazione calendario, vedere [Gestire la visualizzazione calendario](/help/quicksilver/planning/views/manage-the-calendar-view.md).

{{step1-to-planning}}

1. Fare clic sull&#39;area di lavoro in cui si desidera aggiungere i record.

   Viene aperto il workspace e i tipi di record vengono visualizzati come schede.

1. Fare clic su una scheda del tipo di record.

   La pagina del tipo di record viene visualizzata nella visualizzazione a cui si è effettuato l&#39;ultimo accesso.

1. Fare clic per aprire una visualizzazione calendario o creare una visualizzazione calendario.

   >[!NOTE]
   >
   >È possibile creare una visualizzazione calendario solo se al tipo di record sono associati almeno due campi data.
1. Fare doppio clic in un punto qualsiasi del calendario.

   Viene visualizzata la casella **Nuovo record**. <!--(********might need a new screen shot for Production - might add a title etc*********ALSO CHECK IF THE SAME ONE NEEDS REPLACING FOR TIMELINE?????)-->

   ![Nuova casella record nel calendario con barra record senza nome](assets/new-record-small-box-on-calendar.png)

1. Aggiorna le seguenti informazioni:

   * **Nome**: immettere il nome del record. Se lo lasci vuoto, per impostazione predefinita Workfront lo nomina **Senza titolo**.

     >[!TIP]
     >
     >Se si visualizza il nome del record nelle barre dei record in base alle impostazioni del calendario, il nome non sarà visibile nella barra dei record se lasciato vuoto.

   * **Campi data record**: aggiorna le date del record.

     I nomi dei campi data vengono personalizzati in base ai campi selezionati per le date di inizio e di fine al momento della creazione della visualizzazione Calendario.

     Per impostazione predefinita, i valori di data vengono preselezionati a seconda della modalità di visualizzazione del calendario. Esistono i seguenti scenari:

     * Entro **Mese**: le date di inizio e fine del record si estendono su un giorno.
     * Entro **Settimana**: le date di inizio e di fine del record sono di due giorni.

1. (Facoltativo) Fai clic su una delle icone seguenti:

   * **Espandi** ![Icona Espandi](assets/expand-icon.png) per aprire i dettagli del record nella finestra di anteprima.
   * **Elimina** ![Icona Elimina](assets/delete-icon.png) per eliminare il record.
   * **Chiudi** ![Chiudi icona](assets/close-icon.png) per chiudere la nuova casella del record.

   Il record viene aggiunto immediatamente al calendario, alla tabella e alle visualizzazioni della sequenza temporale, a meno che non si sia fatto clic sull&#39;icona **Elimina**.
1. (Facoltativo e condizionale) Scegliere **Mese** dal menu a discesa nell&#39;angolo superiore, passare il puntatore del mouse su uno dei margini della barra dei record nel calendario, quindi trascinare e rilasciare le estremità della barra su una data diversa. In questo modo vengono automaticamente modificate le date di inizio e di fine del record.

   Per informazioni, vedere [Modifica record](/help/quicksilver/planning/records/edit-records.md).
1. (Facoltativo) Fare clic sulla barra dei record nel calendario per aprire la finestra dei dettagli del record e aggiornarne le informazioni, eliminarla o aggiungere commenti.

   >[!TIP]
   >
   >Per impostazione predefinita, Workfront associa il record a una miniatura e a una copertina.
   >
   >La miniatura viene visualizzata nella vista calendario solo se è attivata in Impostazioni della vista.

   <!--(*********when this is available in both monthly and weekly, add more steps to show resizing the timeline and dragging and dropping the record in the calendar*******)-->

## Creare record copiandoli e incollandoli da un elenco esterno

1. Iniziare a creare record nella visualizzazione Tabella, come descritto nella sezione [Creare record aggiungendoli manualmente a un tipo di record](#create-records-by-manually-adding-them-to-a-record-type) in questo articolo.

   Verificare che nella vista tabella siano presenti le colonne o i campi che si desidera compilare con le nuove informazioni del record.

1. Fare clic su **Nuovo &lt; Nome tipo di record >** nell&#39;ultima riga della tabella per aggiungere alla tabella tutte le nuove righe desiderate per i nuovi record.

   Aggiungere ad esempio 10 righe alla vista tabella se si desidera incollare le informazioni relative a 10 nuovi record da un&#39;altra applicazione.

1. In un&#39;altra applicazione creare un elenco di record che si desidera importare.

   Ad esempio, puoi utilizzare un foglio di calcolo Excel per creare l’elenco.

   L’elenco deve contenere informazioni in formato tabulare.

   >[!TIP]
   >
   > Le colonne dell’elenco devono contenere informazioni relative ai campi esistenti in Workfront.
   >
   > Assicurati di avere già creato i campi desiderati in Workfront e che le informazioni nel foglio siano visualizzate nel formato corretto che corrisponde a quello di ciascun campo in Workfront.

1. In un&#39;altra applicazione, selezionare più righe e colonne, quindi incollare le informazioni nella vista tabella del tipo di record, a partire dal primo nuovo record.

   Nell&#39;area Workfront Planning vengono importate le seguenti informazioni:

   * Le righe contengono i nuovi record
   * Nelle colonne vengono inserite le informazioni relative ai campi dei record.

## Creare record duplicandoli

Per informazioni sulla duplicazione dei record, vedere [Record duplicati](/help/quicksilver/planning/records/copy-or-duplicate-records.md).

## Creare i record durante la connessione

È possibile creare i seguenti tipi di oggetto quando si collegano da altri record:

* Record Pianificazione di Workfront
* Oggetti Workfront

In questa sezione viene descritto come creare record di Workfront Planning durante la connessione da altri record.

>[!NOTE]
>
>La creazione di progetti e portafogli di Workfront quando vengono collegati ai record di Workfront Planning è simile alla creazione di record di Planning quando vengono collegati da altri record.
>
>Per informazioni sulla creazione di oggetti Workfront da Workfront Planning, vedere [Creare oggetti Workfront da Workfront Planning durante la connessione ai record](/help/quicksilver/planning/records/create-workfront-objects-from-workfront-planning.md).

Prima di poter aggiungere nuovi record collegandoli da quelli esistenti, è necessario disporre dei seguenti elementi:

* Tipi di record collegati. Per informazioni, vedere [Tipi di record di connessione](/help/quicksilver/planning/architecture/connect-record-types.md).
* Record.
* L&#39;accesso e le autorizzazioni corretti in Workfront Planning e Workfront, come descritto nella sezione [Requisiti di accesso](#access-requirements) in questo articolo.

Per creare i record durante la connessione da altri record:

1. Avviare la connessione dei record di Workfront Planning, come descritto nell&#39;articolo [Connetti record](/help/quicksilver/planning/records/connect-records.md). È possibile collegare record dalle seguenti aree:

   * Un campo di connessione nelle seguenti aree di Workfront Planning:

     * Vista tabella
     * Pagina dei dettagli o casella di anteprima di un record

   * Campo di connessione nella sezione Pianificazione di un progetto, portfolio o programma in Workfront.

     Per informazioni, vedere [Gestire le connessioni record dagli oggetti Workfront](/help/quicksilver/planning/records/manage-records-in-planning-section.md).

1. (Condizionale) Se non riesci a trovare un record durante il tentativo di connessione, fai clic su **+ Aggiungi**

   Oppure
   Inizia a digitare un nome, quindi fai clic su **+ Aggiungi**. Il pulsante **+ Aggiungi** è seguito dal nome del tipo di record a cui ti stai connettendo. Ad esempio, &quot;Aggiungi marchi&quot; quando si aggiunge un marchio a una campagna esistente. Il nome digitato segue anche il pulsante Aggiungi.

   ![Pulsante Aggiungi per creare record nel contesto evidenziato](assets/add-button-to-create-records-in-context-highlighted.png)

   Il record viene creato e aggiunto al campo record connesso.

   >[!IMPORTANT]
   >
   >* In Workfront è possibile creare solo progetti, portfolio e programmi quando si collegano da un record.
   >
   >* Non è possibile creare gruppi o società quando si collegano da un record in Workfront Planning.
   > 

1. (Facoltativo) Passare alla visualizzazione tabella del tipo di record di cui è stato creato il record. Nell&#39;ultima riga della visualizzazione viene visualizzato un nuovo record.
1. (Facoltativo) Inizia ad aggiungere informazioni per il nuovo record nella vista tabella
Oppure
Fai clic sul nome per aprire la pagina dei dettagli e aggiungere informazioni.

## Creare record inviando un modulo di richiesta a un tipo di record

Dopo che un utente crea un modulo di richiesta per un tipo di record e lo pubblica nell&#39;area Richieste o condivide con l&#39;utente un collegamento al modulo di richiesta, è possibile inviare una richiesta per creare un record per tale tipo di record.

Per informazioni, vedere [Creare e gestire un modulo di richiesta in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

Sia gli utenti di Workfront che quelli esterni all&#39;organizzazione possono inviare richieste ai tipi di record di Planning e creare record, se dispongono di un collegamento al modulo di richiesta.

Solo gli utenti di Workfront possono aggiungere richieste che creano record dall’area Richieste di Workfront.

Per informazioni, vedere [Inviare le richieste di Adobe Workfront Planning per la creazione di record](/help/quicksilver/planning/requests/submit-requests.md).

## Creare record durante l&#39;importazione di tipi di record da un file CSV o Excel

È possibile importare record quando si importano tipi di record utilizzando un file CSV o Excel.

Per informazioni, consulta [Creare tipi di record](/help/quicksilver/planning/architecture/create-record-types.md).

## Creare record importando record da un file CSV o Excel

È possibile importare record per i tipi di record esistenti quando si importano informazioni da un file CSV o Excel.

Per informazioni, vedere [Creare record importando informazioni da un file CSV o Excel](/help/quicksilver/planning/records/import-file-to-create-records.md).

## Creazione di record tramite CX Enterprise Coworker

È possibile utilizzare CX Enterprise Coworker per creare i record richiedendo AI per crearli.

È inoltre possibile utilizzare la funzionalità **Allega file** di Workfront CX Enterprise Coworker per caricare un numero elevato di record alla volta. È possibile importare 10.000 o più record utilizzando questo metodo.

CX Enterprise Coworker non è attualmente disponibile per le organizzazioni del settore sanitario, finanziario o di altri settori con dati sensibili. L’Assistente AI è disponibile per queste organizzazioni, se ne hanno attivato le funzionalità prima del lancio di CX Coworker, a settembre 2026.

Per informazioni, vedere [Utilizzare CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/use-coworker-in-workfront.md).

## Creare record utilizzando le automazioni

In Workfront Planning è possibile configurare automazioni che, se attivate, creano record quando attivate da un record di Planning. I record creati vengono automaticamente connessi ai record da cui si sta attivando l’automazione.

È possibile configurare e attivare l&#39;automazione nella pagina del record in Workfront Planning. Il record connesso creato viene inserito nel campo connesso del tipo di record da cui viene eseguita l&#39;automazione.

Per informazioni, vedere [Creare oggetti utilizzando le automazioni dei record di Adobe Workfront Planning](/help/quicksilver/planning/records/create-wf-objects-using-planning-automations.md).

<!--
Move to its own article after production release in 10/2026:
-->

## Record di codifica colore

Tutti i record vengono associati automaticamente a un colore al momento della creazione.

1. Creare un record utilizzando uno dei metodi descritti in questo articolo.

   Il colore viene immediatamente applicato al nuovo record nelle seguenti aree:

   * Come barra, a sinistra del nome del record o del campo principale nelle visualizzazioni Tabella, Timeline e Calendario.
   * Cerchiandolo, a sinistra del nome del record nella pagina **Dettagli** del record.

     Per informazioni, vedere [Gestire il layout della pagina record](/help/quicksilver/planning/records/manage-the-record-page.md).
1. (Condizionale) Per visualizzare il colore di un record, effettuare una delle seguenti operazioni:

   * Dalla vista tabella, fai clic sull&#39;icona **Campi** nella barra degli strumenti nella parte superiore di un elenco di record, quindi attiva l&#39;impostazione **Colore**. A sinistra del campo primario del record viene aggiunta una barra.

     ![Barra colori record visualizzazione tabella](assets/table-record-color-bar.png)

     Per informazioni, vedere [Gestire la visualizzazione della tabella](/help/quicksilver/planning/views/manage-the-table-view.md).
   * Nella visualizzazione della timeline, fai clic su **Impostazioni** > **Stile barra**, quindi attiva l&#39;impostazione **Colore**. Una barra viene aggiunta al margine sinistro della barra del record quando si sceglie di colorare la barra di **Record**.

     ![Barra colori record visualizzazione sequenza temporale](assets/timeline-record-color-bar.png)

     Per informazioni, consulta [Gestire la vista timeline](/help/quicksilver/planning/views/manage-the-timeline-view.md).
   * Nella vista Calendario, fai clic su **Impostazioni** > **Stile barra**, quindi attiva l&#39;impostazione **Colore**. Il colore della barra dei record corrisponde al colore del record e una tonalità più scura dello stesso colore viene aggiunta al margine sinistro della barra del record quando si seleziona di colorare la barra di **Record**.

     ![Barra colori record visualizzazione calendario](assets/calendar-record-color-bar.png)

     Per informazioni, vedere [Gestire la visualizzazione del calendario](/help/quicksilver/planning/views/manage-the-calendar-view.md).

   L&#39;impostazione Colore è disattivata per impostazione predefinita.

1. Per modificare il colore associato a un record, eseguire le operazioni seguenti:

   1. Nella vista tabella fare clic sulla barra dei colori del record
      Oppure
      Nell&#39;anteprima o nella pagina dei dettagli del record fare clic sul cerchio del colore del record.
   1. Fai clic sulla scheda **Campioni** o **Personalizzati** per selezionare un nuovo colore.

      Una volta selezionato, il nuovo colore viene applicato immediatamente.

