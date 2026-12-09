---
product-area: templates
navigation-topic: templates-navigation-topic
title: Copiare e spostare le attività modello
description: È possibile copiare o spostare un'attività modello nello stesso modello o in un altro modello.
author: Alina
feature: Work Management
exl-id: a2e09e63-5c88-460c-9996-3a39fbb82150
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/aOCabFAMwrIrdKvjbjYgGcVTV5tBPbCL-rIdjs3FB64
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fed1ff5e6a3993384f8c2e72b5b84865af83f955
workflow-type: tm+mt
source-wordcount: '2554'
ht-degree: 4%
---
# Copiare e spostare le attività modello

<!--Audited: 05/2026-->

È possibile copiare un&#39;attività modello da un modello a un altro modello oppure spostarla in un altro modello o in un&#39;altra posizione nello stesso modello.

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacchetto Adobe Workfront</td> 
   <td> <p>Qualsiasi</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licenza di Adobe Workfront</td> 
   <td> <p>Standard</p>
   <p>Piano</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurazioni del livello di accesso</td> 
   <td> <p>Modificare l’accesso ai modelli</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Autorizzazioni sugli oggetti</td> 
   <td> <p>Gestire le autorizzazioni per un modello.</p> <p>Impossibile condividere un'attività modello.</p> </td> 
  </tr> 
 </tbody> 
</table>

