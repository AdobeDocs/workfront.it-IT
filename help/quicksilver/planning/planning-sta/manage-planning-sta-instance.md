---
title: Gestione dell'istanza di Adobe Workfront Planning as a Standalone
description: Questo articolo descrive come gestire le preferenze e le informazioni del cliente per Adobe Workfront Planning quando l'organizzazione ha acquistato è come prodotto standalone.
author: Alina
feature: Workfront Planning
recommendations: noDisplay, noCatalog
role: User, Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 794654629c4ae17208182ce05ff7a1211bf9ec64
workflow-type: tm+mt
source-wordcount: '731'
ht-degree: 2%
---

# Gestione dell&#39;istanza di Adobe Workfront Planning come prodotto standalone

<!--

Add to this article the  "Administrator experience" section in this document, after Lilit proof it: https://adobe-my.sharepoint.com/:w:/r/personal/alinaw_adobe_com/_layouts/15/Doc.aspx?sourcedoc=%7B0EC828A2-7D86-42B5-B262-C79017BCF02A%7D&file=Without%20pricing_WFP_Standalone_Documentation.docx&action=default&mobileredirect=true

-->

>[!IMPORTANT]
>
>Le informazioni contenute in questo articolo si riferiscono ad Adobe Workfront Planning, se acquistato come prodotto standalone. Fare riferimento a questo articolo quando la società ha acquistato un pacchetto solo Adobe Workfront Planning e non ha acquistato un pacchetto flusso di lavoro Workfront.
>
>Per informazioni su Adobe Workfront Planning acquistato insieme a un pacchetto Workfront, vedere [Introduzione ad Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).

<span class="preview">Le informazioni evidenziate in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti. Dopo il rilascio in anteprima, le stesse funzioni sono disponibili mensilmente nell’ambiente di produzione per i clienti che hanno abilitato i rilasci rapidi. </span>

