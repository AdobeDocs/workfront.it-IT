---
product-area: documents
navigation-topic: approvals
title: Aggiornare gli scenari di Workfront Fusion per la revisione e l’approvazione unificate
description: Inventariare, classificare e correggere scenari Workfront Fusion basati su versioni precedenti di Workfront Proofing man mano che la tua organizzazione adotta l’archiviazione cloud Adobe e la revisione e l’approvazione unificate.
author: Courtney
feature: Work Management, Digital Content and Documents
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 090bfa3ad1685d5f760abd7ddb0763290a4e9304
workflow-type: tm+mt
source-wordcount: '855'
ht-degree: 0%
---
# Aggiornare gli scenari di Workfront Fusion per la revisione e l’approvazione unificate

Quando l’organizzazione passa all’archiviazione cloud di Adobe, alcuni scenari Workfront Fusion richiedono aggiornamenti per funzionare con progetti che utilizzano l’archiviazione cloud di Adobe. Gli scenari che utilizzano Workfront Proof, creano progetti o utilizzano documenti sono quelli che con maggiore probabilità saranno interessati. Gli scenari che funzionano solo con progetti su sistemi di storage Workfront legacy continuano a funzionare come fanno oggi.

L’abilità di valutazione della migrazione di Fusion legge gli scenari attraverso il server Adobe Workfront Fusion MCP e indica quali modifiche sono necessarie e cosa fare successivamente. Lo utilizzi in una piattaforma di intelligenza artificiale supportata, ad esempio Claude, ChatGPT o Copilot.

Esegui la valutazione prima che l’amministratore di Workfront attivi l’archiviazione cloud Adobe per i gruppi di cui utilizzi i progetti secondo gli scenari. Questo ti dà il tempo di aggiornare prima gli scenari interessati.

Per un riepilogo delle modifiche apportate al passaggio dell&#39;organizzazione all&#39;archiviazione cloud Adobe, vedere [Passare a Workfront nell&#39;archiviazione cloud Adobe](/help/quicksilver/review-and-approve-work/workfront-storage.md).

## Prerequisiti

Prima di poter utilizzare l’abilità, devi:

* Connetti Fusion alla piattaforma di intelligenza artificiale utilizzando il server MCP di Adobe Workfront Fusion. Per informazioni, vedere [Configurare il server MCP di Adobe Workfront Fusion](https://experienceleague.adobe.com/it/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server) nella documentazione di Workfront Fusion.
* Disporre di una licenza Adobe Workfront Fusion attiva e accedere all’organizzazione Fusion che si desidera esaminare.
* Avere un ruolo utente e ruoli team di Fusion che concedano l’accesso agli scenari da rivedere.
* Hanno accesso a una piattaforma di intelligenza artificiale compatibile con MCP che supporta competenze come Claude, ChatGPT o Copilot.

>[!IMPORTANT]
>
>L’abilità legge solo i tuoi scenari. Non le crea, non le esegue, non le aggiorna e non le elimina.


## Installare l’abilità

Installa l’abilità una volta nella piattaforma di intelligenza artificiale, quindi avvia una nuova conversazione per utilizzarla.

* **Claude**: carica il file delle abilità in Personalizza > Abilità. Per ulteriori informazioni, consulta [Utilizzare le abilità in Claude](https://support.claude.com/en/articles/12512180-use-skills) nella documentazione di Claude.
* **ChatGPT**: carica l&#39;abilità in Plug-in > Abilità. Per ulteriori informazioni, consulta [Abilità in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) nella documentazione di ChatGPT.
* **Copilot**: aggiungi l&#39;abilità all&#39;agente o all&#39;area di lavoro Copilot. Per ulteriori informazioni, consulta i seguenti articoli:
  * [Aggiungi abilità esistenti al tuo agente](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing) nella documentazione di Microsoft Copilot Studio
  * [Aggiunta delle abilità agente per GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) nella documentazione GitHub Copilot

Per confermare che l’abilità è installata, chiedi all’agente di elencare le abilità disponibili.

## Cosa puoi fare con l’abilità

Dopo aver installato l’abilità, chiedi all’agente di rivedere gli scenari in linguaggio naturale. Puoi utilizzare l’abilità per:

* **Rivedi un singolo scenario.** Scopri se uno scenario è interessato, perché e come correggerlo. È consigliabile iniziare con uno scenario.
* **Controlla tutti gli scenari.** Ottieni un riepilogo che raggruppa gli scenari in base alla quantità di attenzione necessaria, in modo da poter pianificare il lavoro.
* **Trova scenari che utilizzano Workfront Proof.** Questi scenari sono quelli che probabilmente hanno bisogno di una ricostruzione.
* **Cancella i passaggi successivi.** Per ogni scenario interessato, l’abilità spiega se aggiornarlo, ricrearlo o sostituirlo con una funzione nativa come i modelli di approvazione.
* **Controllare i nuovi scenari durante la generazione.** Esamina gli scenari creati in futuro per assicurarti che funzionino con l’archiviazione cloud Adobe e la revisione e l’approvazione unificate.

### Esempi di prompt

* *Utilizza l&#39;abilità di valutazione della migrazione di Fusion per esaminare i miei scenari attivi e indicarmi quali modifiche sono necessarie prima di passare all&#39;archiviazione cloud di Adobe.*
* *Quali scenari utilizzano Workfront Proof?*
* *Di cosa ha bisogno questo scenario prima che possa funzionare con i progetti di archiviazione cloud Adobe?*

Se si dispone dell&#39;accesso a più organizzazioni di Fusion, è possibile cambiare organizzazione durante la conversazione. Chiedi all&#39;agente di elencare le tue organizzazioni, quindi chiedigli di passare a quella che desideri rivedere. Ad esempio: _Passa all&#39;organizzazione Marketing Operations_.

Quando ricrei uno scenario, è consigliabile utilizzare il connettore Adobe Workfront Unified Review and Approvals. Per ulteriori informazioni, vedere [Moduli di revisione e approvazione unificate di Adobe Workfront](https://experienceleague.adobe.com/it/docs/workfront-fusion/using/references/apps-and-their-modules/adobe-connectors/workfront-review-and-approvals-modules) nella documentazione di Workfront Fusion.

>[!NOTE]
>
>A volte l’abilità non può determinare i passaggi successivi di uno scenario. In questo caso, contatta l’Assistenza clienti Workfront. Informali di aver utilizzato l’abilità di valutazione della migrazione di Fusion e includi i risultati dell’abilità per tale scenario.

## Scarica l’abilità

[Scarica le competenze per la valutazione della migrazione di Fusion](assets/fusion-acs-ura-migration.zip)

## Articoli correlati

* [Configurare il server Adobe Workfront Fusion MCP](https://experienceleague.adobe.com/it/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server)
* [Passare a Workfront sull’archiviazione cloud Adobe](/help/quicksilver/review-and-approve-work/workfront-storage.md)
* [Panoramica sulla revisione e sull’approvazione unificata](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/document-approvals-overview.md)
* [Introduzione a revisione e approvazione unificate](/help/quicksilver/review-and-approve-work/get-started-with-unified-approvals.md)
