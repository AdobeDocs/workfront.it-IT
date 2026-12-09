---
title: Configurare trimestri personalizzati per Adobe Workfront Planning
description: È possibile configurare trimestri, settimane, eventi e festività personalizzati in un calendario a livello di sistema per renderli disponibili nella vista Timeline di Planning.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T17:05:24.237Z'
TQID: 'https://experienceleague.adobe.com/JIJ8wKReXCs81KDTSOSZfxl-9ZR-VH1GWYq4rrG-Pf8'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '1495'
ht-degree: 6%
---
<!--add to TOC-->
<!--add to miniTOC-->

# Configurare trimestri personalizzati per Adobe Workfront Planning

<!--at Production release - change the title to: Configure Dates and events for Adobe Workfront Planning-->

{{planning-important-intro}}

<span class="preview">Le informazioni evidenziate in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti. Dopo il rilascio in anteprima, le stesse funzioni sono disponibili mensilmente nell’ambiente di produzione per i clienti che hanno abilitato i rilasci rapidi. </span>

<span class="preview">Per informazioni sulle versioni rapide, vedere [Abilitare o disabilitare le versioni rapide per l&#39;organizzazione](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


In qualità di amministratore di Workfront, puoi creare un calendario degli eventi personalizzato per Adobe Workfront Planning durante la configurazione dei trimestri personalizzati per la tua organizzazione.

A seconda dei prodotti acquistati dalla società, è possibile configurare il seguente numero di trimestri nell&#39;area di configurazione di Workfront:

* I clienti che hanno acquistato solo Workfront possono configurare fino a otto trimestri personalizzati per il proprio sistema Adobe Workfront.

* I clienti che hanno acquistato Workfront e Workfront Planning possono configurare fino a 100 trimestri per il proprio sistema Workfront, disponibili anche in Planning.

* I clienti che hanno acquistato Workfront e Workfront Planning possono configurare settimane personalizzate per ogni trimestre. Le settimane personalizzate sono visibili nelle visualizzazioni Timeline di Planning.

Puoi includere quanto segue nel calendario degli eventi personalizzato:

* Trimestri e settimane personalizzati
* <span class="preview">Festività locali relative alla tua località</span>
* <span class="preview">Eventi personalizzati</span>

Una volta configurati questi eventi, tutti gli utenti dell’organizzazione li visualizzeranno nella vista Timeline, se questa opzione è abilitata nell’area Impostazioni della vista.

Per informazioni, consulta [Gestire la vista timeline](/help/quicksilver/planning/views/manage-the-timeline-view.md).

Questa funzionalità è disponibile anche in Collaboratore per Workfront e altri strumenti MCP.

>[!IMPORTANT]
>
>In questo articolo viene descritto come configurare trimestri, settimane, date ed eventi personalizzati quando la società ha acquistato un pacchetto Workfront Planning oltre a un pacchetto Workflow. La funzionalità qui descritta non è disponibile in Workfront se acquistata come pacchetto separato senza un pacchetto di Planning.
>
>Per informazioni sulla configurazione dei trimestri personalizzati per Workfront Planning quando l&#39;organizzazione non ha acquistato un pacchetto Planning, vedere [Abilitare i trimestri personalizzati](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).


## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] pacchetto</td> 
   <td><p>Qualsiasi</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] pacchetto</td> 
   <td><p>Qualsiasi pacchetto Planning in aggiunta a un pacchetto Workfront o qualsiasi pacchetto Planning acquistato come prodotto standalone</p></td> 
  </tr>
  <tr> 
   <td>[!DNL Adobe Workfront] licenza</td> 
   <td><p>[!UICONTROL Workflow Standard], se è stato acquistato un pacchetto Workflow</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] licenza</td> 
   <td><p>[!UICONTROL Planning Standard]</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>Configurazioni del livello di accesso</td> 
   <td>[!UICONTROL Amministratore di sistema]</td> 
  </tr> 
 </tbody> 
