---
title: Implémenter [!DNL Google Ads] campagnes de performances maximales
description: Découvrez le workflow de configuration de [!DNL Google Ads] campagnes Performance Max.
exl-id: 4208774c-e4dd-499d-987e-933fe073c04f
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2vNnyo0W66ZuIZ3cY1nlSYWTjEPOiNXkc-ppbuxNMnI'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: e8b0ea68e69738457b4cd7b7384209ff92216736
workflow-type: tm+mt
source-wordcount: '762'
ht-degree: 0%
---
# Implémenter [!DNL Google Ads] campagnes de performances maximales

Dans les campagnes [!DNL Google Ads] Performance Max, vous ne configurez pas de groupes publicitaires, de publicités ou de mots-clés. Au lieu de cela, dans les paramètres de la campagne, vous spécifiez un ou plusieurs groupes de ressources, qui incluent des titres, des descriptions, des images chargées, des logos et [!DNL YouTube videos]. [!DNL Google Ads] combine automatiquement les ressources pour diffuser des annonces en fonction du canal (par exemple [!DNL YouTube], [!DNL Gmail] ou [!DNL Search]).

Vous pouvez afficher vos campagnes « Performances max » existantes, avec des données de performances au format tableau et graphique de tendances, dans la vue [!UICONTROL Manage] > [!UICONTROL Campaigns]. Les données de performances au niveau des campagnes sont également disponibles dans les rapports ainsi que dans Adobe Analytics (pour les annonceurs qui disposent d’une [intégration d’Analytics](/help/integrations/analytics/overview.md)). Les données de performances du groupe de ressources sont disponibles dans « [[!UICONTROL Google Asset Group Performance Report]](/help/search-social-commerce/reports/management/specialty/google-asset-group-performance-report.md) ». Pour afficher les données de performances des campagnes Performance Max dans [!DNL Analytics], la campagne doit utiliser le [code de suivi AMO ID mis à niveau](https://experienceleague.adobe.com/en/docs/analytics/components/dimensions/amo-id#dimension-items) (qui suit l’identifiant de la campagne et l’identifiant du groupe publicitaire).

>[!NOTE]
>
>* Vous pouvez charger des images et des logos ou les sélectionner dans votre [!UICONTROL Asset Library]. Les liens vers les flux de produits [!DNL Google Merchant Center] ne sont pas pris en charge.
>* Seuls les paramètres requis sont disponibles. Pour obtenir des paramètres facultatifs, connectez-vous à l’éditeur [!DNL Google Ads].
>* La prise en charge des groupes de listes n’est pas disponible. Pour gérer et afficher les données des groupes de la liste, connectez-vous à l&#39;éditeur [!DNL Google Ads].

## Étapes de configuration de [!DNL Google Ads] campagnes de performances maximales

Vous pouvez configurer des campagnes de performances maximales individuellement à partir de la vue [!UICONTROL Manage] > [!UICONTROL Campaigns].

1. [Créez une campagne](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) avec **[!UICONTROL Campaign Type]** défini sur **[!UICONTROL Performance Max]** dans l’onglet [!UICONTROL Basic Settings].

   Spécifiez les paramètres sur les onglets [!UICONTROL Campaign Details], [!UICONTROL Budget Options], [!UICONTROL Campaign Targeting] et [!UICONTROL URL Options]. Dans l’onglet [!UICONTROL Additional Campaign Information], entrez éventuellement **[!UICONTROL Negative Keywords]**, saisissez **[!UICONTROL Negative Websites]** et/ou remplacez les options **[!UICONTROL Campaign Tracking]**.

1. Dans la section [!UICONTROL Asset Groups] des paramètres de la campagne, créez des groupes de ressources et spécifiez les ressources de la campagne :

   1. Spécifiez les paramètres du premier groupe de ressources, y compris les images, les logos et les vidéos [!DNL YouTube] facultatives. Vous pouvez charger des images et des logos ou les sélectionner dans votre [!UICONTROL Asset Library] ; pour les vidéos, vous pouvez saisir des URL ou sélectionner des vidéos dans votre [!UICONTROL Asset Library].

      Consultez les [descriptions des paramètres du groupe de ressources](/help/search-social-commerce/manage/campaigns/campaign-settings-google.md) pour comprendre les exigences et les spécifications.

   1. Ajoutez d’autres groupes de ressources, le cas échéant.

1. Cliquez sur **[!UICONTROL Review and Save]**, vérifiez les paramètres, puis cliquez sur **[!UICONTROL Create]**.

1. (Facultatif) Ajoutez la campagne à un portfolio hybride à des fins d’optimisation.

## Bonnes pratiques

* Organisez chaque groupe de ressources autour d’un thème commun, tel qu’une catégorie de produits ou un type de service. Vous pouvez combiner des ressources du même groupe pour créer une annonce publicitaire. Veillez donc à ce qu’elles fonctionnent ensemble. Fournissez une variété de ressources textuelles, d’images et vidéo de haute qualité pour prendre en charge davantage de formats publicitaires et d’inventaires. Consultez l’aide de [!DNL Google Ads] « [Fonctionnement des groupes de ressources](https://support.google.com/google-ads/answer/10724748?hl=en) ».

* Exécutez de nouvelles campagnes pendant au moins six semaines pour donner à [!DNL Google Ads] le temps au machine learning de collecter des données et d’optimiser les performances avant d’évaluer les résultats. Évitez les modifications fréquentes des budgets, des stratégies d’enchères ou du statut de la campagne au cours de cette période d’apprentissage initiale. Consultez l’aide de [!DNL Google Ads] « [Conseils d’optimisation pour la campagne Performance Max pour tous les types d’entreprise](https://support.google.com/google-ads/answer/11385582?hl=en) ».

## Interaction avec les campagnes de recherche

Les campagnes Performance Max complètent les campagnes de recherche basées sur des mots-clés. [!DNL Google Ads] détermine l’annonce éligible diffusée lorsque plusieurs campagnes du même compte peuvent correspondre à une recherche :

* Un mot-clé de correspondance exacte éligible identique au terme de recherche a la priorité sur les campagnes Performance Max. Il ne s’agit pas d’une préférence générale pour les mots-clés de recherche de chaque type de correspondance.

* L’expression identique et les mots-clés à correspondance large ainsi que les thèmes de recherche de performances maximales ont le niveau de priorité suivant. Pour les candidats qui ne sont pas identiques au terme de recherche, [!DNL Google Ads] prend en compte la pertinence. Lorsque les candidats ont une priorité égale, l’annonce publicitaire ayant le rang d’annonce le plus élevé est prioritaire.

* Pour les recherches éligibles à la fois à la correspondance de termes de recherche [!DNL AI Max] et au maximum de performances, [!DNL Google Ads] utilise le classement de l’annonce pour sélectionner l’annonce publicitaire diffusée.

Ces préférences dépendent de l’éligibilité. Les restrictions budgétaires, le ciblage, le faible volume de recherche, les annonces ou les pages de destination désapprouvées peuvent empêcher la diffusion d’une campagne de recherche. Les préférences ne s’appliquent pas non plus aux formats d’annonces publicitaires.

Pour plus d’informations et connaître les exceptions, consultez l’aide de [!DNL Google Ads] « [À propos de la hiérarchisation des groupes publicitaires et des groupes de ressources dans un compte Google Ads](https://support.google.com/google-ads/answer/2756257?hl=en) » et « [Questions fréquentes sur AI Max pour les campagnes de recherche](https://support.google.com/google-ads/answer/15913066?hl=en) ».

## Performances maximales pour les objectifs de voyage dans [!DNL Google Ads]

[!DNL Google Ads] offre également performance max pour les objectifs de voyage afin d’aider les hôtels à gérer les réservations sur ses canaux publicitaires. Ces campagnes utilisent des groupes de ressources spécifiques à la propriété et peuvent suggérer des images, des titres, des descriptions et des URL à partir des données d’hôtel. Vous pouvez créer des listes de propriétés dans [!DNL Google Ads] ou lier un compte [!DNL Hotel Center] existant et utiliser des rapports spécifiques à la propriété pour évaluer les performances de chaque hôtel. Configurez des campagnes d’objectif de voyage directement dans [!DNL Google Ads]. Pour la configuration et la création de rapports spécifiques à une propriété, consultez l’aide de [!DNL Google Ads] « [À propos de la performance max pour les objectifs de voyage](https://support.google.com/google-ads/answer/12200336?hl=en) » et « [À propos de l’intégration des objectifs de voyage](https://support.google.com/google-ads/answer/12415140?hl=en) ».
