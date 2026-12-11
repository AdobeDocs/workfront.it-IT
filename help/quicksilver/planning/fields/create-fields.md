---
title: Crea campi
description: In Adobe Workfront Planning è possibile creare campi personalizzati per ogni tipo di record. È quindi possibile associare il campo ai record di Workfront Planning.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 7e2bb0ee-5f25-4307-9fec-876590c0ae1a
last-update: '2026-04-01T18:23:03.000Z'
git-commit-file: c04fc32836179ccbd80a7de3978493caf8ba8670
TQID: 'https://experienceleague.adobe.com/S5Cb-wdfeCKuogJgIlfVZ-J3rUn0ca0NG1-SSD2SPJA'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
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
source-wordcount: '6351'
ht-degree: 1%
---
<!--
Should the structure of this article be like this other one: https://experienceleague.adobe.com/docs/workfront/using/administration-and-setup/customize/custom-forms/custom-form-builder/use-the-custom-form-builder/add-a-custom-field-to-a-custom-form.html?lang=en ??
-->

<!--
will they add a way to create fields elsewhere than in a table?! - how will that change the structure of this article? 
-->

<!--
Do we need this for FORMULAS: when we release permissions to RECORDS and we release referring lookup fields in a formula field, update considerations to say that lookup fields from linked records depends on the permissions to the record; if they have no permissions to view a linked record, they won't be able to use that records's lookup fields in a formula - not sure is needed??
-->

# Creare campi


<span class="preview">Le informazioni evidenziate in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti. Dopo il rilascio in anteprima, le stesse funzioni sono disponibili mensilmente nell’ambiente di produzione per i clienti che hanno abilitato i rilasci rapidi. </span>

