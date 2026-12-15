---
title: Cycles d’enchères automatisés pour les portefeuilles
description: Découvrez quand les enchères, les ajustements d’enchères et les budgets de campagne peuvent changer pour des portefeuilles optimisés.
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
source-wordcount: '360'
ht-degree: 0%
---
# Cycles d’enchères automatisés pour les portefeuilles

Search, Social et Commerce peuvent modifier les offres et les ajustements d’offres automatisés pour les campagnes CPC dans des portfolios optimisés aux moments suivants. Toutes les heures sont dans le fuseau horaire de l&#39;annonceur.

## Enchère et exécution de l&#39;ajustement d&#39;offre {#bid-execution}

| Heure d’exécution | Portefeuilles applicables | Conditions |
| --- | --- | --- |
| 00:00 (minuit) | Tous les portefeuilles optimisés éligibles | Le cycle quotidien normal d&#39;exécution des enchères commence. |
| 07:00-11:00, par heure | Portefeuilles hérités éligibles au niveau des mots-clés avec optimisation intrajournalière activée | Des modifications sont apportées selon les besoins aux unités d’enchères dans les campagnes [!DNL Google Ads] et [!DNL Microsoft Advertising]. |
| 12:00 (midi) | Portefeuilles optimisés éligibles | Lorsque [!UICONTROL Automatically adjust campaign budget limits] est activé, les modifications de la cible des dépenses effectuées avant 11h30 peuvent nécessiter des modifications du budget et des enchères entre les cycles d’exécution standard. Pour les portefeuilles avec optimisation infrajournalière, ce cycle est ignoré lorsque les modifications d’enchères ne sont pas requises. |
| 13:00-17:00, par heure | Portefeuilles hérités éligibles au niveau des mots-clés avec optimisation intrajournalière activée | Des modifications sont apportées selon les besoins aux unités d’enchères dans les campagnes [!DNL Google Ads] et [!DNL Microsoft Advertising]. |

Lorsque les réglages automatiques d’appareil, d’emplacement ou d’offre d’audience sont activés, les réglages pertinents peuvent changer au même moment d’exécution.

>[!NOTE]
>
>Les offres et les ajustements d’offres ne sont pas modifiés lorsque les tendances sont stables et cohérentes avec les prévisions ou lorsque les modifications n’affectent pas le chiffre d’affaires. Elles ne sont pas non plus modifiées lorsque le portefeuille dépasse les dépenses de plus de 20 % en raison d&#39;une soumission sans impression.

## Ajustements du budget de la campagne {#budget-adjustments}

Lorsque [!UICONTROL Automatically adjust campaign budget limits] est activé, les ajustements du budget de la campagne commencent à 21h00, avant l&#39;exécution normale des enchères. Les modifications de l’objectif de dépenses du portefeuille entre les cycles d’exécution standard peuvent également nécessiter des ajustements du budget de la campagne à midi.

Pour les portfolios hérités au niveau des mots-clés avec [!UICONTROL Enable Intraday Model And Optimize], les modifications nécessaires apportées aux budgets de campagne [!DNL Google Ads] et [!DNL Microsoft Advertising] sont exécutées dans l’heure suivante, sur l’heure, au lieu d’attendre jusqu’à midi. Par exemple, une modification apportée à 10 h 30 peut entraîner un ajustement budgétaire à 11 h.

Les portfolios hybrides disposent d’une option [!UICONTROL Enable Intraday Pacing] distincte qui ajuste les budgets de campagne plusieurs fois par jour. Il ne s&#39;agit pas de l&#39;ancien planning d&#39;exécution des enchères intrajournalières. Pour l’applicabilité et une présentation des deux options, voir « [À propos des portfolios](portfolio-about.md#intraday-bidding) ».

Vous pouvez consulter les modifications d&#39;enchères en utilisant « [Afficher l&#39;historique des modifications et l&#39;historique des modifications d&#39;enchères d&#39;un portefeuille](portfolio-view-change-history.md) ».

>[!MORELIKETHIS]
>
>* [À propos des portefeuilles](portfolio-about.md)
>* [Paramètres Portfolio](portfolio-settings.md)
>* [Afficher l&#39;historique des modifications et des modifications d&#39;enchères d&#39;un portefeuille](portfolio-view-change-history.md)
>* [Surveillance et gestion des performances du portefeuille](portfolio-monitor-manage-performance.md)
