---
title: Miglioramenti di Financial Management per il primo trimestre 2027
description: Miglioramenti di Financial Management per il primo trimestre 2027
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 9a7d78f5d4d248a7335e9ae53e72c42b5eb2a9f0
workflow-type: tm+mt
source-wordcount: '366'
ht-degree: 3%
---

# Miglioramenti di Financial Management per il primo trimestre 2027

Questa pagina descrive i miglioramenti apportati all’ambiente di anteprima con la versione del primo trimestre 2027 di Financial Management. Tali miglioramenti saranno resi disponibili nell’ambiente di produzione come indicato.

Per un elenco di tutte le modifiche disponibili al momento nel ciclo di rilascio del primo trimestre 2027, consulta [Panoramica sulla versione del primo trimestre 2027](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md).

## Data di validità dei ruoli per gli utenti

>[!NOTE]
>
>Anteprima: 3 dicembre 2026
>Versione rapida di produzione: 17 dicembre 2026
>Produzione per tutti: 21 gennaio 2027

Ora puoi assegnare a un utente diversi ruoli per diversi periodi di tempo. Quando si modifica il profilo di un utente, fare clic su **Definisci i ruoli in base alla data**, selezionare il ruolo principale e gli altri ruoli, immettere la percentuale di allocazione per ogni ruolo e selezionare la data in cui i ruoli diventano attivi. È possibile impostare la data di inizio in futuro, visualizzare i ruoli precedenti dell&#39;utente e rimuovere la definizione della data.

Quando vengono calcolate le informazioni finanziarie, Workfront utilizza le mansioni attive alla data del lavoro. Ad esempio, le ore registrate da un utente mentre era un Designer junior vengono calcolate e fatturate al tasso Designer junior, anche dopo che l’utente è stato promosso a Designer senior. Le mansioni valide in base alla data vengono utilizzate nei costi e nei ricavi effettivi, nei costi e ricavi pianificati, nei piani di assegnazione del personale e nel costo orario nella Programmazione delle risorse.

Una tariffa di costo o di fatturazione impostata direttamente sul profilo dell’utente ha comunque la priorità rispetto a una tariffa per mansione.

Per ulteriori informazioni, vedere [Modificare il profilo di un utente](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md) e [Panoramica sulla gerarchia dei ricavi e dei costi](/help/quicksilver/manage-work/projects/project-finances/overview-revenue-cost-hierarchy.md).

<!--

## Apply markup to billable expenses

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now apply markup to billable expenses. When an expense is marked as Billable, the billable amount, based on the calculation strategy you select, is added to the Planned Revenue and Actual Revenue of the project, and the markup is applied when you bill clients.

You can select one of the following calculation strategies:

* Pass-through: The cost is billed to the client with no markup.
* Flat amount: A set amount is billed to the client, regardless of the cost.
* Markup percent: The cost is increased by the specified percent, and the increased amount is billed to the client.
* Markup fixed: The cost is increased by the specified amount, and the increased amount is billed to the client.

Administrators can add expense types, with markup, to a rate card. When the rate card is attached to a project, the expense types and their markup are applied to the project. You can also set the calculation strategy and billing rate on individual project and task expenses, which overrides the markup from the rate card.

For more information, see [Overview of billable expenses, revenue, and markup](/help/quicksilver/manage-work/projects/project-finances/expense-markup-overview.md), [Manage project expenses](/help/quicksilver/manage-work/projects/project-finances/manage-project-expenses.md), and [Manage rate cards](/help/quicksilver/administration-and-setup/manage-enterprise-operations/manage-rate-cards.md).

-->

## Disattiva tassi di cambio

>[!NOTE]
>
>Anteprima: 3 dicembre 2026
>Versione rapida di produzione: 17 dicembre 2026
>Produzione per tutti: 21 gennaio 2027

Gli amministratori di sistema ora possono disattivare le valute dall’elenco dei tassi di cambio.

La disattivazione di una valuta invece di eliminarla ti consente di riattivarla in un secondo momento.

Le valute disattivate non vengono visualizzate come opzioni elenco. Ad esempio, non è possibile impostare una valuta disattivata come valuta predefinita in un progetto. Se un progetto è impostato con tale valuta e tasso di cambio prima della disattivazione, la valuta rimane nel progetto.

Per informazioni, vedere [Impostare i tassi di cambio](/help/quicksilver/administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md).
