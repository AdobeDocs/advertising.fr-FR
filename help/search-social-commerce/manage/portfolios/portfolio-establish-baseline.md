---
title: Établir une référence pour les performances du portefeuille
description: Découvrez comment évaluer les données historiques, la couverture du modèle et les simulations avant de lancer un portfolio.
feature: Search Portfolios, Search Optimization
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '656'
ht-degree: 0%
---
# Établir une référence pour les performances du portefeuille

Avant de lancer un portfolio, vous ou l’équipe du compte Adobe devez établir une référence de performances. Search, Social et Commerce utilisent les données de coût historiques et de conversion pour prévoir les performances. Il lui faut donc suffisamment de données fiables pour créer des modèles et évaluer le potentiel du portefeuille par rapport à son budget ou à son objectif de performances actuels.

1. Rassemblez les données et commencez la modélisation :

   * Vérifiez que le suivi des clics et des conversions est implémenté et que les mesures de l’objectif sont disponibles. Voir « [À propos du suivi pour Search, Social et Commerce](/help/search-social-commerce/tracking/tracking-about.md) ».

   * Définissez le portfolio sur **[!UICONTROL Active]** pour modéliser les données sans optimisation. Voir « [Modifier le statut d’un portfolio](portfolio-change-status.md) ».

   * Dans les paramètres du portfolio, utilisez [!UICONTROL Start Modeling From] pour sélectionner la première date avec des données complètes ou laissez-la vide pour commencer la modélisation lorsque le portfolio devient actif. Exclure les dates contenant des données inexactes ou incomplètes si nécessaire

   * Laissez suffisamment de temps pour collecter des données représentatives. Pour les annonceurs qui utilisent le suivi des conversions par pixels d’Adobe Advertising, collectez les données pendant au moins 14 jours. Utilisez au moins deux semaines de données lors de l’évaluation des simulations avant le lancement.

   Si vous fournissez des données historiques de flux de revenus pour les comptes de réseau publicitaire existants, Search, Social et Commerce récupère les données historiques de clics lors de la synchronisation avec ces comptes.

1. (Unités d’offre CPC et eCPC) Évaluez si un nombre suffisant d’unités d’offre ont des modèles de coût et de chiffre d’affaires :

   * [La couverture du modèle de coût](/help/search-social-commerce/glossary.md#c-d) indique les unités d&#39;offre présentant une exposition suffisante pour créer des modèles de coût.

   * [La couverture du modèle de chiffre d’affaires](/help/search-social-commerce/glossary.md#q-r) indique les unités d’enchères avec des modèles de chiffre d’affaires.

   La couverture appropriée dépend du budget, de la taille et de la combinaison de campagnes du portefeuille ; il n&#39;y a pas un pourcentage minimum pour chaque portefeuille. Par exemple, un portfolio avec un budget quotidien de 10 000 USD et seulement 10 unités d’enchères modélisées peut être un mauvais candidat de lancement, à moins qu’il ne contienne uniquement des termes de marque. Un portefeuille avec des millions d’unités de soumission, mais avec une couverture de modèle de coût de seulement 1 % et une couverture de modèle de chiffre d’affaires de 0,05 %, peut également nécessiter une exposition plus importante avant le lancement.

   Examinez les prévisions d&#39;unités d&#39;enchères individuelles et les performances historiques à l&#39;aide de « [Afficher les détails des performances du portefeuille](portfolio-details.md) ».

1. (Unités de soumission CPC et eCPC) Examiner la couverture inadéquate du modèle :

   * *Faible exposition :* Donnez suffisamment d’impressions et de clics aux mots-clés pertinents à des niveaux d’enchères représentatifs sans atteindre à plusieurs reprises les limites du budget de la campagne. Augmentez les enchères progressivement et surveillez les résultats.

   * *Couverture du modèle à faible coût :* Vérifiez si de faibles soumissions ou un volume de marché limité empêchent l&#39;exposition. Examinez les paramètres d’apprentissage et d’exposition à zéro impression du portefeuille. Les contrôles actuels sont [!UICONTROL Set Learning Budget] et [!UICONTROL Manually manage zero impression bid units] ; leur applicabilité diffère. Voir « [À propos des portefeuilles](portfolio-about.md#learning-and-exposure) ».

   * *Couverture du modèle à faible chiffre d’affaires :* Si le portefeuille comporte des milliers d’unités d’enchères qui sont toujours en cours d’évaluation, attendez au moins une semaine avant de revérifier la couverture. Si les budgets de campagne limitent le trafic, vérifiez [!UICONTROL Automatically adjust campaign budget limits]. Si les soumissions sont trop faibles, passez en revue les paramètres d’apprentissage et d’exposition.

   * *Faible potentiel de chiffre d&#39;affaires :* Envisagez de supprimer les unités d&#39;offres inefficaces, d&#39;en ajouter des pertinentes ou d&#39;ajouter des mots-clés négatifs. Voir « [Surveillance et gestion des performances du portefeuille](portfolio-monitor-manage-performance.md#bid-unit-set) ».

   L’apprentissage et les ajustements budgétaires automatiques prennent effet pendant l’optimisation. Un portefeuille actif continue à modéliser les données sans optimiser les offres ou les budgets.

1. Surveillez les performances réelles à l&#39;aide d&#39;un « [[!UICONTROL Portfolio Report]](/help/search-social-commerce/reports/management/basic-advanced/portfolio-report.md) ». Incluez toutes les mesures de conversion dans l’objectif du portefeuille.

1. Exécutez une simulation personnalisée à l&#39;aide des paramètres actuels du portefeuille pour estimer les performances de base au budget ou à la cible actuels.

   L’exécution d’une simulation personnalisée nécessite l’autorisation [!UICONTROL Create Simulation]. Voir « [Exécuter et télécharger des simulations à partir de la vue [!UICONTROL Portfolios]](portfolio-create-simulation.md#run-simulation) ».

   Comparez les projections avec les résultats et les attentes historiques de l&#39;annonceur. Si les performances prévues sont inférieures aux prévisions, recherchez et résolvez le problème avant le lancement. Vous devrez peut-être tester différents paramètres dans une autre simulation, puis ajuster les paramètres du portfolio.

1. (Plusieurs portefeuilles actifs ou optimisés avec le même objectif et la même devise) Utilisez [!UICONTROL Spend Planner] pour évaluer la répartition budgétaire dans l’ensemble de portefeuilles. Voir « [Utilisation de [!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md) ».

Lorsque la ligne de base prend en charge la stratégie planifiée et que le portefeuille répond aux exigences de lancement, modifiez son statut en **[!UICONTROL Optimized]**. Voir « [Aperçu du lancement et de la gestion des portfolios](portfolio-launch-manage.md#initial-setup) ».

>[!MORELIKETHIS]
>
>* [À propos des portefeuilles](portfolio-about.md)
>* [Présentation du lancement et de la gestion des portfolios](portfolio-launch-manage.md)
>* [Paramètres Portfolio](portfolio-settings.md)
>* [Afficher les détails des performances du portefeuille](portfolio-details.md)
>* [Exécutez et téléchargez des simulations à partir de la vue [!UICONTROL Portfolios]](portfolio-create-simulation.md)
>* [Surveillance et gestion des performances du portefeuille](portfolio-monitor-manage-performance.md)