</table>

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Configurare trimestri, date ed eventi personalizzati per Workfront Planning

<!--title might change at production??-->

A seconda dell’ambiente a cui accedi, la configurazione di trimestri, date ed eventi personalizzati varia.

### Impostare trimestri personalizzati per Workfront Planning nell&#39;ambiente di produzione

{{step-1-to-setup}}

1. Fai clic su **[!UICONTROL Trimestri personalizzati]**.

1. Select **[!UICONTROL Abilita Trimestri Personalizzati]**.

1. Digita un nome per il trimestre personalizzato. Ad esempio, &quot;Fiscal Q1 2021&quot;.
1. Date di inizio e fine del trimestre personalizzato in Select.

1. (Facoltativo) Select **Avvia una nuova sequenza settimanale personalizzata**.

   Se selezionata, questa opzione imposta l&#39;inizio del trimestre personalizzato come inizio della prima settimana personalizzata del trimestre nella visualizzazione della sequenza temporale di Planning.
1. (Facoltativo) Nell&#39;area **Formato etichetta settimana personalizzato**, scegliere il **Formato** per le etichette settimana personalizzate. Scegli una tra le opzioni seguenti:

   * **W1, W2, W3 ...** . Questo è il formato predefinito.
   * **FW1, FW2, FW3 ...**
   * **Settimana1, Settimana 2, Settimana 3, ...**
   * **Personalizzato**

1. (Condizionale) Se hai selezionato **Personalizzato** per il campo **Formato**, digita una **Etichetta personalizzata** per identificare le settimane personalizzate.

   Le settimane personalizzate vengono visualizzate nelle visualizzazioni timeline di Planning.

   >[!TIP]
   >
   >Quando aggiungi un’etichetta personalizzata, puoi digitare fino a 100 caratteri.
   >
   >È possibile indicare il nome della prima settimana e le settimane successive utilizzeranno la stessa etichetta seguita da un numero sequenziale.
   >
   >Ad esempio, una **etichetta personalizzata** di &quot;Settimana fiscale&quot; aggiungerà le etichette &quot;Settimana fiscale 1, Settimana fiscale 2, Settimana fiscale 3 ...&quot; al resto delle settimane nella sequenza.

1. (Facoltativo) Fai clic su **[!UICONTROL Aggiungi trimestre personalizzato]** per aggiungere altri trimestri personalizzati al sistema.

1. (Facoltativo e condizionale) Per visualizzare i trimestri e le settimane personalizzati in Workfront Planning, passare a una pagina del tipo di record e aprire una visualizzazione della sequenza temporale. Nella visualizzazione vengono visualizzati i nuovi trimestri e settimane personalizzati.

   >[!TIP]
   >
   >Se li hai appena configurati, potrebbe essere necessario aggiornare la pagina.


   Per informazioni, consulta [Gestire la vista timeline](/help/quicksilver/planning/views/manage-the-timeline-view.md).

   >[!IMPORTANT]
   >
   > Non è possibile salvare i trimestri personalizzati in presenza di spazi o sovrapposizioni tra i trimestri.
   >![Trimestri personalizzati con avviso di sovrapposizione](assets/custom-quarters-with-overlap-warning-red-outline.png)

   <!--
    1. (Optional and conditional) If your company purchased only [!DNL Workfront], without [!DNL Workfront Planning], create a reporting element that refers to the fiscal quarters.
    **Example:** Create a filter for a [!UICONTROL project] list and include the Planned Completion Date of a project referencing the custom quarters.
    ![Project filter with custom quarters](assets/example-of-project-filter-with-custom-quarters.png)
    The references to "This Quarter", "Next Quarter", and "Last Quarter" are replaced with new references to the custom quarters.
    For information about reporting elements, see [Reporting elements: filters, views, and groupings](../../../reports-and-dashboards/reports/reporting-elements/reporting-elements-filters-views-groupings.md).
    For information about creating filters, see [Create or edit filters in [!DNL Adobe Workfront]](../../../reports-and-dashboards/reports/reporting-elements/create-filters.md).
    -->

