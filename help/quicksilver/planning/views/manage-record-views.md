---
title: Gestisci visualizzazioni record
description: È possibile visualizzare i record in una vista tabella, sequenza temporale o calendario quando si utilizza Adobe Workfront Planning. In questo articolo viene descritto come creare una visualizzazione e modificarne una esistente.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 77342724-0182-4134-903b-4428d54cdceb
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Uq0-7VfCb4nKr2xCXKmtJgwh0q-0iwTfu8mP2DgVBSU'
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '1653'
ht-degree: 5%
---
# Gestire le viste dei record

<span class="preview">Le informazioni evidenziate in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti. Dopo il rilascio in anteprima, le stesse funzioni sono disponibili mensilmente nell’ambiente di produzione per i clienti che hanno abilitato i rilasci rapidi. </span>

<span class="preview">Per informazioni sulle versioni rapide, vedere [Abilitare o disabilitare le versioni rapide per l&#39;organizzazione](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Dopo aver selezionato un tipo di record nell&#39;area Adobe Workfront Planning, è possibile visualizzare tutti i record di quel tipo in vari modi.

È possibile visualizzare i record in visualizzazioni di diversi formati che offrono la flessibilità di esplorare e comprendere le informazioni nel modo più adatto alle proprie esigenze. Che si desideri una panoramica strutturata, una storia cronologica, un layout basato su date o un semplice elenco scorrevole, ogni visualizzazione offre una prospettiva unica.

È possibile visualizzare i record nelle seguenti visualizzazioni:

* Tabella

  Per ulteriori informazioni, vedere [Gestire la visualizzazione della tabella](/help/quicksilver/planning/views/manage-the-table-view.md).

* Timeline

  Per ulteriori informazioni, vedere [Gestire la visualizzazione della sequenza temporale](/help/quicksilver/planning/views/manage-the-timeline-view.md).

* Calendario

  Per ulteriori informazioni, vedere [Gestire la visualizzazione del calendario](/help/quicksilver/planning/views/manage-the-calendar-view.md).

* Elenco

  È possibile visualizzare i record in una pagina di record Connesso in una visualizzazione elenco.

  >[!IMPORTANT]
  >
  >Non è possibile applicare una visualizzazione elenco a un elenco di record in una pagina di tipo record. È possibile applicare una visualizzazione elenco solo in una pagina Record connesso di un record a un elenco di progetti connessi. <!--this will change-->

  Per ulteriori informazioni, consulta i seguenti articoli:

  * [Aggiungere una pagina Record connessi a un record](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md)
  * [Gestire la vista a elenco](/help/quicksilver/planning/views/manage-the-list-view.md)

Questo articolo descrive le seguenti informazioni sulle visualizzazioni record:

* [Creare e modificare una visualizzazione](#create-or-edit-record-views)
* [Attiva gli indicatori di presenza in tempo reale in una visualizzazione](#enable-the-real-time-presence-indicator-in-a-view)
  <!--* [Add a view as a favorite](#add-a-view-as-a-favorite) - not possible yet-->

Per ulteriori informazioni sulla gestione delle visualizzazioni record di Workfront Planning, vedere anche i seguenti articoli:

* [Eliminare le viste dei record](/help/quicksilver/planning/views/delete-record-views.md)
* [Duplicare le viste dei record](/help/quicksilver/planning/views/duplicate-record-views.md)
* [Condividere le visualizzazioni](/help/quicksilver/planning/access/share-views.md)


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
  <tr> 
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

## Considerazioni durante l&#39;utilizzo delle visualizzazioni record

* Le visualizzazioni in Workfront Planning sono specifiche per il tipo di record. Non è possibile applicare la stessa visualizzazione a due tipi di record diversi.
* Le visualizzazioni create sono visibili solo a te e agli utenti con cui condividi le visualizzazioni.
* Quando si modifica o si elimina una visualizzazione, questa viene modificata ed eliminata per tutti gli utenti che dispongono di autorizzazioni per la visualizzazione.
* Ogni utente può creare un massimo di 100 visualizzazioni. È possibile visualizzare più di 100 visualizzazioni per un tipo di record, ma un utente può creare solo 100 visualizzazioni.
* Anche se alcuni elementi di visualizzazione possono essere applicati a più viste per lo stesso record, essi sono univoci per ciascuna vista record:

  * Filtro
  * Ordina (per la vista tabella)
  * Colori riga (per la vista tabella)
  * Campi (per la vista tabella)
  * Raggruppamento (per la vista timeline)
  * Raggruppamento (per le viste tabella e timeline)
  * Aspetto della barra (per le visualizzazioni Timeline e Calendario)
  * Altezza riga (per la tabella e la visualizzazione calendario mensile)

  Ad esempio, quando si crea un filtro in una vista tabella, i risultati del filtro sono visibili solo nella vista selezionata (vista tabella) e non in tutte le viste associate al tipo di record.

  >[!TIP]
  >
  >Alcuni elementi della vista non sono disponibili per tutte le viste.

<div class="preview">

* Per impostazione predefinita, le viste record sono organizzate nelle sezioni seguenti:

  * **Visualizzazioni personali**: visualizzazioni create.
  * **Visualizzazioni condivise**: visualizzazioni condivise con te da altri utenti.
  * **Visualizzazioni di sistema**: visualizzazioni create dal sistema. Le viste di sistema sono disponibili solo per le viste elenco.

  Non potete rinominare le sezioni di vista di default di modifica.

* Puoi creare sezioni personalizzate per le viste e spostare le viste o le viste condivise con te nelle sezioni personalizzate. Non è possibile spostare le viste di sistema in una vista personalizzata.

</div>


## Somiglianze e differenze tra le visualizzazioni record

La tabella seguente mostra le somiglianze e le differenze tra le viste tabella, timeline e calendario:

<!--some of these are NOT available right now; if you make this public, comment out the ones not there-->

| Funzione | Vista tabella | Vista timeline | Vista calendario | Vista elenco |
|-----------------------------------------------------------------------|------------|---------------|--------------|---------|
| Visualizzare i record in un formato tabella | ✓ |              | | ✓ |
| Visualizzare tutti i campi come colonne in una tabella o in un elenco | ✓ |              |    | ✓ |
| Nascondere o mostrare campi o colonne | ✓ |               |    | ✓ |
| Modifica i valori dei campi per ogni record | ✓ |               |             | ✓ |
| Aggiungere record come nuove righe nella visualizzazione | ✓ |               |        | ✓ |
| Aggiungere campi come nuove colonne nella visualizzazione | ✓ |               |         | ✓ |
| Copiare le righe da un elenco esterno e incollarle in una tabella | ✓ |               |          | ✓ |
| Visualizzare i record in una timeline |            | ✓ |             |  |
| Filtra record | ✓ | ✓ | ✓ | ✓ |
| Visualizzare i record in un calendario |           |              | ✓ |  |
| Raggruppa record | ✓ | ✓ |  |  |
| Ordina i record | ✓ |              |  | ✓ |
| Record codice colore | ✓ | ✓ | ✓ |  |
| Raggruppamenti di codici colore |           | ✓ |  |  |
| Cerca record specifici | ✓ | ✓ |  | ✓ |
| Condividere la visualizzazione con altri utenti | ✓ | ✓ | ✓ | ✓ |
| Aprire la pagina del record dalla visualizzazione | ✓ | ✓ |    | ✓ |
| Visualizza record per anno e trimestre |           | ✓ |    |  |
| Visualizza i record per mese |           | ✓ | ✓ |  |
| Visualizza record per settimana |           |               | ✓ |  |
| Esportare informazioni da una vista | ✓ |               |    |  |
| Visualizza a schermo intero | ✓ | ✓ | ✓ |  |
| Crea record nella visualizzazione | ✓ | ✓ | ✓ | ✓ |
| Suddividere i record in base alle relative connessioni |          | ✓ |    |  |
| Copia o duplica la vista | ✓ | ✓ | ✓ | ✓ |
| <span class="preview">Visualizza sezioni personalizzate</span> | ✓ | ✓ | ✓ | ✓ |

## Creare o modificare le viste {#create-or-edit-views}

Le informazioni contenute in questa sezione si applicano ai seguenti tipi di vista:

* Tabella
* Timeline
* Calendario

Per informazioni sulle visualizzazioni elenco, vedere [Gestire la visualizzazione elenco](/help/quicksilver/planning/views/manage-the-list-view.md).

{{step1-to-planning}}


1. Fai clic sulla scheda di un’area di lavoro.

   Viene aperto il workspace e i tipi di record vengono visualizzati come schede.

1. Fare clic su una scheda del tipo di record.

   Viene visualizzata la pagina del tipo di record.

   Per impostazione predefinita, tutti i record del tipo selezionato vengono visualizzati nella vista tabella.

1. Fai clic sull&#39;icona a discesa ![Icona a discesa](assets/drop-down-icon.png) accanto al nome della visualizzazione corrente, quindi fai clic su **+Nuova visualizzazione**.

1. Selezionate uno dei seguenti tipi di vista:

   * Tabella
   * Timeline
   * Calendario

1. Scegli un tipo di visualizzazione, quindi fai clic su **Crea**. Una nuova visualizzazione viene aggiunta al menu a discesa <span class="preview">nella sezione **Visualizzazioni personali**</span>.

   <span class="preview">Le visualizzazioni condivise sono elencate nella sezione **Visualizzazioni condivise**. </span>

   >[!TIP]
   >
   >Quando si crea un tipo di record, per impostazione predefinita viene creata anche la vista tabella.
   >
   >Per creare una visualizzazione timeline o calendario, il tipo di record per il quale viene creata la visualizzazione deve avere almeno due campi data.
   >
   >In caso contrario, le opzioni Timeline (Timeline) e Calendario (Calendar) vengono disattivate.
   >  

   ![Crea riquadro di visualizzazione](assets/create-view-box.png)


1. <span class="preview">(Facoltativo) Da una visualizzazione creata o condivisa con te, passa il puntatore del mouse sul nome della visualizzazione, quindi fai clic sul menu **Altro** ![Altro menu](assets/more-menu.png) > **Sposta nella sezione** > scegli una sezione per spostare la visualizzazione in un&#39;altra sezione</span>

   <span class="preview">O</span>

   <span class="preview">Fare clic su **Nuova sezione** per creare una sezione.</span>

   <span class="preview">Viene aperta la casella **Nuova sezione**.</span>

1. <span class="preview">(Condizionale) Nella casella **Nuova sezione**, aggiungi un nome per la sezione, quindi fai clic su **Crea**.</span>

   <span class="preview">![Nuova casella di sezione per le visualizzazioni](assets/new-section-box-with-create-button.png)</span>

   <span class="preview">La visualizzazione selezionata si trova sotto la nuova sezione. È possibile spostare le visualizzazioni da una sezione all&#39;altra in qualsiasi momento.</span>

   <span class="preview">Le sezioni create sono visibili solo a te. Altri utenti possono creare sezioni proprie.</span>

1. <span class="preview">(Facoltativo) Posizionare il puntatore del mouse sul nome di una sezione, fare clic sul menu **Altro** ![Altro](assets/more-menu.png), quindi fare clic su **Rinomina** per rinominare una sezione.</span>

1. (Facoltativo) Per modificare una visualizzazione esistente, fai clic sul menu a discesa a destra del nome della visualizzazione corrente, quindi digita il nome di una visualizzazione nel campo **Cerca** e premi Invio sulla tastiera.

   >[!TIP]
   >
   >È possibile utilizzare la seguente combinazione di tastiera per aprire la casella di ricerca globale da qualsiasi pagina di Workfront Planning e cercare le visualizzazioni:
   >
   >* CTRL+K per Windows
   >* ⌘+K per Mac
   >
   >![Casella di ricerca globale](assets/global-search-box.png)

1. (Facoltativo) Dal menu a discesa della vista, trascina le viste in ordine di preferenza.

   ![Menu a discesa dei tipi di viste dall’elenco dei tipi di record](assets/view-types-drop-down-from-record-type-list.png)

1. (Condizionale) Fai clic su **Avanti** durante la creazione di una visualizzazione calendario o sequenza temporale.

   Per impostazione predefinita, Workfront assegna alla visualizzazione uno dei seguenti nomi:

   * `Table < number >`
   * `Timeline < number >`
   * `Calendar < number >`

   Il numero è un incremento generato automaticamente.

1. (Condizionale) Seleziona **Inizio** e **Fine** per i record che verranno visualizzati nella visualizzazione Timeline o Calendario.

   >[!NOTE]
   >
   >    È possibile selezionare i campi della data di record o i campi della data di ricerca dai tipi di oggetto o record collegati.
   >
   >È necessario utilizzare gli aggregatori per i campi data (MAX o MIN) quando si selezionano i campi di ricerca durante la connessione dei tipi di record. Solo l&#39;aggiunta degli aggregatori consente di utilizzare le date delle connessioni come date di inizio e di fine per le visualizzazioni Timeline e Calendario.
   >
   >Per informazioni, vedere [Tipi di record di connessione](/help/quicksilver/planning/architecture/connect-record-types.md).

1. Fai clic su **Crea**.

   La vista viene visualizzata come una nuova scheda. Le visualizzazioni vengono visualizzate in ordine cronologico a partire dal momento in cui sono state create o condivise con te.
1. (Facoltativo) Fai clic sul menu **Altro** ![Altre visualizzazioni dell&#39;icona del punto di inserimento](assets/more-caret-down-icon-views.png) accanto all&#39;ultima visualizzazione per visualizzare tutte le visualizzazioni per il tipo di record selezionato.

1. (Facoltativo) Per rinominare una visualizzazione dopo averla creata, fai clic sul menu a discesa Visualizza, quindi sul menu **Altro** ![Altro menu](assets/more-menu.png) > **Rinomina** per aggiornare il nome della visualizzazione

   Oppure

   Fare doppio clic sul nome della visualizzazione e iniziare a digitare il nuovo nome.  <!--ensure there is not another saving step here?!-->

1. (Facoltativo) Fai clic sull&#39;icona **Schermo intero** ![Icona Apri schermo intero](assets/open-full-screen-icon.png) per aprire una visualizzazione a schermo intero, quindi sull&#39;icona **Esci da schermo intero** ![Icona Esci da schermo intero](assets/exit-full-screen-icon.png) o su Esc nella tastiera per uscire dallo schermo intero.

1. (Facoltativo) Per gestire un tipo specifico di visualizzazione, vedi i seguenti articoli:

   * [Gestire la vista tabella](/help/quicksilver/planning/views/manage-the-table-view.md)
   * [Gestire la vista timeline](/help/quicksilver/planning/views/manage-the-timeline-view.md)
   * [Gestire la vista calendario](/help/quicksilver/planning/views/manage-the-calendar-view.md)

## Abilitare l&#39;indicatore di presenza in tempo reale in una visualizzazione

Per verificare se altri utenti stanno modificando i record contemporaneamente, seguire gli indicatori di presenza in tempo reale nella visualizzazione.

>[!NOTE]
>
>Non è possibile visualizzare gli indicatori di presenza in tempo reale in una visualizzazione elenco.

Per impostazione predefinita, nell&#39;angolo superiore destro di tutte le visualizzazioni record vengono visualizzati gli avatar di altri utenti che modificano le informazioni dei record contemporaneamente.

Quando si visualizza la vista tabella, è inoltre possibile visualizzare il campo che un altro utente sta modificando al momento della visualizzazione del record.

Per ulteriori informazioni, vedere [Gestire la visualizzazione della tabella](/help/quicksilver/planning/views/manage-the-table-view.md).



<!--## Add a view as a favorite - this is not possible yet-->
