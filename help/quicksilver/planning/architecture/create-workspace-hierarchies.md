---
title: Creare gerarchie Workspace
description: In qualità di responsabile dell'area di lavoro, puoi creare più gerarchie di aree di lavoro tra i tipi di record in Adobe Workfront Planning. Dopo aver connesso i tipi di record in un'area di lavoro e aver creato una gerarchia, i tipi di record vengono connessi tra loro, con un tipo di record designato come padre e fino a 3 altri tipi di record configurati come figli.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 2f83c427-4439-499d-a0b2-fc8630552cae
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/SrMrI5ZjxxF1E40TcOgwNjTwWUMpQ3EeXREFjDmr45E'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '973'
ht-degree: 2%
---
# Creare gerarchie di aree di lavoro

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>    

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

In qualità di responsabile dell&#39;area di lavoro, in Adobe Workfront Planning è possibile creare più gerarchie di aree di lavoro tra tipi di record.

Dopo aver connesso i tipi di record all&#39;interno di un&#39;area di lavoro, è possibile creare una gerarchia che organizzi tali connessioni.

Le gerarchie organizzano i tipi di record e di oggetti in relazioni padre-figlio e possono contenere fino a 4 tipi di oggetto ciascuno. Puoi creare fino a 5 gerarchie in un’unica area di lavoro.

Se non esiste già una connessione tra due tipi di record, è possibile crearla durante l&#39;impostazione della gerarchia. Una volta definita, la gerarchia stabilisce un percorso strutturato tra tipi di record correlati all’interno dell’area di lavoro.

Le gerarchie generano breadcrumb <!--<span class="preview"> and hierarchy maps </span>--> per i rispettivi record visualizzati nelle intestazioni. In questo modo, gli utenti sanno dove si trovano nella gerarchia in qualsiasi fase del flusso di lavoro.

Per informazioni generali sulle gerarchie e sulle breadcrumb, vedere [Panoramica sulle gerarchie e sulle breadcrumb](/help/quicksilver/planning/architecture/hierarchy-and-breadcrumb-overview.md).

<!--
<div class="preview">

For information about record hierarchies, see [Manage the record page layout](/help/quicksilver/planning/records/manage-the-record-page.md). 

</div>
-->

## Requisiti di accesso

+++ Espandere per visualizzare i requisiti di accesso per eseguire i passaggi descritti in questo articolo:  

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
   </td> </tr>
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
   <td>   <p>Gestire le autorizzazioni per un’area di lavoro</p>  
   <p>Gli amministratori di sistema dispongono delle autorizzazioni per tutte le aree di lavoro, incluse quelle non create</p>  </td> 
  </tr>  
</tbody> 
</table>

