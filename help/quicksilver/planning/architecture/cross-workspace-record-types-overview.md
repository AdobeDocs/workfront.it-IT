---
title: Panoramica del tipo di record in più aree di lavoro
description: È possibile abilitare i tipi di record affinché siano globali o collegabili. I tipi di record globali possono essere aggiunti a più aree di lavoro da un'area di lavoro centrale o principale in Adobe Workfront Planning, mentre i tipi di record collegabili possono essere collegati a da altre aree di lavoro diverse dalla propria.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: aeedd871-dcd3-4fb3-bfc5-99db3e7c9296
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/G0zsfMcj1dSM-QN3lPprt8rPSoG1Wli4lWqDzMiG3c4'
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
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: b0fe98167b8547ff05fc964e5d21593560b6e7bd
workflow-type: tm+mt
source-wordcount: '2078'
ht-degree: 0%
---
# Panoramica del tipo di record in più aree di lavoro

<span class="preview">Le informazioni evidenziate in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti. Dopo il rilascio in anteprima, le stesse funzioni sono disponibili mensilmente nell’ambiente di produzione per i clienti che hanno abilitato i rilasci rapidi. </span>

<span class="preview">Per informazioni sulle versioni rapide, vedi [Abilitare o disabilitare le versioni rapide per la tua organizzazione](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md).</span>


{{planning-important-intro}}

In Adobe Workfront Planning è possibile abilitare le funzionalità tra aree di lavoro diverse per un tipo di record. È possibile fare riferimento a un tipo di record di più aree di lavoro oppure accedervi da più aree di lavoro.

