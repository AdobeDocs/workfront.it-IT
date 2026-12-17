---
title: Miglioramenti per gli amministratori del primo trimestre 2027
description: Miglioramenti per gli amministratori del primo trimestre 2027
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 19024c853245ac50d6935ecb999ba611ee5db091
workflow-type: tm+mt
source-wordcount: '1179'
ht-degree: 2%
---

# Miglioramenti per gli amministratori del primo trimestre 2027

Questa pagina descrive i miglioramenti per gli amministratori apportati con la versione del primo trimestre 2027 all’ambiente di anteprima. Tali miglioramenti saranno resi disponibili nell’ambiente di produzione come indicato.

Per un elenco di tutte le modifiche disponibili al momento nel ciclo di rilascio del primo trimestre 2027, consulta [Panoramica sulla versione del primo trimestre 2027](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md).

## Nuova preferenza di sistema per applicare la logica di visualizzazione avanzata in caso di modifiche in blocco

>[!NOTE]
>
>Anteprima: 3 dicembre 2026
>Versione rapida di produzione: 17 dicembre 2026
>Produzione per tutti: 21 gennaio 2027
>[!BADGE Prime flusso di lavoro o versione successiva]{type=Informative}

È ora possibile configurare il funzionamento della logica di visualizzazione avanzata durante la modifica in blocco di oggetti, utilizzando una nuova impostazione nelle preferenze di sistema.

Quando si seleziona **Abilita logica di visualizzazione avanzata nella modifica in blocco**, la logica di visualizzazione avanzata viene valutata e applicata durante la modifica in blocco degli oggetti. La visibilità e il comportamento dei campi sono controllati dinamicamente in base alle regole e alle condizioni configurate.

Quando l’opzione non è selezionata, la logica non viene applicata ai campi su oggetti selezionati in blocco.

Al momento, l’opzione è disponibile solo per la logica di visualizzazione avanzata e non per altri tipi di logica.

Per ulteriori informazioni, vedere [Configurare le preferenze di sistema](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md) e [Aggiungere regole di logica ai moduli e ai campi personalizzati](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md).

## Converti logica di visualizzazione di base in logica di visualizzazione avanzata

>[!NOTE]
>
>Anteprima: 3 dicembre 2026
>Versione rapida di produzione: 17 dicembre 2026
>Produzione per tutti: 21 gennaio 2027
>[!BADGE Prime flusso di lavoro o versione successiva]{type=Informative}

Quando a un campo di un modulo personalizzato viene applicata la logica di visualizzazione di base e si attiva l&#39;opzione logica avanzata, la logica di base esistente viene automaticamente convertita in una formula per la logica di visualizzazione avanzata. Non è necessario ricreare la logica.

Per ulteriori informazioni, vedere [Aggiungere regole di logica a campi e moduli personalizzati](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md).

## Aggiungere applicazioni personalizzate come pagine fissate nei modelli di layout

>[!NOTE]
>
>Anteprima: 3 dicembre 2026
>Versione rapida di produzione: 17 dicembre 2026
>Produzione per tutti: 21 gennaio 2027

Gli utenti di sistema possono accedere a un’applicazione personalizzata in Workfront e impostarla come pagina bloccata personale. Questo miglioramento consente agli amministratori di aggiungere un’applicazione personalizzata come pagina bloccata in un modello di layout.

Le applicazioni personalizzate devono essere create separatamente prima di diventare disponibili come opzioni di pagina bloccate nel modello di layout.

Per ulteriori informazioni, vedere [Personalizzare le pagine bloccate utilizzando un modello di layout](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-pinned-pages.md) e [Creare applicazioni personalizzate per Workfront con Adobe App Builder](/help/quicksilver/app-builder/app-builder.md).

<!--

## Control MCP tools access by access level

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now control what each user can do through the Workfront MCP server by setting an MCP tools access level on each access level. Choose from No access, Read, Create, or Update/Delete. Users see, and can call, only the MCP tools their access level allows.

You can set the access for a single access level or for multiple access levels at once.

