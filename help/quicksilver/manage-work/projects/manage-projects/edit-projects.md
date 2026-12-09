---
product-area: projects
navigation-topic: manage-projects
title: Modifica Progetti
description: In Adobe Workfront puoi modificare un progetto con la frequenza necessaria. È consigliabile modificare un progetto quando il progetto è nello stato Pianificazione. Questo articolo descrive come cercare, trovare e modificare un progetto, se disponi delle autorizzazioni necessarie.
author: Alina
feature: Work Management, Projects
role: User
exl-id: a6a1f178-189a-4c41-835b-7726081a2b49
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/MnBBlX0pGftQLRqy6tLxUpIezwXo9zPczxo65FpxneI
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
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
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
source-git-commit: 473ca817dc86415a268b95428abe20f34539c8c9
workflow-type: tm+mt
source-wordcount: '8298'
ht-degree: 2%
---
# Modificare progetti

<!--Audited: 07/2024-->

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

<!--
<p>***Linked to many articles,</p>
<p>The Resource Pools part also duplicates in the "Working with Resource Pools" article </p>
<p>The Update Type section is also documented in Selecting the Project Update Type article</p>
<p>Keep the reference link to the other article that also documents the Update Type) </p>
<p>(NOTE 2: information described here also exists in these articles:</p>
<p>** Project Overview area</p>
<p>**Manage project Finance area</p>
<p>If you need to update just one field, check to see if that field is also listed there and update in both places.)</p>
</div>
-->

In Adobe Workfront puoi modificare un progetto con la frequenza necessaria. È consigliabile modificare i progetti in modo minimo dopo che lo stato è cambiato in Corrente, per evitare confusione inviando notifiche sulle modifiche all’intero team di progetto.

È consigliabile modificare un progetto quando il progetto è nello stato Pianificazione. Per informazioni sul team di progetto, vedere [Panoramica team di progetto](../../../manage-work/projects/planning-a-project/project-team-overview.md).

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacchetto Adobe Workfront</td> 
   <td> <p>Per impostare i tassi di cambio a livello di sistema per il progetto e mantenere i tassi di fatturazione del progetto: Workflow Ultimate</p>
      <p>Per modificare tutte le altre impostazioni: qualsiasi pacchetto Workfront o Workflow</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licenza di Adobe Workfront</td> 
   <td><p>Standard</p> 
   <p>Piano</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurazioni del livello di accesso</td> 
   <td> <p>Modifica accesso ai progetti</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Autorizzazioni sugli oggetti</td> 
   <td> 
     <p>Gestire le autorizzazioni per un progetto</p> 
     </td> 
  </tr> 
 </tbody> 
</table>

*Per ulteriori dettagli sulle informazioni contenute in questa tabella, vedere [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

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
   <td><p>New: Standard </p> 
   Or
   <p>Current: Plan </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td> <p>Edit access to Projects</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> 
     <p>Manage permissions to a project </p> 
     </td> 
  </tr> 
 </tbody> 
</table>

*For more detail about the information in this table, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).
-->

## Limitazioni per la modifica dei progetti

Esistono alcune limitazioni che potrebbero impedire la modifica dei progetti.

Quando modifichi i progetti, tieni presente quanto segue:

* Non è possibile modificare i progetti in un processo di approvazione, ad eccezione del tempo di registrazione e della modifica dello stato.
* È possibile allegare documenti o modelli a un progetto con stato Completato, Inattivo o In attesa di approvazione solo se l&#39;amministratore di Workfront o un amministratore di gruppo ha abilitato questa funzionalità nell&#39;area Preferenze progetto. Per informazioni sull&#39;impostazione delle preferenze di progetto, vedere [Configurare le preferenze di progetto a livello di sistema](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md).
* È possibile modificare solo le seguenti informazioni su un progetto con stato Dead (Inattivo) o Completato (Completato):

  * Modifica le spese esistenti.
  * Aggiungere, rimuovere o modificare moduli personalizzati.

## Modificare un progetto

Modificando un progetto è possibile modificare le informazioni e le impostazioni del progetto, nonché le attività e i problemi relativi al progetto.

Alcune impostazioni menzionate in questo articolo potrebbero essere modificate dal loro stato predefinito in base allo stato nel modello da cui è stato creato il progetto.

Per informazioni sulla modifica dei modelli, vedere [Modifica modelli di progetto](../../../manage-work/projects/create-and-manage-templates/edit-templates.md).

Per informazioni sulla creazione di un progetto da un modello, vedere [Creare un progetto utilizzando un modello](/help/quicksilver/manage-work/projects/create-projects/create-project-from-template.md).

{{step1-to-projects}}

1. (Facoltativo) Fai clic su **Progetti di cui sono proprietario** o **Progetti di cui sono proprietario** nell&#39;angolo superiore destro per visualizzare i progetti di cui sei il proprietario o i progetti di cui fai parte del team di progetto.

   ![Progetti con i miei pulsanti](assets/projects-on-my-own-buttons-350x302.png)

   >[!NOTE]
   >
   >Gli amministratori di gruppi possono visualizzare e modificare i progetti del gruppo sia nell&#39;area Gruppi che nell&#39;area Progetti. Per ulteriori informazioni, vedere [Creare e modificare i progetti di un gruppo](../../../administration-and-setup/manage-groups/work-with-group-objects/create-and-modify-a-groups-projects.md).

1. Fai clic sul nome del progetto da modificare per aprire la pagina del progetto.

