---
product-area: documents
navigation-topic: approvals
title: Gestire i modelli di approvazione
description: Puoi modificare, condividere ed eliminare i modelli di approvazione dopo che sono stati creati.
author: Courtney
feature: Work Management, Digital Content and Documents
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4ba3c56fa21597952e3b9a13afa373e51b659772
workflow-type: tm+mt
source-wordcount: '506'
ht-degree: 10%
---
# Gestire i modelli di approvazione

Dopo aver creato un modello di approvazione, puoi modificarlo, condividerlo o eliminarlo. Gli amministratori di sistema possono inoltre modificare, eliminare ed eliminare in blocco qualsiasi modello presente nell’account, indipendentemente da chi lo ha creato o condiviso.

>[!IMPORTANT]
>
>Il contenuto di questo articolo fa riferimento alla funzionalità di approvazione dei documenti aggiornata, disponibile solo per account specifici. Per informazioni sui processi di approvazione standard, vedere gli articoli elencati in [Approvazioni di lavoro](/help/quicksilver/review-and-approve-work/manage-approvals/manage-approvals.md).

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacchetto Adobe Workfront</td> 
   <td><p>Qualsiasi pacchetto Workfront per gestire le approvazioni utilizzando lo storage Workfront legacy</p>
<p>Qualsiasi pacchetto di flusso di lavoro per gestire le approvazioni tramite l’archiviazione cloud Adobe</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licenza di Adobe Workfront</td> 
   <td> <p>Standard</p> 
   <p>Piano</p>
   </td> 
  </tr> 
 </tbody> 
</table>

Per ulteriori dettagli sulle informazioni contenute in questa tabella, consulta [Requisiti di accesso nella documentazione Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Modificare un modello

Per modificare un modello:

1. Nel pannello a sinistra, fai clic su **Revisione e approvazione** > **Modelli di approvazione**.
1. Select la casella di controllo accanto al modello da modificare. Nella parte inferiore della pagina viene visualizzata una barra.
1. Nella barra, fai clic su **Modifica**.
1. Aggiorna il modello in base alle esigenze.
1. Fai clic su **Salva**.

Puoi modificare i modelli creati. Gli amministratori di sistema possono modificare qualsiasi modello presente nell’account, indipendentemente da chi lo ha creato.

## Condividere un modello

Per impostazione predefinita, un modello è visibile solo a te, il creatore. Puoi condividerlo con utenti specifici o con tutti gli utenti dell’organizzazione, in modo che possano visualizzarlo, modificarlo e utilizzarlo quando richiedono un’approvazione.

Per condividere un modello:

1. Nel pannello a sinistra, fai clic su **Revisione e approvazione** > **Modelli di approvazione**.
1. Select la casella di controllo accanto al modello da condividere. Nella parte inferiore della pagina viene visualizzata una barra.
1. Nella barra, fai clic su **Condividi**. Viene visualizzata la finestra di dialogo **Condividi modello di approvazione**.
1. Fai clic sull’elenco a discesa Condivisione, quindi seleziona una delle opzioni seguenti:

   <table>
   <tr>
   <td><strong>Condiviso con tutti</strong></td>
   <td>Tutti gli utenti dell’organizzazione possono visualizzare e utilizzare il modello.</td>
   </tr>
   <tr>
   <td><strong>Possono accedere solo le persone invitate</strong></td>
   <td>Solo tu e gli utenti che aggiungi potete visualizzare, modificare e utilizzare il modello. Questa è l'impostazione predefinita per i nuovi modelli.</td>
   </tr>
   </table>

1. Se hai selezionato **Solo le persone invitate possono accedere**, in **Concedi l&#39;accesso al modello di approvazione a**, utilizza il campo **Cerca persone** per aggiungere gli utenti a cui desideri concedere l&#39;accesso.
1. Fai clic su **Condividi**.

La colonna **Condiviso con** nell&#39;elenco Modelli di approvazione mostra chi ha accesso a ciascun modello. L’utente viene sempre elencato come creatore del modello e non può essere rimosso.

## Eliminare un modello

Puoi eliminare un modello creato. Gli amministratori di sistema possono eliminare o eliminare in blocco qualsiasi modello presente nell’account, inclusi i modelli creati da altri amministratori di sistema, indipendentemente dalle impostazioni di condivisione.

Per eliminare uno o più modelli:

1. Nel pannello a sinistra, fai clic su **Revisione e approvazione** > **Modelli di approvazione**.
1. Select la casella di controllo accanto a uno o più modelli.
1. Nella barra nella parte inferiore della pagina, fai clic su **Elimina**, quindi conferma l&#39;eliminazione.

>[!WARNING]
>
>L’eliminazione di un modello è permanente. Se sei un amministratore di sistema, la selezione può includere modelli di cui non sei l’amministratore. Rivedi attentamente l’elenco prima di confermarlo, in particolare quando si eliminano più modelli alla volta.