The Read-only MCP tools and Write MCP tools options in System Preferences have been replaced by MCP tools access levels.

For more information, see [Grant access to MCP tools](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-mcp-tools.md).

## Share companies

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now share companies in Adobe Workfront, the same way you share other objects such as projects and tasks. Users with permission to share companies can grant other users, teams, roles, groups, companies, or business profiles View or Manage permissions on a company. You can also set whether only invited people can access a company or everyone in the system can view it, and copy a link to a company to send to someone.

Administrators can control who can share companies by enabling the Share option for companies in an access level.

For more information, see [Share a company](/help/quicksilver/workfront-basics/grant-and-request-access-to-objects/share-a-company.md) and [Grant access to companies](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-companies.md).

-->

## Modifiche trimestri personalizzati

>[!NOTE]
>
>Anteprima: 3 dicembre 2026
>Versione rapida di produzione: 17 dicembre 2026
>Produzione per tutti: 21 gennaio 2027

L’area Trimestri personalizzati in Configurazione è stata rinominata in Date ed eventi.

A seconda dei pacchetti acquistati dalla società, è possibile che si verifichino le seguenti condizioni come amministratore di sistema:

* Per i clienti con un pacchetto Workfront, l’area Trimestri personalizzati in Configurazione è stata rinominata in Date ed eventi. Le funzionalità in quest’area non sono cambiate per questi clienti.
* Per i clienti con un pacchetto Workfront e Planning, oltre a rinominare l’area Trimestri personalizzati in Date ed eventi, sono state aggiunte alla nuova area anche le tre sezioni seguenti:
  * Trimestri personalizzati
  * Festività regionali
  * Eventi personalizzati

È ora possibile configurare un calendario personalizzato nelle aree aggiuntive che includono festività o eventi personalizzati. Le festività e gli eventi personalizzati vengono visualizzati nelle visualizzazioni Timeline e Calendario in Workfront Planning. Non sono visibili da Workfront.

