---
title: Creare e utilizzare costanti formula
user-type: administrator
product-area: system-administration
navigation-topic: create-and-manage-custom-forms
description: Le costanti formula sono espressioni riutilizzabili definite a livello globale a cui è possibile fare riferimento nei campi calcolati.
author: Becky
feature: System Setup and Administration, Custom Forms
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: a4641e0761e653ccc6925b4511336386dfadad64
workflow-type: tm+mt
source-wordcount: '716'
ht-degree: 6%
---
# Creare e utilizzare costanti formula

{{preview-fast-release-general}}

<!-- BECKY CHECK ME: Confirm the preview/fast-release tag and release timing. -->

Le costanti di formula sono espressioni riutilizzabili definite a livello globale a cui è possibile fare riferimento nei campi calcolati in Adobe Workfront.

Analogamente a un campo calcolato, una costante della formula è composta da tre componenti:

* **Nome:** Identificatore univoco che non può essere modificato dopo la creazione della costante.
* **Espressione:** Espressione di formula valida.
* **Descrizione:** (facoltativo) scopo della costante della formula.

A differenza dei campi calcolati, le cui espressioni sono definite all’interno di un modulo personalizzato specifico, le costanti della formula sono definite a livello globale. È possibile riutilizzare la stessa espressione in più moduli personalizzati senza duplicare la logica di calcolo.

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
  <tr> 
   <td>Configurazioni del livello di accesso</td> 
   <td> <p>Accesso amministrativo ai moduli personalizzati</p> </td> 
  </tr>  
 </tbody> 
</table>

<!-- BECKY CHECK ME: Access requirements copied from the calculated fields article. Confirm they apply to formula constants. -->

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Creare una costante della formula

{{step-1-to-setup}}

1. Nel pannello a sinistra, fai clic su **Forms personalizzato**, quindi su **Costanti formula**.

   Nella pagina Costanti formula viene visualizzato un elenco delle costanti della formula esistenti.

1. Fare clic su **Nuova costante formula**.
1. Immettere un nome univoco per la costante della formula.

   Non è possibile modificare il nome dopo aver salvato la costante della formula.
1. Immetti un’espressione valida.
1. (Facoltativo) Immetti una descrizione.
1. Fai clic su **Salva**.

<!-- BECKY CHECK ME: Confirm the navigation path (Setup > Custom Forms > Formula constants) and the button labels. -->

>[!INFO]
>
>**Esempio:** La costante della formula seguente calcola il numero di giorni tra la data di inizio pianificata di un progetto e una data di rilascio personalizzata.
>
><table style="table-layout:auto">
>&gt; <col>
>&gt; <col>
>&gt; <tbody>
>&gt;  <tr><td role="rowheader">Nome</td><td>DaysUntilRelease</td></tr>
>&gt;  <tr><td role="rowheader">Espressione</td><td><code>DATEDIFF({DE:releaseDate}, {plannedStartDate})</code></td></tr>
>&gt;  <tr><td role="rowheader">Descrizione</td><td>Calcola il numero di giorni tra la data di inizio pianificata e la data di rilascio.</td></tr>
>&gt; </tbody>
>&gt;</table>
>
>Questa espressione combina un campo nativo (`plannedStartDate`) e un campo personalizzato (`releaseDate`).

<!-- BECKY CHECK ME: Confirm the DATEDIFF argument order and that the result is the number of days. -->

## Utilizzare una costante della formula in un campo calcolato

1. Aprire un modulo personalizzato.
1. Select un campo calcolato.
1. Fai clic su **Ingrandisci** per aprire l&#39;editor di calcoli.
1. Individua la sezione **Costanti formula** sul lato destro dell&#39;editor.
1. Fare clic sulla costante della formula per inserirla nell&#39;espressione oppure immettere il relativo riferimento direttamente nell&#39;editor di espressioni.

I riferimenti costanti formula utilizzano la sintassi `{CONST:constantName}`, simile ai riferimenti ai campi personalizzati, che utilizzano la sintassi `{DE:fieldName}`.

