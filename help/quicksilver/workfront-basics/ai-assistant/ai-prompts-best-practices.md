---
title: Suggerimenti e best practice per l’Assistente AI
content-type: reference
description: Scopri le best practice per l’utilizzo di AI Assistant e visualizza un elenco di esempi di prompt.
author: Jenny
feature: Get Started with Workfront
exl-id: 34a60482-e060-49f9-bbaf-8aed85845e26
TQID: 'https://experienceleague.adobe.com/FTfet4al9-gwRXHYFzVlC3qrDfW8HUJA22sHN00eKOM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 0de9444072216df04c81e0fe669a9ae2a19d6404
workflow-type: tm+mt
source-wordcount: '785'
ht-degree: 5%
---
# Suggerimenti e best practice per l’Assistente AI

>[!IMPORTANT]
>
>A partire da settembre 2026, IA Assistant passerà a CX Enterprise Coworker, un’interfaccia di conversazione per il lavoro svolto. L’Assistente IA non sarà disponibile dopo il 15 aprile 2027. Per informazioni su Coworker, vedere [Panoramica di CX Enterprise Coworker in Workfront](/help/quicksilver/workfront-basics/coworker-in-workfront/coworker-overview.md).

L’Assistente AI di Workfront è uno strumento potente che può aiutarti a svolgere il tuo lavoro in modo più efficace offrendo informazioni utili sui dati del tuo account e su tipi di oggetti specifici.

In questo articolo verranno illustrate le best practice correnti per l&#39;Assistente AI, tra cui la modalità di scrittura di prompt chiari, i tipi di oggetto su cui è possibile richiedere informazioni e la modalità di accesso a risorse aggiuntive per verificare le informazioni quando necessario.

Per ulteriori informazioni sull&#39;Assistente IA, vedere [Panoramica dell&#39;Assistente IA](/help/quicksilver/workfront-basics/ai-assistant/ai-assistant-overview.md).

>[!NOTE]
>
>Con l’evolversi delle funzionalità di AI Assistant, si espande il tipo di richieste e domande che puoi porgli. È consigliabile rivedere questo articolo in quanto vengono rilasciate nuove funzionalità dell’Assistente IA per ulteriori informazioni sui prompt disponibili che è possibile utilizzare.


## Tipi di oggetto disponibili per l’Assistente IA

L’assistente IA può fornire dati per i seguenti tipi di oggetti:

* Portfolio
* Programmi
* Progetti
* Tasks
* Problemi
* Moduli personalizzati
* Utenti
* Record Pianificazione di Workfront

>[!NOTE]
>
>Prima di poter richiedere i dati di un oggetto all&#39;Assistente AI, è necessario disporre dell&#39;autorizzazione necessaria nel proprio livello di accesso.

## Best practice

### Immetti i prompt di cancellazione

Per accedere alle informazioni più utili dall’Assistente AI, è importante creare prompt che forniscano la risposta desiderata. L&#39;elenco seguente contiene i principi che consentono di formulare in modo ottimale i prompt appropriati:

* **Utilizza un linguaggio chiaro e specifico**: evitando richieste generiche e vaghe, l&#39;Assistente AI sarà in grado di guidare i dati che stai tentando di ricevere.
* **Non includere intervalli di tempo**: l&#39;assegnazione di intervalli di tempo specifici per un oggetto all&#39;Assistente di intelligenza artificiale contribuirà a limitare i dati da elaborare e determinerà informazioni più mirate nella risposta.
* **Richiedere una sola cosa alla volta**: quando più richieste non correlate sono incluse in un unico prompt, l&#39;Assistente AI non sarà in grado di fornire le informazioni corrette.

