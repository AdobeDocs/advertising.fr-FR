---
title: Gestion des audiences
description: Découvrez la bibliothèque d’audiences et comment gérer les audiences prises en charge pour [!DNL Google Ads], [!DNL Microsoft Advertising] et [!DNL ChatGPT Ads].
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 939c2d3f0d6f9230313d7f68423a05bb39512c08
workflow-type: tm+mt
source-wordcount: '2151'
ht-degree: 0%
---
# Gestion des audiences

Comptes *[!DNL Google Ads], [!DNL Microsoft Advertising] et [!DNL ChatGPT Ads] uniquement*

Une audience est un groupe d’utilisateurs que vous pouvez utiliser comme [cible](audience-targets-manage.md) ou [exclusion](audience-exclusions.md) pour les campagnes et groupes publicitaires pris en charge sur le même réseau publicitaire. Le réseau publicitaire détermine la taille que doit avoir une audience pour pouvoir être ciblée.

Pour [!DNL ChatGPT Ads], sélectionnez les audiences à inclure ou à exclure dans les [paramètres de la campagne](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md), plutôt que dans les vues [!UICONTROL Targets] et [!UICONTROL Exclusions].

## À propos de la vue [!UICONTROL Library] {#audience-view-about}

La vue [!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Library] répertorie les audiences de l’annonceur sélectionné.

### Audiences par réseau

Utilisez le menu **[!UICONTROL Network]** pour choisir les audiences à afficher :

* **[!UICONTROL All Other Network]:** [!DNL Google Ads] et [!DNL Microsoft Advertising] audiences, y compris :

  * **[!DNL Google Ads]:** audiences basées sur les données client, sur le marché et audiences similaires.

  * **[!DNL Microsoft Advertising]:** remarketing, remarketing dynamique, personnalisé, correspondance client, sur le marché et audiences similaires.

* **[!UICONTROL ChatGPT Ads]:** audiences de liste de clients appartenant à des comptes [!DNL ChatGPT Ads] individuels.

### Autorisations requises

* **[!UICONTROL View Audiences]:** affichage des données d’audience.

* **[!UICONTROL Edit Audience Library]:** Créez et modifiez les audiences prises en charge, sélectionnez des lignes et supprimez les audiences prises en charge.

### Actions disponibles