<span class="preview">Per informazioni sulle versioni rapide, vedere [Abilitare o disabilitare le versioni rapide per l&#39;organizzazione](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

In qualità di amministratore di Workfront Planning, puoi gestire l’istanza di Adobe Workfront Planning.

Oltre ad accedere come altri utenti, è possibile configurare le seguenti impostazioni per Workfront Planning:

* [Trimestri personalizzati o <span class="preview">Date ed eventi</span>](#configure-dates-and-events)

<!--
<div class="preview">

* Access Levels

</div>
-->

* [Info Cliente](#configure-customer-info)
* [Preferenze](#configure-your-systems-preferences)
* Team

  Per informazioni, vedere [Gestione dei team in Adobe Workfront Planning come prodotto autonomo](/help/quicksilver/planning/planning-sta/manage-teams-in-planning-sta.md).
* Utenti

  Per informazioni, vedere [Gestire gli utenti in Adobe Workfront Planning come prodotto autonomo](/help/quicksilver/planning/planning-sta/manage-users-in-planning-sta.md).

La configurazione di Workfront Planning come prodotto standalone è simile alla configurazione di alcune impostazioni in Adobe Workfront. Tuttavia, le informazioni disponibili in Workfront Planning sono limitate.

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità in questo articolo. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr>   
<tr> 
   <td role="rowheader"><p>Pacchetto Adobe Workfront Planning</p></td> 
   <td> 
<p>Qualsiasi pacchetto Workfront Planning come pacchetto autonomo</p>

</td> </tr>
  <tr> 
   <td role="rowheader"><p>Licenza di Adobe Workfront</p></td> 
   <td><p>Amministratore pianificazione</p>
   </td> 
  </tr>

</tbody> 
</table>

Per ulteriori informazioni sull&#39;accesso necessario per Workfront come pacchetto autonomo, vedere [Accesso necessario per Adobe Workfront Planning come prodotto autonomo](/help/quicksilver/planning/planning-sta/access-needed-for-planning-sta.md).
+++    

## Accedere come un altro utente

In qualità di amministratore di Planning, è possibile accedere come altro utente per risolvere eventuali problemi. L&#39;accesso come altro utente in Workfront Planning è simile all&#39;accesso come altro utente in Workfront.

Per accedere come altro utente:

1. Accedere come amministratore di sistema in Workfront Planning.
1. Fai clic sull&#39;icona **Main Menu** ![Main Menu](assets/main-menu-shell.png).
1. Fare Clic Su **Accedi Come**.

Per ulteriori informazioni, vedere [Accedere come altro utente](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/log-in-as-another-user.md).


## Configurare date ed eventi

È possibile configurare trimestri personalizzati, settimane personalizzate, <span class="preview"> festività ed eventi personalizzati per il sistema. Diventano quindi disponibili nelle visualizzazioni timeline dei record. </span>

Per configurare trimestri, settimane, festività ed eventi personalizzati:

1. Accedere come amministratore di sistema in Workfront Planning.
1. Fai clic sull&#39;icona **Main Menu** ![Main Menu](assets/main-menu-shell.png).
1. Fai clic su **Date ed eventi**, quindi scegli una delle seguenti opzioni:

   * **Trimestri personalizzati**: è possibile creare trimestri personalizzati se i trimestri dell&#39;organizzazione si basano su criteri specifici diversi dalle date del calendario, ad esempio giorni lavorativi o di acquisto.

     È possibile configurare fino a 100 trimestri per l&#39;istanza di Workfront Planning. È possibile utilizzare questi trimestri personalizzati nella visualizzazione timeline.

     La configurazione dei trimestri personalizzati in Workfront Planning è simile alla configurazione dei trimestri personalizzati in Workfront.

   <div class="preview">

   * **Vacanze regionali**: puoi aggiungere le festività al calendario della tua organizzazione.
   * **Eventi personalizzati**: è possibile aggiungere eventi specifici all&#39;organizzazione che potrebbero influire sulla disponibilità del team.

     Per ulteriori informazioni, vedere [Configurare i trimestri personalizzati per Adobe Workfront Planning](/help/quicksilver/planning/architecture/configure-dates-and-events-for-planning.md).

   </div>

<!--
<div class="preview">

## Access Levels

<span class="preview">As a Planning administrator, you can control what users can see and do in the product. From the Access levels area in Setup, you can create, configure, and assign access levels to users. Planning as a standalone product includes a default Planning Standard license type. Access levels are available to all existing and new Planning customers.</span>

To configure access levels: 

1. Log in as a System administrator in Workfront Planning. 
1. Click the **Main Menu** icon ![Main Menu](assets/main-menu-shell.png).
1. Click **Access Levels**. 

1. Select the access level you want to copy and customize, then click **Copy**.

   Or

   If you are editing an existing access level, select the access level by clicking the box at the left of that access level, then click **Edit**.

1. In the box that displays, update the following to configure the custom access level:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Name</td> 
      <td> <p>Type a name for your access level. </p> <p>If you just copied an access level to create a new one, the default name is Access Level Name (Copy), where Access Level Name is the access level you copied.</p> <p><strong>Tip</strong>: We recommend that you include the original name of the access level in the name of the copy. For example, at ACME company, a copy of the Standard access level might be named ACME Standard.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Description </td> 
      <td>Type a description for the access level. It's helpful to list here what an user with this access level will be able to access.</td> 
     </tr> 
   
    </tbody> 
   </table>

1. Select any of the following: 


   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     
     <tr> 
      <td role="rowheader">View only updates in which they have been included in the conversation</td> 
      <td> Enables users to see only comments where their name or the name of their team has been included. <p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Never allow users to delete comments </td> 
      <td> Prevents users from deleting the comments they make on items.  <p><b>NOTE</b>:</p> <p>No one can delete the comments of other users.</p> </td> 
     </tr> 
     <tr>
      <td role="rowheader">Disable Ideation space</td> 
      <td>
      <p>Select this setting to allow users to access Ideation space.</p> 
      <p>This is selected by default.</p>
      <p>For more information, see <a href="/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md" class="MCXref xref">Get started with Ideation space for Adobe Workfront Planning </a>.</p>
      <p>This is selected by default.</p>
      </td> 
     </tr>
     <tr>
      <td role="rowheader">Disable the CX Coworker panel in Workfront</td> 
      <td>
      <p>Select this setting to allow users to access the Coworker panel.</p> 
      <p>For more information, see <a href="/help/quicksilver/ai-in-workfront/coworker-in-workfront/use-coworker-in-workfront.md" class="MCXref xref">Use CX Enterprise Coworker in Workfront</a>.</p>
      <p><b>NOTE:</b></p>
      <p>Not all customers have access to Coworker.</p>
      </td> 
     </tr>
      
     
    
    </tbody> 
   </table>

  
1. Click **Save**.

   After the access level is created, you can assign it to a user (unless it is a System Administrator access level). 
   
   For more information, see [Edit a user's profile](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md). 
   
   For information about how an Adobe administrator assigns a System Administrator access level to a users, see the section [Create system administrators in Workfront with the Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md#create-system-administrators-in-workfront-with-the-adobe-admin-console). in the article Manage users in the Adobe Admin Console.

</div>

-->

## Configura informazioni cliente

Durante la configurazione del prodotto Adobe Workfront Planning, è possibile gestire i dettagli relativi all&#39;organizzazione nella sezione Informazioni cliente della Configurazione.

La configurazione della sezione Informazioni cliente in Workfront Planning è simile alla configurazione in Workfront.

1. Accedere come amministratore di sistema in Workfront Planning.
1. Fai clic sull&#39;icona **Main Menu** ![Main Menu](assets/main-menu-shell.png).
1. Fai clic su **Sistema**, quindi su **Informazioni cliente**.

   Per ulteriori informazioni, vedere [Configurare le informazioni di base per il sistema](/help/quicksilver/administration-and-setup/get-started-wf-administration/configure-basic-info.md).


## Configurare le preferenze del sistema

In qualità di amministratore di Planning, è possibile configurare le preferenze per il sistema Workfront Planning.

Le modifiche apportate nell&#39;area Preferenze di sistema di Configura hanno effetto su tutti gli utenti del sistema e sulla loro esperienza in Workfront Planning.

È consigliabile configurare le preferenze di sistema durante l&#39;implementazione di Workfront Planning come implementazione autonoma del prodotto e solo occasionalmente rivederle successivamente.

La configurazione delle preferenze di Workfront Planning è simile alla configurazione in Workfront.

1. Accedere come amministratore di sistema in Workfront Planning.
1. Fai clic sull&#39;icona **Main Menu** ![Main Menu](assets/main-menu-shell.png).
1. Fai clic su **Sistema**, quindi su **Preferenze**.

   Per ulteriori informazioni, vedere [Configurare le preferenze di sistema](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md).