<!-- BECKY CHECK ME: Confirm the "Formula constants" section name and its location in the calculation editor. -->

>[!INFO]
>
>**Esempio:** Per fare riferimento alla costante della formula DaysUntilRelease, immettere `{CONST:DaysUntilRelease}`.
>
>È inoltre possibile combinare le costanti della formula con altre funzioni, campi e operatori. Ad esempio, l’espressione seguente controlla se il numero di giorni mancanti al rilascio supera i 30:
>
>`IF({CONST:DaysUntilRelease} > 30, "Extended", "Standard")`

Per ulteriori informazioni sui campi calcolati, vedere [Aggiungere campi calcolati a un modulo](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/add-a-calculated-field.md).

## Utilizzare campi nativi e personalizzati nelle costanti formula

I campi calcolati sono associati ai tipi di oggetto dei relativi moduli personalizzati, pertanto le relative espressioni possono fare riferimento solo ai campi supportati da tali tipi di oggetto. È possibile, ad esempio, utilizzare il campo nativo `{firstName}` in un campo calcolato in un modulo personalizzato Utente, ma non in un modulo personalizzato Progetto.

Le costanti formula non sono associate a un tipo di oggetto specifico. Quando ne definisci uno, puoi fare riferimento a qualsiasi campo nativo o personalizzato nel sistema.

Le restrizioni relative ai tipi di oggetto vengono comunque applicate quando si utilizza una costante della formula in un&#39;espressione. Una costante della formula denominata FullName, ad esempio, contiene l&#39;espressione seguente:

`CONCAT({firstName}, " ", {lastName})`

È possibile utilizzare questa costante in un campo calcolato di un modulo personalizzato utente. Impossibile utilizzarlo in un modulo personalizzato di Project perché il tipo di oggetto Project non supporta i campi a cui si fa riferimento.

La definizione globale di una costante della formula non esclude le restrizioni relative al tipo di oggetto.

## Nidifica costanti formula

Una costante della formula può fare riferimento ad altre costanti della formula. Questo consente di suddividere calcoli complessi in espressioni più piccole e riutilizzabili.

>[!INFO]
>
>**Esempio:** La costante della formula ReleaseDurationInWeeks fa riferimento alla costante della formula DaysUntilRelease per calcolare la durata in settimane.
>
>Nome: `ReleaseDurationInWeeks`
>
>Espressione: `{CONST:DaysUntilRelease} / 7`

## Modificare una costante della formula

Dopo aver creato una costante della formula, non è possibile modificarne il nome. Puoi aggiornarne l’espressione.

Quando si modifica una costante della formula, la finestra di dialogo per modifica elenca i moduli personalizzati che vi fanno riferimento nelle espressioni dei campi calcolati.

Quando si salvano le modifiche, la casella di controllo **Applica ai calcoli esistenti** controlla se i valori dei campi calcolati esistenti vengono ricalcolati con l&#39;espressione aggiornata:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Selezionato</td> 
   <td>Dopo il salvataggio, i calcoli vengono ricalcolati per tutti gli oggetti esistenti a cui sono allegati i moduli personalizzati interessati.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Non selezionato</td> 
   <td>I valori dei campi calcolati esistenti non cambiano durante il salvataggio. Nei calcoli successivi viene utilizzata l'espressione aggiornata.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether formula constants can be deleted, and whether recalculation on many objects is delayed. -->

## Limitazioni delle costanti della formula

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Unicità del nome</td> 
   <td>Ogni costante della formula deve avere un nome univoco.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Modifica del nome</td> 
   <td>Non è possibile modificare i nomi dopo aver creato la costante.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Costanti per espressione calcolata</td> 
   <td>Massimo 100.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Profondità costante nidificata</td> 
   <td>Massimo 10 livelli.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Compatibilità del tipo di oggetto</td> 
   <td>Tutti i campi a cui si fa riferimento devono essere supportati dal tipo di oggetto in cui si utilizza la costante.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether the 100-constant maximum counts nested constants. -->
