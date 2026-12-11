---
title: Gérer les comptes de centre commercial
description: Découvrez comment créer et gérer des détails de compte pour les comptes du Centre commercial Google et du Centre commercial Microsoft.
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 0%
---
# Gérer les comptes de centre commercial

Search, Social et Commerce peuvent télécharger et afficher des données de produit chaque jour pour les comptes [!DNL Google Merchant Center] et [!DNL Microsoft Merchant Center] d’un annonceur. Pour travailler directement avec les données de produit dans Search, Social et Commerce, créez un enregistrement de compte correspondant contenant les informations d’identification d’accès au compte et avec l’accès activé.

Pour afficher les comptes de centre commercial, vous devez disposer de l&#39;autorisation [!UICONTROL View Products]. Pour créer, modifier ou réauthentifier des comptes, vous devez disposer de l’autorisation [!UICONTROL Edit Products].

## À propos de l&#39;onglet [!UICONTROL Accounts] {#account-view-about}

Dans [!UICONTROL Library] > [!UICONTROL Products], l’onglet [!UICONTROL Accounts] répertorie les comptes de votre centre commercial. Dans cet onglet, vous pouvez créer et modifier les détails du compte. L’onglet [!UICONTROL Products] répertorie les données de produit.

### Actions disponibles

* [Créer des détails de compte marchand](#create-merchant-account)

* [Modifier les détails du compte marchand](#edit-merchant-account)

* [Réauthentifier un compte marchand](#reauthenticate)

* [Activer ou désactiver l’accès à un compte marchand](#enable-disable-merchant-account)

## Créer des détails de compte marchand {#create-merchant-account}

Pour récupérer les données de produit d’un compte marchand, créez un enregistrement de compte correspondant et activez l’accès au compte.

>[!NOTE]
>
>Pour créer un compte réel sur le réseau marchand, rendez-vous sur le site web du réseau.

1. Dans le menu principal, cliquez sur **[!UICONTROL Library]>[!UICONTROL Products]**, puis sur l’onglet **[!UICONTROL Accounts]**.

1. Cliquez sur **[!UICONTROL Create Account]** ou **[!UICONTROL +]**.

   Le bouton affiché dépend de la largeur de votre navigateur.

1. Select **[!UICONTROL Google Merchant Center]** ou **[!UICONTROL Bing Merchant Center]** (pour [!DNL Microsoft Merchant Center]), puis cliquez sur **[!UICONTROL Next]**.

1. Dans l’onglet [!UICONTROL Authenticate], connectez-vous dans la fenêtre contextuelle à l’aide des informations d’identification de l’annonceur et accordez l’accès au compte demandé.

   L’écran de configuration se met automatiquement à jour et affiche [!UICONTROL Authentication Successful] lorsque l’authentification réussit. Si vous devez rouvrir la fenêtre de connexion, cliquez sur **[!UICONTROL Open login again]**. Si votre navigateur bloque la fenêtre, modifiez ses paramètres pour autoriser des fenêtres contextuelles pour le site.

1. Cliquez sur **[!UICONTROL Next]**.

1. Dans l’onglet [!UICONTROL Create Account], spécifiez les [paramètres du compte marchand](#merchant-account-settings), y compris le nom du compte et l’ID du magasin. Laissez **[!UICONTROL EF Account Type]** défini sur **[!UICONTROL Enabled]** pour récupérer les données du produit.

1. Cliquez sur **[!UICONTROL Save]**.

   Les données de produit sont disponibles après la synchronisation quotidienne suivante.

## Modifier les détails du compte marchand {#edit-merchant-account}

Pour modifier le nom du compte, activer ou désactiver l’accès ou actualiser la connexion, modifiez les détails du compte. Vous ne pouvez modifier qu&#39;un seul compte marchand à la fois.

>[!NOTE]
>
>Pour modifier un compte réel sur le réseau marchand, accédez au site Web du réseau.

1. Dans le menu principal, cliquez sur **[!UICONTROL Library]>[!UICONTROL Products]**, puis sur l’onglet **[!UICONTROL Accounts]**.

1. Select du compte de l’une des manières suivantes :

   * Select la case à cocher en regard du nom du compte, puis cliquez sur **[!UICONTROL Edit]** dans la barre d’outils des actions en bloc.

   * Placez le curseur sur le nom du compte, cliquez sur **[!UICONTROL ...]**, puis sur **[!UICONTROL Edit]**.

1. Dans l’onglet [!UICONTROL Account Details], modifiez les [paramètres du compte marchand](#merchant-account-settings).

   Vous ne pouvez pas modifier la source du produit, l’ID de magasin ou le fuseau horaire d’un compte existant.

1. Cliquez sur **[!UICONTROL Save]**.

## Réauthentifier un compte marchand {#reauthenticate}

Pour actualiser la connexion ou mettre à jour les autorisations, réauthentifiez le compte.

1. [Ouvrez les paramètres du compte marchand pour les modifier](#edit-merchant-account).

1. Dans [!UICONTROL Account Authentication] sur l&#39;onglet [!UICONTROL Account Details], cliquez sur **[!UICONTROL Re authenticate]**.

1. Connectez-vous dans la fenêtre contextuelle et accordez l’accès au compte demandé.

   Lorsque l’authentification réussit, les nouvelles informations d’identification sont enregistrées.

1. Si vous avez également modifié le nom du compte ou le statut activé, cliquez sur **[!UICONTROL Save]** pour enregistrer ces modifications.

## Activer ou désactiver l’accès à un compte marchand {#enable-disable-merchant-account}

Lorsque vous désactivez un compte commercial, Search, Social et Commerce ne se connecte pas au compte et ne récupère donc pas les données de produit mises à jour. Les données collectées lors de l’activation du compte sont toujours stockées, et les annonces existantes créées à l’aide des données de produit ne sont pas mises à jour, mises en pause ou supprimées conformément au modèle de flux et aux paramètres des données de flux. Vous pouvez ensuite activer le compte pour reprendre la récupération des données de produit.

1. [Ouvrez les paramètres du compte marchand pour les modifier](#edit-merchant-account).

1. Dans [!UICONTROL Account Synchronization and Management] sur l’onglet [!UICONTROL Account Details], activez ou désactivez **[!UICONTROL Account Enabled]**.

1. Cliquez sur **[!UICONTROL Save]**.

## Paramètres du compte marchand {#merchant-account-settings}

### Onglet [!UICONTROL Create Account]

*Nouveaux comptes uniquement*

**[!UICONTROL Account Name]:** (obligatoire) nom affiché pour le compte dans Search, Social et Commerce.

**[!UICONTROL Store ID]:** (obligatoire) ID du compte ou du magasin du centre commercial.

**[!UICONTROL EF Account Type]:** Si Search, Social et Commerce accèdent au compte :

* *[!UICONTROL Enabled]* (valeur par défaut) : Search, Social et Commerce peuvent se connecter au compte pour récupérer des données de produit.

* *[!UICONTROL Disabled]:* Search, Social et Commerce ne se connecte pas au compte et ne récupère pas les données de produit mises à jour.

**[!UICONTROL Time Zone]:** Fuseau horaire du compte. Le fuseau horaire de l’annonceur est sélectionné par défaut lorsqu’un fuseau horaire correspondant est disponible. Vous ne pouvez pas modifier la valeur d’un compte existant.

### Onglet [!UICONTROL Account Details]

*Comptes existants uniquement*

**[!UICONTROL Account Name]:** nom affiché pour le compte dans Search, Social et Commerce.

**[!UICONTROL Store ID]:** (Lecture seule) ID du compte ou du magasin du centre commercial.

**[!UICONTROL Time Zone]:** (Lecture seule) Fuseau horaire du compte.

**[!UICONTROL Account Enabled]:** si Search, Social et Commerce accèdent au compte pour récupérer les données du produit.

**[!UICONTROL Re authenticate]:** Utilisez pour actualiser la connexion ou mettre à jour les autorisations.

>[!MORELIKETHIS]
>
>* [À propos des comptes de réseau publicitaire](/help/search-social-commerce/manage/accounts/ad-network-account-about.md)
>* [Implémenter [!DNL Google Ads] des campagnes d’achat](/help/search-social-commerce/manage/special-workflows/google-shopping-campaigns.md)
>* [Implémenter [!DNL Microsoft Advertising] des campagnes d’achat](/help/search-social-commerce/manage/special-workflows/microsoft-shopping-campaigns.md)
