---
title: Aggiungere campi calcolati a un modulo
user-type: administrator
product-area: system-administration
navigation-topic: create-and-manage-custom-forms
description: È possibile aggiungere un campo personalizzato calcolato che utilizza dati esistenti per generare nuovi dati quando il modulo personalizzato viene allegato a un oggetto.
author: Lisa
feature: System Setup and Administration, Custom Forms
role: Admin
exl-id: 407aae49-4bc3-4364-a794-7e170a57a6d3
TQID: 'https://experienceleague.adobe.com/MkpKnVckztNvRWKb2rSDUzt8fnJMWIGKG4sYUmuefig'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: a4641e0761e653ccc6925b4511336386dfadad64
workflow-type: tm+mt
source-wordcount: '2841'
ht-degree: 9%
---
# Aggiungere campi calcolati a un modulo

{{preview-fast-release-general}}

<!-- Audited: 5/2025 -->

È possibile aggiungere un campo personalizzato calcolato che utilizza dati esistenti per generare nuovi dati quando il modulo personalizzato viene allegato a un oggetto.

Un campo personalizzato calcolato può contenere:

* Un semplice riferimento a un singolo campo incorporato.

  >[!INFO]
  >
  >**Esempio:** Per calcolare le entrate generate dai progetti e dalle attività, è possibile creare un campo personalizzato calcolato contenente il campo predefinito Entrate effettive. Quando un utente allega il modulo personalizzato a un progetto o a un’attività, nel campo vengono visualizzate le entrate relative al progetto o all’attività.

* Espressione che fa riferimento a uno o più campi. Possono essere campi personalizzati, altri campi personalizzati calcolati e campi incorporati.

  >[!INFO]
  >
  >**Esempio:** Per calcolare il profitto generato dai progetti e dalle attività, è possibile creare un campo personalizzato calcolato denominato Profitto contenente un&#39;espressione matematica che sottrae il costo dai ricavi.
  >
  >A tale scopo, è possibile utilizzare l&#39;espressione matematica SUB (sottrazione) con i campi incorporati di Workfront Costo effettivo e Ricavo effettivo.
  >
  >Nei passaggi seguenti, puoi vedere come creare un’espressione come questo esempio.

>[!NOTE]
>
>Le modifiche apportate a un campo diretto attivano automaticamente un aggiornamento del valore del campo calcolato. I campi diretti sono campi disponibili in Esplora API di Workfront o campi personalizzati in un modulo personalizzato allegato a un oggetto. Le modifiche apportate a un riferimento o a una formula richiedono il ricalcolo manuale dei valori dei campi.

<span class="preview">Per riutilizzare un&#39;espressione in più moduli personalizzati, è possibile fare riferimento a una costante della formula nel calcolo. Per ulteriori informazioni, vedere [Creare e utilizzare costanti formula](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/formula-constants.md).</span>

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Pacchetto Adobe Workfront</td> 
   <td><p>Qualsiasi</p></td> 
  </tr> 
  <tr> 
   <td>Licenza di Adobe Workfront</td> 
   <td><p>Standard</p>
       <p>Piano</p></td>
  </tr> 
  <tr> 
   <td>Configurazioni del livello di accesso</td> 
   <td> <p>Accesso amministrativo ai moduli personalizzati</p> </td> 
  </tr>  
 </tbody> 
</table>

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Riutilizzare un campo personalizzato calcolato esistente in un modulo personalizzato

È possibile utilizzare lo stesso campo personalizzato calcolato nei moduli personalizzati che appartengono a oggetti diversi. È ad esempio possibile utilizzare il campo calcolato Profitto creato per il modulo personalizzato del progetto in un modulo personalizzato per le attività.

Quando si utilizza un campo personalizzato calcolato esistente, il calcolo non viene trasferito nel nuovo modulo. È necessario aggiungere nuovamente il calcolo nello stesso campo del nuovo modulo personalizzato.

È inoltre possibile avere un calcolo diverso per lo stesso campo nel nuovo modulo. Mantenere lo stesso nome per il campo personalizzato calcolato garantisce coerenza e uniformità nella convenzione di denominazione.

