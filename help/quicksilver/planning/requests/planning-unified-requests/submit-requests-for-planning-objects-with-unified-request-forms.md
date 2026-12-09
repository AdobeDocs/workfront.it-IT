---
title: Inviare richieste per oggetti di Workfront Planning utilizzando un modulo di richiesta unificato
description: Invia una richiesta tramite un modulo di richiesta unificato, quindi tieni traccia di essa, condividila e collabora a essa.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T17:00:48.388Z'
TQID: 'https://experienceleague.adobe.com/RZCtTXokbyKv5otyrUjQq9HyTq3tRpaxOlp8ntbRwCU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '763'
ht-degree: 2%
---

# Inviare richieste per oggetti di Workfront Planning utilizzando un modulo di richiesta unificato

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">Le informazioni contenute in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti. Dopo il rilascio in anteprima, le stesse funzioni sono disponibili mensilmente nell’ambiente di produzione per i clienti che hanno abilitato i rilasci rapidi. </span>

<span class="preview">Per informazioni sulle versioni rapide, vedere [Abilitare o disabilitare le versioni rapide per l&#39;organizzazione](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

Invia una richiesta tramite un modulo di richiesta unificato, quindi tieni traccia di essa, condividila e collabora a essa. Per informazioni generali, consulta Panoramica dell’acquisizione unificata (unified-intake-overview.md).

## Chi può inviare una richiesta

| Tipo utente | Modalità di invio |
| --- | --- |
| Amministratori di sistema | Qualsiasi modulo |
| Utenti standard | Forms condiviso con loro, i moduli che gestiscono o (per i moduli di Planning) i moduli per i tipi di record a cui hanno accesso |
| Utenti Light/Team e Free (collaboratore) | Forms condiviso con loro |
| Utenti esterni (nessun account Workfront) | Solo tramite un link pubblico. Non possono cercare moduli |

Se non è possibile trovare un modulo, chiedere al proprietario del modulo di condividerlo con l&#39;utente.

## Prima di iniziare

- Assicurati che il modulo sia pubblicato e condiviso con te o di disporre del relativo collegamento pubblico.
- Se sei un utente di Workfront, accedi prima di aprire un modulo interno.
- Se si dispone di un collegamento pubblico, aprirlo durante la disconnessione. I collegamenti pubblici vengono aperti solo per gli utenti che non hanno effettuato l&#39;accesso.

## Invia una richiesta

1. Aprire il modulo in uno dei modi seguenti:
   - Cerca il modulo per nome (non disponibile per utenti esterni).
   - Aprire il modulo da un collegamento condiviso con l&#39;utente.
   - Apri il collegamento pubblico (utenti esterni).
2. Compila i campi.
   - Completa tutti i campi obbligatori.
   - Se un campo mostra un messaggio di errore, correggi il valore. Alcuni campi dispongono di regole di convalida con un messaggio personalizzato.
   - Alcuni campi possono essere di sola lettura, avere un valore predefinito o essere visualizzati solo dopo aver risposto ad altri campi. Questo viene controllato dalla logica del modulo.
3. Invia il modulo.

Dopo l&#39;invio, Workfront crea il progetto, l&#39;attività o il problema configurato per il modulo.

## Cosa succede dopo l’invio

- **Accesso:** L&#39;utente ottiene automaticamente l&#39;accesso Gestisci alla richiesta o il livello di accesso impostato dall&#39;amministratore del modulo. Non puoi rimuovere il tuo accesso di gestione.
- **Approvazioni:** Se il modulo include approvatori, la richiesta viene inviata loro per la revisione. Solo gli approvatori designati possono approvarlo.
- **Sottoscrittori esterni:** È possibile inviare solo. Non si ottiene un account Workfront o l’accesso alla richiesta.

## Tracciare la richiesta

1. Apri l’elenco delle richieste.
2. Trova la tua richiesta. Puoi vedere le richieste che hai inviato e quelle a cui hai accesso.
3. Controlla la colonna **Stato**. Mostra lo stato esatto della richiesta, compresi gli stati personalizzati per le richieste di problemi.

È possibile filtrare, raggruppare, ordinare e formattare l&#39;elenco in base allo stato. È inoltre possibile aggiungere campi attività come colonne.

## Condividere una richiesta

Puoi condividere una richiesta con utenti, team, ruoli, gruppi o aziende specifici. Puoi condividere solo a o sotto il tuo livello di accesso.

| Accesso utente | Puoi condividere con |
| --- | --- |
| Visualizzazione | Visualizzazione |
| Contribuisci | Visualizza o Contribuisci |
| Gestisci | Visualizza, Contribuisci o Gestisci |

1. Apri la richiesta.
2. Seleziona **Condividi**.
3. Aggiungi persone, team, ruoli, gruppi o aziende.
4. Scegli un livello di accesso per ciascuno di essi.
5. Salva.

## Livelli di accesso per una richiesta

| Livella | È possibile |
| --- | --- |
| Visualizzazione | Visualizza e commenta |
| Contribuisci | Visualizza, modifica e commenta |
| Gestisci | Tutto ciò che Contribute consente, oltre a eliminare la richiesta |

Gli amministratori possono visualizzare e gestire tutte le richieste. In alcune impostazioni l’eliminazione potrebbe essere limitata, pertanto un utente con accesso Gestisci potrebbe essere in grado di modificare una richiesta ma non di eliminarla.

## Commento su una richiesta

Chiunque abbia accesso alla visualizzazione o versione successiva può aggiungere commenti, inclusi gli utenti che hanno accesso tramite condivisione o ereditarietà. Anche gli approvatori e i revisori possono aggiungere commenti.

1. Apri la richiesta.
2. Inserisci il commento.
3. Pubblicalo.

## Risoluzione dei problemi

| Problema | Probabile causa e risoluzione del problema |
| --- | --- |
| Impossibile trovare il modulo | Gli utenti Light/Team e Free trovano solo i moduli condivisi con loro. Chiedere al proprietario del modulo di condividerlo |
| Il link pubblico non si apre | I collegamenti pubblici vengono aperti solo per gli utenti disconnessi. Esci e riprova |
| Impossibile modificare la richiesta | La modifica richiede l&#39;accesso a Contribute o versione successiva. Chiedi a qualcuno con accesso Gestisci di condividerlo con te a quel livello |
| Non posso eliminare la mia richiesta | L&#39;eliminazione richiede l&#39;accesso di gestione e potrebbe essere limitata dalla configurazione del modulo |
| Non posso approvare una richiesta | Solo gli approvatori designati possono approvarla, indipendentemente dalle altre autorizzazioni |
| La mia richiesta non viene visualizzata nell’elenco | L’elenco mostra le richieste inviate o a cui hai accesso. Verifica i filtri |

