---
title: À propos de [!DNL ChatGPT Ads] dans DSP
description: Découvrez les annonces publicitaires ChatGPT dans DSP, notamment l’éligibilité, l’intégration, le suivi Adobe Analytics, la facturation et la gestion des campagnes.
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
source-wordcount: '431'
ht-degree: 0%
---
# À propos de [!DNL ChatGPT Ads] dans DSP

*Fonctionnalité Beta*

Grâce à l’intégration du DSP [!DNL Adobe] avec [!DNL OpenAI Ads], vous pouvez exécuter [!DNL ChatGPT Ads] annonces de cartes de conversation, qui apparaissent dans [!DNL ChatGPT] conversations. Pour cette fonctionnalité, DSP crée un compte publicitaire conversationnel et achète des médias au nom de votre entreprise. Vous ne pourrez pas accéder au compte publicitaire à partir de ads.openai.com. Utilisez cette fonctionnalité pour tester les médias d’IA sans établir de relation directe avec [!DNL ChatGPT Ads].

Vous gérerez vos [!DNL ChatGPT Ads] comptes d’annonces conversationnelles, y compris leurs campagnes, groupes d’annonces et annonces, séparément de vos campagnes DSP standard, qui sont structurées différemment. Vous [afficherez également les données de performances pour [!DNL ChatGPT Ads] les campagnes, les groupes publicitaires et les annonces](campaign-manage.md#campaign-views-about) séparément de vos campagnes DSP.

Dans [!UICONTROL Conversational Ads], vous pouvez également [créer des pixels de suivi](conversion-pixel-create.md) et [événements de conversion](conversion-event-create.md), [gérer des audiences personnalisées](audience-manage.md) et [afficher l’historique des modifications](change-history-view.md) pour vos comptes.

## Admissibilité {#eligibility}

Les critères d’éligibilité pour cette fonctionnalité sont les suivants :

* **Clients [!DNL Search, Social, & Commerce] existants :** Si votre annonceur utilise déjà [!DNL Search, Social, & Commerce], [créez et gérez ses  [!DNL ChatGPT Ads] campagnes dans Search, Social et Commerce](/help/search-social-commerce/manage/campaigns/campaign-manage.md) au lieu de les créer dans DSP.

* **Secteurs d’activité restreints :** Les annonceurs de toutes les catégories peuvent créer des comptes d’annonces conversationnelles. Les catégories restreintes, telles que les services financiers et les soins de santé, nécessitent un examen [!DNL OpenAI] supplémentaire et sont approuvées au cas par cas. La création de compte ne garantit pas la diffusion de la publicité.

Si l’annonceur sélectionné n’est pas éligible, les onglets [!UICONTROL Accounts] et [!UICONTROL Campaigns] en indiquent la raison. Vous pouvez toujours passer à un autre annonceur à l’aide du sélecteur d’annonceurs.

Pour utiliser la fonctionnalité, contactez l’équipe de votre compte [!DNL Adobe] pour commencer le processus d’intégration.

## Suivi de [!DNL Adobe Analytics] pour [!DNL ChatGPT Ads] {#analytics-tracking}

Avec une intégration [!DNL Adobe Analytics for Advertising], vous pouvez mesurer l’activité du site web associée à vos campagnes [!DNL ChatGPT Ads] dans [!DNL Analytics]. DSP envoie les informations suivantes à [!DNL Analytics] : les mesures agrégées de votre campagne (impressions, clics et dépenses multimédia) et les dispositifs de suivi au niveau des clics (y compris l’identifiant unique [ef_id] et les identifiants au niveau des annonces [ID d’annonce, ID de groupe d’annonces, ID de campagne et ID de compte publicitaire]).

Demandez à l’équipe de votre compte [!DNL Adobe] de confirmer que l’intégration de l’annonceur est configurée pour recevoir les données [!DNL ChatGPT Ads]. Pour suivre et signaler les données de la campagne, vous spécifiez les [!DNL Analytics] suites de rapports pour chaque compte [!DNL ChatGPT Ads] au lieu d’utiliser les suites de rapports déjà spécifiées pour l’intégration [!DNL Analytics] de l’annonceur.

Lorsque vous créez ou modifiez un compte, activez le suivi et spécifiez la suite de rapports dans les [paramètres du compte](account-manage.md#account-settings). Vous pouvez également activer ou désactiver le suivi de campagnes individuelles dans les [paramètres de la campagne](campaign-manage.md#campaign-settings).

Cette configuration est distincte de la création d’un [!DNL OpenAI] [pixel de suivi](conversion-pixel-create.md) et de [événements de conversion](conversion-event-create.md).

## Facturation {#billing}

L&#39;utilisation de [!DNL ChatGPT Ads] vous est facturée à la fin du mois avec vos autres factures, en utilisant la devise et le fuseau horaire de facturation de votre compte DSP (indépendamment de la [devise et du fuseau horaire utilisés pour le [!DNL ChatGPT Ads] compte](account-manage.md#account-settings)). Pour toute question sur la facturation, contactez votre équipe de compte [!DNL Adobe].

>[!MORELIKETHIS]
>
>* [Gérer [!DNL ChatGPT Ads] les comptes publicitaires conversationnels](account-manage.md)
>* [Gérer [!DNL ChatGPT Ads] les campagnes publicitaires conversationnelles, les groupes publicitaires et les publicités](campaign-manage.md)
