---
title: Implémenter [!DNL Google Ads] publicités de recherche dynamique
description: Découvrez le processus de configuration de [!DNL Google Ads] annonces de recherches dynamiques.
exl-id: 69e5069f-3f82-4ee3-841a-0c1292677223
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2HsYFUdcvlEr9-LZHMtgS07jZ5A0DOMEj-byGZlf6aE'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '599'
ht-degree: 0%
---
# Implémenter [!DNL Google Ads] publicités de recherche dynamique

*[!DNL Google Ads]campagnes en recherche seule avec suivi au niveau de la création ou au niveau des mots-clés et de la création uniquement*

Les annonces de recherche dynamique utilisent le contenu de votre site web plutôt que des mots-clés pour décider quand afficher vos annonces. Vous pouvez définir les pages de vos sites web dont le contenu est utilisé pour cibler vos annonces de recherche dynamique en configurant des cibles de recherche dynamique distinctes pour le groupe d’annonces ou en choisissant un paramètre au niveau de la campagne pour cibler vos annonces à l’aide du contenu de votre site web.

Vous pouvez configurer les annonces de recherches dynamiques individuellement ou à l’aide de feuilles d’envoi groupé. Les instructions suivantes incluent des liens vers la création d’entités individuelles.

## Étapes de configuration de [!DNL Google Ads] annonces de recherches dynamiques

1. [Créez une campagne](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) pour les annonces de recherches dynamiques :

   1. Dans l’onglet [!UICONTROL Budget Options], définissez d’abord le budget de la campagne sur 10 % des dépenses quotidiennes de votre campagne de recherche.

      Vous pourrez ensuite augmenter le budget une fois que les publicités auront prouvé leur valeur.

   1. (Si vous souhaitez que [!DNL Google Ads] affiche vos annonces de recherche dynamique en fonction du contenu de votre site web) Spécifiez le domaine racine dans **[!UICONTROL Website Domain]** et la langue du domaine dans **[!UICONTROL DSA Language]** sur l’onglet [!UICONTROL DSA Options].

      >[!NOTE]
      >
      >Votre domaine doit être indexé par l’index de recherche organique [!DNL Google Ads] pour être ciblé. En outre, si le domaine contient des pages dans plusieurs langues et que vous souhaitez cibler toutes les pages, créez une campagne distincte pour chaque langue.

      Si vous n’utilisez pas le domaine de votre site web pour cibler vos publicités, créez des cibles de recherche dynamique (voir Étape 4) pour chaque groupe publicitaire. Vous pouvez créer les cibles [individuellement](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create) ou utiliser [feuilles d’envoi groupé](/help/search-social-commerce/set-up/bulksheets/about.md).

   1. Dans l’onglet [!UICONTROL Basic Settings], définissez **[!UICONTROL Campaign Type]** sur **[!UICONTROL Search Network Only]** (et non sur le réseau d’affichage).

   1. (Facultatif) Exclure les mots-clés dans **[!UICONTROL Negative Keywords]** sur l’onglet [!UICONTROL Additional Campaign Information].

   1. (Facultatif) Configurez un **[!UICONTROL Tracking Template]** de niveau campagne sur l’onglet [!UICONTROL URL Options], qui remplace le modèle de suivi au niveau du compte, mais peut être remplacé aux niveaux inférieurs.

      (Annonceurs avec Adobe Analytics sans suivi côté serveur) Pour inclure le suivi du flux de données de Search, Social et Commerce à [!DNL Analytics], ajoutez le code de suivi AMO ID au niveau du compte [!UICONTROL Landing Page Suffix], qui ajoute le code à l’URL finale. Les suffixes de niveau inférieur remplacent le suffixe de niveau compte. Par conséquent, incluez l’ID AMO dans tout suffixe de remplacement. Voir « [Adobe Advertising IDs utilisés par [!DNL Analytics]](/help/integrations/analytics/ids.md) ».

1. [Créez un groupe publicitaire](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create) dans la campagne, en procédant comme suit :

   1. Dans l’onglet [!UICONTROL Ad Group Details], définissez **[!UICONTROL Ad Group Type]** sur **[!UICONTROL Search Dynamic]**.

   1. Dans l’onglet [!UICONTROL Budget Options], définissez la valeur **[!UICONTROL Bid]** par défaut pour toutes les publicités.

      Vous pouvez remplacer l’enchère par défaut pour des cibles de recherche dynamique individuelles, si vous les configurez.

   1. (Facultatif) Configurez un groupe publicitaire **[!UICONTROL Tracking Template]** au niveau de l’onglet [!UICONTROL URL Options], qui remplace tous les modèles de suivi aux niveaux supérieurs, mais peut être remplacé au niveau de l’annonce.

1. [Créez chaque annonce publicitaire de recherche dynamique](/help/search-social-commerce/manage/ads/ad-manage.md#ad-create) dans le groupe d’annonces.

   Select le réseau, le compte, la campagne, le groupe publicitaire et le type d’annonce dans [!UICONTROL Basic Settings], puis spécifiez les [paramètres d’annonce de recherche dynamique développés](/help/search-social-commerce/manage/ads/ad-settings-google-dsa.md).

   [!DNL Google Ads] génère dynamiquement le titre, l’URL d’affichage et l’URL de la page de destination pour chaque publicité. Vous pouvez éventuellement ajouter des redirections et un suivi au niveau publicitaire **[!UICONTROL Tracking Template]** dans [!UICONTROL Tracking URL], ce qui remplace les modèles de suivi aux niveaux supérieurs.

1. (Obligatoire si vous n’incluez pas le domaine racine et la langue du domaine dans l’onglet [!UICONTROL DSA Options] des paramètres de la campagne, facultatif dans le cas contraire) [Créez des cibles de recherche dynamique](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create) pour le groupe publicitaire. Vous pouvez également remplacer l&#39;offre au niveau du groupe publicitaire par des offres au niveau de la cible.

   Les cibles définissent si le réseau publicitaire utilise l’ensemble ou un sous-ensemble des pages de votre site web pour cibler vos publicités de recherche dynamique. Pour suivre au mieux les performances, configurez votre campagne avec un groupe publicitaire par cible de recherche dynamique et incluez un groupe publicitaire qui cible tous les critères.

1. Au besoin, [modifiez les paramètres de la campagne](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit) pour ajuster le budget de la campagne et affiner le trafic en excluant des mots-clés supplémentaires de la campagne.