1. (Facoltativo) Per modificare informazioni limitate su un progetto, fai clic su **Dettagli progetto** nel pannello a sinistra. Se si desidera modificare tutte le informazioni sul progetto, passare al passaggio 5. <!--accurate?!-->

   ![Dettagli progetto espansi](assets/nwe-project-details-expanded-350x298.png)

   >[!NOTE]
   >
   >A seconda della modalità di modifica del modello di layout da parte dell’amministratore di Workfront o del gruppo, i campi nell’area Dettagli progetto potrebbero essere ridisposti o non visualizzati. Per informazioni, vedere [Personalizzare la visualizzazione Dettagli utilizzando un modello di layout](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-details-view-layout-template.md).

   Per modificare le informazioni nella sezione **Dettagli**, eseguire le operazioni seguenti:

   1. (Facoltativo) Fai clic sull&#39;icona **Comprimi tutto** ![Comprimi tutto](assets/collapse-icon.png) nell&#39;angolo superiore destro per comprimere tutte le aree.
   1. (Facoltativo e condizionale) Quando un&#39;area è compressa, fare clic sulla **freccia rivolta a destra** ![freccia rivolta a destra](assets/right-pointing-arrow.png) accanto a ogni area per espandere l&#39;area che si desidera modificare. Oppure fai clic sulla **freccia rivolta verso destra** nell&#39;angolo superiore destro per espandere tutte le aree.

      Per ulteriori informazioni sulla modifica delle informazioni nella scheda Project Details (Dettagli progetto), vedere gli articoli seguenti:

      * [Gestire le informazioni nell&#39;area Panoramica del progetto](../../../manage-work/projects/manage-projects/understand-project-overview-area.md)
      * [Gestire informazioni nell’area Finanze di progetto](../../../manage-work/projects/project-finances/manage-project-finance-area.md)

   1. (Facoltativo) Per allegare un modulo personalizzato, inizia a digitare il nome di un modulo nel campo **Aggiungi modulo personalizzato**, quindi selezionalo quando viene visualizzato nell&#39;elenco, quindi fai clic su **Salva modifiche**.
   1. (Facoltativo) Fai clic sull&#39;icona **Esporta** ![Icona Esporta](assets/export.png) per esportare le informazioni sulla panoramica e sui moduli personalizzati in un file PDF, quindi fai clic su **Esporta**. Select da:

      * Select all (viene visualizzato solo se è allegato almeno un modulo personalizzato)
      * Panoramica
      * Nome di uno o più moduli personalizzati

      Il file PDF viene scaricato nel computer.

      ![Casella di selezione dei dettagli del problema di esportazione con pulsante di esportazione](assets/export-issue-details-selection-box-with-export-button-350x418.png)

      Per ulteriori informazioni, vedere [Esportare moduli personalizzati e dettagli oggetto](../../../workfront-basics/work-with-custom-forms/export-custom-forms-details.md).

   Per informazioni sui campi visibili nella sezione Dettagli progetto, continuare a modificare il progetto nella casella Modifica progetto come descritto di seguito.
1. Per modificare tutte le informazioni sul progetto, fai clic sul menu **Altro** ![Altro menu](assets/qs-more-menu.png) accanto al nome del progetto, quindi fai clic su **Modifica**.

   Oppure

   Da un elenco di progetti, seleziona uno o più progetti, quindi fai clic sull&#39;icona **Modifica** ![Modifica icona](assets/edit-icon.png) nella parte superiore dell&#39;elenco.

   Per ulteriori informazioni sulla modifica di progetti in blocco, vedere la sezione [Modifica progetti in blocco](#edit-projects-in-bulk) in questo articolo.

   Viene visualizzata la casella **Modifica progetto**.

   >[!IMPORTANT]
   >
   >Per visualizzare l’opzione Modifica, è necessario disporre delle autorizzazioni di gestione per il progetto.

   Tutti i campi del progetto sono disponibili nella casella Modifica progetto e sono raggruppati per le aree elencate nel pannello a sinistra.

   >[!NOTE]
   >
   >A seconda della modalità di modifica del modello di layout da parte dell&#39;amministratore di Workfront o del gruppo, le aree nel pannello sinistro della casella Modifica progetto o i campi elencati in tali aree potrebbero essere ridisposti o non essere visualizzati. Per informazioni, vedere [Personalizzare la visualizzazione Dettagli utilizzando un modello di layout](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-details-view-layout-template.md).

1. (Condizionale) Se hai fatto clic sul menu **Altro** e poi su **Modifica**, aggiorna le informazioni in una delle seguenti aree elencate nel pannello sinistro:

   * [Nome progetto](#project-name)
   * [Panoramica](#overview)
   * [Moduli personalizzati](#custom-forms)
   * [Finanza](#finance)
   * [Impostazioni progetto](#project-settings)
   * [Impostazioni attività](#task-settings)
   * [Impostazioni problema](#issue-settings)
   * [Accesso](#access)
   * [Commento](#comment)


   >[!NOTE]
   >
   >A seconda di come l’amministratore di Workfront configura il modello di layout per l’area Dettagli del progetto, le sezioni e i campi nella casella Modifica progetto potrebbero essere diversi nell’ambiente in uso. Per informazioni, vedere [Personalizzare la visualizzazione Dettagli utilizzando un modello di layout](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-details-view-layout-template.md).

### Nome progetto {#project-name}

1. Inizia a modificare il progetto come descritto in precedenza.
1. Fai clic su **Nome progetto** nel pannello a sinistra.

   ![Area del nome del progetto nella casella di modifica del progetto](assets/nwe-project-name-in-edit-project-box-350x125.png)

1. Aggiorna il nome del progetto.

   Non è possibile modificare il nome del progetto quando si modificano progetti in blocco.

### Panoramica {#overview}

1. Inizia a modificare il progetto come descritto in precedenza.
1. Fai clic su **Panoramica** nel pannello a sinistra.

   ![Area panoramica nella casella di modifica del progetto](assets/nwe-overview-in-edit-project-box-350x172.png)

1. Aggiorna le seguenti informazioni sul progetto:

   <table style="table-layout:auto"> 
      <col> 
      <col> 
      <tbody> 
      <tr> 
         <td role="rowheader"><strong>Descrizione</strong> </td> 
         <td> <p>Aggiungi ulteriori informazioni sul progetto.</p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Stato</strong> </td> 
         <td> <p>Select lo stato del progetto. Non puoi contrassegnare un progetto come Completo prima che tutte le attività e i problemi siano stati completati. Per informazioni sugli stati del progetto, vedere <a href="../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/project-statuses.md" class="MCXref xref">Accedere all'elenco degli stati del progetto di sistema</a></p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Priorità</strong> </td> 
         <td> <p> <p>Questo è solo un flag visivo per te che ti consente di assegnare la priorità ai tuoi progetti.</p> <p>A seconda delle Preferenze di progetto selezionate dall'amministratore di Workfront, i nomi delle priorità potrebbero essere diversi. Per ulteriori informazioni sulla modifica delle priorità, vedere <a href="../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/create-customize-priorities.md" class="MCXref xref">Creare e personalizzare le priorità</a></p> </p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>URL</strong> </td> 
         <td> <p>Specifica un collegamento web relativo alle informazioni sul progetto.</p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Tipo di condizione</strong> </td> 
         <td> <p>Select tra i seguenti tipi di condizioni: 
         <ul> 
         <li><strong>Manuale:</strong> il proprietario del progetto imposta manualmente la condizione sul progetto.</li> 
         <li><strong>Stato avanzamento:</strong> Workfront imposta automaticamente la condizione in base allo stato di avanzamento delle attività nel percorso critico. Per ulteriori informazioni sullo stato di avanzamento, vedere <a href="../../../manage-work/tasks/task-information/task-progress-status.md" class="MCXref xref">Panoramica sullo stato di avanzamento dell'attività</a>.</li> 
         </ul><p>L'amministratore di Workfront<span> o un amministratore di gruppo</span> seleziona l'impostazione predefinita per il calcolo della condizione dei progetti per il sistema <span>o il gruppo</span>. Per informazioni sull'impostazione delle impostazioni predefinite del progetto, vedere <a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">Configurare le preferenze del progetto a livello di sistema</a>. </p></p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Condizione</strong> </td> 
         <td> <p> <p>(Visualizza solo dopo aver selezionato <strong>Manuale</strong> per il <strong>Tipo di condizione</strong>): Select a Condizione per indicare l'andamento del progetto. </p> <p>Per informazioni su come impostare automaticamente o manualmente le condizioni del progetto, vedere <a href="../../../manage-work/projects/manage-projects/project-condition-and-condition-type.md" class="MCXref xref">Panoramica sulla condizione e sul tipo di condizione del progetto</a></p> </p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Modalità pianificazione</strong> </td> 
         <td> <p>Specifica se il progetto è programmato dalla data di inizio o dalla data di completamento. Questa selezione determina le date pianificate delle attività del progetto. 
         <ul> 
         <li><strong>Data inizio</strong>: per impostazione predefinita, la prima attività del progetto ha la stessa data di inizio pianificata del progetto. Per informazioni sulla data di inizio pianificata dell'attività, vedere <a href="../../../manage-work/tasks/task-information/task-planned-start-date.md" class="MCXref xref">Panoramica sulla data di inizio pianificata dell'attività</a>. La sequenza temporale del progetto viene calcolata a partire dalla data di inizio e la data di completamento del progetto viene calcolata dal sistema in base alla durata di tutte le attività. </li> 
         <li><strong>Data di completamento</strong>: l'ultima attività del progetto ha la stessa data di completamento pianificata del progetto. La sequenza temporale del progetto viene calcolata a partire dalla data di completamento e la data di inizio del progetto viene calcolata dal sistema, sottraendo la durata di tutte le attività dalla data di completamento del progetto. </li> 
         </ul><p>L'amministratore di Workfront<span> o un amministratore di gruppo</span> seleziona l'impostazione predefinita della modalità di pianificazione per il sistema o il gruppo. Per informazioni sull'impostazione delle impostazioni predefinite del progetto, vedere <a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">Configurare le preferenze del progetto a livello di sistema</a>.</p></p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Data e ora di inizio pianificate</strong> </td> 
         <td> <p> <p>Specifica la data in cui selezioni <strong>Pianifica da data di inizio</strong>. <br></p> <p>Questo campo è di sola lettura quando si seleziona <strong>Pianifica dalla data di completamento</strong>.<br></p> </p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Data e ora di completamento pianificate</strong> </td> 
         <td> <p>Specifica la data in cui selezioni <strong>Pianifica da data di completamento</strong>. </p> <p>Campo di sola lettura quando si seleziona <strong>Pianifica dalla data di inizio</strong>.<br></p> </td> 
      </tr> 
      <tr> 
      <td role="rowheader"><strong>Portfolio</strong></td> 
      <td>Indica un Portfolio a cui appartiene il progetto. È necessario creare un Portfolio prima di visualizzarlo nell'elenco a discesa. Solo i portfolio attivi possono essere associati a un progetto. Per ulteriori informazioni sulla creazione di portfolio, vedere <a href="../../../manage-work/portfolios/create-and-manage-portfolios/create-portfolios.md" class="MCXref xref">Creare un portfolio </a>.
      <p><b>NOTE</b></p>
      <ul>
      <li>Per poter aggiungere o rimuovere un portfolio al progetto, è necessario disporre delle autorizzazioni di gestione.</li>
      <li>Quando la tua organizzazione utilizza sia l’archiviazione legacy di Workfront che l’archiviazione cloud di Adobe, puoi spostare o copiare attività tra progetti che utilizzano lo stesso modello di archiviazione. Puoi anche spostare o copiare attività da un progetto di archiviazione Workfront legacy a un progetto di archiviazione cloud Adobe. Non puoi spostare o copiare attività da un progetto di archiviazione cloud Adobe a un progetto di archiviazione Workfront legacy. Per ulteriori informazioni, vedere <a href="/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability">Portabilità dell'oggetto</a> in <a href="/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md">Differenze nell'archiviazione cloud Adobe</a>.</li>
      <li>Non puoi spostare un progetto di archiviazione legacy in un portfolio o programma di archiviazione cloud Adobe o un progetto di archiviazione cloud Adobe in un portfolio o programma legacy.</li>
      </ul> <p>L'istanza di Workfront potrebbe non disporre di entrambi i tipi di archiviazione dei documenti.</p>
      Per ulteriori informazioni, vedere <a href="/help/quicksilver/manage-work/projects/manage-projects/manage-documents-on-projects.md">Panoramica sulla gestione dei documenti per progetti e oggetti correlati</a>. 
      </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Programma</strong></td> 
         <td> <p>Se hai selezionato un Portfolio per il progetto, specifica un Programma per il progetto. Alcuni portafogli potrebbero non disporre di programmi. È innanzitutto necessario creare un programma prima che venga visualizzato in questo elenco a discesa. Solo i programmi attivi possono essere associati a un progetto. </p> <p>Per ulteriori informazioni sulla creazione di programmi, vedere <a href="../../../manage-work/portfolios/create-and-manage-programs/create-program.md" class="MCXref xref">Creare un programma</a>.</p> 
      <p><b>NOTE</b></p>
      <ul>
      <li>Per poter aggiungere o rimuovere il programma dal progetto, è necessario disporre delle autorizzazioni di gestione.</li>
      <li>Se la tua organizzazione utilizza sia l’archiviazione cloud Workfront che Adobe per i documenti, non puoi associare un progetto di archiviazione Workfront legacy a un programma di archiviazione cloud Adobe. Anche il contrario è vero. L'istanza di Workfront potrebbe non disporre di entrambi i tipi di archiviazione dei documenti. I programmi ereditano il tipo di storage dal portfolio a cui appartengono. </li></ul>

   Per ulteriori informazioni, vedere <a href="/help/quicksilver/manage-work/projects/manage-projects/manage-documents-on-projects.md">Panoramica sulla gestione dei documenti per progetti e oggetti correlati</a>.

   </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Gruppo</strong></td> 
         <td> <p> <p>Specifica il nome del gruppo associato al progetto. </p>Questo è un campo obbligatorio. Non puoi avere un progetto che non è associato a un gruppo. </p> <p>Per assicurarsi di selezionare il gruppo corretto, passare il puntatore del mouse su di esso e fare clic sull'icona delle informazioni <img src="assets/info-icon.png"> visualizzata accanto ad esso. In questo modo viene visualizzata una descrizione del gruppo contenente informazioni sul gruppo stesso, ad esempio la gerarchia dei gruppi al di sopra del gruppo e i relativi amministratori.</p> Per impostazione predefinita, quando viene creato un progetto, viene automaticamente associato uno dei seguenti gruppi, a meno che non si specifichi un gruppo diverso:</p> 
         <ul> 
         <li> <p><span>Quando il progetto viene creato dall'area Progetti, il gruppo predefinito dell'autore del progetto è associato al progetto.</span> </p> <p>Ciò si verifica anche quando il progetto viene creato dalla sezione Progetti di un portfolio o di un programma.</p> </li> 
         <li> <p>Quando il progetto viene creato dalla pagina principale di un gruppo nell’area Configura, tale gruppo viene associato al progetto.</p> </li> 
         </ul> </p> <p> <img src="assets/group-details-widget-350x351.png" style="width: 350;height: 351;"> </p> 
         <p><b>NOTE</b></p>
         <ul>
         <li><p>Se il progetto o le relative attività o problemi sono associati a uno Stato personalizzato a livello di gruppo, la modifica del gruppo del progetto potrebbe causare la modifica dello Stato del progetto, delle attività o dei problemi in modo che corrisponda al nuovo gruppo.</p></li>
         <li><p>Se il progetto o le relative attività o problemi sono già associati a un processo di approvazione a livello di gruppo che utilizza stati personalizzati a livello di gruppo, la modifica del gruppo potrebbe creare un conflitto tra gli stati di approvazione del gruppo precedente e quelli esistenti a livello di sistema.</p>
         <p>Prima di aggiornare il gruppo, è consigliabile rimuovere i processi di approvazione a livello di gruppo sul progetto, le relative attività o i problemi.</p>
         <p>Per informazioni sulla creazione di processi di approvazione a livello di gruppo, vedere <a href="../../../administration-and-setup/manage-groups/work-with-group-objects/create-and-modify-groups-approval-processes.md" class="MCXref xref">Processi di approvazione a livello di gruppo</a>.</p>
         <p>Per informazioni sulla creazione di uno stato personalizzato a livello di gruppo, vedere <a href="../../../administration-and-setup/manage-groups/manage-group-statuses/create-or-edit-a-group-status.md" class="MCXref xref">Creare o modificare lo stato di un gruppo</a></p></li></ul> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Società</strong> </td> 
         <td> <p>Specifica una società associata al progetto. È necessario creare una società prima di associarla a un progetto. Solo le società attive possono essere associate a un progetto. Per informazioni sulla creazione di società, vedere <a href="../../../administration-and-setup/set-up-workfront/organizational-setup/create-and-edit-companies.md" class="MCXref xref">Creare e modificare società</a>.</p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Proprietario progetto</strong> </td> 
         <td> <p>Inizia a digitare il nome di un utente per aggiungerlo al progetto, quindi selezionalo quando viene visualizzato nell’elenco. L’utente viene aggiunto al team del progetto e riceve automaticamente le autorizzazioni di gestione per il progetto. L'utente designato come proprietario del progetto deve essere un utente attivo di Workfront.</p>
         </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Sponsor Progetto</strong> </td> 
         <td> <p>Inizia a digitare il nome di un utente per aggiungerlo al progetto, quindi selezionalo quando viene visualizzato nell’elenco. L’utente viene aggiunto al team del progetto e riceve automaticamente le autorizzazioni di visualizzazione per il progetto. L'utente designato come sponsor del progetto deve essere un utente attivo di Workfront.<br></p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Responsabile risorse</strong> </td> 
         <td> <p> Inizia a digitare i nomi degli utenti per aggiungerli al progetto, quindi selezionali quando vengono visualizzati nell’elenco. Gli utenti vengono aggiunti al team di progetto e ricevono automaticamente le autorizzazioni di gestione per il progetto, oltre ad assegnare risorse alle attività e ai problemi relativi al progetto. Gli utenti mantengono le autorizzazioni di gestione sul progetto anche quando vengono rimossi dal campo Responsabile risorse. È possibile specificare più di un Responsabile risorse.<br></p> </td> 
      </tr>

   <tr> 
         <td role="rowheader"><strong>Iniziatore problema convertito</strong> </td> 
         <td> <p> Per impostazione predefinita, questo campo viene compilato automaticamente con il nome dell’utente che ha creato il problema da cui è stato convertito il progetto. In Workfront è possibile aggiornare questo nome con il nome di qualsiasi altro utente. <br></p> </td> 
      </tr>

   </tbody> 
      </table>

   >[!TIP]
   >
   >Quando aggiorni i campi Proprietario progetto, Sponsor progetto e Responsabile risorse, osserva l’avatar, il Ruolo principale dell’utente o il suo indirizzo e-mail per distinguere gli utenti con nomi identici.
   >
   >Gli utenti devono essere associati ad almeno una mansione per visualizzarla quando vengono aggiunti.
   >
   >Per consentire agli utenti di visualizzare le e-mail degli utenti, nel proprio livello di accesso deve essere abilitata l’impostazione Visualizza informazioni di contatto. Per informazioni, vedere [Concedere l&#39;accesso agli utenti](../../../administration-and-setup/add-users/configure-and-grant-access/grant-access-other-users.md).

1. (Facoltativo) Continua a modificare le sezioni seguenti, a seconda delle informazioni che desideri modificare

   Oppure

   Fai clic su **Salva**.

### Moduli personalizzati {#custom-forms}

A seconda del livello di accesso e dell’autorizzazione sul progetto, esistono i seguenti scenari:

* Se non disponi delle autorizzazioni Modifica modulo personalizzato per il progetto, non puoi modificare i campi in nessuno dei moduli personalizzati allegati. Puoi visualizzare solo i campi nei moduli personalizzati allegati al progetto.
* Se si dispone dell&#39;accesso Visualizzazione (e non Modifica) a una sezione di un modulo personalizzato, non è possibile modificare i campi di tale sezione.
* Se non hai accesso a una sezione in uno dei moduli personalizzati allegati al progetto, la sezione non viene visualizzata nella casella Modifica progetto.

Quando selezioni più di un progetto per modificarli in blocco, esistono i seguenti scenari:

* Se non disponi delle autorizzazioni Modifica modulo personalizzato per almeno uno dei progetti selezionati, non puoi modificare i campi in nessuno dei moduli personalizzati allegati. È possibile visualizzare solo i campi nei moduli personalizzati allegati
* Se si dispone dell&#39;accesso Visualizzazione (e non Modifica) a una sezione di un modulo personalizzato, non è possibile modificare i campi di tale sezione. Puoi visualizzare solo i campi di quella sezione.
* Se non hai accesso a una sezione in uno dei moduli personalizzati allegati ad almeno uno dei progetti, la sezione non viene visualizzata nella casella Modifica progetti.
* Se sono presenti campi obbligatori in uno dei moduli personalizzati allegati a tutti i progetti e si seleziona un campo senza modificarlo effettivamente, è necessario ignorare le modifiche apportate a tale campo o aggiungervi informazioni prima di poter salvare i progetti selezionati. Se non selezioni alcun campo obbligatorio, puoi salvare i progetti selezionati anche se il campo obbligatorio è vuoto.

Per informazioni sull’accesso ai moduli personalizzati, consulta i seguenti articoli:

* [Condividere un modulo personalizzato](../../../administration-and-setup/customize-workfront/create-manage-custom-forms/share-access-to-a-custom-form.md)
* [Organizzare un modulo e visualizzarne l’anteprima](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/organize-a-form.md)

Per modificare le informazioni sui moduli personalizzati durante la modifica di un progetto:

1. Inizia a modificare il progetto come descritto in precedenza.
1. Fai clic su **Forms personalizzato** nel pannello a sinistra.

   ![Moduli personalizzati nella casella Modifica progetto](assets/nwe-custom-forms-in-edit-project-box-350x170.png)

1. Fare clic sulla casella **Aggiungi modulo personalizzato** e selezionare un modulo dall&#39;elenco per allegarlo al progetto. Per impostazione predefinita, i primi 40 moduli vengono visualizzati in ordine alfabetico. Se il modulo non viene visualizzato nell&#39;elenco, iniziare a digitarne il nome e selezionarlo quando viene visualizzato nell&#39;elenco.

   >[!NOTE]
   >
   >Devi creare i moduli personalizzati prima che siano disponibili per la selezione in questo campo. Nell&#39;elenco vengono visualizzati solo i moduli personalizzati attivi. Per ulteriori informazioni sulla creazione di moduli personalizzati, vedere [Creare un modulo personalizzato](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md). Puoi aggiungere fino a dieci moduli personalizzati a un progetto.


1. (Condizionale) Se hai allegato un modulo personalizzato al progetto, modifica tutti i campi del modulo. È necessario specificare tutti i campi obbligatori prima di salvare il progetto.
1. (Facoltativo) Fai clic sull&#39;icona **X** a destra del nome di un modulo personalizzato per rimuoverlo, quindi fai clic su **Rimuovi**.
1. (Facoltativo) Continua a modificare le sezioni seguenti, a seconda delle informazioni che desideri modificare

   Oppure

   Fai clic su **Salva**.

### Finanz {#finance}

A seconda del livello di accesso e dell’autorizzazione sul progetto, esistono i seguenti scenari:

* Se si dispone dell&#39;accesso Visualizzazione dati finanziari e delle autorizzazioni Visualizzazione contabilità generale sul progetto, è possibile visualizzare solo i campi nella sezione Finanza. Non è possibile modificare i campi in questa sezione.
* Se si dispone dell&#39;accesso in Modifica ai dati finanziari e delle autorizzazioni Modifica dati finanziari generali sul progetto, è possibile aggiornare i campi in questa sezione.

Quando selezioni più di un progetto per modificarli in blocco e, esistono i seguenti scenari:

* Se si seleziona almeno un progetto per il quale si dispone delle autorizzazioni Visualizza contabilità generale (anziché Modifica contabilità generale), è possibile visualizzare solo i campi di questa sezione per tutti i progetti selezionati. Non è possibile modificare in blocco i campi nella sezione Finanza.
* Se si seleziona almeno un progetto per il quale non si dispone di autorizzazioni per la contabilità, questa sezione non viene visualizzata.

Per modificare i campi nell&#39;area Finanza:

1. Inizia a modificare il progetto come descritto in precedenza.
1. Fai clic su **Finanza** nel pannello a sinistra.

   ![Area contabilità nella casella di modifica del progetto](assets/edit-project-finance-section.png)

1. Aggiornare le seguenti informazioni finanziarie per il progetto:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr>
      <td><strong>Utilizza tassi di cambio effettivi in base alla data dal sistema</strong></td>
      <td><p>Select questa opzione consente di utilizzare sempre i tassi di cambio effettivi a livello di data del sistema e di impedire le sostituzioni dei tassi di cambio nel progetto.</p><p>Per ulteriori informazioni sui tassi di cambio, vedere <a href="../../../administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md" class="MCXref xref">Impostare i tassi di cambio</a>. </p></td> 
     </tr>
     <tr><td><strong>Data tasso di cambio</strong></td>
     <td><p>Quando si seleziona l'opzione che consente di utilizzare i tassi di cambio validi per la data dal sistema, è necessario selezionare anche una data. Questa data viene utilizzata per definire i tassi di cambio per costi e ricavi pianificati.</p><p>Se, ad esempio, la data del tasso di cambio è il 12 febbraio, Workfront utilizza il tasso di cambio a livello di sistema del 12 febbraio per le conversioni nelle divise di ricavi e costi pianificate, anche quando il lavoro pianificato si verifica in altre date.</p><p>Per costi e ricavi effettivi, viene utilizzato il tasso di cambio per la data di registrazione delle ore.</p></td>
     </tr>
     <tr>
      <td><strong>Mantieni informazioni sulle tariffe di fatturazione del progetto</strong></td>
      <td><p>Quando si abilita questa opzione, tutte le tariffe di fatturazione delle assegnazioni vengono bloccate in modo permanente alla tariffa applicabile più elevata della gerarchia di fatturazione. Questa è una selezione una tantum e non puoi disattivare l’opzione una volta che il progetto ha assegnazioni o ore. Dopo il mantenimento, le tariffe di fatturazione delle assegnazioni non possono essere modificate, modificate o sostituite in alcun punto del progetto.</p></td>
     </tr>
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>Valuta</strong> </td> 
      <td> <p>Specifica la valuta per il progetto, se è diversa da quella predefinita del sistema. Non puoi cambiare la valuta di un progetto se sono già presenti informazioni finanziarie. Questo campo non è visibile se nel sistema è presente solo la valuta predefinita. </p> <p>Per ulteriori informazioni sulla valuta, vedere <a href="../../../administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md" class="MCXref xref">Impostare i tassi di cambio</a>. </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Budget</strong> </td> 
      <td> Specifica un Budget per il progetto. </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Metodo indice prestazioni</strong> </td> 
      <td> <p>Select <b>Basato su Ore</b> o <b>Basato su Costo</b> per indicare se le metriche del Valore Guadagnato del progetto (ad esempio Indice prestazioni costi o Costo effettivo stimato) sono calcolate utilizzando ore o costi. </p> <p>Per ulteriori informazioni sul metodo dell'indice delle prestazioni, vedere <a href="../../../manage-work/projects/project-finances/set-pim.md" class="MCXref xref">Impostare il metodo dell'indice delle prestazioni (PIM)</a>. </p> <p>L'amministratore di Workfront<span> o un amministratore di gruppo</span> seleziona l'impostazione predefinita del metodo di indicizzazione delle prestazioni per il sistema o il gruppo. Per informazioni sull'impostazione delle impostazioni predefinite del progetto, vedere <a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">Configurare le preferenze del progetto a livello di sistema</a>.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Stima al completamento</strong> </td> 
      <td> <p> <p>Specifica come Workfront deve calcolare la stima al completamento (CES). </p>
      Selezionare una delle opzioni seguenti: 
      <ul><li><b>Calcola a livello di progetto</b></li>
      <li><b>Esegui il rollup da attività/sottoattività</b></li> </ul>
      <p>Per ulteriori informazioni sul calcolo della stima al completamento, vedere <a href="../../../manage-work/projects/project-finances/calculate-eac.md" class="MCXref xref">Calcolare la stima al completamento (EAC)</a>.</p> <p>L'amministratore del Workfront o del gruppo seleziona l'impostazione predefinita Stima al completamento per il sistema o il gruppo. Per informazioni sull'impostazione delle impostazioni predefinite del progetto, vedere <a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">Configurare le preferenze del progetto a livello di sistema</a>.</p> </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Vantaggio pianificato</strong> </td> 
      <td> <p>Stimare il beneficio pianificato del progetto. Viene utilizzato nel caso aziendale del progetto e in Portfolio Optimizer. Per ulteriori informazioni sul beneficio pianificato di un progetto, vedere <a href="../../../manage-work/projects/project-finances/project-planned-benefit.md" class="MCXref xref">Panoramica del beneficio pianificato del progetto</a>. Il beneficio pianificato di un progetto viene preso in considerazione quando viene calcolato il valore netto di un progetto. </p> <p>Per ulteriori informazioni, vedere <a href="../../../manage-work/portfolios/portfolio-optimizer/manage-projects-in-portfolio-optimizer.md" class="MCXref xref">Gestione dei progetti in Portfolio Optimizer: article index</a> .<br></p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Vantaggio effettivo</strong> </td> 
      <td> <p>Stimare il beneficio effettivo del progetto. Si tratta di un importo in valuta che rappresenta il vantaggio che l'azienda o il reparto otterrebbe dopo il completamento del progetto. </p> </td> 
     </tr> 
      <tr> 
      <td role="rowheader"><strong>Costo Fisso</strong> </td> 
      <td> <p>Specificare il Costo fisso per il progetto. Questo valore è diverso dal costo manodopera che deriva dalle ore del progetto e dal costo spesa che deriva dall'importo delle spese del progetto. Il Costo Fisso di un progetto viene preso in considerazione nel calcolo del Valore Netto di un progetto e fa parte del Costo Preventivato.<br></p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Reddito Fisso</strong> </td> 
      <td> <p>Specifica il Reddito Fisso per il progetto.<br></p> </td> 
     </tr> 
    </tbody> 
   </table>

1. (Facoltativo) Continua a modificare le sezioni seguenti, a seconda delle informazioni che desideri modificare.

   Oppure

   Fai clic su **Salva**.

### Impostazione progetto {#project-settings}

1. Inizia a modificare il progetto come descritto in precedenza.
1. Fai clic su **Impostazioni progetto** nel pannello a sinistra.

   ![Area delle impostazioni del progetto nella casella di modifica del progetto](assets/nwe-project-settings-in-edit-project-box-350x380.png)

1. Aggiorna le seguenti informazioni:

   <table style="table-layout:auto"> 
      <col> 
      <col> 
      <tbody> 
      <tr> 
      <td role="rowheader"><strong>Percorso milestone</strong> </td> 
       <td> <p>Select un Percorso Milestone per il progetto. Nell'elenco vengono visualizzati solo i percorsi milestone attivi.</p> <p>Per ulteriori informazioni sui percorsi delle milestone, vedere <a href="../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-milestone-path.md" class="MCXref xref">Creare un percorso delle milestone</a>.</p> </td> 
      </tr> 
      <tr> 
      <td role="rowheader"><strong>Modalità di completamento</strong> </td> 
      <td> <p>Controlla il modo in cui il progetto viene contrassegnato come Completato. Selezionare una delle opzioni seguenti: 
       <ul> 
       <li><p><strong>Automatico</strong>: il progetto viene contrassegnato come Completato al completamento di tutte le attività e i problemi.</p><p>Lo stato del progetto viene automaticamente modificato in Completo solo quando lo stato del progetto è Corrente al completamento delle attività. </p></li> 
       <li><strong>Manuale</strong>: è necessario selezionare manualmente lo stato Completato per il progetto, quando tutte le attività e i problemi sono stati completati.</li> 
       </ul></p> </td> 
       </tr> 
       <tr> 
       <td role="rowheader"><strong>Modalità di completamento riepilogo</strong></td> 
       <td> <p>Controlla la modalità di contrassegnazione delle attività padre come Completate. Selezionare una delle opzioni seguenti: 
       <ul> 
       <li><strong>Automatico</strong>: le attività padre sono contrassegnate come completate e aggiornano automaticamente la percentuale di completamento, mentre le attività figlio vengono completate e la percentuale di completamento degli elementi figlio viene aggiornata. </li> 
       <li><strong>Manuale</strong>: è necessario aggiornare manualmente la percentuale di completamento e lo stato delle attività padre, indipendentemente dalle modifiche apportate alle attività figlio. Ciò consente di contrassegnare un'attività padre completata anche quando le sottoattività sono incomplete. </li> 
       </ul></p> </td> 
       </tr> 
       <tr> 
       <td role="rowheader"><strong>Tipo di aggiornamento</strong></td> 
       <td> <p>Controlla quando le modifiche apportate alla sequenza temporale del progetto vengono salvate nel progetto o nelle attività padre. Ad esempio, le seguenti modifiche al progetto attivano un aggiornamento della timeline del progetto: 
       <ul> 
       <li>Aggiornare le date delle attività</li> 
       <li>Modificare le relazioni dei predecessori delle attività</li> 
       <li><p>Consente di modificare le relazioni padre-figlio, aggiungendo o rimuovendo assegnazioni e modificando il vincolo attività o il tipo di durata.</p><p>Quando le attività vengono aggiornate, gli oggetti padre (attività padre o progetto) vengono aggiornati all'ora indicata dal Tipo di aggiornamento. </p><p>Se gli oggetti padre non vengono aggiornati immediatamente dopo la modifica quando si seleziona "Automatico e in modifica" o "Modifica solo" Tipo di aggiornamento, aggiornare la pagina</p><p>Selezionare una delle opzioni seguenti: </p><p>- <strong>Automatico e Alla modifica</strong> (impostazione predefinita): la sequenza temporale del progetto viene aggiornata ogni volta che si verifica una modifica nel progetto o in un altro progetto da cui dipende il progetto (Alla modifica). Anche la timeline del progetto viene aggiornata ogni notte (Automatico).</p><p>Si tratta dell’impostazione consigliata per questo campo, in quanto garantisce che il progetto sia sempre aggiornato.</p><p>Quando si esegue un'azione su un'attività o un progetto che attiva un ricalcolo della sequenza temporale, tutte le date disponibili vengono visualizzate immediatamente, consentendo di continuare a lavorare. Nei progetti con più di 100 attività, le date che richiedono calcoli più lunghi vengono visualizzate brevemente come punto interrogativo (tra 1 e 5 secondi o fino a un minuto per i progetti di grandi dimensioni). Questo indica che il ricalcolo non è ancora terminato e che le date sono soggette a modifiche.</p><p>- <strong>Solo modifica</strong>: la sequenza temporale del progetto viene aggiornata ogni volta che si verifica una modifica nel progetto o in un altro progetto da cui dipende il progetto. È possibile selezionare questa opzione se le modifiche si verificano raramente nel progetto o in altri progetti da cui dipende la sequenza temporale.</p><p>- <strong>Solo automatico</strong>: la sequenza temporale del progetto viene aggiornata ogni notte; la sequenza temporale non viene aggiornata immediatamente dopo le modifiche apportate.</p><p>È possibile selezionare questa opzione se si verificano molte modifiche ogni giorno nel progetto o in altri progetti da cui dipende la sequenza temporale. Tuttavia, tieni presente che hai scelto questa impostazione, in quanto il progetto non verrà aggiornato contemporaneamente alle modifiche apportate.</p><p>- <strong>Solo manuale</strong>: la sequenza temporale del progetto viene aggiornata solo quando si seleziona l'opzione Ricalcola sequenza temporale. Per ulteriori informazioni sul ricalcolo manuale della sequenza temporale del progetto, vedere <a href="../../../manage-work/projects/manage-projects/recalculate-project-timeline.md" class="MCXref xref">Ricalcolare le sequenze temporali del progetto</a>. </p><p>È possibile selezionare questa opzione se si apportano contemporaneamente molte modifiche al progetto e si desidera che il ricalcolo della sequenza temporale venga eseguito dopo che tutte le modifiche sono state apportate (anziché dopo ogni singola modifica).</p></li> 
       </ul></p> </td> 
       </tr> 
       <tr> 
       <td role="rowheader"><strong>Pianificazione</strong> </td> 
       <td> <p>Select una pianificazione per il progetto. Questa deve essere la stessa pianificazione assegnata alla maggior parte delle persone che lavorano sul progetto. È necessario creare una pianificazione prima di assegnarla a un progetto o a un utente. Se nel sistema non sono state create programmazioni personalizzate, viene selezionata la Programmazione predefinita.</p> <p>Per ulteriori informazioni sulla creazione di pianificazioni, vedere <a href="../../../administration-and-setup/set-up-workfront/configure-timesheets-schedules/create-schedules.md" class="MCXref xref">Creare una pianificazione</a>. </p> </td> 
       </tr> 
       <tr> 
       <td role="rowheader"><strong>Indisponibilità utente</strong> </td> 
       <td> <p>Determina se l'indisponibilità dell'assegnatario principale di un'attività determina l'adeguamento delle date pianificate dell'attività nel progetto. </p><p>L'amministratore di Workfront<span> o un amministratore di gruppo</span> seleziona l'impostazione predefinita per il sistema <span>o il gruppo</span>. Per informazioni sull'impostazione delle impostazioni predefinite del progetto, vedere <a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">Configurare le preferenze del progetto a livello di sistema</a>. </p><p>Select dalle opzioni seguenti:<br>- <strong>Considerare l'indisponibilità dell'utente nelle durate dell'attività</strong>: quando si seleziona questa opzione, le date pianificate delle attività vengono modificate in base all'indisponibilità dell'assegnatario principale dell'attività, se l'indisponibilità si verifica durante la durata dell'attività. </p><p>Ad esempio, se un'attività con un vincolo Il più presto possibile è programmata per iniziare il 1° giugno e completare il 3 giugno e l'assegnatario principale ha il 2 giugno contrassegnato per l'indisponibilità, quando questa selezione è abilitata le date pianificate per l'attività sono dal 1° giugno al 4 giugno. A seconda del vincolo attività, esistono i seguenti scenari: </p> 
       <ul> 
       <li>Per i vincoli delle attività relativi alla pianificazione da una data di inizio (il più presto possibile, il più presto possibile, il prima ora disponibile, l'inizio non prima del, l'inizio non più tardi del, deve iniziare il), la data di inizio pianificata non cambia, ma la data di completamento pianificata cambia.</li> 
       <li>Per i vincoli dei task relativi alla pianificazione da una data di completamento (il più tardi possibile, l'ultima ora disponibile, il più presto possibile, il più tardi possibile, il più tardi possibile, il più tardi possibile, la data di completamento pianificata non cambia, ma la data di inizio pianificata cambia.</li> 
       <li>Per le attività con un vincolo di Date fisse, non vengono modificate né l'Inizio pianificato né la Data di completamento. </li> 
       </ul><p>La durata dell'attività non cambia quando si seleziona questa impostazione. Solo le date pianificate cambiano, a seconda del Vincolo attività. Per informazioni sul vincolo attività, vedere <a href="../../../manage-work/tasks/task-constraints/task-constraint-overview.md" class="MCXref xref">Panoramica sul vincolo attività</a>. </p><p>- <strong>Ignora indisponibilità dell'utente durante l'attività</strong>: quando si seleziona questa opzione, le date pianificate delle attività nel progetto rimangono invariate rispetto alla pianificazione originale anche se l'assegnatario principale dell'attività presenta un'indisponibilità durante la durata dell'attività. </p><p>Quando selezioni le opzioni per questa impostazione, tieni presente quanto segue:</p> 
       <ul> 
       <li><p>L’opzione predefinita per questa impostazione per un nuovo progetto è la stessa della preferenza di progetto a livello di sistema. </p><p>Per informazioni sulle preferenze del progetto a livello di sistema, consulta <a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">Configurare le preferenze del progetto a livello di sistema</a>. </p></li> 
       <li>Quando alleghi un modello a un progetto esistente, l’impostazione sul progetto viene aggiornata in modo da corrispondere a quella del modello. </li> 
       <li><p>Workfront determina le date delle attività pianificate da modificare in base al valore di Vincolo attività dell'attività. A seconda di quale sia, l’inizio pianificato o la data di completamento pianificata, o entrambi, potrebbero essere interessati, o potrebbero anche rimanere gli stessi. Ad esempio, se un'attività ha un vincolo di date fisse, le date non vengono modificate quando l'assegnatario principale presenta un'indisponibilità, anche quando è selezionato <strong>Considera l'indisponibilità dell'utente durante l'attività</strong>. </p></li> 
       </ul></td> 
      </tr> 
      <tr> 
       <td role="rowheader"><strong>Modalità livellamento risorse</strong> </td> 
       <td> <p> <p>Selezionare una delle opzioni seguenti:</p> <p>- <strong>Manuale</strong>: è necessario livellare manualmente le risorse (impostazione predefinita)</p> <p>- <strong>Automatico</strong>: Workfront livella le risorse.</p> <p>Per ulteriori informazioni sul livellamento delle risorse, vedere <a href="../../../manage-work/gantt-chart/use-the-gantt-chart/level-resources-in-gantt.md" class="MCXref xref">Livellare le risorse nel Diagramma di Gantt </a>.</p> </p> </td> 
      </tr> 
      <tr> 
       <td role="rowheader"><strong>Rischio</strong> </td> 
       <td> <p> <p>Definire il livello di rischio del progetto. Il rischio è solo un indicatore di quanto un progetto possa essere rischioso. Puoi assegnare la priorità all’esecuzione dei progetti in base al livello di rischio.</p> <p> <p>Valuta di scegliere tra i seguenti livelli di rischio:</p> <p>- Molto bassa</p> <p>- Bassa</p> <p>- MEDIUM</p> <p>- Alta</p> <p>- Molto alta</p> <p>I livelli di rischio indicati non possono essere personalizzati.</p> <p>Questi non sono correlati ai potenziali rischi che potrebbero verificarsi durante il ciclo di vita di un progetto e che è necessario registrare nella scheda Rischi del progetto o nel Business Case. Per informazioni sui potenziali rischi del progetto, vedere <a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/edit-create-risk-types.md" class="MCXref xref">Modifica e crea tipi di rischio</a>. </p> </p> </p> </td> 
      </tr> 
      <tr> 
       <td role="rowheader"><strong>Gruppi di risorse</strong> </td> 
       <td> <p> <p>Specifica i gruppi di risorse associati al progetto. I Pool di Risorse sono insiemi di utenti necessari contemporaneamente per il completamento di un progetto e che consentono la pianificazione del progetto nella Programmazione delle risorse. Per ulteriori informazioni sui gruppi di risorse, vedere <a href="../../../resource-mgmt/resource-planning/resource-pools/work-with-resource-pools.md" class="MCXref xref"> Panoramica sui gruppi di risorse </a>. </p> <p>Quando si modificano i progetti in blocco, in questo campo vengono visualizzati solo i Pool di Risorse comuni a tutti i progetti selezionati. Se i progetti selezionati non hanno gruppi di risorse condivisi, questo campo sarà vuoto. I gruppi di risorse specificati in questo campo sovrascriveranno i singoli gruppi di risorse dei progetti.</p> </p> </td> 
      </tr> 
      <tr> 
       <td role="rowheader"> <strong>Consenti tariffe di fatturazione a livello aziendale per sostituire le tariffe di fatturazione a livello di progetto</strong></td> 
       <td>Select: questa opzione consente alle tariffe di fatturazione a livello aziendale di sostituire le tariffe dei ruoli storiche a meno che non siano contrassegnate come fatturate. L’abilitazione di questa opzione sostituisce le tariffe storiche per i ruoli a meno che non siano contrassegnate come fatturate. <br>Per ulteriori informazioni, vedere <a href="../../../manage-work/projects/project-finances/override-project-level-with-company-level-billing-rates.md" class="MCXref xref">Sostituire le tariffe di fatturazione a livello di progetto con le tariffe di fatturazione a livello di società</a>.</td> 
      </tr> 
      <tr> 
       <td role="rowheader"><strong>Richiede l'approvazione del tempo per questo progetto</strong></td> 
       <td> <p> Select questa opzione richiede al proprietario del progetto di approvare l’ora registrata sul progetto. Se si utilizzano le Fatturazioni e si seleziona questa opzione, solo le ore approvate nel progetto vengono visualizzate come ore fatturabili disponibili per le Fatturazioni. L'approvazione del tempo sul progetto è indipendente dall'approvazione delle schede orario. </p> <p>Per ulteriori informazioni sulla richiesta di approvazione del tempo per un progetto, vedere <a href="../../../manage-work/projects/manage-projects/require-time-approval-for-projects.md" class="MCXref xref">Richiedere l'approvazione del tempo per un progetto</a>.</p> </td> 
      </tr> 
      <tr> 
       <td role="rowheader"><strong>Filtra tipi di lavoro</strong> e</span> <strong>tipi di lavoro</strong></td> 
       <td> <p> <p>Selezionare una delle opzioni seguenti:</p> 
       <ul> 
       <li> <p>Select <strong>No</strong> per rendere disponibili nel progetto tutti i tipi di lavoro specifici del progetto. Questa è la selezione predefinita.</p> <p>Oppure</p> </li> 
       <li>Select <strong>Sì</strong> per rendere disponibile nel progetto solo un sottoinsieme dei tipi di lavoro specifici del progetto, quindi selezionare i tipi di lavoro che si desidera rendere disponibili nel campo <b>Tipi di lavoro</b>.</li> 
       <p><b>SUGGERIMENTO</b></p>
       <p>Il campo <b>Tipi di lavoro</b> non è modificabile quando si seleziona <b>No</b>.</p> 
       <p>Se selezioni questa opzione, solo i tipi di ore selezionati saranno disponibili per la selezione durante la registrazione delle ore sul progetto (o sulle attività e sui problemi all’interno del progetto). È necessario selezionare almeno un tipo di ora; se si seleziona questa opzione e non si seleziona alcun tipo di ora, tutti i tipi di ora verranno resi disponibili sul progetto.</p> </ul>

   <p>Per consentire all'utente di visualizzare le opzioni relative al tipo di ora nel progetto, è necessario selezionare lo stesso tipo di ora a livello di singolo utente. Per ulteriori informazioni sulla definizione dei tipi di lavoro a livello utente, vedere <a href="../../../timesheets/create-and-manage-timesheets/log-time.md" class="MCXref xref">Tempo di registrazione</a>. </p> </p> </td> 
      </tr> 
      <tr data-mc-conditions=""> 
       <td role="rowheader"><strong>Avviso di Promemoria</strong> </td> 
       <td> <p> <p>Select la notifica di promemoria da associare al progetto. Devi configurare gli Avvisi di Promemoria per i progetti per questo campo da visualizzare durante la modifica di un progetto. Per ulteriori informazioni sulla configurazione delle notifiche di promemoria, vedere <a href="../../../administration-and-setup/manage-workfront/emails/set-up-reminder-notifications.md"><a href="../../../administration-and-setup/manage-workfront/emails/set-up-reminder-notifications.md" class="MCXref xref">Configurare le notifiche di promemoria</a> .</a></p> </p> </td> 
      </tr> 
      <tr data-mc-conditions=""> 
       <td role="rowheader"><strong>Processo di approvazione</strong></td> 
       <td> <p>Select il processo di approvazione da associare al progetto. Prima di poter associare i processi ai progetti, l'amministratore di Workfront deve definirli a livello di sistema. <span>Un utente con accesso amministrativo ai processi di approvazione può inoltre creare processi di approvazione specifici per il gruppo.</span> Per ulteriori informazioni sulla creazione dei processi di approvazione, vedere <a href="../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md" class="MCXref xref">Creare un processo di approvazione per gli elementi di lavoro</a>.</p> <p>Quando aggiungi processi di approvazione, tieni presente quanto segue: </p> 
       <ul> 
       <li>Nell'elenco vengono visualizzati solo i processi di approvazione attivi. </li> 
       <li> <p>I processi di approvazione a livello di sistema e di gruppo vengono visualizzati nell’elenco. Un processo di approvazione associato a un gruppo diverso da quello del progetto non viene visualizzato nell’elenco.</p> <p>Se il gruppo associato al progetto cambia, il processo di approvazione specifico del gruppo diventa un processo di approvazione a utente singolo. Per ulteriori informazioni su come le modifiche al gruppo del progetto o le modifiche al processo di approvazione influiscono sulle impostazioni di approvazione, vedere <a href="../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/how-changes-affect-group-approvals.md" class="MCXref xref">Come le modifiche al gruppo e al processo di approvazione influiscono sui processi di approvazione assegnati</a>. </p> </li> <!--(NOTE: this bullet stays here although the sections it might appear in are QS only, so we can use the snippet for both Qs and classic)-->
       <p>Quando si modificano progetti in blocco, esistono i seguenti scenari:</p> 
       <ul> 
       <li> <p>Quando selezioni progetti dallo stesso gruppo, in questo campo vengono visualizzati sia i processi di approvazione a livello di sistema che quelli a livello di gruppo.</p> </li> 
       <li> <p>Quando si selezionano progetti da gruppi diversi, in questo campo vengono visualizzati solo i processi di approvazione a livello di sistema.</p> </li> 
       <li> <p>Quando a uno dei progetti è associato un processo di approvazione a utente singolo, questo viene sostituito dal processo di approvazione a livello di sistema o di gruppo selezionato. </p> </li> 
      </ul> </td> 
      </tr> 
      <tr> 
      </tr> 
      </tbody> 
      </table>

1. (Facoltativo) Continua a modificare le sezioni seguenti, a seconda delle informazioni che desideri modificare.

   Oppure

   Fai clic su **Salva**.

### Impostazioni attività {#task-settings}

È possibile definire le impostazioni predefinite che verranno associate a tutte le nuove attività quando vengono aggiunte al progetto.

Per informazioni sull&#39;effetto di queste impostazioni sulla creazione di nuove attività, vedere la sezione [Impostazioni predefinite attività durante l&#39;aggiunta di attività a un progetto](../../../manage-work/tasks/create-tasks/create-tasks-overview.md#understa) nell&#39;articolo [Panoramica sulla creazione di attività](../../../manage-work/tasks/create-tasks/create-tasks-overview.md).

1. Inizia a modificare il progetto come descritto in precedenza.
1. Fai clic su **Impostazioni attività** nel pannello a sinistra.

   ![Impostazioni attività nella casella Modifica progetto](assets/nwe-task-settings-in-edit-project-box-350x211.png)

1. Nella casella **Processo di approvazione predefinito attività** selezionare il processo di approvazione attività che si desidera associare a tutte le nuove attività quando si aggiungono al progetto.

   L&#39;amministratore di Workfront (o un utente con accesso amministrativo ai processi di approvazione) deve creare un processo di approvazione a livello di sistema o di gruppo per un&#39;attività prima di associarla a un progetto. Nell&#39;elenco vengono visualizzati solo i processi di approvazione attivi. Per informazioni sulla creazione di processi di approvazione, vedere [Creare un processo di approvazione per gli elementi di lavoro](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md). Per informazioni su come le modifiche al gruppo del progetto o le modifiche al processo di approvazione influiscono sulle impostazioni di approvazione, vedere [Come le modifiche al gruppo e al processo di approvazione influiscono sui processi di approvazione assegnati](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/how-changes-affect-group-approvals.md).

   Quando si modificano progetti in blocco, esistono i seguenti scenari:

   * Quando si selezionano più progetti dallo stesso gruppo, in questo campo vengono visualizzati sia i processi di approvazione delle attività a livello di sistema che quelli specifici del gruppo.
   * Quando si selezionano più progetti da gruppi diversi, in questo campo vengono visualizzati solo i processi di approvazione delle attività a livello di sistema.

1. Nella casella **Forms personalizzato predefinito attività** selezionare il modulo o i moduli personalizzati che si desidera associare a tutte le nuove attività quando vengono aggiunti al progetto. Devi creare i moduli personalizzati prima che siano disponibili per la selezione in questo campo. Nell’elenco vengono visualizzati solo i moduli personalizzati attivi. Per ulteriori informazioni sulla creazione di moduli personalizzati, vedere [Creare un modulo personalizzato](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md). È possibile associare fino a dieci moduli personalizzati a un&#39;attività.
1. (Facoltativo) Select **Utilizza Impegno di lavoro per calcolare automaticamente le ore pianificate dell&#39;attività** se desideri abilitare la gestione dell&#39;impegno dell&#39;attività utilizzando Impegno di lavoro invece delle Ore pianificate.

   ![Impegno di lavoro nella casella Modifica progetto](assets/nwe-work-effort-on-projects-350x182.png)

1. (Condizionale e facoltativo) Se è stata selezionata l&#39;opzione Usa impegno di lavoro per calcolare automaticamente le ore pianificate per l&#39;attività, fare clic sul menu a discesa per ogni livello di impegno e selezionare una percentuale per ogni livello. I seguenti valori percentuali sono valori predefiniti:

   | Dimensione | Percentuale |
   |---|---|
   | Piccola | 25% |
   | Canale | 50% |
   | Grande | 75% |

   >[!TIP]
   >
   >Quando il tipo di aggiornamento del progetto è impostato su Automatico e si seleziona questa impostazione, le ore pianificate delle attività vengono aggiornate in base alla durata dell&#39;attività e alla percentuale di impegno di lavoro, se impostate su zero. Per ulteriori informazioni sull&#39;utilizzo di Impegno di lavoro per pianificare l&#39;impegno per un&#39;attività, vedere [Panoramica impegno di lavoro](../../../manage-work/tasks/task-information/work-effort.md).

1. (Facoltativo) Continua a modificare le sezioni seguenti, a seconda delle informazioni che desideri modificare.

   Oppure

   Fai clic su **Salva**.

### Impostazioni problema {#issue-settings}

1. Inizia a modificare il progetto come descritto in precedenza.
1. Fai clic su **Impostazioni problema** nel pannello a sinistra.

   ![Impostazioni problema nella casella Modifica progetto](assets/nwe-issue-settings-in-edit-project-box-350x306.png)

1. (Facoltativo) Deseleziona l&#39;opzione **Consenti agli utenti di aggiungere problemi in linea**. È selezionata per impostazione predefinita.

   Quando si deseleziona questa opzione, gli utenti non possono aggiungere problemi in linea al progetto o alle attività nella sezione Problemi.

   >[!TIP]
   >
   >Deselezionare questa opzione se si desidera imporre agli utenti di completare i campi dei nuovi problemi o i moduli personalizzati associati ai nuovi problemi. Consentendo agli utenti di inserire i problemi in linea, è possibile ignorare i campi Nuovo problema e i moduli personalizzati durante la creazione dei problemi. Per informazioni sull&#39;impostazione di campi e moduli personalizzati per i nuovi problemi, vedere [Creare una coda di richieste](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md).

   Quando si deseleziona questa opzione, gli utenti con autorizzazioni per aggiungere problemi al progetto o alle attività possono farlo nei seguenti modi:

   * Fai clic su Nuovo problema nella parte superiore dell’elenco dei problemi nella sezione Problemi del progetto o delle attività.
   * Quando il progetto è configurato come coda di richieste, è possibile immettere una nuova richiesta nell’area Richieste.

   >[!NOTE]
   >
   >Quando si modificano progetti in blocco, questa impostazione è abilitata se almeno un progetto ne ha attivato uno e se è disabilitata se tutti i progetti selezionati lo hanno disabilitato.

   <!--drafted for bulk edit projects: the statement above needs to be corrected when the new UI for bulk edit projects is updated; not sure if we'll need to describe this at all or we can cover this in  a "Considerations" mini section inside the Editing in bulk section below- ??? -->

1. (Facoltativo) Continua a modificare le sezioni seguenti, a seconda delle informazioni che desideri modificare.

   Oppure

   Fai clic su **Salva**.

### Accesso {#access}

Puoi definire le autorizzazioni che gli utenti ricevono per il progetto, nonché le attività e i problemi nel progetto quando interagiscono con uno di questi tipi di oggetto.

>[!IMPORTANT]
>
>La modifica delle autorizzazioni per il progetto, le attività e i problemi stabilisce come vengono concesse le autorizzazioni quando gli utenti interagiscono con questi tipi di oggetto dopo la modifica dell’accesso.
>
>La modifica di questa configurazione non modifica retroattivamente le autorizzazioni degli utenti per questi tipi di oggetto, per gli elementi a cui gli utenti sono già stati assegnati o inclusi.


1. Inizia a modificare il progetto come descritto in precedenza.
1. Fai clic su **Accesso** nel pannello a sinistra.

   ![Area di accesso nella casella di modifica del progetto](assets/nwe-access-in-edit-project-box-350x262.png)

1. Specifica le seguenti informazioni di **Access** per il progetto:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>Quando a un utente viene assegnata un'attività</strong></td> 
      <td><p>Select da <strong>Visualizza</strong>, <strong>Contribuisci,</strong> o <strong>Gestisci</strong> l'accesso a un'attività. L’utente assegnato a un’attività ottiene automaticamente questo accesso all’attività.</p></td> 
     </tr> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>Concedi anche l’accesso al progetto</strong></td> 
      <td><p>Select da <strong>Visualizza</strong>, <strong>Contribuisci</strong> o <strong>Gestisci</strong> accesso al progetto. Anche all’utente assegnato a un’attività viene automaticamente concesso questo accesso al progetto.<br></p></td> 
     </tr> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>Quando a un utente viene assegnato un problema</strong></td> 
      <td><p>Accesso a Select da <strong>View</strong>, <strong>Contribute,</strong> o <strong>Manage</strong> per risolvere un problema. L’utente assegnato a un problema ottiene automaticamente questo accesso al problema. Per ulteriori informazioni, vedere <a href="../../../workfront-basics/grant-and-request-access-to-objects/share-an-issue.md" class="MCXref xref">Condividere un problema </a>.<br></p></td> 
     </tr> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>Concedi anche l’accesso al progetto</strong></td> 
      <td><p>Select da <strong>Visualizza</strong>, <strong>Contribuisci</strong> o <strong>Gestisci</strong> accesso al progetto. Anche l’utente assegnato a un problema dispone automaticamente di questo accesso al progetto.<br></p></td> 
     </tr> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>Quando un utente invia una richiesta: concedi l’accesso</strong></td> 
      <td><p>Accesso Select da <strong>Visualizza</strong>, <strong>Contribuisci</strong> o <strong>Gestisci</strong> alla richiesta. Quando il progetto è anche una coda di richieste e un utente invia una richiesta al progetto, gli viene concesso l’accesso alla richiesta inviata. Per informazioni sulla configurazione di un progetto come coda richieste, vedere <a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">Creare una coda richieste</a>.<br></p></td> 
     </tr> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>Le persone della stessa società erediteranno le stesse autorizzazioni per tutte le richieste.</strong></td> 
      <td><p>Select questo campo se desideri che le persone della stessa azienda abbiano lo stesso accesso a tutte le richieste sul progetto, che le abbiano inviate o meno.<br></p></td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Quando a un utente viene dato l’accesso a questo progetto: indica il livello di accesso predefinito per ...</strong></td> 
      <td><p>Select le opzioni di accesso che desideri che gli utenti abbiano sul progetto, se il progetto è condiviso con loro. Select indica le opzioni specifiche per il loro accesso se sono designati come <strong>Visualizzatori</strong>, <strong>Collaboratori</strong> o <strong>Manager</strong> durante la condivisione del progetto con loro. </p><p>L'accesso <strong>Elimina</strong> nel livello di autorizzazione <strong>Gestisci</strong> determina se gli utenti possono eliminare il progetto stesso. Gli utenti con l'accesso <strong>Gestione</strong> al progetto possono eliminare le attività e i problemi all'interno del progetto indipendentemente dal fatto che questa opzione sia selezionata o meno, se dispongono delle autorizzazioni <strong>Gestione</strong> per le attività e i problemi. </p></td> 
     </tr> 
    </tbody> 
   </table>

1. Fai clic su **Salva**.


### Commento

1. Inizia a modificare il progetto come descritto in precedenza.
1. Fai clic su **Commento** nel pannello a sinistra.

   ![project-comment-in-edit-project-box](assets/project-comment-in-edit-project-box.png)

1. Aggiungi un commento nello spazio fornito. Workfront aggiunge il commento nell’area Aggiornamenti del progetto. Per ulteriori informazioni sull&#39;aggiornamento del lavoro, vedere [Aggiorna lavoro](/help/quicksilver/workfront-basics/updating-work-items-and-viewing-updates/update-work.md).
1. Fai clic su **Salva**.


## Modificare un progetto nell’intestazione del progetto (limitato)

Puoi modificare una quantità limitata di informazioni nell’intestazione del progetto.

L’amministratore di sistema o di gruppo può personalizzare i campi visualizzati nell’intestazione del progetto.

![Intestazione progetto](assets/project-header-350x18.png)

Per impostazione predefinita, i campi seguenti sono inclusi nell’intestazione del progetto.

* Nome progetto
* Percentuale completato
* Proprietario progetto
* Data e ora di completamento pianificate

  >[!NOTE]
  >
  >È possibile modificare questo campo solo quando il progetto è programmato dalla data di completamento. Quando il progetto viene programmato dalla data di inizio, Workfront calcola la data e l&#39;ora di completamento pianificate in base alla durata delle attività.

* Condizione

  >[!NOTE]
  >
  >È possibile modificare questo campo solo se il tipo di condizione del progetto è Manuale. Quando Tipo di condizione è impostato su Stato di avanzamento, Workfront calcola la condizione in base all’avanzamento delle attività. Per informazioni, vedere [Panoramica sulla condizione e sul tipo di condizione del progetto](../../../manage-work/projects/manage-projects/project-condition-and-condition-type.md).

* Stato
* Prendere decisioni di approvazione se si è impostati come approvatore in un processo di approvazione corrente

## Modifica progetti in blocco

Puoi modificare i progetti in blocco e aggiornare le informazioni per tutti i progetti selezionati contemporaneamente.

Quando modifichi progetti in blocco, tieni presente quanto segue:

* Le informazioni che si stanno modificando in tutti i progetti selezionati sovrascrivono quelle esistenti nei singoli progetti, ad eccezione del campo Responsabile risorse.

  L’aggiunta di un nuovo Responsabile risorse quando si modificano progetti in blocco aggiunge tale Responsabile a tutti i progetti selezionati. Se ai progetti selezionati sono associati altri responsabili delle risorse, questi rimangono nei progetti oltre a quello aggiunto tramite la modifica in blocco.

* Quando si selezionano progetti che hanno valori diversi per lo stesso campo, nel campo viene visualizzato un indicatore &quot;Più valori&quot; nella casella Modifica progetti. I campi costituiti da caselle di controllo, pulsanti di scelta e interruttori mostrano l’indicatore “Valori multipli” accanto.

  ![Indicatore di più valori per le date nella casella di modifica in blocco dei progetti](assets/multiple-values-indicator-dates-bulk-edit-projects.png)

* Oltre all’indicatore &quot;Più valori&quot;, quando le opzioni scelte sono diverse in almeno uno dei progetti selezionati, i campi con più opzioni vengono visualizzati in uno dei seguenti modi:

  * I campi della casella di controllo hanno una riga invece di una casella di controllo per l’opzione selezionata per alcuni ma non per tutti i progetti selezionati.

    ![Caselle di controllo Indicatore di più valori nella casella Modifica in blocco progetti](assets/multiple-values-indicator-check-boxes-bulk-edit-projects.png)

  * I campi di tipo Toggle vengono visualizzati in grigio, con l’opzione al centro attivata per alcuni ma non per tutti i progetti selezionati.

  ![Più valori evidenziati nei progetti di modifica in blocco](assets/multiple-values-highlighted-bulk-edit-projects.png)

  * Nei campi del tipo pulsante di opzione che presentano alcune opzioni selezionate ma non tutte, tutti i pulsanti di scelta vengono visualizzati come vuoti.

    ![Pulsanti di scelta di più valori per modificare in blocco la casella del progetto](assets/multiple-values-indicator-radio-buttons-bulk-edit-projects.png)

* Quando aggiorni un’opzione in un campo con più opzioni (ad esempio un campo che viene visualizzato come un insieme di interruttori o caselle di controllo), tutte le altre opzioni devono corrispondere tra i progetti selezionati.

  >[!IMPORTANT]
  >
  >Ad esempio, potresti avere un campo casella di controllo con tre caselle di controllo (Opzione1, Opzione 2 e Opzione 3) e l’Opzione 1 è deselezionata per tutti i progetti e le Opzioni 2 e 3 sono selezionate per alcuni progetti e deselezionate per altri progetti selezionati. Se si desidera selezionare l&#39;opzione 1 per tutti i progetti, prima di salvare le modifiche è necessario far corrispondere le opzioni 2 e 3 per tutti i progetti selezionati. È quindi necessario selezionarli o deselezionarli in modo che corrispondano a tutti i progetti selezionati. Se non si modifica alcuna opzione, è possibile salvare il campo così come è e i progetti mantengono la selezione corrente per tutte le opzioni.

* Quando si selezionano più progetti che appartengono a gruppi diversi, gli stati visualizzati nel campo Stato sono stati a livello di sistema e non a livello di gruppo.

* Quando si selezionano più progetti che hanno diversi tipi di archiviazione dei documenti e si desidera aggiornare Portfolio o il programma per i progetti selezionati, non è possibile associare un progetto di archiviazione Workfront legacy a un portfolio di archiviazione cloud Adobe. Anche il contrario è vero. In questo caso, assicurarsi di selezionare solo i progetti che hanno tipi di archiviazione simili alla volta.

  L&#39;istanza di Workfront potrebbe non disporre di entrambi i tipi di archiviazione dei documenti.

Per modificare i progetti in blocco:

{{step1-to-projects}}

1. Select diversi progetti nell&#39;elenco.
1. Fai clic sull&#39;icona **Modifica** ![Modifica](assets/edit-icon.png) nella parte superiore dell&#39;elenco.
Viene visualizzata la finestra di dialogo **Modifica progetti**.

   ![Modifica progetti in modalità collettiva](assets/edit-projects-in-bulk-modal-unshimmed.png)

A seconda della modalità di modifica del modello di layout da parte dell&#39;amministratore di Workfront o del gruppo, le aree nel pannello sinistro della casella Modifica progetto o i campi elencati in tali aree potrebbero essere ridisposti o non essere visualizzati. Per informazioni, vedere [Personalizzare la visualizzazione Dettagli utilizzando un modello di layout](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-details-view-layout-template.md).

1. Fai clic su **Panoramica** per modificare le informazioni generali sui progetti selezionati.  Per ulteriori informazioni sulla modifica dell&#39;area Panoramica, vedere la sezione [Panoramica](#overview) in questo articolo.

   >[!TIP]
   >
   >I campi modificati vengono visualizzati con uno sfondo viola chiaro.

1. Fai clic su **Forms personalizzato** per modificare, aggiungere o sostituire i moduli personalizzati associati ai progetti selezionati.

   I moduli personalizzati allegati a tutti i progetti selezionati vengono visualizzati nella sottosezione **Moduli personalizzati in comune** nell&#39;area **Forms** personalizzato.

   ![Moduli personalizzati in comune nei progetti di modifica in blocco](assets/custom-forms-in-common-unshimmed.png)

   >[!TIP]
   >
   >   I nomi dei moduli comuni a tutti i progetti selezionati vengono visualizzati nel pannello sinistro della casella Modifica progetti.

1. Inizia a digitare il nome di un modulo personalizzato nel campo **Aggiungi modulo personalizzato**.


   ![Indicatore Forms già associato nei progetti di modifica in blocco](assets/forms-already-attached-indication-in-bulk-editing-projects-unshimmed.png)

   I moduli personalizzati già allegati ai progetti selezionati vengono visualizzati nella sottosezione **Moduli allegati** nel campo **Aggiungi modulo personalizzato**.

   Moduli personalizzati aggiuntivi che possono essere associati a progetti ma che non sono allegati a nessuno dei progetti selezionati vengono visualizzati nella sottosezione **Forms per aggiungere** nel campo **Aggiungi modulo personalizzato**.

1. Fare clic per selezionare ulteriori moduli personalizzati in **Aggiungi modulo personalizzato** o **Forms per aggiungere** sottosezioni quando viene visualizzato nell&#39;elenco.

   Quando un modulo personalizzato è già allegato ad alcuni dei progetti selezionati, accanto al nome del modulo è presente un’indicazione del numero di progetti a cui è già allegato il modulo, al momento dell’aggiunta di un modulo.

1. (Facoltativo) Fai clic sull&#39;icona **x** a destra del nome di un modulo personalizzato, quindi fai clic su **Rimuovi** per rimuoverlo da tutti i progetti selezionati.

   >[!CAUTION]
   >
   >La rimozione dei moduli personalizzati fa sì che tutte le informazioni esistenti sui campi personalizzati nei moduli vadano perse. Questo non può essere recuperato.

   Per ulteriori informazioni sulla modifica di moduli personalizzati, vedere la sezione [Forms personalizzato](#custom-forms) in questo articolo.

1. Fare clic su **Finanza** per modificare le informazioni finanziarie per tutti i progetti selezionati.
Per ulteriori informazioni sulla modifica dell&#39;area Contabilità, vedere la sezione [Contabilità](#finance) in questo articolo.
1. Fai clic su **Impostazioni progetto** per modificare le impostazioni per tutti i progetti selezionati.
Per ulteriori informazioni sulla modifica dell&#39;area Impostazioni progetto, vedere la sezione [Impostazioni progetto](#project-settings) in questo articolo.
1. Fai clic su **Impostazioni attività** per modificare le impostazioni dell&#39;attività per tutti i progetti selezionati.
Per ulteriori informazioni sulla modifica dell&#39;area Impostazioni attività, vedere la sezione [Impostazioni attività](#task-settings) in questo articolo.
1. Fare clic su **Impostazioni problemi** per modificare le impostazioni dei problemi per tutti i progetti selezionati.
Per ulteriori informazioni sulla modifica dell&#39;area Impostazioni problemi, vedere la sezione [Impostazioni problemi](#issue-settings) in questo articolo.
1. Fare clic su **Accesso** per modificare le impostazioni di accesso per tutti i progetti selezionati.
Per ulteriori informazioni sulla modifica dell&#39;area di accesso, vedere la sezione [Accesso](#access) in questo articolo.
1. Fai clic su **Commento**, quindi aggiungi un commento nello spazio fornito. Workfront aggiunge il commento nell&#39;area **Aggiornamenti** di ciascun progetto. Per informazioni sull&#39;aggiornamento del lavoro, vedere [Aggiorna lavoro](/help/quicksilver/workfront-basics/updating-work-items-and-viewing-updates/update-work.md).
1. (Facoltativo) Per rimuovere le informazioni aggiunte nella casella Modifica progetti, passa il puntatore del mouse su un campo modificato, quindi fai clic sull&#39;icona Elimina **x** in alto a destra nel campo.

   ![Icona Elimina per progetti di modifica di campi in blocco](assets/discard-icon-for-field-edit-projects-in-bulk-unshimmed.png)

1. (Facoltativo) Fai clic su **Annulla** nella parte inferiore della pagina **Modifica progetti** per rimuovere tutte le modifiche apportate a tutti i progetti.
1. Fai clic su **Salva**.


<!--
 Old information for how to bulk edit in classic/ before project bulk edit redesign: 

### Edit projects in bulk in the Production environment

To edit projects in bulk:

1. Click the **Main Menu** icon ![Main Menu icon](assets/main-menu-icon.png) in the upper-right corner of Adobe Workfront.

1. Click **Projects**.  
1. Select several projects in the list.
1. Click **Edit**.

   The **Edit Projects** dialog box opens.

   ![Edit projects in bulk](assets/edit-projects-in-bulk-nwe-350x303.png)

1. Specify the information on all selected projects in the following sections:

   * **Overview**

     For information, see the [Overview](#overview) section in this article.
   
   * **Finance**

     For information, see the [Finance](#finance) section in this article.
   
   * **Portfolio**

     For information, see the "Project association" section in the [Overview](#overview) section in this article.
   
   * **Settings**

     For information, see the [Project Settings](#project-settings) section in this article.
   
   * **Access**

     For information, see the [Access](#access) section in this article.
   
   * **Custom Forms**

     For information, continue with step 7 below.

     <!--   
     <p>(NOTE: make sure this stays accurate)</p>   
     

   * **Tasks**

     For information, see the [Task Settings](#task-settings) section in this article.
   
   * **Issues**

     For information, see the   [Issue Settings](#issue-settings) section in this article.
   
   * **Comment**

     For information, continue with step 9 below.

     <!--   
     <p>(NOTE: ensure this step stays accurate)</p>   
     


1. (Optional) In the Settings area, select any of the following options:

   * **Recalculate Costs and Revenues**: Select this option to recalculate Costs and Revenues on all projects selected.
   * **Recalculate Timelines**: Select this option to recalculate the Timelines of all projects selected.
   * **Recalculate Scorecards**: Select this option to recalculate the Scorecard values for all projects selected.

   ![recalculate_costs__scorecards__etc_in_bulk_edit_for_projects.PNG](assets/recalculate-costs--scorecards--etc-in-bulk-edit-for-projects-350x225.png)

1. Click **Custom Forms** to edit the custom forms attached to all the projects selected.

   If the projects selected do not have any common custom forms, no forms are listed in this section.

   You can edit only the fields on the forms that are attached to all projects selected and which you have permissions to edit. 

1. (Optional) In the Custom Forms section, select the **Recalculate Custom Expressions** option to ensure that all Calculated Custom Fields that are on the Custom Forms attached to the projects selected are up to date.

   >[!IMPORTANT]
   >
   >We recommend not to select more than 500 projects at a time when you recalculate custom expressions.

1. (Optional) Click **Comment**, then select the Post an update to each project box and specify a comment that you want to display in the updates stream of the project in the available field and do one of the following:

   * Click the **People** icon ![People icon](assets/people-icon-updates-classic.png) to tag a user who will be notified about your comment.
   * Click the **Lock** icon ![Lock icon](assets/lock-icon-open-updates-classic.png) to restrict your comment only to people within your company.

   This comment is visible for everyone with View access to the project and with access to view Notes.

1. Click **Save Changes**.

   All changes you made are now visible on all the selected projects.

-->
