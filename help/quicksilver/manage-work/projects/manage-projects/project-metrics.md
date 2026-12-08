---
content-type: overview;how-to-procedural
product-area: projects
keywords: analisi,metriche,progetto,attività,assegnatario,completo,stato,scaduto,in arrivo
navigation-topic: manage-projects
title: Comprendere le metriche del progetto
description: Le metriche del progetto forniscono una visualizzazione di ciò che accade in un progetto, consentendo di valutare rapidamente le esigenze e lo stato di un progetto. Scopri come interpretare l’area Metriche nel pannello a sinistra di un progetto.
author: Alina
feature: Work Management
exl-id: 54c2a59d-9f6b-4126-9526-5169aeda8517
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/ebZ7z4dnpQUN0i0zbEuyqx0tZBbDfTJWgqw743E2a2U
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: be65ef36-43e4-48e1-a062-caa3778e15be
    internal-label: Agile
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc4a98977aa187128daed5091bce6982d5978c32
workflow-type: tm+mt
source-wordcount: '1248'
ht-degree: 3%
---
# Comprendere la metriche del progetto

Le metriche di progetto forniscono una visualizzazione generale in formato grafico delle prestazioni di un progetto.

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
   <td> <p>Chiaro o superiore</p>
   <p>Revisione o successiva</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurazioni del livello di accesso</td> 
   <td> <p>Accesso ai progetti in visualizzazione</p>  </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Autorizzazioni sugli oggetti</td> 
   <td> <p>Visualizzare le autorizzazioni per un progetto</p> </td> 
  </tr> 
 </tbody> 
</table>

*Per ulteriori informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Workfront plan</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Workfront license*</td> 
   <td> <p>New: Light or higher </p>
   <p>Current: Review or higher </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configuration</td> 
   <td> <p>View access to Projects</p>  </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>View permissions to a project</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## Prerequisiti

Per accedere all’area Metriche dal pannello a sinistra di un progetto, devi:

* Abilitare l’opzione Metriche del pannello sinistro nell’area Progetti del modello di layout.

  Per informazioni su come un amministratore di Workfront o un amministratore di gruppi può personalizzare il pannello sinistro con un modello di layout, vedere [Personalizzare il pannello sinistro utilizzando un modello di layout](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-left-panel.md).

## Panoramica dell’area Metriche del progetto

Le metriche del progetto forniscono una visualizzazione di ciò che accade in un progetto, consentendo di valutare rapidamente le esigenze e lo stato di un progetto.

![Metriche progetto](assets/project-metrics-full-screen-350x238.png)

Nell’area Metriche puoi vedere lo stato complessivo di un progetto e:

* Dove il lavoro è attivo o bloccato
* A chi sono assegnati elementi di lavoro aperti
* Dettagli sulle attività o sui problemi scaduti o prossimi alla Data di completamento pianificata

Attività completate, incomplete e scadute, il grafico a barre delle attività, il grafico ad anello, il grafico a barre assegnatario e gli elenchi vengono aperti quando si fa clic su di essi.

<!--old: You can also drill in to each chart to look more closely at tasks or issues in a specific category.-->