>[!IMPORTANT]
>
>Le modifiche nelle espressioni calcolate possono causare l’obsolescenza del valore del campo sugli oggetti. Per essere certi di visualizzare sempre il calcolo aggiornato in questi campi, effettuare una delle seguenti operazioni:
>
>* Dopo aver salvato un oggetto in cui hai modificato i dati in un modulo personalizzato allegato, fai clic sull&#39;icona **Altro** ![Altro](assets/more-icon.png) nella pagina principale dell&#39;oggetto, quindi **Ricalcola espressioni personalizzate**.
>* Select l&#39;opzione **Ricalcola espressioni personalizzate** quando si modificano oggetti in blocco.
>* Select l’opzione Aggiorna calcoli precedenti durante la modifica di un campo personalizzato calcolato in un modulo personalizzato.

Per riutilizzare un campo personalizzato calcolato esistente:

{{step-1-to-setup}}

1. Nel pannello a sinistra, fai clic su **Forms personalizzato**, quindi su **Forms**.

1. Fai clic su **Nuovo modulo personalizzato**.

1. Nella finestra di dialogo **Nuovo modulo personalizzato**, seleziona i tipi di oggetto a cui vuoi allegare il modulo personalizzato, quindi fai clic su **Continua**.
1. Nella parte superiore sinistra dello schermo fare clic su **Libreria campi**.

   ![Libreria campi](assets/field-library.png)

1. Utilizza la casella di ricerca o espandi la sezione **Calcolato** per individuare il campo calcolato necessario, quindi trascina il campo nel punto in cui desideri che venga visualizzato nel modulo personalizzato.

1. (Condizionale) Fare clic su **Verifica la presenza di conflitti** per esaminare tutti gli oggetti che potrebbero essere interessati dalla modifica della formula nel campo calcolato.

   Se a un oggetto sono associati due o più moduli contenenti lo stesso campo calcolato, le formule devono essere identiche in tutti i moduli. Modificare una formula non è consentito se può causare un conflitto.

1. (Facoltativo) Ripeti il passaggio precedente per aggiungere altri campi.

   >[!NOTE]
   >
   >In un singolo modulo personalizzato puoi aggiungere fino a 500 campi. Tuttavia, se in un modulo sono presenti più di 100 campi, potrebbe verificarsi un calo delle prestazioni a seconda della complessità.
   >
   >
   >Esempi di moduli complessi includono moduli con parametri a cascata, campi di dati personalizzati calcolati e opzioni con più valori in un singolo campo.

1. Per salvare le modifiche, fai clic su **Applica** e passa a un’altra sezione per continuare a creare il modulo.

   oppure

   Fai clic su **Salva e chiudi**.

## Aggiungi un nuovo campo calcolato

>[!IMPORTANT]
>
>Prima di creare un nuovo campo personalizzato calcolato, identificare i campi esistenti che si desidera includere in modo da essere certi che i dati necessari per il calcolo siano presenti in Workfront.

{{step-1-to-setup}}

1. Nel pannello a sinistra, fai clic su **Forms personalizzato**, quindi su **Forms**.

1. Fai clic su **Nuovo modulo personalizzato**.

1. Nella finestra di dialogo **Nuovo modulo personalizzato**, seleziona i tipi di oggetto a cui vuoi allegare il modulo personalizzato, quindi fai clic su **Continua**.

1. Sul lato sinistro della schermata, trovare **Calcolato** e trascinarlo in una sezione dell&#39;area di lavoro.

   ![Trascina il campo nella sezione](assets/drag-field-to-section.png)

