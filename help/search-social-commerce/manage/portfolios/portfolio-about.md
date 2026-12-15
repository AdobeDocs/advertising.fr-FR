---
title: (Nouvelle interface utilisateur) À propos des portefeuilles
description: Découvrez comment les portefeuilles utilisent des objectifs, des modèles de prévision et la gestion des dépenses pour optimiser les performances des campagnes.
feature: Search Portfolios, Search Optimization
exl-id: 8d023c22-a1dd-4608-8c72-0a61f055e7e5
TQID: 'https://experienceleague.adobe.com/w-NpuD1q3atytkO8AL-ekUWzwhX3NHH-byW9ZIY7WdU'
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: ebef6e6f-6552-40b6-b842-0c5256698a4e
    internal-label: Predictive modeling
source-git-commit: 18a22fe3c29c3c318a18956dab68dd26514cf0e8
workflow-type: tm+mt
source-wordcount: '2873'
ht-degree: 0%
---
# (Nouvelle interface utilisateur) À propos des portefeuilles

*Fonctionnalité Beta*

Un portfolio est un ensemble de campagnes publicitaires ou de jeux de publicités, y compris les mots-clés et les publicités associés, que Search, Social et Commerce gèrent collectivement pour atteindre un seul objectif commercial. Toutes les campagnes d’un portefeuille utilisent la même devise.

Certains rôles d’utilisateur peuvent créer et configurer des portfolios. Selon le type de portefeuille, les paramètres du portefeuille peuvent inclure l’objectif du portefeuille, les campagnes affectées, la stratégie de dépenses, les contraintes d’offres au niveau du portefeuille, ainsi que les paramètres de modélisation et d’optimisation. Lorsque vous êtes prêt(e) à utiliser Search, Social et Commerce pour commencer l’optimisation d’un portfolio, changez le statut en « optimisé ».

Vous pouvez éventuellement regrouper les portefeuilles en [groupes de portefeuilles](portfolio-group-manage.md) afin de pouvoir afficher des données composites pour l’ensemble du groupe.

Pour obtenir un aperçu de la configuration et de la gestion continue, consultez « [Aperçu du lancement et de la gestion des portfolios](portfolio-launch-manage.md) ». Pour obtenir des conseils sur l’évaluation des résultats et l’ajustement de vos stratégies, voir « [Surveillance et gestion des performances du portefeuille](portfolio-monitor-manage-performance.md) ».

## Fonctionnement des portefeuilles {#how-portfolios-work}

### L&#39;approche de la théorie du portefeuille {#portfolio-theory}

Comme un portefeuille d’investissement, un portefeuille publicitaire combine des actifs avec des caractéristiques de performances différentes. La théorie de Portfolio utilise des modèles mathématiques pour maximiser le rendement global en pesant le risque et le rendement de chaque actif. Search, Social et Commerce appliquent cette approche à l’aide de modèles pilotés par l’IA pour évaluer la combinaison d’offres, de budgets et de cibles de stratégie d’offres sur plusieurs campagnes et leurs unités d’offres.

