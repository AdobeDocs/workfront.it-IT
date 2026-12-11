---
title: Panoramica di Adobe Workfront Planning CX Enterprise Coworker
description: È possibile utilizzare CX Enterprise Coworker in Workfront Planning per eseguire azioni simili ai record e ad altri oggetti in Planning che vengono normalmente eseguite nell'interfaccia. I comandi dell’utente e l’esecuzione di tali comandi da parte dell’IA collaborano per garantire che le modifiche apportate dall’IA vengano riflesse accuratamente nell’ambiente.
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1165'
ht-degree: 4%
---

# Panoramica di Adobe Workfront Planning CX Enterprise Coworker

<!--replaced information from the AI Assistant for Planning article with CX Enterprise Coworker-->

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

CX Enterprise Coworker è un&#39;interfaccia di conversazione in cui si descrive un obiettivo in linguaggio semplice e quindi pianifica, esegue e convalida il lavoro nei sistemi Workfront Planning e in altri sistemi Adobe connessi prima di riportarlo per l&#39;approvazione.

Coworker conserva tutte le attività dell’Assistente di intelligenza artificiale aggiungendo al contempo funzionalità end-to-end più potenti sia nella nuova esperienza a schermo intero che nella barra corretta di Workfront.

Funziona all’interno dei controlli di accesso a livello di prodotto esistenti nella tua organizzazione, consentendo agli utenti di intraprendere solo le azioni a cui sono già autorizzati in Workfront, con accesso in sola lettura per impostazione predefinita e accesso in scrittura controllato dagli amministratori di Workfront.

Collaboratore utilizza le funzionalità del server MCP di Workfront per eseguire azioni per tuo conto. Per informazioni, vedere [Competenze Workfront in CX Enterprise Coworker](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-skills.md).

