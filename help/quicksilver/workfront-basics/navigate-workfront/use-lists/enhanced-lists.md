---
navigation-topic: get-started-with-workfront
title: Usa elenchi avanzati
description: Gli elenchi avanzati utilizzano un formato tabella per la visualizzazione delle voci di elenco e hanno un aspetto diverso rispetto agli elenchi standard.
author: Lisa
feature: Get Started with Workfront
exl-id: 4c25ed54-b147-4fd3-8d00-6f1ba61bbd38
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/2h2QsF799S3w-QTA1sswerywOQvdO9uWZppf5Y-tZvk'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0765c0f585fe3ac1f055d601ce2aa21fbe2da3d1
workflow-type: tm+mt
source-wordcount: '4295'
ht-degree: 1%
---
# Utilizzare gli elenchi avanzati

{{preview-fast-release-general}}

In alcune aree di Adobe Workfront sono disponibili elenchi avanzati. Questi elenchi utilizzano un formato tabella per la visualizzazione delle voci di elenco e hanno un aspetto diverso rispetto agli elenchi standard. È stata migliorata anche la gestione delle viste, inclusi filtri, raggruppamenti, gestione delle colonne e ricerca.

Per informazioni sugli elenchi standard, vedere [Introduzione agli elenchi in Adobe Workfront](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/view-items-in-a-list.md).

>[!NOTE]
>
>Ogni elenco avanzato può essere configurato in modo diverso per aiutarti a visualizzare i dati necessari. Ogni elenco non utilizzerà tutte le funzioni descritte in questo articolo e alcuni elenchi potrebbero avere funzioni specializzate che si applicano solo a tale elenco.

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
   <td>
   <p>Collaboratore o successiva</p>
   <p>Richiedente o successiva</p></td>
  </tr>
 </tbody> 
</table>

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Oggetti che utilizzano elenchi avanzati

Di seguito sono riportati alcuni tipi di elenchi di oggetti di Workfront che utilizzano il formato elenco avanzato e alcune delle aree in cui vengono visualizzati per impostazione predefinita quando si dispone dei diritti per visualizzare l&#39;oggetto.

>[!NOTE]
>
>Questo elenco non è completo. Ciascuno di questi elenchi di oggetti può essere visualizzato anche in un report o in un dashboard. Ad esempio, un rapporto Richieste o un dashboard che contiene un rapporto Richieste visualizza anche un elenco di richieste.

| Elenco Workfront | Posizione dell&#39;elenco di oggetti |
| --- | --- |
| Priorità | <ul><li>Home > seleziona l’icona Priorità nel menu a sinistra</li><li>Menu principale > Priorità</li></ul> |
| Elenco delle richieste | <ul><li>Menu principale > Richieste (solo nuova esperienza)</li><li>Widget Richieste personali sulla Home</li></ul> |
| Elenchi di stati, priorità, gravità, condizioni e tassi di cambio in Configurazione | <ul><li>Configurazione > Preferenze progetto > Stati</li><li>Configurazione > Preferenze progetto > Priorità</li><li>Configurazione > Preferenze progetto > Gravità</li><li>Configurazione > Preferenze progetto > Condizioni</li><li>Imposta > Preferenze progetto > Tassi di cambio</li></ul> |
| Elenchi di azioni e campi tracciati nei feed di aggiornamento | <ul><li>Configurazione > Interfaccia > Aggiorna feed > scheda Campi tracciati</li> <li>Configurazione > Interfaccia > Aggiorna feed > scheda Azioni</li></ul> |
| Elenco delle scorecard | Configurazione > Scorecard |
| Elenco dei tipi di rischio | Imposta > Tipi di rischio |
| Elenco di mansioni e tariffe su una scheda tariffe | Imposta > Schede tariffa > seleziona una scheda tariffa > Ruoli e tassi mansione |
| Elenco delle località | Configurazione > Posizioni |
| Elenco delle traduzioni | Configurazione > Localizzazione |
| Elenchi di integrazioni | <ul><li>Configurazione > Documenti > Integrazione con SharePoint</li><li>Configurazione > Documenti > Integrazione personalizzata</li><li>Configurazione > Documenti > Experience Manager Assets</li></ul> |
| <span class="preview">Elenco dei modelli di layout</span> | <span class="preview">Configurazione > Interfaccia > Modelli layout</span> |
| <span class="preview">Elenco delle notifiche degli eventi</span> | <ul><li><span class="preview">Configurazione > E-mail > Notifiche > Notifiche evento</span></li><li><span class="preview">Pagina dettagli gruppo > Notifiche evento</span></li></ul> |
| Elenco dei rapporti | Menu principale > Rapporti (**Utilizza cartelle condivisibili** deve essere attivato) |
| Elenchi di argomenti di coda, gruppi di argomenti e regole di routing | <ul><li>Progetto o Modello > Argomenti coda</li><li>Progetto o Modello > Gruppi di argomenti</li><li>Progetto o Modello > Regole ciclo</li></ul> |
| Elenco di snapshot | Progetto > Snapshot |
| Elenco delle risorse per la fatturazione | Progetto > Risorsa per fatturazione |
| Elenco dei predecessori | Configurazione > Task o Template Task > Predecessori |
| Nuove assegnazioni avanzate per un&#39;attività | Task > Assegnazioni > Avanzato |
| Visualizzazione di tutte le versioni di un documento | Progetto > Documenti > Dettagli documento > Tutte le versioni |
| Visualizzazione amministrazione bacheche | Bacheche > Visualizzazione amministratore |
| Documenti sull’archiviazione cloud di Adobe | Progetto, attività, problema, portfolio, programma, modello, attività modello > Documenti |
| Elenchi di piani scenario <!--and initiatives--> | Menu principale > Scenari |
| Elenchi di profili di schede orario e tipi di ore | <ul><li>Configurazione > Schede orario e ore > Profili scheda orario</li><li>Configurazione > Schede orario e ore > Tipi di ore</li></ul> |

