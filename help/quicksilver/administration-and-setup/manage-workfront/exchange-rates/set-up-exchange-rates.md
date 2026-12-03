---
user-type: administrator
product-area: system-administration;setup
navigation-topic: exchange-rates
title: Impostare i tassi di cambio
description: I tassi di cambio influiscono su tutti gli elementi finanziari di Workfront. La valuta di base è la valuta predefinita per tutti i progetti nel sistema.
feature: System Setup and Administration
role: Admin
author: Lisa
exl-id: 149c08de-fd3a-465a-afd1-0b53012d30d8
TQID: 'https://experienceleague.adobe.com/7D54XR0cFqGEbzYzRh9dWHVEKj0xZLR-GYLIe5-0NMo'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 6160084b5c3bafd50c86fe70b40bc02b184b0553
workflow-type: tm+mt
source-wordcount: '1085'
ht-degree: 4%
---
# Impostare i tassi di cambio

{{preview-fast-release-general}}

<!--
<p data-mc-conditions="QuicksilverOrClassic.Draft mode">*** DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS. **</p>
-->


In qualità di amministratore di Adobe Workfront, puoi impostare i tassi di cambio in Workfront. Ciò include quanto segue:

* Impostazione della valuta predefinita per il sistema Workfront
* Aggiornamento dei tassi di cambio in Workfront per far corrispondere i tassi di cambio correnti
* La configurazione dei tassi di cambio per più valute (consentendo agli utenti di scegliere una valuta predefinita per i singoli progetti)

I tassi di cambio influiscono su tutti gli elementi finanziari di Workfront. La valuta di base è la valuta predefinita per tutti i progetti e i report nel sistema, a meno che non venga sostituita per un determinato progetto o mansione. La valuta di base o predefinita corrente è indicata dall&#39;icona ![icona valuta predefinita](assets/default-icon.png) nell&#39;elenco. È inoltre possibile scegliere di visualizzare le informazioni finanziarie in valute disponibili nel sistema diverse dalla valuta di base o da quella del progetto quando vengono visualizzate in un report o in un elenco. Per ulteriori informazioni, vedere [Creare report di dati finanziari con tassi di cambio univoci](../../../reports-and-dashboards/reports/creating-and-managing-reports/create-financial-data-reports-unique-exchange-rates.md).

Per ulteriori informazioni sull’override della valuta di base in Workfront per progetti e ruoli, vedi i seguenti articoli:

* [Cambia la valuta del progetto](../../../manage-work/projects/project-finances/change-project-currency.md)
* [Creare e gestire le mansioni](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md)

La modalità di impostazione dei tassi di cambio influisce sulla possibilità degli utenti di modificare i tassi di cambio per un determinato progetto.

>[!IMPORTANT]
>
>I tassi di cambio in Workfront non sono dinamici; il valore impostato deve essere aggiornato quando si verificano modifiche nei tassi di cambio.

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Pacchetto Adobe Workfront</td> 
   <td><p>Per impostare i tassi di cambio: qualsiasi pacchetto Workfront o Workflow</p>
       <p>Per applicare le date di validità ai tassi di cambio: pacchetto Workflow Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>Licenza di Adobe Workfront</td> 
   <td><p>Standard</p>
       <p>Piano</p></td>
  </tr> 
  <tr> 
   <td>Configurazioni del livello di accesso</td> 
   <td>Amministratore di sistema</td> 
  </tr> 
 </tbody> 
</table>

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Impostare i tassi di cambio

{{step-1-to-setup}}

1. Fai clic su **Preferenze progetto** > **Tassi di cambio**.
1. Fare clic su **Aggiungi valuta**.
1. Nella casella **Aggiungi valuta**, iniziare a digitare il nome della valuta, quindi fare clic su di essa quando viene visualizzata nell&#39;elenco a discesa.
1. Nel campo **Tasso di cambio** immettere il tasso per la valuta selezionata, confrontato con la valuta impostata come valuta di base nel sistema.
1. Fai clic su **Aggiungi** per aggiungere la nuova valuta e il relativo tasso di cambio.
1. (Facoltativo) Per modificare la valuta di base (predefinita), effettuare una delle seguenti operazioni:

   * Select la casella di controllo accanto al nome della valuta e seleziona **Imposta come predefinito** nella barra delle azioni nella parte inferiore dello schermo.
   * Passa il puntatore del mouse sul nome della valuta e fai clic sul menu **Altro** visualizzato. Quindi, selezionare **Rendi predefinito**.

     La nuova valuta predefinita viene aggiornata con l&#39;icona ![icona valuta predefinita](assets/default-icon.png).

     >[!NOTE]
     >
     >La valuta predefinita viene sempre visualizzata per prima nell&#39;elenco, indipendentemente dall&#39;ordinamento dell&#39;elenco.