Per ulteriori dettagli sulle informazioni contenute in questa tabella, consulta [Requisiti di accesso nella documentazione Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan*</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>Plan </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations*</td> 
   <td> <p>Edit access to templates</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to a template.</p> <p>You cannot share a template task.</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## Considerazioni per la copia o lo spostamento di attività modello

Quando copi le attività modello, tieni presente quanto segue:

* Le seguenti informazioni non vengono trasferite all&#39;attività copiata:

  * Le Milestone

* È possibile selezionare di copiare alcuni elementi associati all&#39;attività modello nell&#39;attività copiata durante il processo di copia. Tuttavia, per impostazione predefinita, i seguenti oggetti non vengono trasferiti all&#39;attività copiata:

  * Commenti utente

* I moduli personalizzati vengono copiati con l&#39;attività modello quando si copia un&#39;attività modello. Le informazioni contenute nei campi personalizzati vengono trasferite alla nuova attività modello solo quando si seleziona di copiare i dati personalizzati.

* Per impostazione predefinita, i seguenti elementi vengono trasferiti all&#39;attività modello copiata:

  * Sottoattività

Quando si spostano le attività modello, considera quanto segue:

* Per impostazione predefinita, le informazioni seguenti vengono trasferite all&#39;attività spostata:

  * Moduli personalizzati e informazioni sui campi personalizzati
  * Sottoattività
  * Commenti utente

* Le seguenti informazioni non vengono trasferite all&#39;attività spostata:

  * Milestone.

* È possibile copiare o spostare un&#39;attività modello tra modelli che utilizzano lo stesso modello di archiviazione. Puoi anche copiare o spostare un’attività modello da un modello di archiviazione Workfront legacy a un modello di archiviazione cloud Adobe. Non puoi copiare o spostare un’attività modello da un modello di archiviazione cloud Adobe a un modello di archiviazione Workfront legacy. L&#39;istanza di Workfront potrebbe non disporre di entrambi i tipi di archiviazione dei documenti.

  Per ulteriori informazioni, vedere [Portabilità dell&#39;oggetto](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) in [Differenze nell&#39;archiviazione cloud Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

* Quando copi un’attività modello da un modello di archiviazione Workfront legacy a un modello di archiviazione cloud Adobe:

  * Le sottoattività sono incluse nella copia.
  * Documenti, cartelle di file, bozze e approvazioni di lavoro non vengono copiati.
  * Gli allegati del documento nei commenti non vengono copiati.

* Quando sposti un’attività modello da un modello di archiviazione Workfront legacy a un modello di archiviazione cloud Adobe:

  * Le sottoattività vengono spostate con l&#39;attività modello.
  * I documenti, le cartelle di file, le bozze e i flussi di lavoro di approvazione rimangono sul modello originale.
  * Le approvazioni del lavoro e i collegamenti agli oggetti di risoluzione vengono rimossi.
  * Gli allegati del documento nei commenti vengono rimossi.

* Quando copi o sposti un’attività modello da un modello di archiviazione Workfront legacy a un modello di archiviazione cloud Adobe, Workfront rinomina automaticamente l’attività modello e le relative sottoattività se i loro nomi non seguono le regole di denominazione dell’archiviazione cloud Adobe. Per ulteriori informazioni, vedere [Regole di denominazione degli oggetti](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules) in [Differenze nell&#39;archiviazione cloud Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

## Copia attività modello

È possibile copiare una singola attività modello oppure più attività modello in blocco.

1. Passare al modello contenente l&#39;attività modello o le attività modello che si desidera copiare.
1. Fai clic su **Attività modello** nel pannello a sinistra.
1. Esegui una delle operazioni seguenti:
   * Fare clic sul nome di un&#39;attività modello per aprirla.
   * Select: una o più attività modello nell&#39;elenco.
1. (Condizionale) Fai clic sull&#39;icona ![Altro **del menu** Altro](assets/more-icon.png) nella parte superiore dell&#39;elenco delle attività modello o a destra del nome dell&#39;attività modello se hai aperto l&#39;attività, quindi fai clic su **Copia in** o **Copia**, a seconda di dove accedi all&#39;opzione Copia da.
Viene visualizzata la casella Copia attività modello (Copy Template Task).
   ![Casella attività Copia modello](assets/copy-template-task-box-unshimmed.png)
1. (Facoltativo) Rinomina l&#39;attività modello nel campo **Nome attività modello**.

   >[!TIP]
   >
   >Questo campo è inattivo e non è modificabile quando si seleziona per copiare più attività modello in un elenco. Puoi passare il cursore del mouse sul campo Nome attività modello per visualizzare un elenco di tutte le attività modello selezionate.

1. Inizia a digitare il nome del **modello di destinazione** in cui desideri copiare l&#39;attività modello nel campo **modello di destinazione Select**, quindi selezionalo quando viene visualizzato nell&#39;elenco.

   >[!TIP]
   >
   >Puoi anche iniziare a digitare il Numero di riferimento o immettere l’ID del modello. Questo potrebbe aiutarti a distinguere tra modelli con nomi identici.

   Il nome del modello corrente viene visualizzato per impostazione predefinita. Se si desidera copiare l&#39;attività modello all&#39;interno dello stesso modello, lasciare questo campo invariato.

   >[!TIP]
   >
   >Puoi copiare le attività modello in un modello con lo stesso modello di archiviazione o da un modello di archiviazione Workfront legacy a un modello di archiviazione cloud Adobe. Non puoi copiare le attività modello da un modello di archiviazione cloud Adobe a un modello di archiviazione Workfront legacy. L&#39;istanza di Workfront potrebbe non disporre di entrambi i tipi di archiviazione dei documenti.
   >
   >Per ulteriori informazioni, vedere [Portabilità dell&#39;oggetto](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) in [Differenze nell&#39;archiviazione cloud Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).


1. (Condizionale) Fai clic su **richiedi l&#39;accesso** per richiedere l&#39;accesso al modello di destinazione, se non hai accesso al modello selezionato.
1. (Facoltativo) Continua a copiare l’attività modello nel modello di destinazione selezionato senza richiedere l’accesso se disponi dell’accesso per aggiungere attività modello a una delle attività modello nel modello di destinazione.

1. Fai clic su **Opzioni** nel pannello a sinistra, quindi deseleziona gli attributi dell&#39;attività modello che non desideri copiare con l&#39;attività modello. Tutte le opzioni sono selezionate per impostazione predefinita.

   >[!TIP]
   >
   >Deselezionando **Select all**, tutte le opzioni vengono deselezionate.

   Deseleziona tra le seguenti opzioni per non trasferirle all’attività modello copiata. La tabella seguente descrive cosa accade quando le opzioni vengono deselezionate:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
    <tr> 
      <td role="rowheader">Seleziona tutto</td> 
      <td>Deselezionare questa opzione per rimuovere tutte le informazioni dall'attività modello quando la si copia nella nuova posizione. </td> 
     </tr>
     <tr> 
      <td role="rowheader">Vincolo Data</td> 
      <td> <p>In base all'impostazione della modalità di pianificazione del modello, il vincolo attività modello viene impostato su Il più presto possibile o Il più tardi possibile.</p> <p> Se questa opzione è selezionata, il vincolo corrente dell'attività modello viene trasferito all'attività modello copiata. </p> 
      <p><b>NOTA</b>

   Quando si copia un&#39;attività modello con vincoli specifici della data in un altro modello e le date dei vincoli dell&#39;attività modello non rientrano nelle date del nuovo modello, l&#39;opzione Vincolo dell&#39;attività modello viene impostata su Il più presto possibile o Il più tardi possibile oppure le date di Inizio pianificato o Completamento pianificato dei modelli vengono modificate.

   Di seguito sono riportati alcuni esempi di vincoli specifici per data:
   <ul>
      <li> Deve ininziare al</li>
      <li> Deve essere completato il</li>
      <li> Iniziare non Prima di</li>
      <li> Iniziare non Dopo di</li>
      </ul>
     </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Assegnazioni</td> 
      <td> <p>Tutte le assegnazioni vengono rimosse dall'attività modello. </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Processo di approvazione</td> 
      <td><p>Tutti i processi di approvazione vengono rimossi dall'attività modello.</p>
      <p>Quando copi un’attività modello da un modello di archiviazione Workfront legacy a un modello di archiviazione cloud Adobe, questa opzione viene deselezionata e non è disponibile.</p></td> 
     </tr>

   <tr> 
      <td role="rowheader">Tutti i predecessori</td> 
      <td> <p>Ciò significa che le dipendenze non verranno riportate nelle attività modello copiate. </p> <p>Se questa opzione è selezionata, i predecessori all'interno del gruppo di attività modello copiate vengono mantenuti, mentre gli altri vengono eliminati.</p> </td> 
     </tr>
     <tr> 
      <td role="rowheader">Dati personalizzati</td> 
      <td> <p>I valori dei campi personalizzati vengono cancellati e i moduli personalizzati vengono trasferiti all’attività modello copiata. </p> <p>Se questa opzione è selezionata, sia i moduli che i valori dei campi personalizzati vengono trasferiti all'attività modello copiata. </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Informazioni finanziarie</td> 
      <td>Le informazioni finanziarie dell'attività modello copiata vengono rimosse e Workfront aggiorna il tipo di costo dell'attività modello su Nessun costo e il tipo di ricavi dell'attività modello su Non fatturabile.
      </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Documenti</td> 
      <td> <p>I documenti allegati all'attività modello non vengono trasferiti all'attività modello copiata. Sono inclusi versioni, bozze e documenti collegati.</p> <p><b>NOTA</b></p>

   <p>Non sono incluse le approvazioni di documenti. Le approvazioni dei documenti non possono mai essere copiate quando un'attività modello viene copiata.</p>
      <p>Quando copi un’attività modello da un modello di archiviazione Workfront legacy a un modello di archiviazione cloud Adobe, questa opzione viene deselezionata e non è disponibile.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Notifiche promemoria</td> 
      <td>I promemoria delle attività modello non vengono trasferiti all'attività modello copiata. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Spese</td> 
      <td>Le spese registrate nell'attività modello non vengono trasferite all'attività modello copiata. </td> 
     </tr>  
    </tbody> 
   </table>


1. (Facoltativo) Fai clic su **Elemento padre Select** nel pannello a sinistra, quindi seleziona l&#39;attività modello nel modello di destinazione che desideri diventi l&#39;elemento padre dell&#39;attività modello copiata.

   >[!TIP]
   >
   >Quando si seleziona di copiare più attività modello in un elenco, tutte le attività modello selezionate diventano gli elementi figlio dell&#39;attività padre selezionata e vengono aggiunte dopo le attività figlio esistenti.

   Select un elemento padre eseguendo una delle operazioni seguenti:

   * Nell&#39;elenco delle attività modello selezionare uno dei padri nel piano modello.
   * Fare clic sull&#39;icona di ricerca ![Icona di ricerca](assets/search-icon.png) e cercare un&#39;attività modello padre per nome.

   L&#39;attività modello dovrebbe essere visualizzata nell&#39;elenco.

1. Select il pulsante di scelta per l&#39;elemento padre, dopo averlo trovato.

   Se non si seleziona un&#39;attività modello padre, le attività modello vengono copiate come attività modello principale anziché come attività secondarie e si trovano alla fine dell&#39;elenco delle attività modello nel modello di destinazione.

1. Fai clic su **Copia attività modello**.

   Le attività modello copiate si trovano ora nel modello specificato e sono sottoattività dell&#39;attività modello padre selezionata o delle ultime attività modello nel modello.


## Sposta le attività modello

È possibile spostare un&#39;attività modello in un&#39;altra attività modello nello stesso modello o in un altro modello. È possibile spostare una o più attività modello in blocco.

1. Passare al modello contenente l&#39;attività modello o le attività modello che si desidera spostare.
1. Fai clic su **Attività modello** nel pannello a sinistra.
1. Esegui una delle operazioni seguenti:
   * Fare clic sul nome di un&#39;attività modello per aprirla.
   * Select: una o più attività modello nell&#39;elenco.
1. (Facoltativo) Fai clic sull&#39;icona ![Altro **del menu** Altro](assets/more-icon.png) nella parte superiore dell&#39;elenco delle attività modello o a destra del nome dell&#39;attività modello se hai aperto l&#39;attività, quindi fai clic su **Sposta in** o **Sposta**, a seconda di dove accedi all&#39;opzione Sposta da.
Viene visualizzata la casella Sposta attività modello (Move Template Task).
   ![Sposta casella attività modello](assets/move-template-task-box-unshimmed.png)

1. (Facoltativo) Rinomina l&#39;attività modello nel campo **Nome attività modello**.

   >[!TIP]
   >
   >Questo campo è inattivo e non è modificabile quando si seleziona per spostare più attività modello in un elenco. Passa il puntatore del mouse sul campo Nome attività modello per visualizzare un elenco di tutte le attività modello selezionate.

1. Inizia a digitare il nome del **modello di destinazione** in cui desideri spostare l&#39;attività modello nel campo **modello di destinazione Select**, quindi selezionala quando viene visualizzata nell&#39;elenco.

   >[!TIP]
   >
   >* Puoi anche iniziare a digitare il Numero di riferimento o immettere l’ID del modello. Questo potrebbe aiutarti a distinguere tra modelli con nomi identici.
   >
   >* Puoi spostare le attività modello in un modello con lo stesso modello di archiviazione o da un modello di archiviazione Workfront legacy a un modello di archiviazione cloud Adobe. Non puoi spostare le attività modello da un modello di archiviazione cloud Adobe a un modello di archiviazione Workfront legacy. L&#39;istanza di Workfront potrebbe non disporre di entrambi i tipi di archiviazione dei documenti.
   >
   >Per ulteriori informazioni, vedere [Portabilità dell&#39;oggetto](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) in [Differenze nell&#39;archiviazione cloud Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

1. (Condizionale) Fai clic su **richiedi l&#39;accesso** per richiedere l&#39;accesso al modello, se non hai accesso al modello di destinazione.
1. (Facoltativo) Continua a spostare l’attività modello nel modello di destinazione selezionato senza richiedere l’accesso, se disponi dell’accesso per aggiungere attività modello a una delle attività modello nel modello di destinazione.

1. Fai clic su **Opzioni** nel pannello a sinistra, quindi deseleziona gli attributi dell&#39;attività modello che non desideri copiare con l&#39;attività modello. Tutte le opzioni sono selezionate per impostazione predefinita.

   >[!TIP]
   >
   >* La sezione Opzioni è disponibile solo dopo aver selezionato un modello di destinazione.
   >* Deselezionando **Select all**, tutte le opzioni vengono deselezionate.

   Deseleziona tra le seguenti opzioni per non trasferire le informazioni all’attività modello spostata. La tabella seguente descrive cosa accade quando le opzioni vengono deselezionate:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
    <tr> 
      <td role="rowheader">Seleziona tutto</td> 
      <td>Deselezionate questa opzione per rimuovere tutte le informazioni dall'attività modello quando la spostate nella nuova posizione. </td> 
     </tr>
     <tr> 
      <td role="rowheader">Vincolo Data</td> 
      <td> <p>In base all'impostazione della modalità di pianificazione del modello, il vincolo attività modello viene impostato su Il più presto possibile o Il più tardi possibile.</p> <p> Se questa opzione è selezionata, il vincolo corrente dell'attività modello viene trasferito all'attività modello spostata. </p>

   <p><b>NOTA</b>

   Quando si sposta un&#39;attività modello con vincoli specifici della data in un altro modello e le date dei vincoli dell&#39;attività modello non rientrano nelle date del nuovo modello, l&#39;attività modello Vincolo viene modificata in Il più presto possibile o Il più tardi possibile oppure vengono modificate le date di Inizio pianificato o Completamento pianificato dei modelli.

   Di seguito sono riportati alcuni esempi di vincoli specifici per data:
   <ul>
      <li> Inizia il</li>
      <li> Deve essere completato il</li>
      <li> Iniziare non Prima di</li>
      <li> Iniziare non Dopo di</li>
      </ul>

   </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Assegnazioni</td> 
      <td> <p>Tutte le assegnazioni vengono rimosse dall'attività modello. </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Processo di approvazione</td> 
      <td><p>Tutti i processi di approvazione vengono rimossi dall'attività modello.</p>
      <p>Quando sposti un’attività modello da un modello di archiviazione Workfront legacy a un modello di archiviazione cloud Adobe, questa opzione viene deselezionata e non è disponibile.</p></td> 
     </tr>

   <tr> 
      <td role="rowheader">Tutti i predecessori</td> 
      <td> <p>Ciò significa che le dipendenze non verranno riportate con le attività modello spostate. </p> <p>Se questa opzione è selezionata, i predecessori all'interno del gruppo di attività modello spostate vengono mantenuti, mentre gli altri vengono eliminati.</p> </td> 
     </tr>
     <tr> 
      <td role="rowheader">Dati personalizzati</td> 
      <td> <p>I valori dei campi personalizzati vengono cancellati e i moduli personalizzati vengono trasferiti con l’attività modello spostata. </p> <p>Se questa opzione è selezionata, i moduli e i valori per i campi personalizzati vengono trasferiti con l'attività modello spostata. </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Informazioni finanziarie</td> 
      <td>Le informazioni finanziarie dell'attività modello spostata vengono rimosse e Workfront aggiorna il tipo di costo dell'attività modello su Nessun costo e il tipo di ricavi dell'attività modello su Non fatturabile.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Documenti</td> 
      <td> <p>I documenti allegati all'attività modello non vengono trasferiti con l'attività modello spostata. Sono inclusi versioni, bozze e documenti collegati.</p>

   <p><b>NOTA</b></p>

   <ul><li>
      <p>Non sono incluse le approvazioni di documenti. Le approvazioni dei documenti non possono mai essere spostate quando si sposta un'attività modello.</p> </li>
      <li>Se si sceglie di non spostare i documenti con l'attività modello, i documenti vengono eliminati e posizionati nel Cestino per 30 giorni. Un amministratore può ripristinarli e verranno ripristinati durante l’attività modello spostata.

   Se l&#39;attività modello viene eliminata dopo essere stata spostata, i documenti ripristinati verranno posizionati nell&#39;area Documenti della pagina utente dell&#39;amministratore che li ripristina. </li> </ul>

   <p>Quando sposti un’attività modello da un modello di archiviazione Workfront legacy a un modello di archiviazione cloud Adobe, questa opzione viene deselezionata e non è disponibile. I documenti rimangono sul modello originale.</p>

   </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Notifiche promemoria</td> 
      <td>I promemoria delle attività modello non vengono trasferiti all'attività modello spostata. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Spese</td> 
      <td>Le spese registrate nell'attività modello non vengono trasferite con l'attività modello spostata. </td> 
     </tr>  
    </tbody> 
   </table>

1. (Facoltativo) Fai clic su **Elemento padre Select** nel pannello a sinistra, quindi seleziona l&#39;attività modello nel modello di destinazione che desideri diventi l&#39;elemento padre dell&#39;attività modello spostata.

   >[!TIP]
   >
   >Quando si seleziona per spostare più attività modello in un elenco, tutte le attività modello selezionate diventano gli elementi figlio dell&#39;attività padre selezionata e vengono aggiunte dopo le attività figlio esistenti.

   Select un elemento padre eseguendo una delle operazioni seguenti:

   * Nell&#39;elenco delle attività modello selezionare uno dei padri nel piano modello.
   * Fare clic sull&#39;icona di ricerca ![Icona di ricerca](assets/search-icon.png) e cercare un&#39;attività modello padre per nome.

   L&#39;attività modello dovrebbe essere visualizzata nell&#39;elenco.

1. Select il pulsante di scelta per l&#39;elemento padre, dopo averlo trovato.

   Se non si seleziona un&#39;attività modello padre, le attività modello vengono spostate come attività modello principale anziché come attività secondarie e si trovano alla fine dell&#39;elenco delle attività modello nel modello di destinazione.

1. Fai clic su **Sposta attività modello**.

   Le attività modello spostate si trovano ora nel modello specificato e sono sottoattività dell&#39;attività modello padre selezionata o delle ultime attività modello nel modello.