>[!IMPORTANT]
>
>Per abilitare le funzionalità tra aree di lavoro diverse per i tipi di record, la tua organizzazione deve acquistare i seguenti pacchetti:
>
>Per configurare i tipi di record collegabili:
>
>
>* Qualsiasi pacchetto Workfront e qualsiasi pacchetto Planning
>
>   Oppure
>
>* Qualsiasi flusso di lavoro e un pacchetto Planning Prime o Ultimate
>
>Per configurare i tipi di record globali:
>
>* Qualsiasi pacchetto Workfront e un pacchetto Planning Plus
>     
>   Oppure
>
>* Qualsiasi flusso di lavoro e un pacchetto Planning Prime o Ultimate
>
>Per ulteriori informazioni su ciò che è incluso in ogni pacchetto Workfront Planning, contattare il rappresentante del proprio account Workfront.
>Per informazioni, vedere [Panoramica dell&#39;accesso ad Adobe Workfront Planning](/help/quicksilver/planning/access/access-overview.md).

Di seguito sono riportate le funzionalità dei tipi di record in più aree di lavoro:

* **Tipi di record globali**: gli utenti possono aggiungere tipi di record globali ad altre aree di lavoro che gestiscono.

* **Tipi di record collegabili**: gli utenti possono connettersi a questo tipo di record da altre aree di lavoro.

Questo articolo offre una panoramica dei tipi di record tra aree di lavoro diverse. Per informazioni sulla definizione delle funzionalità tra aree di lavoro di un tipo di record, vedere [Configurare le funzionalità tra aree di lavoro diverse per i tipi di record](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md).

## Panoramica dei tipi di record globali

I tipi di record globali possono essere aggiunti a più aree di lavoro da un&#39;area di lavoro centrale o principale in Workfront Planning.

Quando si implementa Workfront Planning per un’organizzazione con più team e flussi di lavoro comuni, potrebbe essere necessario definire una struttura coesa e i metadati per i tipi di record chiave (come Campagne o Deliverable) che possono essere aggiunti alle aree di lavoro di ciascun team per acquisire e gestire il proprio lavoro.

Potresti anche aver bisogno del lavoro di ogni team per raggiungere un livello centrale.

In un flusso di lavoro di questo tipo, puoi fare in modo che i team acquisiscano il proprio lavoro in modo coerente sbloccando la visibilità tra i team, senza dover aggiungere tutto a un’area di lavoro o tutti gli utenti dell’organizzazione a ogni area di lavoro. A tale scopo, è possibile utilizzare i tipi di record globali.

Per utilizzare i tipi di record globali, eseguire le operazioni seguenti:

1. Da un&#39;area di lavoro gestita, configurare un tipo di record come globale.

   Un manager dell&#39;area di lavoro può concedere autorizzazioni agli utenti con una licenza Standard oppure ai team, ai gruppi, ai ruoli e alle società per aggiungere un tipo di record scelto alle aree di lavoro che gestiscono.

   Il tipo di record originale sarà presente nell&#39;area di lavoro originale ma sarà reso visibile in altre aree di lavoro.

   Per informazioni, vedere [Configurare le funzionalità tra aree di lavoro diverse per i tipi di record](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md).
1. Aggiungere un tipo di record a un&#39;area di lavoro secondaria da una esistente configurata come tipo di record globale.

   Il tipo di record esiste nelle aree di lavoro seguenti:

   * Area di lavoro originale in cui è stato designato come tipo di record globale.
   * Un workspace secondario.

   Per informazioni, vedere [Aggiungere tipi di record esistenti da un&#39;altra area di lavoro](/help/quicksilver/planning/architecture/add-existing-record-types-from-another-workspace.md).

   Nelle sezioni seguenti vengono descritte considerazioni sui tipi di record globali e sul loro funzionamento nelle aree di lavoro originali o secondarie.

### Considerazioni sui tipi di record globali nell&#39;area di lavoro principale originale

Il tipo di record configurato come globale presenta le seguenti proprietà:

* Tutte le relative informazioni (aspetto, campi originali) possono essere modificate solo nell&#39;area di lavoro originale.

* Nel tipo di record globale è possibile eseguire le azioni seguenti dall&#39;area di lavoro originale:

  * Modifica

    La modifica di un tipo di record globale include la modifica dell&#39;aspetto, delle funzionalità per più aree di lavoro e di tutti i campi creati nell&#39;area di lavoro originale.
  * Condividi

    La condivisione di un tipo di record consente di aggiungere utenti all&#39;area di lavoro e di condividere i record con tali utenti.
  * Elimina

    È possibile eliminare un tipo di record globale dall&#39;area di lavoro originale solo dopo aver eliminato tutte le istanze di se da tutte le aree di lavoro secondarie in cui è stato aggiunto.

    Per ulteriori informazioni, vedere [Elimina tipi di record](/help/quicksilver/planning/architecture/delete-record-types.md).
  * Rendi collegabile da altre aree di lavoro
  * Creare e gestire i moduli di richiesta
  * Creare e gestire le automazioni
  * Creare e gestire le regole di business

* I record seguenti vengono visualizzati nell&#39;area di lavoro principale di un tipo di record globale:

  * Record aggiunti dal tipo di record globale nell&#39;area di lavoro principale
  * Record aggiunti da tipi di record globali nelle aree di lavoro secondarie in cui sono stati aggiunti

    I record aggiunti da un&#39;area di lavoro secondaria vengono aggregati e visualizzati nell&#39;area di lavoro principale. Tutti i membri dell&#39;area di lavoro principale originale ottengono le autorizzazioni di visualizzazione e i record sono visibili solo dall&#39;area di lavoro principale, anche quando non dispongono delle autorizzazioni per l&#39;area di lavoro secondaria.
* Esistono i seguenti scenari per il tipo di autorizzazioni di cui si dispone per i record visualizzati nell&#39;area di lavoro principale, a seconda di dove sono stati aggiunti:

  * Per i record creati nell&#39;area di lavoro principale si dispone delle stesse autorizzazioni disponibili per l&#39;area di lavoro e per il tipo di record globale originale.
  * Per i record creati in un&#39;area di lavoro secondaria si dispone delle stesse autorizzazioni di cui si dispone per l&#39;area di lavoro secondaria e per il tipo di record globale in tale spazio.

  <!--
    Removed this as this was too confusing: 
    * When the original global record type is added to multiple secondary workspaces, users gain the following visibility to the records added to the global record types: 
        * Members of the original workspace automatically gain View permissions to all records added from any workspace, even if they are  not members of those workspaces. They can view these records in the following workspaces, only if they are a member of these following workspaces: 
            * The primary workspace
            * The secondary workspace where the records were added. Secondary workspace members can view only records from workspaces where they are a member.
    -->

* I tipi di record connessi a un tipo di record globale saranno disponibili per la connessione dalle aree di lavoro in cui viene aggiunto il tipo di record.

  Ad esempio, se disponi di un tipo di record globale Campaign con una connessione a un tipo di record Aree geografiche e aggiungi il tipo di record Campaign a un’area di lavoro secondaria, le aree diventeranno collegabili tra aree di lavoro diverse dall’area di lavoro secondaria. I membri dell’area di lavoro secondaria possono ora creare campagne e collegarle alle aree geografiche.

* I campi creati per un tipo di record globale dall&#39;area di lavoro originale sono visibili da tutte le aree di lavoro in cui viene aggiunto il tipo di record.

  È possibile aggiungere fino a 500 campi a un tipo di record nell&#39;area di lavoro principale.

  È possibile modificare le impostazioni dei campi solo dall&#39;area di lavoro originale.

  Le impostazioni dei campi creati nell&#39;area di lavoro originale sono di sola lettura nelle aree di lavoro secondarie per tutti i membri, indipendentemente dalle relative autorizzazioni nell&#39;area di lavoro secondaria.

  I responsabili dell&#39;area di lavoro secondaria non possono modificare le impostazioni dei campi configurati nell&#39;area di lavoro originale. Solo i responsabili del workspace del workspace originale possono modificare le impostazioni dei campi nel workspace originale.

  <span class="preview">I campi creati per i tipi di record globali nelle aree di lavoro secondarie non sono visibili nell&#39;area di lavoro principale.</span>

### Considerazioni sui tipi di record globali in un workspace secondario

* I collaboratori dell&#39;area di lavoro secondaria ottengono l&#39;autorizzazione Contribute per il tipo di record globale nell&#39;area di lavoro del proprio team. Possono aggiungere e gestire i record in esso contenuti dall’area di lavoro secondaria.

* I visualizzatori dell&#39;area di lavoro secondaria ottengono l&#39;autorizzazione di visualizzazione per il tipo di record globale nell&#39;area di lavoro del team. Non possono aggiungere e gestire record al suo interno.

* I responsabili dell&#39;area di lavoro secondaria possono eseguire le azioni aggiuntive seguenti sul tipo di record aggiunto da un tipo di record globale in un&#39;area di lavoro secondaria:

  * Eliminalo.

    Se si elimina il tipo di record da un workspace secondario, questo viene rimosso solo dal workspace secondario. Anche i record aggiunti a esso dal workspace secondario vengono eliminati dallo spazio secondario. I record aggiunti nello spazio secondario rimangono nel workspace principale. Il tipo di record non viene eliminato dall&#39;area di lavoro originale o da altre aree di lavoro secondarie in cui è stato aggiunto.

    Per ulteriori informazioni, vedere [Elimina tipi di record](/help/quicksilver/planning/architecture/delete-record-types.md).

  * Condividi

    Quando si condivide un tipo di record globale in un workspace secondario, si verificano anche le seguenti situazioni:

    * Gli utenti vengono aggiunti all’area di lavoro con le autorizzazioni Visualizzazione.
    * Gli utenti ricevono le stesse autorizzazioni per tutti i record del tipo di record globale nell&#39;area di lavoro secondaria.
  * Condividere le visualizzazioni dei tipi di record.

    Non è possibile condividere una visualizzazione pubblicamente da un tipo di record globale in un&#39;area di lavoro secondaria. È possibile condividere le viste solo internamente da un workspace secondario. È possibile condividere una visualizzazione internamente e pubblicamente per un tipo di record globale nell&#39;area di lavoro originale.

    Per informazioni, vedere [Condividi visualizzazioni](/help/quicksilver/planning/access/share-views.md).

  <div class="preview">

  * Creare e gestire le regole di business

    Le regole business aggiunte a un tipo di record nell&#39;area di lavoro secondaria si applicano solo ai record in questa area di lavoro.

  </div>

  <div class="preview">

  * Aggiungi nuovi campi

    I campi sono presenti solo nell&#39;area di lavoro secondaria e non sono visibili in altre aree di lavoro.

    È possibile aggiungere fino a 100 campi locali a un tipo di record nell&#39;area di lavoro secondaria.

    Una vista condivisa dall&#39;area di lavoro secondaria non sarà accessibile in nessun&#39;altra area di lavoro se contiene campi creati in tali aree di lavoro.

    Solo i campi creati nell&#39;area di lavoro principale sono visibili in altre aree di lavoro.

  </div>



<!--
These two capabilities will come later - and edit some of the bullets below after these capabilities are released:
 
* Add request forms to it
* Add automations to it
-->

* Nessun utente può eseguire le azioni seguenti su un tipo di record globale in un&#39;area di lavoro secondaria:

  * Modifica

    Non è possibile modificarne l’aspetto, le funzionalità tra aree di lavoro diverse o i campi aggiunti dall’area di lavoro originale.
  * Creare e gestire le automazioni
  * Creare e gestire i moduli di richiesta

    È possibile creare record per un tipo di record secondario utilizzando un modulo di richiesta dalla pagina del tipo di record secondario oppure specificando in quale area di lavoro deve essere salvato il record durante la compilazione di un modulo di richiesta creato per il tipo di record globale principale e l&#39;aggiornamento del campo Workspace.
    Per informazioni, vedere [Inviare le richieste di Adobe Workfront Planning per la creazione di record](/help/quicksilver/planning/requests/submit-requests.md).


* I record aggiunti in un&#39;area di lavoro secondaria sono visibili dalle aree di lavoro seguenti, se si dispone delle autorizzazioni di visualizzazione o di livello superiore per tali aree di lavoro:

  * Luogo secondario in cui sono stati aggiunti
  * Area di lavoro principale originale del tipo di record globale

* Esistono i seguenti scenari per l’accesso ai record creati nelle aree di lavoro secondarie:

  * Se si dispone delle autorizzazioni Gestione per l&#39;area di lavoro originale e non si dispone delle autorizzazioni per le aree di lavoro secondarie, è possibile visualizzare i record aggiunti dalle aree di lavoro secondarie nell&#39;area di lavoro originale, ma non è possibile gestirli dall&#39;area di lavoro originale.
  * Se si dispone delle autorizzazioni Gestione per le aree di lavoro originali e secondarie, è possibile gestire i record sia dall&#39;area di lavoro originale del tipo di record globale che dall&#39;area di lavoro secondaria in cui sono stati aggiunti.
  <!--
    not anymore: * You can view the records in additional secondary workspaces where the global record type is added only if you have View permissions to those workspaces
    -->
* Non è possibile condividere pubblicamente le visualizzazioni da un tipo di record globale in un&#39;area di lavoro secondaria.

### Accesso alle connessioni di un tipo di record globale

* I tipi di record connessi al tipo di record globale nell&#39;area di lavoro originale diventano visibili da altre aree di lavoro in cui viene aggiunto il tipo di record globale e sono disponibili per le connessioni dalle aree di lavoro secondarie in cui viene aggiunto il tipo di record globale.

<div class="preview">

* Quando si aggiungono due tipi di record globali connessi a un&#39;area di lavoro secondaria, è possibile disattivare la connettività tra aree di lavoro diverse e collegare comunque i record localmente.

  Ogni tipo di record secondario visualizza solo i propri record per entrambi i tipi di record e può collegarli tra loro. I record dell&#39;area di lavoro globale e di altre aree di lavoro secondarie non vengono più visualizzati.

</div>

### Accesso API di un tipo di record globale

Quando si aggiungono record a un tipo di record globale da un&#39;area di lavoro secondaria utilizzando l&#39;API di Workfront Planning, il sistema controlla se l&#39;utente ha accesso alla creazione di record nell&#39;area di lavoro originale del tipo di record globale.

Esistono i seguenti casi:

* Se l&#39;utente dispone dell&#39;accesso, il record viene creato nell&#39;area di lavoro originale dei tipi di record globali.

* Se l&#39;utente non dispone dell&#39;accesso, riceve un errore che indica che non ha accesso all&#39;area di lavoro originale del tipo di record globale e che deve fornire l&#39;ID dell&#39;area di lavoro a cui ha accesso per creare i record.

## Panoramica dei tipi di record collegabili

È possibile connettersi a un tipo di record definito come collegabile da qualsiasi area di lavoro gestita.

È possibile che i team necessitino di record collegati a tipi di record di altre aree di lavoro o di visualizzare informazioni acquisite su record appartenenti a record di altre aree di lavoro. È possibile ottenere questa configurazione designando un tipo di record come collegabile.

Per utilizzare i tipi di record collegabili, effettuare le seguenti operazioni:

1. Configurare un tipo di record in modo che sia collegabile in un&#39;area di lavoro specifica.

   Un workspace manager può selezionare le aree di lavoro a cui è disponibile un determinato tipo di record.

   Il tipo di record originale sarà presente nell&#39;area di lavoro originale e potrà essere accessibile da un&#39;altra area di lavoro.

   >[!TIP]
   >
   >Solo gli amministratori di sistema possono designare un tipo di record come collegabile da tutte le aree di lavoro del sistema. Tutti gli altri gestori del workspace possono designare aree di lavoro specifiche da cui connettersi al tipo di record.
   >
   >Per informazioni, vedere [Configurare le funzionalità tra aree di lavoro diverse per i tipi di record](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md).
1. Connettersi a un tipo di record designato come collegabile da un&#39;altra area di lavoro gestita.

   Per informazioni, vedere [Tipi di record di connessione](/help/quicksilver/planning/architecture/connect-record-types.md).
