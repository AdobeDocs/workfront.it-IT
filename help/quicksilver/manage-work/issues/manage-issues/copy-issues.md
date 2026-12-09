---
product-area: projects
navigation-topic: manage-issues
title: Copia le Issues
description: È possibile copiare un problema o una richiesta e salvarli nello stesso progetto o in un altro. È inoltre possibile copiare un problema da un’attività a un altro progetto.
author: Alina
feature: Work Management
exl-id: a28adc22-825f-401e-9ed2-efddaa297b8d
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/y-P-xACJrapngrLH55mHRu5Xv56xUs3oO0OkTwHSA9M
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
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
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
source-wordcount: '1175'
ht-degree: 4%
---
# Copia i problemi

<!--Audited: 08/2025-->

È possibile copiare un problema o una richiesta e salvarli nello stesso progetto o in un altro. È inoltre possibile copiare un problema da un’attività a un altro progetto.

È possibile copiare i problemi dai seguenti oggetti:

* Da un progetto allo stesso progetto (duplicalo sullo stesso progetto)
* Da un&#39;attività alla stessa attività (duplicato se sulla stessa attività)
* Da un progetto a un altro
* Da un&#39;attività a un progetto

>[!TIP]
>
>&quot;Problemi&quot; e &quot;richieste&quot; vengono utilizzati in modo intercambiabile in Workfront. È possibile registrare problemi relativi a progetti e attività per indicare il lavoro imprevisto che deve essere risolto. Puoi anche inviare richieste registrate come problemi in un progetto designato come coda richieste.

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
   <ul><li><p>Collaboratore o successiva</p> </li>
   <li><p>Licenza leggera o superiore per copiare un problema nella sezione Problemi di un progetto</p></li></ul>
   Oppure
   <ul><li><p>Richiedente o versione successiva</p> </li>
   <li><p>Revisore o licenza superiore per copiare un problema nella sezione Problemi di un progetto</p></li></ul> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurazione del livello di accesso</td> 
   <td> <p>Modifica l'accesso alle Issues</p> <p>Accesso di visualizzazione o superiore ai progetti e alle attività</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Autorizzazioni sugli oggetti</td> 
   <td> <p>Gestire le autorizzazioni per il problema</p> <p>Concedi le autorizzazioni per l’elemento in cui stai copiando il problema con la possibilità di aggiungere problemi.</p></td> 
  </tr> 
 </tbody> 
</table>