<!--
| Lists of goals and progress indicators | <ul><li>Main Menu > Goals</li><li>Main Menu > Goals > Progress Indicators</li></ul> |
| <span class="preview">List of iterations</span> | <span class="preview">Team > Iterations</span> |
| <span class="preview">List of risks on a project</span> | <span class="preview">Project > Risks</span> |
| <span class="preview">List of schedules</span> | <span class="preview">Setup > Schedules</span> |
| <span class="preview">List of group schedules</span> | <span class="preview">Setup > Groups > Group > Schedules</span> |
| <span class="preview">List of access levels</span> | <span class="preview">Setup > Access Levels</span> |
| <span class="preview">List of Email Templates</span> | <span class="preview">Setup > Email > Notifications > Email Templates</span> |
| <span class="preview">List of Reminder Notifications</span> | <span class="preview">Setup > Email > Notifications > Reminder Notifications</span> |
| <span class="preview">List of Expense Types</span> | <span class="preview">Setup > Expense Types</span> |
| <span class="preview">List of Billing records for a project</span> | <span class="preview">Project > Billing records</span> |
| <span class="preview">List of Milestone Paths</span> | <span class="preview">Setup > Processes > Milestone Paths</span> |
-->
<!--
| List of expense types | Setup > Expense Types |
| List of rate cards | Setup > Rate Cards |
-->


<!--

| <span class="preview">List of layout templates</span> | <ul><li><span class="preview">Setup > Interface > Layout Templates</span></li><li><span class="preview">Group Detail page > Layout Templates</span></li></ul> |

Under Locations?
| <span class="preview">Lists of timesheet profiles and hour types</span> | <span class="preview"><ul><li>Setup > Timesheets and Hours > Timesheet Profiles</li><li>Setup > Timesheets and Hours > Hour Types</li></ul></span> |

Last, under Scenario Planner
| <span class="preview">Lists of goals and progress indicators</span> | <ul><li><span class="preview">Main Menu > Goals</span></li><li><span class="preview">Main Menu > Goals > Progress Indicators</span></li></ul> |

-->

## Aggiungere elementi a un elenco avanzato

>[!NOTE]
>
>Non tutti gli elenchi avanzati dispongono di tutti gli elementi descritti in questa sezione.

A seconda dell’elenco avanzato che stai visualizzando, effettua una delle seguenti operazioni:

1. Fai clic sul pulsante blu **Nuovo** o **Aggiungi** in alto a destra nell&#39;elenco. Questa opzione consente di aprire una finestra di dialogo in cui è possibile immettere informazioni. I dati vengono salvati come nuova riga nella tabella.

   Oppure

1. Fai clic su **Nuova riga** in fondo all&#39;elenco. Questa opzione aggiunge una nuova riga alla tabella. Fare doppio clic in una cella per immettere le informazioni in essa contenute. Ogni cella rappresenta un campo per la voce di elenco. I campi devono esistere prima che vengano visualizzati nell&#39;elenco.

   Gli elenchi avanzati supportano i seguenti tipi di campi:

   * Testo a riga singola: è possibile immettere informazioni alfanumeriche limitate.
   * Numero: è necessario immettere le informazioni in un formato numerico.
   * Divisa: è necessario immettere le informazioni in un formato numerico preceduto da un simbolo di divisa.
   * Data: utilizza il calendario per selezionare una data.
   * Data e ora: utilizza il calendario per selezionare una data e un’ora.
   * Menu a discesa a selezione singola o multipla: selezionare una o più opzioni da un menu a discesa. Se supportate in un elenco, puoi creare nuove opzioni direttamente dal menu a discesa quando non viene trovato alcun risultato.
   * Automatico: digitare il nome di un oggetto esistente (ad esempio, il nome di un gruppo o di un progetto) e sceglierlo dall&#39;elenco dei suggerimenti.
   * Paragrafo: è possibile inserire più righe di informazioni alfanumeriche.
   * Assegnatario (uno o più): selezionare uno o più utenti come assegnatari della voce di elenco.
   * Selettore colore: scegli un colore dal selettore oppure digita un codice come Esadecimale o RGB.

   I campi a discesa Assegnatario, Selezione singola e Selezione multipla supportano i seguenti comandi da tastiera:

   * Utilizzare le frecce su e giù della tastiera per spostarsi nell&#39;elenco degli elementi.
   * Premere la barra spaziatrice per selezionare un elemento.
   * Premere il tasto Canc per rimuovere un elemento selezionato.

   >[!NOTE]
   >
   >Ogni tipo di campo ha le proprie opzioni di modifica. Alcuni campi potrebbero essere di sola lettura.
   >
   >Non tutti gli elenchi supportano tutti i tipi di campo.