1. <span class="preview">(Facoltativo) Per disattivare una valuta da utilizzare nei tassi di cambio, selezionare la casella di controllo accanto al nome della valuta, selezionare **Disattiva** nella barra delle azioni nella parte inferiore dello schermo e fare clic su **Disattiva** nella casella di conferma. Impossibile disattivare la valuta predefinita.</span>

   <span class="preview">La disattivazione di una valuta invece di eliminarla ti consente di riattivarla in un secondo momento. Le valute disattivate non vengono visualizzate negli elenchi e non è possibile impostare una valuta disattivata come valuta predefinita in un progetto. Se un progetto è impostato con la valuta e il tasso di cambio prima della disattivazione, la valuta rimane nel progetto.</span>

   <span class="preview">Una valuta disattivata mostra la casella **Attivo** deselezionata. Per riattivare la valuta, seleziona la casella di controllo accanto al nome della valuta, seleziona **Attiva** nella barra delle azioni nella parte inferiore dello schermo, quindi fai clic su **Attiva** nella casella di conferma.</span>

1. (Facoltativo) Per eliminare una valuta, seleziona la casella di controllo accanto al nome della valuta, seleziona **Elimina** nella barra delle azioni nella parte inferiore dello schermo, quindi fai clic su **Elimina** nella casella di conferma. Impossibile eliminare la valuta predefinita.

## Impostare le date di validità sui tassi di cambio di una divisa

Le date di validità dei tassi di cambio di una valuta sono configurate in modo che un valore di tasso termini in una data specifica e inizi un altro tasso. Il tasso di cambio per la data corretta viene quindi utilizzato nei calcoli finanziari.

>[!NOTE]
>
>La configurazione dei tassi di cambio validi per data definisce il tasso di cambio di sistema applicabile per una data specifica. Ciò non significa che tutti i calcoli finanziari del progetto utilizzino un tasso di cambio diverso per ogni giorno.
>
>Quando l&#39;impostazione **Usa tassi di cambio validi per data dall&#39;impostazione di sistema** è attivata per un progetto, i costi e i ricavi pianificati utilizzano il tasso di cambio di sistema valido per la **data tasso di cambio** del progetto. Non utilizzano automaticamente il tasso effettivo per ogni giorno di lavoro pianificato.
>
>Per informazioni sull&#39;impostazione di un progetto per l&#39;utilizzo dei tassi di cambio validi a livello di sistema, vedere [Modifica progetti](/help/quicksilver/manage-work/projects/manage-projects/edit-projects.md#finance).

{{step-1-to-setup}}

1. Fai clic su **Preferenze progetto** > **Tassi di cambio**.
1. Select una valuta nell&#39;elenco e fare clic su **Gestisci date** sulla barra delle azioni.
1. Nella finestra di dialogo **(nome valuta) data tassi effettivi**, scegli una **data di fine** per il tasso di cambio corrente.

   Oppure

   Scegli una **Data inizio** per il nuovo tasso di cambio.

   Il primo tasso di cambio non avrà una data di inizio e l&#39;ultimo tasso non avrà una data di fine. Alcune date vengono aggiunte automaticamente. Ad esempio, se il primo tasso non ha una data di fine e si aggiunge un tasso di cambio con una data di inizio del 1° dicembre 2025, al primo tasso viene aggiunta una data di fine del 30 novembre 2025, in modo che non esistano spazi vuoti.

   ![Finestra di dialogo Tassi di cambio effettivi data](assets/euro-date-effective-rates.png)

1. Digitare il nuovo valore **Tasso di cambio**.
1. (Facoltativo) Fare clic su **Aggiungi tasso effettivo data** per aggiungere altri tassi di cambio con date effettive per questa valuta.
1. Fai clic su **Salva**.

## Consenti agli utenti di modificare la valuta predefinita per un progetto

Gli utenti possono modificare la valuta predefinita per un progetto quando sono soddisfatte le seguenti condizioni:

* L&#39;utente dispone di una licenza Standard o Plan con accesso amministrativo ai tassi di cambio.

  Per ulteriori informazioni, vedere [Concedere agli utenti l&#39;accesso amministrativo ad alcune aree](../../../administration-and-setup/add-users/configure-and-grant-access/grant-users-admin-access-certain-areas.md).

* Nel sistema Workfront è abilitata più di una valuta.

Per informazioni su come gli utenti possono modificare la valuta predefinita in un determinato progetto, vedere [Modificare la valuta del progetto](../../../manage-work/projects/project-finances/change-project-currency.md).

## Consenti agli utenti di modificare la valuta predefinita per una mansione

Gli utenti possono modificare la valuta per una mansione quando sono soddisfatte le seguenti condizioni:

* L’utente dispone di una licenza Standard o Full con accesso amministrativo ai Ruoli.

  Per ulteriori informazioni, vedere [Concedere agli utenti l&#39;accesso amministrativo ad alcune aree](../../../administration-and-setup/add-users/configure-and-grant-access/grant-users-admin-access-certain-areas.md).

* Nel sistema Workfront è abilitata più di una valuta.

Per informazioni su come gli utenti possono modificare la valuta predefinita per una determinata mansione, vedere [Creare e gestire le mansioni](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md).



