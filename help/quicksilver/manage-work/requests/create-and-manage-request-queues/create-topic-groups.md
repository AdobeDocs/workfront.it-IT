---
product-area: requests
navigation-topic: create-and-manage-request-queues
title: Creare gruppi di argomenti
description: I gruppi di argomenti sono associati alle code di richieste. Consentono di disporre le code di richieste in più categorie, a seconda della natura delle richieste.
author: Alina
feature: Work Management, Requests
topic: Collaboration
role: User, Admin
exl-id: 7c5959f4-f33f-4f5e-b031-748dbe1a24a5
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/7odH8kf-VPRXoOVlMEiX3dWFLTsDDuy-f4TJgHAUsk8
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '514'
ht-degree: 9%
---
# Creare gruppi di argomenti

<!-- Audited: 2/2024 -->

I gruppi di argomenti sono associati alle code di richieste. È possibile disporre le code di richieste in più categorie, a seconda della natura delle richieste, utilizzando i gruppi di argomenti.

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacchetto Adobe Workfront</td> 
   <td> <p>Qualsiasi </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p role="rowheader">Licenza di Adobe Workfront</p> </td> 
   <td>   
      <p>Standard</p>
      <p>Piano</p>
 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurazioni del livello di accesso</td> 
   <td> <p>Modifica accesso ai progetti</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Autorizzazioni sugli oggetti</td> 
   <td> <p> Gestire le autorizzazioni per il progetto</p> </td> 
  </tr> 
 </tbody> 
</table>

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Panoramica dei gruppi di argomenti

Ad esempio, se disponi di una coda di richieste per richieste di marketing, puoi avere un gruppo di argomenti &quot;Campagna per la festa della mamma&quot;, con un gruppo di argomenti di secondo livello &quot;Contenuti multimediali digitali&quot; e un altro gruppo di argomenti di secondo livello &quot;Contenuti multimediali per la stampa&quot;. In seguito, sarà possibile inserire più argomenti della coda in ogni gruppo di argomenti. Ad esempio, &quot;Annuncio banner&quot; e &quot;Blog&quot; possono essere Argomenti coda per il Gruppo di argomenti &quot;Contenuti multimediali digitali&quot;.

Per ulteriori informazioni su come creare code di richieste, vedere [Creare una coda di richieste](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md).

Quando si lavora con i gruppi di argomenti, tenere presente quanto segue:

* È possibile creare fino a 10 livelli di Gruppi di argomenti in una coda di richieste.
* Non esiste alcun limite al numero di argomenti della coda che è possibile associare a un gruppo di argomenti.
* I gruppi di argomenti sono oggetti segnalabili.
* Non è possibile spostare gruppi di argomenti da un progetto a un altro.

## Creare gruppi di argomenti

È consigliabile creare Gruppi di argomenti prima di creare un Argomento coda. Tuttavia, è possibile creare un Topic Group (Gruppo di argomenti) in nel Generatore di argomenti coda. Per ulteriori informazioni sulla creazione degli argomenti della coda, vedere [Creare argomenti della coda](../../../manage-work/requests/create-and-manage-request-queues/create-queue-topics.md).

Per creare un Topic Group:

1. Vai al progetto pubblicato come coda di richieste di aiuto.\
   Per ulteriori informazioni sulla pubblicazione di un progetto come coda di richieste di aiuto, vedere [Creare una coda di richieste](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md).

1. Fai clic su **Gruppi di argomenti** nel pannello a sinistra.
1. Fare clic su **Nuovo gruppo di argomenti**.

   Viene visualizzata la casella **Nuovo gruppo di argomenti**.

   <!--   ![New topic group box](assets/new-topic-group-box-nwe-350x306.png) -->

1. Specifica le seguenti informazioni:

   * **Nome**: il nome è visibile agli utenti che inviano richieste a questa coda di richieste.
   * **Descrizione**: la descrizione viene visualizzata quando gli utenti selezionano il gruppo di argomenti durante il processo di invio di una nuova richiesta.
   * **Aggiungi al gruppo di argomenti**: è possibile aggiungere il nuovo gruppo di argomenti a un gruppo di argomenti esistente oppure direttamente al progetto pubblicato come coda di richieste di aiuto.

1. Fai clic su **Salva**.\
   Verrà creato un nuovo Gruppo di argomenti nella coda richieste. Ora puoi selezionare ulteriori categorie dal primo menu a discesa sotto una Coda di richieste.\
   Per ulteriori informazioni sull&#39;invio di richieste, vedere [Creare e inviare richieste Adobe Workfront](../../../manage-work/requests/create-requests/create-submit-requests.md).

1. Per modificare un Gruppo di argomenti esistente, seleziona la casella di controllo accanto al Gruppo di argomenti nell&#39;elenco Gruppi di argomenti, fai clic su **Modifica** nella barra delle azioni nella parte inferiore della schermata, quindi modifica i dettagli nella finestra visualizzata. Fai clic su **Salva** per salvare le modifiche.

1. (Facoltativo) Fai clic su **Esporta** nell&#39;angolo superiore destro di un elenco di gruppi di argomenti per esportare l&#39;elenco nei seguenti tipi di file:

   * CSV
   * XLSX