![Esempio di elenco avanzato](assets/glist-exchange-rates.png)

## Modifica elementi in linea

Alcuni elenchi avanzati consentono di modificare gli oggetti in linea. Quando si modificano le informazioni sugli oggetti visualizzati in un elenco, l&#39;oggetto viene aggiornato immediatamente.

Nell&#39;elenco:

1. Individua l’elemento da modificare, quindi fai clic su in qualsiasi campo dell’elenco.
1. Modificare le informazioni contenute in questa cella, quindi premere Invio.
1. Premere Tab per passare alla successiva cella modificabile.
1. Dopo aver modificato tutte le celle, premere Invio per salvare le modifiche.

![Modifica elenco avanzato in linea](assets/edit-enhanced-list-inline.png)

## Modificare gli elementi utilizzando la barra delle azioni

È possibile utilizzare la barra delle azioni di un elenco avanzato per modificare gli elementi dell&#39;elenco. Non tutte le barre delle azioni includono le stesse opzioni. Inoltre, alcuni elenchi potrebbero non consentirti di selezionare elementi e la barra delle azioni non è disponibile.

1. Select la casella di controllo accanto a un elemento in un elenco avanzato.

   La barra delle azioni viene visualizzata nella parte inferiore dello schermo.

   >[!NOTE]
   >
   >A seconda dell&#39;elenco che si modifica, è possibile selezionare uno o più elementi per utilizzare la barra delle azioni.

1. Fai clic su un’azione sulla barra per modificare gli elementi. Di seguito sono riportati alcuni esempi di azioni che è possibile scegliere:

   * Visualizzazione
   * Modifica
   * Elimina
   * Copia
   * Sposta nella cartella
   * Condividi

   Se non è disponibile alcuna azione per l&#39;elemento selezionato, sulla barra delle azioni viene visualizzato &quot;Nessuna azione disponibile&quot;.

   ![Esempio di barra delle azioni](assets/glist-action-bar-statuses.png)

1. Passa il puntatore del mouse sul campo principale di una voce di elenco, quindi fai clic sul menu **Altro** ![Icona altro menu](assets/more-icon.png) per visualizzare ulteriori azioni. Alcune azioni possono essere specifiche per tale elenco.

   >[!TIP]
   >
   >Il campo principale viene visualizzato nella prima colonna dell’elenco.

   ![Altro esempio di menu](assets/glist-more-menu-priorities.png)

## Personalizza colonne

A seconda degli oggetti visualizzati in un elenco avanzato, è possibile nascondere, visualizzare o riordinare le colonne dell&#39;elenco.

1. Fai clic su **Colonne** sopra l&#39;elenco.

   ![Visualizza esempio colonne](assets/display-columns-090126.png)

1. Utilizza i pulsanti per visualizzare o nascondere le colonne nell’elenco.

   È possibile cercare una colonna nella casella di ricerca.

1. Per riordinare le colonne, fare clic sull&#39;icona **Trascina** ![Trascina icona](assets/drag-icon.png) e spostare una colonna nella posizione desiderata. Lo spostamento delle colonne determina la modifica automatica dell&#39;elenco.

   >[!NOTE]
   >
   >Il campo principale è la prima colonna dell&#39;elenco. È fisso nella prima posizione e non è possibile modificarne la colonna. Se il numero di colonne è elevato, il campo principale viene bloccato a sinistra e quando scorri orizzontalmente lo visualizzerai sempre.
   >
   >L&#39;icona accanto al nome di un campo mostra il tipo di campo, ad esempio testo o campo data.

   Un indicatore viene visualizzato sul pulsante **Colonne** quando le colonne sono nascoste. L&#39;indicatore non viene visualizzato quando si riordinano le colonne.

   ![Indicatore per colonne nascoste](assets/glist-columns-hidden-indicator.png)

   Alcuni elenchi consentono inoltre di trascinare e rilasciare le colonne nell’ordine desiderato.

### Rinomina colonne

Alcune colonne consentono di salvare un nome personalizzato per il titolo della colonna.

1. Passa il puntatore del mouse sulla colonna, quindi fai clic sulla freccia giù e seleziona **Rinomina**.

   ![Rinomina Select nella colonna](assets/glist-rename-or-sort-column.png)

1. Nella finestra di dialogo **Rinomina** digitare il nome della colonna nel campo **Etichetta personalizzata** e fare clic su **Salva**.

   Il nome della nuova colonna viene visualizzato nell&#39;elenco.

### Aggiungere e rimuovere colonne con Gestione colonne

È possibile utilizzare **Gestione colonne** in alcuni elenchi avanzati per aggiungere e rimuovere facilmente colonne nell&#39;elenco. È possibile aggiungere o rimuovere come colonne in un elenco avanzato sia i campi di sistema che quelli personalizzati già esistenti in Workfront.

Per aggiungere e rimuovere colonne:

