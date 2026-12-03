---
title: Gérer [!DNL ChatGPT Ads] comptes publicitaires conversationnels
description: Découvrez comment créer et gérer des comptes d’annonces conversationnelles ChatGPT Ads et configurer les paramètres de compte dans DSP.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 381a983bb0dd81bdf7eb169c5630cee59a127f42
workflow-type: tm+mt
source-wordcount: '904'
ht-degree: 0%
---
# Gérer [!DNL ChatGPT Ads] comptes publicitaires conversationnels

*Fonctionnalité Beta*

Créez et gérez [[!DNL ChatGPT Ads] des comptes publicitaires conversationnels dans DSP](about.md). »

## La vue [!UICONTROL Conversational Ads Beta] > [!UICONTROL Accounts] {#accounts-view}

L’onglet [!UICONTROL Conversational Ads Beta] > [!UICONTROL Accounts] répertorie les comptes [!DNL OpenAI] de l’annonceur sélectionné. Les informations de chaque compte incluent :

**[!UICONTROL Status]:** Si le compte diffuse actuellement des publicités : *Active* ou *En pause*. Vous ne pouvez pas modifier le statut d’un compte ; contactez l’équipe chargée de votre compte Adobe si vous souhaitez suspendre ou réactiver un compte.

**[!UICONTROL Review status]:** État de révision [!DNL OpenAI] : *En cours de révision*, *Approuvé* ou *Désapprouvé*. Placez le curseur sur le statut pour connaître la raison, le cas échéant.

**[!UICONTROL Active campaigns]:** Le nombre de campagnes actuellement actives dans le compte.

**[!UICONTROL Media Cost]:** Dépenses médias du compte.

**[!UICONTROL Total Cost]:** Les dépenses média du compte plus [!DNL Adobe] frais de technologie et le montant estimé de la taxe.

**[!UICONTROL Conversions]:** Nombre de conversions signalées pour le compte.

### Actions disponibles

