---
title: Guida introduttiva di Ideation Space per Adobe Workfront Planning
description: Adobe Workfront Planning ora offre una funzionalità aggiuntiva da ideare prima di avviare le campagne. Sfrutta la potenza dell’intelligenza artificiale per trasformare dati e input diretti in piani tangibili e fornire ai team un punto di partenza informato invece di una pagina vuota.
author: Alina
feature: Workfront Planning
role: User, Admin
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1588'
ht-degree: 0%
---

# Introduzione allo spazio ideazione per Adobe Workfront Planning

<!--
Should we add a new Feature to ExL for "Strategic Ideation"?
-->

<!--
information in this article come from this document, in addition to my notes for this project up to August 31, 2026:
https://adobe-my.sharepoint.com/:w:/r/personal/alinaw_adobe_com/_layouts/15/Doc.aspx?sourcedoc=%7B513DE769-B70B-4040-8C9E-6A9B8E3167BB%7D&file=getting-started-catalyze.docx&action=default&mobileredirect=true
-->

<span class="preview">Le informazioni contenute in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell&#39;ambito del programma **Ideation Space Beta**. </span>\
</span>

>[!IMPORTANT]
>
>Le informazioni contenute in questo articolo si riferiscono ad Adobe Workfront Planning. Per accedere a Workfront Planning, la società deve acquistare un pacchetto Planning aggiuntivo.
>
>La funzionalità qui descritta non è disponibile se l&#39;organizzazione ha acquistato Workfront Planning come prodotto standalone.
>
>Per informazioni generali su Workfront Planning, vedere [Introduzione ad Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
> 
>

<!--
Future - when they make it available in Planning: replace the above with this OR ... insert the snippet:

>[!IMPORTANT]
>
>The information in this article refers to Adobe Workfront Planning which your organization can purchase either as an Adobe Workfront package or a standalone product. 
>
>Not all capabilities included in the Planning package are available to Workfront Planning when it is purchased as a standalone product. 
>
>For general information about Workfront Planning, see [Get started with Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
> 
>For information about Workfront Planning as a standalone product, see [Get started with Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/planning-sta-overview.md). 
>
-->

Lo spazio di ideazione strategica di Adobe è la funzionalità di ideazione strategica basata sull’intelligenza artificiale di Adobe, integrata direttamente in Workfront Planning. Offre ai team di marketing un punto di partenza strutturato e informato sui dati per la strategia delle campagne, sostituendo la ricerca manuale e le ipotesi con descrizioni generate dall’intelligenza artificiale basate sulla reale cronologia delle prestazioni di un’organizzazione.

Accessibile solo da Workfront Planning o dal menu principale di Workfront, lo spazio di ideazione si trova all&#39;inizio del ciclo di vita della campagna, prima della pianificazione, della produzione e della consegna e dell&#39;inserimento diretto nell&#39;area di lavoro di Workfront Planning in cui i team pianificano ed eseguono il proprio lavoro.

Gli spazi ideazione sfruttano Adobe Enterprise CX Coworker per generare resoconti che puoi successivamente convertire in record Planning o scaricare come PDF.

## Disponibilità del prodotto

La timeline del rilascio pianificato per lo spazio di ideazione, soggetto a modifiche, include le seguenti attività cardine:

* **Beta chiuso:** avviato a luglio 2026, per un numero limitato di clienti.

  Lo spazio per le idee è disponibile nell’ambiente di produzione per i clienti partecipanti.
* **Apri Beta:** Previsto per il 12 novembre 2026. Si tratta di un’offerta di consenso, in cui devi attivare attivamente l’opzione invece di rinunciarvi attivamente.

  Lo spazio per le idee è disponibile in Produzione, Anteprima e negli ambienti Sandbox per tutti i clienti che soddisfano tutti gli altri requisiti.

* **Disponibilità generale:** Prevista per il 1° febbraio 2027.

## Requisiti di idoneità del prodotto

<!--section duplicated here: help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md-->

>[!NOTE]
>
>Non è necessario un accesso separato per accedere allo spazio ideazione. È immediatamente disponibile se è possibile accedere a Workfront se si dispone anche di Workfront Planning.
>
>Per ulteriori informazioni sull&#39;accesso necessario per utilizzare lo spazio ideazione, vedere [Accesso necessario per utilizzare lo spazio ideazione](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md).

Puoi accedere allo spazio Ideazione se l’organizzazione dispone dei seguenti diritti di accesso:

* Provider cloud:

  * Amazon Web Services (AWS)

    I provider Azure e GCP non sono supportati.

* Prodotti:

  * Adobe Workfront con Workfront Planning
  * CX Enterprise Coworker in Workfront

    >[!IMPORTANT]
    >
    >CX Enterprise Coworker non è attualmente disponibile per le organizzazioni del settore sanitario, finanziario o di altri settori con dati sensibili.
    >
    >L’Assistente IA è disponibile per queste organizzazioni, ma lo spazio Ideazione non è disponibile per i clienti Workfront che non dispongono di Collaboratore.

* Pacchetti Adobe: <!--Et wanted the Coworker added to these-->

  * Durante il rilascio di Open Beta (a partire dal 12 novembre 2026), è necessario disporre dei seguenti elementi:

    * Pacchetto del flusso di lavoro di Adobe Workfront con un pacchetto di pianificazione di Workfront con Adobe CX Enterprise Coworker attivato

  * Dopo il rilascio della disponibilità generale (previsto per il 1° febbraio 2027), potrebbe verificarsi una delle seguenti situazioni:

    * Un pacchetto Adobe Workfront Workflow con un pacchetto Workfront Planning
    * Adobe Workfront Planning come prodotto standalone

    Entrambi i pacchetti devono avere Adobe CX Enterprise Coworker attivato

* Licenza Adobe Workfront:

  * Amministratori di Workflow e di Planning System o utenti con licenza Standard

Per ulteriori informazioni, vedere [Accesso necessario per utilizzare lo spazio ideazione](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md).

<!--not required anymore: * Adobe GenStudio for Performance Marketing-->

<!-- only required for closed beta, see below: * Adobe Customer Journey Analytics-->

<!--
No longer required or recommended, per Et:

In addition to above requirements, you must also meet the following criteria to participate in the Closed Beta program: 

* Have an active Adobe Customer Journey Analytics (CJA) account with campaign tracking in place
* Have multi-channel campaigns with a repeatable planning process
* Actively use Workfront Planning for marketing operations
* Have at least one identified strategist or ideation user who will be the primary Ideation space user
-->

## Accesso allo spazio ideazione

Per accedere allo spazio ideazione:

1. Verifica di soddisfare i requisiti del prodotto come descritto nella sezione [Requisiti del prodotto](#product-requirements) in questo articolo.
1. Contatta il rappresentante del tuo account Adobe per esprimere interesse a partecipare a Closed Beta o a partecipare a Open Beta, quando sarà disponibile.

   Per impostazione predefinita, gli amministratori di sistema hanno accesso allo spazio ideazione e non possono rimuoverlo quando diventa disponibile in Open Beta. Possono attivarla per tutti gli altri utenti in uno qualsiasi dei seguenti ambienti:

   * Production
   * Anteprima
   * Sandbox personalizzate

1. In qualità di amministratore di sistema, eseguire le operazioni seguenti:

   * Attiva l’impostazione Coworker &amp; MCP Tools nelle preferenze di sistema per consentire l’accesso a Coworker per l’intera azienda.
   * Disattivare le impostazioni seguenti per gli utenti con licenza Standard nei loro livelli di accesso:
     * Disabilita il pannello CX Coworker in Workfront
     * Disabilita spazio di ideazione

   Per ulteriori informazioni sull’utilizzo dello spazio Ideazione, consulta anche i seguenti articoli:

   * [Accesso necessario per utilizzare lo spazio ideazione](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md)
   * [Crea record di Planning dalle descrizioni dello spazio ideazione](/help/quicksilver/planning/ideation/create-records-in-ideation-space-for-planning.md)
   * [Crea slip nello spazio ideazione](/help/quicksilver/planning/ideation/create-briefs-in-ideation-space.md)
1. Accettare il contratto Beta.

   Questo è un requisito durante il programma beta. Non puoi usare lo spazio di ideazione senza accettare i termini del programma beta.

   Quando si accetta il contratto, l&#39;utente lo fa per l&#39;utente e non per l&#39;organizzazione. Ogni utente deve accettare il contratto singolarmente.

1. (Consigliato) Identifica la tua prima campagna: una recente da aggiornare o una nuova iniziativa da creare da zero.

## Individuare lo spazio ideazione

Dopo aver verificato di avere accesso ai prodotti, ai pacchetti e al livello di accesso configurati, è possibile individuare lo spazio Ideation in più aree di Workfront e Workfront Planning.

>[!TIP]
>
>Non è possibile rimuovere l&#39;area spazio ideazione dal menu principale utilizzando un modello di layout.
>
>Per ulteriori informazioni sul blocco dell&#39;accesso allo spazio ideazione da parte di un utente, vedere [Accesso necessario per utilizzare lo spazio ideazione](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md).
>

Accedi allo spazio Ideazione nelle seguenti aree di Workfront:

* Nel menu principale di Workfront, aprendo l&#39;area spazio ideazione

  ![Area spazio ideazione nel menu principale](assets/ideation-space-area-icon-in-main-menu.png)

* In Workfront Planning, quando si aggiunge manualmente un nuovo record

  ![Spazio ideazione nell&#39;aggiunta di un nuovo record](assets/ideation-space-in-planning-new-record.png)

* In Workfront Planning, quando si modifica un record esistente

  ![Spazio ideazione nella pagina Dettagli record](assets/ideation-space-button-in-details-page.png)

>[!IMPORTANT]
>
>Il punto da cui viene avviato lo spazio di ideazione determina quale sarà la breve struttura. Esistono i seguenti scenari:
>
>* Quando viene avviato dal pulsante Nuovo record in Planning, il documento contiene gli stessi campi del tipo di record iniziale.
>
>* Quando viene avviata da un record esistente di Planning, la descrizione contiene gli stessi campi con gli stessi valori del record.
>
>* Quando la avvii dal menu principale di Workfront, la descrizione contiene campi e informazioni provenienti dai file caricati nell’area di lavoro.


## Spazio delle idee e Adobe CX Enterprise Coworker

Lo spazio Ideazione utilizza Adobe CX Enterprise Coworker come interfaccia di richiesta.

Gli utenti possono porre domande di follow-up e perfezionare una breve conversazione invece di ottenere un singolo risultato.

Quando un breve documento è associato a un record live di Workfront Planning, Coworker non lo sovrascrive in modo che il piano sottostante rimanga invariato. Il record viene sovrascritto solo quando si esporta il documento in Workfront Planning.

<!--
Previous intro but oped for the more direct one above: 
The Ideation space is a collaborative strategic marketing ideation tool for brand and product marketers to build stronger campaigns faster and with better team alignment. It grounds AI suggestions in real-marketing context — past briefs, performance data, audience insights, brand guidelines, and existing campaign assets — so results are relevant, not generic.

Ideation space works exclusively with the CX Enterprise Coworker for Workfront as the prompting agent for all its capabilities. 
-->

Di seguito sono riportate alcune delle funzionalità di Coworker utilizzate nello spazio Ideazione:

* Condurre analisi di simulazione per confrontare diversi temi, messaggi di campagna o testare la direzione strategica
* Carica documenti o approfondimenti social
* Accedi al contenuto web pertinente alla descrizione che stai creando
* Definire un obiettivo della campagna
* Ottieni un riepilogo delle informazioni sul pubblico
* Generare utenti tipo di pubblico
* Ideare i messaggi delle campagne
* Lavora in un’area di lavoro visiva di grandi dimensioni, utilizzando i prompt AI per generare testo, immagini, file, grafici e schede insight
* Organizza, rivedi ed espandi le schede per poi tradurle in resoconti delle campagne
* Collabora con più utenti che possono aggiungere idee, lasciare commenti su specifici elementi dell’area di lavoro o utilizzare note per idee a forma libera prima che venga finalizzata una breve descrizione
* Per l’utilizzo di Coworker in Ideation space, consigliamo le seguenti best practice:

  * **Specificare**. Le descrizioni più dettagliate delle campagne producono schede più pertinenti e basate su basi più solide.
  * **Verifica prima della finalizzazione**. Le risposte generate dall&#39;intelligenza artificiale possono essere imprecise, quindi controlla sempre **Sorgenti** su una scheda e conferma rispetto alle origini collegate prima di finalizzare un record.
  * **Combinazione di schede AI con record reali**. Trascina i record effettivi nello spazio ideazione.

## Pubblico e casi d’uso

Lo spazio Ideazione è progettato per gli esperti di marketing di prodotti e marchi responsabili della definizione della strategia delle campagne e della produzione dei resoconti delle campagne.

<!--
Too much: 

| Role | Primary job to be done |
|---|---|
| Brand Marketer | Identify messaging, trends, and cultural shifts that resonate with target audiences |
| Product Marketer | Launch insight-driven, culturally relevant campaigns that deliver business impact |
| Collaborators | Internal creative studios, external agencies, media planners/managers, and executives who need visibility into strategic direction |
-->

In qualità di responsabile dell&#39;area di lavoro, è possibile utilizzare lo spazio ideazione per creare record in Workfront Planning seguendo la procedura riportata di seguito.

* Creare un breve nello spazio Ideazione dopo averlo avviato da Planning, quando si inizia a creare o modificare record.
* Utilizza i prompt di IA per raccogliere i dettagli da altri record nel sistema o dal web e terminare la creazione delle descrizioni delle idee.
* Creare i tipi di record di Planning dalle descrizioni.
* Perfezionare i suggerimenti per le idee e aggiornare i tipi di record esistenti in Planning.

Di seguito sono riportati alcuni casi d’uso per l’utilizzo dello spazio ideazione:

* **Aggiorna una campagna precedente utilizzando le prestazioni cronologiche**

  * Ad esempio, puoi aggiornare le campagne esistenti per un nuovo trimestre, una nuova stagione o un nuovo momento di prodotto.
  * Questo produce un &quot;delta brief&quot; basato sulle prestazioni precedenti che delinea cosa rimane, cosa cambia e perché.

* **Crea una nuova campagna utilizzando le prestazioni cronologiche**

  * Ad esempio, puoi creare una campagna quando avvii un nuovo prodotto, segmento o iniziativa senza cronologia diretta della campagna.
  * Questo produce un nuovo resoconto attraverso l&#39;ideazione guidata, un mix di canali consigliato e le direzioni iniziali del concetto o del messaggio.

## Oggetti generati dallo spazio ideazione

Puoi usare lo spazio Ideazione per creare un brainstorming e formulare idee che in seguito potrai convertire in elementi importanti per il flusso di lavoro.

Lo spazio Ideazione prende tutte le tue idee e informazioni da fonti interne o esterne (web) e crea un breve. Dopo aver stabilito che il documento è completo, è possibile esportarlo nei seguenti file o oggetti:

* Uno dei seguenti formati di file: PDF, Word, PowerPoint, Powerpoint, modello
* Un record di Planning

  È possibile esportare un documento in un record di Planning solo quando si accede allo spazio di ideazione da Workfront Planning o quando in precedenza era stato connesso un record di Planning a un documento di ideazione.

<!--
**************** CONSIDER INCLUDING THIS INFORMATION FROM JESH BARLOW ABOUT COWORKER IN CATALYZE?? - https://adobecorpdev.slack.com/archives/C091C0Y735W/p1788917610365089?thread_ts=1788917251.550099&cid=C091C0Y735W

Catalyze Coworker needs — panel inside Catalyze, not a rail from Unified ShellWhy this matters. Catalyze is AI-first. You can't use it without a prompt, so the prompting surface can't be something you open and close from Unified Shell. Coworker's rail was built to bolt onto apps that already work fine without AI. We need the opposite.

What we need

* Coworker embedded as a panel inside Catalyze (the Photoshop/Illustrator model), always present, minimized or expanded, never fully closeable.
* Not the Unified Shell rail that slides in, pushes the app, and only opens and closes from the shell.
* Quick terminology flag, since Coworker inverts it. By "panel" we mean embedded in the app. Their team uses "panel" for the shell version, so we have to be explicit every time.


Must-haves

* Minimized and expanded prompt bar states that live inside Catalyze, not tied to the shell.
* Minimize, never close. There's no state where the prompt disappears.
* Full UI control over how the prompt behaves.
* Headless Coworker so the panel can always sit on the canvas.


Where it stands (Aug 20 Shell/Catalyze sync with Stephen Gould)

* Headless is technically possible. Coworker can be hosted in Catalyze's own front-end.
* But Horia's team has no capacity to build or own an in-app rail. Deeper embedding means Catalyze eng builds the panel and owns it going forward.
* The open question is ownership, one-time integration vs owning the panel long-term. Still unresolved, and it's the thing that decides this.


Worth noting

* Experience Workspace and Brand Visibility (AM) already run Coworker without the shell, so headless isn't net-new. Let's learn how they did it before anyone calls it infeasible.
* Next step everyone agreed on is getting clarity from Horia's team and Joshua on rail ownership.

*************************************
-->

<!--
## Additional resources

* [Adobe Workfront Campaign Planning](https://business.adobe.com/it/products/workfront/campaign-planning.html)
* [Adobe Workfront Planning documentation](/help/quicksilver/planning/planning-information.md)
* [Adobe GenStudio Overview](https://business.adobe.com/it/products/genstudio.html)
* [Adobe Customer Journey Analytics](https://business.adobe.com/it/products/adobe-analytics/customer-journey-analytics.html)

-->

<!--

Not sure if we should disclose this: 

## The problem the Ideation space solves

Before the Ideation space, campaign strategy relied on two slow, manual processes:

- **Gathering insights** — fragmented, time-consuming, and difficult when no prior audience data exists
- **Aligning stakeholders** — without a shared, data-backed "hook," executives, creatives, and channel partners often work from different assumptions, causing rework and delays

The Ideation space automates insight synthesis and generates a structured brief that gives everyone a shared starting point.
-->

<!--
## What's included, phase by phase

| Phase | Timeline | What's included |
|---|---|---|
| Closed Beta | July 2026 | Limited customers/users/campaigns; core agent skills (strategy framing, messaging ideation, audience definition, data ingestion, brief generation); CJA data integration |
| Open Beta | ~Sept 2026 (planned) | Quality/performance improvements; CJA integration refinements; Workfront Planning handoff; data visualization; Planning workspace structure ingestion; Unity/Conversational UI integration |
| General Availability | H2 2026 (planned) | Bring Your Own Data Source (BYODS); Workfront/Workfront Planning data integration; audience data integration; social data integration; workflow ingestion; strategy testing capabilities |

At GA, the Ideation space is also expected to be accessible through the GenStudio Home conversational UI, running as part of Adobe's Agent Orchestrator suite of agents.
-->