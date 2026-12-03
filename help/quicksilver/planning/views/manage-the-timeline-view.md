---
title: Gestire la vista timeline
description: Accedere e modificare i record in una vista timeline nella pagina Tipo di record di Adobe Workfront Planning. Questo articolo descrive come creare una vista timeline e modificarne o eliminarne una esistente. Personalizza la timeline con filtri, raggruppamenti e impostazioni. Utilizzare la funzione Raggruppamento per visualizzare i record connessi.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: f348af7f-5bb9-4d88-9bcb-3bef7e8892dd
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/LLfVzbK4pCfwB24Hbf9hx0m-xKMVwuDGBP1l-Kxy6Oo'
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 57c4c4bfe458a186975bed0ef048e4001ee54f83
workflow-type: tm+mt
source-wordcount: '5209'
ht-degree: 2%
---
# Gestire la vista timeline

<!--remove Production and Preview references at release-->

<span class="preview">Le informazioni evidenziate in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti. Dopo il rilascio in anteprima, le stesse funzioni sono disponibili mensilmente nell’ambiente di produzione per i clienti che hanno abilitato i rilasci rapidi. </span>

<span class="preview">Per informazioni sulle versioni rapide, vedere [Abilitare o disabilitare le versioni rapide per l&#39;organizzazione](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

È possibile visualizzare i record in una vista timeline quando si accede alla pagina del tipo di record in Adobe Workfront Planning.

Per informazioni sulle visualizzazioni record, vedere [Gestione visualizzazioni record](/help/quicksilver/planning/views/manage-record-views.md).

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
   </td> </tr>

<tr> 
   <td role="rowheader"><p>Licenza di Adobe Workfront</p></td> 
   <td><p>Luce flusso di lavoro o superiore</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licenza Adobe Planning</p></td> 
   <td><p> Planning Standard per creare ed eliminare viste</p>
   <p>Collaboratore Planning o versione successiva per aggiornare gli elementi della vista</p>
   <p><b>NOTA</b><p>
   <p>Non tutti i clienti dispongono di licenze di Planning Contributor</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Configurazione del livello di accesso</p></td> 
   <td> <p>È necessario aggiungere sia un flusso di lavoro che un tipo di licenza Planning al livello di accesso quando si dispone sia di un flusso di lavoro che di un pacchetto Planning</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Autorizzazioni sugli oggetti</p></td> 
   <td>   <p>Gestire le autorizzazioni per una visualizzazione</p>  
   <p>Autorizzazioni di visualizzazione a una visualizzazione per modificare temporaneamente le impostazioni di visualizzazione o per duplicarla</p> </td> 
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
    <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td><p> Standard to create and delete views</p>
   <p>Contributor or higher to update view elements</p>
   <p>Workfront Planning is not available for legacy Workfront licenses</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>   <p>Manage permissions to a view</p>  
   <p>View permissions to a view to temporarily change the view settings or to duplicate it</p> </td> 
  </tr> 
<tr>
   <td role="rowheader"><p>Layout template</p></td>
   <td> Users with a Light or Contributor license must be assigned a layout template that includes Planning.
   <p>Standard users and System Administrators have the Planning areas enabled by default.</p></div></li></ul>
</td>
  </tr>
</tbody> 
</table>
-->

## Gestire una vista timeline {#manage-a-timeline-view}

Durante la creazione di una vista timeline, tutti i record del tipo di record selezionato vengono visualizzati in una timeline cronologica.

Considera i seguenti aspetti:

* È possibile creare una visualizzazione Sequenza temporale solo se a un tipo di record sono associati almeno due campi data. Se a un tipo di record è associato uno o nessun campo data, l&#39;opzione della visualizzazione Timeline non è disponibile.

  Durante la creazione di una vista timeline, puoi scegliere uno dei seguenti campi di data:

  * Registra date
  * Registra campi generati dal sistema: Data di creazione, Data ultima modifica
  * Ricercare le date dai tipi di oggetto o record connessi (solo quando è stato aggiunto un aggregatore per tali date quando sono stati collegati i tipi di oggetto o record)
* A seconda delle date associate ai record, alcuni record potrebbero non essere visualizzati nella visualizzazione della sequenza temporale nei seguenti scenari:

  * Quando le date di inizio e fine non hanno valori
  * Quando le date di inizio o fine non hanno valore
  * Quando la data di inizio è successiva alla data di fine

Per gestire una vista timeline:

1. Passare alla pagina del tipo di record per la quale si desidera visualizzare la sequenza temporale.
1. Creare una visualizzazione timeline come descritto nell&#39;articolo [Gestire le visualizzazioni record](/help/quicksilver/planning/views/manage-record-views.md).

   ![Esempio di visualizzazione della sequenza temporale](assets/timeline-view-example.png)

   Per impostazione predefinita, i record associati al tipo di record selezionato vengono visualizzati come barre in un indicatore cronologico e vengono ordinati automaticamente in ordine cronologico rispetto alla data di inizio.

   <span class="preview">Per impostazione predefinita vengono visualizzati i primi 1000 record. I record aggiuntivi continuano a essere visualizzati durante lo scorrimento della pagina, in batch di 1000.</span>

   <span class="preview">Il numero totale di record viene visualizzato a sinistra della casella di ricerca rapida, nell&#39;angolo superiore destro della tabella.</span>

   <!-- must check here to see if the timeline is not getting the same button at the bottom of the page that says "Load more" like the calendar view-->

   >[!TIP]
   >
   >    L&#39;ordinamento automatico dei record nella timeline non è visibile nella visualizzazione Compatta.

1. (Condizionale) Se l’amministratore ha abilitato i trimestri personalizzati e Workfront rileva problemi nella configurazione dei trimestri personalizzati, potresti ricevere un avviso all’apertura della visualizzazione della timeline.

   Esistono i seguenti scenari:

   * Se sono stati rilevati spazi vuoti o sovrapposizioni tra le date dei trimestri, potresti ricevere una notifica che indica che ora è possibile impostare i trimestri personalizzati e che potrebbe essere necessario modificarli.

     ![Notifica trimestri personalizzati mancante o intervalli tra i trimestri](assets/custom-quarter-notification-missing-or-gaps.png)

     >[!TIP]
     >
     >Questo messaggio dovrebbe essere visualizzato immediatamente dopo gli acquisti dell’organizzazione Pianificazione e trimestri personalizzati erano già abilitati prima dell’acquisto. Le sovrapposizioni e gli spazi tra i trimestri non sono consentiti dopo l&#39;abilitazione di Workfront Planning per l&#39;organizzazione.

   * Se i trimestri sono stati impostati parzialmente e mancano alcuni mesi all&#39;interno dello stesso anno, quando si scorre potrebbe essere visualizzata una notifica per indicare i trimestri mancanti in cui è necessario impostare il resto dell&#39;anno con i trimestri mancanti.

   ![Messaggio originale trimestri personalizzati mancante nella visualizzazione della sequenza temporale](assets/missing-custom-quarters-original-message-on-timeline-view.png)

   I messaggi di avviso relativi ai trimestri personalizzati vengono visualizzati una volta per ogni utente.

   >[!NOTE]
   >
   >Se il trimestre personalizzato non viene salvato correttamente, nella visualizzazione della timeline vengono visualizzati i trimestri classici.
   >Dopo aver impostato i trimestri personalizzati nell&#39;area Configura, nella vista timeline vengono visualizzati i trimestri personalizzati anziché quelli classici.
   >Per informazioni, vedere [Abilitare trimestri e settimane personalizzati](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

1. (Condizionale) Se sei un amministratore di Workfront, fai clic su **Vai al programma di installazione** per configurare i trimestri. In caso contrario, fare clic su **OK** e chiedere all&#39;amministratore di Workfront di impostare i trimestri personalizzati.

   >[!TIP]
   >
   >Il pulsante Vai all&#39;installazione viene visualizzato solo per l&#39;amministratore di Workfront.

1. (Facoltativo e condizionale) Quando il nome del record viene troncato, posizionare il puntatore del mouse su una barra dei record per visualizzare il nome completo del record e le informazioni aggiuntive. Per informazioni sull&#39;impostazione del troncamento della barra dei record nella sequenza temporale, vedere la sezione [Modificare le impostazioni della visualizzazione della sequenza temporale](#edit-the-timeline-view-settings) in questo articolo.

1. Per spostarsi nella timeline, effettuate una delle seguenti operazioni:

   * Fate clic sulle icone sinistra e destra nell&#39;angolo superiore sinistro oppure utilizzate lo scorrimento orizzontale per spostarvi avanti e indietro nella timeline. L’aggiornamento della pagina mantiene l’intervallo di tempo selezionato.
   * Fai clic su **Oggi** nell&#39;angolo superiore destro per centrare la timeline fino alla data odierna.
   * Select una delle seguenti opzioni del menu a discesa intervallo di tempo per aggiornare gli incrementi di tempo e la visualizzazione:

     * **Anno**: visualizza trimestri e mesi con indicazione dell&#39;anno.
     * **Trimestre**: visualizza mesi e settimane con indicazione del trimestre.
     * **Mese**: visualizza settimane e giorni.

     Per impostazione predefinita, la visualizzazione della timeline mostra le settimane personalizzate in base ai trimestri classici. Se l’amministratore di Workfront attiva Trimestri personalizzati e Settimane personalizzate nell’area Configura, la visualizzazione della timeline mostra i trimestri e le settimane personalizzati nelle modalità Trimestre e Mese.

     Per informazioni, vedere [Abilitare trimestri e settimane personalizzati](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).



1. (Facoltativo) Fare clic su **Passa alla visualizzazione compatta** per visualizzare i record le cui date non si intersecano sulla stessa riga. <!--check to see if they updated the name of the setting here-->
1. (Condizionale) Se hai cambiato la modalità in **Compatta**, fai clic su **Passa alla visualizzazione Standard** per visualizzare i record in righe separate. L&#39;opzione **Standard** è quella predefinita.  <!--check to see if they updated the name of the setting here-->

1. Per trovare rapidamente i record che corrispondono a una parola chiave, eseguire le operazioni seguenti:

   1. Fai clic sull&#39;icona **Ricerca** ![Icona Ricerca](assets/search-icon.png) e inizia a digitare una parola chiave associata a qualsiasi campo di un record visualizzato sullo schermo.

      Il numero di corrispondenze corrette viene visualizzato accanto all’elemento di ricerca e viene evidenziato il record con la corrispondenza corretta.

      <span class="preview">Il numero totale di record visualizzati a sinistra della casella di ricerca viene sostituito dal numero di record trovati nella ricerca. </span>

      ![Casella di ricerca e visualizzazione della sequenza temporale dei risultati](assets/search-box-and-results-timeline-view.png)

      È possibile utilizzare qualsiasi parola o carattere speciale visibile sullo schermo.

      Non è possibile utilizzare parole chiave associate a campi che non vengono visualizzati nella visualizzazione timeline.

      >[!TIP]
      >
      ><span class="preview">La ricerca rapida funziona per tutti i record e non solo per quelli attualmente visualizzati nella pagina. Vengono visualizzati 1000 record per impostazione predefinita. Fai clic su **Carica altri** per visualizzare altri record trovati nella ricerca rapida. </span>

   1. Premi Invio sulla tastiera per passare al successivo campo trovato.
   1. (Facoltativo) Se sono presenti più corrispondenze, fare clic sulle frecce su e giù a destra della parola chiave di ricerca per trovare tutte le corrispondenze nella tabella.
   1. Fare clic sull&#39;icona **x** nella casella di ricerca per deselezionare la parola chiave di ricerca.

1. (Facoltativo) Fai clic sull&#39;icona **Schermo intero** ![Icona Apri schermo intero](assets/open-full-screen-icon.png) per aprire la visualizzazione a schermo intero, quindi sull&#39;icona **Esci da schermo intero** ![Icona Esci da schermo intero](assets/exit-full-screen-icon.png) o Esc sulla tastiera per uscire dallo schermo intero.

1. (Facoltativo) Fai clic su **Raggruppamento** per visualizzare i record connessi nella timeline.

   Per informazioni, vedere la sezione [Utilizzare la funzionalità di raggruppamento per visualizzare i record connessi nella visualizzazione della sequenza temporale](#break-down-connected-records-in-the-timeline-view) in questo articolo.
1. Per creare record nella vista timeline o modificare le date, effettuare una delle seguenti operazioni:

   * Fare doppio clic in un punto qualsiasi della timeline per creare un record.

     Per informazioni, vedere [Creare record](/help/quicksilver/planning/records/create-records.md).

   >[!TIP]
   >
   >Non è possibile fare doppio clic per creare record nella timeline all’interno di un raggruppamento.

   * Fare clic sul margine sinistro o destro di una barra dei record, quindi trascinarlo e rilasciarlo in una nuova posizione. Se si ridimensionano le barre dei record, le date di inizio o di fine vengono aggiornate immediatamente.

   * Trascinare i record per aggiornarne la posizione e le date nella sequenza temporale. Lo spostamento delle barre dei record ne aggiorna immediatamente le date di inizio e di fine.

     Per informazioni, vedere [Modifica record](/help/quicksilver/planning/records/edit-records.md).

   >[!TIP]
   >
   >Non è possibile ridimensionare e trascinare i record nella timeline per i tipi di oggetto Workfront e Adobe Experience Manager visualizzati nei raggruppamenti.

1. Aggiornate i seguenti elementi della vista come descritto nelle sottosezioni seguenti:
   * [Filtri](#add-filters)
   * [Raggruppamento](#add-grouping)
   * [Impostazioni](#edit-the-timeline-view-settings)
     <!--* [Sort](#add-sort) not yet in timeline; also check the anchor and make sure it's correct-->

### Aggiungere filtri

È possibile ridurre la quantità di informazioni visualizzate sullo schermo utilizzando i filtri.

Quando si lavora con i filtri nella vista timeline, considera quanto segue:

<!-- this list is almost identical to the one for the table view - update both-->

* I filtri creati per una visualizzazione timeline funzionano in modo indipendente dai filtri di qualsiasi altra visualizzazione applicata allo stesso tipo di record.

* I filtri sono univoci per la vista selezionata. A due visualizzazioni timeline dello stesso tipo di record possono essere applicati filtri diversi.

* Due utenti che visualizzano la stessa visualizzazione timeline visualizzano lo stesso filtro attualmente applicato.

* Non è possibile assegnare un nome ai filtri creati per una vista timeline.

* Se si rimuovono i filtri, questi verranno rimossi da tutti coloro che accedono allo stesso tipo di record e che visualizzano la stessa visualizzazione.

* È possibile filtrare in base ai campi record o ai campi di ricerca connessi.
* Puoi filtrare per campi di ricerca che visualizzano più valori.
* <span class>È possibile filtrare i tipi di record nella visualizzazione timeline o qualsiasi tipo di record connesso che fa parte della struttura di suddivisione nella visualizzazione. </span>

Per aggiungere un filtro a una vista timeline:

1. Creare una visualizzazione timeline per una pagina del tipo di record, come descritto nell&#39;articolo [Gestire le visualizzazioni record](/help/quicksilver/planning/views/manage-record-views.md).
1. Select è una visualizzazione timeline, quindi fai clic su **Filtri** nell&#39;angolo superiore sinistro della tabella.
1. <span class>(Condizionale)Se hai aggiunto una struttura di suddivisione alla visualizzazione timeline, espandi il tipo di record nel primo elenco a discesa nella casella del filtro. Si tratta del tipo di record di cui si sta visualizzando la vista timeline. </span>
1. Fai clic su **Aggiungi condizione** e aggiungi le seguenti informazioni:

   * **Select un campo** per cercare un campo e selezionarlo dall&#39;elenco.

   * **Select un&#39;opzione** (o un modificatore di filtro) per definire il tipo di condizione che il campo deve soddisfare.

     Nella tabella seguente vengono visualizzati i modificatori disponibili per ogni tipo di campo.

     <table>
        <thead>
        <tr>
            <th><b>Tipo di campo</b></th>
            <th><b>Modificatori</b></th>
        </tr>
        </thead>
        <tbody>
        <tr>
            <td>Linea singola, paragrafo, formula </td>
            <td><p>Contiene</p>
            <p>Non contiene</p>
            <p>È</p>
            <p>Non è</p>
            <p>È vuoto</p>
            <p>Non è vuoto</p></td>
        </tr>
        <tr><td>Selezione singola</td>
            <td><p>È</p>
            <p>Non è</p>
            <p>È uno qualsiasi di</p>
            <p>Non è nessuno di</p>
            <p>È vuoto</p>
            <p>Non è vuoto</p></td>
        </tr>
        <tr>
            <td>Selezione multipla, Persone</td>
            <td><p>È uno qualsiasi di</p>
            <p>Ha tutti</p>
            <p>È esattamente</p>
            <p><p>Non è nessuno di</p>
            <p>È vuoto</p>
            <p>Non è vuoto</p></td>
        </tr>
        <tr>
            <td>Numero, Percentuale, Valuta</td>
            <td><p>=</p>
            <p>≠</p>
            <p> &lt; </p>
            <p>&gt;</p>
            <p>≤</p>
            <p>≥</p>
            <p>È vuoto</p>
            <p>Non è vuoto</p></td>
        </tr>
        <tr>
            <td>Data</td>
            <td><p>È</p>
            <p>Non è</p>
            <p>È dopo il</p>
            <p>È prima del</p>
            <p>È compreso tra</p><p>Non è compreso tra</p>
            <p>È vuoto</p><p>Non è vuoto</p></td>
        </tr>

     <tr>
            <td>Casella di controllo</td>
            <td><p>È</p>
        </tr>
        </tbody>
        </table>

   * Selezionare un valore per il campo selezionato.

   ![Visualizzazione tabella interfaccia utente filtro](assets/filter-ui-table-view.png)

   Non esiste alcun limite al numero di condizioni di filtro che è possibile aggiungere.

1. (Facoltativo) Fai clic su **Aggiungi condizione** per aggiungere un&#39;altra opzione di filtro e ripetere i passaggi precedenti. Il numero di filtri applicati viene visualizzato a sinistra dell&#39;icona **Filtri**.
1. Fare clic sugli operatori seguenti a sinistra per indicare come vengono unite e devono essere applicate le condizioni del filtro:

   * **AND**: tutte le condizioni specificate devono essere soddisfatte.
   * **OR**: è necessario soddisfare una delle condizioni specificate.
     Questa è l&#39;opzione predefinita.

1. (Facoltativo) Aggiungi altri raggruppamenti di filtri e aggiungili da **AND** o da **OR** operatori.

   L’elenco dei record viene filtrato automaticamente in base ai criteri di filtro.  <!--at this time, you can't name and save the filter - but will this change?!-->
   <!-- asked on the task for the simple filters whether there is a limitation for how many statements a filter can have?!-->

1. (Facoltativo) Fai clic sull&#39;icona **x** per rimuovere una condizione di filtro.
1. (Facoltativo e condizionale) Se hai aggiunto una struttura di suddivisione alla vista timeline, espandi il tipo di record nel menu a discesa seguente e ripeti gli stessi passaggi indicati sopra per aggiungere un filtro per un tipo di record incluso nel raggruppamento.

   Ripeti per ogni tipo di record nel raggruppamento.

   ![Filtro a più livelli con suddivisione per la visualizzazione della timeline](assets/multi-tiered-filters-with-breakdown-for-timeline-view.png)

   Puoi filtrare i tipi di record di suddivisione solo dalla vista timeline.
1. (Facoltativo) Fai clic su **Filtri** o in qualsiasi altro punto della pagina per chiudere la casella dei filtri. <!--right now you cannot "clear all" for filters, but this might come later-->


### Aggiungi raggruppamento

<!-- groupings are almost identical between this view and table  but they display a little differently, so I kept the steps for both; update in both places if they make changes to groupings-->

È possibile raggruppare i record in base a informazioni simili quando si applica un raggruppamento a una visualizzazione.

Quando si lavora con i raggruppamenti nella vista timeline, tenete presente quanto segue:

* Potete applicare i raggruppamenti sia nella vista tabella che nella vista timeline. I raggruppamenti della vista tabella sono indipendenti da quelli della vista timeline dello stesso tipo di record.
* È possibile applicare 3 livelli di raggruppamento in una visualizzazione. I record vengono raggruppati in base all&#39;ordine dei raggruppamenti selezionati.
&lt;!—!—* È possibile applicare fino a 4 livelli di raggruppamento quando si utilizza l’API. —controllare questo per il momento—>
* I raggruppamenti sono univoci per la vista selezionata. A due visualizzazioni tabella dello stesso tipo di record possono essere applicati raggruppamenti diversi. Due utenti che visualizzano la stessa vista tabella visualizzano lo stesso raggruppamento attualmente applicato.
* Non è possibile denominare i raggruppamenti creati per una vista tabella.
* Se si rimuovono i raggruppamenti, questi verranno rimossi da tutti coloro che accedono allo stesso tipo di record e che visualizzano la stessa visualizzazione.
* È possibile modificare i record elencati in un raggruppamento.
* È possibile eseguire il raggruppamento in base ai campi record o ai campi di ricerca connessi.
* Quando si esegue il raggruppamento per campi di ricerca con più valori (che non sono stati riepilogati da un aggregatore), i record vengono raggruppati per ogni combinazione univoca di valori di campo.
* È possibile fare riferimento a un campo fino a 4 livelli di distanza dal tipo di record corrente. Ad esempio, se si crea un raggruppamento per un tipo di record Attività e l&#39;attività è connessa al tipo di record Prodotto connesso al tipo di record Campagna connesso a un progetto Workfront, è possibile fare riferimento allo stato del progetto nel raggruppamento che si sta creando per il tipo di record Attività.
* I raggruppamenti sono elencati in ordine alfabetico dei relativi valori.
<!--checking into this: * You can apply up to 4 levels of grouping when using the API. -->
<!-- checking also into this: * You cannot group by a Paragraph-type field.-->

Per aggiungere un raggruppamento nella vista timeline:

1. Creare una visualizzazione timeline per un tipo di record, come descritto nell&#39;articolo [Gestire le visualizzazioni record](/help/quicksilver/planning/views/manage-record-views.md).
1. Fai clic su **Raggruppamento** nell&#39;angolo superiore destro della visualizzazione della timeline.

   ![Raggruppamento della visualizzazione timeline dell&#39;interfaccia utente con campi collegati](assets/grouping-ui-timeline-view-with-linked-fields.png)

1. Fare clic su uno dei campi suggeriti oppure fare clic su **Scegliere un campo diverso** e cercare un campo diverso, quindi fare clic su di esso quando viene visualizzato nell&#39;elenco.

   Il raggruppamento viene applicato automaticamente alla timeline e i record vengono visualizzati nella casella di raggruppamento.
1. (Facoltativo) Fai clic su **Aggiungi condizione** per aggiungere fino a tre campi in base ai quali eseguire il raggruppamento.
1. (Facoltativo e condizionale) A seconda del tipo di campo selezionato per il raggruppamento, selezionare una delle seguenti opzioni di ordinamento per ordinare i raggruppamenti in ordine crescente o decrescente:

   * **A -> Z** o **Z -> A** per campi Select, campi Testo, campi Paragrafo, record o oggetti connessi, campi Persone
   * **0 -> 9** o **9 -> 0** per i campi Numero, Valuta o Percentuale.
   * **meno recente -> più recente** o **più recente -> meno recente** per i campi Data

   I raggruppamenti nella vista timeline vengono ordinati di conseguenza. I record all&#39;interno dei raggruppamenti vengono ordinati in base all&#39;ordine della relativa **data di inizio**, che è l&#39;ordinamento predefinito.

1. (Facoltativo) Ripeti i passaggi precedenti per aggiungere fino a 3 raggruppamenti.

   Il numero di campi selezionati per il raggruppamento viene visualizzato accanto all’icona Raggruppamento.

   ![Raggruppamento applicato nella vista timeline](assets/grouping-applied-in-timeline-view.png)

1. Nella casella **Raggruppa record per** trascinare i raggruppamenti nell&#39;ordine corretto.

1. Nell&#39;area **Layout** della casella **Raggruppa record per** selezionare una delle opzioni seguenti:

   * **In pila**: i raggruppamenti vengono visualizzati senza una colonna sinistra bloccata e rientrano nella larghezza delle timeline dei relativi elementi.

     ![Raggruppamento in pila nella visualizzazione timeline](assets/stacked-grouping-in-timeline-view.png)
   * **Corsia**: i raggruppamenti vengono visualizzati con un pannello bloccato a sinistra in cui sono elencati gli elementi raggruppati e i raggruppamenti rientrano nella larghezza della visualizzazione della sequenza temporale.

     ![Raggruppamento corsie nella visualizzazione timeline](assets/swimlane-grouping-in-timeline-view.png)

   I raggruppamenti vengono applicati immediatamente.

   <!--
    <div class="preview">
    *** Not sure which one will be released: 
    500 records display by default. There might be more records that belong to the groupings visible on the screen that are not uploaded. Continue to scroll to upload all records. 

    OR

    500 records display by default. There might be more records that belong to the groupings visible on the screen that are not uploaded. Click **Load more** to load all records. 
    </div>
    -->
1. (Facoltativo) Fai clic sull&#39;icona **Raggruppamento** ![Icona Raggruppamento](assets/grouping-icon.png) nella barra degli strumenti per aprire la casella **Raggruppa record per**, quindi fai clic su **Espandi tutto** per espandere tutti i raggruppamenti, oppure su **Comprimi tutto** per comprimere tutti i raggruppamenti e comprimere manualmente solo quelli necessari.
1. (Facoltativo e condizionale) Nel display della corsia, trascina e rilascia il separatore del pannello sinistro per regolarne la larghezza. La larghezza del pannello di ogni utente viene salvata nelle sessioni, con una larghezza predefinita per i nuovi utenti.
1. (Facoltativo) Per i nomi di raggruppamento lunghi, posiziona il cursore del mouse sulla riga di un raggruppamento per visualizzare il nome completo del raggruppamento in una descrizione comando.

1. (Facoltativo) Nella casella **Raggruppa record per**, fai clic sull&#39;icona **x** a destra di un campo selezionato per il raggruppamento per rimuovere il raggruppamento

   Oppure

   Fare clic su **Cancella tutto** per rimuovere tutti i campi.

1. Fare clic all&#39;esterno della casella **Raggruppa record per** per chiuderla.
1. (Facoltativo) Trascina gli elementi nella vista timeline per modificarne le date.

   >[!TIP]
   >
   >Quando si trascinano record da un raggruppamento all&#39;altro, i campi selezionati nel raggruppamento aggiornano automaticamente i valori dei record spostati.
1. (Facoltativo) Fai clic su **Impostazioni**, quindi su **Colore** per impostare i raggruppamenti del codice colore. Per ulteriori informazioni, vedere la sezione [Modificare le impostazioni della visualizzazione della sequenza temporale](#edit-the-timeline-view-settings) in questo articolo.

1. <span class="preview">(Facoltativo) Dalla disposizione **Swimlane** o **Stacked**, acquisire un raggruppamento nella visualizzazione della sequenza temporale e rilasciarlo in un&#39;altra posizione.</span>

   <span class="preview">L&#39;ordine di raggruppamento cambia e l&#39;ordinamento del raggruppamento diventa **Personalizzato**. Per ulteriori informazioni, vedere la sezione [Aggiungi ordinamento](#add-sort) in questo articolo.</span>

### Aggiungi ordinamento

È possibile ordinare i record e i raggruppamenti nella visualizzazione della sequenza temporale.

Quando si utilizza l&#39;ordinamento dei record nella visualizzazione timeline, tenere presente quanto segue:

* Potete applicare l&#39;ordinamento sia nella vista tabella che nella vista timeline. L&#39;ordinamento della vista tabella è indipendente da quello della vista timeline dello stesso tipo di record.
* È possibile applicare 10 condizioni di ordinamento per i record e un numero di condizioni di ordinamento pari al numero di raggruppamenti presenti nella visualizzazione timeline (è possibile avere fino a 3 condizioni di raggruppamento nella visualizzazione timeline).

* Le ordinazioni sono univoche per la vista selezionata. A due visualizzazioni timeline dello stesso tipo di record possono essere applicati ordinamenti diversi. Due utenti che visualizzano la stessa visualizzazione timeline visualizzano lo stesso ordinamento attualmente applicato.
* Non è possibile denominare l’ordinamento generato per una vista timeline.
* Se si rimuove l’ordinamento, questo viene rimosso da tutti coloro che accedono allo stesso tipo di record e che visualizzano la stessa visualizzazione.

* È possibile ordinare in base ai campi record o ai campi di ricerca connessi.

Per aggiungere un ordinamento nella vista timeline:

1. Creare una visualizzazione timeline per un tipo di record, come descritto nell&#39;articolo [Gestire le visualizzazioni record](/help/quicksilver/planning/views/manage-record-views.md).
1. Fare clic su **Ordina** nella barra degli strumenti della visualizzazione.

   Viene visualizzata la casella di ordinamento.

   ![Ordina nella sequenza temporale con ordinamento di raggruppamento](assets/sort-in-timeline.png)
1. Dal menu a discesa, selezionare **Ordina record**, quindi fare clic su un campo elencato nell&#39;elenco **Inizia con un campo suggerito** oppure fare clic su **Scegli un campo diverso**, quindi cercare il campo e fare clic su di esso quando viene visualizzato nell&#39;elenco.
1. Select la direzione in cui applicare l&#39;ordinamento dei record (alfabetico, discendente inverso, ecc.).

   Ad esempio, l’ordinamento di un campo di testo potrebbe essere A -> Z o Z -> A.

   >[!TIP]
   >
   ><span class="preview">Se la visualizzazione della sequenza temporale contiene raggruppamenti e l&#39;ordine dei raggruppamenti è stato riorganizzato manualmente, la direzione dell&#39;ordinamento verrà visualizzata come **Personalizzato**. </span>

   La direzione di applicazione di un ordinamento dipende dal formato del campo selezionato.
1. (Facoltativo) Fai clic su **Aggiungi condizione** per aggiungere fino a 10 condizioni.
1. (Facoltativo) Fai clic su **Cancella tutto** per rimuovere tutte le condizioni.
1. Dal menu a discesa nell&#39;angolo superiore sinistro della casella di ordinamento, selezionare **Ordina raggruppamenti**.

   >[!TIP]
   >
   >Se non sono stati applicati raggruppamenti alla visualizzazione della sequenza temporale, l&#39;opzione **Ordina raggruppamenti** non è disponibile.
1. (Facoltativo) Select la direzione in cui si desidera applicare l’ordinamento del raggruppamento (alfabetico, discendente inverso, ecc.). La direzione di applicazione di un ordinamento dipende dal formato del campo selezionato.
1. (Condizionale) Fare clic su **Reimposta tutto** per reimpostare la direzione di ordinamento, se è stata modificata dall&#39;impostazione predefinita.
1. Per riordinare l&#39;ordinamento dei campi, fare clic su **Raggruppamento** nella barra degli strumenti e riordinare i raggruppamenti. L’ordinamento dei campi cambia anche.
1. (Facoltativo) Per rimuovere l’ordinamento dei raggruppamenti, rimuoveteli dalla vista timeline.

   L’ordinamento viene applicato immediatamente.
1. Fare clic in un punto qualsiasi della pagina per chiudere la casella di ordinamento.

### Modificare le impostazioni della vista timeline {#edit-the-timeline-view-settings}

Aggiornate le impostazioni della vista timeline per indicare cosa e come vengono visualizzate le informazioni nella sezione timeline della vista.

1. Creare una visualizzazione timeline per un tipo di record, come descritto nell&#39;articolo [Gestire le visualizzazioni record](/help/quicksilver/planning/views/manage-record-views.md).
1. Fare clic su **Impostazioni**.
1. Fai clic su **Data e ora** nel pannello a sinistra, quindi seleziona una **Data di inizio** e una **Data di fine** da visualizzare sulla timeline. È possibile scegliere le date di inizio e di fine predefinite oppure scegliere qualsiasi campo data disponibile.

   Le barre che rappresentano i record iniziano nella data indicata per la data di inizio e terminano nella data corrispondente alla data di fine.

   >[!NOTE]
   >
   >* I record privi di valori per le date di inizio o di fine o con una data di inizio successiva alla data di fine non vengono visualizzati nella visualizzazione della sequenza temporale.
   >
   >* Se si visualizzano record aggiuntivi utilizzando l&#39;opzione Raggruppamento, le date di inizio e di fine corrispondono a quelle del record principale. Non è possibile scegliere le date di inizio e di fine per i record connessi in quest&#39;area.

1. (Condizionale e facoltativo) Se sei un amministratore di Workfront, fai clic su **Vai al programma di installazione** nella casella **Utilizza trimestri personalizzati** per passare all&#39;area di installazione e impostare i trimestri personalizzati. Dopo aver impostato i trimestri personalizzati, è possibile visualizzarli nella vista timeline anziché nei trimestri classici. Se non sei un amministratore di Workfront, puoi richiedere a un amministratore di abilitare i trimestri personalizzati per la tua organizzazione.

   Per informazioni, vedere [Abilitare trimestri e settimane personalizzati](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

   ![Utilizza l&#39;avviso di trimestri personalizzati nelle impostazioni di visualizzazione della sequenza temporale](assets/use-custom-quarters-warning-inside-timelive-view-settings.png)

   >[!TIP]
   >
   >Il pulsante Vai all&#39;installazione viene visualizzato solo per l&#39;amministratore di Workfront.

1. Fare clic su **Stile barra** nel pannello sinistro per indicare le informazioni da visualizzare sulle barre dei record.

   Quando si utilizza l&#39;opzione Raggruppamento nella visualizzazione Standard, è possibile definire lo stile della barra del record principale e dei record collegati.

   Il campo principale (o titolo) del record, come definito nella vista tabella del record, è selezionato per impostazione predefinita.
   <!--adjust this when the primary field is released??-->

1. (Facoltativo e condizionale) Se hai aggiunto miniature ai record, seleziona l&#39;opzione **Miniatura** per visualizzare l&#39;immagine associata ai record nella barra dei record.

   >[!NOTE]
   >
   >    Prima di poter visualizzare le miniature nella vista timeline, dovete aggiungerle alla vista tabella. Per ulteriori informazioni, vedere [Aggiungere una miniatura a un record](/help/quicksilver/planning/records/add-thumbnails-to-records.md).

1. Fai clic su **Aggiungi campo**, quindi fai clic nella casella **Cerca campi** e fai clic sul campo che desideri aggiungere.

   >[!TIP]
   >
   >   * È necessario creare i campi prima di aggiungerli alle barre dei record.
   > 
   >   * È necessario selezionare almeno un campo. **Nome** è selezionato per impostazione predefinita.
   >
   >   * Puoi aggiungere fino a 5 campi.

   Sulla destra viene visualizzata un&#39;anteprima dell&#39;aspetto delle barre sulla timeline.

   ![Registra le impostazioni della timeline del pannello dei dettagli con anteprima](assets/record-details-panel-timeline-settings-with-preview.png)

1. (Facoltativo e condizionale) Se si visualizza la timeline in modalità Standard, selezionare l&#39;impostazione **Tronca dettagli barra**. Se questa opzione è selezionata, le informazioni sulle barre dei record vengono troncate e vengono visualizzate completamente solo quando si passa il puntatore del mouse sulle barre. Questa impostazione è deselezionata per impostazione predefinita e le informazioni del record sono visualizzate completamente sulle barre.

   ![Impostazione di troncamento abilitata nella casella delle impostazioni della sequenza temporale evidenziata](assets/truncate-setting-enabled-on-timeline-settings-highlighted.png)

   >[!TIP]
   >
   >L’impostazione dei dettagli della barra di troncamento non è disponibile quando si visualizza la vista timeline in modalità Compatta.
   >

1. Fai clic su **Colore** nel pannello a sinistra per personalizzare i colori dei record e dei raggruppamenti nella timeline.

   ![Visualizzazione timeline scheda Colore](assets/color-tab-timeline-view.png)

   Quando si utilizza l&#39;opzione Raggruppamento nella visualizzazione Standard, è possibile definire il colore del record principale e dei record collegati.

1. (Condizionale e facoltativo) Se hai aggiunto un raggruppamento alla visualizzazione della timeline, seleziona una delle seguenti opzioni per impostare un colore per il raggruppamento nella sezione **Imposta colore di raggruppamento**:

   * **Predefinito (grigio)**: il colore dei raggruppamenti è impostato su grigio. Questa è l&#39;impostazione predefinita.
   * **Valori campo**: il colore dei raggruppamenti corrisponde al colore del campo in base al quale eseguire il raggruppamento.

   >[!NOTE]
   >
   >* È possibile far corrispondere il colore solo ai campi con opzioni codificate per colore. Ad esempio, è possibile associare il colore ai campi Stato oppure ai campi con opzioni associate ai colori.
   >    
   >* È possibile associare il colore ai record connessi, ma non ai relativi campi di ricerca.


   Se si raggruppa per campi senza opzioni codificate per colore, il colore di raggruppamento rimane grigio.

   >[!TIP]
   >
   >Se non hai aggiunto i raggruppamenti alla vista timeline, questa sezione non viene visualizzata.

1. Nella sezione **Imposta colore record** selezionare una delle opzioni seguenti per impostare un colore per i record:

   * **Tipo di record**: il colore dei record corrisponde al colore del tipo di record selezionato. Questa è l&#39;opzione predefinita.
   * **Valori campo**: il colore dei record corrisponde al colore di un campo specificato. Continuare con il passaggio 10. <!--ensure this stays accurate-->
   * **Record**: il colore corrisponde ai colori dei record.
   * **Raggruppamento**: il colore dei record corrisponde a quello indicato per i raggruppamenti. Questa opzione è disattivata se non avete applicato raggruppamenti alla vista timeline.

1. (Condizionale) Se hai selezionato **Valori campo** per i colori del record, seleziona un campo dal menu a discesa **Corrispondenza colore del record con**.

   ![Menu a discesa del selettore dei campi nella visualizzazione timeline](assets/field-selector-drop-down-menu-timeline-view.png)

   Nel menu a discesa vengono visualizzati solo i campi con opzioni codificate a colori.

   Ad esempio, i campi a selezione multipla o a selezione singola possono avere opzioni codificate con colori.

   Se non si dispone di un campo con opzioni codificate a colori per il tipo di record selezionato, questa opzione viene disattivata.

1. (Facoltativo) Se utilizzi l&#39;opzione **Raggruppamento**, ripeti i passaggi a partire dal passaggio 4 per ogni record connesso visualizzato nella timeline.

1. <span class="preview">Fare clic su **Vacanze ed eventi**. Se l&#39;amministratore di Workfront ha aggiunto al sistema calendari festività ed eventi, selezionare quelli che si desidera visualizzare nella sequenza temporale.</span>

1. <span class="preview">Scegliere una delle opzioni seguenti:</span>

   * <span class="preview">Select **Eventi personalizzati** per visualizzare gli eventi</span>
   * <span class="preview">Select un calendario in **Vacanze** per visualizzare le festività del paese</span>

   <span class="preview">Entrambe le opzioni sono selezionate per impostazione predefinita, se disponibili.</span>

1. <span class="preview">(Condizionale e facoltativo) Se si è un amministratore di sistema, fare clic su una delle opzioni seguenti per accedere all&#39;area Configurazione e configurare eventi o calendari festivi:</span>

   * <span class="preview">**Modifica calendari eventi**</span>
   * <span class="preview">**Modifica calendari festivi**</span>

   Per informazioni, vedere [Configurare i trimestri personalizzati per Adobe Workfront Planning](/help/quicksilver/planning/architecture/configure-dates-and-events-for-planning.md).

1. Fai clic su **Salva**.

   I record vengono visualizzati nella vista timeline con le specifiche selezionate.

### Suddividere i record connessi nella visualizzazione timeline

È possibile visualizzare i record connessi nella visualizzazione della sequenza temporale di un record utilizzando la funzione Raggruppamento. Il raggruppamento dei record in base alle relative connessioni consente di visualizzare le timeline degli altri record connessi e di comprendere in che modo potrebbero interessare le prestazioni e le scadenze dei record.

#### Considerazioni durante l’utilizzo della funzione di raggruppamento

Quando si suddivide la sequenza temporale dei record in base ai tipi di record connessi, tenere presente quanto segue:

* È possibile visualizzare i record o gli oggetti connessi sotto i record del tipo di record selezionato nella vista timeline.
* È possibile visualizzare i record connessi nella visualizzazione timeline solo quando si visualizzano i record in modalità Standard. Non potete utilizzare l&#39;opzione Raggruppamento (Breakdown) nella modalità Compatta della vista timeline.
* Utilizzando la funzione Raggruppamento (Breakdown), potete visualizzare quanto segue nella vista timeline:
  * Record di Workfront Planning connessi al tipo di record selezionato.
  * Tipi di oggetto Workfront o Experience Manager connessi al tipo di record selezionato.
  * Record o oggetti di Workfront Planning provenienti da altre applicazioni connesse a record connessi al tipo di record selezionato.

    Ad esempio, puoi collegare le campagne ai portfolio. Inoltre, è possibile collegare un altro tipo di record, prodotti, con progetti e con campagne. Quando crei la visualizzazione timeline della campagna, puoi suddividere le campagne per portfolio, prodotti e progetti.

* Non è possibile visualizzare tipi di oggetto connessi solo a oggetti di Workfront in Workfront, ma non connessi a un tipo di record di Workfront Planning. È possibile visualizzare solo gli oggetti o i tipi di record connessi in Workfront Planning.

  Le attività, ad esempio, sono collegate ai progetti in Workfront. La funzione Raggruppamento consente di visualizzare i progetti connessi alle campagne in Planning, ma non i task collegati ai progetti in Workfront.

  Se si desidera visualizzare sia i portafogli che i progetti nella visualizzazione della sequenza temporale di un tipo di record di Workfront Planning, è necessario che entrambi siano collegati al record di Planning o a un record connesso al record di Planning di cui si sta gestendo la visualizzazione della sequenza temporale.
* Non è possibile visualizzare i Marchi Adobe GenStudio connessi ai tipi di record di Planning.
Per informazioni, vedere [Tipi di record di connessione](/help/quicksilver/planning/architecture/connect-record-types.md).
* È possibile visualizzare solo i tipi di record associati ad almeno due campi data.
* I campi data per i tipi di record che si desidera visualizzare nella visualizzazione timeline devono essere visibili nella visualizzazione per tabella del tipo di record selezionato, come campi di ricerca.
* Le date di inizio e di fine dei tipi di record che si desidera visualizzare nella visualizzazione timeline devono essere in ordine cronologico. Ad esempio, se un record ha una data di inizio 31 gennaio e una data di fine 1 gennaio, non viene visualizzato nella visualizzazione della sequenza temporale. Per ulteriori informazioni, vedere la sezione [Gestire una visualizzazione della sequenza temporale](#manage-a-timeline-view) in questo articolo.
* È possibile includere nella suddivisione di un record un limite di 5 tipi di record.

#### Suddividere i record connessi

1. Creare una visualizzazione timeline per un tipo di record, come descritto nell&#39;articolo [Gestire le visualizzazioni record](/help/quicksilver/planning/views/manage-record-views.md).
1. Dalle modalità **Standard** o **Compatta**, fai clic su **Suddivisione** nell&#39;angolo superiore destro della visualizzazione della sequenza temporale.
1. Espandere la casella **Select un tipo di record collegato** e selezionare un tipo di record connesso. <!--add a new screen shot - submitted a bug to remove the "the"-->

   ![Selettore e pulsante di suddivisione nella visualizzazione della sequenza temporale](assets/breakdown-picker-and-button-on-timeline.png)

   >[!TIP]
   >
   >    Se non si dispone di record connessi o se i record connessi non dispongono di almeno due campi data, la casella **Select un tipo di record collegato** non è disponibile.

1. Scegli una **Data inizio** e un **Campo data fine**.

   >[!TIP]
   >
   >    Le date di inizio e di fine devono essere sequenziali. Se la data di fine è precedente alla data di inizio, nella sequenza temporale non verrà visualizzato alcun record.

   Una freccia rivolta a destra viene visualizzata sulla barra del record selezionato nella timeline, se sono collegati ad altri record.
1. Fare clic sulla freccia rivolta a destra per espandere un tipo di record e visualizzarne le connessioni. <!--update screen shot at production-->

   ![Campagne suddivise per programmi nella visualizzazione Timeline](assets/campaigns-broken-down-by-programs-in-timeline-highlighted.png)

   >[!IMPORTANT]
   >
   >    Quando si visualizzano più record connessi nel raggruppamento, questi non sono in ordine gerarchico.
   >
   >Ad esempio, se visualizzi la timeline delle campagne e aggiungi Prodotti e quindi Programmi al raggruppamento, i Programmi non sono necessariamente connessi prima ai Prodotti.
   >
   >Sia Prodotti che Programmi devono essere connessi alle campagne per essere visualizzati come opzioni di suddivisione e puoi aggiungerli al raggruppamento in qualsiasi ordine.

1. (Condizionale) Se si visualizza la sequenza temporale in modalità Compatta, fare clic su **Cambia visualizzazione**. Il raggruppamento non è visibile in modalità **Compatta**.

   >[!TIP]
   >
   >Select **Non mostrare più** in **Passare alla visualizzazione Standard?** prima di cambiare visualizzazione.
   >
   >Questa preferenza viene memorizzata solo per il browser corrente. Se si modificano browser o computer, sarà necessario selezionare nuovamente questa preferenza.
   >
   >Non è possibile tornare alla modalità Compatta dopo aver impostato la visualizzazione su Standard e aver visualizzato i record collegati nella visualizzazione.
1. (Facoltativo) Ripeti i passaggi precedenti per aggiungere altri record connessi.



