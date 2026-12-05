---
title: Affectez et annulez l’affectation des bundles de création à un nœud final d’une expérience
description: Découvrez comment affecter des contenus publicitaires à chaque cible dans vos expériences publicitaires.
feature: Creative Experiences
exl-id: 5449a760-6ade-41c0-9cab-bd92026b150b
TQID: 'https://experienceleague.adobe.com/HqTq2fiJadk-QIBwYkOxC2N9sTMm29LIXRzSubPuv9M'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d0d9f2ed-c163-44e1-97a1-4ace121416b8
    internal-label: Creative
subfeature_v2:
  - id: f1a0ef49-c5d6-4fdf-b0dc-ae6685afe30b
    internal-label: Creative experiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: e62c50e9c4086c66f28fce1885f1dde2e2ecee4c
workflow-type: tm+mt
source-wordcount: '460'
ht-degree: 0%
---
# Affectez et annulez l’affectation des bundles de création à un nœud final d’une expérience

*Expériences avec ciblage d’arborescence de décision uniquement*

Vous pouvez affecter des lots créatifs à un nœud cible au niveau le plus bas d’une arborescence de décision d’expérience. Pour les expériences pour lesquelles vous n’avez pas configuré de cibles, le niveau inférieur se trouve sous « Tous ».

Pour les expériences publicitaires standard, vous ne pouvez affecter que des lots de création standard. Pour les expériences publicitaires dynamiques, vous ne pouvez affecter que des lots créatifs dynamiques.

>[!NOTE]
>
>Si vous n’affectez pas au moins une offre groupée de contenu créatif à chaque nœud final, vous pouvez choisir d’utiliser les contenus créatifs par défaut pour chaque nœud non affecté lorsque vous [enregistrez l’expérience](experience-create-targeting.md). Pour publier une expérience, vous devez attribuer des lots ou utiliser les contenus publicitaires par défaut pour chaque nœud final.

## Utilisation de l’éditeur piloté par l’IA (Beta) {#ai-editor}

Pendant que vous [créez](experience-create-targeting.md#ai-editor) ou [modifiez](experience-edit-targeting.md#ai-editor) l’expérience, utilisez les commandes de la zone de travail :

1. Effectuez l’une des opérations suivantes :

   * Pour un dernier nœud sans lots, cliquez sur **[!UICONTROL Assign Bundles]**.

   * Pour un nœud avec des lots existants, cliquez sur **[!UICONTROL ...]** > **[!UICONTROL Edit Bundles]** sur son nœud feuille de création.

1. Dans l’onglet **[!UICONTROL Assign Bundles]**, cochez la case en regard de chaque lot à affecter, puis décochez la case en regard de chaque lot à annuler.

   Seuls les lots du type approprié pour l’expérience (standard ou dynamique) sont répertoriés.

1. (Facultatif) Ouvrez l’onglet **[!UICONTROL Creative optimisation]** pour [personnaliser la rotation et la planification](experience-optimization-scheduling-targeting.md).

1. Cliquez sur **[!UICONTROL Save]** dans la boîte de dialogue pour mettre à jour l’arborescence de travail.

1. (Facultatif) [Personnaliser les URL de tracking](experience-tracking-urls-targeting.md#ai-editor).

1. [Enregistrez l’expérience](#save) depuis l’en-tête de l’arborescence pour conserver vos modifications.

## Utilisation de l’éditeur manuel {#manual-editor}

[Ouvrez l&#39;éditeur manuel](experience-edit-targeting.md#experience-open) avant de suivre ces étapes.

1. Effectuez l’une des opérations suivantes :

   * (Nœuds finaux sans contenu publicitaire) Sous le nœud , cliquez sur **[!UICONTROL Assign Bundles]**.

   * (Nœuds avec contenu créatif existant) Placez le curseur sur la zone du lot de contenu créatif sous le nœud cible et cliquez sur **[!UICONTROL ...]** > **[!UICONTROL Edit Bundles]**.

1. Cochez la case en regard de chaque lot à affecter au nœud cible, puis décochez la case en regard de chaque lot à annuler.

   Seules les offres groupées du type correspondant à l’expérience (standard ou dynamique) sont répertoriées.

1. Cliquez sur **[!UICONTROL Save]**.

1. (Facultatif) [Personnalisez l’optimisation et la planification de la création](experience-optimization-scheduling-targeting.md) pour les lots affectés.

1. (Facultatif) [Personnalisez les URL de tracking pour les contenus publicitaires des lots attribués](experience-tracking-urls-targeting.md).

## Enregistrer l’expérience {#save}

Les étapes suivantes s’appliquent aux deux éditeurs. L’enregistrement de la boîte de dialogue de lot seul n’enregistre ni ne publie l’expérience.

{{$include /help/_includes/experience-save.md}}

>[!MORELIKETHIS]
>
>* [Enregistrer et affecter des publicités générées à partir de recommendations](experience-performance-based-recommendations.md#save-targeted)
>* [Ajouter un nœud cible au niveau final](experience-target-node-add-final.md)
>* [Insérer un nœud cible entre les nœuds](experience-target-node-add-inner.md)
>* [Ajouter un nœud cible frère entre les nœuds](experience-target-node-add-sibling.md)
>* [Copiez les nœuds enfants et les contenus publicitaires sur un autre nœud au même niveau](experience-target-node-copy.md)
>* [Créer une expérience avec le ciblage d’arborescence de décision](experience-create-targeting.md)
>* [Modifier une expérience avec le ciblage d’arborescence de décision](experience-edit-targeting.md)
>* [Paramètres d’expérience ciblés](experience-settings-targeting.md)
>* [Exporter et implémenter une balise d’expérience publicitaire pour une expérience en direct](experience-tag-export.md)
>* [Afficher le journal des modifications pour une expérience](/help/creative/experiences/experience-view-change-log.md)
