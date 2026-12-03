---
title: Personalizzare le pagine bloccate utilizzando un modello di layout
user-type: administrator
product-area: system-administration;templates;setup
navigation-topic: layout-templates
description: In un modello di layout, puoi fissare le pagine che dovranno essere sempre disponibili per gli utenti nella parte superiore di Adobe Workfront. È possibile accedere a queste pagine tramite il menu principale o le dashboard.
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: 55cc75c5-8b8c-48e7-b114-b41fe3d545d8
TQID: 'https://experienceleague.adobe.com/B-e1dKHbwsebC--FculRfneM-uqojz6REb1Fo6O486I'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: d3382524-5489-431b-bde9-271ab257bc37
    internal-label: Workfront Scenario Planner
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: fceb5125-bb41-419a-b0db-31958cb42f6c
    internal-label: Workfront Goals
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4dfc527b7be90a1d9cba77bad4fa0bf79ea6f50a
workflow-type: tm+mt
source-wordcount: '531'
ht-degree: 12%
---
# Personalizzare le pagine bloccate utilizzando un modello di layout

{{preview-fast-release-general}}

In un modello di layout, puoi fissare le pagine che dovranno essere sempre disponibili per gli utenti nella parte superiore di Adobe Workfront. È possibile accedere a queste pagine tramite l&#39;icona del menu principale ![Menu principale](assets/main-menu-icon-left-nav.png) oppure tramite dashboard.

I pin aggiunti autonomamente dagli utenti vengono visualizzati a destra dei pin aggiunti nel modello di layout.

Per ulteriori informazioni sul blocco delle pagine, vedere [Fissa pagine per personalizzare l&#39;area di lavoro](../../../workfront-basics/the-new-workfront-experience/pin-pages.md).

Per ulteriori informazioni sui modelli di layout, vedere [Creare e gestire modelli di layout](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md).

Per informazioni sui modelli di layout per i gruppi, vedere [Creare e modificare i modelli di layout di un gruppo](../../../administration-and-setup/manage-groups/work-with-group-objects/create-and-modify-a-groups-layout-templates.md).

Dopo aver configurato un modello di layout, è necessario assegnarlo agli utenti affinché le modifiche apportate siano visibili agli altri utenti. Per informazioni sull&#39;assegnazione di un modello di layout agli utenti, vedere [Assegnare gli utenti a un modello di layout](../use-layout-templates/assign-users-to-layout-template.md).

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Pacchetto Adobe Workfront</td> 
   <td><p>Qualsiasi</p></td> 
  </tr> 
  <tr> 
   <td>Licenza di Adobe Workfront</td> 
   <td><p>Standard</p>
       <p>Piano</p></td>
  </tr> 
  </tr> 
  <tr> 
   <td>Configurazioni del livello di accesso</td> 
   <td> <p>Per eseguire questi passaggi a livello di sistema, è necessario disporre del livello di accesso Amministratore di sistema.</p>
        <p>Per eseguirli per un gruppo, è necessario essere un manager di tale gruppo.</p> </td> 
  </tr> 
 </tbody> 
</table>

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Fissa pagine utilizzando un modello di layout

1. Iniziare a lavorare su un modello di layout, come descritto in [Creare e gestire modelli di layout](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md).
1. In **Area di navigazione superiore**, fai clic su **Aggiungi nuovo pin**.

1. Nel menu a discesa visualizzato, effettuare una delle seguenti operazioni:

   * Select dalle seguenti aree:

     * Calendari
     * Dashboard
     * Documenti
     * Obiettivi
     * Pagina Home
     * I miei aggiornamenti
     * Portfolio
     * Programmi
     * Progetti
     * Rapporti
     * Richieste
     * Gestione risorse
     * Scenari
     * Team
     * Modelli
     * Schede orario
     * Utenti
     * Blueprint
     * In Pianificazione
     * <span class="preview">Applicazione personalizzata</span>

     >[!NOTE]
     >
     > <span class="preview">Le applicazioni personalizzate devono essere create separatamente prima di diventare disponibili come opzioni del menu principale. Per ulteriori informazioni, vedere [Creare un&#39;applicazione personalizzata per Workfront con Adobe App Builder](/help/quicksilver/app-builder/app-builder.md).</span>

     >[!IMPORTANT]
     >
     >Per visualizzare le aree Obiettivi, Scenari e Pianificazione sono necessarie licenze aggiuntive.
     >
     >* Per informazioni sugli obiettivi di Workfront, consulta [Panoramica sugli obiettivi di Adobe Workfront](../../../workfront-goals/goal-management/wf-goals-overview.md).
     >
     >* Per informazioni su Pianificazione scenari di Workfront, consulta [Panoramica su Pianificazione scenari](../../../scenario-planner/scenario-planner-overview.md).
     >
     >* Per informazioni su Workfront Planning, vedere [Introduzione ad Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).

   * Fare clic su **Aggiungi dashboard**.
     * Digitare un nome descrittivo nel campo **Nome collegamento rapido**.
     * Select il tipo di dashboard, quindi scegli un dashboard.
     * Fai clic su **Aggiungi**.

1. Ripeti il passaggio precedente per fissare qualsiasi altra pagina.

1. (Facoltativo) Per rinominare, riordinare e rimuovere le pagine bloccate:

   1. Fai clic sull&#39;icona del menu Altro ![Icona Altro](assets/more-icon.png) nella riga di pin e seleziona **Gestisci pin**.
   1. Nella casella **Gestisci pin** eseguire una o più delle operazioni seguenti:

      * Fai clic sull&#39;icona **Modifica** per rinominare una pagina bloccata. Digita il nuovo nome e fai clic sull’icona del segno di spunta per confermare.
      * Trascinare e rilasciare le pagine bloccate nell&#39;ordine in cui si desidera visualizzarle.
      * Fai clic sull&#39;icona **Elimina** per rimuovere una pagina bloccata dall&#39;elenco.

1. Continuate a personalizzare il modello di layout. Puoi fare clic su **Applica** in qualsiasi momento per salvare i tuoi progressi.

   Oppure

   Se hai completato la personalizzazione, fai clic su **Salva e chiudi**.
