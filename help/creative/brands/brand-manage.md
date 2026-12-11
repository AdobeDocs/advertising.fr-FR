---
title: Gestion des profils de marque dans Advertising Creative
description: Découvrez comment créer, modifier, dupliquer et supprimer des profils de marque dans Adobe Advertising Creative.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d0d9f2ed-c163-44e1-97a1-4ace121416b8
    internal-label: Creative
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: a6ab21a588f5b069ea0783dee711f52d906a46f9
workflow-type: tm+mt
source-wordcount: '1085'
ht-degree: 0%
---
# Gérer les profils de marque dans [!DNL Advertising Creative]

*Fonctionnalité Beta*

Un profil de marque stocke l&#39;identité visuelle et de messagerie de votre marque, y compris votre logo, votre palette de couleurs, vos directives vocales, les normes d&#39;image et les directives de copie spécifiques à un canal, de sorte que l&#39;agent d&#39;IA de [!DNL Creative] puisse générer du contenu publicitaire qui respecte vos directives de marque.

Lorsque vous créez des annonces dans [!UICONTROL Creative Studio], l’agent AI utilise les informations de profil de marque pour ancrer la génération de contenu dans votre marque spécifique. Les recommandations de titres, d’appels à l’action, d’images de fond et de couleurs reflètent le style et le ton de votre marque sans que vous ayez à redécrire votre marque à chaque session de création publicitaire.

## La vue [!UICONTROL Brands]

La vue [!UICONTROL Brands] liste tous les profils de marque associés à votre compte [!DNL Creative]. Chaque carte de profil affiche le nom de la marque, le logo et la date de la dernière modification du profil.

### Actions disponibles

Les actions suivantes sont disponibles pour certains rôles utilisateur.

