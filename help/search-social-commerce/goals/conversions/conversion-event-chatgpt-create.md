---
title: Créer un événement de conversion [!DNL ChatGPT Ads]
description: Découvrez comment créer un événement de conversion pour un compte [!DNL ChatGPT Ads] et l’associer à une campagne.
feature: Conversions
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
source-git-commit: fe08aecf6e525edee125f7022160b14451492b25
workflow-type: tm+mt
source-wordcount: '314'
ht-degree: 0%
---
# Créer un événement de conversion [!DNL ChatGPT Ads]

*Les publicités dans [!DNL ChatGPT] sont une fonctionnalité pilote de[!DNL OpenAI]*

Un événement de conversion définit l’action que vous souhaitez mesurer, telle qu’un achat ou un enregistrement. Créez l’événement pour un compte [!DNL ChatGPT Ads], puis associez-le à une campagne.

Avant de commencer, [créez et implémentez un pixel](conversion-pixel-chatgpt-create.md) pour le compte. La création d’un événement de conversion nécessite l’autorisation de modifier les conversions.

## Créer un événement de conversion

1. Dans le menu principal, cliquez sur **[!UICONTROL Goals]>[!UICONTROL Conversions]**.

1. Cliquez sur l’onglet **[!UICONTROL ChatGPT Ads]**.

1. Sélectionnez le compte dans la liste **[!UICONTROL ChatGPT ad account]**.

1. Cliquez sur **[!UICONTROL Conversion Events]**, puis sur **[!UICONTROL Create conversion event]** en haut à droite.

1. Spécifiez les [paramètres d&#39;événement de conversion](#conversion-event-settings).

1. Cliquez sur **[!UICONTROL Create event]**.

La création d’un événement dans Search, Social et Commerce n’implémente pas l’événement sur votre site web. Suivez les [!DNL OpenAI] [instructions de mesure de conversion](https://help.openai.com/en/articles/20001409-conversion-measurement) pour envoyer l’événement correspondant à partir de votre site web.

## Paramètres des événements de conversion {#conversion-event-settings}

**[!UICONTROL Conversion name]:** Nom contenant entre 1 et 30 caractères. Le nom apparaît dans la configuration des rapports et des campagnes.

**[!UICONTROL Data source]:** pixel qui envoie l’événement. Select un pixel existant pour le compte. Si aucun pixel n&#39;est disponible, [créez d&#39;abord un pixel](conversion-pixel-chatgpt-create.md).

**[!UICONTROL Base event]:** action à suivre, telle que *[!UICONTROL Order created]* ou *[!UICONTROL Registration completed]*.

Pour spécifier un événement personnalisé, sélectionnez *[!UICONTROL Enter custom event]* et saisissez le nom de l’événement. Utilisez 1 à 64 lettres minuscules, chiffres, traits de soulignement ou tirets. Le nom ne peut pas être un nom d’événement intégré et doit correspondre à l’événement personnalisé envoyé à partir de votre site web.

**[!UICONTROL Attribution window]:** Période utilisée pour attribuer les conversions en interactions publicitaires : *[!UICONTROL 7 days]*, *[!UICONTROL 14 days]* ou *[!UICONTROL 30 days]*. La valeur par défaut est *[!UICONTROL 30 days]*.

## Associer l’événement à une campagne

Lorsque vous [créez ou modifiez une campagne](/help/search-social-commerce/manage/campaigns/campaign-manage.md), sélectionnez l’événement dans **[!UICONTROL Conversion events]** sur l’onglet **[!UICONTROL Campaign Details]**.

* Pour une nouvelle campagne avec l’objectif *[!UICONTROL Conversions]*, sélectionnez exactement un événement. Vous ne pouvez pas modifier l’événement après avoir enregistré la campagne.

* Pour les campagnes avec l’objectif *[!UICONTROL Clicks]* ou *[!UICONTROL Reach]*, vous pouvez éventuellement sélectionner plusieurs événements.

Pour afficher les performances de conversion, [ajoutez les mesures de conversion à la vue de la campagne](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md).

>[!MORELIKETHIS]
>
>* [Créer un [!DNL ChatGPT Ads] pixel](conversion-pixel-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] paramètres de la campagne](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