<span class="preview">Per informazioni sulle versioni rapide, vedere [Abilitare o disabilitare le versioni rapide per l&#39;organizzazione](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

In Adobe Workfront Planning è possibile creare campi personalizzati per i tipi di record. È quindi possibile associare i campi ai record di Workfront Planning per migliorare le informazioni sui record.

È necessario creare tipi di record prima di poter creare campi da associare. Per informazioni, consulta [Creare tipi di record](/help/quicksilver/planning/architecture/create-record-types.md).

In Workfront Planning è possibile creare i campi nei modi seguenti:

* [Da zero](#create-fields-from-scratch)
* [Collegando i tipi di record](#create-fields-by-connecting-record-types)
* [Creazione di un tipo di record](#create-fields-by-creating-a-record-type)
* [Creazione di un&#39;area di lavoro da un modello](#create-fields-by-creating-a-workspace-from-a-template)
* [Importando i tipi di record utilizzando un file Excel o CSV](#create-fields-when-importing-record-types-from-a-csv-or-excel-file)
* [Importando copie dei campi Workfront esistenti](#create-fields-by-importing-them-from-workfront)

Per ulteriori informazioni sui campi di Workfront Planning, vedere [Panoramica dei campi di Workfront Planning](/help/quicksilver/planning/fields/fields-overview.md).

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
   </td> 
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
   <td><p> Standard </p>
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
   <td>   <p>Manage permissions to a workspace and record type</a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create.</p> </td> 
  </tr> 
</tbody> 
</table>
-->


## Considerazioni sui campi record

* È possibile creare campi solo dalla vista tabella.
* Nell’ambiente di produzione, i nuovi campi aggiunti vengono aggiunti e sono visibili da tutte le viste tabella.

  <span class="preview">Nell&#39;ambiente di anteprima i campi appena aggiunti vengono aggiunti come campi nascosti in tutte le visualizzazioni tabella che li contengono. I nuovi campi sono visibili nella visualizzazione utilizzata per aggiungerli. </span>
* Per un elenco completo delle considerazioni sui campi record, vedere [Panoramica dei campi di Workfront Planning](/help/quicksilver/planning/fields/fields-overview.md).

## Creare i campi collegando i tipi di record

È possibile creare campi record collegati quando si aggiunge una nuova connessione tra due tipi di record o un tipo di record e un tipo di oggetto di altre applicazioni.

Per informazioni sulla connessione dei tipi di record di Workfront Planning, vedere [Connetti tipi di record](/help/quicksilver/planning/architecture/connect-record-types.md).

<!--

## Create fields by importing record types using an Excel or CSV file
For more information, see [Create record types](/help/quicksilver/planning/architecture/create-record-types.md).
-->

## Creare campi creando un tipo di record

Quando si crea un tipo di record, per impostazione predefinita vengono creati anche diversi campi associati al nuovo tipo di record. Per ulteriori informazioni, vedere [Creare tipi di record](/help/quicksilver/planning/architecture/create-record-types.md).

## Creare campi creando un’area di lavoro da un modello

Adobe Workfront Planning crea campi per i tipi di record quando si crea un&#39;area di lavoro da un modello.

Per informazioni, consulta [Creare le aree di lavoro](/help/quicksilver/planning/architecture/create-workspaces.md).



## Creare campi durante l’importazione di tipi di record da un file CSV o Excel

È possibile importare i campi quando si importano tipi di record utilizzando un file CSV o Excel.

Per informazioni, consulta [Creare tipi di record](/help/quicksilver/planning/architecture/create-record-types.md).

## Creare campi importandoli da Workfront

>[!IMPORTANT]
>
>La creazione di campi mediante l&#39;importazione da Workfront non è disponibile per i clienti che hanno acquistato Planning come prodotto standalone.

Puoi importare copie dei campi Workfront esistenti.

L&#39;importazione di campi da Workfront crea una copia di ogni campo per un tipo di record di Workfront Planning.

Dopo aver copiato i campi, questi sono indipendenti l&#39;uno dall&#39;altro e non si scambiano informazioni.

Per informazioni, vedere [Importare campi da Workfront](/help/quicksilver/planning/fields/import-fields-from-workfront.md).


## Crea campi da zero {#create-fields-from-scratch}

<!--in a table (not sure if this can be done elsewhere?!-->

<!--the first 3 steps are the same as in Import fields from Workfront-->

{{step1-to-planning}}

1. Fare clic sull&#39;area di lavoro per la quale si desidera creare i record.

   Viene aperto il workspace e vengono visualizzati i tipi di record.

   >[!TIP]
   >
   >Non è possibile creare campi per i tipi di record globali nelle aree di lavoro secondarie nell’ambiente di produzione.
   >
   ><span class="preview">È possibile creare campi per un tipo di record globale nell&#39;area di lavoro secondaria nell&#39;ambiente di anteprima. I campi locali di un&#39;area di lavoro secondaria sono visibili solo da tale area. </span>


1. Fare clic sulla scheda di un tipo di record.

   Tutti i record esistenti associati al tipo di record vengono visualizzati nelle righe della vista tabella.

   >[!TIP]
   >
   >    Se non viene visualizzato alcun record, è possibile che non siano ancora presenti record oppure che sia stato applicato un filtro che limita la visualizzazione sullo schermo.

   Tutti i campi esistenti associati al tipo di record vengono visualizzati nelle colonne della vista tabella.

   >[!TIP]
   >
   >    Alcuni campi potrebbero essere nascosti. Fare clic su Campi e attivare l&#39;attivazione/disattivazione dei campi che si desidera visualizzare come colonne nella visualizzazione tabella.

1. Fai clic sull&#39;icona **+** nell&#39;angolo superiore destro della vista tabella

   Oppure

   Passa il puntatore del mouse sull&#39;intestazione di una colonna, fai clic sulla freccia rivolta verso il basso dopo il nome del campo, quindi fai clic su **Inserisci a sinistra** o **Inserisci a destra** per aggiungere il nuovo campo.
1. Nella scheda **Nuovo campo**, cercare un tipo di campo nella casella **Tipo di campo** oppure selezionare uno dei tipi di campo seguenti:

   Nella scheda **Nuovo campo**, cercare un tipo di campo nella casella **Tipo di campo** utilizzando una parola chiave correlata oppure selezionare uno dei tipi di campo elencati di seguito.

   >[!TIP]
   >
   >    È possibile digitare &quot;Budget&quot; e i tipi di campo Numero e Valuta vengono visualizzati in un breve elenco.



   * [Testo a riga singola](#single-line-text)
   * [Paragrafo](#paragraph)
   * [Selezione multipla](#multi-select)
   * [Selezione singola](#single-select)
   * [Data](#date)
   * [Numero](#number)
   * [Percentuale](#percentage)
   * [Valuta](#currency)
   * [Casella di controllo](#checkbox)
   * [Formula](#formula)
   * [Persone](#people)
   * [Creato da](#created-by)
   * [Data di creazione](#created-date)
   * [Ultima modifica eseguita da](#last-modified-by)
   * [Data ultima modifica](#last-modified-date)
   * [ID record](#record-id)
   <!--
    * [Approved date](#approved-date)
    * [Approved by](#approved-by)
    -->
   <!--
    * [Object](#object-field-type)
    
    <div class="preview">

    * [Document](#document)

    </div>
    -->

   >[!IMPORTANT]
   >
   >* I nomi dei campi devono essere univoci per tipo di record.
   >
   ><!--* <span class="preview">Field names cannot contain brackets, parentheses, colons, braces, or formula expressions.</span>-->
   >
   >* Non è possibile modificare il tipo di campo dopo averlo salvato.
   >
   >* È possibile utilizzare qualsiasi parola chiave correlata a qualsiasi nome di tipo di campo. Ad esempio, se si cerca &quot;Budget&quot;, verrà visualizzato il tipo di campo Numero o Valuta.

1. Continua ad aggiungere ogni campo, come descritto nelle sezioni seguenti.
1. (Facoltativo e condizionale) Dopo aver aggiunto un campo, passa il puntatore del mouse sul nome del campo nell&#39;intestazione della colonna della visualizzazione tabella e fai clic sul menu a discesa **Altro**, quindi **Modifica campo** per modificare il campo.

   Per informazioni, vedere [Modifica campi](/help/quicksilver/planning/fields/edit-fields.md).
1. (Facoltativo e condizionale) Dopo aver aggiunto un campo, passa il puntatore del mouse sul nome del campo nell&#39;intestazione della colonna della visualizzazione tabella e fai clic sul menu a discesa **Altro**, quindi **Elimina** per eliminare il campo.

   Per informazioni, vedere [Elimina campi](/help/quicksilver/planning/fields/delete-fields.md).

1. (Facoltativo e condizionale) Dopo aver aggiunto un campo, passa il puntatore del mouse sul nome del campo nell&#39;intestazione della colonna della visualizzazione tabella e fai clic sul menu a discesa **Altro**, quindi **Condividi campo** per condividere il campo.

   Per informazioni, vedere [Condividi campi](/help/quicksilver/planning/access/share-fields.md).

### Testo a riga singola {#single-line-text}

I campi di testo a riga singola acquisiscono informazioni alfanumeriche limitate. Ad esempio, puoi acquisire le informazioni relative al Proprietario, alle parti interessate, al team o all’unità organizzativa in un campo di testo a riga singola. Il contenuto di un campo di testo a riga singola può contenere fino a 1.000 caratteri. <!-- used to be 250 but just tested with 1000 and it allowed this as a maximum. -->

1. Inizia a creare un campo come descritto nella sezione [Creare campi da zero](#create-fields-from-scratch) in questo articolo, quindi seleziona il tipo di campo **Testo a riga singola**.

   ![Tipo di campo testo a riga singola](assets/single-line-text-field-type.png)

1. Aggiungi le seguenti informazioni nella scheda **Nuovo campo**:
   * **Nome**: il nome del campo, come verrà visualizzato in una tabella o nella pagina Dettagli del record. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Descrizione**: informazioni aggiuntive sul campo. La descrizione di un campo viene visualizzata quando si passa il cursore sull&#39;intestazione di colonna del campo in una tabella o quando si fa clic sull&#39;icona delle informazioni accanto al nome del campo nella pagina dei dettagli del record.

   * <span class="preview">**Rendere univoci i valori di questo campo per tutti i record**: attivare questa impostazione se si desidera che i valori dei campi per tutti i record di questo tipo siano univoci. Se, ad esempio, in questo campo viene memorizzato un identificatore di testo univoco, ad esempio un codice seriale, il codice deve essere univoco per ogni record. Se il campo viene importato in uno spazio record secondario di un tipo di record globale, la restrizione del campo viene applicata anche all&#39;area di lavoro secondaria. Tuttavia, i valori sono limitati solo per i record che appartengono allo stesso workspace. Quando si creano o si modificano record, gli eventuali valori duplicati vengono evidenziati con un avviso. L&#39;avviso viene applicato a tutti i record, indipendentemente dalla modalità di creazione o modifica, ovvero manualmente, tramite l&#39;importazione, l&#39;utilizzo di un modulo di richiesta o il server MCP di Workfront. </span>

   * **Accesso al campo**: indicare le autorizzazioni che si desidera concedere ad altri utenti per questo campo.
1. Fai clic su **Crea**.

   Il nuovo campo a riga singola viene aggiunto come colonna al tipo di record e i relativi valori possono essere associati ai record.


### Paragrafo {#paragraph}

I campi Paragrafo acquisiscono informazioni alfanumeriche aggiuntive su un record, simili al campo Descrizione.

>[!TIP]
>
>* È possibile avere un massimo di 20 campi paragrafo per un tipo di record.
>
>* Il contenuto di un campo paragrafo può contenere fino a 10.000 caratteri.
>* È possibile utilizzare la formattazione Rich Text per migliorare il contenuto dei campi paragrafo visualizzati nella visualizzazione Tabella o nella pagina Dettagli di un record. Per informazioni, vedere [Modifica record](/help/quicksilver/planning/records/edit-records.md).
>


1. Inizia a creare un campo come descritto nella sezione [Creare campi da zero](#create-fields-from-scratch) in questo articolo, quindi seleziona il tipo di campo **Paragrafo**.

   ![Tipo di campo paragrafo](assets/paragraph-field-type.png)


1. Aggiungi le seguenti informazioni nella scheda **Nuovo campo**:
   * **Nome**: il nome del campo, come verrà visualizzato in una tabella o nella pagina Dettagli del record. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Descrizione**: informazioni aggiuntive sul campo. La descrizione di un campo viene visualizzata quando si passa il puntatore del mouse sulla colonna del campo in una tabella o quando si fa clic sull&#39;icona delle informazioni accanto al nome del campo nella pagina dei dettagli del record.
   * **Accesso al campo**: indicare le autorizzazioni che si desidera concedere ad altri utenti per questo campo.
1. Fai clic su **Crea**.

   Il nuovo campo paragrafo viene aggiunto come colonna al tipo di record e i relativi valori possono essere associati ai record.


### Selezione multipla {#multi-select}

È possibile utilizzare un campo a selezione multipla per acquisire informazioni aggiuntive in qualsiasi formato selezionando più opzioni da un menu a discesa.

>[!NOTE]
>
>Oltre alle funzionalità descritte in questa sezione, è possibile aggiungere nuove scelte quando si modifica il valore di campo a selezione multipla di un record in linea, nella vista tabella. Per ulteriori informazioni, vedere la sezione &quot;Modifica informazioni su campi a selezione singola o multipla&quot; nell&#39;articolo [Modifica record](/help/quicksilver/planning/records/edit-records.md).
>

1. Inizia a creare un campo come descritto nella sezione [Creare campi da zero](#create-fields-from-scratch) in questo articolo, quindi seleziona il tipo di campo **Selezione multipla**.

   ![Tipo di campo a selezione multipla](assets/multi-select-field-type.png)


1. Aggiungi le seguenti informazioni nella scheda **Nuovo campo**:
   * **Nome**: il nome del campo, come verrà visualizzato in una tabella o nella pagina Dettagli del record. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Descrizione**: informazioni aggiuntive sul campo. La descrizione di un campo viene visualizzata quando si passa il puntatore del mouse sulla colonna del campo in una tabella o quando si fa clic sull&#39;icona delle informazioni accanto al nome del campo nella pagina dei dettagli del record.
   * **Opzioni**: le opzioni che gli utenti possono selezionare quando aggiornano questo campo. È possibile utilizzare sia numeri che lettere per il nome di ciascuna scelta.
1. Fai clic su **Aggiungi scelta** per aggiungere altre scelte. Non esiste alcun limite al numero di scelte che è possibile aggiungere a un campo a selezione multipla.
1. (Facoltativo) Trascina e rilascia manualmente ciascuna scelta nell’ordine desiderato, oppure seleziona la
   **Ordinare le opzioni A-Z** se si desidera che le scelte vengano elencate automaticamente in ordine alfabetico. <!--Add this if they added this functionality: You cannot edit this option after you save the field.-->
1. (Facoltativo) Per rimuovere una scelta, fai clic sull&#39;icona **x** a destra di essa.
1. Fate clic sul campione di colore a sinistra di una scelta per espandere il selettore di colore e personalizzare il colore di ciascuna opzione.

1. Fai clic su **Campioni** per selezionare un colore predefinito

   Oppure

   Fai clic su **Personalizzato** per selezionare un colore personalizzato utilizzando un selettore di colori o un codice esadecimale.
1. Fate clic all&#39;esterno della casella del colore per chiuderla.

1. Nel campo **Opzioni predefinite**, selezionare le opzioni che si desidera visualizzare in questo campo per impostazione predefinita. Puoi scegliere più di una scelta. Gli utenti possono rimuovere le scelte predefinite mentre aggiornano questo campo.

1. Fai clic su **Crea**.

   Il nuovo campo a selezione multipla viene aggiunto come colonna al tipo di record e i relativi valori possono essere associati ai record.

1. (Facoltativo) Passa il puntatore del mouse sul nome del campo nella vista tabella, fai clic sul menu a discesa a destra del nome del campo, quindi fai clic su **Modifica campo**.
1. Attiva l&#39;impostazione **Mostra valori** per visualizzare i valori per ogni scelta. I valori sono i nomi di ciascuna scelta, così come vengono visualizzati nel database di Workfront.

   >[!NOTE]
   >
   >* Workfront assegna valori univoci per ogni scelta.
   >
   >* I valori corrispondono al nome della scelta in formato minuscolo. Più parole sono separate da un carattere di sottolineatura.
   >
   >* I valori possono essere ripetuti tra più campi, ma devono essere univoci per un campo.
   >
   > ![Mostra/Nascondi valore](assets/show-values-toggle-and-choices-with-values.png)

1. (Facoltativo) Utilizza i valori di scelta nelle chiamate API e in altre integrazioni.
1. Aggiorna il campo **Accesso al campo** per indicare le autorizzazioni che si desidera concedere ad altri utenti per questo campo.

### Selezione singola {#single-select}

I campi a selezione singola acquisiscono informazioni aggiuntive in qualsiasi formato selezionando un’opzione da un menu a discesa.

>[!NOTE]
>
>Oltre alle funzionalità descritte in questa sezione, è possibile aggiungere nuove scelte quando si modifica il valore di campo a selezione singola di un record in linea, nella vista tabella. Per ulteriori informazioni, vedere la sezione &quot;Modifica informazioni su campi a selezione singola o multipla&quot; nell&#39;articolo [Modifica record](/help/quicksilver/planning/records/edit-records.md).
>

1. Inizia a creare un campo come descritto nella sezione [Creare campi da zero](#create-fields-from-scratch) in questo articolo, quindi seleziona il tipo di campo **Selezione singola**.

   ![Tipo di campo a selezione singola](assets/single-select-field-type.png)

1. Aggiungi le seguenti informazioni nella scheda **Nuovo campo**:
   * **Nome**: il nome del campo, come verrà visualizzato in una tabella o nella pagina Dettagli del record. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Descrizione**: informazioni aggiuntive sul campo. La descrizione di un campo viene visualizzata quando si passa il puntatore del mouse sulla colonna del campo in una tabella o quando si fa clic sull&#39;icona delle informazioni accanto al nome del campo nella pagina dei dettagli del record.
   * **Opzioni**: le opzioni disponibili per la selezione dal menu a discesa dopo il salvataggio del campo. È possibile utilizzare sia numeri che lettere per il nome di ciascuna scelta.

1. Fai clic su **Aggiungi scelta** per aggiungere altre scelte. Non esiste alcun limite al numero di scelte che è possibile aggiungere a un campo a selezione singola.
1. (Facoltativo) Trascinare manualmente ogni scelta nell&#39;ordine desiderato oppure selezionare l&#39;opzione **Ordina scelte dalla A alla Z** se si desidera che le scelte vengano elencate automaticamente in ordine alfabetico. <!--Add this if they added this functionality: You cannot edit this option after you save the field.-->
1. (Facoltativo) Per rimuovere una scelta, fai clic sull&#39;icona **x** a destra di essa.
1. Fate clic sul campione di colore a sinistra di una scelta per espandere il selettore di colore e personalizzare il colore di ciascuna opzione.
1. Fai clic su **Campioni** per selezionare un colore predefinito

   Oppure

   Fai clic su **Personalizzato** per selezionare un colore personalizzato utilizzando un selettore di colori o un codice esadecimale.

1. Nel campo **Scelta predefinita**, selezionare la scelta che si desidera visualizzare in questo campo per impostazione predefinita. Puoi scegliere solo una scelta. Gli utenti possono rimuovere la scelta predefinita mentre aggiornano questo campo.

1. Fate clic all&#39;esterno della casella del colore per chiuderla.
1. Fai clic su **Crea**.

   Il nuovo campo a selezione singola viene aggiunto come colonna al tipo di record e i relativi valori possono essere associati ai record.

1. (Facoltativo) Passa il puntatore del mouse sul nome del campo nella vista tabella, fai clic sul menu a discesa a destra del nome del campo, quindi fai clic su **Modifica campo**.
1. Attiva l&#39;impostazione **Mostra valori** per visualizzare i valori per ogni scelta. I valori sono i nomi di ciascuna scelta, così come vengono visualizzati nel database di Workfront.

   >[!NOTE]
   >
   >* Workfront assegna valori univoci per ogni scelta.
   >
   >* I valori corrispondono al nome della scelta in formato minuscolo. Più parole sono separate da un carattere di sottolineatura.
   >
   >* I valori possono essere ripetuti tra più campi, ma devono essere univoci per un campo.
   >
   > ![Mostra/Nascondi valore](assets/show-values-toggle-and-choices-with-values.png)

1. (Facoltativo) Utilizza i valori di scelta nelle chiamate API e in altre integrazioni.
1. Aggiorna **Accesso al campo** per indicare le autorizzazioni che si desidera concedere ad altri utenti per questo campo.

### Data {#date}

È possibile utilizzare un campo data per acquisire informazioni aggiuntive in formato data e ora.

1. Inizia a creare un campo come descritto nella sezione [Crea campi da zero](#create-fields-from-scratch) in questo articolo, quindi seleziona il tipo di campo **Data**.

   ![Tipo di campo data](assets/date-field-type.png)


1. Aggiungi le seguenti informazioni nella scheda **Nuovo campo**:

   * **Nome**: il nome del campo, come verrà visualizzato in una tabella o nella pagina record. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Descrizione**: informazioni aggiuntive sul campo. La descrizione di un campo viene visualizzata quando si passa il puntatore del mouse sulla colonna del campo in una tabella o quando si fa clic sull&#39;icona delle informazioni accanto al nome del campo nella pagina dei dettagli del record.
   * **Formato data**: tipo di formato data che si desidera visualizzare in questo campo. <!--update this casing - submitted bug for it-->
   * Select dai seguenti formati:
     * **Breve**: 6/9/26
     * **Medium**: 9 giugno 2026
     * **Lungo** 9 giugno 2026
     * **Ora di inclusione**: selezionare questa opzione se si desidera includere un indicatore orario. Questa opzione è deselezionata per impostazione predefinita. Non è possibile includere un&#39;ora dopo il salvataggio del campo.

   * Selezionare una delle opzioni seguenti:

     * **24ore**: ad esempio: 18:00
     * **12hr**: ad esempio: 18:00
     * **Mostra lo stesso fuso orario a tutti gli utenti**, quindi seleziona un **fuso orario**: Select se vuoi mostrare lo stesso timestamp per tutte le persone che visualizzano il campo, indipendentemente dal fuso orario dell&#39;utente. Il fuso orario selezionato viene aggiunto all’intestazione della colonna per questo campo.
   * **Accesso al campo**: indicare le autorizzazioni che si desidera concedere ad altri utenti per questo campo.

1. Fai clic su **Crea**.

   Il nuovo campo data viene aggiunto come colonna al tipo di record e i relativi valori possono essere associati ai record.

### Numero {#number}

I tipi di campo numerico acquisiscono informazioni in formato numerico.

>[!TIP]
>
>I campi numerici vengono visualizzati come tipo di campo di testo a riga singola in un generatore di moduli di richiesta.
>
>Tuttavia, il formato del campo viene mantenuto e i valori di questi campi vengono visualizzati come numeri dopo l’invio della richiesta, nel tipo di record e nella pagina dei dettagli della richiesta.
>Per informazioni, vedere [Creare e gestire un modulo di richiesta in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).


1. Inizia a creare un campo come descritto nella sezione [Crea campi da zero](#create-fields-from-scratch) in questo articolo, quindi seleziona il tipo di campo **Numero**.

   ![Tipo di campo numerico](assets/number-field-type.png)
1. Aggiungi le seguenti informazioni nella scheda **Nuovo campo**:

   * **Nome**: il nome del campo, come verrà visualizzato in una tabella o nella pagina record.
   * **Descrizione**: informazioni aggiuntive sul campo. La descrizione di un campo viene visualizzata quando si passa il puntatore del mouse sulla colonna del campo in una tabella o quando si fa clic sull&#39;icona delle informazioni accanto al nome del campo nella pagina dei dettagli del record.

   * <span class="preview">**Rendere univoci i valori di questo campo per tutti i record**: attivare questa impostazione se si desidera che i valori dei campi per tutti i record di questo tipo siano univoci. Se, ad esempio, in questo campo viene memorizzato un identificatore numerico univoco, ad esempio Numero di serie, il numero deve essere univoco per ogni record. Se il campo viene importato in uno spazio record secondario di un tipo di record globale, la restrizione del campo viene applicata anche all&#39;area di lavoro secondaria. Tuttavia, i valori sono limitati solo per i record che appartengono allo stesso workspace. Quando si creano o si modificano record, gli eventuali valori duplicati vengono evidenziati con un avviso. L&#39;avviso viene applicato a tutti i record, indipendentemente dalla modalità di creazione o modifica, ovvero manualmente, tramite l&#39;importazione, l&#39;utilizzo di un modulo di richiesta o il server MCP di Workfront. </span>

   * **Precisione**: il numero di posizioni decimali che si desidera registrare per il campo. Puoi visualizzare fino a 6 posizioni decimali.
   * **Consenti numeri negativi**: Select questa opzione se si desidera consentire i numeri negativi in questo campo. Questa opzione è deselezionata per impostazione predefinita.
   * **Accesso al campo**: indicare le autorizzazioni che si desidera concedere ad altri utenti per questo campo.

   >[!NOTE]
   >
   >    Se si seleziona Consenti numeri negativi e i valori negativi vengono memorizzati nei record a cui è associato il campo, non sarà più possibile deselezionare l&#39;impostazione in futuro.

1. Fai clic su **Crea**.

   Il nuovo campo numerico viene aggiunto come colonna al tipo di record e i relativi valori possono essere associati ai record.

### Percentuale {#percentage}

I tipi di campo Percentuale acquisiscono le informazioni in un formato numerico seguito da un segno di percentuale.

>[!TIP]
>
>I campi percentuali vengono visualizzati come tipo di campo di testo a riga singola nel generatore di moduli di richiesta.
>
>Tuttavia, il formato del campo viene mantenuto e i valori di questi campi vengono visualizzati come percentuali dopo l’invio della richiesta, nel tipo di record e nella pagina dei dettagli della richiesta.
>Per informazioni, vedere [Creare e gestire un modulo di richiesta in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).


1. Inizia a creare un campo come descritto nella sezione [Crea campi da zero](#create-fields-from-scratch) in questo articolo, quindi seleziona il tipo di campo **Percentuale**.

   ![Tipo di campo percentuale](assets/percentage-field-type.png)

1. Aggiungi le seguenti informazioni nella scheda **Nuovo campo**:
   * **Nome**: il nome del campo, come verrà visualizzato in una tabella o nella pagina record.
   * **Descrizione**: informazioni aggiuntive sul campo. La descrizione di un campo viene visualizzata quando si passa il puntatore del mouse sulla colonna del campo in una tabella o quando si fa clic sull&#39;icona delle informazioni accanto al nome del campo nella pagina dei dettagli del record.
   * **Precisione**: il numero di posizioni decimali che si desidera registrare per il campo. Puoi visualizzare fino a 6 posizioni decimali.
   * **Consenti numeri negativi**: selezionare questa opzione se si desidera consentire valori percentuali negativi in questo campo. Questa opzione è deselezionata per impostazione predefinita.

     >[!NOTE]
     >
     >Se si seleziona Consenti numeri negativi e i valori negativi vengono memorizzati nei record a cui è associato il campo, non sarà più possibile deselezionare l&#39;impostazione in futuro.

   * **Mostra come**: dal menu a discesa, scegliere come visualizzare i valori percentuali nella vista tabella. Selezionare una delle opzioni seguenti:
     * **Numero**: il valore percentuale viene visualizzato come numero seguito dal segno percentuale.
     * **Barra**: il valore percentuale viene visualizzato come una barra accanto al numero percentuale. Il colore di riempimento della barra indica il valore percentuale. Questa è la selezione predefinita.
     * **Cerchio**: il valore percentuale viene visualizzato come contorno di un cerchio accanto al numero percentuale. Il colore di riempimento del contorno del cerchio indica il valore percentuale.
   * **Accesso al campo**: indicare le autorizzazioni che si desidera concedere ad altri utenti per questo campo.

   >[!NOTE]
   >
   >* La selezione effettuata nel campo Mostra come si applica solo al valore percentuale visibile nella vista tabella. Il valore percentuale del campo viene visualizzato come numero seguito dal segno di percentuale in qualsiasi altro punto di Workfront Planning. Ciò si applica anche al campo di tipo percentuale quando viene visualizzato come campo di ricerca nelle visualizzazioni tabella di altri record.
   >* È possibile modificare la selezione di Mostra come quando si modifica il campo in un secondo momento.

1. Fai clic su **Crea**.

   Il nuovo campo percentuale viene aggiunto come colonna al tipo di record e i relativi valori possono essere associati ai record.

### Valuta {#currency}

I tipi di campo Valuta acquisiscono le informazioni in un formato numerico preceduto da un simbolo di valuta.

>[!TIP]
>
>I campi Valuta vengono visualizzati come tipo di campo di testo a riga singola in un generatore di moduli di richiesta.
>
>Tuttavia, il formato del campo viene mantenuto e i valori di questi campi vengono visualizzati come valuta dopo l’invio della richiesta, nel tipo di record e nella pagina dei dettagli della richiesta.
>Per informazioni, vedere [Creare e gestire un modulo di richiesta in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

1. Inizia a creare un campo come descritto nella sezione [Crea campi da zero](#create-fields-from-scratch) in questo articolo, quindi seleziona il tipo di campo **Valuta**.

   ![Tipo di campo valuta](assets/currency-field-type.png)

1. Aggiungi le seguenti informazioni nella scheda **Nuovo campo**:
   * **Nome**: il nome del campo, come verrà visualizzato in una tabella o nella pagina record. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Descrizione**: informazioni aggiuntive sul campo. La descrizione di un campo viene visualizzata quando si passa il puntatore del mouse sulla colonna del campo in una tabella o quando si fa clic sull&#39;icona delle informazioni accanto al nome del campo nella pagina dei dettagli del record.
   * **Valuta**: tipo di valuta che si desidera visualizzare in questo campo. Elenco delle valute secondo l&#39;Organizzazione internazionale di standardizzazione (ISO).
   * **Precisione**: il numero di posizioni decimali che si desidera registrare per il campo. Puoi visualizzare fino a 6 decimali.

   <div class="preview">

   * **Tipo di accesso ai dati finanziari**: scegliere Select per il tipo di accesso ai dati finanziari che gli utenti devono avere nel proprio livello di accesso prima di poter visualizzare o modificare questo campo. Select dalle seguenti opzioni:

     * **Nessuna autorizzazione richiesta**: per accedere a questo campo non sarà necessario alcun accesso ai dati finanziari.
     * **Generale**: se dispongono di **Visualizza contabilità generale**, possono visualizzare il campo; se dispongono di **Modifica contabilità generale**, possono modificare i valori dei campi.
     * **Fatturazione**: se dispongono di **Visualizza tariffe di fatturazione**, possono visualizzare il campo; se dispongono di **Modifica tariffe di fatturazione**, possono modificare i valori dei campi.
     * **Costo**: se dispongono di **Visualizza tassi di costo**, possono visualizzare il campo; se dispongono di **Modifica tassi di costo**, possono modificare i valori dei campi.

   </div>

   >[!NOTE]
   >
   ><span class="preview">Solo i campi di tipo Valuta richiedono autorizzazioni per i dati finanziari. Per informazioni, vedere [Concedere l&#39;accesso ai dati finanziari](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-financial.md).</span>


   * **Consenti numeri negativi**: selezionare questa opzione se si desidera consentire valori di valuta negativi in questo campo. Questa opzione è deselezionata per impostazione predefinita.
   * **Accesso al campo**: indicare le autorizzazioni che si desidera concedere ad altri utenti per questo campo.

   >[!NOTE]
   >
   >    Se si seleziona Consenti numeri negativi e i valori negativi vengono memorizzati nei record a cui è associato il campo, non sarà più possibile deselezionare l&#39;impostazione in futuro.

1. Fai clic su **Crea**.

   Il nuovo campo valuta viene aggiunto come colonna al tipo di record e i relativi valori possono essere associati ai record.

### Casella di controllo

È possibile utilizzare il tipo di campo Casella di controllo per aggiungere una singola opzione a un record. È possibile utilizzare questo campo per indicare un attributo o uno stato specifico per quel record specifico. È ad esempio possibile utilizzarlo come flag per tenere traccia di completamento, approvazione o qualsiasi altro attributo binario per ogni record.

1. Inizia a creare un campo come descritto nella sezione [Creare campi da zero](#create-fields-from-scratch) in questo articolo, quindi seleziona il tipo di campo **Casella di controllo**.

   ![Tipo di campo casella di controllo](assets/checkbox-field-type.png)

1. Aggiungi le seguenti informazioni nella scheda **Nuovo campo**:
   * **Nome**: il nome del campo, come verrà visualizzato in una tabella o nella pagina record. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Descrizione**: informazioni aggiuntive sul campo. La descrizione di un campo viene visualizzata quando si passa il puntatore del mouse sulla colonna del campo in una tabella o quando si fa clic sull&#39;icona delle informazioni accanto al nome del campo nella pagina dei dettagli del record.
   * **Accesso al campo**: indicare le autorizzazioni che si desidera concedere ad altri utenti per questo campo.
1. Fai clic su **Crea**.

   Il nuovo campo casella di controllo viene aggiunto come colonna al tipo di record e i relativi valori possono essere associati ai record.

### Formula

I campi formula generano un nuovo valore utilizzando i valori esistenti di altri campi di un tipo di record e una funzione che indica come devono essere calcolati i valori esistenti.

Per ulteriori informazioni, vedere [Panoramica dei campi formula](/help/quicksilver/planning/fields/formula-fields.md).

1. Inizia a creare un campo come descritto nella sezione [Crea campi da zero](#create-fields-from-scratch) in questo articolo, quindi seleziona il tipo di campo **Formula**.

   ![Nuovo campo formula con elenco di espressioni](assets/new-formula-field-with-list-of-expressions.png)

1. Aggiungi le seguenti informazioni nella scheda **Nuovo campo**:

   * **Nome**: immettere un nome per il nuovo campo.
   * **Descrizione**: aggiungi informazioni sul nuovo campo. La descrizione di un campo viene visualizzata quando si passa il puntatore del mouse sulla colonna del campo in una tabella o quando si fa clic sull&#39;icona delle informazioni accanto al nome del campo nella pagina dei dettagli del record.
   * **Formula**: inizia a digitare almeno un carattere per accedere a un&#39;espressione, quindi selezionalo quando viene visualizzato nell&#39;elenco.
   * **Accesso al campo**: indicare le autorizzazioni che si desidera concedere ad altri utenti per questo campo.

1. Fai clic sull’espressione selezionata per visualizzarne la definizione e la formattazione.

   ![Descrizione dell&#39;espressione della formula](assets/description-of-formula-expression.png)

   Per ulteriori informazioni sulle espressioni supportate, vedere [Panoramica dei campi formula](/help/quicksilver/planning/fields/formula-fields.md).


   >[!TIP]
   >
   >Verrà visualizzato un messaggio di avviso quando si modifica o si crea un campo formula che potrebbe causare un riferimento circolare a se stesso o a campi condivisi. Non è possibile salvare un campo formula che fa riferimento a se stesso o a elementi a cui viene fatto riferimento nel calcolo.


1. Aggiungere i nomi dei campi visualizzati in Workfront Planning per farvi riferimento in una formula.

   >[!NOTE]
   >
   >* Non è possibile aggiungere campi di tipo a selezione multipla in una formula.
   >
   >
   >* È necessario digitare il nome dei campi inclusi nelle formule quando vengono visualizzati in Workfront Planning. La sintassi in modalità testo e i caratteri jolly di Workfront non sono supportati nelle formule di Workfront Planning.
   >
   >* È possibile fare riferimento a un campo che si trova a una distanza massima di 4 campi (e oggetti) dal tipo di record corrente. Ad esempio, se si crea un campo formula per un tipo di record Attività (1) e l&#39;Attività è connessa al tipo di record Campagna (2) che è connesso a un progetto Workfront (3), è possibile fare riferimento al campo Budget del progetto (4) nella formula che si sta creando per il tipo di record Attività.
   >
   >![Esempio di formula budget progetto quattro campi rimossi &#x200B;](assets/formula-example-project-budget-four-fields-removed.png)
   >

1. (Facoltativo) Fare clic su **Ingrandisci** per aprire la casella Formula in un&#39;area più ampia.

   La casella Formula (Formula) viene visualizzata in una finestra più grande.
1. (Facoltativo e condizionale) Se la casella Formula è stata aperta in un&#39;area più ampia, fare clic su **Riduci a icona** per tornare alla casella del campo Formula originale.

1. Nel campo **Formato**, selezionare una delle seguenti opzioni per identificare il formato del risultato visualizzato nel campo di tipo formula:

   * **Testo**: il risultato del campo formula viene visualizzato come testo normale.
   * **Numero**: il risultato del campo formula viene visualizzato sotto forma di numero.
   * **Percentuale**: il risultato del campo formula viene visualizzato come numero seguito da un simbolo di percentuale.
   * **Valuta**: il risultato del campo formula viene visualizzato come numero preceduto o seguito da un simbolo di valuta.
   * **Tag**: il risultato del campo formula viene visualizzato come tag con il nome dell&#39;oggetto.

     >[!TIP]
     >
     >È consigliabile utilizzare i tag per i campi in cui sono visualizzati array. In questo caso, ogni membro dell’array viene visualizzato come un tag separato.

     ![elenco formati campo formula con tag selezionato evidenziato](assets/formula-field-formats-list-with-tag-selected-highlighted.png)

   * **Data**: il risultato del campo formula viene visualizzato come una data.

     Nel campo **Formato** viene visualizzata un&#39;anteprima del risultato.

     >[!WARNING]
     >
     >Se il risultato della formula non corrisponde al formato selezionato, il campo visualizza un messaggio di errore.

1. &#x200B;
   * Aggiorna il campo **Accesso al campo** per indicare le autorizzazioni che si desidera concedere ad altri utenti per questo campo.

1. Fai clic su **Crea**.

   Il nuovo campo formula viene aggiunto come colonna al tipo di record e i relativi valori possono essere associati ai record.

### People

È possibile utilizzare il tipo di campo Persone per aggiungere un utente a un record. Questo è un campo di tipo-ahead ed è possibile aggiungere solo utenti<!--, roles, or teams--> già esistenti nell&#39;istanza di Workfront.

>[!TIP]
>
>* Quando aggiungi il nome di un utente in un campo Persone, nel campo vengono visualizzati anche la mansione principale e l’e-mail dell’utente. Per poter visualizzare l&#39;e-mail dell&#39;utente, è necessario che l&#39;impostazione Visualizza informazioni di contatto sia abilitata per l&#39;oggetto Users nel proprio livello di accesso.
>
>* Nei campi Persone vengono visualizzati solo gli utenti che sono stati aggiunti al Adobe Admin Console. Gli utenti di Workfront non vengono visualizzati quando si tenta di aggiungerli in un campo Persone.
>
>* I campi Persone vengono visualizzati come tipo di campo di riferimento (o connessione) in un generatore di moduli di richiesta.
>
>Per informazioni, vedere [Creare e gestire un modulo di richiesta in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

1. Inizia a creare un campo come descritto nella sezione [Crea campi da zero](#create-fields-from-scratch) in questo articolo, quindi seleziona il tipo di campo **Persone**.

   ![Tipo di campo Persone](assets/people-field-type.png)

1. Aggiungi le seguenti informazioni nella scheda **Nuovo campo**:
   * **Nome**: il nome del campo, come verrà visualizzato in una tabella o nella pagina record.
   * **Descrizione**: informazioni aggiuntive sul campo. La descrizione di un campo viene visualizzata quando si passa il puntatore del mouse sulla colonna del campo in una tabella o quando si fa clic sull&#39;icona delle informazioni accanto al nome del campo nella pagina dei dettagli del record.
   * **Consenti più valori**: selezionare questa opzione se si desidera consentire agli utenti di aggiungere più utenti in questo campo. Questa opzione è deselezionata per impostazione predefinita.

   >[!NOTE]
   >
   >    Se si seleziona Consenti più valori e più utenti vengono memorizzati nei record a cui è associato il campo, non sarà più possibile deselezionare l&#39;impostazione in futuro durante la modifica del campo.

1. Nel campo **Utente predefinito** o **Utenti predefiniti**, selezionare gli utenti che si desidera visualizzare in questo campo per impostazione predefinita.

   È possibile scegliere più utenti se è stata selezionata anche l&#39;impostazione **Consenti più valori**.

   Gli utenti possono rimuovere gli utenti predefiniti quando aggiornano questo campo.

   >[!TIP]
   >
   >La disattivazione degli utenti scelti come utenti predefiniti in questa impostazione mantiene i nomi degli utenti come predefiniti. Non rimuove l’utente disattivato dal valore del campo e non vi è alcuna indicazione per altri utenti che l’utente sia stato disattivato.

1. Aggiorna il campo **Accesso al campo** per indicare le autorizzazioni che si desidera concedere ad altri utenti per questo campo.

1. Fai clic su **Crea**.

   Il nuovo campo di tipo Persone viene aggiunto come colonna al tipo di record e i relativi valori possono essere associati ai record.

### Creato da

È possibile utilizzare il tipo di campo Creato da per aggiungere l&#39;utente che ha creato il record a un record. Questo campo è di sola lettura e viene compilato automaticamente con il nome dell&#39;utente che ha eseguito l&#39;accesso al momento della creazione del record.

1. Inizia a creare un campo come descritto nella sezione [Crea campi da zero](#create-fields-from-scratch) in questo articolo, quindi seleziona il tipo di campo **Creato da**.

   ![Creato per tipo di campo](assets/created-by-field-type.png)

1. Aggiungi le seguenti informazioni nella scheda **Nuovo campo**:

   * **Nome**: il nome del campo, come verrà visualizzato in una tabella o nella pagina record. <!--this might change and they might prepopulate it with "Created by"-->
   * **Descrizione**: informazioni aggiuntive sul campo. La descrizione di un campo viene visualizzata quando si passa il puntatore del mouse sulla colonna del campo in una tabella o quando si fa clic sull&#39;icona delle informazioni accanto al nome del campo nella pagina dei dettagli del record.

1. Fai clic su **Crea**.

   Il nuovo campo Creato per tipo viene aggiunto come colonna al tipo di record e i relativi valori vengono precompilati con il nome dell’utente che ha creato ciascun record.


### Data di creazione

È possibile utilizzare il tipo di campo Data di creazione per aggiungere la data di creazione del record a un record. Questo campo è di sola lettura e viene compilato automaticamente con la data (e facoltativamente con l’ora) di creazione del record.

1. Inizia a creare un campo come descritto nella sezione [Crea campi da zero](#create-fields-from-scratch) in questo articolo, quindi seleziona il tipo di campo **Data di creazione**.

   ![Tipo di campo data creazione](assets/created-date-field-type.png)

   <!--check the image above - added bug fix for UI text changes-->

1. Aggiungi le seguenti informazioni nella scheda **Nuovo campo**:

   * **Nome**: il nome del campo, come verrà visualizzato in una tabella o nella pagina record. <!--this might change and they might prepopulate it with "Created date"-->
   * **Descrizione**: informazioni aggiuntive sul campo. La descrizione di un campo viene visualizzata quando si passa il puntatore del mouse sulla colonna del campo in una tabella o quando si fa clic sull&#39;icona delle informazioni accanto al nome del campo nella pagina dei dettagli del record.
   * **Formato data**: selezionare uno dei formati seguenti:

     * **Impostazioni locali**: corrisponde alle impostazioni locali del browser.
     * **Standard**: 05/16/2023
     * **Lungo**: 16 maggio 2023
     * **Europeo**: 16/05/2023
     * **ISO**: 16/05/2023
   * **Ora di inclusione**: selezionare questa opzione se si desidera includere un indicatore orario. Questa opzione è deselezionata per impostazione predefinita. Non è possibile includere un&#39;ora dopo il salvataggio del campo.

     Selezionare una delle opzioni seguenti:

     * **24ore**: ad esempio: 18:00
     * **12hr**: ad esempio: 18:00

1. Fai clic su **Crea**.

   Il nuovo campo Data creazione viene aggiunto come colonna al tipo di record e i relativi valori vengono precompilati con la data (o la data e l’ora) di creazione del record.

### Ultima modifica eseguita da

È possibile utilizzare il tipo di campo Ultima modifica per per aggiungere a un record l&#39;ultimo utente che ha modificato il record. Questo campo è di sola lettura e viene compilato automaticamente con il nome dell&#39;utente che ha eseguito l&#39;accesso l&#39;ultimo aggiornamento del record.

1. Inizia a creare un campo come descritto nella sezione [Crea campi da zero](#create-fields-from-scratch) in questo articolo, quindi seleziona il tipo di campo **Ultima modifica di**.

   ![Ultima modifica per tipo di campo](assets/last-modified-by-field-type.png)

1. Aggiungi le seguenti informazioni nella scheda **Nuovo campo**:

   * **Nome**: il nome del campo, come verrà visualizzato in una tabella o nella pagina record. <!--this might change and they might prepopulate it with "Created by"-->
   * **Descrizione**: informazioni aggiuntive sul campo. La descrizione di un campo viene visualizzata quando si passa il puntatore del mouse sulla colonna del campo in una tabella o quando si fa clic sull&#39;icona delle informazioni accanto al nome del campo nella pagina dei dettagli del record.

1. Fai clic su **Crea**.

   Il nuovo campo Ultima modifica per tipo viene aggiunto come colonna al tipo di record e i relativi valori vengono precompilati con il nome dell’ultimo utente che ha modificato ogni record.

### Data ultima modifica

È possibile utilizzare il tipo di campo Data ultima modifica per aggiungere la data dell&#39;ultima modifica di un record a un record. Questo campo è di sola lettura e viene compilato automaticamente con la data (e facoltativamente con l&#39;ora) dell&#39;ultima modifica del record.

1. Inizia a creare un campo come descritto nella sezione [Crea campi da zero](#create-fields-from-scratch) in questo articolo, quindi seleziona il tipo di campo **Data di creazione**.

   ![Tipo di campo data ultima modifica](assets/last-modified-date-field-type.png)

   <!--check the image above - added bug fix for UI text changes-->

1. Aggiungi le seguenti informazioni nella scheda **Nuovo campo**:

   * **Nome**: il nome del campo, come verrà visualizzato in una tabella o nella pagina record. <!--this might change and they might prepopulate it with "Created date"-->
   * **Descrizione**: informazioni aggiuntive sul campo. La descrizione di un campo viene visualizzata quando si passa il puntatore del mouse sulla colonna del campo in una tabella o quando si fa clic sull&#39;icona delle informazioni accanto al nome del campo nella pagina dei dettagli del record.
   * **Formato data**: selezionare uno dei formati seguenti:

     * **Impostazioni locali**: corrisponde alle impostazioni locali del browser.
     * **Standard**: 05/16/2023
     * **Lungo**: 16 maggio 2023
     * **Europeo**: 16/05/2023
     * **ISO**: 16/05/2023
   * **Ora di inclusione**: selezionare questa opzione se si desidera includere un indicatore orario. Questa opzione è deselezionata per impostazione predefinita. Non è possibile includere un&#39;ora dopo il salvataggio del campo.

     Selezionare una delle opzioni seguenti:

     * **24ore**: ad esempio: 18:00
     * **12hr**: ad esempio: 18:00

1. Fai clic su **Crea**.

   Il nuovo campo Ultima modifica del tipo di data viene aggiunto come colonna al tipo di record e i relativi valori vengono precompilati con la data (o data e ora) dell’ultima modifica apportata al record.
<!--

### Approved date

You can use the Approved date field type to add the date when a request was approved and it resulted in the creation of the record. This is a read-only field, and it automatically populates with the date (and optionally with the time) when the request was approved by the last approver. In this case, the approval date should coincide with the date the record was created. 

>[!TIP]
>
>The Approved date field populates with information only for records that were created by submitting a request form associated with approvers. 
>
>If the form is associated with more than one approver, only the date of the last approval decision is recorded in the Approved date field.

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.
 
   ![Approved date field type](assets/approved-date-field-type.png)

   1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Date Format**: Select from the following formats:

        * **Locale**: Matches the locale of your browser.
        * **Standard**: 05/16/2023
        * **Long**: May 16, 2023
        * **European**: 16/05/2023
        * **ISO**: 2023-05-16
     
     * **Include time**: Select this option if you want to include a time stamp. This is unselected by default. You cannot include a time after you save the field.  
    
        Select from the following options:
        
        * **24hr**: For example: 18:00
        * **12hr**: For example: 6:00 PM 
    
1. Click **Create**.

    The new Approved date-type field is added as a column to the record type and its values are prefilled with the date (or date and time) when the record request was approved, if the record was created by submitting a request associated with approvers. 

### Approved by

You can use the Approved by field type to add the user who last approved the request to create a record. This is a read-only field, and it automatically populates with the name of the user who approved the request to create the record.

>[!TIP]
>
>The Approved by field populates with information only for records that were created by submitting a request form associated with approvers.
>
>If the form is associated with more than one approver, the name of all approvers are recorded in the Approved date field, separated by commas.
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Approved by** field type.
 
   ![Approved by field type](assets/approved-by-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
    
1. Click **Create**.

    The new Approved by-type field is added as a column to the record type and its values are prefilled with the name of the user who last modified each record.  

-->

## ID record

È possibile utilizzare il tipo di campo ID record per visualizzare un identificatore di sola lettura generato dal sistema per ogni record.

Una volta creato, il campo ID record viene compilato automaticamente con un valore alfanumerico. Puoi utilizzarlo nei campi della formula e nelle integrazioni API per identificare in modo univoco ogni record.

Impossibile modificare manualmente il valore di un campo ID record.

1. Inizia a creare un campo come descritto nella sezione [Creare campi da zero](#create-fields-from-scratch) in questo articolo, quindi seleziona il tipo di campo **ID record**.

   ![Tipo di campo ID record](assets/record-id-field-type.png)

1. Aggiungi le seguenti informazioni nella scheda **Nuovo campo**:

   * **Nome**: il nome del campo, come verrà visualizzato in una tabella o nella pagina record.
   * **Descrizione**: informazioni aggiuntive sul campo. La descrizione di un campo viene visualizzata quando si passa il puntatore del mouse sulla colonna del campo in una tabella o quando si fa clic sull&#39;icona delle informazioni accanto al nome del campo nella pagina dei dettagli del record.

1. Fai clic su **Crea**.

   Il nuovo campo ID record viene aggiunto come colonna al tipo di record e i relativi valori vengono precompilati con un valore alfanumerico.

<!--
<div class="preview">

## Document

You can use the Document field type to store and attach documents to records. 

(************add something about the limits - how many documents, what kind/ format are allowed*************)
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Document** field type.
 
(************add screen shot************ )

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Field access**: Indicate the permissions you want other users to have to this field.
    
1. Click **Create**.

    The new Record ID-type field is added as a column to the record type and its values are prefilled with an alpha-numeric value. 

</div>
-->
<!--

## Object field type

You can use the Object field type when you need to store several fields that might include several pieces of information. For example, you can store the source, code, error message, or details of an object in one field. In this case, instead of having several separate single-line text fields for that, you can use an Object field to store all information in one place. 

For example, when using an Object-type field, you can store the following type of information: 

```
"{
""source"": ""string"",
""code"": ""string"",
""subCode"": ""string"",
""message"": ""string"",
""details"": ""string""
}"

```

You can also store an array of values in one field and you would rather rely on user input for each element of the array, instead of using a multi-select field type for the same purpose. For example, you can store information in the following format: 

`["EMEA", "APAC"] `

Consider the following when using Object-type fields:

* In addition to strings and arrays, you can store other value formats like HTML.
* There is no format validation for this field. 
* Object-type fields have a limit of 10,000 characters.

Create an Object field: 

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.

    ![Object field type](assets/object-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. (***********this might change and they might prepopulate it with "Created date"********)
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.

1. Click **Create**.

    The new Object-type field is added as a column to the record type.

-->