* [Afficher les limites de compte](#account-limits)

<!-- * [Refresh information about your accounts](#refresh) -- Add topic below. -->

* [Créer un compte](#account-create)

* [Modification d’un compte](#account-edit)

* [Actualiser la liste des comptes](#account-refresh)

* [Revenir au menu principal de DSP](#return-to-menu)

## Gestion des comptes

### Afficher les limites de compte {#account-limits}

Une limite de compte limite les dépenses totales d’un compte sur une période spécifique. Vous pouvez afficher les limites d’un compte, mais seule votre équipe de compte Adobe peut créer, modifier ou supprimer les limites.

1. Dans le menu principal, cliquez sur **[!UICONTROL Conversational Ads Beta]**.

1. Dans la vue **[!UICONTROL Accounts]**, placez le curseur sur la ligne du compte et cliquez sur **[!UICONTROL ...]>[!UICONTROL View account limit]**.

La page [!UICONTROL Account limits] répertorie chaque limite pour le compte :

**[!UICONTROL Name]:** Nom de la limite.

**[!UICONTROL Amount]:** plafond de dépenses total pour la période limite.

**[!UICONTROL Period]:** Période à laquelle la limite s’applique.

**[!UICONTROL Status]:** *actif*, *à venir* ou *terminé*.

**[!UICONTROL Media Cost]:** Montant dépensé jusqu&#39;à présent dans la période limite.

>[!NOTE]
>
>Vous ne pouvez pas modifier ni supprimer les limites terminées, et les périodes de limite pour le même compte ne peuvent pas se chevaucher.

### Créer un compte d’annonces conversationnelles [!DNL ChatGPT Ads] {#account-create}

Pour créer plus de deux comptes [!DNL ChatGPT Ads] pour un annonceur, contactez l’équipe chargée de votre compte Adobe.

1. Dans le menu principal, cliquez sur **[!UICONTROL Conversational Ads Beta]**.

1. Effectuez l’une des opérations suivantes :

   * (Votre premier compte uniquement) Sur l’écran de bienvenue, cliquez sur **[!UICONTROL Create an Account]**.

   * Dans la vue **[!UICONTROL Accounts]**, sélectionnez un annonceur, puis cliquez sur **[!UICONTROL Create Account]**.

1. Spécifiez les [paramètres du compte](#account-settings).

1. Select la case à cocher **[!UICONTROL I agree to these terms and conditions.]**.

1. Cliquez sur **[!UICONTROL Create account]**.

Les nouveaux comptes sont créés en pause pendant que [!DNL OpenAI] les révise. DSP active le compte une fois qu’il a été approuvé.

### Modifier un compte d’annonce publicitaire conversationnelle [!DNL ChatGPT Ads] {#account-edit}

Vous pouvez modifier le nom du compte, le nom commercial légal, le nom de marque, le site web, la favicon et le paramètre de suivi d’un compte après l’avoir créé.

1. Dans le menu principal, cliquez sur **[!UICONTROL Conversational Ads Beta]**.

1. Dans la vue **[!UICONTROL Accounts]**, placez le curseur sur la ligne du compte et cliquez sur **[!UICONTROL ...]>[!UICONTROL Edit account]**.

1. Modifiez les [paramètres du compte](#account-settings).

1. Cliquez sur **[!UICONTROL Save changes]**.

>[!IMPORTANT]
>
>La modification du nom commercial légal, du nom de marque, du site web ou de la favicon relance l&#39;examen de [!DNL OpenAI] pour le compte. Le compte ne diffusera plus de publicités tant que le compte n’aura pas été réapprouvé. La modification du seul paramètre de tracking ne relance pas la révision du compte.

### Actualiser la liste des comptes {#account-refresh}

Réafficher la liste des comptes lorsque d’autres utilisateurs ont pu apporter des modifications ou des ajouts.

1. Dans le menu principal, cliquez sur **[!UICONTROL Conversational Ads Beta]**.

1. Dans la vue **[!UICONTROL Accounts]**, cliquez sur **[!UICONTROL Refresh]** au-dessus de la liste des comptes.

### Revenir au menu principal de DSP {#return-to-menu}

* Au-dessus du menu principal, cliquez sur **[!UICONTROL Back to DSP]**.

### [!DNL ChatGPT Ads] paramètres du compte publicitaire conversationnel {#account-settings}

**[!UICONTROL Account name]:** Nom utilisé pour identifier le compte publicitaire lorsque vous le gérez.

**[!UICONTROL Use this as your brand and legal business name]:** utilise le nom du compte comme nom de marque et nom commercial légal. Cette option est sélectionnée par défaut. Décochez la case pour saisir des noms distincts.

**[!UICONTROL Legal business name]:** (lorsque vous utilisez des noms distincts) Nom commercial enregistré de l’organisation, tel qu’indiqué sur les documents officiels. [!DNL OpenAI] utilise ce nom pour la vérification et la facturation.

**[!UICONTROL Brand name]:** (lorsque vous utilisez des noms distincts) Nom affiché aux personnes qui voient vos annonces dans [!DNL ChatGPT].

Le compte, l’entreprise légale et les noms de marque doivent chacun inclure entre 2 et 1 000 caractères et ne peuvent pas inclure `<` ou `>`.

**[!UICONTROL Advertiser Website]:** URL du site web de l’annonceur, commençant par `http://` ou `https://`.

**[!UICONTROL Country]:** Le pays dans lequel l&#39;organisation est légalement enregistrée (et non le pays dans lequel vous allez diffuser des annonces). Il doit être identique au pays utilisé pour le contrat DSP de l’organisation. Vous ne pouvez pas modifier cette valeur après avoir enregistré le compte.

**[!UICONTROL Currency]:** (Lecture seule) Devise configurée par l’équipe de votre compte Adobe pour le compte [!DNL ChatGPT Ads]. Il peut s’agir d’une devise différente de celle de votre compte DSP, visible ailleurs dans DSP. **Remarque :** Quelle que soit cette valeur, toutes les factures d’utilisation seront libellées dans la *devise de facturation* utilisée pour le compte DSP.

**[!UICONTROL Timezone]:** (Lecture seule) Fuseau horaire configuré par l’équipe de compte Adobe pour le compte [!DNL ChatGPT Ads]. Il peut s’agir d’un fuseau horaire différent de celui utilisé pour votre compte DSP, visible ailleurs dans DSP. **Remarque :** Quelle que soit cette valeur, toutes les factures d’utilisation représentent le *fuseau horaire de facturation* utilisé pour le compte DSP.

**[!UICONTROL Favicon]:** L’image affichée avec le nom de la marque dans vos publicités. Le fichier doit être au format JPG, PNG ou WEBP et faire au moins 256 x 256 pixels.

Pour charger une icône, cliquez sur **[!UICONTROL Upload favicon]** (nouveaux comptes) ou **[!UICONTROL Replace favicon]** (comptes existants), puis recherchez et sélectionnez un fichier sur votre appareil ou réseau.

**[!UICONTROL Enable Tracking]:** Définit le paramètre de tracking par défaut pour les nouvelles campagnes. Activez le suivi pour capturer et mesurer les performances de la campagne à l’aide du suivi basé sur les suffixes de page de destination. Le suivi est désactivé par défaut pour les nouveaux comptes. Pour la mesure d’Adobe Analytics, commencez par [confirmer l’intégration de l’annonceur](about.md#analytics-tracking), puis activez le suivi pour le compte et sélectionnez une ou plusieurs [!DNL Analytics] suites de rapports à utiliser pour le suivi et les rapports.

Vous pouvez activer ou désactiver le suivi d’une campagne individuelle dans les [paramètres de la campagne](campaign-manage.md#campaign-settings), quel que soit le paramètre du compte.

La mesure de conversion basée sur les pixels nécessite un [pixel de suivi](conversion-pixel-create.md) et un [événement de conversion](conversion-event-create.md) distincts.

**[!UICONTROL Adobe Analytics Report Suite]:** Une ou plusieurs suites de rapports [!DNL Analytics] de l’annonceur disponibles recevront des données de suivi et de création de rapports pour ce compte [!DNL ChatGPT Ads]. Cette sélection spécifique au compte est distincte des paramètres d’intégration [!DNL Analytics] de l’annonceur.

**[!UICONTROL I agree to these terms and conditions.]:** (Nouveaux comptes uniquement) Case à cocher indiquant que vous acceptez les conditions légales. Select la case pour créer un compte.

>[!MORELIKETHIS]
>
>* [À propos [!DNL ChatGPT Ads] dans DSP](about.md)
>* [Gérer des campagnes publicitaires conversationnelles](campaign-manage.md)