1. Fai clic sull&#39;icona + nell&#39;angolo superiore destro della tabella per aprire la casella **Gestione colonne**.
1. Cerca un campo oggetto esistente nella colonna **Available**, quindi fai clic su + a destra del nome del campo per aggiungerlo alla colonna **Selected**.
1. Fare clic su - a destra di un campo nella colonna **Selezionato** per rimuoverlo dall&#39;elenco.

   >[!NOTE]
   >
   >Alcuni campi potrebbero essere corretti e non possono essere rimossi.

   <!-- Add info about Properties and KPIs when something gets released with those options -->

1. (Facoltativo) Per riordinare le colonne, passa il puntatore del mouse sul nome di una colonna nella sezione **Selected** e fai clic sull&#39;icona **Drag** ![Drag icon](assets/drag-icon.png). Spostare le colonne verticalmente per posizionarle in ordine.
1. Fai clic su **Salva**.

   ![Gestione colonne](assets/glist-column-manager.png)

   L’elenco aggiorna le colonne in base alle scelte effettuate.

## Personalizzare le righe

>[!NOTE]
>
>Non tutti gli elenchi avanzati dispongono di tutti gli elementi descritti in questa sezione.

Per visualizzare il numero totale di elementi in un elenco, effettuare una delle seguenti operazioni:

* Nell’ambiente di produzione:

  1. Aprire un elenco avanzato.
  1. Scorri fino alla parte inferiore dell’elenco.

     Il numero totale di elementi, tenuto conto di eventuali filtri applicati, viene visualizzato nell’angolo inferiore destro dell’elenco.

<div class="preview">

* Nell’ambiente di anteprima:

  1. Aprire un elenco avanzato.
  1. Se disponibile, visualizzare il numero totale di elementi a sinistra della casella di ricerca rapida, nell&#39;angolo superiore destro dell&#39;elenco.
  1. (Condizionale) Se per impostazione predefinita non sono presenti elementi sullo schermo, scorri la pagina per visualizzarne altri.

</div>

Per modificare l&#39;altezza della riga in una vista:

1. Fare clic sull&#39;icona **Altezza riga** ![Icona Altezza riga](assets/row-height-icon.png) in un elenco avanzato.

   La lunghezza verticale di una riga viene aggiornata. Scegli una tra le opzioni seguenti:
   * Piccola
   * Standard. Questa è la scelta predefinita.
   * Canale
   * Alta

Per modificare l&#39;ordine delle righe:

1. Trascina e rilascia le righe nell’ordine desiderato.

   >[!NOTE]
   >
   >Se è stato applicato un ordinamento, non è possibile modificare manualmente l&#39;ordine delle righe.

## Aggiornare gli elementi dell’elenco avanzati

I seguenti elementi sono componenti di un elenco avanzato:

* **Visualizzazione**: definisce le colonne, i filtri e i raggruppamenti nell&#39;elenco con le impostazioni predefinite
* **Filtri**: limita la quantità di informazioni visualizzate nell&#39;elenco
* **Raggruppamenti**: organizza gli elementi dell&#39;elenco in base ai campi comuni
* **Ordinamento**: dispone gli elementi di un elenco in base all&#39;ordine identificato per un campo specifico
* **Ricerca**: trova rapidamente un elemento utilizzando una parola chiave di ricerca

### Applicare e creare viste

>[!NOTE]
>
>Non tutti gli elenchi avanzati dispongono di tutti gli elementi descritti in questa sezione.

Per applicare o creare una vista:

1. Fai clic sul menu a discesa **Viste** e seleziona una vista esistente da applicare all&#39;elenco

   Oppure

   Fai clic su **Nuova visualizzazione** per crearne una.

