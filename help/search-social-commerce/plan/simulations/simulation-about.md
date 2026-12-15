---
title: À propos des simulations
description: En savoir plus sur les simulations de portfolio.
feature: Search Optimization, Search Portfolios, Search Simulations
exl-id: 2fbefee2-f8f7-4b3d-a039-e1ca0236c61a
TQID: 'https://experienceleague.adobe.com/9B4gKrZnnUmgj0LzxwM2CIkJsIO9Pe9R8RDR4mAmIwo'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: 1d0fea65-a874-543d-94c9-b4dbf9e0360a
    internal-label: Search Simulations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '1245'
ht-degree: 0%
---
# À propos des simulations

*Fonctionnalité Beta*

Les rapports de simulation indiquent le rapport coût/objectif marginal estimé, le coût, le nombre de clics et la valeur objective que vous pouvez vous attendre à voir pour un portefeuille à différents niveaux de dépenses (coût) et les budgets quotidiens correspondants ou d’autres cibles. Vous pouvez éventuellement [personnaliser la vue](/help/search-social-commerce/common-tasks/data-views/custom-default-views-manage.md) pour afficher des mesures de trafic supplémentaires, des paramètres de simulation et uniquement un type de simulation spécifique ([!UICONTROL Weekly] ou [!UICONTROL Custom]).

<!--
 Not available as of 6/21/25:
When the portfolio has a daily budget, you can optionally change the portfolio's spend target to any of the spend targets listed in the simulation.
-->

## Types de simulations

* Simulations hebdomadaires automatisées

* Simulations personnalisées générées par l’utilisateur

### Simulations hebdomadaires automatisées

Search, Social et Commerce exécutent automatiquement des rapports de simulation chaque semaine en utilisant les paramètres actuels du portfolio. Les simulations hebdomadaires automatisées ne sont disponibles que pour les périodes où le portefeuille est [optimisé ou actif](/help/search-social-commerce/manage/portfolios/portfolio-about.md).

