---
title: Présentation du lancement et de la gestion des portfolios
description: Découvrez la configuration initiale et les tâches de gestion en cours pour lancer et optimiser les portfolios.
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
source-git-commit: 18a22fe3c29c3c318a18956dab68dd26514cf0e8
workflow-type: tm+mt
source-wordcount: '786'
ht-degree: 0%
---
# Présentation du lancement et de la gestion des portfolios

Adobe Advertising travaille avec chaque annonceur pour configurer les données nécessaires au lancement de nouveaux portfolios. Après le lancement, l’équipe du compte Adobe, l’équipe de l’agence ou l’annonceur surveille les portfolios et ajuste leurs composants et paramètres selon les besoins pour atteindre les objectifs de l’annonceur. La responsabilité de ces tâches dépend du service level agreement.

Le lancement d’un portfolio signifie que son statut passe à optimisé afin que Search, Social et Commerce commencent à l’optimiser. Les actions effectuées dépendent du type de portefeuille et des stratégies d’enchères de la campagne. Voir « [À propos des portefeuilles](portfolio-about.md#optimization-by-bid-strategy) ».

Utilisez le [workflow de cycle de vie du portefeuille](#portfolio-workflow) pour la configuration initiale et la gestion continue. Pour obtenir des conseils spécifiques aux portfolios avec optimisation au niveau des campagnes et des groupes publicitaires, consultez les [considérations relatives à l’optimisation](#campaign-ad-group-optimization).

## Workflow de cycle de vie Portfolio {#portfolio-workflow}

### Installation initiale et lancement {#initial-setup}

Une fois que les données de campagne sont disponibles dans Adobe Advertising, utilisez le workflow suivant. Les rubriques connexes fournissent des instructions et des exigences détaillées.

1. Créez un objectif commercial, sauf si vous en utilisez un existant. Voir « [Créer un objectif](/help/search-social-commerce/goals/objectives/objective-create.md) ».

1. Créez le portfolio, attribuez-lui des objectifs et des campagnes, puis configurez ses paramètres. Voir « [Créer un portfolio](portfolio-create.md) » et « [Paramètres Portfolio](portfolio-settings.md) ».

   Pour les portfolios avec optimisation au niveau des campagnes et des groupes publicitaires, passez également en revue « [À propos des portfolios](portfolio-about.md#conversion-data) » pour connaître les exigences en matière de données de conversion et les [considérations de lancement](#launch-considerations) ci-dessous.

1. (Facultatif ; unités d’offre éligibles dans des portefeuilles hérités au niveau des mots-clés) Configurez des contraintes d’offre. Voir « [Gérer les contraintes](/help/search-social-commerce/goals/constraints-manage.md) ».

1. Collectez les données sur les clics et le chiffre d’affaires et définissez une ligne de base de performances avant l’optimisation. Voir « [Établir une référence pour les performances du portefeuille](portfolio-establish-baseline.md) ».

1. Ajustez les paramètres du portefeuille si l&#39;analyse de référence indique que des modifications sont nécessaires. Voir « [Modifier un portfolio](portfolio-edit.md) ».

1. Passez en revue les exigences de lancement, puis modifiez le statut du portefeuille actif en **[!UICONTROL Optimized]**. Voir « [Modifier le statut d’un portfolio](portfolio-change-status.md) ».

### Gestion continue {#ongoing-management}

Après le lancement, continuez à évaluer les résultats et ajustez le portfolio si nécessaire :

* Surveillez quotidiennement les problèmes de performances à l’aide d’alertes personnalisées. Examinez les performances du portefeuille, les entités de campagne incluses et les rapports pour évaluer les tendances.

* Examiner les performances prévues et les simulations au moins une fois par semaine, et étudier les différences significatives entre les performances réelles et les performances prévues.

* Ajustez le budget du portefeuille, l&#39;objectif, les paramètres de modélisation et incluez les unités d&#39;enchères lorsque les objectifs commerciaux ou les conditions du marché changent.

* Pour les portefeuilles de niveau mot-clé hérités éligibles, passez en revue et ajustez les contraintes d’offres selon les besoins.

* (Facultatif) Utilisez des groupes de portefeuilles pour afficher les données de performances combinées. Les groupes affectent uniquement les rapports, et non l’optimisation. Voir « [Gérer les groupes de portefeuilles](portfolio-group-manage.md) ».

Pour surveiller le rythme, les rapports et les conseils sur la réalisation de ces modifications, consultez « [Surveillance et gestion des performances du portefeuille](portfolio-monitor-manage-performance.md) ».

#### Modifiez le statut du portefeuille selon vos besoins {#manage-status}

Modifiez le statut du portfolio pour suspendre ou reprendre la modélisation et l’optimisation, ou supprimez un portfolio inactif lorsqu’il n’est plus nécessaire.

Pour obtenir des instructions, voir « [Modifier le statut d&#39;un portefeuille](portfolio-change-status.md) ». Pour obtenir des définitions de statut complètes, voir « [À propos des portfolios](portfolio-about.md#portfolio-status) ».

#### Comprendre à quel moment les modifications prennent effet {#execution-timing}

Pour connaître les délais d’exécution des enchères, des ajustements d’enchères et des budgets de campagne, consultez « [Cycles d’enchères automatisés pour les portefeuilles](portfolio-automated-bid-cycles.md) ».

## Considérations relatives aux portefeuilles avec optimisation au niveau des campagnes et des groupes publicitaires {#campaign-ad-group-optimization}

Les considérations suivantes concernant le lancement et les tests complètent la [configuration et le lancement initiaux](#initial-setup) et le [workflow de gestion continue](#ongoing-management) pour les portfolios avec optimisation au niveau des campagnes et des groupes publicitaires. Pour savoir quand utiliser ces niveaux d’optimisation, consultez la section « [À propos des portfolios](portfolio-about.md#when-to-use) ».

### Considérations relatives à Launch {#launch-considerations}

Au départ, utilisez une stratégie de dépenses quotidiennes avec un objectif de dépenses basé sur les dépenses réelles récentes et un multiplicateur de budget de campagne de 1,5 à 2,0. Un multiplicateur n&#39;est pas une limite de dépenses rigoureuses ; utilisez une valeur inférieure si le marché est volatil ou si le budget n&#39;est pas flexible. Voir « [À propos des portfolios](portfolio-about.md#campaign-budgets) » pour savoir comment les limites budgétaires de la campagne sont calculées.

Dans le réseau publicitaire, désactivez les budgets partagés et les stratégies d’enchères partagées pour les campagnes affectées au portefeuille.

Avant d’activer l’optimisation, suivez les instructions suivantes : « [Établir une ligne de base pour les performances du portfolio](portfolio-establish-baseline.md) ».

### Test de l’optimisation {#testing}

Utilisez une comparaison pré-test et post-test pour distinguer l’effet d’un changement de stratégie d’enchères de l’effet de l’optimisation du portefeuille.

#### [!DNL Google Ads] {#testing-google}

1. Testez la modification de la stratégie d’enchères de campagne de CPC en enchères intelligentes en dehors des portefeuilles.

1. Comparez les campagnes d’enchères intelligentes en dehors des portfolios aux campagnes dans les portfolios avec l’optimisation au niveau de la campagne ou du groupe publicitaire.

>[!IMPORTANT]
>
>N’utilisez pas de configuration de test dans laquelle les campagnes de contrôle et d’expérience partagent un budget, ou la modification du budget d’une campagne modifie les deux budgets. Search, Social et Commerce doivent gérer les budgets de campagne de manière indépendante pour tester l’optimisation du portfolio.

#### [!DNL Microsoft Advertising] {#testing-microsoft}

Lors du test du chargement des objectifs, comparez les performances avant et après le début de l’optimisation des campagnes aux mesures d’objectifs chargées. Mesurez les modifications du retour sur investissement et du taux de conversion pour ces mesures dans le réseau publicitaire.

Évitez les périodes saisonnières, les modifications budgétaires importantes et les modifications non liées au test, de sorte que la comparaison isole l’effet de l’utilisation des mesures chargées.

Pour la configuration du chargement des objectifs, voir « [Activer le chargement des objectifs vers les réseaux d’annonces](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md) ».

>[!MORELIKETHIS]
>
>* [À propos des portefeuilles](portfolio-about.md)
>* [Créer un portfolio](portfolio-create.md)
>* [Établir une base de référence pour les performances du portefeuille](portfolio-establish-baseline.md)
>* [Modifier un portfolio](portfolio-edit.md)
>* [Modifier le statut d&#39;un portefeuille](portfolio-change-status.md)
>* [Surveillance et gestion des performances du portefeuille](portfolio-monitor-manage-performance.md)
>* [Cycles d’enchères automatisés pour les portefeuilles](portfolio-automated-bid-cycles.md)