1. (Condizionale) Per aggiungere una nuova visualizzazione, immettere un nome per la visualizzazione, quindi fare clic su **Crea**.
1. (Facoltativo) Nascondi, mostra o ridisponi le colonne. Per ulteriori informazioni, vedere [Personalizzare le colonne in un elenco avanzato](#customize-columns-in-an-enhanced-list).
1. (Facoltativo) Filtra l’elenco. Per ulteriori informazioni, vedere [Filtrare gli elementi in un elenco avanzato](#filter-items-in-an-enhanced-list).
1. (Facoltativo) Raggruppa gli elementi nell’elenco. Per ulteriori informazioni, vedere la sezione [Raggruppare gli elementi in un elenco avanzato](#group-items-in-an-enhanced-list) in questo articolo.

   Le modifiche alle viste vengono salvate automaticamente. Alla successiva applicazione di questa visualizzazione, le impostazioni delle colonne e dei filtri rimangono invariate.

### Condividere una visualizzazione

>[!NOTE]
>
>Non tutti gli elenchi avanzati dispongono di tutti gli elementi descritti in questa sezione.

Nel menu a discesa **Visualizzazioni**, è possibile che le visualizzazioni siano organizzate in tre sezioni:

* **Visualizzazioni di sistema**: visualizzazioni assegnate dall&#39;amministratore di sistema. Non è possibile condividere le visualizzazioni di sistema.
* **Visualizzazioni condivise**: visualizzazioni condivise con te da altri utenti.
* **Visualizzazioni personali**: visualizzazioni create e condivisibili con altri utenti. Puoi condividere le visualizzazioni con altri utenti, team o gruppi.

Quando si condivide una visualizzazione, vengono inclusi tutti gli elementi della visualizzazione (colonne, filtri e raggruppamenti).

<span class="preview">Puoi anche creare sezioni personalizzate. Per informazioni, vedere la sezione [Creare sezioni personalizzate per le visualizzazioni](#create-custom-sections-for-views) in questo articolo.</span>

Per condividere una visualizzazione:

1. Nel menu a discesa **Visualizzazioni**, passa il puntatore del mouse sulla visualizzazione in **Visualizzazioni personali** che desideri condividere, fai clic sul menu **Altro** ![Altro menu](assets/more-icon.png) e fai clic su **Condividi**.
1. Nella finestra di dialogo Condividi, inserisci i nomi degli utenti, dei team, dei gruppi, delle aziende o dei ruoli con cui vuoi condividere la visualizzazione, quindi selezionali dall’elenco quando vengono visualizzati.

   Puoi assegnare le seguenti autorizzazioni ai destinatari:

   * **Visualizzazione**: gli utenti possono applicare la visualizzazione all&#39;elenco ma non condividerlo.

     Quando gli utenti con accesso in visualizzazione aggiornano la visualizzazione, le modifiche vengono salvate nelle preferenze personali dell’utente. Un punto blu sul nome della visualizzazione (nelle **Viste condivise** dell&#39;utente) indica che alla visualizzazione sono applicati aggiornamenti personali.

   * **Gestisci**: gli utenti possono rinominare, condividere o eliminare la visualizzazione e modificarne gli elementi.

     Quando gli utenti di Gestione accesso apportano modifiche alla vista, tutti gli utenti che hanno la vista condivisa con loro visualizzeranno tali aggiornamenti quando la vista viene applicata all’elenco.

1. Fai clic su **Salva**.

   Se si condivide una visualizzazione con un utente e quindi si rimuove tale accesso, la visualizzazione verrà rimossa dalle **visualizzazioni condivise** dell&#39;utente. Se all’utente è stata applicata la vista condivisa quando il suo accesso viene rimosso, viene applicata la vista predefinita di sistema.

### Copiare una visualizzazione

A seconda dell&#39;ambiente utilizzato per copiare una vista, effettuare una delle seguenti operazioni, descritte nelle due sezioni successive.

#### Copiare una vista nell’ambiente di produzione

>[!NOTE]
>
>Non tutti gli elenchi avanzati dispongono di tutti gli elementi descritti in questa sezione.

Quando una visualizzazione viene condivisa con l&#39;utente e non si dispone dell&#39;autorizzazione per modificarla, è possibile copiarla e salvarla con un nuovo nome. È necessario apportare modifiche alla vista prima di poterla copiare.

1. Nel menu a discesa Visualizzazioni, passa il puntatore del mouse sulla visualizzazione in **Visualizzazioni condivise** di cui hai modificato le impostazioni e che desideri copiare, fai clic sul menu **Altro** ![Altro menu](assets/more-icon.png) e fai clic su **Copia con preferenze**.

   Viene creata automaticamente una nuova vista. Il nome della visualizzazione copiata segue il pattern `Original view name (copy)` e viene visualizzato nella sezione **Visualizzazioni personali** delle visualizzazioni.

   L&#39;utente è il proprietario di questa visualizzazione e può rinominarla, modificarla, condividerla o eliminarla. Se il proprietario della visualizzazione originale rimuove l&#39;accesso condiviso a tale visualizzazione, sarà comunque possibile accedere alla visualizzazione creata copiando l&#39;originale condiviso.

   >[!NOTE]
   >
   >L&#39;opzione **Copia con preferenze** è disponibile solo se sono state apportate modifiche a una visualizzazione condivisa con l&#39;utente.

<div class="preview">

#### Copiare una vista nell’ambiente di anteprima

>[!NOTE]
>
>Non tutti gli elenchi avanzati dispongono di tutti gli elementi descritti in questa sezione.

Esistono due modi per copiare una vista:

* Copiare una vista con le impostazioni originali. Questa opzione di copia è disponibile per le visualizzazioni gestite dall&#39;utente, nella sezione **Visualizzazioni personali**, nonché per le visualizzazioni che non si dispone dell&#39;autorizzazione per la modifica, ad esempio le visualizzazioni di sistema e le visualizzazioni condivise con l&#39;utente.

  Questa opzione consente di rimuovere tutte le impostazioni modificate nella vista e di copiare le impostazioni originali.

* Copiare una vista modificata. Questa opzione di copia è disponibile per le viste che non si dispone dell&#39;autorizzazione per la modifica, ad esempio le viste di sistema e le viste condivise con l&#39;utente.

  Questa opzione consente di copiare tutte le modifiche apportate alle impostazioni di visualizzazione.

Per copiare una vista con le impostazioni originali:

1. Nel menu a discesa Visualizzazioni, passa il puntatore del mouse sulla visualizzazione in **Visualizzazioni di sistema**, **Visualizzazioni condivise** o **Visualizzazioni personali** da copiare, fai clic sul menu **Altro** ![Altro menu](assets/more-icon.png) e fai clic su **Copia**.

   Viene creata automaticamente una nuova vista. Il nome della visualizzazione copiata segue il pattern `Original view name (copy)` e viene visualizzato nella sezione **Visualizzazioni personali** delle visualizzazioni.

   L&#39;utente è il proprietario di questa visualizzazione e può rinominarla, modificarla, condividerla o eliminarla. Se la visualizzazione originale è stata condivisa con l&#39;utente e il relativo proprietario rimuove l&#39;accesso condiviso a tale visualizzazione, è comunque possibile accedere alla visualizzazione creata copiando l&#39;originale.

   >[!NOTE]
   >
   >L&#39;opzione **Copia** è disponibile in tutte le visualizzazioni.

Per copiare una vista con le modifiche apportate:

1. Nel menu a discesa Visualizzazioni, passa il puntatore del mouse sulla visualizzazione in **Visualizzazioni di sistema** o **Visualizzazioni condivise** di cui hai modificato le impostazioni e che desideri copiare, fai clic sul menu **Altro** ![Altro](assets/more-icon.png) e fai clic su **Copia con modifiche**.

   Viene creata automaticamente una nuova vista. Il nome della visualizzazione copiata segue il pattern `Original view name (copy)` e viene visualizzato nella sezione **Visualizzazioni personali** delle visualizzazioni.

   L&#39;utente è il proprietario di questa visualizzazione e può rinominarla, modificarla, condividerla o eliminarla. Se il proprietario della visualizzazione originale rimuove l&#39;accesso condiviso a tale visualizzazione, sarà comunque possibile accedere alla visualizzazione creata copiando l&#39;originale.

   >[!NOTE]
   >
   >L&#39;opzione **Copia con modifiche personali** è disponibile solo quando sono state apportate modifiche a una visualizzazione di sistema o a una visualizzazione condivisa con l&#39;utente.

</div>

<!--
Old info - replaced - Dec 3, 2026: 
### Copy a view

>[!NOTE]
>
>Not all enhanced lists have all the elements described in this section.

When a view is shared with you to which you do not have permission to edit, you can copy the view and save it with a new name. You must first make changes to the view before you can copy it.

1. In the Views dropdown, hover over the view in **Shared Views** that you modified the settings of and which want to copy, click the **More** menu ![More menu](assets/more-icon.png), and click **Copy with preferences** .

   A new view is created automatically. The name of the copied view follows the following pattern: `Original view name (copy)`and it displays in the **My Views** section of views.
   
   You are the owner of this view, and you can rename, edit, share, or delete it. If the owner of the original view removes your shared access to that view, you still have access to the view that you created by copying the shared original.

   >[!NOTE]
   >
   >The **Copy with preferences**  option is only available when you have made changes to a view that was shared with you.
-->


### Reimpostare una visualizzazione

>[!NOTE]
>
>Non tutti gli elenchi avanzati dispongono di tutti gli elementi descritti in questa sezione.

Quando una visualizzazione condivisa con l&#39;utente non dispone dell&#39;autorizzazione per la modifica e la si aggiorna, è possibile ripristinarla alla visualizzazione originale.

1. Nel menu a discesa **Visualizzazioni**, passa il puntatore del mouse sulla visualizzazione in **Visualizzazioni condivise** che desideri reimpostare, fai clic sul menu **Altro** ![Altro menu](assets/more-icon.png) e fai clic su **Ripristina impostazioni predefinite**.

   Gli elementi di visualizzazione (colonne, filtri e raggruppamenti) vengono ripristinati alle impostazioni originali condivise con l’utente.

   >[!NOTE]
   >
   >L&#39;opzione **Ripristina impostazioni predefinite** è disponibile solo se sono state apportate modifiche a una visualizzazione condivisa con l&#39;utente corrente.

   ![Copia e reimposta le opzioni di visualizzazione](assets/glist-copy-view-shared-with-you.png)

### Applicare la formattazione condizionale a una visualizzazione

>[!NOTE]
>
>Non tutti gli elenchi avanzati dispongono di tutti gli elementi descritti in questa sezione.

La formattazione condizionale consente di evidenziare informazioni importanti nella visualizzazione in base a criteri comuni.

1. Fare clic sull&#39;icona **Formatta celle** ![Formatta celle icona](assets/format-cells-icon.png). Viene visualizzata la casella **Formato**.

1. Fai clic su **Aggiungi condizione**.
1. Nella riga **If**, selezionare un campo, scegliere un valore di campo e aggiungere un modificatore. I modificatori cambiano a seconda del tipo di campo scelto.

   >[!TIP]
   >
   >Solo i campi visibili nell’elenco avanzato sono disponibili per la formattazione condizionale.

1. (Facoltativo) Anziché aggiungere un valore di campo, fare clic sull&#39;icona **Confronta con un altro campo** ![Confronta con un altro campo](assets/compare-to-another-field-icon.png) e scegliere un campo di cui si desidera confrontare il valore con il valore del campo selezionato. Ad esempio, è possibile confrontare i campi Oggetto e Descrizione negli elementi della richiesta.

   >[!TIP]
   >
   >Solo i campi visibili nella vista a elenco sono disponibili per la formattazione condizionale. I campi da confrontare devono essere dello stesso tipo.

1. (Facoltativo) Fai clic su **Aggiungi condizione** nella riga **If** per aggiungere altre condizioni alla stessa regola.

   >[!TIP]
   >
   >È possibile aggiungere fino a 10 condizioni in una regola di condizionamento e disporre di un massimo di 20 regole per un campo.

1. Fare clic sul connettore **Or** tra le condizioni per passare a **And** e indicare che è necessario soddisfare più condizioni contemporaneamente. **Or** è il connettore predefinito.
1. Nella riga **Formato** selezionare un campo per indicare la colonna da formattare.
1. (Facoltativo) Fai clic sull&#39;icona **cerchio colore** ![icona Formato colore](assets/color-format-icon.png) accanto al campo selezionato, per espanderlo e scegliere un altro colore nell&#39;area **Riempimento cella** per modificare il colore dello sfondo in una cella o scegliere un colore dall&#39;area **Colore testo** per modificare il colore del testo in una cella.
1. Fai clic sull&#39;icona **Formato testo** ![Icona Formato testo](assets/text-format-icon.png) e seleziona una delle seguenti opzioni per formattare il testo in una cella:
   * Grassetto
   * Corsivo

1. Attivare l&#39;impostazione **Applica a riga** per applicare la formattazione all&#39;intera riga del campo che soddisfa le condizioni.

1. (Facoltativo) Fai clic su **Aggiungi condizione** nella casella **Formato** per aggiungere un&#39;altra regola per un altro campo e ripetere i passaggi precedenti.
1. (Facoltativo) Fai clic su **Cancella tutto** per rimuovere tutta la formattazione.
1. Fare clic all&#39;esterno della casella **Formato** per chiuderla.

   In questo modo si ritorna alla vista elenco.
   La formattazione viene applicata immediatamente alla visualizzazione elenco.
   Accanto all&#39;icona **Formatta celle** è presente un punto blu per indicare che alla visualizzazione è applicata una formattazione speciale.

### Filtrare gli elementi in un elenco avanzato

>[!NOTE]
>
>Non tutti gli elenchi avanzati dispongono di tutti gli elementi descritti in questa sezione.

I filtri consentono di ridurre la quantità di informazioni visualizzate nell’elenco.

1. Fai clic su **Filtro** sopra l&#39;elenco.
1. Nella casella Filtro fare clic su **Aggiungi condizione**.
1. Seleziona un campo in base al quale filtrare.
1. Seleziona un modificatore di filtro, ad esempio &quot;Is any of&quot; (È uno di), &quot;Is none of&quot; (È prima), &quot;Is before&quot; (È prima) o &quot;Is after&quot; (È dopo). Le opzioni del modificatore variano a seconda del tipo di campo in base al quale si sta filtrando.

   <!--

   >[!TIP]
   >
   >   <span class="preview">When you filter by date, you can apply relative dates to make the filter more flexible. The results update every time the view loads without having to modify the filter. Choose from the following relative dates: </span>
   >
   >    <div class="preview">
   >
   >   * **Is today**
   >   * **Is yesterday**
   >   * **Is tomorrow**
   >   * **Is this month**
   >   * **Is last month**
   >   * **Is next month**
   >
   >  </div>

   -->

1. Seleziona il valore o i valori del campo. A seconda del tipo di campo in base al quale si sta filtrando, è possibile che venga richiesto di selezionare l&#39;elemento da un elenco, cercarlo o utilizzare un calendario per selezionare un intervallo di date.

   ![Filtro in elenchi avanzati](assets/glist-filter-with-options.png)

   Il filtro viene applicato automaticamente all’elenco.

   >[!TIP]
   >
   >Per applicare un filtro personalizzato, seleziona una delle seguenti opzioni per un valore di campo:
   >
   >* **Utente connesso** per fare riferimento all&#39;utente connesso nei campi relativi agli utenti.
   >
   >* **I miei team** o **Il mio team principale** per fare riferimento ai tuoi team nei campi che si riferiscono ai team.
   >
   >* **I miei gruppi** o **Il mio gruppo predefinito** fa riferimento ai tuoi gruppi nei campi che fanno riferimento ai gruppi.
   >
   >* **La mia azienda** per fare riferimento alla tua azienda nei campi che si riferiscono alle aziende.
   > 
   >* **I miei ruoli** o **Il mio ruolo principale** per fare riferimento alle tue mansioni nei campi che fanno riferimento alle mansioni.

1. Fare clic su **Aggiungi condizione** per aggiungere un&#39;altra condizione al filtro.

   È possibile unire più filtri tramite un connettore AND o OR.

1. Quando il filtro viene applicato, è possibile aprire nuovamente le opzioni **Filtro** per modificare le opzioni del filtro o cancellare tutti i filtri.

   Un indicatore viene visualizzato sul pulsante **Filtro** quando si applica un filtro all&#39;elenco.

   ![Indicatore filtro applicato](assets/glist-filter-applied-indicator.png)

### Raggruppa elementi in un elenco avanzato

>[!NOTE]
>
>Non tutti gli elenchi avanzati dispongono di tutti gli elementi descritti in questa sezione.

I raggruppamenti separano gli oggetti dell&#39;elenco in aree basate su criteri specifici.

Workfront fornisce un numero limitato di raggruppamenti predefiniti e non è possibile modificarli.

1. Fai clic su **Raggruppamento** sopra l&#39;elenco.
1. Seleziona un raggruppamento per organizzare l’elenco.

   ![Seleziona un raggruppamento](assets/glist-grouping-choose-a-group-by.png)

1. Fare clic su **Comprimi tutto** per visualizzare l&#39;elenco con tutti i raggruppamenti compressi. L&#39;opzione predefinita consiste nel visualizzare l&#39;elenco con tutti i raggruppamenti espansi.<!--Delete this line at January release-->
1. Quando viene applicato il raggruppamento, è possibile aprire nuovamente le opzioni Raggruppamento per comprimere o espandere tutti i raggruppamenti contemporaneamente, modificare il raggruppamento in base a un campo diverso o cancellare tutti i raggruppamenti.

   ![Raggruppamento in elenchi avanzati](assets/glist-group-by-due-date-priorities.png)<!--Swap this out at January release to not show the collapse all button-->

   Un indicatore viene visualizzato sul pulsante **Raggruppamento** quando viene applicato un raggruppamento all&#39;elenco.

   ![Indicatore di raggruppamento applicato](assets/glist-grouping-applied-indicator.png)

   <span class="preview">Per comprimere o espandere tutti i raggruppamenti dell&#39;elenco, fare clic sulla freccia accanto all&#39;intestazione della prima colonna.</span>

   <span class="preview">![Comprimi tutti i raggruppamenti](assets/collapse-expand-all-groupings.png)</span>

### Ordinare in un elenco avanzato

>[!NOTE]
>
>Non tutti gli elenchi avanzati dispongono di tutti gli elementi descritti in questa sezione.

Per ordinare le singole colonne:

1. Passa il puntatore del mouse sulla colonna, quindi fai clic sulla freccia giù e seleziona **Ordina**.

   Un&#39;icona accanto al nome di una colonna indica che l&#39;elenco è ordinato in base ai valori della colonna e alla direzione dell&#39;ordinamento.

   >[!NOTE]
   >
   >Alcune colonne potrebbero non essere ordinabili, a seconda dell’elenco.

   ![Ordina per colonna](assets/glist-sort-by-column.png)

1. (Facoltativo) Per ordinare il lavoro all&#39;interno di un raggruppamento, fai clic su **Raggruppamento**, vai alla riga del raggruppamento applicato, fai clic sul menu a discesa dell&#39;ordinatore e seleziona un ordine crescente o decrescente.

   ![Ordina in un raggruppamento](assets/sort-in-groups.png)

   >[!TIP]
   >
   >L’ordinamento varia in base al tipo di campo in base al quale viene eseguito l’ordinamento.

## Cerca in un elenco avanzato

>[!NOTE]
>
>Non tutti gli elenchi avanzati dispongono di tutti gli elementi descritti in questa sezione.

1. Digitare una parola chiave in base alla quale si desidera eseguire la ricerca nella casella **Ricerca** nell&#39;angolo superiore destro dell&#39;elenco.

   Nell’ambiente di produzione, i risultati vengono evidenziati nell’elenco durante la digitazione.

   <span class="preview">Nell&#39;ambiente di anteprima, l&#39;elenco viene filtrato in modo da visualizzare solo gli elementi che corrispondono ai criteri di ricerca. Il numero totale di record a sinistra della casella di ricerca rapida viene sostituito dal numero di elementi trovati.</span>

   ![Termine di ricerca evidenziato](assets/glist-search-highlighted.png)

   >[!NOTE]
   >
   >La ricerca esamina tutte le colonne di tutte le voci di elenco. Se l&#39;elenco è lungo, la ricerca include elementi che potrebbero essere necessari per scorrere. Quando l’elenco viene filtrato, la ricerca esamina solo ciò che è attualmente visualizzato.

## Esportare un elenco avanzato

>[!NOTE]
>
>Non tutti gli elenchi avanzati dispongono di tutti gli elementi descritti in questa sezione.

È possibile esportare alcune delle informazioni contenute in un elenco avanzato in un file CSV o Excel.

1. Da un elenco avanzato, fai clic su **Esporta** nell&#39;angolo superiore destro della pagina.
1. Selezionare una delle opzioni seguenti:

   * CSV
   * XLSX
1. Individua un percorso in cui salvare il file, quindi salvalo.

<div class="preview">

## Creare sezioni personalizzate per le viste

>[!NOTE]
>
>Non tutti gli elenchi avanzati dispongono di tutti gli elementi descritti in questa sezione.

Oltre alle sezioni predefinite organizzate per, è possibile aggiungere sezioni personalizzate.

1. (Facoltativo) Da una visualizzazione creata o condivisa con te, passa il puntatore del mouse sul nome della visualizzazione, quindi fai clic sul menu **Altro** ![Altro menu](assets/more-icon.png) > **Sposta nella sezione** > scegli una sezione per spostare la visualizzazione in un&#39;altra sezione

   Oppure

   Fai clic su **Nuova sezione** per creare una sezione.

   Viene visualizzata la casella **Nuova sezione**.
1. (Condizionale) Nella casella **Nuova sezione**, aggiungi un nome per la sezione, quindi fai clic su **Crea**.


   La vista selezionata viene inserita nella nuova sezione. Potete spostare le viste da una sezione all&#39;altra in qualsiasi momento.
   Le sezioni create sono visibili solo a voi. Altri utenti possono creare le proprie sezioni.

1. (Facoltativo) Passa il puntatore del mouse sul nome di una sezione, fai clic sul menu **Altro** ![Altro menu](assets/more-icon.png), quindi fai clic su **Rinomina** per rinominare una sezione.

</div>



