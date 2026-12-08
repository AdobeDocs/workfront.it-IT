---
user-type: administrator
product-area: system-administration;setup
navigation-topic: system-tracked-update-feeds
title: Configurare gli aggiornamenti di sistema
description: Workfront genera aggiornamenti automatici di sistema nell'area [!UICONTROL Aggiornamenti] di un oggetto per registrare le modifiche eseguite dagli utenti sull'oggetto. In qualità di amministratore [!DNL Workfront], puoi configurare i campi oggetto e le azioni [!DNL Workfront] di cui tenere traccia per registrare gli aggiornamenti di sistema.
author: Alina
feature: System Setup and Administration
role: Admin
exl-id: 54fc3f77-57d1-47f1-8e16-73626a6733ec
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/xucBhD4dm4gA-BJt-mqb3Lstxgc5NFGd49rJhX1MGRk'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '1036'
ht-degree: 9%
---
# Configurare gli aggiornamenti del sistema

<!-- Audited: 08/2025 -->


<span class="preview">Le informazioni contenute in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti. Dopo il rilascio in anteprima, le stesse funzioni sono disponibili mensilmente nell’ambiente di produzione per i clienti che hanno abilitato i rilasci rapidi. </span>

<span class="preview">Per informazioni sulle versioni rapide, vedere [Abilitare o disabilitare le versioni rapide per l&#39;organizzazione](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

[!DNL Adobe Workfront] genera aggiornamenti automatici di sistema nell&#39;area [!UICONTROL Aggiornamenti] di un oggetto per registrare i seguenti eventi:

* Modifiche apportate dagli utenti in un campo oggetto
* Azioni eseguite dagli utenti su un oggetto

Questi aggiornamenti di sistema includono i seguenti tipi di informazioni:

* La modifica apportata
* Nome dell&#39;utente che ha apportato la modifica
* Ora e data della modifica

Per ulteriori informazioni sugli aggiornamenti del sistema, vedere [Aggiornamenti monitorati dal sistema](../system-tracked-update-feeds/system-tracked-update-feeds.md).

In qualità di amministratore [!DNL Workfront], puoi configurare i campi oggetto e le azioni [!DNL Workfront] di cui tenere traccia per registrare gli aggiornamenti di sistema.

Ad esempio, [!DNL Workfront] potrebbe tenere traccia di tutte le modifiche apportate dagli utenti ai nomi dei problemi nel sistema. Qualsiasi modifica del nome del problema viene quindi visualizzata come aggiornamento di sistema nell&#39;area [!UICONTROL Aggiornamenti] del problema.

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!DNL Adobe Workfront] pacchetto</td> 
   <td><p>Qualsiasi</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!DNL Adobe Workfront] licenza</td> 
   <td><p>[!UICONTROL Standard]</p>
   <p>[!UICONTROL Piano]</p>
   </td> 
  </tr>  
  <tr> 
   <td role="rowheader">Configurazioni del livello di accesso</td> 
   <td><p>[!UICONTROL Amministratore di sistema]</p></td>
  </tr> 
 </tbody> 
</table>

*Per ulteriori dettagli sulle informazioni contenute in questa tabella, vedere [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:
<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!DNL Adobe Workfront] plan</td> 
   <td>Any</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!DNL Adobe Workfront] license*</td> 
   <td><p>New: [!UICONTROL Standard]</p>
   Or
   <p>Current: [!UICONTROL Plan]</p>
   </td> 
  </tr>  
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td>[!UICONTROL System Administrator]</td>
  </tr> 
 </tbody> 
</table>
-->

## Determinare i campi [!DNL Workfront] tracciati per un tipo di oggetto

È possibile determinare quali informazioni [!DNL Workfront] tiene traccia quando gli utenti modificano le informazioni associate a un determinato tipo di oggetto nell&#39;intera interfaccia [!DNL Workfront]. A tale scopo, aggiungere o rimuovere i campi di cui si desidera tenere traccia in [!DNL Workfront] per il tipo di oggetto.

