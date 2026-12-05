---
title: Recommandations basées sur les performances pour les publicités standard
description: Consultez et téléchargez des recommandations basées sur les performances dans Adobe Advertising Creative, générez des variations d’annonces HTML5 flexibles et affectez de nouvelles annonces à des expériences.
feature: Creative Experiences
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
source-git-commit: f89723691b6140a47782006518a8d49f1598ca09
workflow-type: tm+mt
source-wordcount: '1202'
ht-degree: 0%
---
# Recommandations basées sur les performances pour les publicités standard

*Fonctionnalité Beta*

La fonctionnalité **[!UICONTROL Recommendations]** fournit des suggestions pour modifier des éléments publicitaires individuels, tels que des titres, des CTA et des images d’arrière-plan, dans les publicités standard utilisées dans vos expériences. Passez en revue les recommandations et leur impact prévu sur vos indicateurs clés de performance (KPI), puis utilisez le [!UICONTROL Ad Variations Generator] pour créer de nouvelles variantes de contenus publicitaires HTML5 flexibles éligibles.

Recommendations vous aide à choisir le contenu publicitaire à modifier. Ils ne modifient pas automatiquement vos publicités existantes ni ne remplacent les [paramètres de rotation et d’optimisation de la création](experience-about.md#ad-serving-and-optimization) qui déterminent quelles publicités sont diffusées.

>[!NOTE]
>
>L’impact prévu est une estimation et non la garantie de performances améliorées de la campagne.

## Disponibilité {#availability}

La fonctionnalité **[!UICONTROL Recommendations]** doit être activée pour votre compte. La colonne **[!UICONTROL Recommendations]** est disponible dans les vues Carte et Tableau de **[!UICONTROL Experiences]** pour les utilisateurs ayant accès à la fonctionnalité, que **[!UICONTROL Metrics]** soit activé ou non.

La génération d’annonces basée sur des recommandations est disponible pour les créatifs d’affichage HTML5 flexibles. Pour une expérience de ciblage d’arborescence de décision, le lot sélectionné doit contenir au moins un élément créatif flexible. Pour une expérience sans ciblage d’arbre de décision, le contenu créatif sélectionné doit être flexible.

Vous pouvez consulter des recommandations pour d’autres contenus publicitaires standard lorsque des recommandations sont disponibles, mais vous ne pouvez pas ouvrir le générateur basé sur des recommandations pour une sélection qui ne contient aucun contenu publicitaire flexible. Les recommandations d’annonces dynamiques ne sont actuellement pas prises en charge.

## Afficher les recommandations {#view-recommendations}

1. Dans le menu principal, cliquez sur **[!UICONTROL Creative]** > **[!UICONTROL Experiences]**.

1. Dans la colonne **[!UICONTROL Recommendations]** de l’expérience, cliquez sur l’icône d’informations.

   Le résumé affiche le nombre total de recommandations, les nombres **[!UICONTROL Addressed]** et **[!UICONTROL Open]**, ainsi que jusqu’à trois lots ou contenus publicitaires avec les recommandations les plus ouvertes.

1. Cliquez sur **[!UICONTROL View all recommendations]**.

   La vue Recommendations s’ouvre avec l’onglet **[!UICONTROL Overall]** sélectionné. Il affiche un décompte récapitulatif et l’impact prévisionnel des indicateurs clés de performance, suivi de recommandations organisées en fonction de la structure d’expérience :

   * **Expériences de ciblage d’arborescence de décision :** chaque groupe **[!UICONTROL Target]** représente une branche de ciblage et contient des lignes pour ses lots créatifs.

   * **Expériences sans ciblage d’arborescence de décision :** Chaque groupe **[!UICONTROL Tag]** représente une balise d’annonce publicitaire et contient des lignes pour ses contenus publicitaires.

1. Développez un lot ou une ligne de contenu créatif pour passer en revue ses recommandations.

   Chaque ligne comprend le nombre de recommandations et les mesures de performances, telles que les impressions, les clics, le taux de clics, ainsi que les conversions de clics publicitaires et de vues publicitaires. Les recommandations incluent la modification suggérée et le relèvement prévu, qui peuvent être affichés sous la forme d’une plage lorsque les créatifs concernés ont des valeurs d’impact différentes.

1. (Facultatif) Cliquez sur **[!UICONTROL Show more]** en regard d’une recommandation tronquée pour lire le texte complet. Cliquez sur **[!UICONTROL Show less]** pour le réduire.

>[!NOTE]
>
>Lorsqu’une expérience ne comporte aucune recommandation ouverte, **[!UICONTROL View all recommendations]** est désactivé. Le résumé indique si les recommandations ne sont pas encore disponibles ou si toutes les recommandations ont été traitées.

## Recommandations de téléchargement {#download-recommendations}

1. [Ouvrez la vue Recommendations](#view-recommendations).

1. Effectuez l’une des opérations suivantes :

   * Pour télécharger des recommandations dans l’expérience, cliquez sur **[!UICONTROL Download]** dans l’en-tête.

   * Pour télécharger des recommandations pour une branche de ciblage ou une balise publicitaire, cliquez sur l’icône de téléchargement correspondant à ce groupe.

   Les recommandations sont téléchargées au format CSV.

## Générer des variantes d’annonces à partir de recommandations {#generate-variations}

### Ouvrir le générateur {#open-generator}

1. [Ouvrez la vue Recommendations](#view-recommendations).

1. En regard du lot ou du contenu créatif applicable, cliquez sur **[!UICONTROL Apply Recommendations]**.

   L’élément [!UICONTROL Ad Variations Generator] s’ouvre avec le contexte créatif source. Pour les expériences de ciblage d’arborescence de décision, la session est limitée à la branche de ciblage et au lot sélectionnés. Pour les expériences sans ciblage d’arborescence de décision, il est défini sur la balise d’annonce sélectionnée et sur les créations.

   >[!NOTE]
   >
   >Si **[!UICONTROL Apply Recommendations]** est désactivé, placez le curseur sur le bouton pour en connaître la raison. Il se peut que la sélection ne contienne aucun élément créatif flexible ou que les détails de ciblage nécessaires à l’ouverture du générateur ne soient pas disponibles. Un lot en pause ne vous empêche pas de générer des variations.

### Select et appliquer les recommandations {#apply-recommendations}

1. Dans le panneau **[!UICONTROL AI Assistant]**, cliquez sur **[!UICONTROL Show me all the recommendations]**, ou saisissez une demande dans le champ de conversation.

   Vous pouvez également cliquer sur **[!UICONTROL Show me recommendations for specific creative]** pour lancer une demande de contenu créatif individuel.

1. Examinez la liste de contrôle des recommandations. Chaque recommandation affiche l’élément publicitaire, la modification suggérée, l’impact des KPI et les tailles affectées. Les variantes non anglaises incluent la langue.

   Les recommandations libellées **[!UICONTROL Out of scope]** sont visibles mais ne peuvent pas être sélectionnées.

1. Vérifiez les cases à cocher sélectionnées et désélectionnez les recommandations que vous ne souhaitez pas appliquer. Les recommandations incluses dans la portée d’une nouvelle liste de contrôle sont sélectionnées par défaut.

1. Cliquez sur **[!UICONTROL Apply selected]**.

   Les recommandations sélectionnées sont envoyées à l’assistant d’IA pour générer des variations de publicité. Passez en revue les concepts et variations qui en résultent sur la zone de travail.

1. (Facultatif) Affinez les résultats en envoyant des requêtes de suivi dans le chat. Pour référencer un concept ou une variation spécifique, utilisez son action **[!UICONTROL Add to chat]**.

   Pour les contrôles généraux de la zone de travail et de modification, consultez [Gestion des publicités standard dans Creative Studio](/help/creative/creative-studio/creative-studio-manage-standard-ads.md#generate-standard-ads). Dans les sessions basées sur des recommandations, vous pouvez supprimer un concept, mais l’action **[!UICONTROL Delete]** n’est pas disponible pour les variations individuelles. L’enregistrement est également différent, comme décrit ci-dessous.

### Envoyer des commentaires ou restaurer des recommandations {#recommendation-feedback}

* Pour marquer une recommandation comme utile, placez le curseur sur la recommandation et cliquez sur le bouton pouces vers le haut. Cela enregistre les commentaires ; cela ne génère ni n’active de publicités.

* Pour masquer une recommandation, placez le curseur au-dessus de celle-ci et cliquez sur le bouton déroulant. La requête est envoyée à l’assistant d’IA.

* Si une liste de contrôle affiche des recommandations masquées avec une action **[!UICONTROL Restore selected]**, sélectionnez éventuellement les recommandations à restaurer et cliquez sur **[!UICONTROL Restore selected]**.

Après avoir appliqué les recommandations ou envoyé un autre message de conversation, les listes de contrôle précédentes deviennent en lecture seule. Utiliser la liste de contrôle actuelle pour sélectionner des recommandations.

## Enregistrer et affecter les publicités générées {#save-and-assign}

>[!IMPORTANT]
>
>L’enregistrement des publicités générées crée de nouveaux contenus créatifs dans la bibliothèque de contenus créatifs. Cela n’affecte pas automatiquement les nouveaux contenus publicitaires ou offres groupées à l’expérience. Suivez les étapes d’affectation et d’optimisation applicables ci-dessous avant d’utiliser les nouvelles annonces dans l’expérience .

### Expériences avec le ciblage de l’arborescence de décision {#save-targeted}

1. Lorsque vous êtes satisfait(e) des concepts générés, cliquez sur **[!UICONTROL Save Standard Ads]** dans l’en-tête.

1. Dans la boîte de dialogue **[!UICONTROL Save Standard Ads]** :

   * Vérifiez les champs **[!UICONTROL Advertiser]** et **[!UICONTROL Creative Library]**. Ils sont préremplis à partir du contexte source et ne sont pas modifiables.

   * Select les concepts à enregistrer et désélectionnez ceux que vous ne souhaitez pas enregistrer.

   * Pour chaque concept sélectionné, passez en revue ou modifiez le **[!UICONTROL Bundle name]** auquel les nouveaux contenus publicitaires sont associés. Les noms sont préremplis à l’aide du nom du lot source suivi de `-recommendations-` et d’un compteur. Chaque concept sélectionné est enregistré dans son lot nommé.

   * Vérifiez ou modifiez les URL **[!UICONTROL Name]**, **[!UICONTROL Language]** et de clic publicitaire de chaque variation.

1. Cliquez sur **[!UICONTROL Save Standard Ads]**.

   Les contenus publicitaires et les bundles sont enregistrés dans la bibliothèque de contenus publicitaires source, et vous revenez à l’expérience d’origine. Pour une arborescence de décision active publiée, la boîte de dialogue d’affectation et d’optimisation du lot de la branche s’ouvre.

1. Si la boîte de dialogue d’affectation et d’optimisation du lot de la branche s’ouvre :

   1. Dans l’onglet **[!UICONTROL Assign Bundles]**, cochez la case en regard de chaque nouveau lot à affecter.

   1. (Facultatif) Dans l’onglet **[!UICONTROL Creative optimisation]**, vérifiez ou modifiez les [paramètres de rotation et de planification](experience-optimization-scheduling-targeting.md#rotation-settings).

   1. Cliquez sur **[!UICONTROL Save]** pour enregistrer les modifications apportées à la branche.

   Si la boîte de dialogue ne s’ouvre pas, [modifiez l’expérience](experience-edit-targeting.md) en [attribuez les lots](experience-assign-creative-bundles.md) et [configurez l’optimisation et la planification](experience-optimization-scheduling-targeting.md). Suivez les étapes d’enregistrement et de publication applicables pour l’éditeur que vous utilisez.

### Expériences sans ciblage d’arborescence de décision {#save-nontargeted}

1. Lorsque vous êtes satisfait(e) des concepts générés, cliquez sur **[!UICONTROL Save Standard Ads]** dans l’en-tête.

1. Dans la boîte de dialogue **[!UICONTROL Save Standard Ads]** :

   * Vérifiez les champs **[!UICONTROL Advertiser]** et **[!UICONTROL Creative Library]**. Ils sont préremplis à partir du contexte source et ne sont pas modifiables.

   * Select les concepts à enregistrer et désélectionnez ceux que vous ne souhaitez pas enregistrer.

   * Vérifiez ou modifiez les URL **[!UICONTROL Name]**, **[!UICONTROL Language]** et de clic publicitaire de chaque variation.

1. Cliquez sur **[!UICONTROL Save Standard Ads]**.

   Les nouveaux contenus publicitaires sont enregistrés sans les pièces jointes de l’offre groupée dans la bibliothèque de contenus publicitaires source, et vous revenez à la balise d’origine.

1. [Attribuez les nouveaux contenus publicitaires à la balise publicitaire](experience-tag-assign-creatives.md), puis passez en revue les [paramètres d’optimisation des contenus publicitaires et de planification](experience-optimization-scheduling-no-targeting.md).

>[!MORELIKETHIS]
>
>* [À propos des expériences dans Advertising Creative](experience-about.md)
>* [Gestion des publicités standard dans Creative Studio](/help/creative/creative-studio/creative-studio-manage-standard-ads.md)
>* [Générer des variantes de contenus publicitaires HTML5 flexibles](/help/creative/creative-libraries/creative-generate-variations.md)
>* [Affectez et annulez l’affectation des bundles de création à un nœud final](experience-assign-creative-bundles.md)
>* [Affecter des contenus publicitaires à une balise publicitaire pour des expériences sans ciblage](experience-tag-assign-creatives.md)
