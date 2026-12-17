---
user-type: administrator
product-area: system-administration;setup
title: Configurare i collaboratori IA predefiniti
description: In qualità di amministratore di Adobe Workfront, puoi configurare i collaboratori basati su IA pregenerati da Adobe, come ad esempio il Request Reviewer (Richiedi revisore), come agenti di lavoro che gli utenti possono assegnare ad attività e problemi.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '756'
ht-degree: 4%
---
# Configurare i collaboratori IA predefiniti

<div class="preview">Le informazioni evidenziate in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti.</div>

## Panoramica

I collaboratori basati su IA predefiniti sono agenti di lavoro pronti di Adobe configurati per eseguire un processo specifico, ad esempio controllare le richieste di informazioni mancanti. Sono disponibili come agenti di lavoro nativi di Adobe, quindi non è necessario configurare un agente in una piattaforma esterna o fornire credenziali di piattaforma esterna.

Quando si configura un agente di lavoro, si seleziona un collaboratore predefinito come origine dell&#39;agente. È quindi possibile assegnare un nome all&#39;agente di lavoro, impostarne il livello di accesso e scegliere le azioni da eseguire. Gli utenti assegnano l’agente di lavoro configurato alle attività o ai problemi nello stesso modo in cui assegnano qualsiasi altro agente di lavoro. Gli utenti non devono sapere che l&#39;agente è un collaboratore predefinito.

Per ulteriori informazioni sugli agenti di lavoro e sugli altri tipi di collaboratori IA, vedere [Configurare i collaboratori IA](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md).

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
   <td>[!UICONTROL System Administrator] o Group Administrator</td> 
  </tr> 
  </tbody> 
</table>

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
becky check me: Updated the steps below for the new Add Collaborator page. Confirm that the Adobe Native cards and the Ready to use toggles are how an administrator turns on a prebuilt collaborator, and confirm the Ready to use list.
-->

## Prerequisiti

