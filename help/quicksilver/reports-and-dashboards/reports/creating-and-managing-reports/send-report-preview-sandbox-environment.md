---
product-area: reporting
navigation-topic: create-and-manage-reports
title: Inviare un rapporto nell’ambiente sandbox di anteprima
description: Le informazioni presenti in questa pagina si riferiscono alle funzionalità disponibili solo negli ambienti Sandbox di anteprima e aggiornamento personalizzato. Questa funzionalità non è disponibile nell’ambiente di produzione.
author: Courtney
feature: Reports and Dashboards
exl-id: 568360df-bec9-4767-8b5a-32a294d05d47
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/aikRhNKy6A6Rjhw9dYWJrMuZyjKJjLvNYOkxI2-jR70'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c6dd2ac5-f5bd-4e59-9101-25b156918623
    internal-label: Reports and dashboards
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 53a9b4426d38c1fb512933f2f027d3258735d88c
workflow-type: tm+mt
source-wordcount: '520'
ht-degree: 11%
---
# Inviare un rapporto nell’ambiente sandbox di anteprima

<!-- Audited: 11/2024 -->

Le informazioni presenti in questa pagina si riferiscono alle funzionalità disponibili solo negli ambienti Sandbox di anteprima e aggiornamento personalizzato. Questa funzionalità non è disponibile nell’ambiente di produzione.

Puoi impostare le opzioni di Consegna rapporti in qualsiasi ambiente di test di Adobe Workfront.

<!--
<p data-mc-conditions="QuicksilverOrClassic.Draft mode">For information about the Workfront test environments, see the "Workfront Testing Environments" section. (NOTE:&nbsp;drafted - link this section)</p>
-->

Anche se gli ambienti di test devono funzionare il più vicino possibile all’ambiente di produzione, alcune funzionalità sono diverse da quelle dell’ambiente di produzione.

Puoi pianificare i rapporti negli ambienti di test, ma il modo in cui vengono consegnati è diverso da quello in cui vengono consegnati dall’ambiente di produzione.

Per informazioni sulla pianificazione dei report per la consegna nell&#39;ambiente di produzione, vedere [Panoramica sulla consegna dei report](../../../reports-and-dashboards/reports/creating-and-managing-reports/set-up-report-deliveries.md).

A seconda della posizione in cui pianifichi i rapporti, la funzionalità di consegna varia tra le sandbox Anteprima e Aggiornamento personalizzato.

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo. 

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacchetto Adobe Workfront</td> 
   <td> <p>Qualsiasi</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licenza di Adobe Workfront</td> 
   <td> 
      <p>Standard</p>
      <p>Piano</p>
   </td>
  </tr> 
  <tr> 
   <td role="rowheader">Configurazioni del livello di accesso</td> 
   <td> <p>Modificare l’accesso a Rapporti, Dashboard, Calendari</p>
   <p>Modifica accesso a Filtri, Viste, Raggruppamenti</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Autorizzazioni sugli oggetti</td> 
     <td> <p>Gestire le autorizzazioni per un rapporto</p></td> 
  </tr> 
 </tbody> 
</table>

Per ulteriori dettagli sulle informazioni contenute in questa tabella, consulta [Requisiti di accesso nella documentazione Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Pianificare i rapporti nell’ambiente di anteprima


La pianificazione dei rapporti da consegnare nell’ambiente di anteprima è identica alla pianificazione dei rapporti nell’ambiente di produzione. Per informazioni sulla pianificazione di un report per la consegna, vedere [Panoramica sulla consegna del report](../../../reports-and-dashboards/reports/creating-and-managing-reports/set-up-report-deliveries.md).

>[!IMPORTANT]
>
>Quando pianifichi un rapporto da consegnare nell’ambiente di anteprima, il sistema non invia un’e-mail all’utente che riceve il rapporto e non viene prodotto alcun file, anche se l’impostazione Ricevi e-mail da questo ambiente di test è abilitata.


## Pianificazione dei rapporti nell’ambiente Sandbox di aggiornamento personalizzato

Il fatto che un rapporto consegnato venga prodotto o meno nella Sandbox di aggiornamento personalizzata dipende dal fatto che l’opzione Ricevi e-mail da questo ambiente di test sia abilitata o meno.

Per informazioni sull&#39;attivazione delle e-mail dall&#39;ambiente di anteprima, vedere la sezione [Visualizzare e modificare le impostazioni delle notifiche e-mail](../../../workfront-basics/using-notifications/activate-or-deactivate-your-own-event-notifications.md#view) nell&#39;articolo [Modificare le proprie notifiche e-mail](../../../workfront-basics/using-notifications/activate-or-deactivate-your-own-event-notifications.md).

![Ricevi e-mail dall&#39;opzione sandbox](assets/receive-emails-from-sandbox-setting-edit-350x223.png)

La pianificazione dei rapporti da consegnare nell’ambiente Sandbox di aggiornamento personalizzato è identica alla pianificazione dei rapporti nell’ambiente di produzione. Per informazioni sulla pianificazione di un report per la consegna, vedere [Panoramica sulla consegna del report](../../../reports-and-dashboards/reports/creating-and-managing-reports/set-up-report-deliveries.md).

Quando pianifichi un rapporto per la consegna nell’ambiente Sandbox di aggiornamento personalizzato, esistono i seguenti scenari:

* Quando l’opzione Ricevi e-mail da questo ambiente di test è disabilitata per l’utente che riceve il rapporto, non viene prodotto alcun file durante la pianificazione del rapporto per la consegna.
* Quando l’opzione Ricevi e-mail da questo ambiente di test è abilitata per l’utente che riceve il rapporto, questo viene inviato tramite e-mail come allegato all’indirizzo e-mail associato all’utente.

## Modalità di notifica agli utenti esterni

Gli utenti esterni non ricevono i rapporti inviati dagli ambienti di test di Workfront né una notifica e-mail.

Gli utenti esterni ricevono i rapporti e-mail solo se vengono consegnati da un ambiente di produzione.
