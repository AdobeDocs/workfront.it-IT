---
user-type: administrator
product-area: system-administration;setup
title: Confronto delle versioni
description: Scopri in che modo Version Comparer, un collaboratore di IA predefinito, confronta la versione più recente di un documento con la versione precedente e aggiunge un riepilogo delle modifiche.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 7%
---
# Confronto delle versioni

<div class="preview">Le informazioni contenute in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti.</div>

Il servizio di confronto delle versioni è un collaboratore AI predefinito che confronta due versioni di un documento in modo che i team di progetto possano spostare il contenuto più rapidamente anziché individuare manualmente le differenze. Viene confrontata la versione più recente del documento con la versione precedente e i commenti con un riepilogo delle modifiche.

Per ulteriori informazioni sui collaboratori basati su IA predefiniti, vedere [Configurare i collaboratori basati su IA predefiniti](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md).

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] pacchetto</td> 
   <td><p>Select, Prime o Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] licenza</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>Configurazioni del livello di accesso</td> 
   <td><p>Per configurare il servizio di confronto versioni è necessario essere un amministratore di sistema o un amministratore di gruppo [!UICONTROL].</p><p>Per utilizzare il servizio di confronto delle versioni non è necessario alcun livello di accesso particolare.</p></td> 
  </tr> 
  </tbody> 
</table>

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Prerequisiti

* Per poter essere utilizzato, il servizio di confronto delle versioni deve essere attivato da un amministratore di Workfront.
* La tua organizzazione deve utilizzare la nuova esperienza Documenti. Per ulteriori informazioni, consulta [Panoramica sull&#39;archiviazione cloud Adobe](/help/quicksilver/review-and-approve-work/esm-overview.md).
* La tua organizzazione deve avere Adobe CX Coworker abilitato. Per ulteriori informazioni, vedere [Panoramica di CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* È necessario disporre di crediti CX Enterprise Coworker sufficienti per eseguire le operazioni utilizzate dal servizio di confronto versioni.

## Configurare il servizio di confronto delle versioni

**Requisito:** il documento deve avere più di una versione.

Per attivare il servizio di confronto delle versioni:

{{step-1-to-setup}}

1. Nel menu di navigazione a sinistra, fai clic su **Collaboratori IA**.
1. Fai clic su **Nuovo collaboratore** nell&#39;angolo superiore destro della schermata.
1. Nella pagina **Aggiungi collaboratore**, nell&#39;area **Pronto per l&#39;uso**, attivare/disattivare l&#39;opzione **Confronto versioni**.

Per ulteriori informazioni sulla pagina Aggiungi collaboratore, vedere [Configurare un collaboratore nell&#39;ambiente di anteprima](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Utilizzare il servizio di confronto delle versioni

Per confrontare le versioni di un documento:

1. In un elenco di documenti selezionare il documento di cui si desidera confrontare le versioni.
1. Nella barra blu nella parte inferiore della schermata, fai clic su **Confronta versioni**.

   >[!NOTE]
   >
   >Potrebbe essere necessario fare clic sull&#39;icona **Altro** (tre punti) nella barra per visualizzare l&#39;opzione **Confronta versioni**.

Il servizio di confronto delle versioni commenta nell&#39;area **Aggiornamenti** con un breve riepilogo delle modifiche apportate.
