---
title: Créer un pixel de tracking pour [!DNL ChatGPT Ads]
description: Découvrez comment créer un pixel de tracking et copier son code pour mesurer l’activité du site web pour les publicités ChatGPT.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5c8abd9803b9b84634160c93c29da110e232b2a0
workflow-type: tm+mt
source-wordcount: '195'
ht-degree: 0%
---
# Créer un pixel de tracking pour [!DNL ChatGPT Ads]

*Fonctionnalité Beta*

Créez un pixel de tracking pour envoyer l&#39;activité du site web à [!DNL ChatGPT Ads]. Un pixel appartient à un [compte publicitaire conversationnel](account-manage.md) et ne peut pas être partagé entre plusieurs comptes. Après avoir créé le pixel, [créez un événement de conversion qui utilise le pixel](conversion-event-create.md). Chaque campagne peut spécifier des événements de conversion à optimiser vers ou à suivre.

Ces pixels de tracking sont gérés séparément des mesures de conversion dans la vue DSP [!UICONTROL Settings] > [!UICONTROL Conversions].

1. Dans le menu principal, cliquez sur **[!UICONTROL Conversational Ads Beta]**.

1. Dans le sous-menu, cliquez sur **[!UICONTROL Conversions]**.

1. Dans le coin supérieur droit, sélectionnez un annonceur et un compte [!DNL ChatGPT Ads].

1. Cliquez sur l’onglet **[!UICONTROL Pixels]**.

1. Cliquez sur **[!UICONTROL Create pixel]**.

1. Entrez **[!UICONTROL Pixel name]** de 3 à 30 caractères.

1. Cliquez sur **[!UICONTROL Create pixel]**.

1. Dans la boîte de dialogue **[!UICONTROL Copy pixel code]**, cliquez sur **[!UICONTROL Copy pixel code]** pour copier le code.

   Vous pouvez également cliquer sur **[!UICONTROL Copy pixel ID]** pour copier l’identifiant séparément.

1. Cliquez sur **[!UICONTROL Done]**.

1. Ajoutez le code en pixels à chaque page de votre site web sur laquelle vous souhaitez mesurer l’activité.

Pour plus d’informations sur l’implémentation du pixel et l’envoi d’événements, consultez la [!DNL OpenAI] [documentation sur la mesure de conversion](https://help.openai.com/en/articles/20001409-conversion-measurement){target="_blank"}.

Ensuite, [créez un événement de conversion qui utilise le pixel](conversion-event-create.md).

>[!MORELIKETHIS]
>
>* [À propos [!DNL ChatGPT Ads] dans DSP](about.md)
>* [Créer un événement de conversion](conversion-event-create.md)
>* [Gérer des campagnes publicitaires conversationnelles](campaign-manage.md)
