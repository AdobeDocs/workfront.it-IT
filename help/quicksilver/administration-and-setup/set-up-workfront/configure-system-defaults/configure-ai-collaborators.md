---
user-type: administrator
product-area: system-administration;setup
navigation-upperic: configure-locations
title: Configurare i collaboratori IA
description: In qualità di amministratore di Adobe Workfront, puoi configurare i collaboratori IA e assegnarli a progetti e attività.
author: Becky
feature: System Setup and Administration
role: Admin
exl-id: c38801ee-9750-4ffb-a912-cdcccfc7c60a
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 36439072c82a799e02dc30103292c16a65a52a46
workflow-type: tm+mt
source-wordcount: '2681'
ht-degree: 2%
---
# Configurare i collaboratori IA

<!--
becky check me: Added the Preview notice below because this article now has highlighted content for the new Add Collaborator page. Confirm the Preview and release dates and remove the notice and the preview highlighting when the feature is GA.
-->

<div class="preview">Le informazioni evidenziate in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti.</div>

I collaboratori IA sono un modo per integrare gli agenti IA nei progetti, nelle attività e nei problemi. Puoi configurare un Collaboratore IA, quindi assegnarlo come faresti con un utente.

Ad esempio, puoi configurare un collaboratore IA di tipo revisore con le linee guida del brand, quindi assegnare tale collaboratore per rivedere un documento.

I tipi di Collaboratore IA disponibili includono:

* Revisore IA: crea un collaboratore utilizzando brand o Adobe Brand Intelligence, quindi assegna il collaboratore come revisore delle risorse.

  Per ulteriori informazioni, consulta [Introduzione a Workfront AI Reviewer](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/wf-ai-reviewer.md).

* Agente di lavoro: crea un collaboratore con tecnologia Adobe CX Coworker, utilizza un collaboratore predefinito o connetti un agente da una piattaforma esterna supportata, quindi assegna il collaboratore a un’attività o a un problema per completare gli elementi di lavoro.

  Per ulteriori informazioni, vedere [Utilizzare agenti di lavoro](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

  Per ulteriori informazioni su Adobe CX Enterprise Coworker, vedere [Panoramica di CX Enterprise Coworker in Workfront](/help/quicksilver/workfront-basics/coworker-in-workfront/coworker-overview.md).

Le licenze utilizzate dai collaboratori AI non vengono fatturate. Se la tua organizzazione dispone di 200 licenze Workfront e crea un Collaboratore AI, sono in uso 201 licenze, ma solo 200 vengono fatturate.

* Coordinatore progetto: un collaboratore predefinito che monitora lo stato del progetto e invia aggiornamenti del progetto, senza dover configurare un agente esterno.

  Per ulteriori informazioni, vedere [Utilizzare Project Coordinator collaborator](/help/quicksilver/manage-work/projects/manage-projects/use-project-coordinator.md).

<!--
becky check me: Added the next section to describe the new Add Collaborator page, based on screenshots. Please check:
1. The page title (Add Collaborator) and the three group names: Custom Collaborators, Adobe Native Collaborators, Ready to use.
2. The card names: Review agent, Project coordinator, Intake coordinator, CX Coworker. The Production environment sections still use the names AI Reviewer, Work Agent, and Project Coordinator. Confirm the terms to use for each environment. Work Agent is not a term in Preview, so the Preview sections do not use it.
5. Added Production environment and Preview environment sections to each procedure, because the new UI is in Preview only. Confirm the heading names and that the Production steps still match the product.
3. The Ready to use collaborators: Metadata Manager, Production Specialist, Version Comparer, Context Summarizer. Confirm whether these are live and whether more display below the screenshot (for example, Resource PTO Detector).
4. What the Ready to use toggle does (creates the collaborator? requires a name, access level, and groups?). The screenshot shows only On/Off toggles.
-->

<div class="preview">

Nell&#39;ambiente di anteprima, la pagina **Aggiungi collaboratore** sostituisce la selezione di un tipo di collaboratore (revisore, agenti di lavoro o coordinatore progetto) seguito da **Continua** utilizzato nell&#39;ambiente di produzione. Le opzioni sono organizzate nelle seguenti aree:

* **Collaboratori personalizzati**: connetti un agente da un&#39;altra piattaforma (**Connetti un agente di terze parti**) o connetti un agente creato in Adobe Agent Builder (**Connetti un agente personalizzato**).
* **Collaboratori nativi di Adobe**: Select uno dei collaboratori forniti da Adobe: **Agente di revisione**, **Coordinatore progetto**, **Coordinatore accettazione** o **CX Coworker**. Ogni scheda mostra il tipo di lavoro svolto dal collaboratore, ad esempio Recensioni, Progetti o Attività/problemi.
* **Pronto per l&#39;uso**: attiva un collaboratore predefinito, ad esempio Responsabile metadati, Specialista produzione, Comparatore versioni o Generatore riepilogo contesto, con un interruttore.

Per le descrizioni dei collaboratori predefiniti, vedere [Configurare i collaboratori di IA predefiniti](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md).

</div>


## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] pacchetto</td> 
   <td><p>Select, Prime o Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] licenza</td> 
   <td><p>[!UICONTROL Standard]</p>
  </tr> 
  <tr> 
   <td>Configurazioni del livello di accesso</td> 
   <td>[!UICONTROL System Administrator] o Group Administrator</span></td> 
  </tr> 
  </tbody> 
