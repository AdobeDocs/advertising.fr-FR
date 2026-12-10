---
title: Questions fréquentes sur les rapports personnalisés
description: En savoir plus sur les rapports personnalisés, y compris les rapports ménagers et les rapports d’analyse des chemins de conversion.
exl-id: 3ffd178e-de41-4663-b85f-bd8ce3eb0dad
TQID: https://experienceleague.adobe.com/3AN4vKu3BF-c4jwMusI402Z7lTLY0Nf30uwLZWBUE1E
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 1a2f941788dd063406ba3e8d02a995be21b319b4
workflow-type: tm+mt
source-wordcount: '1443'
ht-degree: 0%
---
# Questions fréquentes sur les rapports personnalisés

## [!DNL Google Sheets] destinations connectées à [!DNL Google Data Studio]

### DSP se connecte-t-il directement à [!DNL Google Data Studio] ?

Non. DSP fournit des données de rapport personnalisées à [!DNL Google Sheets] à l’aide d’une destination [!DNL Google Sheets]. Vous pouvez connecter la feuille de calcul à [!DNL Google Data Studio] à l’aide de son connecteur [!DNL Google Sheets] natif. Voir « [Utiliser des données de rapport personnalisées dans Google Data Studio](report-google-data-studio.md) ».

### Un nouveau rapport DSP actualise-t-il immédiatement mon tableau de bord ?

La diffusion de rapports DSP et l’actualisation des données [!DNL Google Data Studio] sont distinctes. Vérifiez les dernières données de la feuille de calcul et les paramètres d&#39;actualisation de la source de données dans [!DNL Google Data Studio].

### Puis-je enrichir les données du rapport avec des données provenant d’autres sources ?

Oui. Utilisez une feuille de calcul dédiée pour la diffusion de DSP et conservez les données et formules d’enrichissement dans des feuilles de calcul distinctes. Ne configurez pas différents rapports pour écrire dans la même feuille de calcul de diffusion.

## Rapports de conversion

### En quoi le rapport [!UICONTROL Conversion] et le rapport [!UICONTROL DSP Self-Attributed Conversions] diffèrent-ils ?

Les deux rapports utilisent les mêmes dimensions, mesures et modèles d’attribution, y compris les répartitions de clics publicitaires et de vues publicitaires.

Dans la plupart des rapports, y compris le rapport [!UICONTROL Conversion], une conversion est créditée au dernier clic précédant la conversion. Lorsqu’un client ou une cliente voit une annonce DSP et clique ultérieurement sur une annonce de recherche avant la conversion, cette exposition à DSP n’apparaît souvent pas dans vos numéros de conversion.

Le rapport [!UICONTROL DSP Self-Attributed Conversions], toutefois, relie les conversions aux impressions et aux clics DSP qui les ont précédées afin que vous puissiez comprendre la contribution plus large de DSP au parcours. Considérez ce rapport comme une vue complémentaire de la contribution de DSP, et non comme une correction du rapport [!UICONTROL Conversion]. Elle est particulièrement utile pour les annonceurs qui utilisent à la fois Advertising DSP et Advertising Search, Social et Commerce.

Comme les deux rapports utilisent des méthodes différentes pour connecter les conversions aux publicités, les totaux des mesures ne correspondent pas. Ceci est prévu, et non une incohérence.

## Rapports sur les ménages

### Le rapport [!UICONTROL Household Reach & Frequency]

#### En quoi les rapports [!UICONTROL Household Reach & Frequency] sont-ils différents des autres rapports personnalisés ?

Le rapport [!UICONTROL Household Reach & Frequency] mesure la portée, l’impression et la fréquence sur différentes dimensions au niveau d’un foyer en fonction de l’adresse IP. Les autres rapports personnalisés sont générés au niveau de l’appareil ou du cookie.

Par exemple, même si une impression est transmise à trois appareils au sein d’un foyer, la mesure Ménage unique atteint en est une.

##### Dimensions prises en charge

