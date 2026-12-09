---
product-area: projects
navigation-topic: manage-tasks
title: Copia e duplica attività
description: È possibile copiare un'attività da un progetto a un altro oppure duplicarla all'interno dello stesso progetto.
author: Alina
feature: Work Management
exl-id: daf89062-cf58-4c39-83ff-727d969a9630
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/4woD6-qOZKqPQvGDYALAku7uX3-wD90jxj58zAjc2N0
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fed1ff5e6a3993384f8c2e72b5b84865af83f955
workflow-type: tm+mt
source-wordcount: '1937'
ht-degree: 2%
---
# Copiare e duplicare le attività

È possibile copiare un&#39;attività da un progetto a un altro oppure duplicarla all&#39;interno dello stesso progetto.

È possibile copiare o duplicare una o più attività o attività padre alla volta.

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo. 

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacchetto Adobe Workfront</td> 
   <td> <p>Qualsiasi</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licenza di Adobe Workfront</td> 
   <td> <p>Standard</p> 
   <p>Work o successiva</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurazioni del livello di accesso</td> 
   <td> <p>Modifica accesso ad attività e progetti</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Autorizzazioni sugli oggetti</td> 
   <td> <p>Gestire le autorizzazioni per un’attività</p> <p>Autorizzazioni Contribute (Contribute) o superiori per il progetto</p> 
   </td> 
  </tr> 
 </tbody> 
</table>

Per ulteriori informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan*</td> 
   <td> <p>Any </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>Current license: Standard</p> 
   Or
   <p>Legacy license: Work or higher </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations*</td> 
   <td> <p>Edit access to Tasks and Projects</p> <p><b>NOTE</b>
   
   If you still don't have access, ask your Workfront administrator if they set additional restrictions in your access level. For information on how a Workfront administrator can modify your access level, see <a href="../../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md" class="MCXref xref">Create or modify custom access levels</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to a task</p> <p>Contribute or higher permissions to the project</p> 
   <p>For information on requesting additional access, see <a href="../../../workfront-basics/grant-and-request-access-to-objects/request-access.md" class="MCXref xref">Request access to objects </a>.</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## Considerazioni per la copia delle attività

Quando copi un’attività, tieni presente quanto segue:

* Quando si copia un&#39;attività da un progetto a un altro, le date dell&#39;attività potrebbero essere ricalcolate. Il ricalcolo terrà conto della pianificazione utilizzata dal nuovo progetto e delle informazioni di Schedule From del progetto.
* I moduli personalizzati vengono copiati con l’attività. Le informazioni contenute nei campi personalizzati vengono trasferite alle attività copiate solo quando si seleziona di copiare i dati personalizzati durante la copia dell&#39;attività.
* È possibile scegliere di copiare alcuni elementi associati all&#39;attività nell&#39;attività copiata durante il processo di copia. Tuttavia, per impostazione predefinita, i seguenti oggetti non vengono trasferiti all&#39;attività copiata:
  * Problemi
  * Ore registrate
  * Commenti utente <!--not sure about this, enable only if requested by users and verified by Product: System activity comments transfer to the new task if they relate to information that you specifically select to be copied. For example, if you select to copy Expenses to the new task, system comments that identify adding expenses to the task will transfer to the copied task. -->
* Gli elementi seguenti vengono spostati nell&#39;attività copiata per impostazione predefinita:

  * Le attività cardine vengono trasferite all&#39;attività copiata e rimosse dall&#39;attività originale.
  * Le sottoattività vengono trasferite alla nuova attività.

* È possibile copiare un&#39;attività alla volta oppure più attività contemporaneamente quando si modificano le attività in un elenco.