Per ulteriori dettagli sulle informazioni contenute in questa tabella, consulta [Requisiti di accesso nella documentazione Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan*</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>Request or higher</p> <p>Review or higher license to copy an issue in the Issues section of a project.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level*</td> 
   <td> <p>Edit access to Issues</p> <p>View or higher access to Projects and Tasks</p> <p>Note: If you still don't have access, ask your Workfront administrator if they set additional restrictions in your access level. For information about access to issues in your Access Level, see <a href="../../../administration-and-setup/add-users/configure-and-grant-access/grant-access-issues.md" class="MCXref xref">Grant access to issues</a>. For information on how a Workfront administrator can change your access level, see <a href="../../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md" class="MCXref xref">Create or modify custom access levels</a>. </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to the issue</p> <p>Contribute permissions to the item where you are copying the issue to with the ability to Add Issues.</p> <p> For information about granting permissions to issues, see <a href="../../../workfront-basics/grant-and-request-access-to-objects/share-an-issue.md" class="MCXref xref">Share an issue </a></p> <p>For information on requesting additional permissions, see <a href="../../../workfront-basics/grant-and-request-access-to-objects/request-access.md" class="MCXref xref">Request access to objects </a>.</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## Considerazioni durante la copia dei problemi

### Considerazioni generali durante la copia dei problemi

Puoi scegliere di copiare alcuni elementi associati al problema nel problema copiato durante il processo di copia. Tuttavia, alcuni elementi vengono trasferiti al nuovo problema per impostazione predefinita, mentre altri no, come descritto negli elenchi seguenti.

I seguenti elementi vengono copiati nel nuovo problema, per impostazione predefinita:

* Contatto principale
* Moduli personalizzati. Le informazioni nei campi personalizzati vengono copiate nel nuovo problema solo quando si seleziona Dati personalizzati nel processo di copia.
* Approvazioni
* Date Pianificate di Inizio e Completamento

Per impostazione predefinita, i seguenti oggetti non vengono copiati nel nuovo problema:

* Ore registrate

### Considerazioni sui problemi associati ai documenti o alle code di richieste

Quando copi problemi che contengono documenti o sono associati a una coda di richieste, tieni presente quanto segue:

* **Quando un problema è associato a una coda di richieste:** Quando si copia un problema in un altro oggetto e il problema è associato a una coda di richieste, il problema copiato non è più associato alla coda originale da cui ha avuto origine il primo problema.
* **Quando un documento è allegato al problema:** Quando si copia un problema in un altro oggetto a cui è associato un documento, anche il documento e le relative versioni passano al nuovo problema. Eventuali bozze o approvazioni associate al documento non vengono spostate.
* **Quando un problema è collegato a un documento o a una cartella:** Quando si copia un problema che include documenti o cartelle collegati a un servizio di terze parti come Google Drive, i collegamenti ai documenti vengono trasferiti al problema copiato.
* **Quando si copiano problemi tra progetti con tipi di archiviazione diversi**: è possibile copiare un problema da un progetto di archiviazione Workfront legacy a un progetto di archiviazione cloud Adobe. Non puoi copiare un problema da un progetto di archiviazione cloud Adobe a un progetto di archiviazione Workfront legacy. L&#39;istanza di Workfront potrebbe non disporre di entrambi i tipi di archiviazione dei documenti.

  Per ulteriori informazioni, vedere [Portabilità dell&#39;oggetto](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) in [Differenze nell&#39;archiviazione cloud Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

* **Quando copi un problema da un progetto di archiviazione legacy Workfront a un progetto di archiviazione cloud Adobe**:

  * I campi e le assegnazioni personalizzati vengono copiati.
  * I commenti vengono copiati selezionando l&#39;opzione Aggiornamenti. Gli allegati del documento nei commenti non vengono copiati.
  * Documenti, cartelle di file, bozze e approvazioni di lavoro non vengono copiati.

  Workfront rinomina automaticamente il problema copiato se il suo nome non segue le regole di denominazione di Adobe cloud storage. Per ulteriori informazioni, vedere [Regole di denominazione degli oggetti](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules) in [Differenze nell&#39;archiviazione cloud Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

## Copiare i problemi in un elenco

È possibile copiare uno o più problemi da un elenco di problemi o da un report di problemi.

1. Vai al progetto che contiene il problema o i problemi che desideri copiare.

   Oppure

   Passa a un report sui problemi.

1. Se hai selezionato di passare a un progetto, fai clic su **Problemi** nel pannello a sinistra.
1. Select il problema o i problemi da copiare e fai clic sul **menu Altro** nella parte superiore dell&#39;elenco dei problemi, quindi fai clic su **Copia in**.

   ![Copia problema nell&#39;elenco](assets/copy-issue-in-list-nwe-350x169.png)

1. Continua a copiare il problema, come descritto nella sezione [Copia un singolo problema](#copy-a-single-issue) a partire dal passaggio 2.

   <!--
    
   (NOTE: ensure step number stays accurate)
    
   -->

## Copiare un singolo problema {#copy-a-single-issue}

È possibile copiare un problema durante la visualizzazione.

1. Passa al problema da copiare, quindi fai clic sul menu **Altro** ![Altro menu](assets/more-icon.png) a destra del nome del problema, quindi **Copia in**.

   ![Copia a livello di problema](assets/nwe-copy-at-issue-level-highlighted-350x580.png)

   Viene visualizzata la casella **Copia problema**.

   ![Copia casella problema](assets/copy-issue-box-nwe-350x285.png)

1. Nella sezione **Progetto di destinazione Select**, specifica il nome del progetto in cui desideri copiare i problemi. Il nome del progetto corrente viene visualizzato per impostazione predefinita.

   >[!TIP]
   >
   >Nell’elenco vengono visualizzati solo 100 progetti.

1. (Condizionale) Se non disponi dell&#39;accesso per copiare i problemi nel progetto, fai clic su **richiedi l&#39;accesso**.
1. (Facoltativo) Se disponi dell’accesso per aggiungere problemi a una delle attività nel progetto di destinazione, continua a copiare il problema nel progetto di destinazione selezionato senza richiedere l’accesso.

   ![Copia problema e richiedi accesso](assets/copy-issue-request-access-from-project-nwe-350x125.png)

   >[!TIP]
   >
   >Messaggi simili vengono visualizzati se il progetto selezionato è in attesa di approvazione, completato o inattivo, quando l’amministratore di Workfront impedisce l’aggiunta di problemi a questi progetti. Per ulteriori informazioni, vedere [Configurare le preferenze di progetto a livello di sistema](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md).

1. (Facoltativo) Nella sezione **Opzioni**, deseleziona uno degli elementi elencati nella tabella seguente per rimuoverli dal nuovo problema. Tutte le opzioni sono selezionate per impostazione predefinita.

   >[!NOTE]
   >
   >Questo interessa solo i problemi copiati e non quelli originali.

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Assegnazioni</td> 
      <td>Rimuove gli utenti, le mansioni o i team assegnati al problema.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Avanzamento</td> 
      <td>Rimuove l'eventuale percentuale di completamento del problema.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Documenti</td> 
      <td><span style="line-height: 1.5;">Rimuove tutti gli elementi presenti nella scheda documenti, incluse le versioni dei documenti, i documenti collegati e le cartelle.</span> <br>Per impostazione predefinita, le bozze e le approvazioni dei documenti non possono essere copiate in un altro problema.
      <p>Quando copi un problema da un progetto di archiviazione Workfront legacy a un progetto di archiviazione cloud Adobe, questa opzione viene deselezionata e non è disponibile.</p></td> 
     </tr> 
     <tr> 
      <td role="rowheader">Autorizzazioni</td> 
      <td>Rimuove le entità con cui è condiviso il problema. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Aggiornamenti</td> 
      <td>Rimuove i commenti dalla sezione Aggiornamenti del problema.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Dati personalizzati</td> 
      <td>Rimuove le informazioni sul problema dal modulo personalizzato, nonché le informazioni sui moduli personalizzati associati ai documenti allegati al problema, se questi vengono copiati anche con il problema. I moduli personalizzati rimarranno allegati ai problemi e ai documenti, ma le informazioni sui moduli non verranno riportate al nuovo problema. </td> 
     </tr> 
    </tbody> 
   </table>

1. (Facoltativo) Nella sezione **Attività Select**, seleziona l&#39;attività in cui desideri spostare il problema.
1. Se hai selezionato più problemi in un elenco, fai clic su **Copia problema** o **Copia problemi**.

   I problemi copiati vengono aggiunti al progetto specificato.


