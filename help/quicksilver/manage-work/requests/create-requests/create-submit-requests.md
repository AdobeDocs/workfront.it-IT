---
product-area: requests
navigation-topic: create-requests
title: Creare e inviare richieste
description: Il lavoro pianificato è rappresentato in Adobe Workfront dai progetti e dalle attività. Tuttavia, è possibile lavorare in un ambiente in cui il lavoro non pianificato, sotto forma di richieste casuali, può essere fornito in qualsiasi momento. Workfront fornisce un flusso di lavoro per questo tipo di ambiente tramite l’utilizzo di Code di richieste.
author: Alina
feature: Work Management
exl-id: 8b023a3d-326d-4d63-9e1e-8171553a9e23
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/6meiGiiAKIASHWC5a8p7WnQ9W1JY0xL71LsUqbAAukY
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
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
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '2953'
ht-degree: 3%
---
# Creare e inviare richieste

<!--Audited: 03/2026-->

<!--
<p>(NOTE: Linked to the UI - do not change/ remove; THIS IS NOW SPLIT IN THREE ARTICLES>> MAKE SURE THE TRANSITION TO THE OTHER TWO IS CLEAR SINCE THIS IS LINKED TO UI)</p>
<p>(NOTE: this article is linked from Submitting Workfront Requests from Salesforce) </p>
-->

<span class="preview">Le informazioni evidenziate in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti. Dopo il rilascio in anteprima, le stesse funzioni sono disponibili mensilmente nell’ambiente di produzione per i clienti che hanno abilitato i rilasci rapidi. </span>