>[!IMPORTANT]
>
>Attualmente coworking non è disponibile per le organizzazioni del settore sanitario, finanziario o di altri settori con dati sensibili. L’Assistente IA è disponibile per queste organizzazioni, se hanno accettato il contratto di intelligenza artificiale prima del lancio di CX Enterprise Coworker.
> 
>A partire da settembre 2026, IA Assistant passerà a CX Enterprise Coworker, un’interfaccia di conversazione per il lavoro svolto.
>
>L’Assistente IA non sarà disponibile dopo il 15 aprile 2027.
>Per informazioni su Coworker, vedere [Panoramica di CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
>
>Per ulteriori informazioni sull&#39;Assistente di intelligenza artificiale, vedere [Panoramica dell&#39;Assistente di intelligenza artificiale](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md).


## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Pacchetti Adobe Workfront</p></td> 
   <td> 
<p>Qualsiasi Workfront o flusso di lavoro con un pacchetto Planning</p>
Oppure
<p>Qualsiasi pacchetto Planning acquistato come prodotto standalone</p>
   </td> </tr>
 <tr> 
   <td role="rowheader"><p>Licenza di Adobe Workfront</p></td> 
   <td><p>Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Licenza Adobe Planning</p></td> 
   <td><p>Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Configurazione del livello di accesso</p></td> 
   <td>  
  <p>L'amministratore deve effettuare le seguenti operazioni per consentire l'accesso a Collaboratore in Planning:</p>
   <ul>
   <li><p>Aggiungere un flusso di lavoro e un tipo di licenza Planning al livello di accesso quando si dispone sia di un flusso di lavoro che di un pacchetto Planning</p></li>
  <li><p>Deseleziona l’opzione Disattiva il pannello Collaboratore nell’impostazione Workfront nel livello di accesso. È selezionata per impostazione predefinita.</p></li></ul>
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Autorizzazioni sugli oggetti</p></td> 
   <td>   <p>Gestione delle autorizzazioni per un'area di lavoro</a> </p>  
   <p>Gli amministratori di sistema dispongono delle autorizzazioni per tutte le aree di lavoro, incluse quelle non create</p>  </td> 
  </tr>

<tr> 
   <td role="rowheader"><p>Impostazioni di sistema</p></td> 
   <td>   <p>L'amministratore di Workfront deve selezionare gli strumenti MCP di sola lettura e di sola scrittura nell'area Preferenze di sistema di Configura. Gli strumenti MCP di sola lettura sono selezionati per impostazione predefinita.</p> 
    </td> 
  </tr> 
</tbody> 
</table>

Per ulteriori informazioni sui requisiti di accesso a Workfront, vedere [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Considerazioni per il collaboratore

* Il collaboratore deve essere abilitato per la tua organizzazione prima di essere disponibile per gli utenti della tua azienda.

  Per informazioni, vedere [Panoramica di CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

* Dopo che Workfront ha abilitato l’agente per l’istanza Workfront, questo è disponibile per l’amministratore principale di Workfront e può essere abilitato per la tua organizzazione. Per informazioni, vedere [Configurare le preferenze di sistema](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md).

* L’amministratore di Workfront deve anche abilitare Collaboratore al tuo livello di accesso. Per informazioni, vedere [Creare e modificare i livelli di accesso](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md).

* Collaboratore utilizza informazioni e oggetti presenti in Workfront o Workfront Planning e per i quali si dispone dell&#39;autorizzazione di accesso. Nella barra a destra di Planning, il pannello Collaboratore funziona nel contesto dell’area di lavoro, del tipo di record o della pagina di record aperti.

* Le azioni eseguite da Collaboratore nell&#39;area Planning si trovano nel contesto delle autorizzazioni di Workfront Planning e del livello di accesso a Workfront. Per ulteriori informazioni, consulta:

  * [Panoramica delle autorizzazioni di condivisione in Pianificazione di Adobe Workfront](/help/quicksilver/planning/access/sharing-permissions-overview.md)
  * [Panoramica del tipo di licenza per l’utilizzo di Pianificazione di Adobe Workfront](/help/quicksilver/planning/access/license-type-overview.md)

* Le modifiche apportate da Collaboratore per conto dell&#39;utente vengono registrate nel pannello della cronologia del record.

* Le azioni eseguite da Collaboratore sono permanenti e potrebbero essere irreversibili. L’eliminazione di un campo, ad esempio, non può essere annullata. Rivedi tutte le azioni proposte da Collaboratore prima di accettarle.

* Durante la creazione, l’aggiornamento o l’eliminazione di un oggetto tramite Collaboratore, vengono visualizzate le azioni previste e viene richiesta una conferma. Puoi quindi confermare o annullare le azioni.

## Funzionalità attualmente disponibile per il collaboratore in Workfront Planning

Attualmente, Collaboratore è disponibile nell&#39;area Planning di Workfront e utilizza una serie di competenze per accedere e manipolare le informazioni per gli oggetti Planning. Per ulteriori informazioni, vedere [Competenze Workfront in CX Enterprise Coworker](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-skills.md).

Puoi utilizzare Collaboratore per eseguire le seguenti azioni:

* Cercare i record. È possibile eseguire ricerche in base alle informazioni contenute in qualsiasi campo record.
* Creare record. Dopo la creazione del record viene visualizzato un ID con un collegamento al nuovo record. Puoi specificare i campi da aggiornare durante il processo di creazione, come date o descrizione.
* Crea record basati su un documento caricato. Workfront supporta i seguenti formati di documento da allegare a Collaborator:

  PPTX, PDF, DOCX, XLSX, PPT, DOC, TXT e la maggior parte dei formati immagine
* Aggiorna i campi per i record visualizzati sullo schermo
* Eliminare, duplicare o ripristinare record
* Collega record ad altri record
* Visualizzare la cronologia delle modifiche di un record
* Importare 10.000 o più record allegando un file Excel a Collaboratore
* Creare e gestire le regole di business


## Individuare il collaboratore in Workfront Planning

È possibile individuare Collaboratore nelle seguenti aree di Workfront Planning:

* La barra di navigazione principale, nell’angolo superiore destro dello schermo.
* All&#39;interno dell&#39;area dei dettagli di un record quando lo si apre in una nuova scheda.

## Accedere a Collaboratore nell&#39;area Pianificazione

1. Accedi a Workfront, quindi fai clic sull&#39;icona **Main Menu** ![Lines main menu](assets/lines-main-menu.png) in alto a sinistra, quindi fai clic su **Planning**.

   Verrà visualizzata l&#39;area Pianificazione.

   Individua l&#39;icona **Collaboratore** ![icona Collaboratore](assets/coworker-icon.png) nell&#39;angolo superiore destro della pagina oppure continua con i passaggi seguenti.

1. Effettua una delle seguenti operazioni:

* Fai clic su una **scheda dell&#39;area di lavoro**.
* Fare clic su una **scheda del tipo di record**.
* Fai clic su un **record** per aprire la pagina **Dettagli** del record, quindi fai clic sull&#39;icona **Apri in una nuova scheda** ![Apri in una nuova scheda](assets/open-workspace-on-new-tab-icon.png).

1. Fai clic sull&#39;icona **Collaboratore** ![Collaboratore](assets/coworker-icon.png) nell&#39;angolo superiore destro dello schermo.

1. Nello spazio disponibile, inizia a digitare i comandi per Collaboratore, quindi al termine fai clic su Invio.

   ![Pannello collaboratori con casella di comando vuota](assets/cx-coworker-right-rail.png)

   Ad esempio, è possibile digitare uno dei seguenti elementi:

   * Crea un’area di lavoro e chiamala &quot;Team di marketing&quot;.
   * Crea un tipo di record Campaign e Personas in questa area di lavoro.
   * Crea un record della campagna denominato Summer Sale 2026
   * Aggiorna il campo del budget nel record Campagna estiva a $75.000
   * Elimina il record della campagna denominato Old Promo
   * Ripristina la campagna che ho eliminato accidentalmente

   >[!TIP]
   >
   >Assicurati che l’amministratore di Workfront abbia abilitato gli strumenti MCP di sola scrittura nelle preferenze di sistema prima di chiedere al collaboratore di eseguire azioni di modifica sugli oggetti.

   Un indicatore visivo viene visualizzato mentre il collega elabora i comandi, impostando le aspettative per il tempo di risposta.

   Dopo aver ricevuto una risposta corretta, segui i collegamenti forniti o osserva le modifiche a sinistra.


1. (Facoltativo) Fai clic sull&#39;icona **Espandi schermo intero** ![Espandi icona schermo intero](assets/expand-full-screen-icon.png) per aprire la finestra di chat di Coworker in una scheda del browser completa.