Le rapport [!UICONTROL Household Reach & Frequency] prend en charge les [dimensions suivantes](/help/dsp/reports/report-columns.md) : « [!UICONTROL Campaign], » « [!UICONTROL Package], » « [!UICONTROL Placement], » « [!UICONTROL Site/Apps] » (qui ne fournit pas l’accès aux mesures de chevauchement), « [!UICONTROL Media Type], » « [!UICONTROL Feed Type], » « [!UICONTROL Device], » « [!UICONTROL Publisher], » « [!UICONTROL Audience], » « [!UICONTROL Creative Length], » et l’emplacement créé par l’utilisateur « [!UICONTROL Tags]. » |

##### Mesures prises en charge

Les [mesures disponibles](/help/dsp/reports/report-columns.md) incluent :

* Mesures de chevauchement : [!UICONTROL Frequency Overlap], [!UICONTROL Measurable Impressions (Overlap)] et [!UICONTROL Unique Household (Overlap)].

  Les mesures de chevauchement sont les valeurs qui se produisent uniquement pour la dimension ou la combinaison de dimensions signalée, et non pour d’autres dimensions. <!-- For example, it might show the ?? -->

* Mesures ne se chevauchant pas : [!UICONTROL Frequency], [!UICONTROL Incremental Household Reached], [!UICONTROL % Incremental Household Reached], [!UICONTROL Impressions], [!UICONTROL Measurable Impressions] et [!UICONTROL Unique Household Reached]

Les mesures de conversion et les objectifs personnalisés ne sont pas pris en charge.

#### Quelle est la différence entre les mesures de chevauchement et de non-chevauchement ?

La figure suivante montre trois mesures (Ménage unique atteint, Ménage incrémentiel atteint et Ménage incrémentiel (Chevauchement)) pour trois campagnes (A, B et C).

![Illustration des mesures de chevauchement des ménages](/help/dsp/assets/household-overlap-metrics-illustration.png "Illustration des mesures de chevauchement des ménages")

* Ménage unique atteint (total) indique le Ménage unique atteint par chacune des campagnes ou la surface totale de chacun des cercles. Dans la figure, Ménage unique atteint par A = Ménage incrémental atteint par A + (A+B) + (A+C) + (A+B+C)

* Ménage incrémentiel atteint est le ménage unique qui a été atteint uniquement par une campagne. Dans la figure, les ménages incrémentiels atteints par A, B, C sont les ménages incrémentiels atteints par A, B, C respectivement.

* Ménage incrémentiel (chevauchement) est le ménage unique atteint par la campagne ou la combinaison de campagnes. Dans la figure, le ménage supplémentaire atteint par A, C est A+C.

#### Workflow

Suivez les étapes normales pour [créer un rapport personnalisé](report-create.md).

Le rapport [!UICONTROL Household Reach & Frequency] ne peut inclure qu&#39;une seule dimension. Il peut également inclure a) des mesures de chevauchement par n’importe quelle dimension, à l’exception de Site/Applications, ou b) des mesures sans chevauchement, mais pas les deux.

#### Quelles sont les limites du rapport [!UICONTROL Household Reach & Frequency] ?

Rapports avec des intersections de sortie de mesures de chevauchement pouvant prendre jusqu’à trois valeurs. Par exemple, si vous utilisez la mesure [!UICONTROL Unique Household (Overlap)] pour 10 emplacements, vous pouvez voir les ménages uniques atteints par des emplacements individuels, les ménages communs atteints par une combinaison de deux emplacements et les ménages communs atteints par des combinaisons de trois emplacements. Vous ne pouvez pas voir des ménages communs atteints par quatre emplacements ou plus.

Pour les dimensions autres que campagne, package ou emplacement, le rapport prend en charge jusqu’à 10 valeurs dans chaque dimension. Par exemple, pour générer un rapport [!UICONTROL Unique Household Reached] pour la dimension [!UICONTROL Audience], le nombre d’audiences uniques doit être inférieur ou égal à 10. Si vous incluez plus de 10 audiences uniques, un rapport vierge est généré.

