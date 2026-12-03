---
title: Gestire la vista a elenco in Adobe Workfront Planning
description: In Adobe Workfront Planning è possibile visualizzare gli oggetti e i relativi campi in una vista a elenco quando si accede a tali oggetti nella pagina Record collegati di un record. Questo articolo descrive come creare o modificare una visualizzazione elenco nella pagina Record collegati di un record.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 1c7e6973-6e9e-4c93-9d3b-89ed90df9d14
last-update: 2026-04-01T18:23:03.000Z
git-commit-file: c04fc32836179ccbd80a7de3978493caf8ba8670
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
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '2189'
ht-degree: 1%
---

# Gestire la vista elenco in Adobe Workfront Planning

<!--
although list views in Planning are very similar to Workfront enhanced lists, keep this one separate with all the information, because of Planning standalone; some information here is also duplicated in this main Glist article: help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md
-->

<!--If the List view in Project connected pages and request forms stays the same after GTable rolls out - keep this as the List view and change the Table view to "Table redesigned view" for now; keep it "the table view" there for later-->

<span class="preview">Le informazioni evidenziate in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti. Dopo il rilascio in anteprima, le stesse funzioni sono disponibili mensilmente nell’ambiente di produzione per i clienti che hanno abilitato i rilasci rapidi. </span>

