---
title: Gérer [!DNL ChatGPT Ads] campagnes publicitaires conversationnelles
description: Découvrez comment créer et gérer des campagnes [!DNL ChatGPT Ads], des groupes publicitaires et des annonces de cartes de conversation, une fonctionnalité bêta qui place les annonces dans les conversations des assistants d’IA.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 381a983bb0dd81bdf7eb169c5630cee59a127f42
workflow-type: tm+mt
source-wordcount: '1660'
ht-degree: 0%
---
# Gérer [!DNL ChatGPT Ads] campagnes publicitaires conversationnelles, groupes publicitaires et publicités

*Fonctionnalité Beta*

Gérez les [!DNL ChatGPT Ads] campagnes, groupes publicitaires et annonces de cartes de conversation au sein d’un [compte d’annonces conversationnelles](account-manage.md).

L&#39;utilisation de [!DNL ChatGPT Ads] vous est facturée à la fin du mois avec vos autres factures. Pour toute question sur la facturation, contactez l’équipe chargée de votre compte Adobe.

## La vue [!UICONTROL Conversational Ads Beta] > [!UICONTROL Campaigns] {#campaign-views-about}

La vue [!UICONTROL Conversational Ads Beta] > [!UICONTROL Campaigns] comprend trois onglets : [!UICONTROL Campaigns], [!UICONTROL Ad Groups] et [!UICONTROL Ads]. Chaque onglet répertorie les campagnes, les groupes d’annonces ou les annonces du compte sélectionné, ainsi que les données de performances de la période sélectionnée. Les données de performances au niveau de la campagne, du groupe publicitaire et de l’annonce comprennent [!UICONTROL Impressions], [!UICONTROL Clicks], [!UICONTROL Conversions], [!UICONTROL Media Cost], [!UICONTROL Total Cost], [!UICONTROL CTR], [!UICONTROL Avg CPC] et [!UICONTROL Avg CPM].

[!UICONTROL Media Cost] correspond aux dépenses média. [!UICONTROL Total Cost] inclut les dépenses média, [!DNL Adobe] les frais de technologie et le montant estimé de la taxe. Les valeurs de coût sont dans la devise du compte [!DNL ChatGPT Ads].

### Actions disponibles