>[!NOTE]
>
>* [!DNL Workfront] non può tenere traccia e registrare gli aggiornamenti sui campi personalizzati calcolati.
>* Puoi personalizzare l’aggiornamento del sistema per progetti, attività, problemi, portfolio, programmi e utenti. Non è possibile personalizzare l&#39;aggiornamento di sistema per modelli, documenti o schede orario, ma [!DNL Workfront] registra gli aggiornamenti di sistema per questi oggetti.
>


### Aggiungi i campi di cui vuoi tenere traccia [!DNL Workfront] {#add-fields-you-want-workfront-to-track}

È possibile aggiungere i campi di cui si desidera tenere traccia in [!DNL Workfront] per un particolare tipo di oggetto nell&#39;interfaccia [!DNL Workfront]. Quando gli utenti modificano le informazioni in tale campo, [!DNL Workfront] registra le informazioni sulla modifica come aggiornamento di sistema nell&#39;area [!UICONTROL Aggiornamenti] per l&#39;oggetto.

>[!NOTE]
>
>Nei feed di aggiornamento è possibile tenere traccia di un massimo di 300 campi incorporati e personalizzati. Se tieni traccia del numero massimo di campi e desideri tenere traccia di campi aggiuntivi non visualizzati nella scheda secondaria [!UICONTROL Tutti i campi], devi prima rimuovere alcuni dei campi tracciati per poter tenere traccia dei nuovi campi. Per ulteriori informazioni sulla rimozione dei campi dai campi di aggiornamento, vedere [Rimuovere i campi che non si desidera tenere traccia](#remove-fields-you-don-t-want-tracked).

{{step-1-to-setup}}

1. Nel pannello a sinistra, fai clic su **[!UICONTROL Interfaccia]**, quindi su **[!UICONTROL Aggiorna feed]**.
1. (Facoltativo) Nella scheda **Campi tracciati**, a seconda dei tipi di campi che si desidera tracciare nel feed di aggiornamento, selezionare una delle seguenti opzioni nel menu a discesa:

   * **Tutti i campi**: visualizza un elenco di campi predefiniti e personalizzati.
   * **Campi predefiniti**: visualizza un elenco di campi predefiniti.
   * **Campi personalizzati**: visualizza un elenco di campi personalizzati. È necessario creare i campi personalizzati prima che siano disponibili nell’elenco.

1. Fai clic su **[!UICONTROL Aggiungi campi]**, quindi seleziona dall&#39;elenco a discesa l&#39;oggetto di cui desideri tenere traccia.

   La selezione manuale dei campi non è disponibile per tutti gli oggetti con un&#39;area Aggiornamenti.

   Select dai campi per i seguenti oggetti:

   * Progetto
   * Attività
   * Problema
   * Portfolio
   * Programma
   * Utente

   Viene visualizzata la casella **Aggiungi campi** per ogni oggetto selezionato.
1. Nella casella **Aggiungi campi**, inizia a digitare un campo predefinito (standard) o personalizzato per l&#39;oggetto, quindi selezionalo quando viene visualizzato nell&#39;elenco.

   >[!NOTE]
   >
   >Se [!DNL Workfront] sta già tenendo traccia del campo, non è possibile aggiungerlo una seconda volta dall&#39;elenco.

1. Dopo aver aggiunto tutti i campi che desideri monitorare in [!DNL Workfront], fai clic su **[!UICONTROL Aggiungi]**.
I campi incorporati aggiunti vengono visualizzati nella scheda secondaria **[!UICONTROL Campi incorporati]** e i campi personalizzati nella scheda secondaria **[!UICONTROL Campi personalizzati]**.
La scheda secondaria **[!UICONTROL Tutti i campi]** mostra sia i campi incorporati che quelli personalizzati di cui [!DNL Workfront] tiene traccia.

### Rimuovi i campi che non desideri tracciare {#remove-fields-you-don-t-want-tracked}

È possibile rimuovere i campi di cui non si desidera tenere traccia per un particolare tipo di oggetto nell&#39;interfaccia [!DNL Workfront].

{{step-1-to-setup}}

1. Fare clic su **[!UICONTROL Interfaccia]**, quindi su **[!UICONTROL Aggiorna feed]**.

1. Nella scheda **[!UICONTROL Campi tracciati]**, selezionare la scheda secondaria **[!UICONTROL Tutti i campi]**. Vengono visualizzati sia i campi incorporati che quelli personalizzati attualmente tracciati.

1. Select il campo di cui vuoi interrompere il tracciamento, quindi fai clic sull&#39;icona **[!UICONTROL Rimuovi]** ![Rimuovi icona](assets/remove-icon.png).

1. Nella casella **[!UICONTROL Rimuovi campo]** visualizzata fare clic su **[!UICONTROL Sì, rimuovi]** per confermare.

   Eventuali aggiornamenti sui campi tracciati in precedenza vengono mantenuti nell&#39;area [!UICONTROL Aggiornamenti] in cui sono stati registrati.

## Determinare le azioni [!DNL Workfront] tracciate per un tipo di oggetto

È possibile avere [!DNL Workfront] azioni di tracciamento eseguite dagli utenti sugli oggetti nell&#39;interfaccia [!DNL Workfront].

Ad esempio, [!DNL Workfront] può registrare un aggiornamento ogni volta che un utente cambia un&#39;assegnazione a un&#39;attività o a un problema.

La modifica viene quindi visualizzata come aggiornamento del sistema nell&#39;area [!UICONTROL Aggiornamenti] per l&#39;attività o il problema.

Quando disattivi un&#39;azione, qualsiasi aggiornamento registrato in precedenza su tale azione viene mantenuto nell&#39;area [!UICONTROL Aggiornamenti] in cui è stato registrato. [!DNL Workfront] interrompe la registrazione di nuovi aggiornamenti per l&#39;azione disabilitata.

Nella tabella seguente sono descritte le azioni che è possibile tenere traccia degli oggetti in [!DNL Workfront]:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <col> 
 <thead> 
  <tr> 
   <th><strong>Azione</strong> </th> 
   <th><strong>Oggetti a cui si applica l'azione</strong> </th> 
   <th><strong>Stato predefinito</strong> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td>Assegnazione cambiata</td> 
   <td>Attività, problemi</td> 
   <td> <p>Abilitata</p> </td> 
  </tr> 
  <tr> 
   <td>Linea di base eliminata</td> 
   <td>Progetti</td> 
   <td> <p>Disabilitata</p> </td> 
  </tr> 
  <tr> 
   <td>Record fatturazione creato o eliminato</td> 
   <td>Progetti</td> 
   <td> <p>Abilitata</p> </td> 
  </tr> 
  <tr> 
   <td>Documento creato o eliminato</td> 
   <td>Progetti, attività, problemi, portafogli, programmi</td> 
   <td> <p>Abilitata</p> </td> 
  </tr> 
  <tr> 
   <td>Spesa creata o eliminata</td> 
   <td>Progetti, attività</td> 
   <td> <p>Abilitata</p> </td> 
  </tr> 
  <tr> 
   <td>Ora registrata o eliminata</td> 
   <td>Progetti, attività, problemi</td> 
   <td> <p>Abilitata</p> </td> 
  </tr> 
  <tr> 
   <td>Problema eliminato</td> 
   <td>Progetti</td> 
   <td> <p>Abilitata</p> </td> 
  </tr> 
  <tr> 
   <td>Attività eliminata</td> 
   <td>Progetti</td> 
   <td> <p>Abilitata</p> </td> 
  </tr> 
  <tr> 
   <td>L'accesso di un utente è cambiato</td> 
   <td>Progetti, attività, problemi, documenti, portafogli, programmi</td> 
   <td> <p>Abilitata</p> </td> 
  </tr> 
  <tr> 
   <td>Abbona oggetto commento</td> 
   <td>Progetti, attività, problemi</td> 
   <td> <p>Abilitata</p> </td> 
  </tr> 
 </tbody> 
</table>

Per configurare le azioni di cui tenere traccia [!DNL Workfront]:

{{step-1-to-setup}}

1. Fare clic su **[!UICONTROL Interfaccia]**, quindi su **[!UICONTROL Aggiorna feed]**.

1. Fare clic sulla scheda **[!UICONTROL Azioni]**.

1. Select la casella di controllo di un’azione per abilitarla o deselezionarla per disabilitarla.
1. Fai clic su **[!UICONTROL Salva]**.

   <span class="preview">Il pulsante **Salva** è stato rimosso dall&#39;ambiente di anteprima e le modifiche vengono salvate automaticamente. </span>


