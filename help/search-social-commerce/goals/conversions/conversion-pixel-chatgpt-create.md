---
title: Créer un pixel [!DNL ChatGPT Ads]
description: Découvrez comment créer un pixel pour un compte [!DNL ChatGPT Ads] et copier son code d’installation.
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
source-wordcount: '230'
ht-degree: 0%
---
# Créer un pixel [!DNL ChatGPT Ads]

*Les publicités dans [!DNL ChatGPT] sont une fonctionnalité pilote de[!DNL OpenAI]*

Un pixel [!DNL ChatGPT Ads] mesure l’activité du site web pour un compte [!DNL ChatGPT Ads]. Après avoir créé et implémenté le pixel, vous pouvez l’utiliser comme source de données pour [événements de conversion](conversion-event-chatgpt-create.md). Chaque pixel est enregistré pour l’annonceur sélectionné et ne peut pas être partagé entre les annonceurs.

Avant de commencer, [connectez votre compte publicitaire](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#create-account) à Search, Social et Commerce. La création d’un pixel nécessite l’autorisation de modifier les conversions.

Pour plus d’informations sur le fonctionnement de la mesure de conversion dans [!DNL ChatGPT Ads] et sur l’amélioration de la qualité de la mesure, consultez la [[!DNL ChatGPT Ads] documentation sur la mesure de conversion](https://help.openai.com/en/articles/20001409-conversion-measurement).

1. Dans le menu principal, cliquez sur **[!UICONTROL Goals]>[!UICONTROL Conversions]**.

1. Cliquez sur l’onglet **[!UICONTROL ChatGPT Ads]**.

1. Sélectionnez le compte dans la liste **[!UICONTROL ChatGPT ad account]**.

1. Cliquez sur **[!UICONTROL Pixel]**, puis sur **[!UICONTROL Create pixel]** en haut à droite.

1. Entrez **[!UICONTROL Pixel name]** avec 3 à 30 caractères.

1. Cliquez sur **[!UICONTROL Create pixel]**.

1. Dans la boîte de dialogue **[!UICONTROL Copy Pixel Code]**, cliquez sur ![Copier le code des pixels](/help/search-social-commerce/assets/clone-new.png "Copier le code des pixels ")**[!UICONTROL Copy pixel code]**&#x200B;en regard du code.

   Pour copier le **[!UICONTROL Pixel ID]** séparément, cliquez sur ![Copier l’ID du pixel](/help/search-social-commerce/assets/clone-new.png "Copier l’ID du pixel ")**[!UICONTROL Copy pixel ID]**&#x200B;à côté de l’ID.

1. Ajoutez le code copié à chaque page de votre site web sur laquelle vous souhaitez mesurer l’activité et les conversions. Suivez les [!DNL OpenAI] [instructions de mesure de conversion](https://help.openai.com/en/articles/20001409-conversion-measurement) pour implémenter le pixel et les événements que vous souhaitez suivre.

Ensuite, [créez un événement de conversion](conversion-event-chatgpt-create.md) qui utilise le pixel comme source de données.

>[!MORELIKETHIS]
>
>* [Créer un [!DNL ChatGPT Ads] événement de conversion](conversion-event-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] paramètres de la campagne](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