Contrairement aux approches basées sur des règles qui évaluent individuellement [unités d&#39;offre](/help/search-social-commerce/glossary.md#a-b), une approche de portefeuille considère la manière dont chaque unité d&#39;offre affecte les performances de l&#39;ensemble du portefeuille.

Étant donné que les campagnes et les unités d&#39;enchères peuvent dépenser des montants différents ou obtenir des rendements différents, une unité d&#39;enchères individuelle n&#39;a pas besoin d&#39;atteindre seule la cible du portefeuille. Par exemple, un mot-clé peut avoir un coût par transaction plus élevé que l&#39;objectif du portefeuille si sa contribution, associée aux autres unités d&#39;offre, aide le portefeuille à obtenir un rendement global plus élevé tout en atteignant l&#39;objectif à l&#39;échelle du portefeuille.

### Objectifs de Portfolio {#portfolio-objectives}

L’objectif spécifie les mesures de conversion à suivre et à optimiser, ainsi que leurs poids relatifs. Search, Social et Commerce utilisent ces mesures pour créer des modèles de clics et de recettes et évaluer les performances à l’aide des conversions pondérées totales, appelées *valeur de l’objectif* du portefeuille.

Par exemple, un magazine en ligne peut évaluer les abonnements en ligne de base à 20 USD, les abonnements en ligne premium à 40 USD et les abonnements à l’impression à 30 USD. Les poids respectifs de 1, 2 et 1,5 représentent ces valeurs relatives.

L’objectif et la stratégie de dépenses fonctionnent ensemble : l’objectif définit ce qu’il faut maximiser et la stratégie de dépenses définit le budget ou la cible de performance, comme un budget mensuel ou un retour sur investissement cible. La stratégie d’enchères de la campagne détermine les types d’objectifs et les poids pris en charge. Vous pouvez utiliser le même objectif pour plusieurs portefeuilles, chacun ayant sa propre stratégie de dépenses.

Pour plus d’informations, voir « [À propos des objectifs](/help/search-social-commerce/goals/objectives/objective-about.md) ».

### Association des clics aux conversions {#clicks-to-conversions}

Search, Social et Commerce utilisent des données de clic et de conversion pour modéliser les performances et optimiser les offres de portefeuille, les budgets de campagne et les cibles de stratégie d’enchères, en fonction du type de portefeuille et des stratégies d’enchères de campagne. Un suivi précis et des données de conversion complètes sont essentiels à ces modèles.

Pour connaître les options de suivi, voir « [À propos du suivi pour Search, Social et Commerce](/help/search-social-commerce/tracking/tracking-about.md) ». Pour les données de conversion et d’attribution fournies par le biais des intégrations, consultez « [Aperçu de [!DNL Analytics for Advertising]](/help/integrations/analytics/overview.md) » et « [Aperçu de l’intégration entre Adobe Advertising et  [!DNL Adobe Customer Journey Analytics]](/help/integrations/customer-journey-analytics/overview.md) ».

## Niveaux d’optimisation et prise en charge de la stratégie d’enchères {#optimization-by-bid-strategy}

Le niveau d’optimisation détermine la manière dont Search, Social et Commerce gère le portefeuille. La stratégie d’enchères de la campagne ou du groupe publicitaire détermine les actions que Search, Social et Commerce et le réseau publicitaire exécutent.

### Niveaux d’optimisation {#portfolio-types}

* *Optimisation au niveau de la campagne :* Search, Social et Commerce optimise les budgets de campagne et les cibles de coût par acquisition (CPA) ou de retour sur dépenses publicitaires (ROAS) prises en charge au niveau de la campagne, ainsi que les offres pour les campagnes CPC.

* *Optimisation au niveau du groupe publicitaire :* Search, Social et Commerce optimise les cibles CPA ou ROAS prises en charge au niveau du groupe publicitaire. Les budgets de campagne sont toujours gérés au niveau de la campagne et les enchères peuvent être optimisées pour les campagnes CPC.

* *Optimisation au niveau des mots-clés :* Search, Social et Commerce optimise les enchères au niveau des mots-clés et les budgets de campagne. Il s’agit du niveau d’optimisation hérité.

L’optimisation au niveau des campagnes et des groupes publicitaires associe des modèles Search, Social et Commerce aux technologies d’offres des réseaux publicitaires. Pour les campagnes d’enchères intelligentes, le réseau publicitaire contrôle les enchères au moment des enchères à l’aide de signaux tels que le terme de recherche, la langue et le système d’exploitation.

L’optimisation au niveau des campagnes ou des groupes publicitaires est recommandée même lorsque le portfolio ne contient que des campagnes CPC. Pour plus d’informations et d’informations sur la configuration lors de la modification du niveau d’optimisation, voir « [Paramètres Portfolio](portfolio-settings.md) ».

### Quand envisager une optimisation au niveau des campagnes ou des groupes publicitaires {#when-to-use}

Tenez compte de ces niveaux d’optimisation lorsque :

* La performance d&#39;un portefeuille s&#39;est stabilisée ou a diminué.

* Vous souhaitez tester les enchères intelligentes à l’aide des contrôles Search, Social et Commerce habituels.

* Vous souhaitez utiliser les enchères intelligentes avec l’automatisation et la surveillance de tiers.

* Le compte contient de nombreux mots-clés à correspondance large.

### Prise en charge par stratégie d’enchères {#bid-strategy-support}

Le tableau suivant répertorie les actions prises en charge pour chaque stratégie d’enchères de campagne ou de groupe publicitaire. La colonne d’unité d’offre identifie le niveau d’optimisation pris en charge par le réseau publicitaire. Les portefeuilles avec optimisation au niveau des campagnes et des groupes publicitaires peuvent également optimiser les enchères par mot-clé pour les campagnes CPC. De ce fait, le niveau d’optimisation du portefeuille et l’unité d’enchères d’une campagne individuelle ne sont pas nécessairement les mêmes.

Pour les campagnes avec enchères CPC manuelles, Search, Social et Commerce peuvent optimiser directement les enchères. Pour les campagnes avec enchères automatisées, le réseau publicitaire contrôle les enchères finales, tandis que Search, Social et Commerce peuvent optimiser les budgets de campagne pris en charge et les cibles de la stratégie d’enchères.

>[!NOTE]
>
>Les termes « enchère intelligente » et « enchère automatisée » sont souvent utilisés de manière interchangeable, mais ce n&#39;est pas la même chose. Les enchères intelligentes font uniquement référence à [!DNL Google Ads] et [!DNL Microsoft Advertising] stratégies d’enchères automatisées qui utilisent les enchères au moment des enchères, ce qui signifie que le réseau publicitaire optimise les conversions ou les valeurs de conversion au moment de chaque enchère.

<!-- Add "Frequency of Bidding (or other actions, like adjusting campaign budget or bid adjustment values?) -->

| Stratégie d’enchères | Enchères intelligentes ? | Enchère Au Niveau Du Mot-Clé/Groupe De Produits ? | Niveau de prise en charge | Type d’objectif | Unité d&#39;enchères | Que définit Adobe ? | Que définit le réseau publicitaire ? |
|---|---|---|---|---|---|---|---|
| CPC manuel (option [!DNL Google Ads] uniquement) | — | Oui | Créer, Modifier, Optimiser | Objectif à propriété unique ou multiple avec n’importe quelle valeur de poids | Mot-clé + Type de correspondance + Campagne | Enchère par mot-clé, budget de campagne, valeurs d’ajustement d’enchère | s.o. |
| ECPC (CPC amélioré) | Oui | Oui | Créer, Modifier, Optimiser | Objectif à propriété unique ou multiple avec n’importe quelle valeur de poids | Mot-clé + Type de correspondance + Campagne | Enchère par mot-clé, budget de la campagne | Ajuste les enchères en temps réel |
| Maximiser Les Clics[^1] | — | — | Créer, Modifier, Optimiser | Aucune ; optimise vers les clics uniquement | Campagne | Budget de la campagne | Ajuste les enchères en temps réel pour maximiser les clics dans le budget |
| Maximiser les conversions<br>(avec ou sans TCPA) | Oui | — | Créer, Modifier, Optimiser | Objectif à propriété unique avec un poids de 1 | Campagne ou groupe publicitaire ([!DNL Google Ads])<br>Campagne uniquement ([!DNL Microsoft Advertising]) | Budget de la campagne, Coût par acquisition (CPA) cible lorsqu’elle est définie<br>Le TCPA peut être une stratégie d’enchères autonome dans [!DNL Microsoft Advertising]) | Ajuste les enchères en temps réel pour maximiser les commandes/leads dans le budget, atteignant un objectif de CPA lorsque la cible est définie |
| Maximiser la valeur de conversion<br> (avec ou sans TROAS) | Oui | — | Créer, Modifier, Optimiser | Objectif multi-biens avec n’importe quelle valeur de poids, ou objectif mono-bien avec une valeur de poids supérieure à 1 (pour représenter une valeur monétaire) | Campagne ou groupe publicitaire ([!DNL Google Ads])<br>Campagne uniquement ([!DNL Microsoft Advertising]) | Budget de la campagne, retour sur dépenses publicitaires cible défini<br>Le retour sur dépenses publicitaires peut être une stratégie d&#39;enchères autonome dans [!DNL Microsoft Advertising]) | Ajuste les offres en temps réel pour maximiser les revenus/bénéfices dans le budget, atteignant un objectif de retour sur dépenses publicitaires lorsque la cible est définie |
| Partage d’impression cible | — | — | Créer, Modifier | s.o. | s.o. | s.o. - ne peut pas être affecté à un portefeuille | Ajuste les enchères en temps réel pour atteindre un objectif de partage d’impression |

