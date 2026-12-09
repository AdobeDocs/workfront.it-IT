---
product-area: projects
navigation-topic: manage-issues
title: Sposta le Issues
description: Puoi spostare i problemi tra progetti e attività.
author: Alina
feature: Work Management
exl-id: 8ab9be3e-0412-43d9-ad1e-75c43613fa82
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/lGDC7Da-QD5o3ItkgZ96T2el-yLo-j1hzzzMz0cj5mw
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
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fed1ff5e6a3993384f8c2e72b5b84865af83f955
workflow-type: tm+mt
source-wordcount: '1054'
ht-degree: 4%
---
# Sposta i problemi

<!--Audited: 12/2024-->

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

È possibile spostare i problemi tra i seguenti oggetti:

* Da un progetto a un altro
* Da un&#39;attività a un&#39;altra attività nello stesso progetto o in un altro progetto
* Da un&#39;attività al progetto o a un altro progetto
* Da un progetto a un&#39;attività nello stesso progetto o a un&#39;attività in un altro progetto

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
   <td> 
   <ul><li>Collaboratore o successiva</li>
   <li>Chiaro o superiore per spostare i problemi nella sezione Problemi di un progetto</li></ul>
   Oppure:
   <ul>   <li><p>Richiedente o successiva</p></li>
   <li><p>Rivedi o ottieni una licenza per spostare i problemi nella sezione Problemi di un progetto.</p></li></ul>   
     </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurazioni del livello di accesso</td> 
   <td> <p>Modifica l'accesso alle Issues</p> <p>Accesso di visualizzazione o superiore ai progetti e alle attività</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Autorizzazioni sugli oggetti</td> 
   <td> <p>Gestire le autorizzazioni per il problema</p> <p>Concedere le autorizzazioni per l’elemento in cui si sta spostando il problema con la possibilità di aggiungere problemi.</td> 
  </tr> 
 </tbody> 
</table>

*Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>New:</p> 
   <ul><li>Contributor or higher</li>
   <li>Light or higher to move issues in the Issues section of a project</li></ul>
   <p>Current:</p>
   <ul>
   <li><p>Request or higher</p></li>
   <li><p>Review or higher license to move issues in the Issues section of a project.</p></li></ul>   
     </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td> <p>Edit access to Issues</p> <p>View or higher access to Projects and Tasks</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to the issue</p> <p>Contribute permissions to the item where you are moving the issue with the ability to Add Issues.</td> 
  </tr> 
 </tbody> 
</table>
-->

## Considerazioni sullo spostamento dei problemi

Quando si spostano problemi che contengono documenti o sono associati a una coda di richieste, considera quanto segue:

* L’amministratore di sistema o di gruppo può impedire lo spostamento di problemi che hanno registrato ore, a seconda di come ha configurato la preferenza Consenti agli utenti di spostare attività e problemi con ore registrate nell’area Configura. Per informazioni, consulta [Configurare le preferenze per attività e problemi a livello di sistema](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/set-task-issue-preferences.md).