Per informazioni sui prompt consigliati, vedere la sezione seguente in questo articolo: [Esempi di prompt](#prompt-examples).


### Verificare le risposte dell’Assistente AI

In questa fase dello sviluppo di AI Assistant, si consiglia di verificare le informazioni fornite quando si richiedono informazioni sui processi di Workfront. A tale scopo, fai clic sul collegamento dell’articolo fornito nella sezione Sources (Origini) nella risposta alla richiesta di conferma.

![Sezione origini](assets/sources-section.png)

Per ulteriori informazioni sui prompt per i processi di Workfront, vedere [Prompts to learn about Workfront actions](#prompts-to-learn-about-workfront-actions) in questo articolo.


## Esempi di prompt

Le tabelle seguenti contengono esempi di prompt che è possibile utilizzare per generare informazioni sul proprio lavoro e ulteriori informazioni su specifici processi o azioni di Workfront che si desidera eseguire.

### Richieste di informazioni sul lavoro

<table>
    <tr>
        <td><b>Tipo di oggetto</b></td>
        <td><b>Prompt</b></td>
    </tr>
        <tr>
        <td>Progetti</td>
        <td><em>Qual è la data di scadenza per [PROJECT NAME]?</em>
        </td>
    </tr>
    <tr>
        <td>Progetti</td>
        <td><em>Qual è lo stato di [PROJECT NAME]?</em>
        </td>
    </tr>
    <tr>
        <td>Progetti </td>
        <td><em>Chi è il proprietario del progetto per [PROJECT NAME]?</em></td>
    </tr>
    <tr>
        <td>Attività</td>
        <td><em>Quali attività sono assegnate a me questa settimana?</em></td>
    </tr>
       <tr>
        <td>Problemi </td>
        <td><em>Quali problemi aperti vengono assegnati al mio team?</em></td>
           <tr>
        <td>Utenti</td>
        <td><em>Chi fa parte del team creativo di [PROJECT NAME]?</em></td>
    </tr>
           <tr>
        <td>Utenti </td>
        <td><em>Quante attività vengono assegnate a [USER]?</em></td>
    </tr>
   </table>


### Richieste di informazioni sulle azioni di Workfront

<table>
    <tr>
        <td><b>Tipo di oggetto</b></td>
        <td><b>Prompt</b></td>
    </tr>
    <tr>
        <td>Progetti</td>
        <td><em>Come si crea un nuovo progetto da un modello?</em>
        </td>
    </tr>
    <tr>
        <td>Progetti </td>
        <td><em>Qual è la differenza tra un progetto e un programma?</em></td>
    </tr>
    <tr>
        <td>Attività</td>
        <td><em>Come si assegna un'attività a più utenti?</em></td>
    </tr>
       <tr>
        <td>Attività</td>
        <td><em>Cosa significa lo stato Pronto per l'avvio?</em></td>
    </tr>
       <tr>
        <td>Problemi </td>
        <td><em>Come si converte una richiesta in un'attività?</em></td>
    </tr>
           <tr>
        <td>Problemi </td>
        <td><em>Qual è il ciclo di vita di un problema in Workfront?</em></td>
    </tr>
        </tr>
           <tr>
        <td>Problemi </td>
        <td><em>Come si inoltra una richiesta?</em></td>
    </tr>
           <tr>
        <td>Documenti</td>
        <td><em>Come si carica una nuova versione di un documento?</em></td>
    </tr>
           <tr>
        <td>Documenti </td>
        <td><em>È possibile impostare i flussi di lavoro di approvazione dei documenti?</em></td>
    </tr>
   </table>


## Limitazioni correnti dell’Assistente IA

L’Assistente AI è uno strumento potente, ma esistono alcuni tipi di domande e richieste per le quali non può fornire dati in questa fase di sviluppo. La tabella seguente contiene esempi di prompt per i quali l&#39;Assistente AI non può visualizzare i dati.

<table>
    <tr>
        <td><b>Tipo di prompt</b></td>
        <td><b>Esempio</b></td>
    </tr>
    <tr>
        <td>Domande sulle configurazioni personalizzate</td>
        <td><em>Quale logica di integrazione personalizzata è in esecuzione nell'istanza Workfront?</em>
        </td>
    </tr>
    <tr>
        <td>Domande sui dati esterni a Workfront </td>
        <td><em>Puoi mostrarmi il calendario di Outlook per oggi?</em></td>
    </tr>
             <tr>
        <td>Domande sui prodotti Adobe non integrati </td>
        <td><em>Come posso modificare un PDF in Acrobat da qui?</em></td>
         <tr>
        <td>Domande che richiedono un giudizio umano</td>
        <td><em>Questo progetto dovrebbe essere sospeso?</em></td>
    </tr>
    </tr>
       <tr>
        <td>Richieste di aggiornamenti in blocco</td>
        <td><em>Riassegna tutte le attività scadute a [USER].</em></td>
    </tr>
       <tr>
        <td>Richieste di analisi predittive</td>
        <td><em>Suggerisci un nuovo piano di progetto basato sui nostri dati storici.</em></td>
    </tr>
           <tr>
        <td>Richieste di informazioni superiori al livello di accesso</td>
        <td><em>Elenca tutte le tariffe di fatturazione nell’account.</em></td>
    </tr>
           <tr>
        <td>Richieste che contengono informazioni vaghe </td>
        <td><em>Correggi il mio progetto.</em></td>
    </tr>
   </table>