La tua organizzazione deve avere Adobe CX Coworker abilitato. Per ulteriori informazioni, vedere [Panoramica di CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

## Configurare un Collaboratore IA predefinito

### Nell’ambiente di produzione

Quando si configura un agente di lavoro, viene configurato un collaboratore AI predefinito. Nell&#39;area **Scegli l&#39;origine dell&#39;agente**, selezionare **Adobe Native**, quindi selezionare il collaboratore predefinito che si desidera utilizzare dall&#39;elenco seguente.

Per i passaggi completi, vedere [Configurare un agente di lavoro nell&#39;ambiente di produzione](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-work-agent-in-workfront).

### Nell’ambiente di anteprima

<div class="preview">

È possibile attivare un collaboratore AI predefinito dalla pagina **Aggiungi collaboratore**. In **Adobe Native Collaborators**, fare clic sul collaboratore che si desidera configurare, ad esempio **Richiedi revisore** o **CX Enterprise Coworker**. Alcuni collaboratori predefiniti sono elencati in **Pronti per l&#39;uso**, in cui è possibile attivarli tramite un interruttore.

Per i passaggi per le aree Dettagli e Attivatori, vedere [Configurare un collaboratore nell&#39;ambiente di anteprima](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

</div>

Dopo aver configurato Collaborator, gli utenti possono assegnarlo ad attività o problemi. Per ulteriori informazioni, vedere [Utilizzare agenti di lavoro](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

## Collaboratori IA predefiniti disponibili

### CX Enterprise Coworker {#cx-enterprise-coworker}

Utilizza Adobe CX Enterprise Coworker per soddisfare le richieste di lavoro.

Per ulteriori informazioni, vedere [Panoramica di CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

### Richiedi revisore {#request-reviewer}

Il Revisore richieste controlla i dettagli, i moduli personalizzati e gli allegati delle richieste di informazioni mancanti o incoerenti. Pubblica feedback o apporta modifiche con l’approvazione dell’utente.

Per ulteriori informazioni, vedere [Richiedi revisore](/help/quicksilver/ai-in-workfront/ai-collaborators/request-reviewer.md).

>[!NOTE]
>
>È possibile assegnare il revisore richieste a una regola di instradamento al momento della creazione della regola, ma non in seguito.

<!--
becky check me: Added the next section for the Ready to use collaborators, which are in Preview. Please check:
1. The four collaborators and their descriptions. The descriptions come from the Add Collaborator page cards, combined with earlier source descriptions.
2. The Requirement lines. They came from earlier sources (Context Carrier, Production Specialist, Version Comparer, Metadata Manager). Confirm they are still accurate.
3. The Context Summarizer was called Context Carrier and Campaign Summarizer in earlier sources. Confirm that they are the same collaborator.
4. The steps for turning on and using each collaborator are not documented yet (the previous "Steps to be added" placeholders were removed from the visible text). The only information is that you turn each one on with a toggle on the Add Collaborator page.
5. Whether more Ready to use collaborators display below the screenshot, such as the Resource PTO Detector (still commented out below).
-->

## Pronto a utilizzare i collaboratori IA

<div class="preview">

I seguenti collaboratori IA sono pronti per l’utilizzo. Nella pagina **Aggiungi collaboratore**, nell&#39;area **Pronto per l&#39;uso**, attivare l&#39;interruttore per il collaboratore che si desidera utilizzare.

### Assistente di riepilogo del contesto {#context-summarizer}

Il Generatore riepilogo contesto riepiloga le modifiche apportate a un record di Workfront Planning e inserisce il riepilogo nei progetti collegati di tale record. Mantiene brevi informazioni che scorrono a valle in modo che il contesto non venga sparso. Consente ai responsabili della registrazione e ai project manager di mantenere aggiornato il team di progetto senza scrivere report.

Requisiti: un progetto Workfront e un progetto Workfront Planning devono essere collegati a un record Planning. Per poter essere eseguito, è necessario attivare il Generatore riepilogo contesto.

Per ulteriori informazioni, vedere [Generatore riepilogo contesto](/help/quicksilver/ai-in-workfront/ai-collaborators/context-summarizer.md).

### Specialista di produzione {#production-specialist}

Lo specialista della produzione produce immagini di tutte le dimensioni, evitando di ridimensionarle manualmente. Le immagini caricate vengono ridimensionate in base alle specifiche della descrizione dell’attività.

Requisito: gli utenti devono assegnare lo specialista di produzione a un’attività o a un problema.

Per ulteriori informazioni, vedere [Specialista produzione](/help/quicksilver/ai-in-workfront/ai-collaborators/production-specialist.md).

### Confronto delle versioni {#version-comparer}

Il servizio di confronto delle versioni confronta due versioni di un documento in modo che i team di progetto possano spostare il contenuto più rapidamente anziché individuare manualmente le differenze. Viene confrontata la versione più recente del documento con la versione precedente e i commenti con un riepilogo delle modifiche.

Requisito: il documento deve avere più di una versione.

Per ulteriori informazioni, vedere [Confronto versioni](/help/quicksilver/ai-in-workfront/ai-collaborators/version-comparer.md).

### Gestione metadati {#metadata-manager}

La funzione di gestione dei metadati aiuta i team di marketing a trovare, assegnare tag ed etichettare i documenti mentre il lavoro è in corso, anziché in una fase successiva. Suggerisce metadati di immagini ricercabili, quindi li applica dopo l’approvazione dell’utente.

Requisito: quando carichi un documento, è disponibile Gestione metadati. Gli utenti devono attivarla dalla barra degli strumenti.

Per ulteriori informazioni, vedere [Gestione metadati](/help/quicksilver/ai-in-workfront/ai-collaborators/metadata-manager.md).

</div>

<!--
### Resource PTO Detector {#resource-pto-detector}

The Resource PTO Detector helps project teams make sure delivery isn't affected by time off, by identifying tasks assigned to people who are out of office.

Requirements: Tasks must be assigned, and PTO must be logged in Workfront.

Steps to be added.
-->
