---
title: Modifica aree di lavoro
description: È possibile modificare le informazioni di un'area di lavoro esistente, ad esempio rinominarla.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 374b6d9c-69a9-4a73-8708-51c14a78c7c9
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/krlFOQ-FeaEJt6oJgGp6FuE-6OaOxeW7sz48WmmuRbE'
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
source-git-commit: 578d30796b90bde9123847cc231e1a7948de4d52
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 2%
---
# Modificare le aree di lavoro


<span class="preview">Le informazioni contenute in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti. Dopo il rilascio in anteprima, le stesse funzioni sono disponibili mensilmente nell’ambiente di produzione per i clienti che hanno abilitato i rilasci rapidi. </span>

<span class="preview">Per informazioni sulle versioni rapide, vedere [Abilitare o disabilitare le versioni rapide per l&#39;organizzazione](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>



{{planning-important-intro}}

In Adobe Workfront Planning, le aree di lavoro sono posizioni centralizzate in cui i team possono pianificare il lavoro.

Un&#39;area di lavoro è una raccolta di tipi di record utilizzati da un team e rappresenta il ciclo di vita del lavoro del team. È possibile personalizzare completamente le aree di lavoro in Adobe Workfront Planning.

Per informazioni sulla creazione di aree di lavoro, vedere [Creare aree di lavoro](/help/quicksilver/planning/architecture/create-workspaces.md).

Tutte le modifiche apportate a un&#39;area di lavoro sono visibili a tutti coloro che dispongono almeno delle autorizzazioni di visualizzazione per l&#39;area di lavoro.

È possibile modificare un&#39;area di lavoro nei modi seguenti:

* Manualmente.

  Questo articolo descrive come modificare manualmente un’area di lavoro.

* Utilizzo di Planning Designer basato sull’intelligenza artificiale. Questa funzionalità è attualmente disponibile solo in un programma Beta limitato.

  Per informazioni, vedere [Introduzione ad Adobe Workfront Planning Designer](/help/quicksilver/planning/general/planning-ai-designer.md).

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
   <td><p> Standard</p>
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
   <td>  <p>Manage permissions to the workspace </p>   </td> 
  </tr> 
</tbody> 
</table>
-->

## Modificare un’area di lavoro

{{step1-to-planning}}

1. (Condizionale) Se sei un amministratore di Workfront, fai clic su una delle seguenti opzioni:

   * **Aree di lavoro a cui partecipo** per accedere alle aree di lavoro create
   * **Tutte le aree di lavoro** per accedere alle aree di lavoro condivise con te o create dall&#39;utente

   >[!NOTE]
   >
   >Impossibile modificare le aree di lavoro nella scheda **Aree di lavoro di esempio**. È consigliabile utilizzare il bundle di modelli per più aree di lavoro per creare aree di lavoro simili a quelle disponibili nella scheda Area di lavoro di esempio e modificarle. Per informazioni, consulta [Creare le aree di lavoro](/help/quicksilver/planning/architecture/create-workspaces.md).
1. (Facoltativo) Fai clic su **Mostra tutto** per visualizzare altre aree di lavoro. Il collegamento **Mostra tutto** viene visualizzato solo se sono presenti più di due righe di schede dell&#39;area di lavoro.
1. (Facoltativo) Fai clic su **Mostra meno** per limitare il numero di aree di lavoro visualizzate sullo schermo.
1. <span class="preview">(Facoltativo e condizionale) Nella scheda **Aree di lavoro in cui sono presente**, passa il puntatore del mouse su una scheda dell&#39;area di lavoro, fai clic sul menu **Altro**, quindi fai clic su **Pin**.</span>

   <span class="preview">L&#39;area di lavoro è bloccata nella parte superiore della scheda. Tutte le altre aree di lavoro vengono visualizzate dopo le aree di lavoro bloccate, in ordine alfabetico.</span>

1. <span class="preview">(Facoltativo e condizionale) Fare clic sull&#39;icona **Pin** ![](assets/pin-icon.png) in un&#39;area di lavoro bloccata o sul menu **Altro**, quindi **Rimuovi puntina** per rimuovere un&#39;area di lavoro dall&#39;area di lavoro bloccata nella parte superiore della scheda.</span>

1. Per modificare un&#39;area di lavoro, effettuate una delle seguenti operazioni:

   * Passa il puntatore del mouse sulla scheda dell&#39;area di lavoro, quindi fai clic sul menu **Altro** ![Altro menu](assets/more-menu.png) nell&#39;angolo superiore destro della scheda
     Oppure
   * Fai clic sull&#39;icona **cerca** ![icona Cerca](assets/search-icon.png) nell&#39;angolo superiore destro della pagina Aree di lavoro per cercare un&#39;area di lavoro per nome e fai clic su una scheda dell&#39;area di lavoro per aprirla, quindi fai clic sul menu **Altro** ![Altro menu](assets/more-menu.png) a destra del nome dell&#39;area di lavoro.

   >[!TIP]
   >
   >È possibile utilizzare la seguente combinazione di tastiera per aprire la casella di ricerca globale da qualsiasi pagina di Workfront Planning e cercare le aree di lavoro:
   >
   >* CTRL+K per Windows
   >* ⌘+K per Mac
   >
   >![Casella di ricerca globale](assets/global-search-box.png)

1. Fai clic su **Modifica**.

   Viene visualizzata la casella **Modifica area di lavoro**.

   ![Casella di modifica area di lavoro](assets/edit-workspace-box.png)

1. Aggiorna le seguenti informazioni nella casella **Modifica area di lavoro**:

   * Aggiungi un nome per l’area di lavoro. <!--did they add a label for this field?-->
   * **Descrizione**: aggiungere informazioni sull&#39;area di lavoro.
   * Select: icona da associare all&#39;area di lavoro.

1. Fai clic su **Salva** per chiudere la casella Modifica area di lavoro e applicare le modifiche.

1. (Facoltativo) Per aggiungere una nuova sezione dell&#39;area di lavoro, effettuate una delle seguenti operazioni:

   * Fai clic su **Aggiungi sezione** nella parte inferiore dell&#39;area di lavoro.
   * Passa il puntatore del mouse sul nome di una sezione e fai clic sul menu **Altro** ![Altro menu](assets/more-menu.png), quindi fai clic su **Aggiungi sezione sopra** o **Aggiungi sezione sotto**.

1. (Facoltativo) Per modificare la posizione di una sezione, effettuate una delle seguenti operazioni:

   * Passa il puntatore del mouse sul nome di una sezione e fai clic sull&#39;icona **grab** ![Grab icon](assets/grab-icon.png), quindi trascinala nel punto giusto.
   * Passa il puntatore del mouse sul nome di una sezione e fai clic sul menu **Altro** ![Altro menu](assets/more-menu.png), quindi fai clic su **Sposta su** o su **Sposta giù**. La sezione si sposta verso l&#39;alto o verso il basso all&#39;interno dell&#39;area di lavoro.

1. (Facoltativo) Per eliminare una sezione dell&#39;area di lavoro, effettuare le seguenti operazioni:

   1. Passa il puntatore del mouse sul nome di una sezione, quindi fai clic sul menu **Altro** ![Altro menu](assets/more-menu.png), quindi fai clic su **Elimina**. <!--add screen shot when UI is final?-->
   1. Select: una nuova sezione per spostare tutti i tipi di record, quindi fare clic su **Elimina**. <!--check the button name; logged a bug to change it to "Delete" from "Delete section".-->

      Tutti i tipi di record vengono spostati nella sezione di selezione e la sezione viene eliminata.

1. (Facoltativo) Fare clic su **Aggiungi tipo di record** per aggiungere tipi di record all&#39;area di lavoro.

   Per informazioni, consulta [Creare tipi di record](/help/quicksilver/planning/architecture/create-record-types.md).

1. (Facoltativo) Passa il puntatore del mouse su una scheda del tipo di record, fai clic sul menu **Altro** ![Altro](assets/more-menu.png) nell&#39;angolo superiore destro, quindi fai clic su **Modifica** per modificare l&#39;aspetto di un tipo di record.

   Per informazioni, vedere [Modifica tipi di record](/help/quicksilver/planning/architecture/edit-record-types.md).

1. (Facoltativo) Passa il puntatore del mouse su una scheda del tipo di record, fai clic sul menu **Altro** ![Altro menu](assets/more-menu.png) nell&#39;angolo superiore destro, quindi fai clic su **Elimina** per eliminare un tipo di record.

   Per informazioni, vedere [Eliminare i tipi di record](/help/quicksilver/planning/architecture/delete-record-types.md).

1. (Facoltativo) Fai clic su una scheda del tipo di record per trascinarla e rilasciarla in un nuovo punto. È possibile trascinare tipi di record da una sezione dell&#39;area di lavoro a un&#39;altra.

   ![Trascinare i tipi di record in un&#39;area di lavoro](assets/drag-and-drop-record-types-in-a-workspace.png)

1. (Facoltativo) Fai clic su **Condividi** nell&#39;angolo superiore destro dell&#39;area di lavoro per condividerla con altri utenti.

   Per informazioni, vedere [Condividi aree di lavoro](/help/quicksilver/planning/access/share-workspaces.md).