[^1] : le paramètre de stratégie d’enchères [!UICONTROL Maximize Clicks] sur le réseau publicitaire n’est pas identique à l’objectif Search, Social et Commerce [!UICONTROL Maximize Clicks]. Si la stratégie d&#39;enchères est [!UICONTROL Maximize Clicks], vous devez l&#39;affecter uniquement à un portfolio avec optimisation au niveau de la campagne ou du groupe publicitaire, et non à un portfolio avec optimisation au niveau des mots-clés.

### Exigences en matière de données de conversion pour l’optimisation au niveau des campagnes et des groupes publicitaires {#conversion-data}

Pour les portfolios avec optimisation au niveau des campagnes et des groupes publicitaires, Search, Social et Commerce ainsi que le réseau publicitaire doivent être optimisés selon les mêmes mesures de conversion. Les sources prises en charge dépendent des campagnes et des objectifs du portfolio. Vérifiez auprès de l’équipe chargée de votre compte Adobe si vous n’êtes pas sûr de la source la mieux adaptée à votre organisation.

#### Conversions suivies par [!DNL Google Ads] {#google-conversions}

Pour les portfolios avec optimisation au niveau des campagnes et des groupes publicitaires qui contiennent uniquement [!DNL Google Ads] campagnes, vous pouvez utiliser un objectif contenant uniquement [!DNL Google Ads] conversions suivies, chacune ayant un poids de 1. Les conversions sélectionnées doivent correspondre à celles pour lesquelles [!DNL Google Ads] optimise les campagnes du portfolio.

