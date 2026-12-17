---
user-type: administrator
product-area: system-administration;setup
title: Specialista di produzione
description: Scopri in che modo lo specialista di produzione, un collaboratore AI predefinito, ridimensiona le immagini caricate in base alle specifiche riportate nella descrizione dell’attività.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '461'
ht-degree: 7%
---
# Specialista di produzione

<div class="preview">Le informazioni contenute in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti.</div>

Lo specialista della produzione è un collaboratore AI precostruito che produce immagini in tutte le dimensioni necessarie, in modo che i designer non debbano ridimensionarle manualmente. Le immagini caricate vengono ridimensionate in base alle specifiche della descrizione dell’attività.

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
   <td><p>Per configurare lo specialista di produzione, è necessario essere un amministratore di sistema o un amministratore di gruppo di [!UICONTROL].</p><p>Non è richiesto alcun livello di accesso particolare per utilizzare lo Specialista di produzione.</p></td> 
  </tr> 
  </tbody> 
</table>

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Prerequisiti

<!--
becky check me: Added the Firefly entitlement and credits and Coworker prerequisites from the Slack thread in #ai-collaborators (Dec 11). Confirm the wording of "Firefly entitlement and credits", which is not used elsewhere in the docs.
-->

* Prima di poter essere utilizzato, lo specialista della produzione deve essere abilitato da un amministratore Workfront.
* La tua organizzazione deve utilizzare la nuova esperienza Documenti. Per ulteriori informazioni, consulta [Panoramica sull&#39;archiviazione cloud Adobe](/help/quicksilver/review-and-approve-work/esm-overview.md).
* La tua organizzazione deve disporre di un diritto Adobe Firefly e di crediti Adobe Firefly.
* La tua organizzazione deve avere Adobe CX Coworker abilitato. Per ulteriori informazioni, vedere [Panoramica di CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* È necessario disporre di crediti CX Enterprise Coworker sufficienti per eseguire le operazioni utilizzate dallo specialista della produzione.

## Configurare lo specialista della produzione

Per attivare lo specialista produzione:

{{step-1-to-setup}}

1. Nel menu di navigazione a sinistra, fai clic su **Collaboratori IA**.
1. Fai clic su **Nuovo collaboratore** nell&#39;angolo superiore destro della schermata.
1. Nella pagina **Aggiungi collaboratore**, nell&#39;area **Pronto per l&#39;uso**, attiva l&#39;opzione **Specialista di produzione**.

Per ulteriori informazioni sulla pagina Aggiungi collaboratore, vedere [Configurare un collaboratore nell&#39;ambiente di anteprima](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Rivolgiti allo Specialista di produzione

Per fare in modo che lo specialista della produzione crei versioni ridimensionate di una o più immagini:

1. Crea un&#39;attività.
1. Nel campo **Descrizione** dell&#39;attività, immetti le dimensioni per ogni immagine e tutti gli altri dettagli necessari allo specialista di produzione.
1. Nell&#39;area **Documenti** dell&#39;attività, allegare l&#39;immagine o le immagini che si desidera ridimensionare.
1. Esegui una delle operazioni seguenti:

   * Assegnare lo specialista di produzione all&#39;attività. Per informazioni sull&#39;assegnazione di un collaboratore a un&#39;attività, vedere [Utilizzare agenti di lavoro](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).
   * Nell&#39;area **Aggiornamenti** dell&#39;attività, digitare **@**, selezionare lo specialista di produzione, quindi inviare l&#39;aggiornamento.

   L&#39;esecuzione del programma richiede 3-5 minuti e pubblica il proprio stato nell&#39;area Aggiornamenti.

1. (Condizionale) Se lo specialista della produzione richiede ulteriori informazioni, pubblica nell’area Aggiornamenti. Rispondere al post con le informazioni richieste.

   Gli specialisti di produzione elencano le modifiche pianificate alle immagini nell’area Aggiornamenti.

   Lo specialista della produzione crea quindi versioni ridimensionate dell&#39;immagine allegata nelle dimensioni elencate nell&#39;attività.