<!-- * [Refresh information about your campaigns](#refresh) -- Add topic below. -->

* [Créer](#campaign-create) ou [modifier](#campaign-edit) une campagne

* [Créer](#ad-group-create) ou [modifier](#ad-group-edit) un groupe publicitaire pour une campagne existante

* [Créer](#ad-create) ou [modifier](#ad-edit) une annonce pour un groupe d’annonces existant

* [Activer ou mettre en pause une campagne, un groupe publicitaire ou une publicité](#pause-activate)

* [Archiver une campagne, un groupe publicitaire ou une annonce publicitaire](#archive)

* [Accéder aux groupes et aux annonces publicitaires à partir des campagnes](#drill-down)

* [Actualiser la campagne, le groupe publicitaire ou la liste publicitaire](#refresh)

## Campagnes

### Créer une campagne publicitaire conversationnelle [!DNL ChatGPT Ads] {#campaign-create}

Lorsque vous créez une campagne, vous pouvez éventuellement créer son premier groupe publicitaire et sa première publicité. Chaque étape crée cette entité dès que vous cliquez sur **[!UICONTROL Next]**, de sorte que vous ne pouvez pas revenir à une étape précédente ; si vous devez modifier quelque chose par la suite, modifiez-la une fois l’assistant fermé.

Pour une campagne avec l’objectif [!UICONTROL Conversions], commencez par [créer un événement de conversion](conversion-event-create.md) pour le compte.

1. Dans le menu principal, cliquez sur **[!UICONTROL Conversational Ads Beta]**.

1. Dans le sous-menu, cliquez sur l&#39;onglet **[!UICONTROL Campaigns]**.

1. Dans le coin supérieur droit, sélectionnez un annonceur et un compte [!DNL ChatGPT Ads].

1. Dans le coin supérieur droit, cliquez sur **[!UICONTROL Create]>[!UICONTROL Campaign]**.

1. Spécifiez les [paramètres de la campagne](#campaign-settings).

1. Cliquez sur **[!UICONTROL Next]** pour enregistrer les paramètres de la campagne.

1. Effectuez l’une des opérations suivantes :

   * Si vous ne souhaitez pas créer de groupe publicitaire pour la campagne, cliquez sur **[!UICONTROL Close]**.

     >[!TIP]
     >
     >Pour créer un groupe publicitaire ou une publicité ultérieurement, voir « [Créer un groupe publicitaire](#ad-group-create) » ou « [Créer une publicité](#ad-create) ».

   * (Facultatif) Créez un groupe publicitaire :

     1. Spécifiez les [paramètres du groupe publicitaire](#ad-group-settings).

     1. Cliquez sur **[!UICONTROL Next]** pour enregistrer les paramètres du groupe publicitaire.

     1. (Facultatif) Si vous ne souhaitez pas créer d’annonce pour la campagne, cliquez sur **[!UICONTROL Close]**.

   * (Facultatif après la création d’un groupe publicitaire) Créez une publicité :

     1. Spécifiez les [paramètres de publicité](#ad-settings).

     1. Cliquez sur **[!UICONTROL Create ad]**.

### Modifier [!DNL ChatGPT Ads] paramètres de campagne publicitaire conversationnelle {#campaign-edit}

1. Dans le menu principal, cliquez sur **[!UICONTROL Conversational Ads Beta]**.

1. Dans le sous-menu de gauche, cliquez sur **[!UICONTROL Campaigns]**.

1. Dans le coin supérieur droit, sélectionnez un annonceur et un compte [!DNL ChatGPT Ads].

1. (Si nécessaire) Au-dessus du tableau de données, cliquez sur l&#39;onglet **[!UICONTROL Campaigns]**.

1. Placez le curseur sur la ligne et cliquez sur **[!UICONTROL ...]>[!UICONTROL Edit]**.

1. Modifiez les [paramètres de la campagne](#campaign-settings).

1. Cliquez sur **[!UICONTROL Save]**.

### [!DNL ChatGPT Ads] paramètres de la campagne publicitaire conversationnelle {#campaign-settings}

**[!UICONTROL Campaign name]:** Nom unique pour la campagne. Le nom doit comporter au moins trois caractères.

**[!UICONTROL Campaign type]:** (Lecture seule) *Standard* est le seul type disponible.

**[!UICONTROL Objective]:** Mesure sur laquelle cibler la campagne : *Atteindre*, *Clics* ou *Conversions*. L’objectif détermine les [stratégies d’enchères de groupe publicitaire disponibles](#ad-group-settings). Vous ne pouvez pas modifier l’objectif après avoir créé la campagne.

**[!UICONTROL Billing event]:** (Campagnes avec l’objectif [!UICONTROL Conversions] uniquement) Comment vous êtes facturé : *Clics (CPC)* (par défaut) ou *Impressions (CPM)*. Vous ne pouvez pas modifier l’événement de facturation après avoir créé la campagne. Les campagnes avec l’objectif [!UICONTROL Reach] sont facturées pour les impressions et les campagnes avec l’objectif [!UICONTROL Clicks] sont facturées pour les clics.

**[!UICONTROL Conversion event]** ou **[!UICONTROL Conversion events]:** les [événements de conversion](conversion-event-create.md) du compte à utiliser pour la campagne :

* Les campagnes avec l’objectif [!UICONTROL Conversions] nécessitent un événement pour l’optimisation. Vous ne pouvez pas modifier l’événement après avoir créé la campagne.

* Les campagnes avec l’objectif [!UICONTROL Reach] ou [!UICONTROL Clicks] peuvent éventuellement suivre plusieurs événements. Vous pourrez modifier les événements sélectionnés ultérieurement.

**[!UICONTROL Enable Tracking]:** Indique si le suivi basé sur les suffixes de page de destination doit être activé pour la campagne. Par défaut, les nouvelles campagnes utilisent le paramètre de tracking du compte [1&rbrace;. &#x200B;](account-manage.md#account-settings)Vous pouvez modifier le paramètre de tracking d’une campagne individuelle.

Lorsque vous activez le suivi, DSP gère le paramètre de suivi `ef_id` dans le suffixe de page de destination qu’il envoie à [!DNL OpenAI]. Pour les comptes disposant d’une intégration Adobe Analytics, DSP gère également le paramètre d’ID AMO (`s_kwcid`). Pour la mesure Adobe Analytics, vous pouvez confirmer les [!DNL Analytics] suites de rapports auxquelles les données du compte [!DNL ChatGPT Ads] sont envoyées dans [les paramètres du compte](account-manage.md#account-settings).

Le paramètre [!UICONTROL Enable Tracking] est distinct du pixel de suivi [!DNL OpenAI] et des événements de conversion.

**[!UICONTROL Landing page suffix]:** (facultatif) paramètres supplémentaires à ajouter à l’URL de la page de destination, tels que `utm_source=chatgpt&utm_medium=cpc`. Saisissez les paramètres sous la forme de `key=value` paires séparées par `&`, sans `?` ou `&` de début et sans espaces.

**[!UICONTROL Locations]:** (facultatif) Un ou plusieurs pays, états ou villes à cibler. Pour cibler tous les emplacements pris en charge, à l’exception des exclusions, laissez ce paramètre vide. Pour trouver un emplacement, saisissez au moins deux caractères dans le nom, puis sélectionnez l’emplacement dans les résultats de la recherche.

**[!UICONTROL Excluded locations]:** (facultatif) Un ou plusieurs pays, états ou villes dans lesquels vous ne souhaitez pas publier de publicités. Recherchez et sélectionnez des emplacements de la même manière que pour [!UICONTROL Locations].

**[!UICONTROL Platforms]:** plateformes sur lesquelles exécuter les publicités : *application Android*, *web Android*, *web Desktop*, *application iOS* et *web iOS*. Toutes les plateformes sont sélectionnées par défaut. Select au moins une plateforme.

**[!UICONTROL Include audience]:** (facultatif) Une ou plusieurs [audiences personnalisées](audience-manage.md) à cibler. Seules les audiences prêtes avec au moins 25 000 utilisateurs correspondants peuvent être incluses.

**[!UICONTROL Exclude audience]:** (facultatif) Une ou plusieurs [audiences personnalisées](audience-manage.md) à exclure. Les audiences doivent être prêtes, mais il n’y a pas de nombre minimum d’utilisateurs appariés pour les exclusions. Vous ne pouvez pas à la fois inclure et exclure la même audience.

**[!UICONTROL Budget type]:** *Budget quotidien* ou *Budget à vie*.

**[!UICONTROL Budget]:** Budget pour le type de budget spécifié, dans la devise du compte. La valeur doit être supérieure à zéro (0).

**[!UICONTROL Start date]:** Date de début de la campagne, dans le fuseau horaire du compte.

**[!UICONTROL Set an end date]:** (facultatif) Permet de spécifier une date de fin pour la campagne. Lorsque vous sélectionnez cette option, spécifiez le **[!UICONTROL End date]**.

## Groupes publicitaires

### Créer un groupe publicitaire [!DNL ChatGPT Ads] pour une campagne existante {#ad-group-create}

1. Dans le menu principal, cliquez sur **[!UICONTROL Conversational Ads Beta]**.

1. Dans le sous-menu, cliquez sur l&#39;onglet **[!UICONTROL Campaigns]**.

1. Dans le coin supérieur droit, sélectionnez un annonceur et un compte [!DNL ChatGPT Ads].

1. Dans le coin supérieur droit, cliquez sur **[!UICONTROL Create]>[!UICONTROL Ad Group]**.

1. Spécifiez les [paramètres du groupe publicitaire](#ad-group-settings), y compris la campagne parente.

1. Cliquez sur **[!UICONTROL Create ad group]**.

## Modifier un groupe publicitaire [!DNL ChatGPT Ads] {#ad-group-edit}

1. Dans le menu principal, cliquez sur **[!UICONTROL Conversational Ads Beta]**.

1. Dans le sous-menu de gauche, cliquez sur **[!UICONTROL Campaigns]**.

1. Dans le coin supérieur droit, sélectionnez un annonceur et un compte [!DNL ChatGPT Ads].

1. Au-dessus du tableau de données, cliquez sur l&#39;onglet **[!UICONTROL Ad Groups]**.

1. Placez le curseur sur la ligne et cliquez sur **[!UICONTROL ...]>[!UICONTROL Edit]**.

1. Modifiez les paramètres du groupe publicitaire [1.](#ad-group-settings)

1. Cliquez sur **[!UICONTROL Save]**.

### [!DNL ChatGPT Ads] paramètres du groupe publicitaire {#ad-group-settings}

**[!UICONTROL Parent campaign]:** (groupes publicitaires pour les campagnes existantes uniquement) Campagne à laquelle le groupe publicitaire appartient.

**[!UICONTROL Ad group name]:** Nom unique pour le groupe publicitaire. Le nom doit comporter au moins trois caractères.

**[!UICONTROL Bid strategy]:** (campagnes avec l’objectif [!UICONTROL Clicks] ou [!UICONTROL Conversions] uniquement) Comment les enchères sont définies :

* **[!UICONTROL Autobid]:** (valeur par défaut pour les nouveaux groupes d’annonces) Définit automatiquement les enchères afin d’obtenir le plus de clics ou de conversions, selon l’objectif de la campagne, dans le budget de la campagne.

* **[!UICONTROL Target CPC]:** (Campagnes avec l’objectif [!UICONTROL Clicks] uniquement) Optimise vers un coût moyen par clic.

* **[!UICONTROL Target CPA]:** (campagnes avec l’objectif [!UICONTROL Conversions] uniquement) Optimise vers un coût moyen par conversion.

Les groupes d&#39;annonces existants qui utilisent une enchère maximale manuelle affichent également [!UICONTROL Manual: Max bid]. Le montant de l’enchère est en lecture seule et est conservé, sauf si vous passez à [!UICONTROL Autobid], [!UICONTROL Target CPC] ou [!UICONTROL Target CPA], selon le cas.

**[!UICONTROL Target CPC]** ou **[!UICONTROL Target CPA]:** (lorsque vous sélectionnez une stratégie d’enchères cible) Montant moyen que vous souhaitez payer par clic ou conversion, dans la devise du compte. La valeur doit être supérieure à zéro (0). Les clics ou conversions individuels peuvent coûter plus ou moins cher que la cible ; la cible n&#39;est pas une enchère maximum.

**[!UICONTROL Maximum CPM bid]:** (Campagnes avec l’objectif [!UICONTROL Reach] uniquement) Montant maximal que vous paierez pour 1 000 impressions, dans la devise du compte. La valeur doit être supérieure à zéro (0). Des enchères plus élevées pourraient permettre de remporter plus d&#39;enchères.

**[!UICONTROL Context hints]:** (facultatif) description des conversations, sujets ou mots-clés pour lesquels vos produits ou services sont pertinents. Ces indications guident la correspondance, mais ne sont pas des règles de ciblage de correspondance exacte.

## Publicités

### Créez une publicité de carte de conversation [!DNL ChatGPT Ads] pour un groupe publicitaire existant {#ad-create}

1. Dans le menu principal, cliquez sur **[!UICONTROL Conversational Ads Beta]**.

1. Dans le sous-menu, cliquez sur l&#39;onglet **[!UICONTROL Campaigns]**.

1. Dans le coin supérieur droit, sélectionnez un annonceur et un compte [!DNL ChatGPT Ads].

1. Dans le coin supérieur droit, cliquez sur **[!UICONTROL Create]>[!UICONTROL Ad]**.

1. Spécifiez les [paramètres de publicité](#ad-settings), y compris la campagne parente et le groupe publicitaire.

1. Cliquez sur **[!UICONTROL Create ad]**.

## Modifier une annonce de carte de conversation [!DNL ChatGPT Ads] {#ad-edit}

1. Dans le menu principal, cliquez sur **[!UICONTROL Conversational Ads Beta]**.

1. Dans le sous-menu de gauche, cliquez sur **[!UICONTROL Campaigns]**.

1. Dans le coin supérieur droit, sélectionnez un annonceur et un compte [!DNL ChatGPT Ads].

1. Au-dessus du tableau de données, cliquez sur l&#39;onglet **[!UICONTROL Ads]**.

1. Placez le curseur sur la ligne et cliquez sur **[!UICONTROL ...]>[!UICONTROL Edit]**.

1. Modifiez les paramètres [ad](#ad-settings).

1. Cliquez sur **[!UICONTROL Save]**.

### [!DNL ChatGPT Ads] paramètres d’annonce de carte de conversation {#ad-settings}

**[!UICONTROL Parent campaign]** et **[!UICONTROL Parent ad group]:** (publicités dans les groupes publicitaires existants uniquement) Campagne et groupe publicitaire auxquels la publicité appartient.

**[!UICONTROL Ad name]:** Nom unique pour l’annonce publicitaire. Le nom doit comporter au moins trois caractères.

**[!UICONTROL Ad URL (Link)]:** URL de la page de destination, commençant par `http://` ou `https://`.

**[!UICONTROL Title (headline)]:** Titre de la publicité. Le titre doit comporter entre 3 et 50 caractères. **Remarque :** le titre peut être tronqué dans certains types d&#39;emplacement.

**[!UICONTROL Description]:** texte du corps de l’annonce publicitaire. La description doit comporter entre 3 et 100 caractères.

**[!UICONTROL Ad image]:** image JPG ou PNG à inclure dans la publicité. Pour charger une image, cliquez sur (nouvelles publicités) **[!UICONTROL Upload image (PNG/JPG)]** ou **[!UICONTROL Change image]**, puis recherchez et sélectionnez un fichier sur votre appareil ou réseau.

**[!UICONTROL Preview]:** Aperçu de l’annonce publicitaire, en fonction des paramètres de l’annonce publicitaire.

## Activer ou mettre en pause une campagne, un groupe publicitaire ou une publicité [!DNL ChatGPT Ads] {#pause-activate}

1. Dans le menu principal, cliquez sur **[!UICONTROL Conversational Ads Beta]**.

1. Dans le sous-menu de gauche, cliquez sur **[!UICONTROL Campaigns]**.

1. Dans le coin supérieur droit, sélectionnez un annonceur et un compte [!DNL ChatGPT Ads].

1. Sur l’onglet **[!UICONTROL Campaigns]**, **[!UICONTROL Ad Groups]** ou **[!UICONTROL Ads]**, recherchez la ligne.

1. Dans la colonne **[!UICONTROL Active]**, effectuez l’une des opérations suivantes :

   * Pour activer un élément en pause, activez le bouton (bascule) (à droite).

   * Pour suspendre un élément actif, désactivez le bouton (à gauche).

## Archiver une campagne, un groupe publicitaire ou une publicité [!DNL ChatGPT Ads] {#archive}

L’archivage supprime définitivement la campagne, le groupe publicitaire ou l’annonce publicitaire des vues [!UICONTROL Conversational Ads].

1. Dans le menu principal, cliquez sur **[!UICONTROL Conversational Ads Beta]**.

1. Dans le sous-menu de gauche, cliquez sur **[!UICONTROL Campaigns]**.

1. Dans le coin supérieur droit, sélectionnez un annonceur et un compte [!DNL ChatGPT Ads].

1. Dans l’onglet **[!UICONTROL Campaigns]**, **[!UICONTROL Ad Groups]** ou **[!UICONTROL Ads]**, placez le curseur sur la ligne et cliquez sur **[!UICONTROL ...]>[!UICONTROL Archive]**.

## Accéder aux groupes et aux annonces publicitaires à partir des campagnes [!DNL ChatGPT Ads] {#drill-down}

* Cliquez sur une ligne de campagne pour afficher uniquement ses groupes publicitaires dans l’onglet **[!UICONTROL Ad Groups]**, ou cliquez sur une ligne de groupe publicitaire pour afficher uniquement ses publicités dans l’onglet **[!UICONTROL Ads]**.

Pour supprimer le filtre et afficher toutes les lignes de la vue, cliquez sur **X** dans le filtre au-dessus du tableau de données.

## Actualiser la campagne, le groupe publicitaire ou la liste publicitaire {#refresh}

Affichez à nouveau la liste des campagnes, des groupes d’annonces ou des annonces lorsque d’autres utilisateurs ou utilisatrices ont pu apporter des modifications ou des ajouts.

1. Dans le menu principal, cliquez sur **[!UICONTROL Conversational Ads Beta]**.

1. Dans la vue **[!UICONTROL Campaigns]**, **[!UICONTROL Ad Groups]** ou **[!UICONTROL Ads]**, cliquez sur **[!UICONTROL Refresh]** au-dessus du tableau de données.

>[!MORELIKETHIS]
>
>* [À propos [!DNL ChatGPT Ads] dans DSP](about.md)
>* [Gérer les comptes publicitaires conversationnels](account-manage.md)
>* [Créer un événement de conversion](conversion-event-create.md)
>* [Gérer les audiences personnalisées](audience-manage.md)
>* [Afficher l&#39;historique des modifications](change-history-view.md)
