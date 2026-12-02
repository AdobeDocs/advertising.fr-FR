---
title: '[!DNL ChatGPT Ads] paramètres de la campagne'
description: Référencez les paramètres des campagnes [!DNL ChatGPT Ads].
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 260819c710e974348b01d83e22f8031bf0f5f27a
workflow-type: tm+mt
source-wordcount: '543'
ht-degree: 0%
---
# [!DNL ChatGPT Ads] paramètres de la campagne

*Les publicités dans [!DNL ChatGPT] sont une fonctionnalité pilote de[!DNL OpenAI]*

## Onglet [!UICONTROL Basic Settings]

*Nouvelles campagnes uniquement*

**[!UICONTROL Network]:** Le réseau publicitaire.

**[!UICONTROL Account]:** Compte réseau publicitaire.

**[!UICONTROL Campaign Type]:** Où placer les annonces : la seule option est *[!UICONTROL Standard]* pour afficher les annonces dans [!DNL ChatGPT].

## Onglet [!UICONTROL Campaign Details]

**[!UICONTROL Campaign Name]:** Nom de campagne unique dans le compte.

**[!UICONTROL Status]:** Statut d’affichage de la campagne : *Actif* ou *En pause*. La valeur par défaut pour les nouvelles campagnes publicitaires est *Active*.

**[!UICONTROL Objective]:** Objectif de la campagne : *[!UICONTROL Reach]*, *[!UICONTROL Clicks]* ou *[!UICONTROL Conversions]*. L’objectif détermine les [options d’enchères de groupe publicitaire disponibles](/help/search-social-commerce/manage/ad-groups/ad-group-settings-chatgpt.md) : l’offre de CPC cible est prise en charge pour les clics et l’offre de CPA cible est prise en charge pour les conversions. Le CPC cible et les enchères du CPA cible ne sont pas disponibles pour les campagnes de portée. Vous ne pouvez pas modifier l’objectif après avoir enregistré la campagne.

**[!UICONTROL Billing Event]:** (campagnes avec l’objectif [!UICONTROL Conversions]) Si des frais vous sont facturés en fonction de *[!UICONTROL Impressions (CPM)]* ou de *[!UICONTROL Clicks (CPC)]*. La valeur par défaut pour les nouvelles campagnes est *[!UICONTROL Impressions (CPM)]*. L’objectif détermine l’optimisation de la campagne ; l’événement de facturation détermine la manière dont vous êtes facturé.

**[!UICONTROL Conversion events]:** événements de conversion existants pour le compte à associer à la campagne :

* Pour une nouvelle campagne avec l’objectif *[!UICONTROL Conversions]*, sélectionnez exactement un événement. Vous ne pouvez pas modifier l’événement après avoir enregistré la campagne.

* Pour les campagnes avec l’objectif *[!UICONTROL Clicks]* ou *[!UICONTROL Reach]*, vous pouvez éventuellement sélectionner plusieurs événements.

Vous pouvez [créer un événement de conversion](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md) depuis [!UICONTROL Goals] > [!UICONTROL Conversions] > [!UICONTROL ChatGPT Ads]. Pour afficher les performances, [ajoutez des mesures de conversion à la vue de la campagne](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md).

**[!UICONTROL Location Targets]:** emplacements géographiques d&#39;utilisateur pris en charge à inclure comme cibles ou à exclure de la campagne. Par défaut, tous les emplacements pris en charge sont ciblés.

* Pour cibler tous les emplacements, ne sélectionnez aucun emplacement.

* Pour inclure un emplacement et ses emplacements enfants, cliquez une fois sur le cercle adjacent.

* Pour exclure un emplacement et ses emplacements enfants, cliquez deux fois sur le cercle adjacent.

* Pour développer un emplacement dans ses sous-composants (tels que les régions, territoires ou villes), cliquez sur son nom.

* Pour rechercher un emplacement, saisissez ou collez au moins les trois premiers caractères de l’emplacement dans le champ de saisie.

**[!UICONTROL Platform Targets]:** (facultatif) Plateformes d’appareils sur lesquelles les publicités peuvent être exécutées : *[!UICONTROL Android app]*, *[!UICONTROL Android web]*, *[!UICONTROL Desktop web]*, *[!UICONTROL iOS app]* et *[!UICONTROL iOS web]*. Par défaut, toutes les plateformes sont sélectionnées. Pour limiter le ciblage, supprimez les plateformes que vous ne souhaitez pas cibler. Vous devez cibler au moins une plateforme.

**[!UICONTROL Landing Page Suffix]:** (facultatif) tout paramètre à ajouter à la fin des URL de page de destination pour effectuer le suivi des informations. Exemple : `param1=value1&param2=value2`.

**[!UICONTROL Include audience]:** (facultatif) [audiences personnalisées](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create) existantes pour le compte dont les utilisateurs sont éligibles pour voir des annonces dans la campagne. Seules les audiences prêtes et comptant au moins 25 000 utilisateurs correspondants peuvent être sélectionnées. Les tailles d’audience s’affichent sous forme de plages, et non de nombres exacts.

**[!UICONTROL Exclude audience]:** (facultatif) [audiences personnalisées](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create) existantes pour le compte dont les utilisateurs ne doivent pas voir les publicités de la campagne. Seules les audiences prêtes peuvent être sélectionnées. Les audiences prêtes avec moins de 25 000 utilisateurs correspondants peuvent être exclues même si elles ne peuvent pas être incluses.

Les audiences qui sont toujours en cours de traitement, qui n’ont pas d’utilisateurs correspondants ou dont le traitement a échoué ne peuvent pas être incluses ou exclues.

**[!UICONTROL Budget type]:** Le type de budget de campagne : *[!UICONTROL Daily budget]* ou *[!UICONTROL Campaign total budget]*. Vous ne pouvez pas modifier le type de budget après avoir enregistré la campagne.

**[!UICONTROL Budget]:** Budget pour le type de budget spécifié, dans la devise du compte. La valeur minimale est de 25 pour un budget quotidien ou de 100 pour un budget total de campagne.

<!-- **[!UICONTROL Start Date]:** -->

{{$include /help/_includes/start-date.md}}

<!-- **[!UICONTROL End Date]:** -->

{{$include /help/_includes/end-date.md}}

## Onglet [!UICONTROL Campaign Tracking]

**[!UICONTROL Enable Tracking]:** Indique si le suivi basé sur les suffixes de page de destination doit être activé de [!UICONTROL Search, Social, & Commerce Tracking] pour la campagne. Les nouvelles campagnes utilisent initialement le paramètre de tracking du compte. Vous pouvez modifier le paramètre d’une campagne individuelle.

Pour envoyer des données de campagne à [!DNL Adobe Analytics], sélectionnez également les suites de rapports dans l’onglet [[!UICONTROL Set up Adobe Analytics] des paramètres du compte &#x200B;](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#adobe-analytics).

>[!MORELIKETHIS]
>
>* [Gérer les campagnes](campaign-manage.md)
>* [Créer un [!DNL ChatGPT Ads] pixel](/help/search-social-commerce/goals/conversions/conversion-pixel-chatgpt-create.md)
>* [Créer un [!DNL ChatGPT Ads] événement de conversion](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md)
