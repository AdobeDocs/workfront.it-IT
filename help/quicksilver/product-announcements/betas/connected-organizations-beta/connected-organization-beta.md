---
product-area: betas
title: Programma di funzionalità Beta per organizzazioni collegate
description:
author: Alina
feature: Product Announcements
role: User, Admin
recommendations: noDisplay, noCatalog
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '2241'
ht-degree: 1%
---
# Programma beta per la funzionalità delle organizzazioni collegate

>[!IMPORTANT]
>
>La funzionalità Organizzazioni collegate è attualmente in fase beta chiusa e aperta a un numero limitato di clienti.
>
>La versione beta durerà fino alla fine del 2026.
>
>Per domande, contatta il responsabile del programma beta di Adobe.

La funzionalità Organizzazioni collegate consente a un’azienda e ai suoi partner di collaborare al lavoro quando entrambe le organizzazioni hanno acquistato Adobe Workfront.

Ad esempio, un&#39;azienda cliente può inviare una richiesta alla propria azienda fornitrice per il lavoro da svolgere.

Ogni azienda può continuare a lavorare nella propria istanza di Workfront, con i propri utenti, autorizzazioni e flussi di lavoro.

Gli oggetti di lavoro vengono specchiati tra le due istanze e vengono sincronizzati solo i dati che entrambe le parti concordano di condividere.

Il risultato è una visualizzazione condivisa di richieste, stati e decisioni senza ulteriori accessi guest, licenze duplicate o thread e-mail lunghi.

## Panoramica del flusso di lavoro attuale per più organizzazioni

Quando entrambe le aziende hanno investito in Workfront, dovrebbero poter lavorare insieme senza dover pagare due volte o passare all&#39;altro sistema.

Oggi, quando le due aziende lavorano in due sistemi separati, la loro collaborazione potrebbe includere alcuni dei seguenti flussi di lavoro:

* Le richieste e i resoconti viaggiano attraverso thread e-mail difficili da seguire.

* Gli handoff sono manuali, con poca verificabilità.

* Lavorare all’interno del sistema di un’altra azienda significa accedere come ospite, ottenere licenze aggiuntive o usare entrambe le soluzioni.

* Più copie di file circolano, e nessuno è sicuro quale sia la fonte della verità.

* Poiché lo stato è difficile da seguire, gli account manager dedicano tempo alla creazione e alla pianificazione delle riunioni di aggiornamento.

## Panoramica della soluzione di organizzazione connessa

Quando si utilizza la funzionalità Organizzazione connessa, le due aziende continuano a lavorare in due sistemi separati e la loro collaborazione includerà alcuni dei seguenti flussi di lavoro:

* Nessuna delle due organizzazioni accede a un oggetto nell&#39;istanza dell&#39;altra.
* Un oggetto come una richiesta dell’organizzazione client viene duplicato e pubblicato nell’istanza del provider.
* Tra le due copie vengono aggiornati solo i metadati configurati per la sincronizzazione.
* Ogni azienda gestisce i propri utenti, autorizzazioni e flussi di lavoro oltre tale oggetto.

Il principio guida è quello di condividere il minimo necessario per portare a termine il lavoro, e mantenere tutto il resto confidenziale.

<table>
<tbody>
<tr class="odd">
<td><strong>Condivisione</strong></td>
<td><strong>Cosa rimane privato</strong></td>
</tr>
<tr class="even">
<td><ul>
<li><p>Descrizione e dettagli della richiesta</p></li>
<li><p>Scadenze e tappe concordate</p></li>
<li><p>Rivedi i commenti</p></li>
<li><p>Decisioni di approvazione</p></li>
<li><p>Attività finali approvate</p></li>
</ul></td>
<td><ul>
<li><p>Rapporti con altri clienti o altre agenzie</p></li>
<li><p>Finanze, tassi e quanto viene addebitato al cliente</p></li>
<li><p>Pianificazione delle risorse e capacità</p></li>
<li><p>Struttura interna del progetto, attività ed eventuali campi non selezionati per la condivisione</p></li>
</ul></td>
</tr>
</tbody>
</table>

## Funzioni disponibili in versione beta