<span class="preview">Per informazioni sulle versioni rapide, vedere [Abilitare o disabilitare le versioni rapide per l&#39;organizzazione](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

Il lavoro pianificato è rappresentato in Adobe Workfront dai progetti e dalle attività. Tuttavia, puoi lavorare in un ambiente in cui è possibile inserire lavoro non pianificato, sotto forma di richieste, in qualsiasi momento. Workfront fornisce un flusso di lavoro per questo tipo di ambiente tramite l’utilizzo di Code di richieste.

Dopo aver creato una richiesta in una coda di richieste, è possibile assegnarla a una richiesta da completare oppure convertirla in un&#39;attività o un progetto.\
Per ulteriori informazioni sulla conversione dei problemi in un&#39;attività o un progetto, vedere l&#39;articolo [Panoramica sulla conversione dei problemi in Adobe Workfront](../../../manage-work/issues/convert-issues/convert-issues.md).

Puoi creare una richiesta Workfront nei seguenti modi:

* Da zero come descritto in questo articolo.
* Dalle bozze. Per informazioni, vedere [Creare richieste dalle bozze](../../../manage-work/requests/create-requests/create-requests-from-drafts.md).
* Da una richiesta esistente, copiandone e inviandone una copia. Per informazioni, vedere [Copiare e inviare richieste](../../../manage-work/requests/create-requests/copy-and-submit-requests.md).

Se la società ha acquistato Adobe Workfront Planning, è inoltre possibile creare una richiesta Workfront Planning da zero nei modi seguenti:

* Da un collegamento a un modulo di richiesta di Workfront Planning.

* Da un modulo di richiesta Workfront Planning nell&#39;area Richieste di Workfront.

Le richieste di Planning creano record in Workfront Planning.

Per informazioni, vedere la sezione [Creare richieste utilizzando un modulo di richiesta di Workfront Planning](#create-requests-using-a-workfront-planning-request-form) in questo articolo.

Questo articolo descrive come creare e inviare richieste Workfront utilizzando le code di richieste Workfront.

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacchetto Adobe Workfront</td> 
   <td> <p>Qualsiasi pacchetto Workfront o flusso di lavoro</p>
   <p>Per creare richieste Planning è necessario disporre di un pacchetto Adobe Workfront Planning</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licenza di Adobe Workfront</td> 
   <td> <p>Collaboratore Workfront o versione successiva</p>
   <p>Richiesta Workfront o superiore</p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurazioni del livello di accesso</td> 
   <td> <p>Modifica l'accesso alle Issues</p>  </td> 
  </tr>  
 </tbody> 
</table>

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Prerequisiti per l’utilizzo delle code di richieste

Le informazioni presenti in questa sezione fanno riferimento alle code di richieste di Workfront. Per informazioni sui moduli di richiesta di Planning, vedere [Creare e gestire un modulo di richiesta in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

Prima di poter utilizzare questa funzionalità, un amministratore di Workfront deve creare code di richieste e renderle disponibili agli utenti. Anche un utente con una licenza Planner e con l’accesso di modifica ai progetti e le autorizzazioni di gestione a un progetto specifico può creare code di richieste.

Per informazioni su come creare code di richieste, vedere l&#39;articolo [Creare una coda di richieste](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md).

Un amministratore di Workfront deve creare i seguenti componenti di una coda di richieste:

* Progetto in stato Corrente, pubblicato come coda di richieste di aiuto.
* Argomenti Coda.\
  Per ulteriori informazioni, vedere l&#39;articolo [Crea argomenti coda](../../../manage-work/requests/create-and-manage-request-queues/create-queue-topics.md).

* Regole di instradamento.\
  Per ulteriori informazioni, vedere l&#39;articolo [Creare regole di routing](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md).

* Gruppi di argomenti (facoltativo).\
  Per ulteriori informazioni, vedere l&#39;articolo [Creare gruppi di argomenti](../../../manage-work/requests/create-and-manage-request-queues/create-topic-groups.md).

* (Facoltativo) Richiedi modulo personalizzato.\
  Per ulteriori informazioni, vedere l&#39;articolo [Creare un modulo personalizzato](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

* (Facoltativo) Processo di approvazione delle richieste.\
  Per ulteriori informazioni, vedere l&#39;articolo [Creare un processo di approvazione per gli elementi di lavoro](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md).

## Creare richieste e generare bozze nell’app web Workfront

Quando crei una richiesta nell’app web Workfront, Workfront la salva come bozza prima dell’invio. Workfront crea una bozza non appena selezioni la coda di richieste e inizi a immettere le informazioni per essa.

È possibile continuare a inviare la richiesta oppure completare tutte le informazioni disponibili e spostarsi da tale richiesta per completarla in un secondo momento. Workfront salva la bozza di richiesta avviata.

Puoi trovare le richieste bozze nelle seguenti aree delle seguenti esperienze richiedenti:

* Nuova esperienza di richiesta: elenco di richieste. Le bozze sono richieste con stato Bozza.
* Esperienza di richiesta legacy: cartella Bozze dell’elenco delle richieste.

>[!IMPORTANT]
>
>Quando utilizzate le bozze, tenete presente quanto segue:
>
>* Workfront non crea bozze di richieste quando le invii da un’applicazione di terze parti, ad esempio inviandole tramite e-mail a Workfront o creandole utilizzando un’altra applicazione. Quando invii una richiesta dall’esterno dell’app web Workfront, la richiesta viene salvata nella sezione Inviata.
>* Se la struttura di una coda di richieste cambia, non è più possibile accedere alle bozze esistenti. Ad esempio, se un argomento della coda viene rimosso o viene aggiunto un gruppo di argomenti, le bozze salvate non sono più accessibili.
>
>* Le bozze non vengono mai eliminate. Vengono conservati in Workfront fino a quando non li invii e le richieste inviate non vengono eliminate dall’utente.

Per informazioni sulla creazione di richieste da bozze esistenti, vedere [Creare richieste da bozze](../../../manage-work/requests/create-requests/create-requests-from-drafts.md). Per informazioni sull&#39;eliminazione delle bozze di richiesta, vedere anche [Eliminare una richiesta inviata o una bozza di richiesta](../../../manage-work/requests/create-requests/delete-request-draft.md).

Per creare una richiesta nell’app web Workfront:

{{step1-to-requests}}

1. (Facoltativo e condizionale) Select l&#39;impostazione **Passa alla nuova esperienza** in alto a destra dello schermo.

1. (Condizionale) Se utilizzi l&#39;esperienza di richiesta legacy, fai clic su **Nuova richiesta** nell&#39;angolo superiore destro della pagina.

   >[!TIP]
   >
   >* È possibile accedere all’opzione Nuova richiesta da qualsiasi sezione nell’area Richieste.
   >* L’opzione Nuova richiesta non è attiva quando non disponi dell’accesso per creare problemi.

   Viene visualizzata la casella **Nuova richiesta**.

1. (Condizionale) Se hai scelto la nuova esperienza, effettua una delle seguenti operazioni:

   * Select uno dei percorsi o moduli della coda di richieste Workfront
   * Fai clic sulla casella di conversazione nella parte superiore della pagina
   * <span class="preview">Nell&#39;ambiente di anteprima, fare clic su **Richiesta** nella casella di conversazione.</span>

     Quando si fa clic sulla casella di conversazione, viene visualizzato un elenco a discesa che mostra le code e i moduli utilizzati più di recente. Select one dall&#39;elenco oppure iniziare a digitare e selezionare la coda o il modulo quando viene visualizzato.

     >[!TIP]
     >
     >L&#39;elenco include sia le code di richieste di Workfront che i moduli di richiesta di Workfront Planning.

1. (Condizionale) Se hai scelto la nuova esperienza, seleziona i gruppi di argomenti e gli argomenti della coda e continua ad aggiornare il modulo.

   Nell&#39;esperienza precedente, fare clic all&#39;interno del campo **Tipo di richiesta** ed eseguire una delle operazioni seguenti:

   * Dalla sezione **Percorsi recenti**, seleziona un percorso utilizzato di recente per aprire una coda di richieste. Un percorso include la coda delle richieste, i gruppi di argomenti e l&#39;argomento della coda a cui hai inviato di recente. Per impostazione predefinita, vengono visualizzati gli ultimi tre percorsi.

     >[!NOTE]
     >
     >Workfront salva un percorso solo quando è stata effettivamente inviata una richiesta. Non crea percorsi per le richieste di bozze.

     ![Elenco di percorsi recenti e code di richieste durante l&#39;immissione di una nuova richiesta](assets/list-of-recent-paths-and-request-queues-when-entering-new-request-nwe-350x295.png)

   * Dalla sezione **Code di richieste**, seleziona una coda di richieste.
   * Per cercare una coda di richieste, immetti una parola chiave che appartiene a un percorso a cui si è effettuato l’accesso in precedenza.

     Ad esempio, se disponi di una coda di richieste denominata &quot;Help Desk&quot; con un Topic Group denominato &quot;Location&quot; e un Queue Topic denominato &quot;Remote&quot;, puoi digitare &quot;remote&quot; e tutte le code di richieste che contengono &quot;remote&quot; in qualsiasi elemento del loro percorso vengono visualizzate.

     >[!TIP]
     >
     >Quando si digita un nome che contiene un carattere speciale, la coda di richieste, l&#39;argomento della coda o il gruppo di argomenti vengono visualizzati anche se si omette di digitare il carattere.

     ![Richiedi risultati ricerca coda con risultati evidenziati](assets/request-queue-search-findings-with-highlighted-results-350x210.png)

     L’elenco delle code di richieste disponibili e dei percorsi recenti viene aggiornato in modo dinamico, includendo solo i percorsi che contengono la parola chiave evidenziata nei risultati.

     I risultati della ricerca vengono visualizzati nelle seguenti aree:

     <table style="table-layout:auto"> 
      <col> 
      <col> 
      <tbody> 
       <tr> 
        <td role="rowheader">Code di richieste</td> 
        <td>Code di richieste che contengono la parola chiave nel nome</td> 
       </tr> 
       <tr> 
        <td role="rowheader">Percorsi delle richieste</td> 
        <td> <p>Percorsi (che includono code di richieste, gruppi di argomenti, argomenti della coda) che contengono la parola chiave in uno qualsiasi dei nomi dei relativi elementi</p> </td> 
       </tr> 
      </tbody> 
     </table>

   >[!TIP]
   >
   >* Per impostazione predefinita, le prime 200 code di richieste vengono visualizzate in ordine alfabetico.
   >* Il nome della coda di richieste è il nome del progetto che è stato pubblicato come coda di richieste di aiuto.
   >* La descrizione del progetto configurato come coda di richieste selezionata viene visualizzata a destra del nome della coda di richieste.
   >   
   >Per ulteriori informazioni su come pubblicare un progetto come coda di richieste di aiuto, vedere l&#39;articolo [Creare una coda di richieste](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md).

1. (Condizionale) Se invii la richiesta dalla nuova esperienza di richiesta e la tua organizzazione consente **Compilazione modulo** basata su AI, puoi caricare documenti, e-mail o collegamenti ad altri oggetti (progetto, attività o problemi) come richiesto. IA utilizza questi elementi per compilare il modulo e puoi accettare o rifiutare i suggerimenti di IA prima di inviare la richiesta.


   Per istruzioni, consulta [Utilizzare il riempimento del modulo basato su IA per compilare una richiesta utilizzando prompt o documenti](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).

1. Nel modulo **Nuova richiesta** eseguire una delle operazioni seguenti:

   * (Facoltativo) Select una bozza disponibile dal messaggio di notifica visualizzato nel campo Tipo di richiesta.

     Questa area viene visualizzata solo se prima sono state salvate delle bozze senza inviarle.

     Per impostazione predefinita vengono visualizzate le tre bozze più recenti di tre diversi argomenti della coda.

     ![Nuove bozze dopo la rimozione della nuova area di richiesta](assets/new-drafts-after-new-request-area-was-removed-350x162.png)

   * Inizia a immettere una nuova richiesta nella coda selezionata.

     Una nuova bozza viene salvata automaticamente nella sezione **Bozze** dopo aver iniziato a immettere le informazioni per la nuova richiesta e aver assegnato alla richiesta un nome nel campo Oggetto.

1. (Facoltativo) Se la Coda richieste include Gruppi di argomenti, seleziona il nome del Gruppo di argomenti nel primo campo a discesa. In caso contrario, selezionare un argomento coda.

   >[!TIP]
   >
   >Quando passi il cursore su un Topic Group (Gruppo di argomenti) o su un Queue Topic (Argomento coda), il campo Description (Descrizione) viene visualizzato a destra. Contiene informazioni aggiuntive sul gruppo di argomenti o sull&#39;argomento della coda.
   >
   >
   >![Mostra la descrizione dell&#39;argomento della coda durante l&#39;invio della richiesta](assets/show-description-on-queue-topic-when-submitting-request-nwe-350x81.png)
   >

   Nella coda richieste è possibile incorporare fino a 10 livelli di gruppi di argomenti.\
   Per ulteriori informazioni sulla creazione di gruppi di argomenti, vedere l&#39;articolo [Creare gruppi di argomenti](../../../manage-work/requests/create-and-manage-request-queues/create-topic-groups.md). Per ulteriori informazioni sulla creazione degli argomenti della coda, vedere l&#39;articolo [Creare argomenti della coda](../../../manage-work/requests/create-and-manage-request-queues/create-queue-topics.md).

   >[!TIP]
   >
   >Se avete selezionato una bozza o un percorso precedente, i gruppi di argomenti e gli argomenti della coda sono già selezionati. Se necessario, puoi selezionarne uno diverso.

1. A seconda dei campi abilitati dall&#39;amministratore di Workfront nella sezione **Nuovi campi problema** della scheda secondaria **Dettagli coda** del progetto, quando si invia una nuova richiesta è possibile che siano presenti i campi seguenti:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader"><strong>Oggetto</strong> </td> 
      <td>Specifica un nome per la richiesta. Questo è un campo obbligatorio.</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Descrizione</strong> </td> 
      <td>Specifica una descrizione per la richiesta.</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>URL</strong> </td> 
      <td> <p>Specifica un URL che potrebbe essere correlato alla richiesta.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Priorità</strong> </td> 
      <td> <p>Specifica una priorità per la richiesta. La priorità deve definire la velocità con cui pensi che questa richiesta debba essere risolta. Le opzioni predefinite sono: </p> 
       <ul> 
        <li>Nessuno</li> 
        <li>Basso </li> 
        <li>Normal</li> 
        <li>Alta</li> 
        <li>Urgente</li> 
       </ul> <p>L’amministratore di sistema può modificare i nomi delle priorità.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Gravità</strong> </td> 
      <td> <p>Specifica la gravità della richiesta. La gravità deve definire l’impatto di questa richiesta sul lavoro nel caso non venga risolta in tempo. Le opzioni predefinite sono:</p> 
       <ul> 
        <li>Cosmetico</li> 
        <li>Causa Confusione</li> 
        <li>Bug con workaround</li> 
        <li>Bug senza workaround</li> 
        <li>Errore Fatale</li> 
       </ul> <p>L’amministratore di sistema può modificare i nomi delle gravità.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Contatto principale</strong> </td> 
      <td>Il contatto principale di una richiesta viene impostato automaticamente su di te, in quanto sei la persona che risponde a tutte le domande relative alla richiesta. Tuttavia, puoi modificarlo in qualsiasi altro utente di Workfront.</td> 
     </tr> 
     <tr data-mc-conditions="QuicksilverOrClassic.Quicksilver"> 
      <td role="rowheader"><strong>Assegnazioni</strong> </td> 
      <td> <p><span>Specificare il nome di un utente attivo, una mansione o un team a cui assegnare la richiesta.</span> </p> <p>È possibile specificare un solo team.</p>

   <p> A seconda di come è stata impostata la coda di richieste, è possibile assegnare solo uno o due tipi di risorse alla richiesta, anziché tutti e tre (ad esempio, è possibile assegnare la richiesta solo agli utenti).</p>

   <p>Se alla coda di richieste è associata anche una regola di instradamento che instrada automaticamente la richiesta a un tipo diverso di risorsa (ad esempio, un team), la richiesta viene assegnata sia all'entità specificata manualmente durante l'invio della richiesta (utenti) sia alla risorsa specificata nella regola di instradamento (team). </p>

   <p> Per ulteriori informazioni, consulta i seguenti articoli:</p> 
      <ul> 
      <li> <p><a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">Creare una coda di richieste</a> </p> </li> 
      <li> <p><a href="../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md" class="MCXref xref">Crea regole di routing</a> <br> </p> </li> 
      </ul> </p>

   <p><span>È consigliabile utilizzare le regole di routing per le code di richieste in modo che possano essere instradate automaticamente alle risorse appropriate.</span> </p> </td> 
     </tr>

   <tr> 
      <td role="rowheader"><strong>Ore pianificate</strong> </td> 
      <td> <p>Stimare quante ore occorrerebbe per completare la richiesta.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Data inizio pianificata</strong> </td> 
      <td> <p>Specifica la data di inizio dei lavori per questa richiesta.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Data di completamento Pianificata</strong> </td> 
      <td>Specifica la data in cui desideri risolvere la richiesta.</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Stato</strong> </td> 
      <td>Lo stato predefinito di una nuova richiesta è "Nuovo". È possibile che l'amministratore di sistema abbia modificato il nome di questo stato. Puoi anche cambiare lo stato da questo menu a discesa.</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Documenti</strong> </td> 
      <td> <p>Aggiungi documenti alla tua richiesta. </p> <p> A seconda della configurazione della coda di richieste, la sezione Documenti potrebbe essere visualizzata prima o dopo i campi personalizzati. </p> <p>I documenti caricati su Workfront vengono memorizzati per 24 ore in una bozza di richiesta. Successivamente, è necessario ricollegarli quando si torna alla modifica e si invia la bozza. I documenti collegati da unità esterne vengono salvati in modo permanente nella bozza. </p> 
      <p>A seconda del tipo di archiviazione dei documenti selezionato dall’amministratore di Workfront per l’ambiente in uso, i documenti allegati alle richieste vengono aggiunti ai seguenti elementi:</p>
      <ul><li>Per le richieste che utilizzano l’archiviazione Workfront, i documenti vengono aggiunti alla sezione Documenti della richiesta appena creata.</li>
      <li>Per le richieste che utilizzano l’archiviazione cloud di Adobe, i documenti vengono aggiunti a una nuova cartella con lo stesso nome della richiesta, automaticamente aggiunta alla richiesta durante il processo di invio. </li></ul>
      <p>L'istanza di Workfront potrebbe non disporre di entrambi i tipi di archiviazione dei documenti.</p>
      <p>Il tipo di archiviazione problema e richiesta viene ereditato dal progetto. </p>
      <p>Per ulteriori informazioni, vedere <a href="/help/quicksilver/manage-work/projects/manage-projects/manage-documents-on-projects.md">Panoramica sulla gestione dei documenti per progetti e oggetti correlati</a>.</p> 
      </td> 
     </tr> 
    </tbody> 
   </table>

1. (Facoltativo) Se l’amministratore di Workfront ha associato un modulo personalizzato alla coda richieste o all’argomento Coda, specifica i campi all’interno del modulo personalizzato.

   I moduli personalizzati sono diversi per ogni istanza di Workfront.

1. (Facoltativo e condizionale) In qualsiasi momento durante l&#39;immissione della richiesta, fare clic su [!UICONTROL **Elimina bozza**] per eliminare la bozza creata automaticamente. In questo modo viene eliminata la bozza che non può essere recuperata. Viene visualizzato un messaggio di conferma per confermare l’eliminazione della bozza.

1. (Facoltativo) Fai clic su [!UICONTROL **Annulla**] nel messaggio di conferma se desideri ripristinare l&#39;azione e mantenere la bozza.

1. Esegui una delle operazioni seguenti:

   * Fare clic su **Invia** per inviare la richiesta. La richiesta viene salvata nella sezione Inviata. A seconda della Regola di indirizzamento della Coda richieste, questa richiesta potrebbe essere indirizzata a un progetto diverso da quello designato come Coda richieste. Per informazioni sulle regole di routing, vedere [Creare regole di routing](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md).

     Oppure

     Fai clic su **Chiudi** se non sei ancora pronto per inviarlo e potresti tornare indietro e terminarlo in un secondo momento. La richiesta viene salvata nella sezione Bozze e sarà disponibile al prossimo invio di una richiesta per questa coda di richieste.

     ![Pulsante Invia, chiudi, elimina bozza nella nuova richiesta](assets/nwe-submit-close-discard-draft-buttons-on-new-request-350x340.png)

   Quando inviate la richiesta, la bozza viene eliminata automaticamente e non può essere ripristinata.

   Le richieste inviate sono elencate nella sezione **Inviate** dell&#39;area Richieste, quando si utilizza l&#39;esperienza legacy. Se utilizzi la nuova esperienza, le richieste inviate da Workfront vengono visualizzate nell’elenco delle richieste.

   >[!NOTE]
   >
   >Per quanto riguarda l’elenco delle richieste nella nuova esperienza richiedente, considera quanto segue:
   >
   >* È possibile filtrare l&#39;elenco per tipo di oggetto.
   >
   >* Le bozze si trovano nello stesso elenco delle richieste inviate.

   Per informazioni sulla gestione delle richieste in arrivo, vedere l&#39;articolo [Gestione delle richieste del team e del lavoro](../../../people-teams-and-groups/work-with-team-requests/manage-work-and-team-requests.md).

   Per informazioni sull&#39;individuazione delle richieste inviate o bozze, vedere anche [Visualizza richieste inviate](../../../manage-work/requests/create-requests/locate-submitted-requests.md).

## Creare richieste dall’esterno di Workfront

È possibile condividere un collegamento diretto a una coda di richieste quando si invia una nuova richiesta e incorporarla in altre applicazioni. Gli utenti che accedono a questo collegamento dal web o da altre applicazioni devono inoltre aver effettuato l’accesso con un account Workfront attivo per poter accedere a questa coda e inviare richieste.

Per informazioni, vedere [Condividere un collegamento a una coda di richieste](../../../manage-work/requests/create-requests/share-link-to-request-queue.md).

## Creare le richieste inviando un’e-mail a Workfront

Se la Coda richieste è abilitata a ricevere le richieste tramite e-mail, puoi inviare le richieste tramite e-mail direttamente all’indirizzo e-mail associato alla Coda richieste.

Il corpo del testo dell’e-mail viene aggiunto come descrizione della richiesta.

>[!NOTE]
>
>La formattazione di HTML viene rimossa quando la richiesta entra in Workfront, ma le firme e il contenuto del thread di risposta esistente non vengono rimossi e vengono visualizzati nella descrizione della richiesta.

Per informazioni su come consentire a una coda richieste di ricevere richieste tramite e-mail, vedere [Consentire agli utenti di inviare un problema tramite e-mail a un progetto della coda richieste](../../../manage-work/requests/create-requests/enable-email-issues-into-projects.md).

## Creare richieste tramite l’app mobile di Workfront

Puoi inviare richieste utilizzando l’app mobile sul tuo smartphone. Puoi creare una nuova richiesta e inviarla alle code di richieste a cui hai accesso e che potrai visualizzare nell’applicazione web.

Per informazioni sull’invio delle richieste tramite l’app mobile, consulta la sezione Richieste negli articoli:

* [Adobe Workfront per Android](../../../workfront-basics/mobile-apps/using-the-workfront-mobile-app/workfront-for-android.md#requests)
* [Adobe Workfront per iOS](../../../workfront-basics/mobile-apps/using-the-workfront-mobile-app/workfront-for-ios.md#requests)

## Creare richieste da altre applicazioni

Puoi inviare richieste utilizzando qualsiasi applicazione integrata con Workfront:

* Puoi creare un’integrazione personalizzata tra Workfront e un’altra applicazione che ti consenta di inviare richieste a Workfront dall’altra applicazione.\
  Per ulteriori informazioni sulle integrazioni Workfront personalizzate, vedere l&#39;articolo [Integrazioni Adobe Workfront](../../../administration-and-setup/configure-integrations/workfront-integrations-1.md).

## Creare richieste utilizzando un modulo di richiesta Workfront Planning

È possibile aggiungere una richiesta di Workfront Planning utilizzando un modulo di richiesta Planning. L&#39;aggiunta di richieste di Workfront Planning può creare record di Planning, se il modulo di richiesta è approvato o non richiede l&#39;approvazione.

Per poter inviare richieste Planning, l&#39;organizzazione deve acquistare un pacchetto Workfront Planning.

Per ulteriori informazioni, consulta:

* [Crea e gestisci un modulo di richiesta in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).
* [Inviare le richieste di Adobe Workfront Planning per creare record](/help/quicksilver/planning/requests/submit-requests.md).

## Individuare le richieste inviate

Per informazioni sull&#39;individuazione delle richieste inviate o bozze, vedere [Visualizza richieste inviate](../../../manage-work/requests/create-requests/locate-submitted-requests.md).