* Quando la tua organizzazione utilizza sia l’archiviazione legacy di Workfront che l’archiviazione cloud di Adobe, puoi copiare le attività tra progetti che utilizzano lo stesso modello di archiviazione. Puoi anche copiare le attività da un progetto di archiviazione Workfront legacy a un progetto di archiviazione cloud Adobe. Non puoi copiare le attività da un progetto di archiviazione cloud Adobe a un progetto di archiviazione Workfront legacy.

  Per ulteriori informazioni, vedere [Portabilità dell&#39;oggetto](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) in [Differenze nell&#39;archiviazione cloud Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

* Quando copi un’attività da un progetto di archiviazione Workfront legacy a un progetto di archiviazione cloud Adobe:

  * Le sottoattività sono incluse nella copia.
  * Documenti, cartelle di file, bozze e approvazioni di lavoro non vengono copiati.
  * I commenti e gli allegati del documento sui commenti non vengono copiati.

  Workfront rinomina automaticamente l’attività copiata e le relative sottoattività se i loro nomi non seguono le regole di denominazione di Adobe cloud storage.

  Per ulteriori informazioni, vedere [Regole di denominazione degli oggetti](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules) in [Differenze nell&#39;archiviazione cloud Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

## Copiare le attività in un elenco {#copy-tasks-in-a-list}

1. Passare al progetto contenente l&#39;attività o le attività che si desidera copiare.

   Oppure

   Passare a un report attività.

1. (Condizionale) Se hai aperto il progetto che contiene le attività, fai clic su **Attività** nel pannello a sinistra.
1. Fare clic sull&#39;icona **Modalità pianificazione** ![Modalità elenco o modalità di salvataggio](assets/qs-list-mode-or-save-mode-icon-small.png) e verificare che l&#39;opzione **Salvataggio automatico** sia abilitata.

   ![Icona Salvataggio automatico attivata ed evidenziata](assets/autosave-icon-on-highlighted-350x202.png)

   >[!IMPORTANT]
   >
   >È possibile copiare le attività in un elenco solo quando si salvano automaticamente le modifiche. Per informazioni sul salvataggio delle opzioni durante la modifica delle attività, vedere [Modificare le attività in un elenco](../../../manage-work/tasks/manage-tasks/edit-tasks-in-a-list.md).

1. Select l&#39;attività o le attività che si desidera copiare ed eseguire una delle operazioni seguenti:

   * Fai clic sul **menu Altro** nella parte superiore dell&#39;elenco delle attività, quindi fai clic su **Copia in**.
   * Fare clic con il pulsante destro del mouse sulle attività selezionate, quindi scegliere **Copia in**.
   * Quando selezioni un&#39;attività, fai clic sull&#39;icona ![Altro **menu** Altro](assets/more-icon-task-list.png) accanto al nome dell&#39;attività nell&#39;elenco, quindi fai clic su **Copia in**.

   ![Copia attività nell&#39;elenco](assets/copy-task-in-list-nwe-350x131.png)

1. Continuare a copiare l&#39;attività, come descritto nella sezione [Copiare un&#39;attività a livello di attività](#copy-a-task-at-the-task-level) a partire dal passaggio 4.

   <!--
      (NOTE: is this still accurate?!)
   -->

## Copiare un&#39;attività a livello di attività {#copy-a-task-at-the-task-level}

Oltre a copiare le attività in un elenco di attività, è possibile copiare un&#39;attività dopo averla aperta.

1. Cercare un&#39;attività nel sistema Workfront.
1. Fare clic sul nome dell&#39;attività per aprirla.
1. Fai clic sul menu a discesa **Altro** ![Altro menu](assets/qs-more-menu.png) accanto al nome dell&#39;attività, quindi fai clic su **Copia in**.

   ![Copia attività in opzione a livello di attività](assets/taskcopy-to-at-the-task-level-nwe-350x200.png)

   Viene visualizzata la casella Copia attività.

1. (Facoltativo) Aggiorna **Nome attività**.

   >[!TIP]
   >
   >Questo campo è inattivo e non è modificabile quando si seleziona per copiare più attività in un elenco. È possibile passare il cursore del mouse sul campo Nome attività per visualizzare un elenco di tutte le attività selezionate.
   >
   >![Copia l&#39;attività in una casella di più attività](assets/copy-task-multiple-tasks-box-with-list-of-task-names-nwe-350x130.png)

1. Digitare il nome del **progetto di destinazione** in cui si desidera copiare l&#39;attività nel campo **progetto di destinazione Select**.

   >[!TIP]
   >
   >* Il nome del progetto distingue tra maiuscole e minuscole.
   >* Puoi anche iniziare a digitare il Numero di riferimento o immettere l’ID del progetto. Questo potrebbe aiutarti a distinguere i progetti con nomi identici.
   >* Nell’elenco vengono visualizzati solo 100 progetti.

   Il nome del progetto corrente viene visualizzato per impostazione predefinita. Se si desidera copiare l&#39;attività all&#39;interno dello stesso progetto, lasciare questo campo invariato.

1. (Condizionale) Fai clic su **richiedi l&#39;accesso** per richiedere l&#39;accesso al progetto, se non hai accesso al progetto selezionato.
1. (Facoltativo) Continua a copiare l&#39;attività nel progetto di destinazione selezionato senza richiedere l&#39;accesso se disponi dell&#39;accesso per aggiungere attività a una delle attività nel progetto di destinazione.

   ![Copia l&#39;accesso alla richiesta di attività dal progetto](assets/copy-task-request-access-from-project-nwe-350x125.png)

   >[!TIP]
   >
   >Messaggi simili vengono visualizzati se il progetto selezionato è in attesa di approvazione, completato o inattivo, quando l’amministratore di Workfront impedisce l’aggiunta di attività a questi progetti. Per ulteriori informazioni, vedere [Configurare le preferenze di progetto a livello di sistema](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md).

1. Fai clic su **Opzioni** nel pannello a sinistra, quindi deseleziona gli attributi dell&#39;attività che non desideri copiare con l&#39;attività. Tutte le opzioni sono selezionate per impostazione predefinita.

   >[!TIP]
   >
   >Se si seleziona e si deseleziona **Select all**, verranno deselezionate tutte le opzioni.

   Deseleziona le seguenti opzioni per non trasferirle all’attività copiata. La tabella seguente descrive cosa accade quando le opzioni vengono deselezionate:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Vincolo Data</td> 
      <td> <p>Il vincolo attività viene impostato su Il più presto possibile o Il più tardi possibile in base all'impostazione Modalità pianificazione del progetto.</p> <p> Se selezionata, il vincolo corrente dell'attività viene trasferito all'attività copiata. </p> <p>Nota: quando si sposta o si copia un'attività con vincoli specifici di data in un altro progetto e le date dei vincoli dell'attività non rientrano nelle date del nuovo progetto, il vincolo dell'attività viene modificato in Il più presto possibile o Il più tardi possibile oppure vengono modificate le date di Inizio pianificato o Completamento pianificato dei progetti. Alcuni esempi di vincoli specifici della data sono Deve iniziare il, Deve finire il, Deve iniziare non prima del, Inizia non dopo il, ecc. Per informazioni sui vincoli delle attività e sul modo in cui possono essere influenzati i vincoli delle attività o le date del progetto, vedere <a href="../../../manage-work/tasks/task-constraints/task-constraint-overview.md" class="MCXref xref">Panoramica sui vincoli delle attività</a> e cercare un vincolo specifico.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Assegnazioni</td> 
      <td> <p>Tutte le assegnazioni vengono rimosse dall'attività. </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Processo di approvazione</td> 
      <td><p>Tutti i processi di approvazione vengono rimossi dall'attività.</p>
      <p>Quando copi un’attività da un progetto di archiviazione Workfront legacy a un progetto di archiviazione cloud Adobe, questa opzione viene deselezionata e non è disponibile.</p></td> 
     </tr> 
     <tr> 
      <td role="rowheader">Avanzamento</td> 
      <td>Lo stato dell'attività è Nuovo. In caso contrario, l'attività copiata mantiene lo stato dell'attività esistente.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Informazioni finanziarie</td> 
      <td>Le informazioni finanziarie dell'attività vengono rimosse.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Tutti i predecessori</td> 
      <td> <p>Ciò significa che le dipendenze non verranno riportate alle attività copiate. </p> <p>Se questa opzione è selezionata, i predecessori all'interno del gruppo di attività copiate vengono mantenuti, mentre gli altri vengono eliminati.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Documenti</td> 
      <td> <p>I documenti allegati all'attività non vengono trasferiti all'attività copiata. Sono inclusi versioni, bozze e documenti collegati.</p> <p>Non sono incluse le approvazioni di documenti. Le approvazioni dei documenti non possono mai essere copiate quando un'attività viene copiata.</p>
      <p>Quando copi un’attività da un progetto di archiviazione Workfront legacy a un progetto di archiviazione cloud Adobe, questa opzione viene deselezionata e non è disponibile.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Notifiche promemoria</td> 
      <td>I promemoria dell'attività non vengono trasferiti all'attività copiata. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Spese</td> 
      <td>Le spese registrate per l'attività non vengono trasferite all'attività copiata. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Autorizzazioni</td> 
      <td>Workfront rimuove i nomi di tutte le entità visualizzate nell'elenco Condivisione dell'attività. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Dati personalizzati</td> 
      <td> <p>I valori dei campi personalizzati vengono cancellati e i moduli personalizzati vengono trasferiti all'attività copiata. </p> <p>Quando questa opzione è selezionata, i moduli e i valori dei campi personalizzati vengono trasferiti all'attività copiata. </p> </td> 
     </tr> 
    </tbody> 
   </table>

1. (Facoltativo) Fai clic su **Elemento padre Select** nel pannello a sinistra, quindi seleziona l&#39;attività nel progetto di destinazione che desideri diventi l&#39;elemento padre dell&#39;attività copiata.

   >[!TIP]
   >
   >Quando si seleziona per copiare più attività in un elenco, tutte le attività selezionate diventano gli elementi figlio dell&#39;elemento padre selezionato.

   Select un elemento padre eseguendo una delle operazioni seguenti:

   * Nell&#39;elenco delle attività selezionare uno dei padri nel piano di progetto.
   * Fare clic sull&#39;icona di ricerca ![Icona di ricerca](assets/search-icon.png) e cercare un&#39;attività padre per nome.

   L’attività viene visualizzata nell’elenco.

   ![Attività padre di Select durante lo spostamento di un&#39;attività con funzionalità di ricerca &#x200B;](assets/select-parent-when-moving-tasks-with-search-functionality-nwe-350x110.png)

1. Select il pulsante di scelta per l&#39;elemento padre, dopo averlo trovato.

   Se non si seleziona un&#39;attività padre, le attività vengono copiate come attività principali anziché come attività secondarie e si trovano alla fine dell&#39;elenco delle attività nel progetto di destinazione.

1. Fai clic su **Copia attività**

   Oppure

   Fare clic su **Copia attività** quando si selezionano più attività in un elenco.
   Le attività copiate si trovano ora nel progetto specificato e sono sottoattività dell&#39;attività padre selezionata o delle ultime attività del progetto.

## Duplica attività

È possibile duplicare rapidamente un&#39;attività in un elenco di attività se è necessaria un&#39;attività identica nello stesso progetto.

* [Considerazioni sulla duplicazione delle attività](#considerations-for-duplicating-tasks)
* [Duplica attività](#duplicate-tasks)

### Considerazioni sulla duplicazione delle attività {#considerations-for-duplicating-tasks}

* È possibile duplicare un&#39;attività in un elenco di attività solo se l&#39;elenco è ordinato in base al numero di attività.
* La nuova attività avrà lo stesso nome dell&#39;attività originale.
* Impossibile selezionare le informazioni da duplicare nella nuova attività. Per impostazione predefinita, quasi tutte le informazioni dell&#39;attività originale vengono trasferite all&#39;attività duplicata, inclusa la relazione padre.
* I seguenti elementi non vengono trasferiti alla nuova attività:

  * Ore registrate
  * Note
  * Problemi
  * Solo i predecessori che fanno parte dello stesso gruppo di attività copiate vengono copiati con le attività successori.

    **ESEMPIO**

    Ad esempio, se si copia contemporaneamente l&#39;Attività 2 e il suo predecessore, l&#39;Attività 1, si disporrà di una copia dell&#39;Attività 2 e di una copia dell&#39;Attività 1. La copia dell&#39;attività 1 sarà la copia precedente dell&#39;attività 2. Ma se copi solo l&#39;Attività 2 senza copiare il suo predecessore, allora la sua copia non avrà alcun predecessore.

* Quando si duplica un&#39;attività padre, vengono duplicate anche tutte le attività figlio, anche quando le attività figlio non sono selezionate.
* È possibile duplicare una o più attività contemporaneamente.

  Tuttavia, non è possibile duplicare più attività non sequenziali contemporaneamente.

* Le attività cardine vengono spostate nella nuova attività e rimosse dall&#39;attività originale.

### Duplica attività

1. Passare al progetto contenente l&#39;attività o le attività che si desidera duplicare.
1. Fai clic su **Attività** nel pannello a sinistra.
1. Esegui una delle operazioni seguenti:

   * (Condizionale) Fai clic sull&#39;icona **Modalità pianificazione** ![Modalità elenco o modalità salvataggio icona piccola](assets/qs-list-mode-or-save-mode-icon-small.png) e accertati che l&#39;opzione **Salvataggio automatico** sia abilitata, seleziona le attività da duplicare, quindi fai clic sul **Altro menu** ![Altro menu](assets/qs-more-menu-29x11.png) > **Duplica**.

     ![Attività duplicate nella voce di menu elenco](assets/duplicate-tasks-in-list-nwe-350x196.png)

   * (Condizionale) Fai clic sull&#39;icona **Modalità pianificazione** ![Modalità elenco o modalità salvataggio icona piccola](assets/qs-list-mode-or-save-mode-icon-small.png) > **Salvataggio manuale** > **Standard** o **Pianificazione sequenza temporale**, quindi effettua le seguenti operazioni:

     1. Select l&#39;attività o le attività da duplicare e fare clic su **Duplica**.
     1. (Facoltativo) Fai clic su **Annulla** per annullare le modifiche e non duplicare le attività.
     1. (Facoltativo e condizionale) Fare clic su **Ripeti** se in precedenza si è fatto clic su **Annulla**, per mantenere le modifiche e duplicare le attività.

     1. Fai clic su **Salva** per salvare le modifiche.

        Le attività vengono duplicate e aggiunte allo stesso progetto delle attività originali.