* [Création d’un profil de marque](#create-a-brand-profile)

* Pour chaque profil de marque :

  * [Modification d’un profil de marque](#edit-a-brand-profile)

  * [Dupliquer un profil de marque](#duplicate-a-brand-profile)

  * [Modification de l’image de miniature d’un profil de marque](#change-thumbnail-brand-profile)

  * [Suppression d’un profil de marque](#delete-a-brand-profile)

## Création d’un profil de marque {#create-a-brand-profile}

*Utilisateurs administrateurs uniquement*

1. Dans le menu principal, cliquez sur **[!UICONTROL Creative]** > **[!UICONTROL Brands]**.

1. Cliquez sur **[!UICONTROL + Add brand]**.

1. Select l’annonceur applicable, saisissez un **[!UICONTROL Brand name]** unique, puis cliquez sur **[!UICONTROL Add brand]**.

   La page des détails de la marque s’ouvre avec l’onglet **[!UICONTROL Overview]** actif.

1. (Facultatif) Saisissez les [paramètres du profil de marque](#brand-profile-settings) sur chaque onglet.

1. Cliquez sur **[!UICONTROL Save]**.

## Modification d’un profil de marque {#edit-a-brand-profile}

*Utilisateurs administrateurs uniquement*

1. Dans le menu principal, cliquez sur **[!UICONTROL Brands]**.

1. Cliquez sur le profil de marque à modifier.

1. Mettez à jour les [paramètres du profil de marque](#brand-profile-settings) sur n’importe quel onglet.

1. Cliquez sur **[!UICONTROL Save]**.

## Dupliquer un profil de marque {#duplicate-a-brand-profile}

*Utilisateurs administrateurs uniquement*

La duplication d’un profil de marque crée un profil avec les mêmes paramètres que vous pouvez modifier si nécessaire.

1. Dans le menu principal, cliquez sur **[!UICONTROL Brands]**.

1. Sur la carte de marque, cliquez sur **[!UICONTROL ...]** > **[!UICONTROL Duplicate]**.

1. Dans le message de confirmation, cliquez sur **[!UICONTROL Duplicate brand]**.

1. (Facultatif) Modifiez les paramètres du profil, puis cliquez sur **[!UICONTROL Save]**.

## Modification de l’image de miniature d’un profil de marque {#change-thumbnail-brand-profile}

*Utilisateurs administrateurs uniquement*

1. Dans le menu principal, cliquez sur **[!UICONTROL Brands]**.

1. Sur la carte de marque, cliquez sur **[!UICONTROL ...]** > **[!UICONTROL Change thumbnail]**.

1. Recherchez et spécifiez l’image miniature sur votre appareil ou réseau.

## Suppression d’un profil de marque {#delete-a-brand-profile}

*Utilisateurs administrateurs uniquement*

>[!NOTE]
>
>La suppression d&#39;un profil de marque n&#39;affecte pas les sessions [!UICONTROL Creative Studio] existantes qui ont déjà utilisé le profil.

Vous pouvez supprimer un profil de marque de la liste des marques ou de la page des détails de la marque.

**De la liste des marques :**

1. Dans le menu principal, cliquez sur **[!UICONTROL Brands]**.

1. Sur la carte de marque, cliquez sur **[!UICONTROL ...]** > **[!UICONTROL Delete]**.

1. Dans le message de confirmation, cliquez sur **[!UICONTROL Delete]**.

**À partir de la page des détails de la marque :**

1. Dans le menu principal, cliquez sur **[!UICONTROL Brands]**.

1. Cliquez sur le profil de marque à supprimer.

1. Cliquez sur **[!UICONTROL Brand actions]** et sélectionnez **[!UICONTROL Delete]**.

1. Dans le message de confirmation, cliquez sur **[!UICONTROL Delete]**.

## Paramètres du profil de marque {#brand-profile-settings}

La page des détails de la marque est organisée dans les onglets suivants.

### [!UICONTROL Overview]

Affiche le nom de marque. Pour ajouter une description, cliquez sur **[!UICONTROL When to use this brand]**, saisissez le texte de description, puis cliquez sur **[!UICONTROL Save]**. La description est enregistrée immédiatement et ne nécessite pas de cliquer sur le bouton **[!UICONTROL Save]** au niveau de la page.

### [!UICONTROL Brand voice guidelines]

(Facultatif) Définissez les normes de voix et de messagerie de la marque. L’agent AI utilise ces instructions lors de la génération des titres et de la copie.

* **[!UICONTROL Tone & Voice]:** (facultatif) mots ou expressions qui décrivent le ton général. Exemples : « professionnel », « faisant autorité » ou « amusant ».

* **[!UICONTROL Brand Values]:** (facultatif) valeurs de base à refléter dans la messagerie. Exemples : « innovation », « durabilité » ou « communauté ».

* **[!UICONTROL Editorial Guidelines]:** (facultatif) Écriture de règles à suivre. Exemples : « utilisez toujours une voix active » ou « utilisez des en-têtes de phrase-cas ».

* **[!UICONTROL Editorial Restrictions]:** (facultatif) Écriture de règles à éviter. Exemples : « évitez le jargon », « ne faites pas d’allégations de prix » ou « n’utilisez jamais les noms de vos concurrents ».

### [!UICONTROL Image guidelines]

(Facultatif) Définissez des normes pour les images d’arrière-plan et de produit, organisées en 10 catégories maximum. L’agent AI utilise ces instructions lors de la génération des invites d’image d’arrière-plan.

Les champs de votre première catégorie sont déjà affichés. Pour ajouter une catégorie, cliquez sur **[!UICONTROL Add Category Name]** et saisissez les paramètres de la nouvelle catégorie.

Pour supprimer une catégorie, cliquez sur ![Supprimer](/help/creative/assets/delete.png "Supprimer") en regard du nom de la catégorie. Dans le message de confirmation, cliquez sur **[!UICONTROL Delete]**.

* **[!UICONTROL Category Name]:** La catégorie d&#39;image. Exemples : « Photographie de produit » ou « Style de vie ».

* **[!UICONTROL Description]:** (facultatif) Description de la catégorie.

* **[!UICONTROL Content Type]:** Type d’image : *[!UICONTROL Art]* (pour une génération d’image plus illustrative) ou *[!UICONTROL Photo]* (pour une génération d’image plus réaliste).

* **[!UICONTROL Composition]:** (facultatif) Conseils de composition. Incluez jusqu’à cinq éléments. Exemples : « sujet centré » ou « règle des tiers ».

* **[!UICONTROL Environment]:** (facultatif) Paramètre ou conseil d’environnement. Incluez jusqu’à cinq éléments. Exemples : « extérieur », « arrière-plan studio » ou « milieu urbain ».

* **[!UICONTROL Color]:** (facultatif) guidage des couleurs pour ce type d’image. Incluez jusqu’à cinq éléments. Exemples : « tons atténués » ou « éviter les couleurs au néon ».

* **[!UICONTROL Lighting]:** (facultatif) Guide d&#39;éclairage. Incluez jusqu’à cinq éléments. Exemples : « lumière naturelle douce » ou « évitez les ombres vives ».

* **[!UICONTROL Mood]:** (facultatif) Conseils d&#39;humeur. Incluez jusqu’à cinq éléments. Exemples : « ambitieux » ou « chaleureux et accessible ».

* **[!UICONTROL Restrictions]:** (facultatif) Éléments à éviter. Incluez jusqu’à cinq éléments. Exemples : « aucune esthétique de photo de catalogue » ou « évitez les arrière-plans chargés ».

### [!UICONTROL Channel guidelines]

Définissez <!-- Just one set of guidelines as of 7/9: channel-specific --> jusqu&#39;à 10 normes de copie. L’agent AI utilise les instructions de canal lors de la génération de variations de copie.

<!-- Just one set of guidelines as of 7/9: The best practice is to add a guideline set for each advertising channel (for example, "Display," "Social Media," or "Connected TV"), and specify the following for each channel: -->

* **[!UICONTROL General]:** (facultatif) Règles générales de copie<!-- Just one set of guidelines as of 7/9:  for the channel -->.

* **[!UICONTROL Headline]:** (facultatif) Conseils pour écrire des titres. Exemples : limites de caractères ou règles de style.

* **[!UICONTROL Subheadline]:** (Facultatif) Conseils pour l’écriture de sous-titres.

* **[!UICONTROL Body]:** (facultatif) Conseils pour la copie du corps.

* **[!UICONTROL CTA]:** (facultatif) Conseils pour le texte call-to-action. Exemples : expressions CTA préférées.

* **[!UICONTROL Examples]:** (facultatif) Exemple de copie d’annonce (titre, sous-titre, corps et CTA) qui illustre le style spécifié <!-- Just one set of guidelines as of 7/9: channel's -->. Pour voir des exemples de la copie publicitaire en fonction de vos directives, cliquez sur **[!UICONTROL Create example]**.

### [!UICONTROL Logos]

(Facultatif) Les logos sont utilisés dans les publicités qui incluent un élément de logo et sont disponibles pour l’agent AI lors du remplacement de versions de logo. Les types d’images pris en charge sont JPG, PNG et SVG. Chaque fichier peut atteindre 5 Mo. Chaque marque peut inclure un maximum de 10 logos.

Pour charger un ou plusieurs fichiers de logo d’une marque avec la même catégorie et la même description :

1. Cliquez sur **[!UICONTROL Add Logo].**

1. Pour **[!UICONTROL Category]**, indiquez si les logos sont les logos *[!UICONTROL Primary]* ou *[!UICONTROL Secondary]*. L’agent d’IA utilise la catégorie pour sélectionner un logo approprié.

1. (Facultatif) Saisissez un **[!UICONTROL Description]** pour les logos. La longueur maximale est de 500 caractères.

1. Faites glisser des fichiers dans la zone ou cliquez sur **[!UICONTROL Browse]** et sélectionnez les fichiers sur votre appareil ou réseau.

1. Cliquez sur **[!UICONTROL Add logos]**.

1. (Facultatif) Effectuez l’une des opérations suivantes pour un fichier de logo unique :

   * Pour afficher les détails du logo, cliquez sur **[!UICONTROL ...]** > **[!UICONTROL View details]**.

   * Pour modifier les paramètres du logo, cliquez sur **[!UICONTROL ...]** > **[!UICONTROL Edit]**. Modifiez les paramètres et cliquez sur **[!UICONTROL Save]**.

   * Pour télécharger un fichier logo en fonction des paramètres de téléchargement de votre navigateur, cliquez sur **[!UICONTROL ...]** > **[!UICONTROL Download]**.*

   * Pour supprimer un logo des paramètres de la marque, cliquez sur **[!UICONTROL ...]** > **[!UICONTROL Delete]**. Dans le message de confirmation, cliquez sur **[!UICONTROL Delete]**.

### [!UICONTROL Colors]

(Facultatif) Définissez les palettes de couleurs de la marque. L’agent AI utilise les couleurs spécifiées lors de la génération de variations publicitaires basées sur les couleurs.

Pour créer une palette :

1. Cliquez sur **[!UICONTROL Add palette]**.

1. Saisissez le nom de la palette.

1. Insérez au moins deux couleurs dans la palette avant de pouvoir enregistrer la palette. Pour chaque couleur :

   1. Cliquez sur **[!UICONTROL Add color]** dans la palette.

   1. Saisissez le nom de la couleur.

   1. Spécifiez le rôle de la couleur (*[!UICONTROL Primary]*, *[!UICONTROL Secondary]* ou *[!UICONTROL None]*.

   1. Utilisez la pipette ou saisissez manuellement une valeur hexadécimale (telle que #1473E6) ou une valeur RGB (telle que 20 115 230).

   1. Cliquez sur **[!UICONTROL Add]**.

   1. (Facultatif) Effectuez l’une des opérations suivantes pour une seule couleur :

      * Pour modifier les paramètres de couleur, cliquez sur **[!UICONTROL ...]** > **[!UICONTROL Edit]**. Modifiez les paramètres et cliquez sur **[!UICONTROL Save]**.

      * Pour supprimer une couleur d&#39;une palette, cliquez sur **[!UICONTROL ...]** > **[!UICONTROL Delete]**. Dans le message de confirmation, cliquez sur **[!UICONTROL Delete]**.

>[!MORELIKETHIS]
>
>* [À propos de Creative Studio dans Advertising Creative](/help/creative/creative-studio/creative-studio-about.md)