1. Sul lato a destra della schermata, configura le opzioni disponibili per il tipo di campo personalizzato che stai aggiungendo:

   <table style="table-layout:auto"> 
    <col> 
    </col> 
    <col> 
    </col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Etichetta</td> 
      <td>Digitare un'etichetta per il campo. Questo è ciò che gli utenti vedranno quando utilizzano il modulo personalizzato. Nei rapporti, Workfront fa riferimento al campo <b>Nome API</b>, che viene compilato automaticamente.</td> 
     </tr> 
     <tr> 
      <td role="rowheader" id="instructions">Istruzioni</td> 
      <td> Per impostazione predefinita, la formula creata per il campo viene memorizzata qui. È possibile aggiungere testo per fornire informazioni aggiuntive sul campo e sulla formula in esso contenuta. Questo può essere utile in due modi: 
       <ul> 
      <li><p>Come promemoria di cosa è la formula e come funziona. Questa opzione è particolarmente utile se si intende utilizzare il campo personalizzato calcolato in più moduli.</p> </li> 
      <li> <p>Come descrizione comando gli utenti possono vedere quando passano il cursore sul campo. Aggiungere qui il testo che si desidera visualizzare nella descrizione comando.</p> <p>Se non si desidera che la formula venga visualizzata nella descrizione comando, il che potrebbe confonderli, è possibile nasconderla.</li> 
       </ul> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Formato</td> 
      <td> <p>Il formato in cui si desidera memorizzare e visualizzare i risultati del campo.</p> <p>Se il campo verrà utilizzato nei calcoli matematici, utilizzare sempre un formato <strong>Numero</strong> o <strong>Valuta</strong>. Quando si seleziona <strong>Numero</strong> o <strong>Valuta</strong>, i numeri che iniziano con 0 vengono troncati automaticamente.</p> 
      <p><b>IMPORTANTE</b>: prima di scegliere un formato, considerare il formato corretto per il nuovo campo. Impossibile modificare il campo di formato dopo il salvataggio del modulo personalizzato. La selezione del formato errato potrebbe inoltre influire sui calcoli futuri e sui valori aggregati nei raggruppamenti di report ed elenchi.</p>
      <p><strong>NOTA</strong>: i campi calcolati con formato <strong>Valuta</strong> non devono includere virgolette. (Ad esempio, utilizzare 800.00 e non "800.00"). L’utilizzo delle virgolette può causare conseguenze impreviste a causa di sfumature con la formattazione della lingua per i tipi di valuta.</p></td>
     </tr>
     <tr>
      <td>Contrassegna come preferito</td>
      <td><span class="preview">Select questa opzione consente di visualizzare il campo come campo consigliato durante la creazione di filtri, visualizzazioni e raggruppamenti in elenchi e report e nella parte superiore della raccolta campi nel progettista di moduli.</span></td>
     </tr>
     <tr>
      <td>Attivo</td>
      <td><p>Questa opzione è disabilitata per impostazione predefinita.<p><p>Quando imposti un campo come Inattivo, questo viene escluso dai rapporti, dai filtri e dalle viste e non è più disponibile nella libreria dei campi dei moduli personalizzati.</p></td>
     </tr>
     <tr>
      <td>Autorizzazione automatica</td>
      <td><p>Attivare questa opzione per consentire alle autorizzazioni per la contabilità di provenire automaticamente dai campi utilizzati nella formula. Le definizioni di autorizzazione sono visualizzate nel campo Tipo di autorizzazione per la contabilità, di seguito.</p><p>L'accesso è obbligatorio per tutti i campi della formula. Ad esempio, se un campo calcolato utilizza due campi, uno con autorizzazioni di fatturazione e uno con autorizzazioni di costo, l’utente deve disporre delle autorizzazioni per visualizzare entrambi i campi per visualizzare il valore calcolato.</p></td>
     </tr>
     <tr>
      <td>Tipo di autorizzazione finanziaria</td>
      <td><p>Quando il campo Autorizzazione automatica è disattivato, è possibile selezionare il tipo di autorizzazione per la contabilità che gli utenti devono avere prima di poter visualizzare o modificare il campo personalizzato. Qualsiasi formato è consentito per i campi calcolati. I campi utilizzati nella formula determinano se il campo è attivo. Se il campo delle autorizzazioni è vuoto, i campi della formula non supportano le autorizzazioni per la contabilità.</p>
      <ul>
      <li><p><strong>Nessuna autorizzazione richiesta:</strong> Tutti gli utenti possono visualizzare questo campo</p></li>
      <li><p><strong>Generale:</strong> gli utenti devono disporre delle autorizzazioni per modificare o visualizzare le informazioni di contabilità generale</p></li>
      <li><p><strong>Fatturazione:</strong> gli utenti devono disporre delle autorizzazioni per modificare o visualizzare le tariffe di fatturazione</p></li>
      <li><p><strong>Costo:</strong> gli utenti devono disporre delle autorizzazioni per modificare o visualizzare le tariffe</p></li>
      </ul>
      <p>Per ulteriori informazioni, vedere <a href="/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/restrict-access-to-financial-data.md">Limitare l'accesso ai dati finanziari nei campi personalizzati</a>.</p>
      </td>
     </tr>
    </tbody> 
   </table>