#### Pourquoi les valeurs de fréquence et d’étendue unique sont-elles différentes entre mes rapports [!UICONTROL Custom] et le rapport [!UICONTROL Household Reach & Frequency] ?

Ces mesures dans les rapports [!UICONTROL Household] sont calculées à l’aide du nombre réel d’adresses IP, tandis que les mesures dans le rapport [!UICONTROL Custom] utilisent des nombres estimés calculés à l’aide de modèles. Toutefois, l’écart devrait être inférieur à 10 %.

#### Comment configurer le rapport pour la dimension [!UICONTROL Placement Tags] ?

Pour créer des balises pour l’emplacement, [ouvrez les paramètres d’emplacement](/help/dsp/campaign-management/placements/placement-edit.md) et saisissez des valeurs dans le champ [[!UICONTROL Placement Tags]](/help/dsp/campaign-management/placements/placement-settings.md).

Lorsqu’un emplacement inclut plusieurs balises, le rapport considère l’ensemble de la chaîne comme une seule balise. Le rapport comprend une ligne pour chaque chaîne unique.

### Le rapport [!UICONTROL Household Conversions]

#### Quelles méthodes d’attribution sont prises en charge dans le rapport [!UICONTROL Household Conversions] ?

Deux types de méthodes d’attribution sont pris en charge :

* [!UICONTROL Unique] : compte le nombre de fois qu’une valeur de dimension (un appareil ou un emplacement, par exemple) a été sur le chemin de conversion.

* [!UICONTROL Multi-Touch Attribution (MTA)] : distribue le crédit de chaque conversion en fonction de la fréquence d’occurrence de la valeur de dimension (telle qu’un appareil ou un emplacement) sur le chemin d’accès à la conversion. Par exemple, s’il y avait un total de 10 impressions avant la conversion, avec 8 sur CTV et 2 sur Mobile, alors 80 % du crédit (0,8) est attribué aux écrans de CTV et 0,2 à Mobile.

#### En quoi les rapports de conversion des ménages diffèrent-ils des rapports d’affichage publicitaire de CTV dans Adobe Analytics ?

* Dans [!DNL Analytics], le rapport [!DNL CTV View-Through Conversion] indique le nombre de conversions pour lesquelles une impression CTV a été le dernier point de contact avant la conversion. En revanche, le rapport DSP [!UICONTROL Household Conversions] indique le nombre de foyers uniques qui ont été exposés à une impression CTV à tout moment dans l’intervalle de recherche en amont défini avant la conversion.

* Dans [!DNL Analytics], la logique d’attribution attribue des conversions exclusivement au dernier point de contact d’Adobe Advertising. En revanche, le rapport DSP [!UICONTROL Household Conversions] prend en charge des modèles d’attribution supplémentaires, *[!UICONTROL Unique]* et *[!UICONTROL Multi-Touch Attribution (MTA)]*.

* Les données de rapport [!DNL Analytics] sont particulièrement utiles pour l’analyse par canaux marketing, mesures d’engagement du site, etc. Le rapport DSP [!UICONTROL Household Conversions] offre des informations plus granulaires en permettant la division des données de conversion en différentes dimensions, telles que le type de média et l’éditeur.

### [!UICONTROL Household Reach & Frequency] et [!UICONTROL Household Conversions] rapports ou données de [!DNL Advanced Measurement Services]

Pour des rapports avancés sur la portée et la fréquence des conversions basées sur les ménages, l&#39;[[!DNL Strategic Advertising Consulting] équipe](/help/dsp/introduction/advanced-measurement-services.md) peut fournir des rapports hautement personnalisables ainsi que des recommandations stratégiques holistiques. Pour plus d’informations sur [!DNL Advanced Measurement Services], contactez l’équipe chargée de votre compte Adobe.

#### Si j&#39;utilise déjà [!DNL Advanced Measurement Services], pourquoi utiliser les rapports [!UICONTROL Household Reach & Frequency] et [!UICONTROL Household Conversions] ?

