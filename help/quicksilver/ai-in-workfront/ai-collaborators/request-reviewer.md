---
user-type: administrator
product-area: system-administration;setup
title: Richiedi revisore
description: Scopri in che modo Request Reviewer, un collaboratore AI predefinito, controlla le richieste di informazioni mancanti, non chiare o incoerenti.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 4122da6486db9acb0d3cddb9b6bd39cbc6fd8198
workflow-type: tm+mt
source-wordcount: '529'
ht-degree: 5%
---
# Richiedi revisore

<div class="preview">Le informazioni contenute in questa pagina si riferiscono a funzionalità non ancora generalmente disponibili. È disponibile solo nell’ambiente di anteprima per tutti i clienti.</div>

Request Reviewer è un collaboratore AI predefinito che controlla i dettagli, i moduli personalizzati e gli allegati delle richieste per informazioni mancanti, non chiare o incoerenti. Pubblica feedback o apporta modifiche con l’approvazione dell’utente.

Per ulteriori informazioni sui collaboratori basati su IA predefiniti, vedere [Configurare i collaboratori basati su IA predefiniti](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md).

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] pacchetto</td> 
   <td><p>Select, Prime o Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] licenza</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>Configurazioni del livello di accesso</td> 
   <td><p>Per configurare il revisore richieste è necessario essere un amministratore di sistema o un amministratore di gruppo.</p><p>Per utilizzare Request Reviewer (Richiedi revisore) non è necessario un particolare livello di accesso.</p></td> 
  </tr> 
  </tbody> 
</table>

Per informazioni, consulta [Requisiti di accesso nella documentazione di Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Prerequisiti

* La tua organizzazione deve avere Adobe CX Coworker abilitato. Per ulteriori informazioni, vedere [Panoramica di CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* È necessario disporre di crediti CX Enterprise Coworker sufficienti per eseguire le operazioni utilizzate dal revisore richieste.

## Configurare Request Reviewer (Revisore richieste)

{{step-1-to-setup}}

1. Nel menu di navigazione a sinistra, fai clic su **Collaboratori IA**.
1. Fai clic su **Nuovo collaboratore** nell&#39;angolo superiore destro della schermata.
1. Nella pagina **Aggiungi collaboratore**, in **Collaboratori nativi Adobe**, fare clic su **Richiedi revisore**.
1. Nel campo **Nome collaboratore AI** immettere un nome per il collaboratore. Questo è il nome visualizzato nell&#39;elenco degli assegnatari disponibili per un&#39;attività.
1. Nel campo **Descrizione collaboratore AI** immettere una descrizione dello scopo del collaboratore o delle azioni eseguite.
1. Nel campo **Livello di accesso**, selezionare un livello di accesso per questo collaboratore. Questo livello di accesso controlla ciò che il collaboratore può fare, allo stesso modo un livello di accesso controlla ciò che un utente può fare.
1. (Facoltativo) Nel campo **Gruppi**, seleziona i gruppi a cui il collaboratore sarà associato.

   >[!NOTE]
   >
   >Se si è un amministratore di gruppo, in questo campo vengono visualizzati solo i gruppi per i quali si è un amministratore. Gli amministratori dei gruppi devono selezionare almeno un gruppo.

1. Nell&#39;area **Triggers**, controlla quando il collaboratore avvia le attività o i problemi a cui è assegnato. Per impostazione predefinita, il collaboratore inizia quando viene assegnato e il lavoro è pronto per iniziare. Per modificare questa impostazione, fare clic sull&#39;icona **Modifica** e selezionare un trigger. Per ulteriori informazioni, fare clic su **Funzionamento dei trigger**.
1. Fai clic su **Salva**.

   >[!NOTE]
   >
   >Non è necessario fornire credenziali di piattaforma esterna per il revisore richieste. Dopo averlo attivato, il provisioning richiede circa 30 secondi. Viene visualizzato un rotatore finché il collaboratore non è pronto.

Per ulteriori informazioni sulla pagina Aggiungi collaboratore e sugli altri tipi di collaboratori, vedere [Configurare un collaboratore nell&#39;ambiente di anteprima](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Utilizzare Request Reviewer

Per fare in modo che il revisore della richiesta controlli una richiesta:

1. Vai alla richiesta che desideri rivedere.
1. Assegna il revisore richieste alla richiesta. Per informazioni sull&#39;assegnazione di un collaboratore, vedere [Utilizzare agenti di lavoro](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

   Il revisore richieste pubblica i risultati nell&#39;area **Aggiornamenti** della richiesta. Informazioni sull&#39;elenco dei risultati mancanti o non corrispondenti.
1. (Facoltativo) Risposta al messaggio del revisore della richiesta nell&#39;area **Aggiornamenti**.

   Il Revisore richieste aggiorna la richiesta in base alla tua risposta.