* **Quando un problema è associato a una coda di richieste:** Quando si sposta un problema in un altro oggetto e il problema è associato a una coda di richieste, il problema spostato non è più associato alla coda originale da cui ha avuto origine il primo problema.
* **Quando un documento è allegato al problema:** Quando si sposta un problema in un altro oggetto a cui è associato un documento, anche il documento, le relative versioni e bozze vengono spostati nel nuovo problema. Eventuali approvazioni associate al documento non vengono spostate.
* **Quando un problema è collegato a un documento o a una cartella:** Quando si sposta un problema che include documenti o cartelle collegati a un servizio di terze parti come Google Drive, i collegamenti ai documenti vengono spostati insieme al problema.
* **Quando si spostano problemi tra progetti con tipi di archiviazione diversi**: è possibile spostare un problema da un progetto di archiviazione Workfront legacy a un progetto di archiviazione cloud Adobe. Non puoi spostare un problema da un progetto di archiviazione cloud Adobe a un progetto di archiviazione Workfront legacy. L&#39;istanza di Workfront potrebbe non disporre di entrambi i tipi di archiviazione dei documenti.

  Per ulteriori informazioni, vedere [Portabilità dell&#39;oggetto](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) in [Differenze nell&#39;archiviazione cloud Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

* **Quando si sposta un problema da un progetto di archiviazione legacy Workfront a un progetto di archiviazione cloud Adobe**:

  * Commenti, campi personalizzati e assegnazioni si spostano con il problema.
  * I documenti, le cartelle di file, le bozze e i flussi di lavoro di approvazione rimangono sul progetto originale.
  * Le approvazioni del lavoro e i collegamenti agli oggetti di risoluzione vengono rimossi.
  * Gli allegati del documento nei commenti vengono rimossi.

  Workfront rinomina automaticamente il problema se il suo nome non segue le regole di denominazione di Adobe cloud storage.

  Per ulteriori informazioni, vedere [Regole di denominazione degli oggetti](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules) in [Differenze nell&#39;archiviazione cloud Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

## Sposta i problemi in un elenco

È possibile spostare uno o più problemi da un elenco di problemi o da un report di problemi.

1. Vai al progetto che contiene il problema o i problemi che desideri spostare.

   Oppure

   Passa a un report sui problemi.

1. Se hai selezionato di passare a un progetto, fai clic su **Problemi** nel pannello a sinistra.
1. Select il problema o i problemi che desideri spostare e fai clic sul **menu Altro** nella parte superiore dell&#39;elenco dei problemi, quindi fai clic su **Sposta in**.

   ![Copia e sposta nei collegamenti](assets/copy-and-move-to-links-for-issue-in-a-list-nwe-350x119.png)

1. Continuare con lo spostamento dei problemi, come descritto nella sezione [Spostare un singolo problema](#move-a-single-issue) a partire dal passaggio 2.

## Spostare un singolo problema {#move-a-single-issue}

È possibile spostare un problema durante la visualizzazione.

### Spostare un singolo problema

1. Vai al problema che desideri spostare, fai clic sul menu **Altro** ![Altro menu](assets/more-icon.png) a destra del nome del problema, quindi fai clic su **Sposta in**.

   ![Sposta al livello del problema](assets/nwe-move-at-issue-level-highlighted-350x579.png)

   Viene visualizzata la casella **Sposta problema**.

   ![Sposta casella problema](assets/move-issue-box-nwe-350x280.png)

1. Nella sezione **Progetto di destinazione Select**, specifica il nome del progetto in cui desideri spostare i problemi. Il nome del progetto corrente viene visualizzato per impostazione predefinita.

   >[!TIP]
   >
   >Nell’elenco vengono visualizzati solo 100 progetti.

1. (Condizionale) Se non disponi dell&#39;accesso per spostare i problemi nel progetto, fai clic su **richiedi accesso**.
1. (Facoltativo) Se disponi dell’accesso per aggiungere problemi a una delle attività nel progetto di destinazione, continua a spostare il problema sul progetto di destinazione selezionato senza richiedere l’accesso.

   ![Sposta il problema e richiedi l&#39;accesso](assets/move-issue-request-access-from-project-nwe-350x118.png)

   >[!TIP]
   >
   >Messaggi simili vengono visualizzati se il progetto selezionato è in attesa di approvazione, completato o inattivo, quando l’amministratore di Workfront impedisce l’aggiunta di problemi a questi progetti. Per ulteriori informazioni, vedere [Configurare le preferenze di progetto a livello di sistema](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md).

1. (Facoltativo) Nella sezione **Opzioni**, deseleziona uno degli elementi elencati nella tabella seguente per rimuoverli dal problema spostato. Tutte le opzioni sono selezionate per impostazione predefinita.

   >[!IMPORTANT]
   >
   >Deselezionando gli elementi nell&#39;elenco Opzioni si verifica una perdita di dati. Le informazioni del problema esistente verranno rimosse e non potranno essere recuperate.

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Seleziona tutto</td> 
      <td>Deseleziona questa opzione per rimuovere tutte le informazioni dal problema durante lo spostamento nella nuova posizione. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Assegnazioni</td> 
      <td>Rimuove gli utenti, le mansioni o i team assegnati al problema.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Avanzamento</td> 
      <td>Rimuove l'eventuale percentuale di completamento del problema. </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><p>Documenti</p></td> 
      <td> <p>Rimuove tutti gli elementi presenti nella scheda documenti, incluse le versioni dei documenti, i documenti collegati e le cartelle.

   <b>NOTA</b>

   Se si sceglie di non spostare i documenti con il problema, i documenti verranno eliminati e posizionati nel Cestino per 30 giorni. Un amministratore può ripristinarli e saranno ripristinati al momento dello spostamento del problema.

   Se il problema viene eliminato dopo lo spostamento, i documenti ripristinati verranno inseriti nell&#39;area Documenti della pagina utente dell&#39;amministratore che li ripristina.
   <br> </p>
   <p>Quando sposti un problema da un progetto di archiviazione Workfront legacy a un progetto di archiviazione cloud Adobe, questa opzione viene deselezionata e non è disponibile. I documenti rimangono sul progetto originale.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Autorizzazioni</td> 
      <td>Rimuove le entità con cui è condiviso il problema. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Aggiornamenti</td> 
      <td>Rimuove i commenti dalla sezione Aggiornamenti del problema.</td> 
     </tr> 
    </tbody> 
   </table>


1. (Facoltativo) Nella sezione **Attività Select**, seleziona l&#39;attività in cui desideri spostare il problema.
1. Se hai selezionato più problemi in un elenco, fai clic su **Sposta problema** o **Sposta problemi**.

   I problemi spostati vengono aggiunti al progetto specificato.