Per ulteriori informazioni, vedere [Configurare trimestri, date ed eventi personalizzati](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

## Costanti per formule

>[!NOTE]
>
>Anteprima: 2 dicembre 2026
>Rilascio rapido produzione: da definire
>Produzione per tutti: da definire

Gli amministratori ora possono creare costanti formula: espressioni riutilizzabili definite a livello globale a cui è possibile fare riferimento nei campi calcolati. Definisci un&#39;espressione una volta in **Configurazione** > **Forms** personalizzato > **Costanti di formula**, quindi fai riferimento a essa con la sintassi {CONST:constantName} nei campi calcolati in più moduli personalizzati senza duplicare la logica di calcolo. Le costanti formula possono fare riferimento anche ad altre costanti formula.

<!-- NEEDS HELP LINK: the CSV release note has an empty link "For more information, see []()." Add the article before publishing. -->

## Aggiornamento dell’interfaccia per gli elenchi Profili scheda orario e Tipi di ore

>[!NOTE]
>
>Anteprima: 19 novembre 2026
>Versione rapida di produzione: 19 novembre 2026
>Produzione per tutti: 19 novembre 2026
>[!BADGE Fuori pianificazione]{type=Neutral}

Abbiamo aggiornato l’aspetto degli elenchi Timesheet Profiles (Profili scheda orario) e Hour Types (Tipi di ore) nella sezione Setup (Configurazione) e li abbiamo convertiti in elenchi avanzati.

Per informazioni, vedere [Utilizzare elenchi avanzati](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

## Promozione dell&#39;ambiente disponibile per Workfront Planning

>[!NOTE]
>
>Rilascio rapido di produzione e sandbox: 12 novembre 2026
>Produzione, Anteprima, Sandbox per tutti: 17 dicembre 2026
>[!BADGE Fuori pianificazione]{type=Neutral}

>[!NOTE]
>
>La promozione dell&#39;ambiente per Workfront Planning è disponibile solo per i clienti che hanno acquistato un pacchetto Workfront Planning oltre a un pacchetto Workflow. Non è disponibile per i clienti che hanno acquistato Workfront Planning come prodotto standalone.

Gli amministratori di Workfront ora possono promuovere le aree di lavoro di Workfront Planning e i relativi oggetti da un ambiente all&#39;altro, pertanto non è più necessario ricreare le configurazioni manualmente. Ciò consente di risparmiare tempo e di ridurre gli errori associati alla configurazione manuale.

Record, automazioni e campi che non appartengono alle aree di lavoro esportate non possono essere promossi.

Questa funzionalità richiede pacchetti Prime o Ultimate Workflow e Planning, una licenza Standard e l’accesso come amministratore Workfront.

Per informazioni, vedere [Utilizzare la promozione ambiente per Workfront Planning](/help/quicksilver/planning/general/planning-environment-promotion.md).

## Autorizzazioni per la rimozione di un modulo personalizzato allegato

>[!NOTE]
>
>Anteprima: 29 ottobre 2026
>Versione rapida di produzione: 12 novembre 2026
>Produzione per tutti: 21 gennaio 2027

Quando si condivide un modulo personalizzato, è ora possibile impostare le autorizzazioni per gli utenti con l&#39;accesso Gestisci al modulo per rimuovere il modulo dagli oggetti a cui è associato.

Per ulteriori informazioni, vedere [Condividi modulo personalizzato](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/share-access-to-a-custom-form.md).

## Contrassegnare un campo personalizzato come campo in primo piano

>[!NOTE]
>
>Anteprima: 29 ottobre 2026
>Versione rapida di produzione: 17 dicembre 2026
>Produzione per tutti: 21 gennaio 2027

È ora possibile contrassegnare un campo personalizzato come campo in primo piano, nell&#39;elenco dei campi o nella finestra di progettazione di moduli personalizzati. Quando lavori in determinati elenchi e rapporti (ad esempio elenchi di progetti, attività e problemi) e crei filtri, visualizzazioni e raggruppamenti, questi campi vengono visualizzati nella parte superiore dell&#39;elenco dei campi disponibili nella sezione **Campi in primo piano**.

I campi contrassegnati come in primo piano vengono visualizzati anche nella parte superiore della raccolta di campi nel progettista del modulo.

Per ulteriori informazioni, vedere [Creare un modulo personalizzato](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

## Valori verificati sui campi personalizzati durante la modifica del formato

>[!NOTE]
>
>Anteprima: 29 ottobre 2026
>Versione rapida di produzione: 12 novembre 2026
>Produzione per tutti: 21 gennaio 2027

Il sistema ora verifica la presenza di valori non compatibili quando si modifica un formato di campo personalizzato Testo esistente in Numerico o Valuta.

Se i valori esistenti per il campo sono tutti numerici, il sistema aggiorna semplicemente il formato del campo. Tuttavia, se uno dei valori esistenti non è un valore numerico, il sistema visualizza un messaggio di avvertenza che segnala la cancellazione di valori non compatibili quando si salva il campo.

Per ulteriori informazioni, vedere [Creare un modulo personalizzato](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

## Cronologia modifiche ora tiene traccia degli oggetti del dashboard di Canvas

>[!NOTE]
>
>Anteprima: 29 ottobre 2026
>Versione rapida di produzione: 29 ottobre 2026
>Produzione per tutti: 29 ottobre 2026
>[!BADGE Fuori pianificazione]{type=Neutral}

Cronologia modifiche ora registra le modifiche apportate ai dashboard di Canvas. Puoi vedere chi ha creato, aggiornato o eliminato una dashboard o un report, quando lo ha fatto e cosa è cambiato.

Per iniziare a tenere traccia delle modifiche apportate al dashboard di Canvas, è necessario configurare gli oggetti **Dashboard**, **Report** e **Configurazione report** in Configurazione > Tracciamento modifiche > Configurazione.

Per ulteriori informazioni, vedere [Visualizzare e gestire la cronologia modifiche](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/view-and-manage-change-history.md).