1. Nella casella **Calcolo**, inizia a generare il calcolo:
   1. Fai clic su **Ingrandisci** per aprire l&#39;editor di calcolo e generare il calcolo.
      Un calcolo inizia in genere con un&#39;espressione, seguita da parentesi contenenti i campi a cui si desidera fare riferimento quando il modulo personalizzato viene allegato a un oggetto.

      Ogni campo deve essere racchiuso tra parentesi graffe. Quando si inizia a digitare il nome di un campo, il sistema formula dei suggerimenti ed è possibile selezionarne uno per inserirlo nel calcolo.

      +++ **Espandi per visualizzare la sintassi richiesta nei campi personalizzati calcolati**

      Ogni campo deve utilizzare la sintassi illustrata di seguito, con parentesi graffe intorno al nome di ogni campo. Quando si inizia a digitare il nome di un campo, il sistema formula dei suggerimenti ed è possibile selezionarne uno per inserirlo nel calcolo. Se si immettono dati in un calcolo in modo errato, viene visualizzato un messaggio di avviso. Non è possibile salvare il modulo a meno che non si modifichi il calcolo in modo che contenga campi validi e un&#39;espressione calcolata valida.

      >[!NOTE]
      >
      >Attualmente, il sistema formula suggerimenti solo quando si inizia a digitare il nome di un campo a cui si desidera fare riferimento in un oggetto a cui verrà allegato il modulo personalizzato. I campi dell&#39;oggetto padre non sono consigliati.

      **Nomi di campi surround con parentesi graffe**

      * Se si desidera che il calcolo faccia riferimento a un campo incorporato, il nome del campo deve essere racchiuso tra parentesi graffe.

        Ad esempio: `{actualRevenue}`

        I nomi dei campi fanno distinzione tra maiuscole e minuscole e devono essere visualizzati nel calcolo esattamente come appaiono nel sistema Workfront.

        Passa a [Esplora API di Workfront](https://developer.adobe.com/workfront/api-explorer/) per identificare i nomi dei campi che possono essere utilizzati nei calcoli.

      * Se si desidera che il calcolo faccia riferimento a un campo personalizzato, il nome del campo deve essere racchiuso tra parentesi graffe e preceduto da `DE:` all&#39;interno delle parentesi.

        Ad esempio: `{DE:Profit}`

        Il sistema elenca tutti i campi personalizzati tra cui è possibile scegliere quando si digita `DE:`.

        * Se si desidera che il calcolo faccia riferimento a un campo che estrae dati dall&#39;oggetto *parent* quando il modulo personalizzato viene allegato a un oggetto, è necessario anteporre al nome del campo il tipo di oggetto dell&#39;oggetto padre, anche tra parentesi graffe.

        Ad esempio, se il modulo personalizzato è configurato per l&#39;utilizzo con le attività e si desidera che il campo calcoli le entrate effettive dell&#39;oggetto padre quando il modulo viene allegato a un&#39;attività, è necessario indicare `Project` come tipo di oggetto del campo:

        `{project}.{actualRevenue}`

        Oppure, se si tratta di un campo personalizzato:

        `{project}.{DE:profit}`

        **Separa gli elementi con punti**

        Quando si fa riferimento a un oggetto correlato in un campo personalizzato calcolato, è necessario separare i nomi degli oggetti e gli attributi con i punti.

        Ad esempio, in un modulo personalizzato di tipo attività, per visualizzare il nome del proprietario di Portfolio in un campo personalizzato calcolato, digitare quanto segue:

        `{project}.{porfolio}.{owner}`

        Questo determinerebbe quanto segue: Dall’oggetto del modulo personalizzato (un’attività), è possibile accedere all’oggetto successivo correlato all’attività (un progetto). Da qui, puoi accedere al successivo oggetto correlato al progetto (un portfolio), quindi fare riferimento ai campi definiti per l’oggetto portfolio (il proprietario)

        **Sintassi del nome per fare riferimento a un campo personalizzato**

        Quando si fa riferimento a un altro campo personalizzato in un campo personalizzato calcolato, è necessario immettere il nome del campo visualizzato nell&#39;interfaccia utente di Workfront.

        Ad esempio, per fare riferimento all’opzione selezionata in un campo personalizzato denominato Executive sponsor, digita quanto segue:

        `{DE:Executive sponsor}`

        >[!NOTE]
        >
        >La sintassi di un campo di ricerca interno è leggermente diversa da quella di altri tipi di campi, poiché è necessario aggiungere `:name` alla fine.
        >
        >Ad esempio, per fare riferimento all’opzione selezionata in un campo di ricerca interno personalizzato denominato &quot;Executive sponsor&quot;, digita:
        >
        >`{DE:Executive sponsor}.{name}`
        >
        >Per lo stesso esempio che utilizza un campo typeahead, è necessario digitare:
        >
        >`{DE:Executive sponsor:name}`


        **Campi personalizzati calcolati nei moduli personalizzati con più oggetti**

        In un modulo personalizzato con più oggetti, i tipi di oggetto selezionati devono essere compatibili con almeno un campo a cui si fa riferimento nei campi personalizzati calcolati del modulo. I campi non compatibili con l’oggetto visualizzeranno N/D nel modulo.

        Per assicurarsi che il campo calcolato visualizzi un risultato corretto per tutti i tipi di oggetto, è necessario utilizzare `$$OBJCODE` per definire un calcolo per ciascun tipo di oggetto.

        >[!INFO]
        >
        >**Esempio:**
        >
        >In un modulo personalizzato configurato per l’utilizzo con progetti, attività e problemi, è possibile utilizzare la formula seguente per visualizzare il tipo di oggetto:
        >
        >`IF($$OBJCODE="PROJ","This is a project",IF($$OBJCODE="TASK","This is a task","This is an issue"))`
        >
        >Su un progetto, il campo mostra &quot;Questo è un progetto&quot;, su un’attività mostra &quot;Questa è un’attività&quot; e su un problema dice &quot;Questo è un problema&quot;.


        >[!INFO]
        >
        >**Esempio:** Sebbene nei progetti non sia presente il campo Assegnato a: Nome, è disponibile un campo Proprietario predefinito (che viene compilato automaticamente con il nome della persona che ha creato il progetto, a meno che questo non venga modificato manualmente da qualcuno).
        >
        >Pertanto, nel campo Personalizzato in carica, è possibile utilizzare `$$OBJCODE` come illustrato di seguito per fare riferimento al campo Proprietario quando il modulo personalizzato viene allegato a un progetto e al campo Assegnato a: Nome quando il modulo viene allegato a un&#39;attività:
        >
        >`IF($$OBJCODE="PROJ",{owner}.{name},{assignedTo}.{name})`

        Per ulteriori informazioni su variabili come `$$OBJCODE,`, vedere [Panoramica delle variabili filtro con caratteri jolly](/help/quicksilver/reports-and-dashboards/reports/reporting-elements/understand-wildcard-filter-variables.md).

        **Aggiornamenti automatici dei campi personalizzati calcolati**

        I campi personalizzati calcolati su un oggetto vengono ricalcolati automaticamente quando si verificano le seguenti condizioni:

        * Un elemento nell’oggetto cambia, ad esempio un calcolo della sequenza temporale giornaliera.
        * Qualcuno modifica un altro campo a cui fa riferimento un campo personalizzato calcolato sull’oggetto.
        * L&#39;espressione calcolata è vuota e il campo contiene un valore, che imposta il valore su null.

          >[!NOTE]
          >
          ><div>In un modulo personalizzato allegato a un oggetto, le istruzioni di data e ora nei campi personalizzati calcolati vengono calcolate e salvate in base al tempo UTC (Coordinated Universal Time) e non in base alle configurazioni del fuso orario impostate per l’istanza della tua organizzazione e il tuo profilo utente. I calcoli in un modulo personalizzato vengono generati in base ai singoli fusi orari degli utenti.</div>

        +++

   1. Fai clic nella casella di testo grande, quindi fai clic su **Espressioni** e **Campi** disponibili per aggiungerli al calcolo.

      Espandere il nome di un oggetto in **Campi** per visualizzare tutti i campi disponibili per l&#39;oggetto. L&#39;elenco è limitato a 200 elementi. Se conosci il nome del campo, puoi cercarlo.

      È inoltre possibile iniziare a digitare un&#39;espressione o un campo nella casella di testo grande, quindi selezionarlo quando viene visualizzato. Ogni elemento viene visualizzato con una &quot;F&quot; per il campo o una &quot;E&quot; per l’espressione.

      <span class="preview">Per inserire un&#39;espressione riutilizzabile, selezionare una costante di formula nella sezione **Costanti di formula**. Per ulteriori informazioni, vedere [Creare e utilizzare costanti formula](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/formula-constants.md).</span>

      Se si digita una parentesi aperta, la parentesi chiusa viene aggiunta automaticamente.

      +++ **Espandi per visualizzare suggerimenti utili**

      >[!TIP]
      >
      >Per ottenere informazioni sui calcoli, eseguire una delle operazioni seguenti:
      > 
      >* Passa il puntatore del mouse su un&#39;espressione nel calcolo per visualizzare una descrizione e un esempio che ne illustri l&#39;utilizzo. <!--and a **Learn More** link to more information in the article [Overview of calculated data expressions](/help/quicksilver/reports-and-dashboards/reports/calc-cstm-data-reports/calculated-data-expressions.md).-->
      >  ![Testo della guida dell&#39;espressione](assets/hover-expression-help-text.png)
      >* Utilizza la codifica a colori per identificare i componenti aggiunti. Le espressioni vengono visualizzate in blu e i campi in verde.
      >  ![Colori per espressioni di campo](assets/colors-fields-expressions.png)
      >* Individuare gli errori di calcolo sottolineati in rosso. Puoi passare il cursore del mouse su un errore evidenziato per visualizzarne una breve descrizione della causa.
      >  ![Guida per errori](assets/error-help.png)
      >* Nell&#39;area sottostante il calcolo, visualizzare in anteprima i risultati di un oggetto Workfront esistente.
      >  ![Anteprima calcolo](assets/preview-calc.png)
      >* Riferimento alle espressioni in un calcolo lungo utilizzando i numeri di riga visualizzati a sinistra.

      +++

   1. Fare clic su **Riduci a icona** al termine della creazione del calcolo per il campo personalizzato calcolato.

   1. (Facoltativo) Utilizza una delle seguenti opzioni per configurare ulteriormente il campo personalizzato calcolato:

      <table style="table-layout:auto">
   <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Aggiungi logica</td> 
      <td>È possibile aggiungere la logica di visualizzazione per determinare se visualizzare o meno il campo calcolato in base ad almeno una scelta effettuata da un utente in un campo a scelta multipla precedente (elenco a discesa, caselle di controllo o pulsanti di scelta) durante la compilazione del modulo. Per ulteriori informazioni, vedere <a href="/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md">Aggiungere regole di logica a campi e moduli personalizzati</a>. <p>Questa opzione è disponibile solo quando almeno una casella di controllo, un pulsante di opzione o un campo a discesa precede il campo personalizzato calcolato nel modulo. </p> <p>La logica di salto e altri tipi di logica non sono disponibili per i campi personalizzati calcolati.</p> <p><b>Nota:</b> i campi personalizzati nascosti dalla logica di visualizzazione mantengono i propri valori e sono ancora inclusi in espressioni quali CONCAT.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Aggiorna calcoli precedenti</td> 
      <td>Quando modifichi un campo personalizzato calcolato esistente, puoi selezionare questa opzione per attivare un aggiornamento nel calcolo quando salvi il modulo personalizzato. Questo accade una sola volta quando si salva il modulo personalizzato. L’opzione torna al suo stato disabilitato dopo che l’hai fatto.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Visualizza la formula nelle istruzioni</td> 
      <td>Lascia attiva questa opzione se desideri che gli utenti che compilano il modulo personalizzato visualizzino la formula del campo al passaggio del mouse sul campo. Per ulteriori informazioni, vedere le informazioni sulle <a href="#instructions" class="MCXref xref">istruzioni</a> in precedenza in questa tabella.</td> 
     </tr> 
    </tbody> 
   </table>

1. Per salvare le modifiche, fai clic su **Applica** e passa a un’altra sezione per continuare a creare il modulo.

   oppure

   Fai clic su **Salva e chiudi**.