Per ulteriori informazioni sui requisiti di accesso a Workfront, vedere [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Creare una gerarchia di workspace

{#step1-to-planning}

1. Fai clic su una scheda dell’area di lavoro.
1. Fai clic sul menu **Altro** ![Altro menu](assets/more-menu.png) a destra del nome dell&#39;area di lavoro, quindi fai clic su **Impostazioni**.
Per impostazione predefinita, viene aperta la sezione **Gerarchie**.
1. Fai clic su **Nuova gerarchia** nell&#39;angolo superiore destro della pagina **Gerarchie**.
1. Fare clic su **Aggiungi oggetto** e selezionare un tipo di oggetto dal menu a discesa. Questo sarà il primo tipo di oggetto nella gerarchia. <!--logged bug to correct to "Add object type"-->

   Il primo tipo di oggetto può essere solo un tipo di record di Planning.

   I progetti Workfront non possono essere selezionati come padri di altri tipi di oggetto in una gerarchia.

1. Fai clic su **Aggiungi oggetto** per aggiungere un secondo tipo di oggetto, che è il primo figlio nella gerarchia, quindi seleziona un altro tipo di oggetto nel menu a discesa.
Ogni tipo di oggetto aggiuntivo diventa figlio dei tipi di oggetto precedenti.

   ![Nuova casella della gerarchia senza campo selezionato](assets/new-hierarchy-modal-without-connecte-fielf-selected.png)

1. Fare clic su **Campo connesso a Select** per indicare quale campo connette i due oggetti.
1. (Condizionale) Se sono presenti più campi di connessione, selezionane uno dall’elenco,

   Oppure

   Fare clic su **Aggiungi nuova connessione** per aggiungere un nuovo campo connessione.

   In questo modo viene creato un campo di connessione dal tipo di record utilizzato come padre e un campo di connessione corrispondente dal tipo di record utilizzato come figlio.

   Se stai creando una connessione a progetti Workfront, non viene creato alcun campo nel progetto.

1. (Condizionale) Se non sono disponibili campi connessi, fare clic su **Crea connessione** e aggiungere una nuova connessione, quindi fare clic su **Salva**.

1. (Condizionale) Se stai aggiungendo una nuova connessione, effettua le seguenti operazioni:

   1. Aggiungi un nome per il campo connesso nella casella **Nome**.
   1. Select dai seguenti tipi di connessione:

      * **Molti a molti**
      * **Uno a molti**
      * **Molti a uno**
      * **Uno a uno**

   1. Select uno dei seguenti tipi di aspetto dei record:

      * **Nome e immagine**
      * **Nome**
      * **Immagine**

      Per ulteriori informazioni, vedere [Connetti tipi di record](/help/quicksilver/planning/architecture/connect-record-types.md).

   1. Fai clic su **Salva**.

1. (Condizionale) Se il campo **Crea campo corrispondente nel tipo di record collegato** non è stato selezionato al momento della creazione del campo connesso, viene visualizzato un errore e occorre prima effettuare le seguenti operazioni: <!--check back on these steps; this is supposed to be seamless, but now you have to abandon creating a hierarchy to do this-->

   1. Fare clic su **Annulla** nella casella **Nuova gerarchia**.
   1. Fare clic sulla freccia indietro a sinistra del nome dell&#39;area di lavoro, quindi fare clic sulla scheda del tipo di record che si desidera scegliere come padre.
   1. Apri la visualizzazione tabella del tipo di record selezionato nel passaggio precedente, quindi vai al campo connessione con il tipo di oggetto che desideri utilizzare come figlio, passa il puntatore sull&#39;intestazione della colonna, quindi fai clic sul campo **Modifica**.
   1. Attiva l&#39;impostazione **Crea campo corrispondente nel tipo di record collegato**, quindi fai clic su **Salva**.
   1. Torna all&#39;area **Impostazioni** dell&#39;area di lavoro e fai di nuovo clic su **Nuova gerarchia**, quindi segui i passaggi per creare una gerarchia.

1. (Facoltativo) Continua ad aggiungere fino a 4 tipi di oggetto alle gerarchie seguendo la procedura descritta sopra. È possibile aggiungere prima tutti i tipi di oggetto e quindi i campi di connessione tra di essi.
1. (Facoltativo) Fai clic sull&#39;icona **Rimuovi** ![Rimuovi icona](assets/minus-icon.png) per rimuovere una connessione.
1. Fai clic su **Salva** per salvare la gerarchia.

   >[!TIP]
   >
   >Il pulsante **Salva** è inattivo se non sono presenti tutti i campi connessi.

   Si verificano le seguenti situazioni:

   * La gerarchia viene aggiunta alla sezione **Gerarchie** dell&#39;area di lavoro.
   * I record che popolano i campi di connessione visualizzano tutte le connessioni nelle relative breadcrumb quando si passa alla pagina di un record.

   <!--
   <div class="preview">

   * The hierarchy map is created for the record's Connections page. For information, see [Manage the record page layout](/help/quicksilver/planning/records/manage-the-record-page.md).
   
   </div>
   -->

   >[!NOTE]
   >
   >È possibile collegare un record da un tipo di record figlio a un massimo di 10 record da un tipo di record padre.
   >
   >Per ulteriori informazioni, vedere [Panoramica della gerarchia e delle breadcrumb](/help/quicksilver/planning/architecture/hierarchy-and-breadcrumb-overview.md).

1. (Facoltativo) Passa il puntatore del mouse su una gerarchia, quindi fai clic sul menu **Altro**.

   ![Menu Altro gerarchia espanso](assets/hierarchy-more-menu-expanded.png)

1. Fare clic su una delle seguenti opzioni:

   * **Modifica**: apre la casella **Modifica gerarchia** in cui è possibile apportare modifiche.
   * **Elimina**: la gerarchia verrà eliminata definitivamente. Non è possibile recuperare le gerarchie eliminate. I campi di connessione non vengono eliminati.

1. (Facoltativo) Fare clic sul nome dell&#39;ultimo tipo di record nella gerarchia, quindi sul nome di un record nella visualizzazione del tipo di record. Verrà aperta la pagina dei dettagli del record. Trovare la gerarchia creata nel breadcrumb di un record nella parte superiore della pagina del record.

   Per ulteriori informazioni, vedere [Gestire il layout della pagina record](/help/quicksilver/planning/records/manage-the-record-page.md).