Pour connaître les mesures disponibles et la synchronisation des données, voir « [[!DNL Google Ads] données de conversion](/help/search-social-commerce/tracking/google-conversion-data.md) ».

#### Conversions suivies par [!DNL Microsoft Advertising] {#microsoft-conversions}

Pour les portfolios avec optimisation au niveau des campagnes et des groupes publicitaires qui contiennent uniquement [!DNL Microsoft Advertising] campagnes, vous pouvez utiliser un objectif contenant uniquement [!DNL Microsoft Advertising] conversions suivies, chacune ayant un poids de 1. Les conversions sélectionnées doivent correspondre à celles pour lesquelles [!DNL Microsoft Advertising] optimise les campagnes du portfolio.

Pour connaître les mesures disponibles et la synchronisation des données, voir « [[!DNL Microsoft Advertising] données de conversion](/help/search-social-commerce/tracking/microsoft-conversion-data.md) ».

#### [!DNL Adobe] et d’autres données de conversion propriétaires {#first-party-conversions}

Pour utiliser des objectifs qui incluent des conversions suivies par Adobe Advertising, des mesures standard et personnalisées suivies par [!DNL Adobe Analytics] ou des conversions de flux d’entreprise propriétaires pour l’optimisation au niveau de la campagne et du groupe publicitaire, activez le chargement des objectifs.

Ces portfolios peuvent inclure des campagnes [!DNL Google Ads] et [!DNL Microsoft Advertising] avec CPC et des stratégies d’enchères automatisées prises en charge, ainsi que des campagnes CPC provenant d’autres réseaux publicitaires.

Pour connaître les exigences en matière de configuration et d’objectif de conversion, voir « [Activer le chargement des objectifs vers les réseaux publicitaires](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md) ».

## Prévision et modélisation {#forecasting-models}

Search, Social et Commerce utilisent des modèles de prévision pour estimer les performances des campagnes à différents niveaux de dépenses. La fonctionnalité d’optimisation utilise ces prévisions pour prendre des décisions d’affectation. Les simulations vous aident à évaluer les modifications potentielles avant de les appliquer.

Les options de modélisation disponibles dépendent du type de portefeuille. Pour plus d’informations sur la configuration, voir « [Paramètres Portfolio](portfolio-settings.md) » et le Guide d’optimisation disponible dans Search, Social et Commerce.

### Prévisions des unités d&#39;offres {#bid-unit-forecasts}

En fonction des performances historiques, la fonctionnalité d’optimisation prévoit le coût, le trafic et le chiffre d’affaires pour les unités d’offres à des niveaux de dépenses variables à l’aide de deux types de modèles :

* *Les modèles de coût* prédisent l’enchère requise pour remporter une enchère, le volume des clics ou des impressions, ainsi que le coût par clic (CPC) ou le coût par millier d’impressions (CPM), selon le canal marketing.

* *Les modèles de chiffre d’affaires* prédisent le taux de conversion et le rendement attendu, en fonction des données de clics ou d’impressions et des mesures de conversion de l’objectif du portefeuille.

