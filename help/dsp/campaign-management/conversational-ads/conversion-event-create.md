---
title: Créer un événement de conversion pour [!DNL ChatGPT Ads]
description: Découvrez comment créer un événement de conversion basé sur les pixels pour suivre ou optimiser les campagnes publicitaires ChatGPT.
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
source-wordcount: '198'
ht-degree: 0%
---
# Créer un événement de conversion pour [!DNL ChatGPT Ads]

*Fonctionnalité Beta*

Un événement de conversion définit une action de site web à mesurer pour vos campagnes [!DNL ChatGPT Ads]. Lorsque vous configurez une [campagne](campaign-manage.md#campaign-settings), vous pouvez sélectionner des événements de conversion pour définir quelles actions de site web comptent comme conversions pour la campagne.

Avant de créer un événement, [créez un pixel de suivi](conversion-pixel-create.md) pour le même compte publicitaire conversationnel à utiliser comme source de l’activité de conversion.

1. Dans le menu principal, cliquez sur **[!UICONTROL Conversational Ads Beta]**.

1. Dans le sous-menu, cliquez sur **[!UICONTROL Conversions]**.

1. Dans le coin supérieur droit, sélectionnez un annonceur et un compte [!DNL ChatGPT Ads].

1. Cliquez sur l’onglet **[!UICONTROL Conversion Events]**.

1. Cliquez sur **[!UICONTROL Create event]**.

1. Spécifiez les paramètres d’événement :

   * **[!UICONTROL Conversion name]:** Entrez un nom de 1 à 30 caractères. Ce nom apparaît dans la configuration des rapports et des campagnes.

   * **[!UICONTROL Data source]:** Select le pixel qui envoie l&#39;événement.

   * **[!UICONTROL Base event]:** Select l’action à suivre, telle que *Commande créée* ou *Lead créé*. Pour spécifier une action personnalisée, sélectionnez **[!UICONTROL Enter custom event]**, puis saisissez le **[!UICONTROL Custom event name]**. Utilisez 1 à 64 lettres minuscules, chiffres, traits de soulignement (`_`) ou tirets (`-`). Un nom d’événement personnalisé ne peut pas être un nom d’événement intégré ou `custom`.

   * **[!UICONTROL Attribution window]:** Select *7 jours*, *14 jours* ou *30 jours* (valeur par défaut).

1. Cliquez sur **[!UICONTROL Create event]**.

>[!MORELIKETHIS]
>
>* [À propos [!DNL ChatGPT Ads] dans DSP](about.md)
>* [Créer un pixel de suivi](conversion-pixel-create.md)
>* [Gérer des campagnes publicitaires conversationnelles](campaign-manage.md)
