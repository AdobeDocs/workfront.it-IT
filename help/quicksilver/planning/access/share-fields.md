---
title: Condividi campi Workfront Planning
description: È possibile condividere il campo di un record di Workfront Planning con altri utenti per garantire la collaborazione quando si utilizza Adobe Workfront Planning.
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
source-git-commit: 7f8e35111021c1bddf42537607f83b39f6f2c28c
workflow-type: tm+mt
source-wordcount: '1654'
ht-degree: 2%
---

# Condividere i campi di Workfront Planning

{{planning-important-intro}}


<span class="preview">Le informazioni contenute in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti. Dopo il rilascio in anteprima, le stesse funzioni sono disponibili mensilmente nell’ambiente di produzione per i clienti che hanno abilitato i rilasci rapidi. </span>

<span class="preview">Per informazioni sulle versioni rapide, vedere [Abilitare o disabilitare le versioni rapide per l&#39;organizzazione](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


È possibile condividere il campo di un record di Workfront Planning con altri utenti per garantire la collaborazione quando si utilizza Adobe Workfront Planning.

La condivisione dei campi consente agli amministratori dell’area di lavoro di controllare l’accesso a un singolo campo. Ogni campo di un tipo di record dispone di una propria finestra di dialogo di condivisione in cui l&#39;accesso può essere impostato su Nessun accesso, Visualizza valori di campo o Gestisci valori di campo.

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo. 

<!--at GA, check that the Workfront plans article linked below has Planning info-->



<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
   <td role="rowheader"><p>Pacchetto Adobe Workfront</p></td> 
   <td> 
<p>Qualsiasi Workfront o flusso di lavoro con un pacchetto Planning</p> 
Oppure
<p>Qualsiasi pacchetto di prodotti Workfront Planning come unità autonoma</p> 
 </tr> 
  <tr> 
   <td role="rowheader"><p>Licenza di Adobe Workfront</p></td> 
   <td><p>Qualsiasi</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licenza Adobe Planning</p></td> 
   <td><p>Qualsiasi</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Configurazione del livello di accesso</p></td> 
   <td> <p>È necessario aggiungere sia un flusso di lavoro che un tipo di licenza Planning al livello di accesso quando si dispone sia di un flusso di lavoro che di un pacchetto Planning</p>   
</td> 
  </tr>  
  <tr> 
   <td role="rowheader"><p>Autorizzazioni sugli oggetti</p></td> 
   <td><p>Gestire le autorizzazioni per un campo per modificare i valori del campo</p>  
   <p>Contribuire o concedere autorizzazioni superiori a un tipo di record per ereditare le autorizzazioni Manage per il campo</p>  
   </td> 
  </tr>
</tbody> 
</table>

Per ulteriori informazioni sui requisiti di accesso a Workfront, vedere [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Considerazioni sulla condivisione dei campi

* Puoi condividere i campi con utenti, mansioni, gruppi, team o aziende.
* La condivisione dei campi controlla l&#39;accesso ai valori, non alle impostazioni dei campi. Solo i responsabili del workspace possono modificare la configurazione di un campo.
* Impossibile rimuovere l&#39;accesso a un campo da un utente con accesso al tipo di record.
* È possibile condividere i campi solo dalla vista tabella di un tipo di record.
* Non puoi condividere i seguenti tipi di campi:

  * Campi di sistema (ad esempio Creato da, ID record)
  * Campi principali
  * Campi di ricerca. Ereditano sempre le autorizzazioni dei campi oggetto di origine.
* I campi formula mostrano sempre il valore calcolato correttamente, indipendentemente dall’accesso del visualizzatore ai campi di riferimento. È necessario condividere il campo formula separatamente per limitarne l&#39;output.
* L’accesso a un campo proviene dalla combinazione delle seguenti impostazioni:

  * **Autorizzazioni ereditate**: per impostazione predefinita, un campo eredita lo stesso accesso di un utente sul tipo di record. È possibile disattivare le autorizzazioni ereditate e concedere agli utenti un accesso al campo inferiore a quello di cui dispongono per il tipo di record.
  * **Tutti gli utenti con accesso al tipo di record possono visualizzare** o **Solo gli utenti invitati possono accedere alla selezione**. Puoi consentire a tutti coloro che dispongono delle autorizzazioni per l’area di lavoro di visualizzare il campo o concedere le autorizzazioni solo a singole entità.

  Se più regole si applicano alla stessa persona, questa riceve l’autorizzazione più elevata disponibile da una delle regole.
* Per visualizzare i valori di un campo per un record, è necessario disporre di autorizzazioni sia per il record che per il campo.
* Per rendere un campo di sola visualizzazione per tutti gli utenti di un&#39;area di lavoro, verificare che sia presente la seguente configurazione:

  * Disattiva le autorizzazioni ereditate
  * Mantieni **Tutti gli utenti con accesso al tipo di record possono visualizzare** impostazione
  * Non aggiungere singole entità.

* A seconda delle autorizzazioni per il tipo di record, gli utenti possono ricevere le seguenti autorizzazioni per i campi:

  * Le autorizzazioni di visualizzazione del tipo di record consentono a un utente di visualizzare i valori dei campi
  * Le autorizzazioni Contribute (Contribute) o Manage (Manage) per i tipi di record consentono a un utente di gestire i valori dei campi

* Solo i proprietari e i responsabili dell&#39;area di lavoro possono modificare le autorizzazioni dei campi. I manager di Workspace mantengono sempre l&#39;accesso Gestisci a tutti i campi e questo non può essere ridotto.
* L&#39;aggiunta di un utente all&#39;elenco di condivisione di un campo non consente l&#39;accesso all&#39;area di lavoro o al tipo di record. Se non dispongono di tale accesso, un&#39;icona di avviso indica che l&#39;autorizzazione avrà effetto solo dopo essere state aggiunte al tipo di record.
* I campi con autorizzazioni limitate vengono applicati ovunque venga visualizzato il campo. Ciò include tutte le visualizzazioni, le pagine dei dettagli dei record, le connessioni e i campi di ricerca, le dashboard di Canvas, l’API e gli strumenti MCP.
* I campi nei moduli di richiesta sono aperti a tutti gli utenti che inviano il modulo, indipendentemente dalla condivisione dei campi.
* I campi con restrizioni non sono visibili né nei file esportati né nei file importati.
* Le visualizzazioni pubbliche rimangono completamente visibili e di sola lettura per chiunque possa accedervi.
  <!--Not sure if this is right - right now, it allows me to duplicate with the values in the new record - checking with Lilit: * When you duplicate a record, the restricted values are not copied to the new records.-->
* Le modifiche al valore del campo con restrizioni non vengono registrate nella cronologia di un record.
* Le modifiche delle autorizzazioni per i campi non attivano le notifiche.
* Per i tipi di record globali, le autorizzazioni del campo si applicano a tutte le aree di lavoro secondarie e non possono essere regolate localmente.
* Quando qualcuno aggiunge un campo a un tipo di record globale nell’area di lavoro principale, viene creata una visualizzazione privata.  Questa visualizzazione non è accessibile dall&#39;area di lavoro record globale secondaria. È necessario aprire il record globale nell&#39;area di lavoro secondaria con una nuova visualizzazione in cui il campo aggiunto, se le autorizzazioni non sono limitate, viene visualizzato come campo nascosto.

<div class="preview">

* Prima di poter accedere a un campo di tipo valuta, è possibile richiedere agli utenti l&#39;accesso ai dati finanziari nel proprio livello di accesso.

  Di seguito è riportato un elenco dei requisiti di accesso ai dati finanziari e delle autorizzazioni che verranno ricevuti sul campo:

  * **Non sono richieste autorizzazioni**: per accedere al campo non sarà necessario alcun accesso ai dati finanziari.
  * **Generale**: se dispongono dell&#39;accesso **Visualizza contabilità generale**, possono visualizzare il campo; se dispongono di **Modifica contabilità generale**, possono modificare i valori dei campi.
  * **Fatturazione**: se dispongono dell&#39;accesso **Visualizza tariffe di fatturazione**, possono visualizzare il campo; se dispongono di **Modifica tariffe di fatturazione**, possono modificare i valori dei campi.
  * **Costo**: se dispongono dell&#39;accesso **Visualizza tariffe**, possono visualizzare il campo; se dispongono di **Modifica tariffe**, possono modificare i valori dei campi.

  >[!NOTE]
  >
  >Solo i campi di tipo Valuta richiedono autorizzazioni per Dati finanziari. Per informazioni, vedere [Concedere l&#39;accesso ai dati finanziari](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-financial.md).

  Per ulteriori informazioni, consulta [Creare i campi](/help/quicksilver/planning/fields/create-fields.md).

  </div>


<!--
From Claude: 
Additional permissions for fields - maybe add this to the Overview article for all of the sharing?? - help/quicksilver/planning/access/sharing-permissions-overview.md 

Here's how record type / workspace access maps to field-level access in the document:

Field permission levels (only two, plus none):

No Access – field is completely hidden
View field values – can see the value, can't edit
Manage field values – can view and edit

Default inheritance from record type role

Record type / workspace access    Default field permission
View    View field values
Contribute    Manage field values
Manage (workspace manager)    Manage field values (locked — cannot be reduced)

So by default, a field simply mirrors whatever role someone has on the record type — Viewers get read-only, Contributors and Managers get edit rights. Workspace managers are a special case: whenever they're added to a field's sharing list, "Manage field values" is pre-selected and the "View field values" option is disabled, since their edit access can never be taken away.

Wildcard (fallback) setting
Separate from inheritance, each field has a wildcard default:

Everyone in the workspace can view (default)
Only invited people can access

How the final permission is calculated

If inherited permissions are enabled: a person's access = the highest of (inherited from record type, wildcard, individually granted permission).
If inherited permissions are disabled: a person's access = the highest of (wildcard, individually granted permission) — record type role no longer factors in.
If inheritance is disabled, wildcard is "Only invited people can access," and the person isn't individually added → they get No Access.

Other permission notes

Individually granting access to someone doesn't grant them workspace/record-type access — it just sits inactive (with a warning icon) until they're separately added to the workspace.
For Global Record Types, field permissions are set once and apply to all secondary workspaces; secondary/team workspace managers cannot override them locally.

-->

## Condividi campi

In qualità di manager dell&#39;area di lavoro, puoi modificare le autorizzazioni per i singoli campi.

{{step1-to-planning}}

1. Aprire l&#39;area di lavoro, quindi il tipo di record di cui si desidera condividere i campi.

1. Dalla vista tabella, passa il puntatore del mouse sul nome dell&#39;intestazione di colonna di un campo, fai clic sul menu **Altro** ![Altro menu](assets/more-menu.png), quindi fai clic su **Condividi campo**.

   Viene visualizzata la casella **Condividi**.

1. (Facoltativo) Nell&#39;area **Concedi l&#39;accesso**, l&#39;opzione **Tutti con accesso al tipo di record possono visualizzare** è selezionata per impostazione predefinita. Tutti gli utenti con autorizzazioni **Visualizza** o superiori per l&#39;area di lavoro e il tipo di record dispongono delle stesse autorizzazioni per il campo.

1. (Facoltativo) Fai clic sugli avatar degli utenti nell&#39;opzione **Autorizzazioni ereditate da** per visualizzare utenti, team, gruppi, aziende o ruoli che ereditano le autorizzazioni dall&#39;area di lavoro.

   Le autorizzazioni dell&#39;utente per il tipo di record vengono visualizzate quando si espandono le autorizzazioni ereditate.

   >[!TIP]
   >
   >Non è possibile rimuovere singole entità dall&#39;elenco delle autorizzazioni ereditate. Vengono elencati gli utenti di team, gruppi, aziende o mansioni anziché le entità a cui erano associati quando l’area di lavoro e il tipo di record sono stati condivisi con loro.

1. (Facoltativo e condizionale) Se si desidera condividere il campo con entità specifiche e concedere loro un accesso al campo diverso da quello già disponibile per il tipo di record, eseguire le operazioni seguenti:

   1. Deseleziona l&#39;opzione **Attivato** da **Autorizzazioni ereditate**. È selezionata per impostazione predefinita.

      L&#39;opzione diventa **Disattivata**.

      >[!TIP]
      >
      >I manager di Workspace continuano a disporre delle autorizzazioni di gestione per il tipo di record e il campo.

   1. (Facoltativo) Fai clic sul menu a discesa **Tutti coloro che hanno accesso al tipo di record possono visualizzare** e seleziona **Solo gli utenti invitati possono accedere**. L&#39;opzione **Solo gli invitati possono accedere** non è disponibile per i campi primari.

      >[!IMPORTANT]
      >
      >Questa modifica, insieme alla disattivazione di **Autorizzazioni ereditate**, rimuove l&#39;accesso per tutte le persone che possono visualizzare il tipo di record e concedere l&#39;accesso solo alle persone designate. I manager e gli amministratori di Workspace avranno sempre accesso a tutti i campi.


   1. Nella casella **Concedi l&#39;accesso**, aggiungi gli utenti, i team, i gruppi, le aziende o le mansioni a cui desideri concedere un livello di autorizzazione diverso da quello che hanno per l&#39;area di lavoro o il tipo di record.

      Quando condividi un campo con un utente, anche la mansione principale e l’e-mail vengono visualizzate nel campo. Per poter visualizzare l&#39;e-mail dell&#39;utente, è necessario che l&#39;impostazione Visualizza informazioni di contatto sia abilitata per l&#39;oggetto Users nel proprio livello di accesso.

   1. Scegliere uno dei seguenti livelli di autorizzazione:

      * Visualizza valori dei campi
      * Gestisci valori dei campi

      >[!IMPORTANT]
      >
      ><!-- * If users have Contribute or Manage permissions to the workspace and the record type, you can give them Manage permissions to the field. The View permission is dimmed.-->
      >* Non è possibile concedere agli utenti un&#39;autorizzazione inferiore per il campo se dispongono di Contribute o di un&#39;autorizzazione superiore per il tipo di record.
      >
      >* Non puoi concedere autorizzazioni a utenti che non si trovano nell’area di lavoro. Gli utenti che non dispongono di autorizzazioni per l’area di lavoro e il tipo di record non possono accedere a nessuno dei campi. Potranno accedere ai campi quando ottengono le autorizzazioni per l’area di lavoro e i tipi di record.

1. Fai clic su **Salva**.

   Il campo ora è condiviso con altri utenti.

   <!--
    Not possible for fields: 
    The users you shared the field with receive both an in-app and email notification about having been given permissions to the field.
    For information, see [Adobe Workfront Planning notifications: article index](/help/quicksilver/planning/notifications/notifications-information.md).
    -->

## Rimuovere le autorizzazioni per un campo

Puoi rimuovere le autorizzazioni degli utenti da un campo. Tuttavia, manterranno almeno le autorizzazioni View (Visualizzazione) per l’area di lavoro e il tipo di record, che concedono loro almeno le autorizzazioni View (Visualizzazione) per il campo.

È necessario rimuoverne l&#39;accesso dall&#39;area di lavoro se si desidera che non dispongano di autorizzazioni per i tipi di record o i campi nell&#39;area di lavoro.

Non è possibile rimuovere un utente dalle autorizzazioni ereditate.

{{step1-to-planning}}

1. Aprire l&#39;area di lavoro di cui si desidera interrompere la condivisione dei campi, quindi fare clic su una scheda del tipo di record. Verrà aperta la pagina del tipo di record.
1. Dalla vista tabella, passa il puntatore del mouse sul nome dell&#39;intestazione di colonna di un campo, fai clic sul menu **Altro** ![Altro menu](assets/more-menu.png), quindi fai clic su **Condividi campo**.

   Viene visualizzata la casella **Condividi**.
1. Individuare l&#39;utente, il gruppo, il team, la società o la mansione che si desidera rimuovere, espandere il menu a discesa delle autorizzazioni a destra del nome, quindi fare clic su **Rimuovi**.

1. Fai clic su **Salva**.

   Le persone non dispongono più delle autorizzazioni indicate per il campo. Tuttavia, dispongono ancora delle autorizzazioni per il tipo di record e l’area di lavoro, a meno che non vengano rimosse anche da tali autorizzazioni.

   Agli utenti che sono stati rimossi dall’accesso al campo non viene notificato di non disporre più di queste autorizzazioni.