La qualité des prévisions dépend de la disponibilité des données historiques, de la capacité de modéliser les unités de soumission de faible volume et de l&#39;adaptabilité aux conditions changeantes. Les mots-clés Tail reçoivent souvent moins d’un clic par jour et ne contiennent que peu de données. Search, Social et Commerce utilisent des modèles de mélange fini pour regrouper les données sur les clics et le chiffre d’affaires provenant de plusieurs unités d’enchères et créer un modèle commun pour ces termes à faible volume.

Les modèles sont reconstruits quotidiennement pour répondre aux changements de la concurrence, du caractère saisonnier, du comportement des utilisateurs et des algorithmes des réseaux publicitaires. Le ciblage des campagnes, les types de correspondance et les modifications des pages de destination peuvent également affecter les performances. Les demi-vies des modèles contrôlent l’importance de la pondération des données récentes, et les exclusions de dates empêchent les données atypiques d’influencer les prévisions.

Vous pouvez examiner les prévisions individuelles par mot-clé à partir de « [Afficher les détails sur les performances du portefeuille](portfolio-details.md) ».

### Simulations Portfolio {#portfolio-simulations}

Les prévisions au niveau du Portfolio, appelées *simulations*, estiment le compromis entre les dépenses et l’objectif commercial. Ils affichent le coût prévu, les clics, la valeur de l’objectif et les mesures de conversion à plusieurs niveaux de dépenses, ainsi que les budgets ou cibles correspondants. Utilisez-les pour évaluer le budget nécessaire pour atteindre un objectif de rendement et le rendement que vous pourriez attendre de ce budget.

Les simulations hebdomadaires utilisent les paramètres actuels du portefeuille. Les simulations personnalisées peuvent évaluer différentes stratégies de dépenses et d&#39;autres paramètres sans modifier le portefeuille lui-même. Les résultats de la simulation sont des prédictions, et non des garanties.

Pour plus d’informations et des instructions, voir « [À propos des simulations](/help/search-social-commerce/plan/simulations/simulation-about.md) » et « [Exécuter et télécharger des simulations à partir de la vue [!UICONTROL Portfolios]](portfolio-create-simulation.md) ».

