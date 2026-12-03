---
title: Imposta autorizzazioni predefinite per i record
description: È possibile impostare le autorizzazioni predefinite per i record quando si modifica il tipo di record o le impostazioni dell'area di lavoro. È possibile assegnare autorizzazioni Aperte o Limitate a tutti i record che verranno aggiunti per un tipo di record.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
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
source-git-commit: 7f8e35111021c1bddf42537607f83b39f6f2c28c
workflow-type: tm+mt
source-wordcount: '973'
ht-degree: 3%
---

# Impostare le autorizzazioni predefinite per i record

<span class="preview">Le informazioni evidenziate in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti. Dopo il rilascio in anteprima, le stesse funzioni sono disponibili mensilmente nell’ambiente di produzione per i clienti che hanno abilitato i rilasci rapidi. </span>\
<span class="preview">Per informazioni sulle versioni rapide, vedere [Abilitare o disabilitare le versioni rapide per l&#39;organizzazione](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}


È possibile impostare le autorizzazioni predefinite per i record quando si modifica il tipo di record o le impostazioni dell&#39;area di lavoro.

È possibile assegnare autorizzazioni Aperte o Limitate a tutti i record che verranno aggiunti per un tipo di record.


## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo. 

<!--
at GA, check that the Workfront plans article linked below has Planning info
-->

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr>

<tr> 
   <td role="rowheader"><p>Pacchetto Adobe Workfront</p></td> 
   <td> 
<p>Qualsiasi Workfront o flusso di lavoro con un pacchetto Planning</p> 
Oppure
<p>Qualsiasi pacchetto di prodotti Workfront Planning come unità autonoma</p> 
 </tr>

<tr> 
   <td role="rowheader"><p>Licenza di Adobe Workfront</p></td> 
   <td><p>Qualsiasi</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licenza Adobe Planning</p></td> 
   <td><p>Qualsiasi</p> 
   <p><b>NOTA</b></p>
   <p>Solo gli utenti con una licenza Planning Standard possono disporre delle autorizzazioni di gestione per i record. Tutte le altre licenze possono disporre solo delle autorizzazioni di visualizzazione e l’opzione Gestisci non è attiva.</p>
  </td> 
  </tr> 
<td role="rowheader"><p>Configurazione del livello di accesso</p></td> 
   <td> <p>È necessario aggiungere sia un flusso di lavoro che un tipo di licenza Planning al livello di accesso quando si dispone sia di un flusso di lavoro che di un pacchetto Planning</p>   
</td>   
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Autorizzazioni sugli oggetti</p></td> 
   <td>  <p>Gestire le autorizzazioni per un’area di lavoro e un tipo di record</p>  
   <p><b>IMPORTANTE</b></p>
   <p>Solo gli utenti con le autorizzazioni di gestione di un'area di lavoro possono condividere un record</p></td> 
  </tr>
</tbody> 
</table>

Per ulteriori informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Considerazioni sull&#39;impostazione delle autorizzazioni di record predefinite

Durante la configurazione delle autorizzazioni dei record predefiniti, considera quanto segue:

* È possibile attivare una sola regola di autorizzazione predefinita per tipo di record alla volta.
* La modifica della regola ha effetto solo sui record creati dopo la modifica. I record esistenti mantengono le autorizzazioni correnti.
* Gli amministratori di sistema e i responsabili del workspace mantengono sempre l&#39;accesso Gestisci a ogni record, indipendentemente dalla regola.
* Una volta creato un record, le relative autorizzazioni possono essere modificate in modo indipendente nella finestra di dialogo di condivisione senza influire sulla regola predefinita.
* Per i tipi di record globali, ogni area di lavoro (principale e secondaria) può configurare la propria regola predefinita e i nuovi record assumono la regola dell&#39;area di lavoro in cui vengono creati.

## Configurare le autorizzazioni dei record predefiniti per un’area di lavoro

>[!IMPORTANT]
>
><span class="preview">Non è più possibile configurare le autorizzazioni dei record predefiniti per un&#39;area di lavoro nell&#39;ambiente di anteprima.</span>


1. Vai a un&#39;area di lavoro > **Altro** menu ![Altro menu](assets/more-menu.png) > **Impostazioni** > **Tipi di record**.

   ![Area impostazioni tipi di record Workspace](assets/workspace-record-types-settings-area.png)

1. (Facoltativo) Fare clic all&#39;interno della cella di un **tipo di record** per modificare i nomi dei tipi di record.

1. Nella colonna **Impostazione predefinita autorizzazione nuovo record** fare clic sulla cella relativa al tipo di record di cui si desidera aggiornare le autorizzazioni.

1. Scegli una tra le opzioni seguenti:

   * **Apri**: tutti i collaboratori dell&#39;area di lavoro possono gestire il record appena creato. Questo è il comportamento predefinito corrente per tutti i tipi di record esistenti e nuovi.
   * **Limitato**: solo il creatore del record e tutti gli utenti aggiunti in modo esplicito possono modificare i record appena creati. Tutti gli altri utenti possono accedere in sola visualizzazione.

1. (Condizionale) Se stai modificando le autorizzazioni predefinite da **Limitato** a **Apri**, fai clic su **Passa a** nella casella **Passa a Apri** per confermare la scelta.
1. (Condizionale) Se hai selezionato **Limitato**, aggiungi ulteriori editor nella colonna **Chi può modificare i record**. Puoi aggiungere utenti, gruppi, team, ruoli o aziende.

   >[!NOTE]
   >
   >* Il creatore di record è sempre incluso e non può essere rimosso.
   >* È possibile selezionare solo le entità che dispongono già delle autorizzazioni Contribute (Contribuisci) o Manage (Gestisci) per il tipo di record.

   Le modifiche vengono salvate automaticamente. Una volta salvata, la regola viene applicata immediatamente e automaticamente a tutti i record creati per quel tipo di record.

## Configurare le autorizzazioni dei record predefiniti per un tipo di record

A seconda dell&#39;ambiente utilizzato per accedere ai record, la configurazione delle autorizzazioni dei record predefiniti per un tipo di record varia.

### Configurare le autorizzazioni dei record predefiniti per un tipo di record in produzione

1. Vai a un tipo di record > **Altro** menu ![Altro menu](assets/more-menu.png) > **Impostazioni** > **Impostazioni record**.

   ![Scheda Impostazioni record nell&#39;area Impostazioni tipo di record](assets/record-settings-tab-in-record-type-settings-area.png)

1. Nel campo **Tipo di autorizzazione record**, fare clic su una delle opzioni seguenti:

   * **Apri**: tutti i collaboratori dell&#39;area di lavoro possono gestire il record appena creato. Questo è il comportamento predefinito corrente per tutti i tipi di record esistenti e nuovi.
   * **Limitato**: solo il creatore del record e tutti gli utenti aggiunti in modo esplicito possono modificare i record appena creati. Tutti gli altri utenti possono accedere in sola visualizzazione.
1. (Condizionale) Se stai modificando le autorizzazioni predefinite da **Limitato** a **Apri**, fai clic su **Passa a** nella casella **Passa a Apri** per confermare la scelta.
1. (Condizionale) Se hai selezionato **Limitato**, aggiungi ulteriori editor nel campo **Chi può modificare i record**. Puoi aggiungere utenti, gruppi, team, ruoli o aziende.

   >[!NOTE]
   >
   >* Il creatore di record è sempre incluso e non può essere rimosso.
   >* È possibile selezionare solo le entità che dispongono già delle autorizzazioni Contribute (Contribuisci) o Manage (Gestisci) per il tipo di record.

   Le modifiche vengono salvate automaticamente. Una volta salvata, la regola viene applicata immediatamente e automaticamente a tutti i record creati per quel tipo di record.


<div class="preview">

### Configurare le autorizzazioni record predefinite per un tipo di record in Anteprima

1. Vai a un tipo di record > **Altro** menu ![Altro menu](assets/more-menu.png) > **Impostazioni** > **Impostazioni record**.

   ![Scheda Impostazioni record nell&#39;area Impostazioni tipo di record](assets/record-settings-tab-in-record-type-settings-area-with-only-invited-drop-down.png)
1. Select **Tutti gli utenti con accesso al tipo di record possono visualizzare** nel menu a discesa delle autorizzazioni per consentire a tutti di visualizzare tutti i record in questo tipo di record.
1. (Facoltativo) Deseleziona l&#39;impostazione **Disattivato** per **Autorizzazioni ereditate** dal tipo di record. Nessun utente erediterà le autorizzazioni dal tipo di record deselezionato.

   I creatori di record dispongono sempre delle autorizzazioni per gestire i propri record.

1. Dal menu a discesa Autorizzazioni, seleziona **Solo gli utenti invitati possono accedere**, quindi aggiungi utenti, gruppi, team, ruoli o aziende nel campo **Persone Select**.
1. Regola le autorizzazioni per ogni entità aggiunta.

   >[!NOTE]
   >
   >Il creatore di record è sempre incluso e non può essere rimosso.

   Le modifiche vengono salvate automaticamente. Una volta salvata, la regola viene applicata immediatamente e automaticamente a tutti i record creati per quel tipo di record.

</div>
