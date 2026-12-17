---
user-type: administrator
product-area: system-administration;setup
title: Gestione metadati
description: Scopri in che modo Metadata Manager, un collaboratore AI predefinito, suggerisce i metadati delle immagini ricercabili e quindi li applica dopo l’approvazione dell’utente.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '448'
ht-degree: 6%
---
# Gestione metadati

<div class="preview">Le informazioni contenute in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti.</div>

Il Gestore metadati è un Collaboratore IA predefinito che aiuta i team di marketing a trovare, assegnare tag ed etichettare i documenti mentre il lavoro è in corso, anziché in una fase successiva del processo. Suggerisce metadati di immagini ricercabili, quindi li applica dopo l’approvazione dell’utente.

Per ulteriori informazioni sui collaboratori basati su IA predefiniti, vedere [Configurare i collaboratori basati su IA predefiniti](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md).

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] pacchetto</td> 
   <td><p>Seleziona, Prime o Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] licenza</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>Configurazioni del livello di accesso</td> 
   <td><p>Per configurare Gestione metadati è necessario essere un amministratore di sistema o un amministratore di gruppo.</p><p>Per utilizzare Gestione metadati non è necessario alcun livello di accesso particolare.</p></td> 
  </tr> 
  </tbody> 
</table>

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Prerequisiti

* Prima di poter essere utilizzato, il gestore metadati deve essere abilitato da un amministratore Workfront.
* La tua organizzazione deve utilizzare la nuova esperienza Documenti. Per ulteriori informazioni, consulta [Panoramica sull&#39;archiviazione cloud Adobe](/help/quicksilver/review-and-approve-work/esm-overview.md).
* La tua organizzazione deve avere Adobe CX Coworker abilitato. Per ulteriori informazioni, vedere [Panoramica di CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* È necessario disporre di crediti CX Enterprise Coworker sufficienti per eseguire le operazioni utilizzate da Gestione metadati.

## Configurare Gestione metadati

Per attivare Gestione metadati:

{{step-1-to-setup}}

1. Nel menu di navigazione a sinistra, fai clic su **Collaboratori IA**.
1. Fai clic su **Nuovo collaboratore** nell&#39;angolo superiore destro della schermata.
1. Nella pagina **Aggiungi collaboratore**, nell&#39;area **Pronto per l&#39;uso**, attivare/disattivare **Gestione metadati**.

Per ulteriori informazioni sulla pagina Aggiungi collaboratore, vedere [Configurare un collaboratore nell&#39;ambiente di anteprima](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Utilizzare Gestione metadati

La Gestione metadati è disponibile quando carichi un documento. Gli utenti devono attivarla dalla barra degli strumenti.

Per generare i metadati:

1. Passare all&#39;elenco di documenti che contiene i documenti per i quali si desidera generare i metadati.
1. Fare clic per selezionare ogni documento per il quale si desidera generare i metadati.
1. Nella barra blu nella parte inferiore dello schermo, fai clic su **Genera metadati**.

   I metadati vengono generati per i documenti. Il gestore metadati allega un modulo personalizzato al documento e aggiunge un aggiornamento al documento che descrive i metadati aggiunti.

   Inoltre, viene pubblicato un commento nell&#39;area Aggiornamenti dell&#39;oggetto principale a cui appartengono i documenti. Questo aggiornamento elenca i collegamenti ai documenti interessati e assegna tag all&#39;utente che ha eseguito la generazione dei metadati.

1. Visualizza i metadati pubblicati nell&#39;aggiornamento sul documento.

1. Per modificare o perfezionare i metadati, rispondi all’aggiornamento pubblicato sul documento. Il gestore metadati interverrà in base alla tua risposta.