</table>

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Prerequisiti

* [Per i revisori AI](#for-ai-reviewers)
* [Per agenti di lavoro](#for-work-agents)

### Per i revisori AI:

* La tua organizzazione deve disporre di un contratto Adobe Gen AI firmato.

  Per ulteriori informazioni, consulta [Firmare il contratto di Adobe Gen AI](/help/quicksilver/workfront-basics/ai-assistant/ai-assistant-overview.md#sign-the-adobe-gen-ai-agreement) nell&#39;articolo Assistente IA in Workfront.
* Prima di poter utilizzare un marchio per un revisore di intelligenza artificiale, devi averlo configurato in Workfront.

  Per istruzioni, consulta [Creare e gestire i brand per il revisore di IA](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/create-a-brand.md).
* Per utilizzare Adobe Brand Intelligence per un revisore di IA, la tua organizzazione deve utilizzare l’esperienza di revisione e approvazione unificata in Workfront.

  Per ulteriori informazioni, vedere [Introduzione alla revisione e all&#39;approvazione unificate](/help/quicksilver/review-and-approve-work/get-started-with-unified-approvals.md).

### Per agenti di lavoro

I prerequisiti dipendono dall’origine dell’agente:

* Adobe nativo: per utilizzare il collaboratore CX Enterprise Coworker, l’organizzazione deve avere Adobe CX Enterprise Coworker abilitato. Non è necessario configurare un agente in una piattaforma esterna o fornire credenziali di piattaforma esterna.
* Piattaforma esterna o agente personalizzato: configura l’agente nella piattaforma che intendi connettere prima di creare l’agente di lavoro in Workfront.

>[!NOTE]
>
>Il nostro obiettivo è quello di connetterci con qualsiasi provider di agenti, quindi se il provider in uso non è al momento compatibile con gli agenti di lavoro, contatta il team del tuo account per assistenza.

## Crea un nuovo revisore di IA

I revisori AI possono essere configurati per utilizzare i marchi Workfront o Adobe Brand Intelligence.

* **Marchi**: i marchi vengono creati in Workfront. Puoi creare marchi in Workfront caricando file PDF che contengono le linee guida per i marchi o immettendo manualmente gli elementi del marchio.
* **Adobe Brand Intelligence**: quando un collaboratore IA esamina una risorsa utilizzando Adobe Brand Intelligence, puoi visualizzare i commenti del revisore IA in Frame.io.


{{step-1-to-setup}}

1. Nel menu di navigazione a sinistra, fai clic su **Collaboratori IA**.
1. Fai clic su **Nuovo collaboratore** nell&#39;angolo superiore destro della schermata.
1. Nell&#39;ambiente di produzione, fai clic su **Revisore**, quindi su **Continua**.

   Oppure

   <span class="preview">Nell&#39;ambiente di anteprima, nella pagina **Aggiungi collaboratore**, in **Collaboratori nativi Adobe**, fare clic su **Rivedi agente**.</span>

1. Nel campo Nome collaboratore immettere un nome per il collaboratore. Questo è il nome visualizzato nell&#39;elenco degli assegnatari disponibili per un&#39;attività.
1. Select indica se il collaboratore utilizzerà un marchio o Adobe Brand Intelligence per le sue recensioni.
1. (Condizionale) Se il Collaboratore IA utilizza un Brand, seleziona il brand e la linea guida del brand che utilizzerà.
1. Fai clic su **Salva**.

## Configurare un agente di lavoro

Gli agenti di lavoro sono agenti che puoi assegnare ad attività o problemi in Workfront. È possibile configurare l&#39;agente di lavoro con un nome, un livello di accesso e altri dettagli e assegnarlo a un&#39;attività come si farebbe con un utente.

Poiché gli agenti di lavoro sono agenti, le loro azioni e capacità vengono configurate nel punto in cui vengono configurati gli agenti. Gli agenti di lavoro possono essere agenti di lavoro predefiniti, agenti che utilizzano Coworker o possono provenire da una piattaforma esterna supportata come Copilot Studio, Claude, OpenAI e IBM.

>Gli agenti di lavoro possono essere assegnati ad attività o problemi.

Le licenze utilizzate dagli agenti di lavoro non sono fatturate. Se la tua organizzazione dispone di 200 licenze Workfront e crea un agente di lavoro, sono in uso 201 licenze, ma solo 200 vengono fatturate.

Per un elenco delle best practice per la creazione di un agente che possa funzionare come agente di lavoro, vedere [Best practice per la creazione di un agente per un agente di lavoro](#best-practices-for-creating-an-agent-for-a-work-agent).

* [Configurare un agente di lavoro nell’ambiente di produzione](#configure-a-work-agent-in-workfront)
* [Configurare un collaboratore nell’ambiente di anteprima](#configure-a-collaborator-in-the-preview-environment)
* [Best practice per la creazione di un agente per un agente di lavoro](#best-practices-for-creating-an-agent-for-a-work-agent)

### Configurare un agente di lavoro nell’ambiente di produzione {#configure-a-work-agent-in-workfront}

{{step-1-to-setup}}

1. Nel menu di navigazione a sinistra, fai clic su **Collaboratori IA**.
1. Fai clic su **Nuovo collaboratore** nell&#39;angolo superiore destro della schermata.
1. Select **Agenti di lavoro**, quindi fare clic su **Continua**.
1. Nel campo Nome collaboratore IA immettere un nome per il collaboratore. Questo è il nome visualizzato nell&#39;elenco degli assegnatari disponibili per un&#39;attività.
1. Nel campo Descrizione collaboratore AI immettere una descrizione dello scopo del collaboratore o delle azioni eseguite.
1. Nel campo Livello di accesso selezionare un livello di accesso per il collaboratore. Questo livello di accesso controlla ciò che il collaboratore può fare, allo stesso modo un livello di accesso controlla ciò che un utente può fare.
1. (Facoltativo) Nel campo Gruppi, selezionare i gruppi a cui l&#39;agente di lavoro sarà associato.

   >[!NOTE]
   >
   >Se si è un amministratore di gruppo, in questo campo vengono visualizzati solo i gruppi per i quali si è un amministratore. Gli amministratori dei gruppi devono selezionare almeno un gruppo.

1. Nell&#39;area **Scegli l&#39;origine dell&#39;agente**, seleziona se desideri utilizzare Adobe Native, connettere un agente creato in una piattaforma comune come Copilot o utilizzare un agente personalizzato.
1. (Condizionale) Se si seleziona Adobe Native, selezionare il collaboratore che si desidera utilizzare: il collaboratore CX Enterprise Coworker o un collaboratore AI predefinito, ad esempio Coordinatore acquisizione. Per ulteriori informazioni sui collaboratori predefiniti, incluse le descrizioni, vedere [Configurare i collaboratori di IA predefiniti](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md).

   >[!NOTE]
   >
   >Dopo aver attivato un Collaboratore IA predefinito, sono necessari circa 30 secondi per il provisioning. Viene visualizzato un rotatore fino a quando il collaboratore non è pronto.

1. (Condizionale) Se utilizzi un agente di una piattaforma comune, inserisci i dettagli di autenticazione per la piattaforma dell’agente:

   | Piattaforma | Autenticazione richiesta |
   |---|---|
   | Claude Managed Agents | Chiave API antropica<br>ID agente<br>ID ambiente |
   | Copilot Studio | Segreto canale web |
   | IBM watsonx Orchestrate | URL servizio<br>ID agente chiave API<br> |
   | Agenti OpenAI | Chiave API <br>ID agente |
   | Writer Playbook | Chiave API </br>ID playbook |

1. Fare clic su **Verifica connessione**. Questo consente di sapere se la connessione è stata configurata correttamente.
1. Nell&#39;area **Al termine del lavoro del collaboratore, è possibile** attivare le azioni che si desidera vengano eseguite dal collaboratore.

   * Invia notifica: l’agente inserisce un commento nel flusso di aggiornamento, assegna tag all’utente che ha richiesto il lavoro, gli assegna l’agente o il proprietario del progetto.
   * Carica documenti basati su testo
   * Contrassegna l’attività come completata
   * Scrivi campi attività: esegui il Select dei moduli e dei campi in cui l’agente può scrivere.
   * Scrivi campi progetto: Select i moduli e i campi in cui l’agente può scrivere.

1. Fai clic su **Salva**.

### Configurare un collaboratore nell’ambiente di anteprima {#configure-a-collaborator-in-the-preview-environment}

<div class="preview">

{{step-1-to-setup}}

1. Nel menu di navigazione a sinistra, fai clic su **Collaboratori IA**.
1. Fai clic su **Nuovo collaboratore** nell&#39;angolo superiore destro della schermata.
1. Nella pagina **Aggiungi collaboratore** fare clic sul tipo di collaboratore che si desidera configurare:

   * Per connettere un agente da una piattaforma come Copilot Studio, Claude, OpenAI, IBM o Writer, in **Collaboratori personalizzati**, fai clic su **Connetti un agente di terze parti**.
   * Per connettere un agente creato in Adobe Agent Builder, in **Collaboratori personalizzati**, fare clic su **Connetti un agente personalizzato**.
   * Per utilizzare un collaboratore fornito da Adobe, in **Collaboratori nativi Adobe**, fare clic su **CX Coworker** o **Coordinatore assegnazione**.

1. Nel campo Nome collaboratore IA immettere un nome per il collaboratore. Questo è il nome visualizzato nell&#39;elenco degli assegnatari disponibili per un&#39;attività.
1. Nel campo Descrizione collaboratore AI immettere una descrizione dello scopo del collaboratore o delle azioni eseguite.
1. Nel campo Livello di accesso selezionare un livello di accesso per il collaboratore. Questo livello di accesso controlla ciò che il collaboratore può fare, allo stesso modo un livello di accesso controlla ciò che un utente può fare.
1. (Facoltativo) Nel campo Gruppi, selezionare i gruppi a cui il collaboratore sarà associato.

   >[!NOTE]
   >
   >Se si è un amministratore di gruppo, in questo campo vengono visualizzati solo i gruppi per i quali si è un amministratore. Gli amministratori dei gruppi devono selezionare almeno un gruppo.

1. (Condizionale) Se hai selezionato un collaboratore nativo di Adobe, non è necessario fornire credenziali di piattaforma esterna. Per ulteriori informazioni sui collaboratori nativi di Adobe, incluse le descrizioni, vedere [Configurare i collaboratori di IA predefiniti](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md).

   >[!NOTE]
   >
   >Dopo aver attivato un Collaboratore IA predefinito, sono necessari circa 30 secondi per il provisioning. Viene visualizzato un rotatore fino a quando il collaboratore non è pronto.

1. (Condizionale) Se hai selezionato **Connetti un agente di terze parti**, immetti i dettagli di autenticazione per la piattaforma dell&#39;agente:

   | Piattaforma | Autenticazione richiesta |
   |---|---|
   | Claude Managed Agents | Chiave API antropica<br>ID agente<br>ID ambiente |
   | Copilot Studio | Segreto canale web |
   | IBM watsonx Orchestrate | URL servizio<br>ID agente chiave API<br> |
   | Agenti OpenAI | Chiave API <br>ID agente |
   | Writer Playbook | Chiave API </br>ID playbook |

1. (Condizionale) Se hai selezionato **Connetti un agente di terze parti** o **Connetti un agente personalizzato**, fai clic su **Verifica connessione**. Questo consente di sapere se la connessione è stata configurata correttamente.
1. Nell&#39;area **Triggers**, controlla quando il collaboratore avvia le attività o i problemi a cui è assegnato. Per impostazione predefinita, il collaboratore inizia quando viene assegnato e il lavoro è pronto per iniziare. Per modificare questa impostazione, fare clic sull&#39;icona **Modifica** e selezionare un trigger. Per ulteriori informazioni, fare clic su **Funzionamento dei trigger**.
1. (Condizionale) Se è stato selezionato un agente di terze parti o personalizzato, nell&#39;area **Al termine del lavoro del collaboratore, è possibile** attivare le azioni che si desidera vengano eseguite dal collaboratore.

   * Invia notifica: l’agente inserisce un commento nel flusso di aggiornamento, assegna tag all’utente che ha richiesto il lavoro, gli assegna l’agente o il proprietario del progetto.
   * Carica documenti basati su testo
   * Contrassegna l’attività come completata
   * Scrivi campi attività: esegui il Select dei moduli e dei campi in cui l’agente può scrivere.
   * Scrivi campi progetto: Select i moduli e i campi in cui l’agente può scrivere.

1. Fai clic su **Salva**.

</div>

Per ulteriori informazioni sugli agenti di lavoro, tra cui come assegnarli alle attività, vedere [Utilizzare agenti di lavoro](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

### Best practice per la creazione di un agente per un agente di lavoro

Le seguenti best practice potrebbero essere utili per la creazione di un agente da utilizzare come agente di lavoro in Workfront. Per visualizzare le best practice, fai clic sulla sezione dell’applicazione in cui stai creando l’agente.

+++ Claude

1. Passa alla console Claude all&#39;indirizzo [platform.claude.com](https://platform.claude.com/).
1. Crea una chiave API.
   1. In Chiavi API, fai clic su **Crea chiave** nell&#39;angolo in alto a destra.
   1. Immetti un nome e una data di scadenza.
   1. Copiare la chiave e salvarla in un luogo sicuro. Questa chiave è necessaria per configurare l’agente di lavoro in Workfront.

1. Creare un ambiente.
   1. In **Agenti gestiti** > **Ambienti**, fai clic su **Crea ambiente** nell&#39;angolo superiore destro.
   1. Specifica un nome e un tipo di hosting, a seconda dei casi.
   1. Configura i pacchetti condivisi e i metadati in base alle esigenze. Gli ambienti possono essere riutilizzati in più agenti e consentire la condivisione di pacchetti e metadati.
      L’ID dell’ambiente viene visualizzato sotto il nome dell’ambiente nell’angolo in alto a sinistra.

1. Crea un agente.
   1. In Agenti gestiti > Agenti fare clic su **Crea agente** nell&#39;angolo superiore destro.
   1. Fornisci un nome, un modello, un prompt del sistema, le abilità e gli strumenti necessari. Essere descrittivi, perché gli agenti di lavoro trasmettono il contesto dell’attività a questo agente, che quindi esegue il lavoro.
      L&#39;ID agente viene visualizzato sotto il nome dell&#39;agente nell&#39;angolo superiore sinistro.

1. Configurare l’agente di lavoro in Workfront.
   1. Immetti la chiave API, l’ID ambiente e l’ID agente
   1. Fai clic su **Verifica connessione** per verificare.

1. Assegnare l&#39;agente di lavoro a un&#39;attività di Workfront.
   1. L&#39;agente di lavoro viene attivato dopo il completamento di tutte le attività predecessore.

+++
<!--
+++ Copilot Studio


+++
-->

## Configurare un coordinatore del progetto

Il coordinatore del progetto è un collaboratore pronto all’uso che monitora lo stato del progetto e aiuta a mantenere il lavoro sulla strada giusta. A differenza degli agenti di lavoro, Project Coordinator non richiede la configurazione di un agente esterno.


{{step-1-to-setup}}

1. Nel menu di navigazione a sinistra, fai clic su **Collaboratori IA**.
1. Fai clic su **Nuovo collaboratore** nell&#39;angolo superiore destro della schermata.
1. Nell&#39;ambiente di produzione, seleziona **Coordinatore progetto**, quindi fai clic su **Continua**.

   Oppure

   <span class="preview">Nell&#39;ambiente di anteprima, nella pagina **Aggiungi collaboratore**, in **Collaboratori nativi Adobe**, fare clic su **Coordinatore progetto**.</span>

1. Nel campo **Nome collaboratore AI** immettere un nome per il coordinatore del progetto. Questo è il nome visualizzato come collaboratore nel progetto.
1. (Facoltativo) Nel campo **Descrizione collaboratore AI** immettere una descrizione delle funzioni o degli scopi del coordinatore del progetto.
1. Nel campo **Livello di accesso**, selezionare un livello di accesso per il coordinatore del progetto. Questo livello di accesso controlla ciò che il collaboratore può fare sui progetti, allo stesso modo in cui un livello di accesso controlla ciò che un utente può fare.
1. (Facoltativo) Nel campo **Gruppi**, seleziona i gruppi a cui sarà associato il coordinatore del progetto.

   >[!NOTE]
   >
   >Se si è un amministratore di gruppo, in questo campo vengono visualizzati solo i gruppi per i quali si è un amministratore. Gli amministratori dei gruppi devono selezionare almeno un gruppo.

1. Nell&#39;area **Azioni coordinatore**, specificare la modalità con cui il coordinatore del progetto invia gli aggiornamenti del progetto. Il coordinatore del progetto deve disporre dell&#39;autorizzazione per eseguire queste azioni. Un coordinatore di progetto può anche commentare il progetto e le sue attività.

   Gli aggiornamenti dei progetti possono includere un riepilogo dello stato di avanzamento, lo stato del progetto, attività o approvazioni scadute o a rischio e campi o assegnazioni mancanti.

   * Nel campo **Cadenza**, seleziona se il coordinatore del progetto invia aggiornamenti ogni giorno o ogni settimana.
   * (Condizionale) Se hai selezionato settimanalmente, nel campo **Giorno**, seleziona il giorno della settimana in cui vengono inviati gli aggiornamenti.
   * Nel campo **Ora**, seleziona l&#39;ora di invio degli aggiornamenti.
   * Nel campo **Fuso orario**, selezionare il fuso orario per l&#39;ora di aggiornamento.
   * Nel campo **Chi riceve l&#39;aggiornamento**, selezionare se l&#39;aggiornamento verrà inviato al proprietario del progetto o alle parti interessate. L&#39;impostazione predefinita è il proprietario del progetto.

1. Fai clic su **Salva**.

Dopo aver salvato il coordinatore del progetto, aggiungi il campo **Coordinatore del progetto** all&#39;intestazione del progetto nei modelli di layout utilizzati dagli utenti. Gli utenti non possono assegnare un coordinatore di progetto a un progetto finché il campo non è disponibile nell’intestazione.

Per istruzioni, vedere [Personalizzare le intestazioni degli oggetti utilizzando un modello di layout](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-object-headers.md).

Per ulteriori informazioni sul coordinatore del progetto, incluso come assegnarlo ai progetti, vedere [Utilizzare il coordinatore del progetto &#x200B;](/help/quicksilver/manage-work/projects/manage-projects/use-project-coordinator.md).

## Gestisci collaboratori IA

È possibile modificare, copiare ed eliminare i collaboratori IA esistenti.

>[!NOTE]
>
>Gli amministratori di gruppi possono visualizzare e interagire solo con i collaboratori IA associati ai gruppi di cui sono amministratori. Se a un determinato collaboratore AI sono associati anche altri gruppi, l’amministratore del gruppo può visualizzarlo ma non modificarlo.

{{step-1-to-setup}}

1. Nel menu di navigazione a sinistra, fai clic su **Collaboratori IA**.
1. (Condizionale) Per modificare un collaboratore, fare clic sul nome del collaboratore che si desidera modificare, apportare le modifiche desiderate nella finestra Modifica collaboratore e fare clic su **Salva**.
1. (Condizionale) Per eliminare un collaboratore, fare clic sull&#39;icona Elimina ![icona Elimina](assets/delete-collaborator-icon.png) nella riga del collaboratore AI che si desidera eliminare, quindi fare clic su **Elimina**.