La prima fase del programma beta consente di collegare le due istanze e avviare il lavoro.

|                                   |                                                                                                                                                                                                                                                                                                                                       |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Funzione** | **Funzionamento** |
| **Organizzazioni collegate** | Collega le due istanze di Workfront tra le due organizzazioni. Durante la versione beta, Adobe configura la connessione. Una configurazione self-service è attualmente in fase di sviluppo. |
| **Moduli di richiesta** | La società cliente crea un modulo di richiesta, lo pubblica e lo condivide con una società fornitore dalle impostazioni di condivisione del modulo. |
| **Assunzione di richieste assistite da IA** | Il richiedente del client può utilizzare la funzionalità di compilazione dei moduli AI per digitare un prompt e allegare file invece di compilare un modulo lungo. Il sistema associa il contenuto ai campi del modulo e mostra la mappatura per la revisione. Il richiedente accetta il risultato e invia il modulo. |
| **Richieste con mirroring** | La richiesta inviata viene visualizzata nell&#39;area Richieste della società fornitrice come copia di sola lettura, inclusi i valori dei campi personalizzati. |
| **Conversione da richiesta a progetto** | Il provider converte la richiesta in un progetto e seleziona il portfolio, il programma e il modello per avviare il lavoro. Il nuovo oggetto nell’istanza del provider è collegato alla richiesta originale del client. I dettagli del lavoro effettivo svolto dal lato del fornitore non sono visibili all’azienda richiedente. |
| **Commenti bidirezionali** | I commenti sulla richiesta sono visibili da entrambe le parti e arrivano quasi immediatamente, così entrambe le parti possono lavorare per raggiungere un accordo in un&#39;unica posizione. |
| **Accettazione richiesta** | Una volta che entrambe le parti sono d’accordo, il fornitore accetta la richiesta e il cliente può vedere che è stata accettata. |
| **Aggiornamenti dello stato redatti da AI** | Quando un richiedente richiede lo stato in un commento, il provider può utilizzare i comandi AI per generare in modo rapido e coerente una bozza di risposta. <br> La bozza include informazioni provenienti dagli oggetti connessi alla richiesta, ad esempio data di completamento pianificata, condizione e ore registrate rispetto alle ore pianificate. <br> Si tratta di un riepilogo delle informazioni più importanti, non di un’esportazione campo per campo. Una persona lo rivede e lo modifica prima di inviare una risposta al cliente. |

## Partecipare alla versione beta

Parla con il tuo responsabile del programma beta di Adobe per partecipare alla versione beta.

### Cosa chiediamo ai partecipanti

* Partecipa a una chiamata di feedback settimanale.

* Metti da parte circa un’ora alla settimana per il test pratico da solo. Le sessioni di lavoro in tempo reale sulla chiamata sono un’opzione.

* Riunire, ove possibile, i punti di vista dei due partner.

* Identifica gli ambienti Workfront da connettere ed effettua il provisioning degli account amministratore per un numero limitato di tecnici Adobe in modo che possano convalidare la connessione.

### Cosa vogliamo imparare

* Il mirroring di un oggetto e la sincronizzazione solo dei dati selezionati rappresentano il modello di condivisione corretto? È abbastanza flessibile per ogni lato?

* La sequenza di fase è corretta o una funzionalità successiva dovrebbe essere disponibile prima?

* Quali punti di contatto mancano nella collaborazione?

* Come dovrebbero funzionare la denominazione e la mappatura dei campi tra le due istanze?

  Oggi, il modulo e la richiesta sono di proprietà del client e il provider li visualizza in sola lettura con i nomi dei campi del client.

* Di cosa ha bisogno l&#39;IT per approvare e amministrare una connessione?

## Flusso di lavoro end-to-end

Questa sezione descrive il flusso di lavoro per due parti coinvolte in questa integrazione.

Ad esempio, utilizziamo un flusso di lavoro client e provider.

Il flusso di lavoro include i seguenti passaggi:

1. [Creare una connessione di istanza](#1-create-an-instance-connection)
1. [Riconosci la connessione](#2-acknowledge-the-connection)
1. [Condividere un modulo di richiesta con l’organizzazione connessa](#3-share-a-request-form-with-the-connected-organization)
1. [Invia una richiesta](#4-submit-a-request)
1. [Rivedi la richiesta e crea un progetto](#5-review-the-request-and-create-a-project)
1. [Collaborare alla conversazione tra aziende](#6-collaborate-in-the-cross-company-conversation)

### Prima di iniziare

* Devi essere un amministratore di sistema con accesso completo all&#39;area **Configurazione** in entrambe le istanze.
* L&#39;istanza richiedente richiede il cliente univoco **GUID** dell&#39;istanza ricevente.
* Il modulo che desideri condividere deve essere pubblicato.

### &#x200B;1. Creare una connessione di istanza

Imposta quanto segue nell’istanza richiedente (il client):

1. Accedi all&#39;ambiente del client e passa a **Configurazione** > **Connessioni di istanza**. La pagina elenca tutte le connessioni ed è vuota se non ne esiste ancora alcuna.
1. Fare clic su **Crea connessione**.
1. Nella casella **Crea connessione** aggiungere il **GUID istanza di ricezione**. È un campo obbligatorio.
1. (Facoltativo) Imposta una **data di scadenza**. La connessione smette di funzionare dopo questa data.
1. Fare clic su **Crea connessione**.

   La nuova connessione viene visualizzata nell&#39;elenco delle connessioni con stato **In sospeso**.
1. Select la nuova connessione per visualizzarne i dettagli.

   >[!TIP]
   >
   >Una connessione in sospeso non condivide nulla. L’istanza ricevente deve prima riconoscerlo.


### &#x200B;2. Riconosci la connessione

Imposta quanto segue nell’istanza ricevente (il provider):

1. Accedi all&#39;istanza del provider e passa a **Main Menu** > **Setup** > **Instance connections**.
1. Fai clic sul nome per aprire la connessione dall’istanza ricevente. Un banner visualizza il seguente messaggio: **Un&#39;istanza desidera connettersi al tuo. Scegli almeno un destinatario idoneo, quindi conferma la connessione. Non viene condiviso nulla finché non lo fai.**
1. In **Destinatari idonei**, apri l&#39;elenco **Cerca gruppi e utenti** e scegli chi può ricevere il lavoro dall&#39;istanza richiedente. Puoi scegliere gruppi e singoli utenti. <!--asking Anna K if this should be teams and users, instead of groups; it's groups in the UI-->
1. Fare clic su **Conferma** per accettare la connessione oppure fare clic su una delle opzioni seguenti:

   * **Rifiuta** di rifiutare la connessione.
   * **Chiudi** per lasciarlo in sospeso.

   Viene visualizzato un messaggio di tipo &quot;Modifiche salvate&quot; e lo stato della connessione cambia in **Attivo**. L’elenco ora mostra i destinatari idonei, la data di creazione e la data di scadenza.

   >[!TIP]
   >
   >**Conferma** rimane inattivo finché non scegli almeno un destinatario idoneo.

### &#x200B;3. Condivisione di un modulo di richiesta da parte dell’organizzazione richiedente

Dall’istanza Workfront del client:

1. Vai a **Menu principale** > **Richieste** e fai clic su **Moduli di richiesta**.
1. Aprire il modulo pubblicato da condividere.
1. Fai clic su **Condividi**.

   Osserva le seguenti schede all&#39;interno della casella **Condividi**:

   * **Condivisione interna**
   * **Condivisione pubblica**
   * **Organizzazioni collegate**
1. Apri la scheda **Organizzazioni collegate**.
1. Nel campo **Organizzazione** selezionare l&#39;istanza del provider connesso.
1. Nel campo **Utenti e gruppi**, scegliere gli utenti dell&#39;organizzazione autorizzati a utilizzare il modulo. Aggiungere utenti e gruppi.
1. Fai clic su **Salva**.

Un messaggio di **salvataggio delle modifiche completato** conferma la condivisione. <!--need to submit a UI text change - remove "successfully"-->

### &#x200B;4. Invia una richiesta

In qualità di utente nell’istanza del client, invia una richiesta effettuando le seguenti operazioni:

1. Accedi all&#39;istanza Workfront del client e passa a **Main Menu** > **Requests**.

   Nella pagina **Invia una nuova richiesta** sono elencati i moduli recenti, incluso quello appena condiviso.

   Una nota nella parte superiore mostra **Richiesta interaziendale: le richieste inviate con questo modulo sono visibili all&#39;organizzazione connessa.**
1. Compila il modulo manualmente o utilizza **Compila modulo** per consentire ad AI di farlo per te.
1. (Facoltativo) Per utilizzare il modulo Riempi, effettuare le seguenti operazioni:

   1. Fai clic su **Compila modulo**.
   1. Descrivi la tua richiesta, incolla un messaggio e-mail correlato oppure fai clic su **Allega file** per caricare un file. AI trova i dettagli rilevanti e li applica al modulo.
   1. Fare clic su **Applica al modulo**. Una barra di avanzamento mostra **Compilazione del modulo** durante la generazione dei valori dei campi.
   1. Per saltare il passaggio di IA, fai clic su **Ignora**.
1. Esamina i valori generati e modifica qualsiasi elemento che debba essere modificato.
1. Fai clic su **Invia** per inviare la richiesta.

   Viene visualizzato un messaggio di **richiesta inviata correttamente** con un collegamento **Visualizza la richiesta**.

   La nuova richiesta viene aggiunta all&#39;elenco di richieste con il nome del modulo e lo stato **Nuovo** sia nell&#39;istanza del client che in quella del provider.

   >[!TIP]
   >
   >Le risposte di IA possono essere imprecise. Controllare sempre i valori compilati prima di inviare.

   La richiesta creata è di sola lettura nell’istanza del provider.

### &#x200B;5. Rivedi la richiesta e crea un progetto

1. Accedi all&#39;istanza Workfront del provider e vai a **Menu principale** > **Richieste**.

La richiesta in ingresso viene visualizzata nell’elenco.

Il **Type** della richiesta è contrassegnato come **External: &lt; nome dell&#39;istanza del client >**, che lo contrassegna come proveniente dall&#39;organizzazione connessa.

1. Apri la richiesta. Accanto al titolo viene visualizzato il badge **Condiviso con: &lt; nome dell&#39;istanza del client >** e nel pannello dei commenti viene visualizzato il seguente **avviso di conversazione interaziendale**: **La discussione è visibile a &lt; nome dell&#39;organizzazione del client >.**
1. Esaminare le informazioni sulla richiesta e le risposte al modulo.
1. Fai clic sul menu **Altro** a destra del nome della richiesta, quindi **Crea oggetto**.
1. Nella finestra di dialogo **Crea oggetto**, aggiorna i campi seguenti:
   * **Azione**: Select un&#39;azione dal menu. Ad esempio, **Crea un singolo progetto**
   * **Modello di progetto**: Select è un modello disponibile.
   * **Proprietario del progetto**: aggiungere un proprietario del progetto.
   * **Modulo**: scegli un prodotto in cui verrà visualizzato l&#39;oggetto. Se si sceglie **Flusso di lavoro**, verrà creato un progetto nell&#39;istanza di Workfront del provider.
   * **Moduli personalizzati**: allegare i moduli personalizzati, se necessario.
   * **Portfolio** e **Programma**: aggiungi portfolio o programmi per il nuovo progetto.
1. Fai clic su **Crea**.

   La richiesta nell&#39;istanza del provider ora è collegata al nuovo progetto e lo stato della richiesta cambia in **In corso**, se lo stato del progetto è Corrente. L’istanza richiedente del cliente vede la modifica dello stato sulla propria copia della richiesta.

### &#x200B;6. Collaborare alla conversazione tra aziende

Gli utenti di entrambe le organizzazioni possono commentare le rispettive richieste. Il banner **Conversazione interaziendale** ricorda che tutto ciò che è scritto qui è visibile all&#39;altra organizzazione.

Esegui una delle operazioni seguenti:

1. Per richiedere un aggiornamento dall’istanza del client:

   1. Apri la richiesta e passa al pannello **Commenti**.
   1. Fai clic su **Nuovo commento**, digita il messaggio e fai clic su **Invia**.

1. Per aggiornare la richiesta dall’istanza del provider:

   1. Apri la richiesta. Il nuovo commento viene evidenziato con l&#39;etichetta **Nuovo**.
   1. Fai clic su **Rispondi**, scrivi la risposta e fai clic su **Invia**.

1. Per eseguire il follow-up dall’istanza del client:

   1. Apri la richiesta. La risposta del fornitore viene visualizzata sotto il commento originale.
   1. Fai clic su **Mi piace** per confermarne la ricezione oppure **Aggiungi risposta** per continuare la discussione.




<!--
### Client's workflow

As a requestor in the client's organization, you can do the following:  

1. Create or ask an administrator to create a request form, publish it, and share it with the connected provider's organization.

2. Open the published form from the Requests area, enter a prompt, and attach any files.

3. Review how the content maps to the form fields, accept, and submit.

### Provider's workflow

As a work manager in the provider's organization, do the following: 

1. Receive the request in your Requests area as a read-only copy.

2. Discuss the request through comments until both sides are aligned, then accept it.

3. Convert the request into a project, choosing the portfolio, program, and template, if needed.

4. Choose which project fields are mirrored back to the client's request. 

5. Answer status questions in comments, or generate a draft status update, review it, and publish to your request. It will also display on the client's original request. 

    From that point on, the request on the provider's side acts as a replica of the client's original request, so comments and agreed-upon data stay in sync.
-->

## Sicurezza e governance

Mantenere protetti i dati di ogni organizzazione è un requisito fondamentale della progettazione.

Una delle linee di base che vogliamo che la versione beta stabilisca è la facilità con cui i team IT e di sicurezza possono approvare e amministrare una connessione tra istanze.

Di seguito sono riportati i vantaggi del flusso di lavoro dell&#39;organizzazione collegata:

* **Nessun accesso tra istanze**: nell&#39;istanza non sono necessari utenti dell&#39;organizzazione partner, pertanto non sono presenti accessi guest né licenze aggiuntive.

* **Condivisione minima necessaria**: vengono condivisi solo i dati configurati per la sincronizzazione. Tutto il resto rimane nella sua istanza di origine.

* **Controlli indipendenti**: ogni organizzazione mantiene i propri utenti, autorizzazioni e flussi di lavoro.

* **Ambito a livello di team**: le richieste devono raggiungere solo i team dell&#39;agenzia configurati per lavorare con quel client, utilizzando i controlli di accesso di Workfront esistenti.

## Prospettive della roadmap

Le fasi seguenti descrivono il nostro attuale piano di sviluppo e rilascio. Il sequenziamento può cambiare in base a ciò che impariamo durante la fase beta. Le fasi successive non sono impegni.

<table>
<tbody>
<tr class="odd">
<td><strong>Fase</strong></td>
<td><strong>Focus e funzionalità pianificate</strong></td>
<td><strong>Stato</strong></td>
</tr>
<tr class="even">
<td><strong>Fase 1</strong></td>
<td>Connetti le istanze e avvia il lavoro: moduli di richiesta, acquisizione assistita da IA, richieste con mirroring, conversione del progetto, commenti e bozza di stato.</td>
<td>In versione beta</td>
</tr>
<tr class="odd">
<td><strong>Fase 2</strong></td>
<td><ul>
<li><p>Revisione e approvazione tramite Frame e l’esperienza di revisione e approvazione unificata</p></li>
<li><p>Le revisioni in sospeso vengono visualizzate in Workfront o Frame, ovunque lavori il soggetto interessato</p></li>
<li><p>Le annotazioni rimangono legate al file di lavoro, in modo che i team creativi possano visualizzare il feedback in un’unica posizione</p></li>
</ul></td>
<td>Pianificato</td>
</tr>
<tr class="even">
<td><strong>Fase 3</strong></td>
<td><ul>
<li><p>Assegnazione di lavoro basata su attività oltre alle richieste</p></li>
<li><p>Stato più automatizzato, informato da campi condivisi o non condivisi</p></li>
<li><p>Un nuovo tipo di oggetto consegnabile, con metadati definiti durante il briefing ed ereditati dalla risorsa finale approvata</p></li>
<li><p>Consegna diretta delle risorse finali approvate nell’AEM del brand, riducendo l’immissione manuale dei metadati</p></li>
</ul></td>
<td>Pianificato</td>
</tr>
<tr class="odd">
<td><strong>Fase 4</strong></td>
<td><ul>
<li><p>Contesto condiviso tra i partner</p></li>
<li><p>Utilizzo di Adobe Brand Intelligence <!--by the agency--> prima della revisione, con accesso controllato dal team</p></li>
<li><p>Funzionalità basate sul contesto come la stima</p></li>
</ul></td>
<td>A lungo termine</td>
</tr>
</tbody>
</table>






<!--

Original pdf from team:

**ADOBE WORKFRONT | BETA PROGRAM**

**Agency Brand Connectors**

Product overview for beta participants

# **Overview**

Agency Brand Connectors lets a brand and its agency collaborate on work when both organizations run Adobe Workfront. Each side keeps working in its own Workfront instance, with its own users, permissions, and workflows. Work objects are mirrored between the two instances, and only the data both sides agree to share is synchronized.

The result is a shared view of requests, status, and decisions without guest logins, duplicate licenses, or long email threads.

# **The challenge this addresses**

When a brand and an agency are both invested in Workfront, they should be able to work together without either one paying twice or moving into the other's system. Today the collaboration usually looks like this:

  - Requests and briefs travel through email threads that are hard to follow.

  - Handoffs are manual, with little auditability.

  - Working inside a partner's system means guest logins, extra licenses, or both.

  - Multiple copies of files circulate, and no one is sure which is the source of truth.

  - Status is hard to see, so producers and account managers spend time building decks and scheduling update meetings.

# **How it works: the sharing model**

Neither organization accesses an object in the other's instance. Instead, an object such as a request is duplicated and published into the partner's instance, and only the metadata configured for sync is kept up to date between the two copies. Each side manages its own users, permissions, and workflows downstream of that object.

The guiding principle is to share the minimum needed to get the work done, and to keep everything else confidential.

<table>
<tbody>
<tr class="odd">
<td><strong>What is shared</strong></td>
<td><strong>What stays private</strong></td>
</tr>
<tr class="even">
<td><ul>
<li><p>Briefs and request details</p></li>
<li><p>Agreed deadlines and milestones</p></li>
<li><p>Review comments</p></li>
<li><p>Approval decisions</p></li>
<li><p>Final approved assets</p></li>
</ul></td>
<td><ul>
<li><p>Relationships with other clients or other agencies</p></li>
<li><p>Financials, rates, and what is charged to the client</p></li>
<li><p>Resource planning and capacity</p></li>
<li><p>Internal project structure, tasks, and any fields not selected for sharing</p></li>
</ul></td>
</tr>
</tbody>
</table>

# **Features available in the beta**

The first phase of the beta covers connecting two instances and kicking off work.

|                                   |                                                                                                                                                                                                                                                                                                                                       |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Feature**                       | **What it does**                                                                                                                                                                                                                                                                                                                      |
| **Connected organizations**       | Links a brand instance and an agency instance. During the beta, Adobe configures the connection. A self-serve setup is being worked on.                                                                                                                                                                                               |
| **Request forms**                 | The brand creates a request form, publishes it, and shares it with a connected organization from the form's Share settings.                                                                                                                                                                                                           |
| **AI-assisted request intake**    | The requester types a prompt and attaches files instead of filling out a long form. The system maps that content to the form fields and shows the mapping for review. The requester accepts the result and submits. This uses Workfront's existing form-filling technology.                                                           |
| **Mirrored requests**             | The submitted request appears in the agency's request area as a read-only copy, including custom field values.                                                                                                                                                                                                                        |
| **Request-to-project conversion** | The agency converts the request into a project and selects the portfolio, program, and template. The new object is linked back to the request. Downstream work on the agency side is not visible to the brand.                                                                                                                        |
| **Two-way comments**              | Comments on the request are visible on both sides and arrive almost immediately, so both parties can work toward agreement in one place.                                                                                                                                                                                              |
| **Request acceptance**            | Once both sides agree, the agency accepts the request and the brand sees that it has been accepted.                                                                                                                                                                                                                                   |
| **AI-drafted status updates**     | When a brand asks for status in a comment, the agency can use a slash command to generate a draft reply. The draft draws on connected objects, such as planned completion date, condition, and hours logged against hours planned. It is a summary, not a field-by-field export, and a person reviews and edits it before publishing. |

# **End-to-end workflow**

## **Brand side**

1.  Create a request form, publish it, and share it with the connected agency.

2.  Open the published form, enter a prompt, and attach any files.

3.  Review how the content maps to the form fields, accept, and submit.

## **Agency side**

1.  Receive the request in the request area as a read-only copy.

2.  Discuss the request through comments until both sides are aligned, then accept it.

3.  Convert the request into a project, choosing the portfolio, program, and template.

4.  Choose which project data is mirrored back to the brand.

5.  Answer status questions in comments, or generate a draft status update, review it, and publish.

From that point on, the request on the agency side acts as a replica of the request on the brand side, so comments and agreed data stay in step.

# **Security and governance**

Keeping each organization's data protected is a core design requirement, and one of the baselines we want the beta to establish is how easily IT and security teams can approve and administer a connection between instances.

  - **No cross-instance access.** No users from the partner organization are needed in your instance, so there are no guest logins and no additional licenses.

  - **Minimum necessary sharing.** Only the data configured for sync is shared. Everything else stays in the originating instance.

  - **Independent controls.** Each organization keeps its own users, permissions, and workflows.

  - **Team-level scoping.** Requests are intended to reach only the agency teams set up to work on that brand, using existing Workfront access controls.

# **Roadmap**

The phases below describe our current plan. Sequencing may change based on what we learn in the beta, and later phases are not commitments.

<table>
<tbody>
<tr class="odd">
<td><strong>Phase</strong></td>
<td><strong>Focus and planned capabilities</strong></td>
<td><strong>Status</strong></td>
</tr>
<tr class="even">
<td><strong>Phase 1</strong></td>
<td>Connect instances and kick off work: request forms, AI-assisted intake, mirrored requests, project conversion, comments, and status drafting.</td>
<td>In beta</td>
</tr>
<tr class="odd">
<td><strong>Phase 2</strong></td>
<td><ul>
<li><p>Review and approval using Frame and the unified review and approval experience</p></li>
<li><p>Pending reviews appear in Workfront or Frame, wherever the stakeholder works</p></li>
<li><p>Annotations stay tied to the working file so creative teams see feedback in one place</p></li>
</ul></td>
<td>Planned, next</td>
</tr>
<tr class="even">
<td><strong>Phase 3</strong></td>
<td><ul>
<li><p>Task-based work assignment in addition to requests</p></li>
<li><p>More automated status, informed by shared or unshared fields</p></li>
<li><p>A new deliverable object type, with metadata defined during briefing and inherited by the final approved asset</p></li>
<li><p>Direct delivery of approved final assets into the brand's AEM, reducing manual metadata entry</p></li>
</ul></td>
<td>Planned, next</td>
</tr>
<tr class="odd">
<td><strong>Phase 4</strong></td>
<td><ul>
<li><p>Shared context between brand and agency</p></li>
<li><p>Use of Adobe Brand Intelligence by the agency before review, with access controlled by team</p></li>
<li><p>Context-informed capabilities such as estimating</p></li>
</ul></td>
<td>Longer term</td>
</tr>
</tbody>
</table>

# **Participating in the beta**

## **What we ask of participants**

  - Join a weekly feedback call.

  - Set aside about one hour per week for hands-on testing. Live working sessions on the call are an option if time is tight.

  - Bring both the brand and the agency perspective where possible.

  - Identify the Workfront environments to connect, and provision admin accounts for a small number of Adobe engineers so they can validate the connection.

## **What we want to learn**

  - Is mirroring an object and syncing only selected data the right sharing model, and is it flexible enough for each side?

  - Is the phase sequencing right, or should a later capability come sooner?

  - What touchpoints are missing from the collaboration?

  - How should field naming and mapping work between brand and agency instances? Today, the form and request are owned by the brand, and the agency sees them read-only with the brand's field names.

  - What does IT need to approve and administer a connection?

The beta runs through the end of the year. For questions or blockers, contact your Adobe beta program manager.


-->