---
title: (Nouvelle interface utilisateur) Créer une action de conversion pour une conversion améliorée de [!DNL Google Ads] pour les prospects
description: Découvrez comment créer une action de conversion [!DNL Google Ads] pour améliorer la conversion des prospects.
feature: Conversions
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
source-git-commit: fe08aecf6e525edee125f7022160b14451492b25
workflow-type: tm+mt
source-wordcount: '515'
ht-degree: 0%
---
# (Nouvelle interface utilisateur) Créer une action de conversion pour une conversion améliorée de [!DNL Google Ads] pour les prospects

*Fonctionnalité Beta*

*[!DNL Google Ads]comptes uniquement*

Vous pouvez créer des actions de conversion pour les conversions améliorées [!DNL Google Ads] pour que les prospects soient suivis pour les comptes [!DNL Google Ads] individuels, et non pour les conversions suivies au niveau du compte du responsable.

Une fois que vous avez créé l’action de conversion et implémenté une balise de suivi des conversions, vous pouvez [charger les données de conversion hors ligne que votre organisation capture](conversions-upload-offline-enhanced-conversions.md) et les attribuer à l’action de conversion.

La prise en charge n’est pas disponible pour les comptes [!DNL Microsoft Advertising].

## Création d’une action de conversion

1. Dans le menu principal, cliquez sur **[!UICONTROL Goals]>[!UICONTROL Conversions]**.

1. Cliquez sur l’onglet **[!UICONTROL Other Networks]**.

1. Au-dessus du tableau de données, cliquez sur **[!UICONTROL Set up Conversion]**.

1. Spécifiez les [paramètres de l’action de conversion](#conversion-action-settings-google).

   1. Select du [!UICONTROL Setup Method] *[!UICONTROL Create Conversion]*.

   1. Select du compte, puis sélectionnez le type de conversion : *[!UICONTROL Import conversion]*.

   1. Cliquez sur **[!UICONTROL Next]**.

   1. Spécifiez les options de l’action de conversion.

   1. Cliquez sur **[!UICONTROL Review and Save]** pour consulter les paramètres.

   1. Cliquez sur **[!UICONTROL Generate]**.

1. Lisez des informations sur la création d’une balise de suivi pour la conversion améliorée pour les prospects, puis cliquez sur **[!UICONTROL Next]**.

   Vous devez créer la balise de conversion et l’implémenter selon vos besoins sur les sites Web à partir desquels vous souhaitez effectuer le suivi de la mesure de conversion. Vous devrez également activer les conversions améliorées pour les prospects et accepter les conditions générales relatives aux données client. Pour obtenir des instructions, reportez-vous aux instructions [!DNL Google Ads] pour « [Configurer la balise  [!DNL Google] pour des conversions améliorées pour les prospects](https://support.google.com/google-ads/answer/11021502) ».

   Si vous souhaitez effectuer le suivi des valeurs de conversion spécifiques aux transactions, [personnalisez votre fragment d’événement](https://support.google.com/google-ads/answer/6095947).

1. Cliquez sur **[!UICONTROL Close].**

## Paramètres des actions de conversion {#conversion-action-settings-google}

### Section Chemin de configuration

**[!UICONTROL Setup Method]:** Type d’action : *[!UICONTROL Create Conversion]*

**[!UICONTROL Platform]:** Le réseau publicitaire : *[!UICONTROL Google]*.

### Section Détails de la conversion

**[!UICONTROL Select Account]:** Compte [!DNL Google Ads] applicable.

**[!UICONTROL Type of conversions]:** Type de conversion à suivre : Select *[!UICONTROL Import conversion]*. Tous les autres types sont utilisés pour créer des balises de suivi de conversion (et non des actions de conversion) pour d’autres types de conversions.

### Section Paramètres de conversion

**[!UICONTROL Conversion Name]:** Nom unique de l’action de conversion.

**[!UICONTROL Goal Category]:** la catégorie de conversion, par exemple *Lead qualifié* ou *Inscription*.

**[!UICONTROL Preferred Action optimization]:** Que l’objectif soit un *[!UICONTROL Primary action used for bidding optimization]* ou un *[!UICONTROL Secondary action not used for bidding optimization]*.

**[!UICONTROL Conversion Value]:** Comment mesurer la valeur [&#x200B; de chaque conversion](https://support.google.com/google-ads/answer/13064207) :

* *[!UICONTROL Use the same value for each conversion],*, ce qui nécessite de sélectionner une devise et de saisir la valeur pour chaque conversion.

* *[!UICONTROL Use different values for each conversion],*, ce qui nécessite de sélectionner une devise et de saisir une valeur par défaut pour chaque conversion. Vous pouvez modifier la valeur par défaut dans la balise avec une valeur spécifique à la transaction lorsque vous implémentez la balise sur une page web spécifique.

* *[!UICONTROL Don't use a value for this conversion action (Not recommended)]*

**[!UICONTROL Count]:** [Nombre de conversions à comptabiliser par clic ou interaction](https://support.google.com/google-ads/answer/3438531): *[!UICONTROL Every (Recommended for every purchases because every purchase is valuable)]* ou *[!UICONTROL One (Recommended for leads, sign-ups and other conversions for which only the first interaction is valuable)]*.

**[!UICONTROL Click-Through Conversion Window]:** le nombre maximal de jours après une interaction publicitaire pour lequel les conversions sont enregistrées. Pour les campagnes de recherche, d’affichage et d’achat, la fenêtre peut être comprise entre 1 et 90 jours. Select un nombre ou sélectionnez **[!UICONTROL Custom]** et saisissez un nombre.

**[!UICONTROL View-Through Conversion Window]:** nombre maximal de jours après la consultation par un utilisateur de vos publicités pour lequel les conversions d’affichage publicitaire sont enregistrées. Pour les campagnes de recherche, d’affichage et d’achat, la fenêtre peut être comprise entre 1 et 90 jours. Select un nombre ou sélectionnez **[!UICONTROL Custom]** et saisissez un nombre.

**[!UICONTROL Attribution Model]:** [Le modèle d’attribution qui détermine le crédit accordé à chaque interaction publicitaire](https://support.google.com/google-ads/answer/6259715?sjid=8211249329930775138) : *[!UICONTROL Data driven]* ou *[!UICONTROL Last click]*.

>[!MORELIKETHIS]
>
>* [(Nouvelle interface utilisateur) Charger des données de conversion hors ligne pour les conversions améliorées](/help/search-social-commerce/legacy-ui/admin/conversion-metrics/upload-data-offline-conversions.md)
>* [Charger des données de conversion hors ligne pour les conversions améliorées](/help/search-social-commerce/legacy-ui/admin/conversion-metrics/upload-data-offline-conversions.md)
>* [Implémenter [!DNL Google Ads] des conversions améliorées pour les prospects](/help/search-social-commerce/legacy-ui/campaign-management/special-workflows/google-enhanced-conversions-leads.md)