Pour les portefeuilles optimisés et actifs avec le même objectif et la même devise, le [!UICONTROL Spend Planner] utilise des données de simulation hebdomadaires pour recommander la distribution budgétaire optimale. Voir « [Utilisation de [!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md) ».

### Apprentissage de mots-clés et exposition {#learning-and-exposure}

Les options d’apprentissage et d’exposition permettent de tester des unités de soumission nouvelles ou sous-testées au lieu d’allouer l’intégralité du budget à des performeurs établis :

* *L’apprentissage* utilise [!UICONTROL Set Learning Budget] pour affecter un pourcentage de l’objectif de dépenses du portefeuille au test des unités d’enchères non apprises. Cette option s’applique à l’optimisation au niveau de la campagne et des mots-clés hérités.

* *L&#39;exposition à l&#39;impression zéro* utilise [!UICONTROL Manually manage zero impression bid units] pour augmenter les enchères pour les unités d&#39;enchères CPC qui ne disposent pas de suffisamment de données pour générer des modèles de coût, à l&#39;aide d&#39;incréments, d&#39;intervalles et de limites d&#39;enchères spécifiés. Les dépenses peuvent dépasser le budget alloué à l&#39;apprentissage.

### Optimisation infrajournalière {#intraday-bidding}

L’optimisation infrajournalière permet de répondre aux modifications au cours de la journée en cours. Les options disponibles dépendent du type de portefeuille et des stratégies d’enchères de campagne :

* [!UICONTROL Enable Intraday Pacing] ajuste les budgets de campagne plusieurs fois par jour sans modifier de manière permanente l&#39;objectif de dépenses quotidiennes du portefeuille. Elle s’applique aux portfolios avec optimisation au niveau des campagnes et des groupes publicitaires qui contiennent uniquement des campagnes d’enchères intelligentes [!DNL Google Ads] et [!DNL Microsoft Advertising].

* [!UICONTROL Enable Intraday Model And Optimize] récupère les données supplémentaires sur les clics et les coûts, met à jour les modèles et ajuste les enchères selon les besoins au cours de la journée. Elle s’applique aux campagnes [!DNL Google Ads] et [!DNL Microsoft Advertising] dans les portfolios hérités au niveau des mots-clés.

Pour connaître les délais d’exécution, voir « [Cycles d’enchères automatisés pour les portefeuilles](portfolio-automated-bid-cycles.md) ».

### Demi-vies des modèles de coût et de chiffre d’affaires {#model-half-lives}

Les demi-vies des modèles contrôlent la rapidité avec laquelle les modèles réagissent aux conditions changeantes du marché en pondérant chaque événement ou conversion de coût en fonction de son âge. Les données datant d’une demi-vie reçoivent la moitié du poids des données les plus récentes.

Par exemple, avec une demi-vie de modèle de chiffre d’affaires de 30 jours, le chiffre d’affaires d’il y a 30 jours reçoit 50 % du poids du chiffre d’affaires le plus récent et le chiffre d’affaires d’il y a 60 jours reçoit 25 %. Une demi-vie plus courte répond plus rapidement aux changements récents ; une demi-vie plus longue conserve plus d’influence sur les données plus anciennes.

### Exclusion de dates des modèles {#exclude-model-dates}

Utilisez [!UICONTROL Date Exclusions] pour exclure les données atypiques ou manquantes des modèles de coût ou de chiffre d&#39;affaires pour le portefeuille actuel ou tous les portefeuilles du compte. La suppression d’une exclusion reprend l’utilisation de ces données dans les modèles.

Pour obtenir des conseils sur l’ajustement de l’apprentissage, des demi-vies et des exclusions, voir « [Surveillance et gestion des performances du portefeuille](portfolio-monitor-manage-performance.md#adjust-modeling) ».

## Gestion des dépenses {#spend-management}

Les options de gestion des dépenses dépendent du type de portefeuille et des stratégies d’enchères de la campagne.

### Stratégies de dépenses {#spending-strategies}

Les stratégies de dépenses peuvent optimiser la valeur de l’objectif tout en essayant de dépenser un montant spécifié quotidiennement, hebdomadairement, mensuellement ou en fonction des budgets pour chaque jour de la semaine ou du mois. D’autres stratégies optimisent la valeur objective tout en essayant d’atteindre un retour sur investissement (ROI), un coût par transaction (CPT) ou un objectif marginal de CPT. Pour les stratégies de cibles de performances, vous pouvez configurer les cibles de dépenses quotidiennes minimales et maximales.

### Budgets de campagne optimisés {#campaign-budgets}

Search, Social et Commerce peuvent ajuster automatiquement les limites du budget d’une campagne individuelle pour gérer les dépenses de l’ensemble du portefeuille. Il estime les dépenses de campagne quotidiennes à partir des performances historiques et du paysage des enchères. Vous pouvez définir un budget de campagne minimum et un multiplicateur pour les dépenses prévues.

La limite du budget de la campagne définie sur le réseau publicitaire est la plus élevée des valeurs suivantes :

* Dépenses de campagne prévues multipliées par le multiplicateur configuré.

* La limite minimale du budget de la campagne.

### Partage des dépenses réseau {#network-spend-share}

Pour les portfolios avec des campagnes sur au moins deux réseaux publicitaires pris en charge, [!UICONTROL Network spend share] définit les partages de budget minimum et maximum par réseau. Il prend en charge les stratégies de dépenses quotidiennes, hebdomadaires, quotidiennes, mensuelles et quotidiennes et n&#39;est disponible que lorsque [!UICONTROL Manually set campaign budget limits] est désactivé.

Lorsque Search, Social et Commerce ajustent automatiquement les budgets de campagne, les contraintes de dépenses réseau fonctionnent dans les paramètres du multiplicateur de budget de campagne et du budget de campagne minimum configurés.

### Ajustements d’enchères optimisés pour les campagnes CPC {#bid-adjustments}

Pour les campagnes CPC éligibles dans les portfolios optimisés, Search, Social et Commerce peuvent ajuster automatiquement les enchères par appareil, les cibles d’audience prises en charge au niveau de la campagne ou du groupe publicitaire et les cibles d’emplacement [!DNL Google Ads] au niveau de la campagne.

Les exclusions d’audience et d’emplacement ne sont pas optimisées. Chaque type d’ajustement est calculé séparément à l’aide des données de performances du réseau publicitaire applicable. Les ajustements sont normalement mis à jour au cours de [cycles d’enchères quotidiens](portfolio-automated-bid-cycles.md) ou plus fréquemment lorsque l’optimisation intrajournalière s’applique.

### Exposition de la marque {#brand-awareness}

Les mots-clés de marque peuvent faciliter les conversions après un clic ultérieur sur un mot-clé non de marque, même sans recevoir de crédit de conversion direct. Évaluez les chemins de conversion afin d’identifier les termes susceptibles de justifier une exposition plus importante. Pour les unités d’enchères éligibles dans des portfolios optimisés au niveau des mots-clés hérités, les contraintes peuvent prendre en charge l’exposition de la marque, mais remplacer les décisions d’enchères de l’optimiseur. Pour obtenir des conseils d’évaluation, consultez « [Surveillance et gestion des performances du portefeuille](portfolio-monitor-manage-performance.md#brand-strategy) ».

## Statuts Portfolio {#portfolio-status}

Un portefeuille peut avoir les statuts suivants :

<!-- **Link to include file for "Portfolio status"** -->

{{$include /help/_includes/search-portfolio-status.md}}

## La vue [!UICONTROL Portfolios]

La vue [!UICONTROL Portfolios] répertorie tous les portfolios existants dans la vue filtrée, avec des données de performances personnalisables. Vous pouvez [personnaliser les colonnes de la vue](/help/search-social-commerce/common-tasks/data-views/custom-default-views-manage.md) et filtrer les données pour inclure des portfolios spécifiques [&#x200B; à partir de la barre d’outils](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-toolbar.md) ou de l’en-tête de colonne [&#128279;](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-column-heading.md).

### Actions disponibles {#available-actions}

* [Création d’un portfolio](portfolio-create.md)

* [Dupliquer un portfolio](portfolio-duplicate.md)

* Modifier les paramètres :

  * [Renommer un portfolio](portfolio-rename.md)

  * [Modifier les paramètres complets du portfolio](portfolio-edit.md)

  * Modifiez certains paramètres, notamment le statut du portfolio, directement dans la ligne du portfolio.

  * [Modifier en masse les paramètres de portfolio à l’aide de fichiers de feuille d’envoi groupé](portfolio-bulksheets.md)

* Explorez les réseaux publicitaires, les comptes, les campagnes, les groupes publicitaires et les publicités inclus dans le portfolio, et éventuellement explorez les mots-clés d’une campagne incluse. Pour commencer, cliquez sur le nom du portfolio. Les informations sont d’abord répertoriées par réseau publicitaire dans la vue filtrée [!UICONTROL Networks]. Cliquez sur un réseau publicitaire pour afficher les comptes inclus dans la vue filtrée [!UICONTROL Accounts], cliquez sur un compte pour afficher les campagnes dans la vue filtrée [!UICONTROL Campaigns], etc.

  Pour ouvrir une liste des mots-clés dans la vue [!UICONTROL Keywords] à partir de la vue [!UICONTROL Campaigns] filtrée, cliquez sur la valeur dans la colonne [!UICONTROL Keywords].

* Ouvrez une liste de toutes les contraintes du portefeuille, y compris le niveau et le type de contrainte. Pour afficher la liste des contraintes, cliquez sur [!UICONTROL Yes] dans la colonne [!UICONTROL Constraints]. Cette option est disponible lorsqu&#39;un portefeuille ou ses campagnes associées et entités de campagne enfant sont configurés avec des contraintes qui affectent les dépenses (notamment les contraintes de réseau, de budget de campagne, de cible, de CPC ou d&#39;unité d&#39;enchères).

* [Afficher un graphique des performances pour tous les portefeuilles dans la vue](portfolio-view-performance-graph.md)

* [Affichage des détails sur les performances du portefeuille](portfolio-details.md)

* [Exécution d’une simulation personnalisée ou téléchargement de simulations hebdomadaires](portfolio-create-simulation.md)

* [Afficher l&#39;historique des modifications d&#39;un portefeuille](portfolio-view-change-history.md)

* [Télécharger les données dans la vue [!UICONTROL Portfolios]](portfolio-view-report.md)

* [Ajouter un portefeuille à un groupe de portefeuilles et gérer les groupes de portefeuilles](portfolio-group-manage.md)

>[!MORELIKETHIS]
>
>* [Présentation du lancement et de la gestion des portfolios](portfolio-launch-manage.md)
>* [Surveillance et gestion des performances du portefeuille](portfolio-monitor-manage-performance.md)
>* [Créer un portfolio](portfolio-create.md)
>* [Dupliquer un portfolio](portfolio-duplicate.md)
>* [Modifier un portfolio](portfolio-edit.md)
>* [Gérer les rapports de vue de données à partir de la vue [!UICONTROL Portfolios]](portfolio-view-report.md)