* [Créer une  [!DNL ChatGPT Ads]  audience personnalisée à partir d’une liste de clients](#audience-chatgpt-create)

* [Créer une audience de correspondance de clients à partir d’une liste de données client](#audience-customer-list-create)

* [Créer une  [!DNL Google Ads]  audience à partir de  [!DNL Adobe]  audiences](#audience-adobe-create)

* [Création d’une audience de remarketing dynamique Microsoft Advertising](#audience-dynamic-create)

* [Mettre à jour une audience de correspondance de clients à l’aide d’une liste de données client](#audience-customer-list-edit)

* [Modifier une audience de remarketing dynamique](#audience-dynamic-edit)

* [Supprimer une audience de remarketing dynamique](#audience-delete)

* [Copier toutes les données des lignes sélectionnées dans le presse-papiers](#copy-to-clipboard)

## Sources de données d’audience {#audience-data-sources}

Vous pouvez utiliser des audiences basées sur les sources de données suivantes :

* **Segments d’audience Adobe :** les annonceurs disposant de comptes Adobe Audience Manager ou Adobe Analytics inscrits peuvent utiliser [!DNL Google Ads] audiences de correspondance client en fonction de leurs segments [!DNL Adobe] existants.

  * Pour les annonceurs disposant de comptes [!DNL Analytics] qui ne disposent pas également d’Audience Manager, les audiences utilisent les ID utilisateur de [!DNL Analytics] segments partagés avec Adobe CX Enterprise.

  * Pour les annonceurs disposant de comptes Audience Manager, les audiences utilisent des identifiants d’utilisateurs provenant de segments Audience Manager qui ont pour destination Search, Social et Commerce. Il peut s’agir de [!DNL Analytics] segments publiés sur Adobe CX Enterprise et de segments créés à l’aide de la bibliothèque d’audiences Adobe CX Enterprise.

  Le compte [!DNL Google Ads] doit être [éligible à la correspondance client](https://support.google.com/adspolicy/answer/6299717) et avoir choisi [les segments d’ID utilisateur](https://support.google.com/google-ads/answer/9199250). Le compte de l’annonceur dans Search, Social et Commerce doit également être configuré pour permettre la création d’audiences de correspondance client. Contactez l’équipe chargée de votre compte Adobe pour activer la fonctionnalité.

  Les données de segment [!DNL Adobe] et les fichiers de synchronisation des cookies pour les audiences basées sur les données client sont synchronisés sur [!DNL Google Ads] quotidiennement.

* **Listes de diffusion par e-mail Adobe Campaign :** L’équipe de votre compte Adobe peut vous aider à configurer un workflow pour créer et mettre à jour une audience de correspondance client [!DNL Google Ads] à partir d’une liste de diffusion par e-mail dans [!DNL Campaign]. Le workflow est configuré dans [!DNL Campaign], et non dans la bibliothèque d’audiences. Voir « [Création d’une audience de correspondance client à partir d’une liste de diffusion Adobe Campaign](/help/search-social-commerce/legacy-ui/campaign-management/campaigns/google-audience-from-campaign-email-list.md) ».

* **Listes de données client :** les annonceurs disposant de comptes [!DNL Google Ads] ou [!DNL Microsoft Advertising] éligibles peuvent utiliser les audiences de correspondance client en fonction de fichiers CSV contenant les identifiants principaux de leurs systèmes de gestion de la relation client (GRC). [!DNL ChatGPT Ads] comptes prennent en charge [les audiences personnalisées créées à partir de listes de clients CSV ou TXT](#audience-chatgpt-create).

* **Listes de remarketing dynamique :** les annonceurs disposant de [!DNL Microsoft Advertising] comptes peuvent utiliser les audiences en fonction des utilisateurs qui ont récemment interagi avec leurs produits, tels que les visiteurs de produits ou les acheteurs précédents. Ces audiences nécessitent la balise de conversion JavaScript et de suivi d’audience du réseau publicitaire sur les pages web appropriées.

  Les audiences de remarketing dynamique peuvent être utilisées avec des campagnes d’achat sur les réseaux de recherche et d’audience pour recibler les utilisateurs avec des annonces de produit, et avec des campagnes de recherche pour recibler les utilisateurs avec des annonces textuelles et des annonces de recherche dynamique.

  >[!NOTE]
  >
  >Les modificateurs d’offres pour les cibles d’audience de remarketing dynamique ne sont pas optimisés dans les portfolios avec le paramètre [!UICONTROL Auto-optimize Bid Adjustment Values].

>[!NOTE]
>
>Pour les audiences [!DNL Google Ads] et [!DNL Microsoft Advertising], Search, Social et Commerce ne stocke pas les données client que vous chargez ni les données client de [!DNL Adobe] segments utilisés pour créer ou modifier une audience.

## Créer une audience personnalisée [!DNL ChatGPT Ads] à partir d’une liste de clients {#audience-chatgpt-create}

*Les publicités dans [!DNL ChatGPT] sont une fonctionnalité pilote de[!DNL OpenAI]*

Créez une audience personnalisée à partir d&#39;une liste de clients pour cibler ou exclure des personnes de vos campagnes [!DNL ChatGPT Ads]. La création d&#39;une audience nécessite l&#39;autorisation [!UICONTROL Edit Audience Library].

Vous ne pouvez pas modifier une audience [!DNL ChatGPT Ads] après l’avoir créée. Pour utiliser une autre liste de clients, créez une nouvelle audience et mettez à jour les [paramètres de la campagne](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md).

### Préparer le fichier d’audience

Utilisez un fichier CSV ou TXT d’une taille maximale de 500 Mo. Les identifiants pris en charge comprennent les adresses e-mail et numéros de téléphone hachés au format RAW ou SHA-256, ainsi que les identifiants publicitaires Android (GAID) bruts.

* **CSV :** incluez des en-têtes qui identifient les données de chaque colonne. Les en-têtes pris en charge sont `email`, `phone_number`, `phone`, `email_sha256`, `phone_number_sha256` et `gaid`.

* **TXT :** incluez un identifiant par ligne, sans ligne d’en-tête. Vous sélectionnerez le type d’identifiant lorsque vous chargerez le fichier.

### Charger la liste et créer l’audience

1. Dans le menu principal, cliquez sur **[!UICONTROL Targeting]>[!UICONTROL Audiences]**, puis sur l’onglet **[!UICONTROL Library]**.

1. Select **[!UICONTROL ChatGPT Ads]** à partir du menu **[!UICONTROL Network]**.

1. Cliquez sur **[!UICONTROL Create Audience]**.

1. Dans **[!UICONTROL Basic Settings]**, sélectionnez [!DNL ChatGPT Ads] et le compte.

1. Dans **[!UICONTROL Audience Details]**, saisissez un **[!UICONTROL Audience Name]** et un **[!UICONTROL Description]** facultatif.

1. Lisez les politiques de confidentialité [!DNL Adobe] et [!DNL ChatGPT] liées, puis cochez la case pour indiquer que vous acceptez leurs conditions.

1. Pour **[!UICONTROL Audience file]**, sélectionnez le fichier sur votre appareil ou réseau.

1. (Fichiers TXT uniquement) Select le **[!UICONTROL Identifier type]** : *[!UICONTROL Email]*, *[!UICONTROL Phone]*, *[!UICONTROL Android advertising ID (GAID)]*, *[!UICONTROL Hashed Email (SHA-256)]* ou *[!UICONTROL Hashed Phone (SHA-256)]*.

1. Cliquez sur **[!UICONTROL Upload File]** et attendez la fin du chargement.

1. Cliquez sur **[!UICONTROL Review and Save]**.

1. Vérifiez les paramètres. Pour modifier un paramètre, cliquez sur **[!UICONTROL Edit]** dans la section appropriée.

1. Cliquez sur **[!UICONTROL Create]**.

Le traitement peut prendre un certain temps. Dans la vue [!UICONTROL Library], cliquez sur **[!UICONTROL Refresh]** pour mettre à jour les données d’audience.

Après le traitement, sélectionnez l’audience dans **[!UICONTROL Include audience]** ou **[!UICONTROL Exclude audience]** dans les [paramètres de la campagne](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md). L’audience doit appartenir au même compte que la campagne et remplir les conditions d’éligibilité pour l’inclusion ou l’exclusion.

## Créer une audience de correspondance de clients à partir d’une liste de données client {#audience-customer-list-create}

*[!DNL Google Ads]et [!DNL Microsoft Advertising] comptes éligibles à la correspondance client uniquement*

Pour [!DNL Microsoft Advertising], le fichier peut inclure des adresses e-mail. Pour [!DNL Google Ads], le fichier peut inclure des adresses e-mail, des adresses postales, des numéros de téléphone, des ID utilisateur ou des ID d’appareil mobile.

1. Préparez un fichier CSV d’une taille maximale de 10 Mo avec les données client au format requis.

   Les prénoms, noms, adresses e-mail et numéros de téléphone doivent être hachés à l’aide de SHA-256. Respectez les exigences de formatage du réseau publicitaire pour le type d’identifiant sélectionné. Consultez les [instructions de formatage de Google Ads](https://support.google.com/google-ads/answer/7476159) ou les [instructions de Microsoft Advertising pour la préparation des listes de correspondance client](https://help.ads.microsoft.com/#apex/ads/en/56921).

1. Dans le menu principal, cliquez sur **[!UICONTROL Targeting]>[!UICONTROL Audiences]**, puis sur l’onglet **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** à partir du menu **[!UICONTROL Network]**.

1. Cliquez sur **[!UICONTROL Create Audience]**.

1. Dans **[!UICONTROL Basic Settings]**, sélectionnez le réseau et le compte publicitaires.

1. Dans **[!UICONTROL Data Source]**, sélectionnez l’option liste des clients .

1. Saisissez le **[!UICONTROL Audience Name]** et sélectionnez le **[!UICONTROL Data Upload Type]** :

   * ([!DNL Microsoft Advertising]) **[!UICONTROL Emails]**.

   * ([!DNL Google Ads]) **[!UICONTROL Emails, Phones, and/or Mailing Addresses]**, **[!UICONTROL User IDs]** ou **[!UICONTROL Mobile Device IDs]**.

     Utilisez les listes d’ID utilisateur uniquement lorsque le compte [!DNL Google Ads] est éligible et a accepté les segments d’ID utilisateur.

1. (Listes d’ID d’appareil mobile uniquement) Select le **[!UICONTROL OS Type]** et saisissez le **[!UICONTROL App ID]**.

   Pour une application Android, utilisez son nom de package dans [!DNL Google Play], par exemple `com.example.game` de `https://play.google.com/store/apps/details?id=com.example.game`. Pour une application iOS, utilisez son ID d’application à partir de [!DNL App Store], par exemple `id284882215`. Votre équipe de développement peut fournir l’identifiant.

1. Dans **[!UICONTROL Select File]**, sélectionnez le fichier CSV sur votre appareil ou réseau.

1. Select la case à cocher pour indiquer que vous êtes d&#39;accord avec les politiques de confidentialité du réseau [!DNL Adobe] et ad.

1. ([!DNL Google Ads]; facultatif) Si vous faites des affaires dans l’Espace économique européen (EEE) ou au Royaume-Uni (UK) et que vous avez collecté tous les consentements utilisateur requis, cochez la case consentement pour envoyer le statut de consentement en tant que **[!UICONTROL GRANTED]** pour la publicité et la personnalisation des annonces.

   Si vous ne cochez pas cette case, le statut de consentement est envoyé en tant que **[!UICONTROL UNSPECIFIED]**. [!DNL Google Ads] ignore les données des utilisateurs de l’EEE et du Royaume-Uni avec un statut de consentement non spécifié, ce qui peut entraîner des incohérences de données et des problèmes de performances.

1. Cliquez sur **[!UICONTROL Upload File]** et attendez la fin du chargement.

1. Configurez les paramètres d’audience restants, y compris **[!UICONTROL Membership Days]** le cas échéant.

   Les jours d’abonnement spécifient la durée pendant laquelle les utilisateurs<!-- cookies --> restent dans l’audience. Respectez les limites affichées dans le formulaire pour le compte et le type d’audience sélectionnés.

1. Cliquez sur **[!UICONTROL Review and Save]**.

1. Vérifiez les paramètres. Pour modifier un paramètre, cliquez sur **[!UICONTROL Edit]** dans la section appropriée.

1. Cliquez sur **[!UICONTROL Create]**.

Le réseau publicitaire peut prendre jusqu’à 24 heures pour traiter le fichier. Consultez la [documentation Google Ads sur la correspondance des clients et ses limites](https://support.google.com/displayvideo/answer/9539301).

## Créer [!DNL Google Ads] audiences de correspondance client à partir de [!DNL Adobe] audiences {#audience-adobe-create}

*Annonceurs avec une intégration Adobe Advertising-Adobe Audience Manager ou Adobe Advertising-Adobe Analytics uniquement*

Une audience [!DNL Google Ads] distincte est créée pour chaque segment [!DNL Adobe] sélectionné. Chaque nouvelle audience porte le même nom que l’audience [!DNL Adobe] d’origine. Vous ne pouvez pas modifier ces audiences dans la bibliothèque.

1. Remplissez les conditions préalables suivantes :

   1. Demandez à un administrateur ou à un gestionnaire de compte [!DNL Adobe] d’activer les audiences de correspondance client pour l’annonceur.

   1. Implémentez [Adobe Experience Platform Identity Service](https://experienceleague.adobe.com/docs/id-service/using/home.html?lang=fr){target="_blank"} version 2.0 ou ultérieure.

   1. Déployez la balise suivante aussi haut que possible sur les pages web de l’annonceur à partir desquelles l’audience doit être suivie :

      `<script src="//pixel.everesttech.net/rlsa/<Advertising_Cloud_UserID>" type="text/javascript"> </script>`

      Remplacez `Advertising_Cloud_UserID` par l’ID d’utilisateur numérique unique de l’annonceur.

   1. Demandez à un utilisateur autorisé [de configurer la synchronisation avec le compte d’organisation de l’annonceur dans Adobe CX Enterprise](/help/search-social-commerce/legacy-ui/admin/sync-adobe-audiences.md).

1. Dans le menu principal, cliquez sur **[!UICONTROL Targeting]>[!UICONTROL Audiences]**, puis sur l’onglet **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** dans le menu **[!UICONTROL Network]**, puis cliquez sur **[!UICONTROL Create Audience]**.

1. Dans **[!UICONTROL Basic Settings]**, sélectionnez [!DNL Google Ads] et le compte.

1. Dans **[!UICONTROL Data Source]**, sélectionnez l’option Audience [!DNL Adobe].

   Si le formulaire vous invite à contacter votre gestionnaire de compte Adobe, la fonction n’est pas activée pour l’annonceur. Vous ne pouvez pas continuer tant qu’il n’est pas activé.

1. Dans **[!UICONTROL Adobe Audience]**, sélectionnez un ou plusieurs segments disponibles. Vous pouvez effectuer une recherche dans la liste.

1. Select l’option d’identifiant utilisateur de liste de clients disponible dans **[!UICONTROL Audience Type]**.

1. Select la case à cocher pour indiquer que vous êtes d&#39;accord avec les politiques de confidentialité du réseau [!DNL Adobe] et ad.

1. Configurez les paramètres d’audience restants, y compris **[!UICONTROL Membership Days]** le cas échéant.

   Respectez les limites affichées dans le formulaire pour le compte et le type d’audience sélectionnés.

1. Cliquez sur **[!UICONTROL Review and Save]**, vérifiez les paramètres, puis cliquez sur **[!UICONTROL Create]**.

Search, Social et Commerce renvoie automatiquement une URL de suivi [!DNL Google] à chaque segment source afin que [!DNL Google] puisse suivre l’audience. Le traitement de l&#39;audience par [!DNL Google] peut prendre jusqu&#39;à 24 heures.

>[!TIP]
>
>Pour la segmentation en temps réel, utilisez des audiences créées par Audience Manager. Les segments [!DNL Analytics] synchronisés avec Adobe CX Enterprise peuvent avoir des populations plus petites, car ils sont synchronisés tous les jours. Les utilisateurs qualifiés pour un segment peuvent ne pas être inclus avant le lendemain.

## Création d’une audience de remarketing dynamique Microsoft Advertising {#audience-dynamic-create}

Vous pouvez créer plusieurs audiences de remarketing dynamique à l’aide de la même balise de suivi.

1. Implémentez la balise [Microsoft Advertising universal event tracking (UET) avec l’ID de produit et les paramètres de type de page requis](https://help.ads.microsoft.com/#apex/ads/en/56910/1/#exp85) sur les pages web appropriées. Identifiez le nom de la balise.

1. Dans le menu principal, cliquez sur **[!UICONTROL Targeting]>[!UICONTROL Audiences]**, puis sur l’onglet **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** dans le menu **[!UICONTROL Network]**, puis cliquez sur **[!UICONTROL Create Audience]**.

1. Dans **[!UICONTROL Basic Settings]**, sélectionnez [!DNL Microsoft Advertising] et le compte.

1. Dans **[!UICONTROL Data Source]**, sélectionnez l’option Liste de remarketing dynamique .

1. Saisissez **[!UICONTROL Audience Name]**.

1. Dans **[!UICONTROL Tag Name]**, sélectionnez la balise UET sur les pages web dont les utilisateurs composent l’audience.

1. Dans **[!UICONTROL Whom to add to your audience]**, sélectionnez **[!UICONTROL General Visitors]**, **[!UICONTROL Product Searchers]**, **[!UICONTROL Product Viewers]**, **[!UICONTROL Past Buyers]** ou **[!UICONTROL Shopping Cart Abandoners]**.

1. Configurez les paramètres d’audience restants, y compris **[!UICONTROL Membership Days]** le cas échéant. Respectez les limites affichées dans le formulaire.

1. Cliquez sur **[!UICONTROL Review and Save]**, vérifiez les paramètres, puis cliquez sur **[!UICONTROL Create]**.

Les audiences de remarketing dynamique sont éligibles au ciblage une fois qu’elles incluent au moins 300 utilisateurs.

## Mettre à jour une audience de correspondance de clients à l’aide d’une liste de données client {#audience-customer-list-edit}

Comptes *[!DNL Google Ads]et [!DNL Microsoft Advertising] uniquement*

Vous pouvez mettre à jour les audiences de correspondance client créées à partir des fichiers de données, mais pas [!DNL Google Ads] audiences créées à partir de [!DNL Adobe] audiences. Vous pouvez ajouter ou supprimer des membres, ou remplacer tous les membres existants. Vous ne pouvez pas modifier plusieurs audiences de bibliothèque à la fois ni modifier les **[!UICONTROL Audience Name]**, **[!UICONTROL Data Source]** ou **[!UICONTROL Data Upload Type]**.

1. Préparez un fichier CSV d’une taille maximale de 10 Mo au format requis, en utilisant le même type de données que la liste d’origine.

   Les prénoms, noms, adresses e-mail et numéros de téléphone doivent être hachés à l’aide de SHA-256. Respectez les exigences de formatage du réseau publicitaire pour le type d’identifiant sélectionné. Consultez les [instructions de formatage de Google Ads](https://support.google.com/google-ads/answer/7476159) ou les [instructions de Microsoft Advertising pour la préparation des listes de correspondance client](https://help.ads.microsoft.com/#apex/ads/en/56921).

1. Dans le menu principal, cliquez sur **[!UICONTROL Targeting]>[!UICONTROL Audiences]**, puis sur l’onglet **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** à partir du menu **[!UICONTROL Network]**.

1. Select la case à cocher en regard d’une audience, puis cliquez sur **[!UICONTROL Edit]** dans la barre d’outils d’actions en bloc.

1. (Listes d’ID d’appareil mobile uniquement) Select la **[!UICONTROL OS Type]** et saisissez à nouveau le **[!UICONTROL App ID]**, en utilisant la même application et le même système d’exploitation que la liste d’origine.

1. Dans **[!UICONTROL Select Action]**, sélectionnez :

   * **[!UICONTROL Add]:** ajoutez les membres du fichier chargé qui ne sont pas déjà dans l’audience.

   * **[!UICONTROL Delete]:** Supprimez les membres du fichier chargé de l’audience.

   * **[!UICONTROL Replace]:** Remplacez tous les membres de l’audience existants par les données chargées.

1. Dans **[!UICONTROL Select File]**, sélectionnez le fichier CSV, acceptez les politiques de confidentialité et configurez le paramètre de consentement applicable.

   Un nouveau chargement de fichier et l’acceptation des politiques de confidentialité sont requis chaque fois que vous mettez à jour l’audience.

1. Cliquez sur **[!UICONTROL Upload File]** et attendez la fin du chargement.

1. Cliquez sur **[!UICONTROL Review and Save]**, vérifiez les paramètres, puis cliquez sur **[!UICONTROL Update]**.

Le réseau publicitaire peut prendre un certain temps pour traiter les mises à jour de l’audience.

## Modifier une audience de remarketing dynamique {#audience-dynamic-edit}

Vous pouvez modifier le nom, la balise UET et le type de visiteur d’une audience de remarketing dynamique [!DNL Microsoft Advertising]. Vous ne pouvez pas modifier plusieurs audiences de bibliothèque à la fois.

1. Dans le menu principal, cliquez sur **[!UICONTROL Targeting]>[!UICONTROL Audiences]**, puis sur l’onglet **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** à partir du menu **[!UICONTROL Network]**.

1. Select la case à cocher en regard d’une audience de remarketing dynamique, puis cliquez sur **[!UICONTROL Edit]** dans la barre d’outils actions en bloc.

1. Modifier **[!UICONTROL Audience Name]**, **[!UICONTROL Tag Name]** ou **[!UICONTROL Whom to add to your audience]**.

1. Configurez tout autre paramètre modifiable dans le formulaire.

1. Cliquez sur **[!UICONTROL Review and Save]**, vérifiez les paramètres, puis cliquez sur **[!UICONTROL Update]**.

## Supprimer une audience de remarketing dynamique {#audience-delete}

Vous pouvez supprimer [!DNL Microsoft Advertising] audiences de remarketing dynamique une par une. Vous ne pouvez pas supprimer d’autres types d’audience [!DNL Google Ads] ou [!DNL Microsoft Advertising] de la bibliothèque.

1. Dans le menu principal, cliquez sur **[!UICONTROL Targeting]>[!UICONTROL Audiences]**, puis sur l’onglet **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** à partir du menu **[!UICONTROL Network]**.

1. Select la case à cocher en regard d’une audience de remarketing dynamique.

1. Dans la barre d’outils des actions en bloc, cliquez sur **[!UICONTROL Delete]**.

1. Dans le message de confirmation, cliquez sur **[!UICONTROL Confirm]**.

## Copier toutes les données des lignes sélectionnées dans le presse-papiers {#copy-to-clipboard}

Copiez les informations visibles dans les lignes sélectionnées, en fonction des filtres appliqués et des colonnes visibles dans la vue. Les informations sont enregistrées en tant que valeurs séparées par des tabulations (TSV).

1. Select la case à cocher en regard de chaque ligne dont vous souhaitez copier les données.

1. Dans la barre d’outils des actions en bloc, cliquez sur **[!UICONTROL Copy]**.

>[!MORELIKETHIS]
>
>* [Gérer les cibles d&#39;audience pour [!DNL Google Ads] et [!DNL Microsoft Advertising]](audience-targets-manage.md)
>* [Gérer les exclusions d’audience pour [!DNL Google Ads] et [!DNL Microsoft Advertising]](audience-exclusions.md)
