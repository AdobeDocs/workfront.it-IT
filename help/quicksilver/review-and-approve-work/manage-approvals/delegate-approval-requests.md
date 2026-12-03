---
product-area: projects
navigation-topic: approvals
title: Delegare la richiesta di approvazione
description: La delega delle richieste di approvazione ti consente di assegnare a un altro utente il compito di approvare le richieste per un determinato periodo di tempo, ad esempio se ti trovi fuori sede in vacanza.
author: Courtney
feature: Work Management, Digital Content and Documents
exl-id: 01b76dd5-98cb-4f0d-97ff-7e665f843a9c
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/NaHz1Kof1NTCYBST3qhAy-K8BQZKvqOoI1VCEyA2yXM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b2851ec8394a87b9ea4c73950c170bcb73aeb2e1
workflow-type: tm+mt
source-wordcount: '1499'
ht-degree: 2%
---
# Delegare la richiesta di approvazione

{{highlighted-preview}}

Puoi delegare temporaneamente il lavoro che ti è stato assegnato mentre sei fuori sede. Puoi delegare le assegnazioni di attività e problemi, oppure puoi delegare le richieste di approvazione. Questo articolo descrive come delegare le richieste di approvazione. Per informazioni sulla delega delle assegnazioni di attività e problemi, vedere [Delegare attività e problemi](../../manage-work/delegate-work/how-to-delegate-work.md).

Puoi delegare i seguenti tipi di approvazione, indipendentemente da come ti è stata assegnata l’approvazione (sia che sia assegnata direttamente a te, a un team di cui sei membro o al tuo ruolo lavorativo):

* Approvazioni progetto
* Approvazioni attività
* Approvazioni problemi
* <span class="preview">Approvazioni documenti</span>

Non puoi delegare le approvazioni di schede orario, documenti o bozze. <span class="preview">Nell&#39;ambiente di anteprima è ora possibile delegare le approvazioni dei documenti. </span>

>[!NOTE]
>
>Per evitare incoerenze con le date pianificate per la delega delle approvazioni, è consigliabile che il fuso orario del profilo utente corrisponda a quello della pianificazione. Per ulteriori informazioni, consulta i seguenti articoli:
>
>* [Crea una pianificazione](../../administration-and-setup/set-up-workfront/configure-timesheets-schedules/create-schedules.md)
>* [Modifica il profilo di un utente](../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md)
>

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 </col> 
 <col> 
 </col> 
 <tbody> 
  <tr> 
   <td role="rowheader"><p>Pacchetto Adobe Workfront</p></td> 
   <td> <p>Qualsiasi</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licenza di Adobe Workfront</p></td> 
   <td>
   <p>Chiaro o superiore</p>
   <p>Revisione o successiva</p> 
   </td> 
  </tr> 
 </tbody> 
</table>

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Comprendere l’accesso degli utenti per le approvazioni delegate

Durante il periodo di approvazione designato, l’utente a cui deleghi una richiesta di approvazione dispone delle seguenti capacità:

* Può approvare o rifiutare le richieste di approvazione esistenti se non è stata presa alcuna decisione
* Può approvare e rifiutare nuove richieste di approvazione ricevute durante un periodo di tempo specificato
* È concesso l’accesso di visualizzazione agli oggetti in attesa di approvazione

  >[!NOTE]
  >
  >L’amministratore Adobe Workfront può impedire agli utenti di accedere a determinati tipi di oggetti. Quando un utente non ha accesso a un tipo di oggetto e all’utente viene delegata un’approvazione di tale tipo, l’utente non ha accesso alla visualizzazione dell’oggetto. Tuttavia, l&#39;utente può ancora approvare o rifiutare le richieste di approvazione dalla **Home** pagina, come descritto in [Approvazione del lavoro](../../review-and-approve-work/manage-approvals/approving-work.md).\
  >Ad esempio, l&#39;utente A appartiene al gruppo A. L&#39;amministratore di Workfront ha limitato i diritti di accesso del Gruppo A in modo che gli utenti di questo gruppo non possano visualizzare le attività all&#39;interno di Workfront. Se una richiesta di approvazione di un’attività è delegata all’Utente A, quest’ultimo non può visualizzare l’attività a cui è associata l’approvazione. Tuttavia, l’utente A può approvare o rifiutare la richiesta di approvazione dalla home page.

  Per informazioni su come l&#39;amministratore di Workfront può limitare l&#39;accesso ai tipi di oggetto all&#39;interno del programma di installazione, vedere [Creare o modificare livelli di accesso personalizzati](../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md). 

Dopo l&#39;interruzione o l&#39;annullamento della delega di approvazione, l&#39;utente designato come approvatore:

* Non dispone più dell&#39;accesso per approvare il lavoro per gli elementi che richiedono l&#39;approvazione
* Continua ad avere accesso in visualizzazione agli elementi di lavoro\
  Gli utenti a cui è stato concesso l’accesso di visualizzazione agli oggetti tramite una delega di approvazione conservano tale accesso anche dopo l’interruzione o il richiamo della delega di approvazione. Per rimuovere l’accesso in visualizzazione a qualsiasi oggetto a cui l’utente aveva accesso durante il periodo di delega delle approvazioni, devi passare all’oggetto e rimuovere i diritti di accesso direttamente dall’oggetto.

<div class="preview">

## Comprendere l’accesso degli utenti per le approvazioni di documenti delegati in Anteprima

Durante il periodo di delega, l&#39;utente delegato può eseguire le operazioni seguenti per le approvazioni dei documenti:

* Prendere decisioni sulle richieste di approvazione e revisione dei documenti esistenti assegnate all&#39;utente, incluse le richieste su cui è già stata presa una decisione.
* Prendere decisioni sull&#39;approvazione di nuovi documenti e rivedere le richieste ricevute durante il periodo di delega.
* Visualizza i documenti in attesa della tua approvazione.
* Consente di intervenire dal widget Approvazioni personali, dalla pagina dei dettagli del documento o dal pannello di riepilogo.

Possono intraprendere solo le azioni disponibili per il tuo ruolo:

* Se si è un approvatore, è possibile selezionare Approva, Approve with changes (Approva con modifiche) o Needs work (Deve funzionare).
* Se sei un revisore, puoi selezionare Completa revisione. Non possono prendere decisioni di approvazione sul documento.

Le decisioni prese dall&#39;utente vengono conteggiate come decisioni, in modo che le approvazioni dei documenti continuino a muoversi mentre l&#39;utente è fuori sede. Quando ritorni, puoi rivedere le loro decisioni e modificarle o revocarle, se necessario.

Nel flusso di lavoro di approvazione, nelle decisioni delegate vengono visualizzati entrambi i nomi, in modo da poter vedere chi ha preso ogni decisione per conto dell’utente.

Dopo l&#39;interruzione della delega, l&#39;utente a cui è stata delegata non potrà più prendere o modificare decisioni sulle approvazioni dei documenti, incluse le revisioni già aperte. Mantengono l’accesso in visualizzazione ai documenti a cui hanno ricevuto accesso tramite la delega. Per rimuovere questo accesso, rimuoverlo da ogni documento.

>[!IMPORTANT]
>
>Questo non si applica alle approvazioni di bozze. Non è possibile delegare le approvazioni delle bozze e gli utenti a cui sono delegate le approvazioni dei documenti non hanno accesso alle approvazioni delle bozze.


</div>

## Delega le tue approvazioni a un altro utente {#delegate-your-approvals-to-another-user}

Puoi delegare i seguenti tipi di approvazione, indipendentemente da come ti è stata assegnata l’approvazione (sia che sia assegnata direttamente a te, a un team di cui sei membro o al tuo ruolo lavorativo):

* Approvazioni progetto
* Approvazioni attività
* Approvazioni problemi
* <span class="preview">Approvazioni documenti</span>

Non puoi delegare le approvazioni di schede orario, documenti o bozze. <span class="preview">Nell&#39;ambiente di anteprima è ora possibile delegare le approvazioni dei documenti.</span>

Quando deleghi le approvazioni, tieni presente quanto segue:

* Quando deleghi le approvazioni, tutte le tue approvazioni vengono delegate. Non è possibile delegare singole richieste di approvazione.
* È possibile delegare le approvazioni a un solo utente; non è possibile delegare le approvazioni a più utenti contemporaneamente.\
  Tutte le approvazioni per tutti i progetti, attività, problemi e <span class="preview">documenti</span> sono delegate all&#39;utente designato.
* Un massimo di 5 utenti può delegare le approvazioni allo stesso utente contemporaneamente. In altre parole, un singolo utente non può essere designato come approvatore temporaneo per più di 5 utenti contemporaneamente.
* L’attività relativa alle approvazioni viene visualizzata nella scheda Aggiornamenti > Attività di sistema. Sia l’utente che delega l’approvazione sia l’utente a cui vengono delegate le approvazioni ricevono una notifica e-mail relativa all’attività di approvazione.


### Delega le approvazioni dall’area Home


Per delegare le approvazioni a un altro utente:

1. Fai clic sull&#39;icona **[!UICONTROL Main Menu]** ![Main Menu](assets/main-menu-icon.png) nell&#39;angolo superiore destro, quindi fai clic su **[!UICONTROL Home]**.
1. (Condizionale) Fai clic su **Personalizza** per aggiungere il widget **Le mie approvazioni**.
1. Vai al widget Le mie approvazioni, quindi fai clic su **Delega le mie approvazioni**.

   >[!NOTE]
   >
   >Gli amministratori di Workfront possono disattivare le deleghe di approvazione dall’area di configurazione. Se le deleghe di approvazione sono disattivate, il pulsante Delega approvazioni non viene visualizzato.

   ![Delega le approvazioni in home](assets/delegate-approvals-home.png)

1. Specifica le seguenti informazioni nella sezione Delegate My Approvals (Delega le mie approvazioni):

   * **Nome**: inizia a digitare il nome dell&#39;utente a cui desideri delegare le approvazioni, quindi fai clic sul nome quando viene visualizzato nel menu a discesa.
   * **Data inizio**: seleziona la data in cui le approvazioni iniziano a essere inoltrate. L’inoltro inizia alle 00:00 del mattino successivo alla data selezionata.\
     La data di inizio deve essere la data corrente o una data futura.
   * **Data di fine**: eseguire una delle operazioni seguenti:
     * Seleziona la data in cui le approvazioni non verranno più inoltrate. L’inoltro termina alle 23:59 della data selezionata.
     * Seleziona **Nessuna data di fine** per configurare Workfront in modo da delegare le approvazioni a tempo indefinito.

1. Fai clic su **Salva**.

### Delegare le approvazioni dal profilo utente

1. Fai clic sull&#39;icona **Main Menu** > **your name** > **Time Off** nel pannello a sinistra.
1. Fai clic su **Delega approvazioni**.

   >[!NOTE]
   >
   >Gli amministratori di Workfront possono disattivare le deleghe di approvazione dall’area di configurazione. Se le deleghe di approvazione sono disattivate, il pulsante Delega approvazioni non viene visualizzato.

1. Specifica le seguenti informazioni nella sezione Delegate My Approvals (Delega le mie approvazioni):

   * **Nome**: inizia a digitare il nome dell&#39;utente a cui desideri delegare le approvazioni, quindi fai clic sul nome quando viene visualizzato nel menu a discesa.
   * **Data inizio**: seleziona la data in cui le approvazioni iniziano a essere inoltrate. L’inoltro inizia alle 00:00 del mattino successivo alla data selezionata.\
     La data di inizio deve essere la data corrente o una data futura.
   * **Data di fine**: eseguire una delle operazioni seguenti:
     * Seleziona la data in cui le approvazioni non verranno più inoltrate. L’inoltro termina alle 23:59 della data selezionata.
     * Seleziona **Nessuna data di fine** per configurare Workfront in modo da delegare le approvazioni a tempo indefinito.

## Aggiornare o interrompere una delega di approvazione {#update-or-stop-an-approval-delegation}

1. Fai clic sull&#39;icona **[!UICONTROL Main Menu]** ![Main Menu](assets/main-menu-icon.png) nell&#39;angolo superiore destro, quindi fai clic su **[!UICONTROL Home]**.
1. (Condizionale) Fai clic su **Personalizza** per aggiungere il widget **Le mie approvazioni**.

1. Vai al widget Le mie approvazioni, quindi fai clic su **Modifica delega**.
   ![Modifica deleghe](assets/edit-delegations.png)
<!--
   Or

   If your system or group administrator enabled task and issue delegation, click **Edit delegation**, then click **Delegate approvals**.
   -->

1. (Condizionale) Effettua una delle seguenti operazioni:

   * Per aggiornare la delega di approvazione esistente: modifica le informazioni visualizzate, quindi fai clic su **Salva**.

   * Per interrompere la delega esistente: fare clic su **Interrompi delega**, quindi fare clic su **Interrompi delega** per confermare.

## Visualizza approvazioni delegate {#view-delegated-approvals}

Nel widget Approvazioni personali è possibile visualizzare solo i seguenti tipi di deleghe di approvazione:

* Approvazioni progetto
* Approvazioni attività
* Approvazioni problemi
* <span class="preview">Approvazioni documenti</span>

Per visualizzare le approvazioni delegate:

1. Fai clic sull&#39;icona **[!UICONTROL Main Menu]** ![Main Menu](assets/main-menu-icon.png) nell&#39;angolo superiore destro, quindi fai clic su **[!UICONTROL Home]**.
1. (Condizionale) Fai clic su **Personalizza** per aggiungere il widget **Le mie approvazioni**.
1. Nel widget **Le mie approvazioni**, fai clic sul menu a discesa **Filtra**, quindi fai clic su **Approvazioni delegate**.\
   Tutte le approvazioni delegate all&#39;utente vengono visualizzate nell&#39;elenco. <span class="preview">Le approvazioni di documenti delegati mostrano il nome dell&#39;utente che le ha delegate all&#39;utente.</span>
