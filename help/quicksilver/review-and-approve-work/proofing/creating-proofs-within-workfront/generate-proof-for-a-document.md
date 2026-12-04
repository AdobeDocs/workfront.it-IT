---
product-area: documents
navigation-topic: create-proofs-within-workfront
title: Creare una bozza per un documento
description: È possibile generare una bozza per un documento nel momento in cui viene caricato in Workfront. Puoi anche generare una bozza per un documento già caricato in Adobe Workfront o per una nuova versione di una bozza già in Workfront.
author: Courtney
feature: Digital Content and Documents
exl-id: 609e95fa-1fb3-4cc4-9ee8-403fd2f30e10
TQID: 'https://experienceleague.adobe.com/Pn0eWLEK9gi1eqztoZCg-aR9s7zm60M-SLkRudYGdnU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 9405aecd5043a8e626e5999461c28f08f81ae249
workflow-type: tm+mt
source-wordcount: '651'
ht-degree: 10%
---
# Creare una bozza per un documento

<!-- Audited: 1/2024 -->

È possibile generare una bozza per un documento nel momento in cui viene caricato in Workfront.

Puoi anche generare una bozza per un documento già caricato in Adobe Workfront o per una nuova versione di una bozza già in Workfront.

<!--
If a proof fails to generate after following the steps described in the following sections, see [Troubleshoot proof creation failures](../../../review-and-approve-work/proofing/tips-tricks-and-troubleshooting/troubleshooting-proof-creation-failures.md).
-->

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacchetto Adobe Workfront</td> 
   <td> 
   <p>Qualsiasi </p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licenza di Adobe Workfront</td> 
   <td> 
   <p>Standard</p>
   <p>Lavoro o piano</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Profilo autorizzazione bozza </td> 
   <td>Manager o superiore</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurazioni del livello di accesso</td> 
   <td> <p>Accesso in modifica ai documenti</p> </td> 
  </tr> 
 </tbody> 
</table>

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Caricare un documento e creare una bozza

1. Vai al progetto, all’attività o al problema in cui desideri creare una nuova bozza.
1. Fare clic sulla scheda **Documenti**.
1. Fare clic su Documenti ![icona Documenti](assets/document-icon.png) nel pannello sinistro.
1. Fai clic su **Aggiungi nuovo**, quindi fai clic su **Bozza** nel menu visualizzato.

   >[!TIP]
   >
   >Puoi abilitare l&#39;impostazione **Genera automaticamente bozze durante il caricamento dei documenti** nel tuo profilo utente per automatizzare questo processo. Per ulteriori informazioni, vedere [Configurare le impostazioni personali](../../../workfront-basics/manage-your-account-and-profile/configuring-your-user-profile/configure-my-settings.md). <br>
   >Questa impostazione non funziona se il documento viene caricato in una cartella collegata ad Adobe Experience Manager Assets. Per ulteriori informazioni, consulta [Verifica di una risorsa collegata per Experience Manager Assets o Assets Essentials](/help/quicksilver/documents/adobe-workfront-for-experience-manager-assets-essentials/proof-linked-asset-aem.md).

1. Nella pagina **Nuova bozza** visualizzata è possibile:

   * [Crea una bozza avanzata con un flusso di lavoro di base](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/configure-basic-proof-workflow.md)
   * [Creare una bozza avanzata con un flusso di lavoro automatizzato](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-automated-proof-workflow.md)

## Caricare un documento e creare una nuova versione di una bozza

1. Vai al progetto, all’attività o al problema in cui desideri creare una nuova versione di una bozza esistente.
1. Fare clic sulla scheda **Documenti**.
1. Select il documento in cui si desidera aggiungere una nuova versione.
1. Fai clic su **Aggiungi nuovo** > **Versione** > **Bozza**.
1. Nella pagina **Nuova versione bozza** visualizzata è possibile:

   * [Crea una bozza avanzata con un flusso di lavoro di base](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/configure-basic-proof-workflow.md)
   * [Creare una bozza avanzata con un flusso di lavoro automatizzato](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-automated-proof-workflow.md)

## Usa il trascinamento della selezione per generare una semplice bozza per una nuova versione

È possibile trascinare un documento dal file system (ad esempio dal desktop) per creare una nuova bozza o una nuova versione di una bozza esistente. La bozza contiene le seguenti impostazioni, a seconda che si stia creando una nuova bozza o una nuova versione:

* **Nuova bozza:** crea una bozza semplice condivisa solo con te. È possibile modificare le impostazioni di condivisione dopo aver creato la bozza come descritto in [Modifica impostazioni bozza](../../../review-and-approve-work/proofing/managing-proofs-within-workfront/edit-proof-settings.md).

* **Nuova versione della bozza esistente:** crea una nuova versione con le stesse impostazioni della bozza della versione precedente.

Per generare una nuova bozza o una nuova versione della bozza mediante il trascinamento della selezione:

1. Assicurati che le bozze siano configurate per la generazione automatica, come descritto in .
1. Continua con [Aggiungi documenti ad Adobe Workfront dal file system](../../../documents/adding-documents-to-workfront/add-documents-from-file-system.md), che spiega il metodo di aggiunta dei documenti tramite trascinamento della selezione. 

## Creare una bozza per un documento esistente

1. Vai al progetto, all&#39;attività o al problema in cui desideri la bozza, quindi fai clic sulla sezione **Documenti**.
1. Passa il puntatore del mouse sul documento, quindi fai clic sul collegamento **Crea bozza** visualizzato sotto il nome del documento.

   >[!NOTE]
   >
   >Se nel tuo profilo utente sono abilitati **Genera automaticamente delle bozze durante il caricamento dei documenti**, il sistema crea automaticamente una bozza semplice.

1. Scegliere una delle opzioni seguenti:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Bozza semplice</td> 
      <td>Questa opzione crea una bozza senza alcun flusso di lavoro associato e applica le impostazioni predefinite della bozza. Dopo aver creato la bozza, è possibile aggiornare le impostazioni predefinite delle bozze o aggiungere un flusso di lavoro. Per ulteriori informazioni sulle impostazioni della bozza, vedere <a href="../../../review-and-approve-work/proofing/managing-proofs-within-workfront/edit-proof-settings.md" class="MCXref xref">Modifica impostazioni bozza</a>.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Bozza avanzata</td> 
      <td> <p>Questa opzione consente di configurare un flusso di lavoro di base o avanzato e di modificare le impostazioni della bozza creata. Per ulteriori informazioni, consulta </p> 
       <ul> 
        <li> <p><a href="../../../review-and-approve-work/proofing/creating-proofs-within-workfront/configure-basic-proof-workflow.md" class="MCXref xref">Crea una bozza avanzata con un flusso di lavoro di base</a> </p> </li> 
        <li> <p><a href="../../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-automated-proof-workflow.md" class="MCXref xref">Crea una bozza avanzata con un flusso di lavoro automatizzato</a> </p> </li> 
       </ul> </td> 
     </tr> 
    </tbody> 
   </table>
