---
title: Utilizzare Compilazione modulo basato su IA per compilare una richiesta utilizzando prompt o documenti
content-type: reference
description: È possibile utilizzare l’intelligenza artificiale per compilare automaticamente i campi della richiesta immettendo un prompt o fornendo un documento.
author: Alina, Becky
feature: Get Started with Workfront
exl-id: 4a22f9ea-c9ee-4947-8683-9989c54903b1
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Z2t6RQBsQZK6MNRd3w2gWEY8k9YU48Jsco7pev7papM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1875'
ht-degree: 5%
---
# Utilizzare Compilazione modulo basato su IA per compilare una richiesta utilizzando prompt o documenti

>[!IMPORTANT]
>
>Per utilizzare questa funzionalità, l’organizzazione deve soddisfare i requisiti per utilizzare l’Assistente di intelligenza artificiale di Workfront. Per informazioni dettagliate, vedere [Prerequisiti per l&#39;Assistente IA](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant).
>
>A partire da settembre 2026, IA Assistant passerà a CX Enterprise Coworker, un’interfaccia di conversazione per il lavoro svolto.
>
>Attualmente coworking non è disponibile per le organizzazioni del settore sanitario, finanziario o di altri settori con dati sensibili.
>
>L’Assistente IA è disponibile per queste organizzazioni, se hanno accettato il contratto di intelligenza artificiale prima del lancio di CX Enterprise Coworker.
>
>L’Assistente IA non sarà disponibile dopo il 15 aprile 2027.
>
>Per informazioni su Coworker, vedere [Panoramica di CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

Il riempimento del modulo AI può essere utile per compilare automaticamente i campi della richiesta in base a un prompt inserito. Può anche compilare i campi in base alle seguenti informazioni aggiunte al prompt:

* Un messaggio e-mail
* Documenti caricati
* Un collegamento a un progetto, un’attività o un problema.

Puoi approvare o rifiutare questi suggerimenti prima di inviare la richiesta.

Questa funzionalità è disponibile quando si crea una richiesta nell&#39;area Richieste Workfront, sia per le richieste di Workfront che per quelle di Workfront Planning.

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacchetto Adobe Workfront o Workflow</td> 
   <td> <p>Qualsiasi </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licenza di Adobe Workfront</td> 
   <td> <p>Collaboratore o successiva</p>
   <p>Richiedente o successiva</p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurazioni del livello di accesso</td> 
   <td> <p>Modifica l'accesso alle Issues</p>  </td> 
  </tr> 
   <td role="rowheader">Autorizzazioni sugli oggetti</td> 
   <td><p>Accesso per aggiungere richieste a una coda di richieste</p> <p>Visualizza o autorizzazioni superiori per la richiesta esistente</p> <p>Per informazioni sulla configurazione di una coda richieste, vedere <a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">Creare una coda richieste</a>. </p> </td> 
  <tr>
  </tr>
 </tbody> 
</table>

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Prerequisiti

Per utilizzare il riempimento modulo basato su IA per compilare una richiesta utilizzando un prompt o un documento, **tutti** i seguenti elementi devono essere applicati:

* La tua organizzazione deve disporre di un pacchetto Select, Prime o Ultimate Workfront o Workflow
* Le seguenti impostazioni devono essere state abilitate prima del lancio di CX Coworker nel settembre 2026. Le impostazioni seguenti non sono più disponibili. Se desideri abilitarli per la tua organizzazione, contatta il rappresentante del tuo account Workfront:
  * L’amministratore di Workfront deve aver firmato il contratto Adobe Gen AI per la tua organizzazione

    Per ulteriori informazioni sulla firma del contratto, consulta [Firmare il contratto di Adobe Gen AI](/help/quicksilver/ai-in-workfront/ai-assistant/sign-adobe-gen-ai-agreement.md).
  * L’amministratore di Workfront deve aver abilitato l’Assistente AI nelle impostazioni di sistema della tua organizzazione

    Per ulteriori informazioni sull&#39;abilitazione dell&#39;Assistente di intelligenza artificiale nelle impostazioni di sistema, vedere [Attivare o disattivare l&#39;Assistente di intelligenza artificiale](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md).

## Considerazioni durante l’utilizzo del riempimento del modulo basato sull’intelligenza artificiale

Quando utilizzi il riempimento del modulo basato su AI, tieni presente quanto segue

* Il riempimento del modulo AI non sovrascrive i campi già compilati.
* Gli utenti non ricevono suggerimenti di dati a cui non hanno altrimenti accesso.
* I campi che dipendono dai dati calcolati non sono supportati. Ad esempio, se il campo A è un campo calcolato e le opzioni del campo B sono derivate dal campo A, il riempimento del modulo non può compilare automaticamente il campo B.

<!--
* Files that you use in Form Fill powered by AI are uploaded to Azure storage for 24 hours. This is necessary for document processing. 
* All files uploaded to Azure are currently stored in US Azure clusters for the 24 hour storage window. 
-->

## Abilita il riempimento del modulo basato sull’intelligenza artificiale per la tua organizzazione

>[!NOTE]
>
>Il riempimento dei moduli basato su IA è abilitato a livello di organizzazione e non può essere abilitato o disabilitato per utenti o livelli di accesso specifici.

Per informazioni, vedere [Configurare le preferenze di sistema](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md).

<!--

This should point to the System Preferences article, since it's not a user function: 

1. Click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon-left-nav.png) in the upper-left corner, then click **[!UICONTROL Setup]** ![Setup icon](/help/_includes/assets/gear-icon-setup.png).
1. Click **System**, then under System, click **Preferences**.
1. In the AI preference section, turn on the **Enable AI** setting.
1. Turn on the **AI Form Fill** setting.
1. To disable Form Fill powered by AI, turn off **AI Form Fill**.

-->

## Ottieni suggerimenti da un prompt di testo

Il riempimento del modulo AI può suggerire valori di campo in base a testo come le e-mail. Si incolla in un blocco di testo e Workfront elabora il testo per suggerire i valori dei campi in base al testo.

Ad esempio, se l’e-mail include &quot;Questa è in scadenza il 1° giugno&quot; e il modulo di richiesta ha un campo per la data di scadenza, il campo Compilazione modulo AI consiglierebbe 1 giugno per tale valore di campo.

Durante la compilazione di un modulo, Workfront controlla anche le richieste precedenti per contesti simili. Ad esempio, se il prompt indica che la richiesta è per un determinato client, Workfront può individuare e immettere automaticamente l’indirizzo di fatturazione per tale client, in base alle richieste precedenti.

È possibile incollare il testo da applicare all&#39;intero modulo o a una singola sezione del modulo.

Per utilizzare i suggerimenti basati su un prompt di testo incollato:

1. Inizia a creare una richiesta.

   Per istruzioni, vedere [Creare e inviare richieste](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. Per applicare il prompt di testo all&#39;intero modulo, fare clic sull&#39;icona IA ![Icona IA](assets/request-prompt-icon.png) sotto il nome del modulo.

   Oppure

   Per applicare il prompt di testo per una singola sezione, fai clic sull&#39;icona IA ![icona IA](assets/request-prompt-icon.png) accanto al nome della sezione.

1. Incollare il testo nella casella del prompt.
1. Fai clic su **Compila il modulo**.

   Workfront genera suggerimenti per il modulo.
1. Per ogni suggerimento di campo, selezionare **Accetta** o **Rifiuta** per il campo.

   ![Accetta o rifiuta suggerimento](assets/accept-reject-suggestion.png)

   Oppure

   Select **Accetta tutti** o **Rifiuta tutti** nella parte superiore della pagina per accettare o rifiutare tutti i suggerimenti.

   >[!NOTE]
   >
   >Eventuali suggerimenti non rivisti verranno accettati automaticamente quando invii la richiesta.
1. Fai clic su **Invia** per inviare la richiesta.

### Esempi di prompt di testo

Questi esempi mostrano i prompt per vari modi in cui l’intelligenza artificiale può fare riferimento ad altri progetti.

#### Riferimento a una campagna cliente passata

>[!BEGINSHADEBOX]

Crea una richiesta di campagna simile a quella fatta per il lancio del secondo trimestre (società cliente), ma questa volta per la divisione Automotive. Mantenere lo stesso set di risultati finali e lo stesso profilo di pubblico.

>[!ENDSHADEBOX]

#### Basato su un progetto esistente

>[!BEGINSHADEBOX]

Utilizza la stessa configurazione adottata per l’avvio del progetto (nome progetto) la scorsa primavera. Voglio eseguire una campagna pubblicitaria digitale indirizzata allo stesso pubblico esecutivo, ma con date aggiornate per questo trimestre.

>[!ENDSHADEBOX]

#### Riutilizzo di uno stile da un risultato finale passato

>[!BEGINSHADEBOX]

Prepara una richiesta simile alla campagna di promozione estiva (società cliente) che abbiamo eseguito l’anno scorso. Concentrati sugli asset dei social media, mantieni lo spagnolo come lingua principale e regola il budget a 75.000 dollari.

>[!ENDSHADEBOX]

#### Espansione su un tipo di campagna precedente

>[!BEGINSHADEBOX]

Prendi come riferimento la campagna della serie di webinar (nome della campagna) dal primo trimestre. Voglio lo stesso flusso di lavoro di registrazione e le stesse risorse, ma questa volta l&#39;argomento è &quot;IA in Financial Planning&quot; e il pubblico è composto da giovani professionisti.

>[!ENDSHADEBOX]

#### Ripetizione di una richiesta per un prodotto diverso

>[!BEGINSHADEBOX]

Imposta una richiesta di campagna come il progetto di rebranding (società cliente) gestito da, ma sostituisci con (nuova società cliente) come cliente. Mantenere tutti i servizi forniti allineati al branding aziendale.

>[!ENDSHADEBOX]

#### Stile narrativo con riferimenti impliciti

>[!BEGINSHADEBOX]

Stiamo pianificando una campagna simile agli annunci sociali per le feste che abbiamo fatto l&#39;anno scorso. Il budget dovrebbe essere di circa 50.000, l’obiettivo è la generazione di lead e i risultati finali dovrebbero includere le risorse Instagram e TikTok.

>[!ENDSHADEBOX]


## Ottieni suggerimenti in base a un documento caricato

Il riempimento di un modulo basato sull’intelligenza artificiale può compilare una richiesta utilizzando i prompt o può suggerire valori di campo in base a un documento caricato.

Questo tipo di suggerimento controlla anche le richieste precedenti per contesti simili. Ad esempio, se il prompt indica che la richiesta è per un determinato client, Workfront può individuare e immettere automaticamente l’indirizzo di fatturazione per tale client, in base alle richieste precedenti.

### Guardrail di caricamento documenti

#### Tipi di file supportati

Sono supportati i seguenti tipi di file:

<table>
<tr style="border: 0;">
<td>
<ul>
<li>BMP</li>
<li>DOC</li>
<li>DOCX</li>
<li>GIF</li>
<li>JPEG</li>
<li>ODP</li>
</ul>
</td>
<td>
<ul>
<li>ODS</li>
<li>ODT</li>
<li>PDF</li>
<li>PNG</li>
<li>PPT</li>
<li>PPTX</li>
</ul>
</td>
<td>
<ul>
<li>RTF</li>
<li>TIFF</li>
<li>TXT</li>
<li>WEBP</li>
<li>XLS</li>
<li>XLSX</li>
</ul>
</td>
</tr>
</table>

#### Dimensione file supportata

Ogni file può avere dimensioni fino a 100 MB

#### Numero di file

È possibile caricare fino a 50 file (pagine, diapositive o fogli).

>[!IMPORTANT]
>
>I documenti vengono convertiti in una serie di immagini, ognuna delle quali viene considerata un file separato.
>
>Ad esempio, è possibile caricare un PowerPoint con 50 diapositive o 5 documenti Word, ciascuno con 10 pagine.

#### Tipi di campo supportati

I tipi di campo di Workfront determinano se un determinato campo può essere compilato automaticamente.

<table>
<tr>
<td><b>Il riempimento del modulo </b><br> supportato con IA può essere compilato</td>
<td><b>Non supportato</b> <br>Il riempimento del modulo basato sull'intelligenza artificiale non viene compilato</td>
</tr>
<tr>
<td>
<ul>
<li>Testo su riga singola</li>
<li>Area di testo o paragrafo</li>
<li>Campo data</li>
<li>Casella di controllo</li>
<li>Pulsanti di scelta</li>
<li>Menu a discesa per singolo e più Select</li>
<li>Ricerca esterna</li>
<li>Ricerca interna</li>
<li>Riferimenti</li>
<li>Campi incorporati di Workfront Planning</li>
</ul>
</td>
<td><li>Automatico</li>
</ul>
</td>
</tr>
</table>

#### Altre best practice

Quando si carica un documento in AI Form Fill (Compila modulo IA), considera quanto segue:

* Il riempimento del modulo AI è attualmente ottimizzato per l’alfabeto latino.
* È consigliabile utilizzare una dimensione di testo di 8 punti o superiore.
* Il riempimento del modulo AI può presentare difficoltà con le immagini del documento, ad esempio immagini ruotate o distorte, grafici e conteggio o utilizzo di motivi spaziali sugli oggetti nelle immagini.
* Come sempre, si consiglia di verificare la precisione dei risultati prima di inviare la richiesta.

### Caricare un documento per compilare automaticamente una richiesta

È possibile caricare un documento da applicare all&#39;intero modulo o a una singola sezione del modulo.

1. Inizia a creare una richiesta.

   Per istruzioni, vedere [Creare e inviare richieste](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. Per applicare il documento all&#39;intero modulo, fare clic sull&#39;icona IA ![Icona IA](assets/request-prompt-icon.png) sotto il nome del modulo.

   Oppure

   Per applicare il documento a una singola sezione, fai clic sull&#39;icona IA ![icona IA](assets/request-prompt-icon.png) accanto al nome della sezione.

1. Fai clic su **Carica file**, quindi seleziona il file dal file manager.

   Oppure

   Trascina il documento dal gestore di file nella casella **Carica file nel modulo di richiesta di compilazione automatica**.
1. Fai clic su **Compila il modulo** o **Compila la sezione**.

   Workfront genera suggerimenti per il modulo.
1. Per ogni suggerimento di campo, selezionare **Accetta** o **Rifiuta** per il campo.

   ![Accetta o rifiuta suggerimento](assets/accept-reject-suggestion.png)

   Oppure

   Select **Accetta tutti** o **Rifiuta tutti** nella parte superiore della pagina per accettare o rifiutare tutti i suggerimenti.

   >[!NOTE]
   >
   >Eventuali suggerimenti non rivisti verranno accettati automaticamente quando invii la richiesta.
1. Fai clic su **Invia** per inviare la richiesta.

### Aggiungere un collegamento a un altro oggetto per compilare automaticamente una richiesta

È possibile aggiungere un collegamento a un progetto, un&#39;attività o un problema esistente alla richiesta di applicazione all&#39;intero modulo o a una singola sezione del modulo.

1. Passare a un progetto, attività o problema di cui si desidera includere le informazioni in una nuova richiesta e copiare negli Appunti il collegamento dell&#39;oggetto dalla riga dell&#39;indirizzo del browser.

   Il progetto, l&#39;attività o il problema deve trovarsi nella stessa istanza di Workfront della richiesta.

1. Inizia a creare una richiesta.

   Per istruzioni, vedere [Creare e inviare richieste](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. Per applicare le informazioni di un oggetto collegato all&#39;intero modulo, fare clic sull&#39;icona **IA** ![IA](assets/request-prompt-icon.png) sotto il nome del modulo.

   Oppure

   Per applicare le informazioni dell&#39;oggetto collegato a una singola sezione, fare clic sull&#39;icona **IA** ![IA](assets/request-prompt-icon.png) accanto al nome della sezione.

1. Inizia ad aggiungere il prompt, quindi incolla il collegamento copiato dal progetto, dall&#39;attività o dal problema nella finestra del prompt.
1. (Condizionale) Fare clic su **Applica al modulo** o **Applica alla sezione**.
1. Fai clic su **Compila il modulo** o **Compila la sezione**.

   Workfront genera suggerimenti per il modulo.
1. Per ogni suggerimento di campo, fare clic sulle icone **Accetta suggerimento** o **Rifiuta suggerimento** per il campo.

   ![Accetta o rifiuta suggerimento](assets/accept-reject-suggestion.png)

   Oppure

   Select **Accetta tutti** o **Rifiuta tutti** nella parte superiore della pagina per accettare o rifiutare tutti i suggerimenti.

   >[!NOTE]
   >
   >Eventuali suggerimenti non rivisti verranno accettati automaticamente quando invii la richiesta.
1. Fai clic su **Invia** per inviare la richiesta.

## Risoluzione dei problemi

Se non ricevi i suggerimenti previsti, la causa potrebbe essere una delle seguenti:

* È necessario disporre di almeno un mese di dati della richiesta nel sistema prima che possa suggerire valori di campo da richieste precedenti.
* Potresti non aver seguito i guardrail di caricamento del documento durante il caricamento di un documento da cui estrarre i suggerimenti. Per ulteriori informazioni, vedi [Guardrail di caricamento documenti](#document-upload-guardrails) in questo articolo.
* Il riempimento di un modulo IA può riempire un valore di un campo di ricerca esterno. Tuttavia, se il campo di ricerca esterno ha una dipendenza da un campo formula, l’IA non può recuperare le opzioni del campo in modo accurato e non compilerà tale valore di campo.