Per ulteriori informazioni su come esaminare queste attività o questi problemi, consulta [Visualizza dettagli metriche](#view-metrics-details).

<!--
this was deprecated: 
>[!TIP]
>
>To see metrics at a higher level for a group of projects within a program, portfolio, etc., navigate to the Enhanced analytics area.  
>To learn more about Enhanced analytics, see [Enhanced analytics overview](../../../enhanced-analytics/enhanced-analytics-overview.md).
-->

## KPI progetto

Gli indicatori di prestazioni chiave (KPI, Key Performance Indicators) vengono visualizzati nella parte superiore dell’area Metriche.

![Metriche progetto](assets/project-metrics-kpis-350x52.png)

Questi KPI sono suddivisi nelle seguenti categorie:

| Categorie KPI | Definizione |
|---|---|
| Attività completate | **Attività completate** mostra il numero di attività in stato Completato. Questo numero include anche le attività con uno stato personalizzato che equivale a Completato. |
| Attività non completate | **Attività non completate** mostra il numero di attività che non sono in stato Completato o Chiuso o che sono in stato Completato. |
| Attività in ritardo | **Attività scadute** mostra il numero di attività che hanno superato la data di completamento pianificata e che non sono in stato Completato o Chiuso o che sono in uno stato che equivale a Completato o Chiuso. |
| Attività totali | **Attività totali** mostra il numero di attività nel progetto che non hanno sottoattività. Le attività padre non vengono conteggiate. <!--old: shows the total number of tasks in the project--> |

>[!TIP]
>
>Per visualizzare un elenco di elementi di lavoro per un indicatore KPI specifico, fare clic su di esso. Nell&#39;elenco è possibile fare clic su un elemento di lavoro specifico per visualizzare ulteriori dettagli in una nuova scheda.\
>![Attività completate](assets/completed-tasks-dialog-350x75.png)\
>Per ulteriori informazioni, vedere [Visualizza dettagli metriche](#view-metrics-details).

## Grafico a barre attività o problemi

Nel grafico a barre visualizzato sotto i KPI del progetto è possibile esaminare lo stato o la priorità degli elementi di lavoro del progetto. La visualizzazione delle attività è selezionata per impostazione predefinita.

Quando lo stato è selezionato in questo grafico, è possibile visualizzare tutti gli stati delle attività o dei problemi di un progetto. Ogni stato è raggruppato in una barra nel grafico. In questo grafico vengono visualizzati tutti gli stati di sistema predefiniti e gli stati personalizzati.

![Problema attività per stato](assets/project-metrics-task-issue-by-status-350x120.png)

Quando la priorità è selezionata in questo grafico, puoi visualizzare tutte le priorità delle attività o dei problemi di un progetto.

![Attività e problemi per priorità](assets/project-metrics-task-issue-by-priority-350x121.png)

>[!TIP]
>
>Per visualizzare un elenco di elementi di lavoro con uno stato o una priorità specifica, fare clic su una barra nel grafico. Nell&#39;elenco è possibile fare clic su un elemento di lavoro specifico per visualizzare ulteriori dettagli in una nuova scheda.\
>![Casella attività completate](assets/completed-tasks-dialog-350x75.png)\
>Per ulteriori informazioni, vedere [Visualizza dettagli metriche](#view-metrics-details).

## Grafico ad anello

Il grafico ad anello sotto i KPI del progetto consente di esaminare il rapporto tra elementi di lavoro completati e elementi di lavoro incompleti in un progetto.

![Attività o problemi per stato completato](assets/tasks-issues-by-complete-status-350x250.png)

Nel menu a discesa sopra il grafico, è possibile selezionare i seguenti oggetti:

| Oggetto | Descrizione |
|---|---|
| Tutte le attività | Se si seleziona **attività**, verranno visualizzate le attività del progetto che non hanno sottoattività <!--old: shows you the total number of tasks in the project--> e il rapporto tra le attività completate e quelle incomplete. Le attività padre non vengono conteggiate. |
| Tutti i problemi | Selezionando **problemi** puoi vedere il numero totale di problemi nel progetto e il rapporto tra problemi completati e incompleti. |

>[!TIP]
>
>Per visualizzare un elenco degli elementi di lavoro completati o incompleti, fare clic su tale sezione nel grafico ad anello. Nell&#39;elenco è possibile fare clic su un elemento di lavoro specifico per visualizzare ulteriori dettagli in una nuova scheda.\
>![Casella attività completate](assets/completed-tasks-dialog-350x75.png)\
>Per ulteriori informazioni, vedere [Visualizza dettagli metriche](#view-metrics-details).

## Grafico a barre assegnatario

Il grafico a barre assegnatario mostra il numero di attività assegnate a ogni persona nel progetto. Questo numero varia in base alla categoria selezionata dal menu a discesa.

![Attività e problemi per assegnatario](assets/tasks-issues-by-assignee-350x104.png)

È possibile scegliere di esaminare le assegnazioni di attività per un progetto nelle seguenti categorie:

| Completato | Selezionando **Completa** viene visualizzato il numero di attività assegnate a ogni utente che sono state completate. |
|---|---|
| Incompleto | Selezionando **Incompleto** viene visualizzato il numero di attività assegnate a ogni utente che non sono ancora state completate. |
| In arrivo | Selezionando **In arrivo** viene visualizzato il numero di attività assegnate a ogni utente che non hanno ancora raggiunto la data di inizio pianificata. |
| In ritardo | Selezionando **Scaduto** viene visualizzato il numero di attività assegnate a ogni utente che sono passate oltre la data di completamento pianificata e non sono ancora state completate. |

>[!TIP]
>
>Per visualizzare un elenco degli elementi di lavoro della categoria selezionata assegnati a un utente specifico, fare clic sulla barra accanto al nome dell&#39;utente nel grafico. Nell&#39;elenco è possibile fare clic su un elemento di lavoro specifico per visualizzare ulteriori dettagli in una nuova scheda.\
>![Casella attività completate](assets/completed-tasks-dialog-350x75.png)\
>Per ulteriori informazioni, vedere [Visualizza dettagli metriche](#view-metrics-details).

## Visualizzare i dettagli delle metriche {#view-metrics-details}

È possibile interagire con i grafici nell&#39;area Metriche per esaminare i diversi aspetti di un grafico oppure esaminare più da vicino le attività e i problemi relativi a un grafico.

1. Vai al progetto per il quale vuoi visualizzare le metriche.
1. Nel pannello a sinistra, fai clic su **Metriche**.\
   Per impostazione predefinita, i grafici nell’area Metriche visualizzano le informazioni relative alle attività.\
   ![Sezione metriche](assets/metrics-section-350x298.png)

1. (Condizionale) Se in un grafico viene visualizzata una freccia a discesa, fare clic sull&#39;icona **Freccia a discesa** ![Freccia a discesa](assets/dropdown-arrow.png) nel grafico e selezionare l&#39;opzione desiderata dal menu.\
   Per informazioni sulle opzioni visualizzate nei menu di ciascun grafico, vedere la sezione corrispondente precedente.

1. (Facoltativo) Per esaminare più da vicino le attività o i problemi relativi a qualsiasi metrica della pagina, effettua le seguenti operazioni:

   1. Fare clic sull&#39;elemento, ad esempio le attività assegnate a un utente specifico, i problemi con priorità alta o tutte le attività scadute, per il quale si desidera visualizzare i dettagli.

      Viene visualizzato un elenco di attività o problemi.

      ![Casella attività completate](assets/completed-tasks-dialog-350x75.png)

   1. Utilizza le frecce nella parte inferiore dell’elenco per individuare l’attività o il problema che desideri esaminare.

      Oppure

      Select un numero specifico per visualizzare le attività o i problemi relativi a una pagina specifica.

      ![Paginazione](assets/pagination-300x152.png)

   1. Select un&#39;attività o un problema per visualizzare ulteriori dettagli.

      L’attività o il problema viene aperto in una nuova scheda.

1. (Facoltativo) Per esportare il dashboard delle metriche del progetto in un file con estensione png, fai clic sull&#39;icona **Esporta** ![Icona Esporta](assets/export.png), quindi seleziona **Esporta come PNG** dal menu a discesa.

   >[!TIP]
   >
   >Quando esportate la dashboard, il file esportato include solo ciò che viene visualizzato nella finestra della vista. Per includere alcuni elementi nel file esportato, potrebbe essere necessario scorrere la pagina verso l&#39;alto o verso il basso oppure regolare le impostazioni di zoom del browser.
