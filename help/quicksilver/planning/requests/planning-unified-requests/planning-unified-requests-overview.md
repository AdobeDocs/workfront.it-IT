---
title: Panoramica delle richieste unificate di Adobe Workfront Planning
description: Le richieste unificate rappresentano un’unica esperienza sotto forma di richiesta in Workfront. Utilizzalo per raccogliere le richieste di lavoro, indirizzarle al posto giusto e controllare chi può vedere, condividere e agire su ogni richiesta.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '987'
ht-degree: 2%
---

# Panoramica delle richieste unificate di Adobe Workfront Planning

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">Le informazioni contenute in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti. Dopo il rilascio in anteprima, le stesse funzioni sono disponibili mensilmente nell’ambiente di produzione per i clienti che hanno abilitato i rilasci rapidi. </span>

<span class="preview">Per informazioni sulle versioni rapide, vedere [Abilitare o disabilitare le versioni rapide per l&#39;organizzazione](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

L’acquisizione unificata è un’esperienza basata su un singolo modulo di richiesta in Workfront. Utilizzalo per raccogliere le richieste di lavoro, indirizzarle al posto giusto e controllare chi può vedere, condividere e agire su ogni richiesta.

## Quali sono le funzioni dell’assunzione unificata

- **Un modulo può creare diversi oggetti di lavoro.** Un modulo di richiesta singolo può creare un progetto, un’attività o un problema in base al percorso configurato. Non è più necessario un modulo separato per ciascun tipo di oggetto.
- **Forms funziona tra i moduli.** Quando si crea un modulo, è possibile scegliere il modulo, Workflow o Planning. I moduli del flusso di lavoro creano oggetti di lavoro di Workfront. Le maschere di Planning creano record in un tipo di record.
- **L&#39;accesso è controllato per modulo e per richiesta.** È possibile decidere chi può gestire un modulo, chi può inviarlo e chi può visualizzare, contribuire o gestire ogni richiesta inviata.

## Funzionalità principali

### Campi e impostazioni dei campi

Gli amministratori possono creare nuovi campi direttamente nel generatore di moduli di assegnazione. I nuovi campi vengono visualizzati anche nella libreria dei campi nel sistema di creazione dei moduli personalizzati.

Sono supportati tutti i tipi di campo, ad eccezione dei seguenti:

- Connessione di Pianificazione
- Rollup
- Rollup su riga singola
- Documenti

Gli amministratori possono utilizzare le impostazioni dei campi disponibili nel generatore di moduli personalizzati per ogni tipo di campo supportato. Alcune impostazioni potrebbero non essere disponibili per alcuni tipi di campo.

### Generatore di logica

Gli amministratori possono creare una logica di modulo avanzata in un generatore basato su interfaccia utente, senza la necessità di utilizzare la sintassi delle espressioni calcolate. Il generatore supporta i seguenti tipi di logica:

| Tipo di logica | Funzionamento |
| --- | --- |
| Convalida | Controlla i valori e visualizza un messaggio di errore personalizzato quando le condizioni non sono soddisfatte |
| Modificabilità | Rende un campo modificabile o di sola lettura |
| Valore predefinito | Suggerisce valori predefiniti validi per il campo e il relativo tipo |
| Formattazione | Applica uno stato del colore (negativo, positivo, informativo, di avviso) e stili di testo (grassetto, corsivo, sottolineato) |
| Visualizza/Ignora | Mostra o ignora i campi in base alle condizioni |

Il generatore di logica supporta i campi di scelta, data e completamento automatico. La logica del modulo esistente viene migrata al nuovo modello di logica.

### Creazione oggetti e indirizzamento

In **Impostazioni → creazione e routing dell&#39;oggetto**, l&#39;amministratore sceglie ciò che viene creato da una richiesta inviata: un singolo progetto, una singola attività o un singolo problema. Le impostazioni visualizzate dipendono da tale scelta. Per i passaggi completi, consulta Creare un modulo di richiesta unificato (unified-intake-create-request-form.md).

### Condivisione e autorizzazioni

**Richiedi livelli di accesso**

| Livella | Cosa può fare la persona |
| --- | --- |
| Visualizzazione | Visualizza la richiesta e commenta |
| Contribuisci | Visualizza, modifica e commenta |
| Gestisci | Tutto ciò che Contribute consente, oltre a eliminare la richiesta |

- Gli amministratori possono impostare l’autorizzazione predefinita che i mittenti ricevono quando creano una richiesta. Per impostazione predefinita, i richiedenti possono gestire l’accesso alle proprie richieste o al livello configurato dall’amministratore.
- Gli amministratori possono visualizzare tutte le richieste e disporre dell’accesso di gestione a tutte.
- I mittenti e gli utenti con un livello di accesso sufficiente possono condividere una richiesta con utenti, team, ruoli, gruppi e aziende specifici. Le persone possono condividere una richiesta solo al proprio livello di accesso o al di sotto di esso:
  - Gli utenti delle visualizzazioni possono condividere con l&#39;accesso in visualizzazione.
  - Gli utenti di Contribute possono condividere con Visualizza o Contribute.
  - Gli utenti di gestione possono condividere con View, Contribute o Manage (Gestisci).
- Gli utenti con l&#39;accesso Gestisci a un tipo di record Planning ereditano l&#39;accesso Gestisci al modulo di assegnazione e alle richieste inviate tramite tale modulo.

**Chi può creare e inviare moduli**

- Gli utenti standard che possono gestire un tipo di record possono creare i relativi moduli. I creatori ottengono automaticamente l’accesso Gestisci ai moduli creati.
- Gli utenti Light/Team e gli utenti Free (collaboratori) non possono creare o gestire moduli. Possono cercare e inviare i moduli condivisi con loro.
- Gli utenti esterni (persone senza un account Workfront) possono inviare messaggi solo tramite un collegamento pubblico. Non possono cercare moduli.

**Condivisione pubblica per moduli flusso di lavoro**

Un modulo del flusso di lavoro può essere condiviso con un link pubblico &quot;Chiunque abbia il link&quot;, in modo che gli utenti al di fuori di Workfront possano inviarlo. Poiché gli autori del modulo pubblici sono anonimi, ogni campo del modulo deve essere un campo che può essere compilato da un utente esterno. Workfront blocca la condivisione pubblica o il salvataggio se il modulo contiene uno dei seguenti elementi:

- Campi calcolati
- Ricerche interne
- Ricerche esterne
- Riferimenti campo nativi
- Campi di riferimento di connessione o di pianificazione (sono consentiti riferimenti di tipo record)
- Campi privati (solo amministratori), inclusi i campi all’interno di una sezione solo amministratori

Quando un modulo viene bloccato, Workfront elenca i campi da rimuovere. La condivisione interna è sempre disponibile. Le forme di acquisizione di pianificazione mantengono le regole di condivisione pubblica esistenti.

La condivisione pubblica dei moduli del flusso di lavoro è disponibile solo se è abilitata per il tuo ambiente.

### Approvazioni e commenti

Un modulo può includere approvatori. Ogni richiesta inviata tramite il servizio viene inviata a tali approvatori per la revisione. Solo gli approvatori designati possono approvare una richiesta. Le autorizzazioni più alte, incluso l’accesso come amministratore, non conferiscono diritti di approvazione. I commenti seguono l’accesso alle richieste, in modo che tutti coloro che dispongono dell’accesso di visualizzazione o di livello superiore possano aggiungere commenti.

### Elenco richieste e stati

Il nuovo elenco di richieste tiene traccia delle richieste in corso. Supporta gli stati della richiesta di problema legacy, inclusi gli stati personalizzati, mappati uno a uno. Filtrare, raggruppare, ordinare e formattare tutto funziona sul campo di stato. Gli utenti possono aggiungere campi attività nell’elenco richieste inviate e i campi progetto, problema e attività vengono combinati in un unico set di campi del flusso di lavoro nel gestore colonne.

## Limiti noti e lavoro in corso

- I campi del documento non sono ancora supportati. Un proof of concept sta valutando se i documenti possono essere gestiti senza un oggetto padre.
- I Forms non associati a un oggetto padre (moduli indipendenti) non sono ancora implementati. Oggi le maschere vengono create da un oggetto padre, ad esempio un tipo di record Planning.