Vous pouvez [télécharger des simulations hebdomadaires pour un maximum de 100 portfolios pour une date d’exécution sélectionnée à partir de la vue [!UICONTROL Portfolios]](/help/search-social-commerce/manage/portfolios/portfolio-create-simulation.md#download-simulations) ou [télécharger des simulations individuelles à partir de la vue [!UICONTROL Simulations]](simulation-download.md).

#### Simulations hebdomadaires téléchargées

Vous pouvez télécharger des simulations hebdomadaires sous la forme de classeurs individuels ou les combiner dans un seul classeur. Le rapport de chaque simulation inclut la cible de chacun des 20 niveaux d’étape, ainsi que les coûts prévus, les clics, le chiffre d’affaires pondéré (valeur de l’objectif) et les mesures de conversion dans l’objectif, en fonction de la cible correspondante. La simulation calcule les 20 premières lignes de données sans contraintes et les autres lignes de données avec contraintes.

#### Détails de la simulation hebdomadaire à l’écran

Les détails de la simulation à l’écran affichent des informations visuelles et tabulaires au niveau du portfolio. Pour les données par campagne, groupe publicitaire, entité d’enchères ou appareil, [téléchargez la simulation](simulation-download.md) à la place.

##### Vue Graphique

La vue graphique affiche la valeur d’objectif attendue ou une autre mesure spécifiée ([!UICONTROL Y-Axis Metric]<!-- I see Objective Value, Cost, Clicks, the metrics in the portfolio's objective, and then a couple of other conversion metrics. Where do the other conversion metrics come from? -->) pour la cible de dépenses pour chacun des 20 niveaux de dépenses. Le graphique identifie le point médian cible et vous pouvez éventuellement le modifier pour afficher les données prédites à l’aide de cette valeur. Placez le curseur sur n’importe quel point du graphique pour afficher les données de ce point.

Vous pouvez afficher des données avec des contraintes, sans contraintes, ou les deux. Lorsque vous affichez des données avec des contraintes, la vue identifie ces contraintes au-dessus du graphique.

##### Vue Tableau

La vue Tableau affiche les dépenses cibles pour chacun des 20 niveaux de dépenses. Il inclut également le coût estimé correspondant, le coût marginal par rapport à la valeur objective, les clics, la valeur objective et les mesures de conversion dans l’objectif du portefeuille pour chaque niveau de dépenses. Le tableau identifie le point médian cible et vous pouvez éventuellement le modifier pour afficher les données prédites à l’aide de cette valeur.

Vous pouvez afficher des données avec des contraintes, sans contraintes, ou les deux. Lorsque vous affichez des données avec des contraintes, la vue identifie ces contraintes au-dessus du graphique.

##### Paramètres de simulation

La vue affiche les paramètres de simulation en lecture seule sous le graphique ou le tableau.

##### Paramètres de Portfolio

Pour afficher les paramètres en lecture seule du portfolio applicable, cliquez sur **[!UICONTROL Portfolio Settings]** en haut à droite.

### Simulations personnalisées générées par l’utilisateur

Vous pouvez créer un rapport de simulation personnalisé pour un seul portefeuille [optimisé ou actif](/help/search-social-commerce/manage/portfolios/portfolio-about.md) à l&#39;aide des paramètres de portefeuille actuels ou des paramètres de portefeuille personnalisés, avec ou sans contraintes au niveau de l&#39;unité d&#39;offre appliquées, pour voir les résultats que ces paramètres produiraient sans les modifier réellement. Par exemple, vous pouvez créer une simulation personnalisée pour voir l’effet de l’utilisation d’une stratégie de dépenses ou d’un budget d’apprentissage différents sans tenir compte des contraintes actives sur les unités d’enchères du portefeuille. Vous pouvez afficher les performances estimées au niveau du portefeuille, de la campagne, de l’unité d’enchères et de l’appareil.

#### Simulations personnalisées téléchargées

Vous pouvez télécharger des simulations personnalisées sous la forme de classeurs individuels ou les combiner dans un seul classeur. Le rapport de chaque simulation inclut une feuille de calcul pour chaque niveau d&#39;entité que vous spécifiez (portefeuilles, campagnes, groupes publicitaires, unités d&#39;enchères) lorsque des données sont disponibles pour ce niveau. Lorsque vous spécifiez des données au niveau de l’appareil, chaque feuille de calcul inclut une colonne [!UICONTROL Device]. Chaque feuille de calcul comprend une ligne pour chaque entité applicable et, lorsque vous demandez des données au niveau de l’appareil, le type d’appareil pour chacune des 20 étapes (par exemple, une ligne par campagne). Les données de chaque ligne incluent le rapport coût/chiffre d’affaires marginal prévu, le coût, les clics, le chiffre d’affaires pondéré (valeur de l’objectif), le type d’appareil et les mesures de conversion dans l’objectif, en fonction de la cible correspondante. La feuille de calcul au niveau du portefeuille inclut également la cible pour les niveaux d’étape, et la feuille de calcul au niveau de l’entité inclut le réseau publicitaire, le compte, la campagne et (le cas échéant) le groupe publicitaire.   <!-- I don't see a Bid Units tab when specified; clarify when it is and isn't included -->

#### Détails de la simulation personnalisée à l’écran

Les détails de la simulation à l’écran affichent des informations visuelles et tabulaires au niveau du portfolio. Pour les données par campagne, groupe publicitaire, entité d’enchères ou appareil, [téléchargez la simulation](simulation-download.md) à la place.

#### Vue Graphique

La vue graphique affiche la valeur de l’objectif attendu ou une autre mesure spécifiée ([!UICONTROL Y-Axis Metric]<!-- I see Objective Value, Cost, Clicks, the metrics in the portfolio's objective, and then a couple of other conversion metrics. Where do the other conversion metrics come from? -->) pour la cible des dépenses pour le nombre spécifié de niveaux de dépenses (étapes) pour la simulation. Le graphique identifie le point médian cible. Placez le curseur sur n’importe quel point du graphique pour afficher les données de ce point.

Lorsque la simulation prend en compte des contraintes, la vue identifie ces contraintes au-dessus du graphique.

##### Vue Tableau

Le tableau montre les dépenses cibles pour chacun du nombre spécifié de niveaux de dépenses (étapes) pour la simulation. Il affiche également le coût estimé correspondant, le coût marginal par rapport à la valeur objective, les clics, la valeur objective et les mesures de conversion dans l’objectif du portefeuille pour chaque niveau de dépenses. Le tableau identifie le point médian cible.

Lorsque la simulation prend en compte des contraintes, la vue identifie ces contraintes au-dessus du graphique.

##### Paramètres de simulation

La vue affiche les paramètres de simulation en lecture seule sous le graphique ou le tableau.

##### Paramètres de Portfolio

Pour afficher les paramètres en lecture seule du portfolio applicable, cliquez sur **[!UICONTROL Portfolio Settings]** en haut à droite.

## La vue [!UICONTROL Simulations]

La vue [!UICONTROL Simulations] répertorie les simulations hebdomadaires et les simulations personnalisées. L&#39;administrateur et d&#39;autres types d&#39;utilisateurs<!-- Verify which --> peuvent voir les simulations personnalisées créées par d&#39;autres utilisateurs. Tous les autres utilisateurs et utilisatrices ne peuvent voir que les simulations personnalisées qu’ils ou elles créent.

Le tableau de données affiche la progression de chaque simulation, le [!UICONTROL Target Midpoint] pour chaque ligne, ainsi que les colonnes pour les prédictions de valeur de coût/impression/clic/objectif, les valeurs réelles et la précision. Vous pouvez éventuellement ajouter d’autres colonnes personnalisées (y compris les mesures d’effet élévateur, telles que la valeur réelle de l’objectif divisée par le coût).

### Actions disponibles {#simulations-actions}

* [Personnalisez la vue](/help/search-social-commerce/common-tasks/data-views/custom-default-views-manage.md) pour inclure des mesures supplémentaires, y compris les impressions estimées ; le coût réel, les clics, les impressions et la valeur de l&#39;objectif ; la valeur coût par objectif ; la précision des coûts, la précision des clics et la précision de la valeur de l&#39;objectif ; et la différence (delta) entre la valeur de l&#39;objectif prévu et réel et la valeur coût par objectif. Vous pouvez également inclure des colonnes pour la plupart des paramètres et le type de simulation ([!UICONTROL Custom] ou [!UICONTROL Weekly]).

* [Générez une simulation personnalisée](simulation-create.md#simulation-create) pour un seul portfolio, en utilisant les paramètres actuels du portfolio comme valeurs par défaut.

* [Réexécutez jusqu’à 10 simulations avec leurs paramètres existants](simulation-create.md#rerun-a-simulation-with-the-existing-settings). Les simulations Search, Social et Commerce sont ignorées avec un statut de [!UICONTROL Queued] ou [!UICONTROL In Progress].

* [Affichez une simulation hebdomadaire ou personnalisée à l&#39;écran](simulation-view.md).

* [Téléchargez jusqu’à 10 simulations hebdomadaires et personnalisées](simulation-download.md) sous la forme d’un classeur [!DNL Microsoft Excel] unique ou de classeurs distincts dans un fichier ZIP.

* À l’aide du bouton [!UICONTROL Spend Planner], ouvrez l’outil hérité de recommandation des dépenses, qui vous aide à identifier la répartition optimale des dépenses entre les portefeuilles.

## Bonnes pratiques

Surveillez les rapports de simulation dans les situations suivantes :

* Avant de lancer un portfolio, [établissez une ligne de base de performances](/help/search-social-commerce/manage/portfolios/portfolio-establish-baseline.md) pour estimer les performances attendues avec les paramètres de portfolio correspondants ; utilisez au moins deux semaines de données. Si les résultats de la simulation indiquent des performances inférieures à celles que vous attendiez sur la base des données historiques pour les campagnes incluses, recherchez et résolvez les problèmes avant de lancer le portfolio.

* Après tout changement majeur apporté à un portefeuille, tel que l’ajout d’une campagne ou la modification de l’objectif. Si vous apportez des modifications à la date de début de modélisation du portefeuille, au poids d’une mesure de conversion ou à la valeur de clic d’un objectif, attendez après 17 h 00 PST le lendemain pour exécuter la simulation, lorsque des modèles de coûts et de revenus mis à jour sont disponibles.

* Surveillez régulièrement les tendances de performances au niveau des mesures de conversion.

>[!MORELIKETHIS]
>
>* [Exécuter ou réexécuter une simulation](simulation-create.md)
>* [Afficher les détails de la simulation](simulation-view.md)
>* [Télécharger des simulations](simulation-download.md)
