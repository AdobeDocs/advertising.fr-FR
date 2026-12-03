---
title: Gérer les exclusions d’audience pour [!DNL Google Ads] et [!DNL Microsoft Advertising]
description: Découvrez les exclusions d’audience Google Ads et Microsoft Advertising, y compris comment supprimer les exclusions Google Ads.
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: cab5e6126ed2f5a2a5a5e2c67a56f54f98363129
workflow-type: tm+mt
source-wordcount: '458'
ht-degree: 0%
---
# Gérer les exclusions d’audience pour [!DNL Google Ads] et [!DNL Microsoft Advertising]

Comptes *[!DNL Google Ads]et [!DNL Microsoft Advertising] uniquement*

>[!NOTE]
>
>Les procédures de cette page ne s&#39;appliquent pas à [!DNL ChatGPT Ads]. Pour exclure des audiences personnalisées d’une campagne [!DNL ChatGPT Ads], sélectionnez-les dans le paramètre « [!UICONTROL Exclude audience] » des [paramètres de la campagne](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md), plutôt que dans la vue [!UICONTROL Exclusions].

Une exclusion d’audience empêche les publicités d’une campagne ou d’un groupe publicitaire d’être présentées aux utilisateurs d’une [audience](audience-manage.md) spécifique.

Vous ne pouvez pas modifier une exclusion d’audience existante dans cet affichage.

Pour les comptes [!DNL Google Ads], vous pouvez exclure n’importe quel type d’audience. Pour les comptes [!DNL Microsoft Advertising], vous ne pouvez exclure que les audiences de remarketing dynamique.

>[!NOTE]
>
>Les exclusions remplacent toujours [cibles d’audience](audience-targets-manage.md).

## À propos de la vue [!UICONTROL Exclusions] {#audience-exclusions-view-about}

La vue [!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Exclusions] répertorie les exclusions d’audience dans la vue filtrée pour l’annonceur sélectionné.

L&#39;affichage des données nécessite l&#39;autorisation [!UICONTROL View Audiences]. La création d&#39;exclusions, la sélection de lignes et la suppression d&#39;exclusions prises en charge nécessitent l&#39;autorisation [!UICONTROL Edit Audience Exclusions].

### Actions disponibles

* [Configurer les exclusions d’audience](#audience-exclusions-create)

* [Supprimer les exclusions d’audience](#audience-exclusions-delete)

* [Copier toutes les données des lignes sélectionnées dans le presse-papiers](#copy-to-clipboard)

## Configurer les exclusions d’audience {#audience-exclusions-create}

La création d’exclusions nécessite l’autorisation [!UICONTROL Edit Audience Exclusions].

1. Dans le menu principal, cliquez sur **[!UICONTROL Targeting]>[!UICONTROL Audiences]**, puis sur l’onglet **[!UICONTROL Exclusions]**.

1. Cliquez sur **[!UICONTROL Create Exclusion]**.

1. Dans **[!UICONTROL Basic Settings]**, sélectionnez le réseau et le compte publicitaires.

1. Select une ou plusieurs audiences à partir du compte. Vous pouvez effectuer une recherche dans la liste.

   Les audiences de correspondance de clients [!DNL Google Ads] sont disponibles uniquement pour les campagnes de recherche et d’achat.

1. Select au moins une campagne ou un groupe publicitaire dont les audiences doivent être exclues :

   * Pour sélectionner une campagne, cliquez sur le cercle de sélection en regard de celle-ci dans la colonne **[!UICONTROL Campaigns]**.

   * Pour sélectionner des groupes publicitaires individuels, cliquez sur la flèche en regard d’une campagne pour afficher la colonne **[!UICONTROL Adgroups]**, puis cliquez sur le cercle de sélection en regard de chaque groupe publicitaire applicable.

   * Pour rechercher des campagnes ou des groupes publicitaires spécifiques, cliquez sur l’icône de filtre dans l’en-tête de colonne applicable et saisissez le texte à rechercher.

   Vos sélections apparaissent sous **[!UICONTROL Excluded]** dans la zone **[!UICONTROL Selection]**. Vous pouvez sélectionner des campagnes et leurs groupes publicitaires indépendamment.

1. Cliquez sur **[!UICONTROL Review and Save]**.

1. Vérifiez les sélections. Pour apporter des modifications, cliquez sur **[!UICONTROL Edit]** dans la section appropriée.

1. Cliquez sur **[!UICONTROL Create]**.

## Supprimer les exclusions d’audience {#audience-exclusions-delete}

*[!DNL Google Ads]exclusions uniquement*

Vous pouvez supprimer une ou plusieurs [!DNL Google Ads] exclusions d’audience. La suppression de [!DNL Microsoft Advertising] exclusions n’est pas prise en charge dans cet affichage.

1. Dans le menu principal, cliquez sur **[!UICONTROL Targeting]>[!UICONTROL Audiences]**, puis sur l’onglet **[!UICONTROL Exclusions]**.

1. (Facultatif) Filtrez la liste pour inclure des exclusions d’audience spécifiques.

1. Select la case à cocher en regard de chaque exclusion [!DNL Google Ads] à supprimer. N’incluez pas les exclusions d’un autre réseau publicitaire dans la sélection.

   Pour obtenir des conseils sur la sélection de plusieurs lignes, voir « [Select plusieurs lignes](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md) ».

1. Dans la barre d’outils des actions en bloc, cliquez sur **[!UICONTROL Delete]**.

1. Dans le message de confirmation, cliquez sur **[!UICONTROL Confirm]**.

## Copier toutes les données des lignes sélectionnées dans le presse-papiers {#copy-to-clipboard}

Copiez les informations visibles dans les lignes sélectionnées, en fonction des filtres appliqués et des colonnes visibles dans la vue. Les informations sont enregistrées en tant que valeurs séparées par des tabulations (TSV).

1. Select la case à cocher en regard de chaque ligne dont vous souhaitez copier les données.

1. Dans la barre d’outils des actions en bloc, cliquez sur **[!UICONTROL Copy]**.

>[!MORELIKETHIS]
>
>* [Gérer les audiences](audience-manage.md)
>* [Gérer les cibles d&#39;audience pour [!DNL Google Ads] et [!DNL Microsoft Advertising]](audience-targets-manage.md)