<span class="preview">Per informazioni sulle versioni rapide, vedere [Abilitare o disabilitare le versioni rapide per l&#39;organizzazione](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

È possibile visualizzare gli oggetti nella vista a elenco in Adobe Workfront Planning nelle seguenti aree:

* Pagina record connessi per i progetti nell&#39;area dei dettagli di un record

  ![Progetti nella pagina dei record connessi nella vista a elenco](assets/projects-on-connected-records-page-list-view.png)

* Elenco di moduli di richiesta a livello di tipo di record

  ![Moduli di richiesta nella vista a elenco](assets/request-forms-in-list-view.png)

In questo articolo viene descritto come spostarsi, creare o modificare una vista elenco in Workfront Planning.

Per informazioni su tutte le altre visualizzazioni disponibili in Workfront Planning, vedere [Gestione visualizzazioni record](/help/quicksilver/planning/views/manage-record-views.md).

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

## Considerazioni sulle visualizzazioni elenco

* Considerare quanto segue per la visualizzazione elenco delle pagine dei record connessi:

  * È possibile visualizzare i progetti solo nella vista a elenco della pagina record connessi di un record. La visualizzazione elenco non è disponibile per altri tipi di oggetto o record in una pagina di record connessi.

  Per informazioni sulla creazione di una pagina di record connessi, vedere [Aggiungere una pagina di record connessi a un record](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md).
  * Prima di poter visualizzare una vista elenco in una pagina di record connessi di un record, è necessario collegare i progetti Workfront con i tipi di record di Planning. Per informazioni, vedere [Tipi di record di connessione](/help/quicksilver/planning/architecture/connect-record-types.md).
  * È possibile creare più visualizzazioni elenco per i progetti nella pagina record connessi di un record.

* Considera quanto segue per la visualizzazione elenco dei moduli di richiesta:

  * Non è possibile creare o modificare visualizzazioni elenco aggiuntive per i moduli di richiesta di Planning. Workfront crea una vista elenco per i moduli di richiesta. <!--this will change-->

    Per informazioni sui moduli di richiesta, vedere [Creare e gestire un modulo di richiesta in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).
* A seconda della posizione in cui viene visualizzata, non tutte le visualizzazioni elenco dispongono di tutti gli elementi descritti in questo articolo.

## Gestire una vista a elenco {#manage-a-list-view}

>[!NOTE]
>
>Non tutte le aree visualizzate utilizzando una vista a elenco dispongono di tutti gli elementi descritti in questa sezione.

Le viste elenco di Workfront Planning sono simili agli elenchi avanzati di Workfront. La maggior parte degli elementi delle viste avanzate è disponibile anche nelle viste elenco in Workfront Planning.

Per ulteriori informazioni, vedere [Utilizzare elenchi avanzati](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

<!--
Removed - more direct steps below: 
{{step1-to-planning}}

1. (Conditional) To access a projects connected page, do the following: 

    1. Click a workspace card, then click a record type card. 
    1. From any view, click the name of a record to open the record's preview or details page. 
    1. Add a **Connected records page** for connected projects as described in the article [Add a Connected records page to a record](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md).

    The Connected records page displays projects connected to the record in the list view. 

    ![Projects on connected records page in list view](assets/projects-on-connected-records-page-list-view.png)

1. (Conditional) To access a list of request forms, do the following: 

    1. {{step1-to-planning}}

    1. (Conditional) To access a projects connected page, do the following: 

    1. Click a workspace card, then click a record type card.
    1. Click the **More** menu ![More menu](assets/more-menu.png) to the right of the record name in the header, then click **Manage request forms**.

        A list of request forms displays.

-->

1. Passare a una visualizzazione elenco in una delle aree seguenti:

   * Pagina record connessi per i progetti nell&#39;area dei dettagli di un record
   * Pagina Moduli di richiesta di un tipo di record

   >[!TIP]
   >
   ><span class="preview">Il numero di elementi nell&#39;elenco viene visualizzato a sinistra della casella di ricerca rapida nell&#39;angolo superiore destro dell&#39;elenco. Il numero riflette il numero di elementi visualizzati con i filtri applicati all’elenco. Gli elementi che non disponi delle autorizzazioni necessarie per visualizzare non vengono conteggiati. </span>


1. (Condizionale) Se disponibile, effettuare una delle seguenti operazioni per modificare la vista a elenco:

   1. Espandere il menu delle viste a discesa nell&#39;angolo superiore sinistro dell&#39;elenco per selezionare un&#39;altra vista oppure fare clic su **Nuova vista** e crearne un&#39;altra.

      Le viste vengono visualizzate in una delle seguenti sezioni:

      * **Visualizzazioni di sistema**, create da Workfront.
      * **Visualizzazioni condivise**, condivise con te da altri utenti.
      * **Visualizzazioni personali**, create da te.

      >[!TIP]
      >
      >Le visualizzazioni sono condivise in tutto il sistema. Se si crea una visualizzazione Progetti per un tipo di record, è possibile visualizzarla su altri tipi di record che visualizzano progetti collegati.
      ><span class="preview">Puoi creare sezioni personalizzate per le tue visualizzazioni. Per ulteriori informazioni, vedere [Gestire le visualizzazioni dei record](/help/quicksilver/planning/views/manage-record-views.md). </span>

   1. Passa il puntatore del mouse sul nome di una visualizzazione esistente e fai clic sul menu **Altro** ![Altro menu](assets/more-menu.png), quindi, a seconda del tipo di visualizzazioni a cui accedi, fai clic su una delle seguenti opzioni:
      * **Rinomina**, per assegnare un nuovo nome alla visualizzazione. Questa opzione è disponibile solo per **Visualizzazioni personali**.
      * **Condividi**, per condividere la visualizzazione con altri. Quando qualcuno condivide una visualizzazione con te, questa viene visualizzata nell&#39;area **Visualizzazioni condivise** del menu a discesa delle visualizzazioni. Disponibile per **Le mie viste** e **viste condivise**.
      * **Elimina**, per eliminare la visualizzazione. Non disponibile per **Visualizzazioni di sistema**.
      * <span class="preview">**Copia**, per copiare la visualizzazione.</span>
      * **Copia con le preferenze** <span class="preview">o **Copia con le mie modifiche**</span>, per copiare la visualizzazione con le modifiche apportate invece di copiare la visualizzazione originale condivisa con te. Questa opzione è disponibile solo per **Visualizzazioni di sistema** e **Visualizzazioni condivise**.
      * <span class="preview">Spostarsi nella sezione per spostare la visualizzazione in una sezione esistente o nuova. Per ulteriori informazioni, vedere [Gestire le visualizzazioni dei record](/help/quicksilver/planning/views/manage-record-views.md). </span>



      >[!NOTE]
      >
      >* Per poter modificare, condividere o eliminare una visualizzazione, è necessario disporre delle autorizzazioni di gestione.
      >
      >* Non è possibile modificare le visualizzazioni di sistema.
      >
      >* È possibile reimpostare una visualizzazione condivisa con l&#39;utente che dispone solo delle autorizzazioni necessarie per la visualizzazione, dopo averla modificata per ripristinarne le preferenze originali, oppure copiarla con le modifiche e condividere la copia. Per ulteriori informazioni, vedere [Utilizzare elenchi avanzati](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

   1. Fai clic sull&#39;icona **Filtro** ![Icona Filtro](assets/filter-icon.png) per aggiungere un filtro alla visualizzazione. I risultati vengono filtrati immediatamente nell’elenco. Non è possibile salvare e denominare i filtri. I filtri vengono ricordati quando accedi alla pagina in futuro e fanno parte di visualizzazioni condivise.

      >[!TIP]
      >
      >* Per applicare un filtro personalizzato, seleziona una delle seguenti opzioni per un valore di campo:
      >
      >   * **Utente connesso** per fare riferimento all&#39;utente connesso nei campi relativi agli utenti.
      >
      >   * **I miei team** o **Il mio team principale** per fare riferimento ai tuoi team nei campi che si riferiscono ai team.
      >
      >   * **I miei gruppi** o **Il mio gruppo predefinito** fa riferimento ai tuoi gruppi nei campi che fanno riferimento ai gruppi.
      >
      >   * **La mia azienda** per fare riferimento alla tua azienda nei campi che si riferiscono alle aziende.
      > 
      >   * **I miei ruoli** o **Il mio ruolo principale** per fare riferimento alle tue mansioni nei campi che fanno riferimento alle mansioni.
      <!--
        >* <span class="preview">When you filter by date, you can apply relative dates to make the filter more flexible. The results update every time the view loads without having to modify the filter. Choose from the following relative dates: </span>
        >
        >    <div class="preview">
        >
        >   * **Is today**
        >   * **Is yesterday**
        >   * **Is tomorrow**
        >   * **Is this month**
        >   * **Is last month**
        >   * **Is next month**
        >
        >  </div>
        -->

   1. Fai clic sull&#39;icona **Colonne** ![Icona Colonne](assets/columns-icon.png) per selezionare le colonne da visualizzare o da nascondere nella visualizzazione.
   1. Passa il puntatore del mouse sul nome di una colonna, fai clic sulla freccia rivolta verso il basso a sinistra del nome della colonna, quindi fai clic su una delle seguenti opzioni:
      * **Rinomina**, per aggiungere una **etichetta personalizzata** per la colonna. Il nome del campo originale in Workfront non cambia.
      * **Ordina**, per ordinare l&#39;elenco in base al campo selezionato. All’intestazione della colonna viene aggiunta un’icona di ordinamento che indica la direzione dell’ordinamento.
   1. Fare clic sull&#39;intestazione di una colonna, quindi trascinarla in un&#39;altra posizione nell&#39;elenco.

      Impossibile spostare la prima colonna.
   1. Fai clic sull&#39;icona **+** nell&#39;angolo superiore destro dell&#39;elenco per aggiungere o rimuovere colonne dall&#39;elenco, quindi fai clic su **Salva**.

      Verrà aperto **Gestione colonne**.

      È possibile aggiungere solo campi esistenti alla visualizzazione elenco.
      Non è possibile rimuovere il campo principale nella vista a elenco visualizzato nella prima colonna.

   1. Fare clic sull&#39;icona **Formatta celle** ![Formatta celle icona](assets/format-cells-icon.png). Viene visualizzata la casella **Formato**. <!--change the name of the box when they update it-->
      Effettua le seguenti operazioni:

      1. Fai clic su **Aggiungi condizione**.
      1. Nella riga **If**, selezionare un campo, scegliere un valore di campo e aggiungere un modificatore. I modificatori cambiano a seconda del tipo di campo scelto.

         >[!TIP]
         >
         >Solo i campi visibili nella vista a elenco sono disponibili per la formattazione condizionale.

      1. (Facoltativo) Anziché aggiungere un valore di campo, fare clic sull&#39;icona **Confronta con un altro campo** ![Confronta con un altro campo](assets/compare-to-another-field-icon.png) e scegliere un campo di cui si desidera confrontare il valore con il valore del campo selezionato. Ad esempio, puoi confrontare i campi Proprietario progetto e Sponsor progetto.

         >[!TIP]
         >
         >Solo i campi visibili nella vista a elenco sono disponibili per la formattazione condizionale. I campi da confrontare devono essere dello stesso tipo.

      1. (Facoltativo) Fai clic su **Aggiungi condizione** nella riga **If** per aggiungere altre condizioni alla stessa regola.

         >[!TIP]
         >
         >È possibile aggiungere fino a 10 condizioni in una regola di condizionamento e disporre di un massimo di 20 regole per un campo.

      1. Fare clic sul connettore **Or** tra le condizioni per passare a **And** e indicare che è necessario soddisfare più condizioni contemporaneamente. **Or** è il connettore predefinito.
      1. Nella riga **Formato** selezionare un campo per indicare la colonna da formattare. <!--edit this area, if it changes names??-->
      1. (Facoltativo) Fai clic sull&#39;icona **cerchio colore** ![icona cerchio colore](assets/color-circle.png) accanto al campo selezionato, per espanderlo e scegliere un altro colore nell&#39;area **Riempimento cella** per modificare il colore dello sfondo in una cella o scegliere un colore dall&#39;area **Colore testo** per modificare il colore del testo in una cella.
      1. Fai clic sull&#39;icona **Formato testo** ![Icona Formato testo](assets/text-format-icon.png) e seleziona una delle seguenti opzioni per formattare il testo in una cella:
         * Grassetto
         * Corsivo

      1. Attivare l&#39;impostazione **Applica a riga** per applicare la formattazione all&#39;intera riga del campo che soddisfa le condizioni.
      1. (Facoltativo) Fai clic su **Aggiungi condizione** nella casella **Formato** per aggiungere un&#39;altra regola per un altro campo e ripetere i passaggi precedenti.
      1. (Facoltativo) Fai clic su **Cancella tutto** per rimuovere tutta la formattazione.
      1. Fare clic all&#39;esterno della casella **Formato** per chiuderla.

         In questo modo si ritorna alla vista elenco.
         La formattazione viene applicata immediatamente alla visualizzazione elenco.
         Accanto all&#39;icona **Formatta celle** è presente un punto blu per indicare che alla visualizzazione è applicata una formattazione speciale.

   1. (Facoltativo) Fai clic sull&#39;icona **Raggruppamento** ![Icona Raggruppamento](assets/grouping-icon.png) per raggruppare gli elementi nell&#39;elenco in base a un campo comune. Seleziona una delle opzioni oppure utilizza la barra di ricerca per trovare un campo.

      Il campo deve essere una colonna nell&#39;elenco prima di poter essere raggruppato in base a esso. Non tutti i tipi di campo possono essere utilizzati per i raggruppamenti.

   1. Fai clic sull&#39;icona **Altezza riga** ![Icona Altezza riga](assets/row-height-icon.png) per aggiornare la lunghezza verticale di una riga. Scegli una tra le opzioni seguenti:

      * Piccola
      * Standard. Questa è la scelta predefinita.
      * Canale
      * Alta

      <!--leave these here, although they duplicate for Enhanced lists in Workfront-->

1. (Facoltativo) Aggiungi una parola chiave nella casella di ricerca nell’angolo superiore destro dell’elenco per cercare un elemento.

   Gli elementi che corrispondono al termine di ricerca sono evidenziati nell&#39;elenco.

   <span class="preview">L&#39;elenco è filtrato in modo da visualizzare solo gli elementi corrispondenti alla ricerca. </span>

1. (Facoltativo e condizionale) Nella pagina Progetti <!--change projects to items here when more items will display in the Glist--> connessi, per aggiungere altri elementi all&#39;elenco e collegarli automaticamente al record selezionato, eseguire una delle operazioni seguenti:

   * Fai clic su **Connetti record** nell&#39;angolo superiore destro dell&#39;elenco per aggiungere elementi esistenti.
   * Fai clic su **Nuova riga** in fondo all&#39;elenco per aggiungere nuovi elementi.
1. Fare clic sul nome di un elemento nell&#39;elenco per aprirlo in un&#39;altra scheda del browser.
1. Fare doppio clic all&#39;interno di una cella dell&#39;elenco per modificare le informazioni di un campo, quindi premere Invio per salvare le modifiche.

   Alcuni campi sono di sola lettura. Ad esempio, la percentuale di completamento di un progetto è un campo calcolato dal sistema e non è possibile modificarlo manualmente.

1. (Condizionale) Per i campi di tipo seleziona, utilizza le frecce della tastiera per spostarti nell’elenco delle opzioni, quindi premi la barra spaziatrice per selezionare la scelta corretta.

   Utilizza la riga **Ricerca** in Seleziona tipi di campi per trovare l&#39;opzione giusta.

   Se non viene trovato alcun risultato, puoi aggiungere nuove opzioni direttamente dalla cella del campo. Questa funzione potrebbe non essere disponibile in tutti gli elenchi.

1. Passa il puntatore del mouse sul nome di un elemento nell&#39;elenco e fai clic sul menu **Altro** [Altro menu](assets/more-menu.png) e fai clic su **Visualizza** per aprire l&#39;elemento in un&#39;altra scheda

   Oppure

   Seleziona uno o più elementi e osserva la barra delle azioni nella parte inferiore dell’elenco, quindi fai clic su uno dei seguenti, se disponibile.

   A seconda dell&#39;area da cui si accede alla vista a elenco, fare clic su una delle opzioni seguenti:

   * **Elimina** per eliminare l&#39;elemento. Quando si elimina un progetto, questo viene disconnesso dal record e spostato nel Cestino di Workfront. Gli amministratori di Workfront possono recuperare i progetti eliminati fino a 30 giorni dopo la loro eliminazione. L’eliminazione di un modulo non comporta l’eliminazione delle richieste o dei record creati al momento dell’invio del modulo.
   * **Disconnetti** nella pagina Progetti connessi, per disconnettere un progetto dal record. Se si disconnette un progetto, verranno rimossi anche tutti i valori dei campi di ricerca dal record corrente.

     ![Barra delle azioni nella visualizzazione Elenco della pagina Record connessi](assets/actions-bar-connected-records-page-list-view.png)

   * **Modifica modulo**: apre un modulo di richiesta Planning e consente di modificarlo.
   * **Annulla pubblicazione**: annulla la pubblicazione di un modulo di richiesta. In questo modo il modulo viene rimosso dall’area Richieste e gli utenti non possono più aggiungere richieste a questo tipo di record.
   * **Condividi**: apre la casella Condivisione per un modulo di richiesta da condividere con altri utenti.
   * **Copia collegamento**: copia un collegamento a un modulo di richiesta Planning per consentirne la condivisione con altri utenti. Se il modulo viene condiviso pubblicamente, è possibile condividere il collegamento con utenti esterni a Workfront Planning.

     ![Barra delle azioni nell&#39;elenco delle richieste di Planning](assets/actions-bar-in-inake-forms-list.png)



