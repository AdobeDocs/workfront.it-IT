---
user-type: administrator
product-area: system-administration;setup
title: Assistente di riepilogo del contesto
description: Scopri in che modo il Generatore riepilogo contesto, un Collaboratore IA predefinito, riepiloga le modifiche apportate a un record di Workfront Planning e pubblica il riepilogo nei progetti collegati di tale record.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '386'
ht-degree: 7%
---
# Assistente di riepilogo del contesto

<div class="preview">Le informazioni contenute in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti.</div>

Il Generatore riepilogo contesto è un Collaboratore IA predefinito che riepiloga le modifiche apportate a un record di Workfront Planning e invia il riepilogo ai progetti collegati di tale record. Ogni volta che si riepiloga il record Planning, l&#39;oggetto connesso riceve un aggiornamento sulle modifiche. In questo modo le informazioni brevi scorrono a valle in modo che il contesto non vada perduto tra Workfront Planning e Workfront.

Per ulteriori informazioni sui collaboratori basati su IA predefiniti, vedere [Configurare i collaboratori basati su IA predefiniti](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md).

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] pacchetto</td> 
   <td><p>Qualsiasi pacchetto del flusso di lavoro e qualsiasi pacchetto Planning</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] licenza</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>Configurazioni del livello di accesso</td> 
   <td><p>Per abilitare il generatore di riepilogo di contesto, è necessario essere un amministratore di sistema o un amministratore di gruppo di [!UICONTROL].</p></td> 
  </tr> 
  </tbody> 
</table>

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Prerequisiti

* È necessario abilitare il generatore riepilogo di contesto prima di poterlo utilizzare.

  Per istruzioni, vedere [Connetti record](/help/quicksilver/planning/records/connect-records.md)
* Un oggetto Workfront deve essere connesso a un record di Workfront Planning prima che il generatore riepilogo di contesto possa aggiornare tale oggetto con le modifiche apportate al record.
* La tua organizzazione deve avere Adobe CX Coworker abilitato. Per ulteriori informazioni, vedere [Panoramica di CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* È necessario disporre di crediti CX Enterprise Coworker sufficienti per eseguire le operazioni utilizzate dal generatore riepilogo di contesto.

## Abilitare il generatore riepilogo contesto

Per attivare il generatore riepilogo contesto:

{{step-1-to-setup}}

1. Nel menu di navigazione a sinistra, fai clic su **Collaboratori IA**.
1. Fai clic su **Nuovo collaboratore** nell&#39;angolo superiore destro della schermata.
1. Nella pagina **Aggiungi collaboratore**, nell&#39;area **Pronto per l&#39;uso**, attivare l&#39;interruttore **Generatore riepilogo contesto**.

Per ulteriori informazioni sulla pagina Aggiungi collaboratore, vedere [Configurare un collaboratore nell&#39;ambiente di anteprima](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Utilizzare il Generatore riepilogo contesto

{{step1-to-planning}}

1. Fare clic sull&#39;area di lavoro di cui si desidera connettere i record.

   Viene aperto il workspace e i tipi di record vengono visualizzati come schede.
1. Fare clic sulla scheda di un tipo di record per aprire la pagina del tipo di record.
1. Fare clic sulla casella di controllo accanto al record che si desidera riepilogare.
1. Fai clic su **Riepiloga aggiornamenti** nella barra blu nella parte inferiore della schermata.

Il riepilogo, incluse le modifiche apportate dopo l&#39;ultimo riepilogo, viene visualizzato nell&#39;area Aggiornamenti dell&#39;oggetto Workfront.