Les rapports [!UICONTROL Household Reach & Frequency] et [!UICONTROL Household Conversions] permettent aux clients d’extraire respectivement de manière autonome en temps réel les mesures de portée, de fréquence et de conversion au niveau des ménages.

#### Puis-je utiliser les rapports [!UICONTROL Household Reach & Frequency] et [!UICONTROL Household Conversions] et [!DNL Advanced Measurement Services] ?

Le cas d’utilisation idéal consiste à utiliser à la fois le rapport [!UICONTROL Household] et les services de reporting et de conseil [!DNL Advanced Measurement Services]. Considérez le rapport [!UICONTROL Household] comme transactionnel, destiné à informer les optimisations quotidiennes, et [!DNL Advanced Measurement Services] comme plus stratégique, destiné à informer des apprentissages holistiques et des points à retenir liés à des objectifs commerciaux globaux.

## Rapports d’analyse des chemins de conversion

### Comment le rapport [!UICONTROL Path to Conversion] se compare-t-il aux rapports créés par [!DNL Advanced Measurement Services] et Adobe Analytics Analysis Workspace ?

| | Rapport [!UICONTROL Path to Conversion] | Effet Halo des services de mesure avancés sur les rapports de recherche | Rapports dans Analysis Workspace |
| --- | --- | --- |---|
| Valeur client | Générez un rapport personnalisé en libre-service pour identifier les chemins du parcours publicitaire qui ont conduit à davantage de conversions afin d’améliorer l’optimisation. | Comprendre l’influence des tactiques de télévision connectée (CTV) sur les clics de recherche | Découvrez l’influence de votre investissement holistique dans Adobe Advertising, aux côtés d’autres canaux marketing, sur les clics de recherche |
| Niveau Du Ménage | Oui | Oui | Non |
| CTV est-il pris en charge ? | Oui | Oui | Oui |
| Méthodologie d’attribution | L’événement de dernière touche (impression ou clic) doit se trouver dans la fenêtre du lookbook. | Uniques | Dernière touche |
| | Les points d’interaction plus de 30 jours avant l’événement de dernière touche sont pris en compte pour le chemin de conversion. | (CTV reçoit du crédit, quel que soit l’endroit où l’exposition au CTV se produit dans le chemin de l’utilisateur pour cliquer) | (CTV reçoit du crédit si l&#39;impression est le dernier événement dans l&#39;intervalle de recherche en amont ET qu&#39;il n&#39;y a pas de clic payant provenant d&#39;autres formats avant ou après l&#39;exposition à CTV) |
| Niveau de reporting | Granulaire | Granulaire | Large |
| | (Type De Canal, Creative/Publicité, Mot-Clé, Chemins, Longueur, Délai De Conversion) | (CTV Tactic, CTV App/Publisher) | (Adobe Advertising et autres canaux marketing) |
| Canaux marketing | DSP + Recherche (à partir de Recherche, Social et Commerce) | DSP + Recherche (à partir de Recherche, Social et Commerce) | Canaux marketing non suivis par l’identifiant de l’EF de clics Adobe Advertising (recherche organique, réseaux sociaux organiques, e-mail et affilié, par exemple) |
| Mesures de conversion prises en charge | Mesures suivies à l’aide du pixel d’événement Adobe Advertising (AMO ID) et du suivi Adobe Analytics | Clics (aucune conversion) | Mesures suivies à l’aide du suivi Adobe Analytics |

Pour plus d’informations sur l’effet Halo des services de mesure avancés sur les rapports de recherche, voir « [Solutions de mesure avancées](/help/dsp/introduction/advanced-measurement-services.md) ».

>[!MORELIKETHIS]
>
>* [À propos des rapports personnalisés](/help/dsp/reports/report-about.md)
>* [Créer un rapport personnalisé](/help/dsp/reports/report-create.md)
>* [Modifier un rapport personnalisé](/help/dsp/reports/report-edit.md)
>* [Paramètres de rapport personnalisés](/help/dsp/reports/report-settings.md)
>* [Colonnes de rapport disponibles](/help/dsp/reports/report-columns.md)
