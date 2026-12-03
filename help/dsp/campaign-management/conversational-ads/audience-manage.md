---
title: Gérer les audiences personnalisées pour [!DNL ChatGPT Ads]
description: Découvrez comment créer et supprimer des audiences de liste de clients pour les campagnes publicitaires ChatGPT.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5c8abd9803b9b84634160c93c29da110e232b2a0
workflow-type: tm+mt
source-wordcount: '402'
ht-degree: 0%
---
# Gérer les audiences personnalisées pour [!DNL ChatGPT Ads]

*Fonctionnalité Beta*

Créez des audiences personnalisées à partir des listes de clients pour cibler ou exclure des personnes dans vos campagnes [!DNL ChatGPT Ads]. Ces audiences appartiennent au [compte publicitaire conversationnel](account-manage.md) sélectionné et sont gérées séparément de vos audiences DSP standard.

La vue [!UICONTROL Conversational Ads Beta] > [!UICONTROL Audiences] répertorie le statut, le nombre d’utilisateurs appariés, la description et l’ID d’audience de chaque audience. Le nombre d’utilisateurs appariés s’affiche sous forme de plages, et non pas sous forme du nombre d’identifiants que vous avez chargés.

## Création d’une audience personnalisée {#audience-create}

Vous ne pouvez pas modifier une audience après l’avoir créée. Pour utiliser une autre liste de clients, créez une nouvelle audience et mettez à jour le [ciblage de campagne](campaign-manage.md#campaign-settings).

### Préparer le fichier d’audience

Utilisez un fichier CSV ou TXT non vide d’une taille maximale de 500 Mo. Les identifiants pris en charge comprennent les adresses e-mail et numéros de téléphone hachés au format RAW ou SHA-256, ainsi que les identifiants publicitaires Android (GAID) bruts.

* **CSV :** incluez des en-têtes qui identifient les données de chaque colonne. Les en-têtes pris en charge sont `email`, `phone_number`, `phone`, `email_sha256`, `phone_number_sha256` et `gaid`.

* **TXT :** incluez un identifiant par ligne. Vous sélectionnerez le type d’identifiant lorsque vous chargerez le fichier.

### Charger la liste et créer l’audience

1. Dans le menu principal, cliquez sur **[!UICONTROL Conversational Ads Beta]**.

1. Dans le sous-menu, cliquez sur **[!UICONTROL Audiences]**.

1. Dans le coin supérieur droit, sélectionnez un annonceur et un compte [!DNL ChatGPT Ads].

1. Cliquez sur **[!UICONTROL Create audience]**.

1. Saisissez un **[!UICONTROL Audience name]** et un **[!UICONTROL Description]** facultatif.

1. Pour **[!UICONTROL Audience file]**, cliquez sur **[!UICONTROL Choose file]**, puis recherchez et sélectionnez le fichier.

1. (Fichiers TXT uniquement) Select le **[!UICONTROL Identifier type]** : *E-mail*, *Téléphone*, *Android advertising ID (GAID)*, *E-mail haché (SHA-256)* ou *Téléphone haché (SHA-256)*.

1. Lisez les politiques de confidentialité liées, puis sélectionnez **[!UICONTROL I agree to these privacy policies.]**.

1. Cliquez sur **[!UICONTROL Create audience]**.

Le traitement peut prendre un certain temps. Cliquez sur **[!UICONTROL Refresh]** pour mettre à jour le statut de l’audience et le nombre d’utilisateurs appariés. Si la création prend plus de temps que d’habitude, vérifiez à nouveau la liste au bout de quelques minutes avant d’essayer de créer à nouveau l’audience.

### Utiliser une audience dans une campagne {#audience-eligibility}

Utilisez les champs [!UICONTROL Include audience] et [!UICONTROL Exclude audience] dans les [paramètres de la campagne](campaign-manage.md#campaign-settings) :

* **Inclusion :** l’audience doit être prête et comporter au moins 25 000 utilisateurs correspondants.

* **Exclusion :** l’audience doit être prête, mais il n’y a pas de nombre minimum d’utilisateurs appariés.

Les audiences qui sont toujours en cours de traitement, dont le traitement a échoué ou qui ne correspondent à aucun utilisateur ne peuvent pas être sélectionnées. Vous ne pouvez pas à la fois inclure et exclure la même audience.

## Suppression d’une audience personnalisée {#audience-delete}

La suppression d’une audience l’archive dans [!DNL OpenAI]. Vous ne pouvez pas annuler l’action.

1. Dans le menu principal, cliquez sur **[!UICONTROL Conversational Ads Beta]**.

1. Dans le sous-menu, cliquez sur **[!UICONTROL Audiences]**.

1. Dans le coin supérieur droit, sélectionnez un annonceur et un compte [!DNL ChatGPT Ads].

1. Dans la colonne **[!UICONTROL Actions]** de l’audience, cliquez sur **[!UICONTROL ...]>[!UICONTROL Delete]**.

1. Dans le message de confirmation, cliquez sur **[!UICONTROL Delete audience]**.

>[!MORELIKETHIS]
>
>* [À propos [!DNL ChatGPT Ads] dans DSP](about.md)
>* [Gérer des campagnes publicitaires conversationnelles](campaign-manage.md)
>* [Gérer les comptes publicitaires conversationnels](account-manage.md)