1. (Facoltativo) Vai a una pagina del tipo di record e apri una visualizzazione della timeline. Nella visualizzazione vengono visualizzati i nuovi trimestri personalizzati.

   Per informazioni, consulta [Gestire la vista timeline](/help/quicksilver/planning/views/manage-the-timeline-view.md).

   Per informazioni sulla visualizzazione dei trimestri personalizzati in Workfront, vedere [Abilitare i trimestri personalizzati](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

<div class="preview">

### Impostare trimestri personalizzati per Workfront Planning nell&#39;ambiente di anteprima

Oltre ai trimestri e alle settimane personalizzati, è possibile aggiungere eventi personalizzati e festività alla visualizzazione della sequenza temporale di Planning.

{{step-1-to-setup}}

1. Fare clic su **[!UICONTROL Date ed eventi]**.
1. Fare clic su una delle seguenti opzioni e seguire i passaggi descritti nelle sezioni seguenti:

   * [Trimestri personalizzati](#configure-custom-quarters)
   * [Festività regionali](#configure-regional-holidays)
   * [Eventi personalizzati](#configure-custom-events)

#### Configura trimestri personalizzati

1. Inizia a configurare **Date ed eventi** come descritto in precedenza, quindi fai clic su **Trimestri personalizzati**.

   ![Trimestri personalizzati per Planning](assets/custom-quarters-in-setup-dates-and-times-for-planning.png)

1. Digita un nome per il trimestre personalizzato. Ad esempio, &quot;Fiscal Q1 2021&quot;.
1. Date di inizio e fine del trimestre personalizzato in Select.

1. (Facoltativo) Select **Avvia una nuova sequenza settimanale personalizzata**.

   Se selezionata, questa opzione imposta l&#39;inizio del trimestre personalizzato come inizio della prima settimana personalizzata del trimestre nella visualizzazione della sequenza temporale di Planning.
1. (Facoltativo) Nell&#39;area **Formato etichetta settimana personalizzato**, scegliere il **Formato** per le etichette settimana personalizzate. Scegli una tra le opzioni seguenti:

   * **W1, W2, W3 ...** . Questo è il formato predefinito.
   * **FW1, FW2, FW3 ...**
   * **Settimana1, Settimana 2, Settimana 3, ...**
   * **Personalizzato**

1. (Condizionale) Se hai selezionato **Personalizzato** per il campo **Formato**, digita una **Etichetta personalizzata** per identificare le settimane personalizzate.

   Le settimane personalizzate vengono visualizzate nelle visualizzazioni timeline di Planning.

   >[!TIP]
   >
   >Quando aggiungi un’etichetta personalizzata, puoi digitare fino a 100 caratteri.
   >
   >È possibile indicare il nome della prima settimana e le settimane successive utilizzeranno la stessa etichetta seguita da un numero sequenziale.
   >
   >Ad esempio, una **etichetta personalizzata** di &quot;Settimana fiscale&quot; aggiungerà le etichette &quot;Settimana fiscale 1, Settimana fiscale 2, Settimana fiscale 3 ...&quot; al resto delle settimane nella sequenza.

1. (Facoltativo) Fai clic su **[!UICONTROL Aggiungi trimestre personalizzato]** per aggiungere altri trimestri personalizzati al sistema.

   >[!IMPORTANT]
   >
   > Se la tua azienda ha acquistato [!DNL Workfront Planning], non puoi salvare i trimestri personalizzati se ci sono spazi o sovrapposizioni tra i trimestri.
   >![Trimestri personalizzati con avviso di sovrapposizione](assets/custom-quarters-with-overlap-warning-red-outline.png)
   >Gli spazi vuoti e le sovrapposizioni tra i trimestri sono consentiti solo per i clienti [!DNL Workfront].

1. (Facoltativo e condizionale) Per visualizzare i trimestri e le settimane personalizzati in Workfront Planning, passare a una pagina del tipo di record e aprire una visualizzazione della sequenza temporale. Nella visualizzazione vengono visualizzati i nuovi trimestri e settimane personalizzati.

   Per informazioni, consulta [Gestire la vista timeline](/help/quicksilver/planning/views/manage-the-timeline-view.md).

   Per informazioni sulla visualizzazione dei trimestri personalizzati in Workfront, vedere [Abilitare i trimestri personalizzati](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).


#### Configurare le festività regionali

1. Inizia a configurare **Date ed eventi** come descritto in precedenza, quindi fai clic su **Vacanze regionali**.

   ![Festività locali nella configurazione](assets/regional-holidays-in-setup.png)

1. Inizia a digitare il nome di un paese nella casella di ricerca **Calendari non selezionati**, quindi fai clic sull&#39;icona + per aggiungerlo all&#39;elenco **Calendari selezionati** oppure seleziona le singole festività da aggiungere al calendario.

   Nell&#39;anteprima del calendario a destra vengono visualizzate le festività associate al calendario selezionato.

   Workfront configura i calendari disponibili e non è possibile modificarli.
1. (Facoltativo) Espandere uno dei calendari selezionati e deselezionare le festività che non si desidera includere.

   Il calendario viene salvato automaticamente.

1. Vai a **Menu principale** > **Planning** > area di lavoro > un tipo di record > una visualizzazione della sequenza temporale per visualizzare la sezione **Vacanze ed eventi** nella parte superiore della visualizzazione della sequenza temporale. Devi selezionare questa opzione per visualizzare questa sezione nelle **Impostazioni** della tua visualizzazione.

   Per informazioni, consulta [Gestire la vista timeline](/help/quicksilver/planning/views/manage-the-timeline-view.md).

#### Configurare eventi personalizzati

1. Inizia a configurare **Date ed eventi** come descritto in precedenza, quindi fai clic su **Eventi personalizzati**.

   ![Eventi personalizzati nella configurazione](assets/custom-events-in-setup.png)

1. Esegui una delle operazioni seguenti:

   * Inizia a digitare il nome di un evento nel calendario predefinito **Eventi personalizzati** e aggiungi **Data inizio** e **Data fine**.

     >[!TIP]
     >
     >Il calendario Eventi personalizzati è disponibile per impostazione predefinita, ma un amministratore potrebbe rinominarlo.
   * Dal **menu a discesa**, selezionare un altro calendario oppure fare clic su **Nuovo calendario eventi** per crearne uno. Aggiungi un **Nome**, quindi fai clic su **Crea**.
   * Fare clic su **Carica file** per aggiungere un file CSV, Excel o iCalendar (con estensione ics) contenente gli eventi.
   * Fai doppio clic su un giorno del calendario per aprire la casella **Nuovo evento** e aggiungere un evento personalizzato, scegli un **Nome**, un **Calendario eventi**, un **Colore**, una **Data inizio** e una **Data fine** per salvarlo.

   Nell&#39;anteprima del calendario a destra, inizierai a visualizzare gli eventi dal calendario selezionato.

   Il calendario viene salvato automaticamente.
1. (Facoltativo) Per rimuovere un evento dal calendario, passa il cursore del mouse sul nome dell&#39;evento nell&#39;elenco a sinistra del calendario, quindi fai clic su **Altro** > **Elimina**. L’evento viene rimosso immediatamente dal calendario e non può essere recuperato.

1. Vai a **Menu principale** > **Planning** > area di lavoro > un tipo di record > una visualizzazione della sequenza temporale per visualizzare la sezione **Vacanze ed eventi** nella parte superiore della visualizzazione della sequenza temporale. Devi selezionare questa opzione per visualizzare questa sezione nelle **Impostazioni** della tua visualizzazione.

   Per informazioni, consulta [Gestire la vista timeline](/help/quicksilver/planning/views/manage-the-timeline-view.md).

</div>
