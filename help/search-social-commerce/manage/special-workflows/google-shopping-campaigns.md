---
title: Implémenter [!DNL Google Ads] campagnes d’achat
description: Découvrez le workflow de configuration des campagnes d’achats [!DNL Google Ads].
exl-id: d80370d9-534d-4854-b7d3-1384a84320ad
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/9xk2sCRBNJdRI1az99RyUkAlL-8P9s3OD70Htmnt4r8'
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
source-wordcount: '467'
ht-degree: 0%
---
# Implémenter [!DNL Google Ads] campagnes d’achat

Les publicités des campagnes d’achats utilisent des données sur les produits de votre flux de produits [!DNL Google Merchant Center] existant, plutôt que des mots-clés, pour décider comment et où afficher vos publicités.

[!DNL Google Ads] campagnes peuvent cibler [!DNL Google Shopping Network] à l’aide de [!UICONTROL Campaign Type] « [!UICONTROL Shopping Network] ». Les paramètres des campagnes [!DNL Google Shopping] incluent une priorité ([!UICONTROL High], [!UICONTROL Medium] ou [!UICONTROL Low]). Vous pouvez éventuellement afficher vos informations d’inventaire local dans vos annonces d’achats à l’aide d’un paramètre au niveau de la campagne.

Vous pouvez contrôler quels produits sont affichés avec vos annonces d’achats en configurant des *[groupes de produits](/help/search-social-commerce/manage/product-groups-manage.md)* à plusieurs niveaux au niveau du groupe publicitaire. Les groupes de produits sont basés sur n’importe quel attribut de produit (catégorie, type de produit, marque, condition, ID de produit et libellés personnalisés) et vous pouvez créer jusqu’à sept niveaux de groupes de produits à inclure ou à exclure des enchères, sans inclure « [!UICONTROL All Products] ». Vous pouvez définir des enchères au niveau le plus bas des groupes de produits, en utilisant la même enchère pour tous les produits correspondants. Lorsque le même produit est inclus dans plusieurs campagnes, [!DNL Google Ads] utilise d&#39;abord la priorité au niveau de la campagne pour déterminer quelle campagne (et l&#39;enchère associée) est éligible pour les enchères publicitaires. Lorsque toutes les campagnes ont la même priorité, celle qui a reçu la meilleure enchère est éligible.

## Étapes de configuration de [!DNL Google Ads] campagnes d’achat

Vous pouvez configurer des campagnes d’achat à l’aide de [modèles de flux d’inventaire](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/inventory-feeds-about.md) pour [!DNL Google Shopping] (interface utilisateur héritée), de [feuilles d’envoi groupé](/help/search-social-commerce/set-up/bulksheets/about.md) ou individuellement. Les instructions suivantes incluent des liens vers la création d’entités individuelles.

1. Configurez votre compte [!DNL Google Merchant Center] et renseignez-le avec des données de produit.

1. [Autoriser Search, Social et Commerce à télécharger des données à partir du  [!DNL Google Merchant Center] compte](/help/search-social-commerce/library/merchant-account-manage.md#create-merchant-account).

1. [Créez une campagne](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) avec **[!UICONTROL Campaign Type]** défini sur **[!UICONTROL Shopping Network]** dans l’onglet [!UICONTROL Basic Settings].

1. [Créez un groupe publicitaire](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create) dans la campagne et définissez le **[!UICONTROL Bid]** par défaut sur l’onglet [!UICONTROL Budget Options].

   Vous pouvez remplacer l&#39;enchère par défaut pour des groupes de produits individuels.

1. Créez des groupes de produits pour le groupe publicitaire :

   1. [Créer un groupe de produits « [!UICONTROL All Products] »](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products).

   1. (Facultatif) [Créer des groupes de produits enfants](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child).

   >[!NOTE]
   >Vous n’avez pas besoin de créer des annonces d’achats. Même si le groupe publicitaire n’inclut pas les entités publicitaires, [!DNL Google Ads] affiche toujours des publicités pour les produits.

1. (Facultatif) Pour suivre les clics sur l’annonce, créez une URL de suivi à l’aide du format de modèle de suivi [pour les annonces d’achats](/help/search-social-commerce/tracking/formats-click-tracking-google.md), puis ajoutez-la à **[!UICONTROL Tracking Template]** dans les paramètres du compte, de la campagne ou du groupe de produits.

1. Surveillez les performances en [générant des rapports](/help/search-social-commerce/reports/management/report-manage.md) : le « [[!UICONTROL AdWords Shopping Performance Report]](/help/search-social-commerce/reports/management/specialty/adwords-shopping-performance-report.md) » et le « [[!UICONTROL Product Group Report]](/help/search-social-commerce/reports/management/basic-advanced/product-group-report.md) ».

1. Au besoin :

   1. [Modifiez les paramètres de la campagne](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit) pour ajuster le budget de la campagne.

      Si la campagne fait partie d’un portfolio, le paramètre de portfolio « [!UICONTROL Auto adjust campaign budget limits] » permet à Search, Social et Commerce d’optimiser les budgets de toutes les campagnes du portfolio.

   1. [Ajustez l’enchère maximale pour les groupes de produits existants](/help/search-social-commerce/manage/product-groups-manage.md#node-edit-maxcpc), [supprimez les groupes de produits](/help/search-social-commerce/manage/product-groups-manage.md#node-delete) pour lesquels vous ne souhaitez plus créer d’annonces, ou ajoutez [un nouveau groupe de produits « [!UICONTROL All Products] »](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products) ou [de nouveaux groupes de produits enfants](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child) pour créer des annonces pour des produits supplémentaires.

>[!NOTE]
>
>* Affichez les champs obligatoires pour gérer les campagnes et groupes de produits [!DNL Google Shopping] à l’aide de [feuilles d’envoi groupé](/help/search-social-commerce/set-up/bulksheets/bulksheet-data-formats/bulksheet-data-google.md) et [modèles de flux d’inventaire](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/ad-templates/template-google-shopping.md) (interface utilisateur héritée).
>* Pour plus d’informations sur les campagnes [!DNL Google Shopping], consultez la [[!DNL Google Ads] documentation](https://support.google.com/google-ads/answer/2454022).
