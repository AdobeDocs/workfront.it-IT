---
product-area: Canvas Dashboards
navigation-topic: report-types
title: Generare un rapporto del grafico in una dashboard dell’area di lavoro
description: È possibile aggiungere a un dashboard di Canvas un report di grafici che visualizza i dati sotto forma di barre, colonne, linee o grafici a torta.
author: Courtney
feature: Reports and Dashboards
exl-id: 4262cae8-602f-416d-94b9-409eb9d6241c
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/9ZMHrzOvdpkdnbBapJ65HFLutu0lfYmSOCamto-AU0c
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 67b9e51f20f9f585ff259c68977b45d4bb1e1305
workflow-type: tm+mt
source-wordcount: '1957'
ht-degree: 7%
---
# Generare un rapporto del grafico in una dashboard dell’area di lavoro

{{highlighted-preview}}

>[!IMPORTANT]
>
>La funzione Dashboard di Canvas è attualmente disponibile solo per gli utenti che partecipano alla fase beta. Alcune parti della caratteristica potrebbero non essere complete o non funzionare come previsto in questa fase. Invia un feedback relativo alla tua esperienza seguendo le istruzioni riportate nella sezione [Provide feedback](/help/quicksilver/product-announcements/betas/canvas-dashboards-beta/canvas-dashboards-beta-information.md#provide-feedback) dell&#39;articolo di panoramica di Canvas Dashboards beta.<br>
>In caso di feedback su un possibile bug o problema tecnico, invia un ticket al supporto Workfront. Per ulteriori informazioni, vedere [Contattare l&#39;Assistenza clienti](/help/quicksilver/workfront-basics/tips-tricks-and-troubleshooting/contact-customer-support.md).<br>


Puoi generare e aggiungere un rapporto di grafico a un dashboard di Canvas per visualizzare i dati come grafico a barre, a colonne, a linee o a torta.

![Report grafico](assets/chart-report-main.png)

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Pacchetto Adobe Workfront</p></td> 
   <td> 
<p>Qualsiasi </p> 
   </td> 
<tr> 
 <tr> 
   <td role="rowheader"><p>Licenza di Adobe Workfront</p></td> 
   <td> 
<p>Standard</p> 
<p>Piano</p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Configurazioni del livello di accesso</p></td> 
   <td><p>Modificare l’accesso a rapporti, dashboard e calendari</p>
  </td> 
  </tr>  
</tbody> 
</table>

Per ulteriori dettagli sulle informazioni contenute in questa tabella, consulta [Requisiti di accesso nella documentazione Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).
+++

## Prerequisiti

È necessario creare un dashboard prima di creare un report grafico. Per ulteriori informazioni, vedere [Creare un dashboard Canvas](/help/quicksilver/reports-and-dashboards/canvas-dashboards/create-dashboards/create-dashboards.md).

## Generare un rapporto del grafico in una dashboard dell’area di lavoro

Sono disponibili molte opzioni di configurazione per la creazione di un rapporto grafico. In questa sezione ti guideremo attraverso il processo generale di creazione di un elemento.

{{step1-to-dashboards}}

1. Nel pannello a sinistra, fai clic su **Dashboard canvas**, quindi fai clic sul nome del dashboard a cui aggiungere il report.

1. Fai clic su **Aggiungi report** nell&#39;angolo superiore destro della pagina.

1. Nella casella **Aggiungi report** selezionare **Crea report**.

1. Sul lato sinistro, selezionare **Grafico**.

1. Nell&#39;angolo in alto a destra, fai clic su **Crea rapporto**.

1. (Facoltativo) Segui i passaggi seguenti per configurare la sezione **Dettagli**:

   1. Immetti un rapporto **Nome**.

   1. Immetti un rapporto **Descrizione**.

   1. Se lo desideri, deseleziona la casella **Mostra serie extra come &quot;Altro&quot;**.

      >[!NOTE]
      >
      >È possibile visualizzare in un grafico un massimo di 60 serie. Se questa casella è selezionata, tutte le serie al di sopra del limite vengono consolidate in un raggruppamento **Altro** nel grafico.

   1. (Facoltativo) Nel campo **Esegui il report con i diritti di accesso di**, inizia a digitare il nome dell&#39;utente di cui desideri utilizzare le autorizzazioni, quindi seleziona l&#39;utente quando viene visualizzato nell&#39;elenco. Quando configuri un report per l’esecuzione come altro utente, tutti gli utenti del dashboard visualizzano gli stessi dati, indipendentemente dal proprio livello di accesso. Se non selezioni un utente, ogni visualizzatore visualizza i dati in base alle proprie autorizzazioni.

      >[!IMPORTANT]
      >
      >Se l’utente selezionato viene disattivato o perde l’accesso alle aree di lavoro o ai tipi di record rilevanti, il rapporto potrebbe visualizzare dati incompleti o non essere riprodotto correttamente.


1. Scegliere il tipo di grafico da creare:
   * [Grafico a barre, a colonne o a linee](#bar-column-or-line-chart)
   * [Grafico a torta](#pie-chart)

### Grafico a barre, a colonne o a linee

>[!NOTE]
>
>Potrebbero essere presenti campi aggiuntivi a seconda del tipo di campo selezionato. Le opzioni descritte di seguito sono standard per tutti i tipi di campo.


1. Nel pannello a sinistra, fai clic sull&#39;icona **Genera grafico** ![Genera grafico](assets/build-chart-icon.png).

1. Nel menu a discesa **Tipo di grafico**, selezionare **Barra**, **Colonna** o **Riga**.
1. Nel secondo menu a discesa, seleziona la barra, la colonna o il tipo di riga:
   * **Semplice**
   * **Serie multiple**
   * **In pila**

1. Nella sezione **Asse inferiore (X)**, selezionare il **Campo aggiornamento**, quindi individuare e selezionare il campo contenente i dati che verranno riepilogati nel grafico.
1. Nell&#39;elenco a discesa **Tipo di aggregazione** selezionare la modalità di rollup dei dati per produrre l&#39;output del grafico.
1. (Facoltativo) Aggiungi un’etichetta di asse nello spazio fornito.
1. (Facoltativo) Attiva **Nascondi asse**.
1. (Facoltativo) Immettere un **valore riga di riferimento** per impostare una destinazione o una soglia nel grafico.
1. Scegliere un tipo di **riga** dal menu a discesa.
1. Select il pulsante **Aggiorna campo** sotto la seconda sezione, quindi individuare e selezionare il secondo campo che si desidera visualizzare nel grafico.


### Grafico a torta

>[!NOTE]
>
>Potrebbero essere presenti campi aggiuntivi a seconda del tipo di campo selezionato. Le opzioni descritte di seguito sono standard per tutti i tipi di campo.


1. Nel pannello a sinistra, fai clic sull&#39;icona **Genera grafico** ![Genera grafico](assets/build-chart-icon.png).

1. Nel menu a discesa **Tipo di grafico**, selezionare **Barra**.
1. Nella sezione **Metrica**, seleziona il **Campo di aggiornamento**, quindi individua e seleziona il campo contenente i dati che verranno riepilogati nel grafico.
1. Nell&#39;elenco a discesa **Tipo di aggregazione** selezionare la modalità di rollup dei dati per produrre l&#39;output del grafico.
1. Nella sezione **Segmento**, seleziona il **Campo di aggiornamento**, quindi individua e seleziona il campo contenente i segmenti che desideri visualizzare nel grafico a torta.
1. (Facoltativo) Nella sezione **Torta**, attiva **Mostra etichette segmento** per visualizzare le etichette dei segmenti.
1. (Facoltativo) Attiva **Mostra totale** per visualizzare il totale al centro del grafico. Quando questa opzione è attivata, sono disponibili opzioni aggiuntive per visualizzare un&#39;etichetta centrale e scegliere il formato del valore.

>[!NOTE]
>
>I tipi di aggregazione vengono visualizzati come segue:
>
>* Conta tipi di aggregazione: il valore centrale visualizzato è un conteggio di tutti i segmenti del grafico.
>* Somma tipi di aggregazione: il valore centrale visualizzato è il totale aggregato del valore numerico o di valuta.
>* Tipi di aggregazione media, massima e minima: il valore centrale visualizza di conseguenza il valore medio, massimo o minimo.

1. (Facoltativo) Nella sezione Legenda, attiva **Mostra legenda** per visualizzare la legenda del grafico.

1. (Facoltativo) Scegli una **posizione legenda** dal menu a discesa.

## Configurare impostazioni aggiuntive per i report grafico

### Filtri

Nel pannello a sinistra, fai clic sull&#39;icona **Filtro** ![Filtro](assets/filter-icon.png), quindi configura le condizioni che determinano quali dati visualizzare.

Per ulteriori informazioni, vedere [Filtrare un report in un dashboard Canvas](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-a-report.md).

### Impostazioni di espansione

Segui i passaggi seguenti per configurare la sezione **Impostazioni colonna di espansione**:

1. Nel pannello a sinistra, fai clic sull&#39;icona **Colonne espansione** ![Colonne espansione](assets/drilldown-column.png). I campi del grafico vengono visualizzati automaticamente come colonne nella sezione di anteprima a destra.

1. (Facoltativo) Per aggiornare una delle configurazioni di colonna esistenti, seleziona la colonna da aggiornare nella sezione **Colonne correnti**, quindi aggiorna le informazioni desiderate (ad esempio etichetta, stato del collegamento e condizioni).

1. Fare clic su **Aggiungi colonna** e quindi selezionare il campo che si desidera visualizzare come colonna nella tabella. Ripetere questo processo per ogni colonna che si desidera aggiungere.

1. <span class="preview">Configurare le opzioni di ordinamento predefinite:</span>

   1. <span class="preview">Per abilitare l&#39;ordinamento per una colonna, nella scheda **Colonne** fare clic sull&#39;icona **Ordina** ![Ordina](assets/add-sort-icon.png).</span>
   1. <span class="preview">Per impostare l&#39;ordinamento crescente o decrescente come predefinito, fare clic sulla scheda **Ordinamento** nella parte superiore della pagina, quindi fare clic sull&#39;icona di ordinamento **Ascendente** ![Ascendente](assets/ascending-icon.png) o **Decrescente** ![Decrescente](assets/descending-icon.png) accanto alla colonna desiderata. L&#39;anteprima della tabella viene aggiornata in base al nuovo ordinamento.</span>
   1. <span class="preview">Per rimuovere la possibilità di ordinare in base a una colonna, fare clic sulla scheda **Ordina** nella parte superiore della pagina, quindi fare clic sull&#39;icona **Elimina** ![Crescente](assets/delete.png) accanto alla colonna desiderata. L&#39;anteprima della tabella viene aggiornata in base al nuovo ordinamento.</span>

### Impostazioni del gruppo di espansione

1. Nel pannello a sinistra, fai clic sull&#39;icona **Impostazioni gruppo di espansione** ![Impostazioni gruppo](assets/drilldown-group-icon.png), quindi aggiungi i raggruppamenti per la tabella di espansione.

1. <span class="preview">(Facoltativo) Per raggruppare un campo data in base a un periodo di tempo specifico, fare clic su **Raggruppa per** e selezionare l&#39;opzione desiderata.</span>

   Per ulteriori informazioni, vedere [Configurare i raggruppamenti di espansione nei report grafico e KPI](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md#configure-drilldown-groupings-in-chart-and-kpi-reports) in [Raggruppare i dati dei report in un dashboard Canvas](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md).

1. Fai clic su **Salva** per creare il report e aggiungerlo al dashboard.

## Creare un esempio di rapporto di grafico

In questa sezione verranno descritti i passaggi necessari per creare un istogramma in cui vengano visualizzate le attività scadute per proprietario del progetto.

{{step1-to-dashboards}}

1. Nel pannello a sinistra, fai clic su **Dashboard canvas**, quindi fai clic sul nome del dashboard a cui aggiungere il report.

1. Fai clic su **Aggiungi report** nell&#39;angolo superiore destro della pagina.

1. Nella casella **Aggiungi report** selezionare **Crea report**.

1. Sul lato sinistro, selezionare **Grafico**.

1. Nell&#39;angolo in alto a destra, fai clic su **Crea rapporto**.

1. Segui i passaggi seguenti per configurare la sezione **Dettagli**:

   1. Immetti un report **Nome** (ad esempio *Attività scadute dal proprietario del progetto*).

   1. Immetti un rapporto **Descrizione**.

1. Segui i passaggi seguenti per configurare la sezione **Genera grafico**:

   1. Nel pannello a sinistra, fai clic sull&#39;icona **Genera grafico**.

   1. Nel menu a discesa **Tipo di grafico**, selezionare **Colonna**.

   1. Nel menu a discesa **Tipo colonna**, selezionare **Semplice**.

   1. Select il pulsante **Aggiorna campo** sotto la sezione **Asse inferiore (X)**, quindi individua e seleziona il campo **Attività** > **Progetto** > **Proprietario** > **Nome**.

      ![Aggiorna campo](assets/bottom-x-axis.png)

   1. Fai clic sul pulsante **Campo Select** sotto la sezione **Asse sinistro (Y)**, quindi individua e seleziona il campo **Attività** > **Nome**.

   1. Nel menu a discesa **Tipo di aggregazione**, selezionare **Conteggio**.

      ![Campo di tipo aggregazione](assets/left-y-axis.png)

1. Segui i passaggi seguenti per configurare la sezione **Filtro**:

   1. Nel pannello a sinistra, fai clic sull&#39;icona **Filtro**.

   1. **Modifica filtro** di Select.

   1. Fai clic su **Aggiungi condizione**.

   1. Fare clic nell&#39;area delle condizioni vuota, quindi selezionare **Scegli campo**.

   1. Select il campo **Percentuale completata**.

   1. Nel menu a discesa **Operatori**, seleziona **Minore di**, quindi immetti *100* nel campo valutatore.

   1. Fai clic su **Aggiungi condizione**, quindi su **Scegli campo**.

   1. Select il campo **Data di completamento pianificata**.

   1. Nel menu a discesa **Operatori**, seleziona **Minore di**.

   1. Imposta **Data relativa** su **ON**.

   1. Immetti *$$TODAY* nel campo valutatore.

      Per ulteriori informazioni, vedere [Variabili filtro con caratteri jolly basate sulla data](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md#date-based-wildcard-filter-variables) in [Riferimento filtro report per dashboard di Canvas](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md).

      ![Campo valutatore](assets/add-condition.png)

1. Segui i passaggi seguenti per configurare la sezione **Impostazioni colonna di espansione**:

   1. Nel pannello a sinistra, fai clic sull&#39;icona **Colonne espansione** ![Colonne espansione](assets/drilldown-column.png). I campi del grafico vengono visualizzati automaticamente come colonne nella sezione di anteprima a destra.

   1. Fai clic su **Aggiungi colonna**, quindi seleziona il campo **Assegnato a** > **Nome**.

   1. Fai clic su **Aggiungi colonna**, quindi seleziona il campo **Data inizio pianificata**.

   1. Fai clic su **Aggiungi colonna**, quindi seleziona il campo **Data di completamento pianificata**.

   1. Fai clic su **Aggiungi colonna**, quindi seleziona il campo **Data ultimo aggiornamento**.

   1. (Facoltativo) Per visualizzare l&#39;ora di aggiornamento, seleziona l&#39;opzione **Data ultimo aggiornamento** nel campo **Colonne correnti**, quindi seleziona un&#39;opzione relativa al valore dell&#39;ora nel menu a discesa **Formato data**.

1. Segui i passaggi seguenti per configurare la sezione **Impostazioni gruppo di espansione**:

   1. Nel pannello a sinistra, fai clic sull&#39;icona **Impostazioni gruppo** ![Impostazioni gruppo](assets/drilldown-group-icon.png).

   1. Fai clic sul pulsante **Aggiungi raggruppamento**, quindi seleziona il campo **Progetto** > **Nome**.

1. Fai clic su **Salva** per creare il report e aggiungerlo al dashboard.

## Considerazioni durante la creazione di un rapporto grafico

### Rapporti con dati finanziari

Gli utenti con l’accesso Visualizzazione o Modifica dei dati finanziari nel loro livello di accesso continueranno a visualizzare i dati finanziari nelle visualizzazioni del dashboard di Canvas, anche se l’autorizzazione Visualizza dati finanziari viene rimossa a livello di task o progetto.

* Gli utenti che non dispongono dei diritti relativi ai dati finanziari a livello di accesso non vedranno i dati finanziari nei rapporti.
* Gli utenti che possono vedere i dati finanziari, li vedono solo per i record per i quali dispongono già delle autorizzazioni di visualizzazione (progetti, attività, problemi, ecc.). Non potranno vedere i valori finanziari per i record a cui non possono accedere.
* Per evitare che persone non autorizzate possano accedere a dati finanziari, chi crea i rapporti deve valutare attentamente se includere dati finanziari nelle dashboard e con chi condividere le dashboard stesse.

Si tratta di un limite noto e prevediamo di affrontarlo in futuro.

### Utilizzo del selettore di campo

L&#39;elenco a discesa **Sezioni** nella sezione **Genera grafico** è progettato per limitare le scelte in un selettore di campi in modo da semplificare la ricerca di un oggetto durante la creazione di un report di tabella. Per iniziare, selezionate un oggetto entità di base.

* **Tutte le sezioni**: tutti i tipi di oggetto in Workfront e Workfront Planning.
* **Oggetti Workfront**: oggetti Workfront nativi.
* **Tipi di record di pianificazione**: tipi di record personalizzati definiti in Workfront Planning.

![Elenco a discesa delle sezioni](assets/sections-dropdown.png)

Una volta selezionato l&#39;oggetto entità di base, l&#39;elenco a discesa **Sezioni** viene aggiornato con le opzioni del tipo di campo applicabili tra cui scegliere.

* **Tutte le sezioni**: campi nativi, campi personalizzati e oggetti correlati.
* **Tutti i campi**: campi nativi e personalizzati (escluse le relazioni).
* **Campi personalizzati**: campi definiti dal cliente in un modulo personalizzato o in un record Planning.
* **Campi Workfront**: solo campi nativi.
* **Relazioni**: record connessi.

![Selezione di oggetti segnalabili](assets/reportable-objects-selection.png)

### Riferimento a oggetti figlio

Alcune relazioni padre-figlio sono disponibili per colonne, filtri e raggruppamenti. Per ulteriori informazioni, vedere [Riferimento a oggetti figlio](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md#referencing-children-objects) in [Riferimento filtro report per dashboard di Canvas](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md).
