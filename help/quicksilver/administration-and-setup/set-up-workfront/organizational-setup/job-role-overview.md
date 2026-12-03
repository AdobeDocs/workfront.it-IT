---
user-type: administrator
product-area: system-administration;user-management
navigation-topic: organization-setup
title: Panoramica mansione
description: Una mansione rappresenta una capacità funzionale o un insieme di competenze che un utente potrebbe colmare. Questo articolo descrive i vari utilizzi dei ruoli in Adobe Workfront.
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: dead6081-dfd2-4b1a-8be2-32a0ba813bc3
TQID: 'https://experienceleague.adobe.com/mnbklDR2PuLvTiu1QgzPih4Cp-jkZ2wy-pYj4-Qa5Zo'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: d3382524-5489-431b-bde9-271ab257bc37
    internal-label: Workfront Scenario Planner
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b524776012c6437f9b753b437093ecfd8a8d387b
workflow-type: tm+mt
source-wordcount: '504'
ht-degree: 6%
---
# Panoramica sui ruoli

<!-- becky check me: Added the Preview notice below because this article now has highlighted date-effective job role content. The source says the date-effective-user-job-roles flag is currently on only for some customers (agency package, some sandboxes). Confirm whether the notice should instead say this is limited availability. Remove the notice and the preview highlighting when the feature is GA. -->

<div class="preview">Le informazioni evidenziate in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti.</div>


Una mansione rappresenta una capacità funzionale o un insieme di competenze che un utente potrebbe colmare. In questo articolo vengono descritti i vari utilizzi delle mansioni in [!DNL Adobe Workfront].

Per ulteriori informazioni sulla gestione delle mansioni, consulta i seguenti articoli:

* [Creare e gestire le mansioni](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md)
* [Eliminare le mansioni](../../../administration-and-setup/set-up-workfront/organizational-setup/delete-job-roles.md)
* [Disattivare le mansioni](../../../administration-and-setup/set-up-workfront/organizational-setup/deactivate-job-roles.md)

È possibile utilizzare le mansioni per i seguenti scopi:

* È possibile associare un utente alle mansioni per indicare le abilità che è in grado di eseguire. È possibile associare un utente a più ruoli. Per informazioni, vedere [Aggiungere utenti](../../../administration-and-setup/add-users/create-and-manage-users/add-users.md) e [Modificare il profilo di un utente](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md).
<!-- becky check me: Added the next bullet to point to date effective job roles. Confirm the wording and placement. -->

* <span class="preview">È possibile assegnare a un utente ruoli diversi per periodi di tempo diversi. Workfront utilizza quindi la mansione valida alla data del lavoro per il calcolo dei costi e dei ricavi. Per informazioni, vedere [Modifica profilo utente](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md).</span>
* È necessario associare gli utenti alle mansioni quando si utilizzano gli strumenti di gestione delle risorse [!DNL Workfront]. In alcuni casi si tratta di un prerequisito per la gestione delle risorse in [!DNL Workfront]. Per informazioni, vedere [Introduzione a Gestione risorse](../../../resource-mgmt/resource-mgmt-overview/get-started-resource-management.md).
* È possibile aggiungere mansioni ai gruppi di risorse. Tutti gli utenti associati ai ruoli aggiunti diventano parte del pool di risorse. Per informazioni, vedere [Creare i pool di risorse](../../../resource-mgmt/resource-planning/resource-pools/create-resource-pools.md)
* È possibile utilizzare i ruoli come segnaposto per assegnarli agli elementi di lavoro quando non si sa ancora chi potrebbe essere in grado di completare il lavoro.

  Ad esempio, si consiglia di associare le attività ai ruoli durante la creazione dei modelli, quando non è ancora chiaro quale utente potrebbe essere successivamente assegnato al lavoro effettivo. Per ulteriori informazioni, consulta:

  * [Creare un modello di progetto](../../../manage-work/projects/create-and-manage-templates/create-template.md)
  * [Assegnare attività](../../../manage-work/tasks/assign-tasks/assign-tasks.md)
  * [Assegnare problemi](../../../manage-work/issues/manage-issues/assign-issues.md)

* È possibile associare le mansioni ai processi di approvazione di progetti, attività o problemi e qualsiasi utente in grado di svolgere la mansione può prendere una decisione in merito all’approvazione. Per ulteriori informazioni, vedere [Creare un processo di approvazione per gli elementi di lavoro](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md).
* È possibile condividere i seguenti oggetti con i ruoli:

  * Progetti
  * Tasks
  * Problemi
  * Portfolio
  * Programmi
  * Modelli
  * Attività modello
  * Rapporti
  * Dashboard

    Per informazioni sulla condivisione degli oggetti, vedere [Panoramica sulle autorizzazioni di condivisione per gli oggetti](../../../workfront-basics/grant-and-request-access-to-objects/sharing-permissions-on-objects-overview.md).

* È possibile associare i ruoli alle regole di instradamento durante la creazione delle code di richieste. Per informazioni, vedere [Creare regole di routing](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md).
* È possibile assegnare modelli di layout alle mansioni. Chiunque abbia la mansione assegnata come proprio Ruolo principale può visualizzare [!DNL Workfront] in base al modello di layout assegnato.

  >[!NOTE]
  >
  >Se agli utenti viene assegnato un modello di layout al profilo utente, tale modello ha la precedenza su quello assegnato alla mansione principale. Per ulteriori informazioni, vedere [Assegnare gli utenti a un modello di layout](../../../administration-and-setup/customize-workfront/use-layout-templates/assign-users-to-layout-template.md).

* È possibile assegnare mansioni a piani e iniziative per gestire la disponibilità delle risorse quando si utilizza [!DNL Adobe Workfront Scenario Planner]. È necessaria una licenza aggiuntiva per [!DNL Scenario Planner]. Per ulteriori informazioni, vedere [Introduzione a  [!DNL Scenario Planner]](../../../scenario-planner/get-started-with-scenario-planning.md).

