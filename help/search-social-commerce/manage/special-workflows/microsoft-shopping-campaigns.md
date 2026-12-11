---
title: Implémenter [!DNL Microsoft Advertising] campagnes d’achat
description: Découvrez le workflow de configuration des campagnes d’achats [!DNL Microsoft Advertising].
exl-id: fd10237b-864d-4808-8644-3fcb18edebde
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2SXWaNmPPcXmljB2DUKq9DNWgPv9Qb-0t3SJcdO6aR8'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '601'
ht-degree: 0%
---
# Implémenter [!DNL Microsoft Advertising] campagnes d’achat

Les publicités des campagnes d’achats utilisent des données sur les produits de votre flux de produits [!DNL Microsoft Merchant Center] existant, plutôt que des mots-clés, pour décider comment et où afficher vos publicités.

[!DNL Microsoft] campagnes d’achats ciblent [!DNL Microsoft Advertising Shopping Network]. Les paramètres des campagnes d’achat incluent un pays spécifié dans lequel les produits sont vendus et une priorité ([!DNL High], [!DNL Medium] ou [!DNL Low]). Vous pouvez éventuellement filtrer votre inventaire pour faire la publicité de produits avec des attributs spécifiques et cibler ou exclure des emplacements et des types d’appareils spécifiques.

Vous pouvez contrôler quels produits sont affichés avec vos annonces d’achats en configurant des *[groupes de produits](/help/search-social-commerce/manage/product-groups-manage.md)* à plusieurs niveaux au niveau du groupe publicitaire. Les groupes de produits sont basés sur n’importe quel attribut de produit (catégorie, type de produit, marque, condition, ID de produit et libellés personnalisés) et vous pouvez créer jusqu’à sept niveaux de groupes de produits à inclure ou à exclure des enchères, sans inclure « [!UICONTROL All Products] ». Vous pouvez définir des enchères au niveau le plus bas des groupes de produits, en utilisant la même enchère pour tous les produits correspondants. Lorsque le même produit est inclus dans plusieurs campagnes, [!DNL Microsoft Advertising] utilise d&#39;abord la priorité au niveau de la campagne pour déterminer quelle campagne (et l&#39;enchère associée) est éligible pour les enchères publicitaires. Lorsque toutes les campagnes ont la même priorité, celle qui a reçu la meilleure enchère est éligible.

## Étapes de configuration de [!DNL Microsoft Advertising] campagnes d’achat

Vous pouvez configurer des campagnes d’achat à l’aide de [modèles de flux d’inventaire](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/inventory-feeds-about.md) pour [!DNL Microsoft Advertising] (interface utilisateur héritée), de [feuilles d’envoi groupé](/help/search-social-commerce/set-up/bulksheets/about.md) ou individuellement. Les instructions suivantes incluent des liens vers la création d’entités individuelles.

1. Configurez votre compte [!DNL Microsoft Merchant Center] et renseignez-le avec des données de produit.

1. [Autoriser Search, Social et Commerce à télécharger des données à partir du  [!DNL Microsoft Merchant Center] compte](/help/search-social-commerce/library/merchant-account-manage.md#create-merchant-account).

1. [Créez une campagne](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) avec **[!UICONTROL Campaign Type]** défini sur **[!UICONTROL Shopping Network]** dans l’onglet [!UICONTROL Basic Settings].

1. [Créez un groupe publicitaire](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create) dans la campagne et définissez le **[!UICONTROL Bid]** par défaut sur l’onglet [!UICONTROL Budget Options].

   Vous pouvez remplacer l&#39;enchère par défaut pour des groupes de produits individuels.

1. Créez des groupes de produits pour le groupe publicitaire :

   1. [Créer un groupe de produits « [!UICONTROL All Products] »](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products).

   1. (Facultatif) [Créer des groupes de produits enfants](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child).

   1. (Facultatif) Créez [annonces de produits](/help/search-social-commerce/manage/ads/ad-manage.md#ad-create) avec [lignes de promotion à inclure potentiellement dans chaque annonce d’achat](/help/search-social-commerce/manage/ads/ad-settings-microsoft-product.md) dans le groupe d’annonces.

      Microsoft Advertising génère dynamiquement la copie de la publicité et l’URL de la page de destination pour chaque publicité.

      >[!NOTE]
      >
      >Même si le groupe publicitaire n’inclut pas les entités publicitaires, [!DNL Microsoft Advertising] affiche toujours des publicités pour les produits.

1. (Facultatif) Pour suivre les clics sur l’annonce, créez une URL de suivi à l’aide du format de modèle de suivi [pour les annonces d’achats](/help/search-social-commerce/tracking/formats-click-tracking-microsoft.md). La bonne pratique consiste à ajouter l’URL de tracking à **[!UICONTROL Tracking Template]** dans les paramètres du compte, de la campagne ou du groupe de produits. Pour faciliter la maintenance, ajoutez-la au niveau le plus élevé possible.

   Vous pouvez également ajouter l’URL de suivi aux données de produit dans le compte [!DNL Microsoft Merchant Center]. Pour ce faire, incluez l’URL de tracking, ainsi que la valeur dans le champ « link » ou « mobile_link », selon le cas, dans une colonne personnalisée « [bingads_redirect](https://help.ads.microsoft.com/#apex/3/en/51084) » dans le flux de produits. La valeur du champ « bingads_redirect » remplace les valeurs des champs « link » et « mobile_link ». Les URL générées à l’aide de cette méthode n’incluent aucun paramètre de tracking spécifié dans les paramètres du compte Search, Social et Commerce ou de la campagne.

1. Surveillez les performances en [générant](/help/search-social-commerce/reports/management/report-manage.md) le « [[!UICONTROL Product Group Report]](/help/search-social-commerce/reports/management/basic-advanced/product-group-report.md) ».

1. Au besoin :

   1. [Modifiez les paramètres de la campagne](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit) pour ajuster le budget de la campagne.

      Si la campagne fait partie d’un portfolio, le paramètre de portfolio « [!UICONTROL Auto adjust campaign budget limits] » permet à Search, Social et Commerce d’optimiser les budgets de toutes les campagnes du portfolio.

   1. [Ajustez l’enchère maximale pour les groupes de produits existants](/help/search-social-commerce/manage/product-groups-manage.md#node-edit-maxcpc), [supprimez les groupes de produits](/help/search-social-commerce/manage/product-groups-manage.md#node-delete) pour lesquels vous ne souhaitez plus créer d’annonces, ou ajoutez [un nouveau groupe de produits « [!UICONTROL All Products] »](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products) ou [de nouveaux groupes de produits enfants](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child) pour créer des annonces pour des produits supplémentaires.

>[!NOTE]
>
>* Affichez les champs obligatoires pour gérer les campagnes et groupes de produits [!DNL Microsoft Shopping] à l’aide de [feuilles d’envoi groupé](/help/search-social-commerce/set-up/bulksheets/bulksheet-data-formats/bulksheet-data-microsoft.md) et [modèles de flux d’inventaire](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/ad-templates/template-microsoft-shopping.md) (interface utilisateur héritée).
>* Pour plus d’informations sur les campagnes [!DNL Microsoft Shopping], consultez la [[!DNL Microsoft Advertising] documentation](https://help.ads.microsoft.com/#apex/3/en/50903).
