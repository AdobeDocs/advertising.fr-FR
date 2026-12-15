---
title: (Nouvelle interface utilisateur) Gérer les alertes personnalisées
description: Découvrez comment créer, configurer, mettre en pause, activer, supprimer, afficher et exporter des alertes et des modèles d’alerte personnalisés.
feature: Search Alerts
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d26a7c77-52b3-5c68-80ee-315aaaaee689
    internal-label: Search Alerts
source-git-commit: 6254e9c53aecc39b28ce288927d3647655f84f1a
workflow-type: tm+mt
source-wordcount: '1867'
ht-degree: 0%
---
# (Nouvelle interface utilisateur) Gérer les alertes personnalisées

Créez des modèles d’alerte pour identifier le moment où un portfolio, un compte, une campagne, un groupe publicitaire, une publicité, un mot-clé ou un groupe de produits répond à des conditions spécifiques, telles qu’une mesure de performances, au cours d’une période spécifiée, puis générez une alerte. Des alertes sont disponibles pour un seul annonceur. Les alertes incluent toutes les colonnes dans la vue par défaut correspondante. Par exemple, les alertes au niveau de la campagne incluent toutes les colonnes de la vue par défaut [!UICONTROL Campaigns].

Vous pouvez créer des modèles d’alerte à partir de l’onglet [!UICONTROL Alert Templates] du panneau [!UICONTROL Custom Alerts] ou du haut d’une page.

Lorsqu’une instance d’alerte est déclenchée pour un modèle d’alerte :

* Les destinataires spécifiés reçoivent un e-mail de notification. Lorsque l’alerte contient jusqu’à 1 000 enregistrements, l’e-mail de notification inclut un fichier [CSV](/help/search-social-commerce/glossary.md#c-d) avec les données de l’alerte, y compris les données de toutes les entités qui ont déclenché l’alerte.

* L’alerte est répertoriée dans l’onglet [!UICONTROL Triggered Alerts] du panneau [!UICONTROL Custom Alert Templates].<!-- Not available as of 5/22 for alerts triggered the day before:  A downloadable report is available for ten days after the alert is triggered. -->

<!-- This doesn't seem to be true as of 5/22 -- check on this behavior:    * The alert is listed in the [!UICONTROL Notifications] center in the applicable entity view, which is available from the right toolbar. Notifications remain in the [!UICONTROL Notifications] center unless you delete them or mark them as read. -->

## Exemples de cas d’utilisation

Utilisez les exemples suivants pour identifier les problèmes de performances et les lacunes de configuration du compte. Remplacez les seuils d’exemple par les valeurs appropriées à votre entreprise, puis sélectionnez la mesure de conversion qui représente votre objectif.

Les colonnes disponibles sous [!UICONTROL Alert me when] dépendent de l’annonceur et de l’entité sélectionnée sous [!UICONTROL What entity to monitor?]. Utilisez uniquement les colonnes et les opérateurs disponibles pour cette entité. Pour les mesures calculées telles que la CPA, le RSI ou un ratio de suivi, sélectionnez une mesure existante ou [créez d’abord une mesure personnalisée](/help/search-social-commerce/common-tasks/custom-metrics/custom-metric-create.md) et confirmez qu’elle apparaît dans la liste des conditions. Vous ne pouvez pas saisir une formule directement dans une condition d’alerte.

Toutes les conditions d’une alerte sont reliées à l’aide de ET. Pour déclencher une alerte lorsque l’une des conditions multiples est remplie, créez un modèle d’alerte distinct pour chaque condition.

Dans les expressions ci-dessous, *X* représente votre seuil et *Conversions* représente votre mesure de conversion sélectionnée. Les expressions résument les conditions à sélectionner dans l’interface utilisateur ; il ne s’agit pas de formules à saisir.

| Cas d’utilisation | Entité à surveiller | Exemples de conditions et de fenêtre de données | Objectif |
|---|---|---|---|
| CPA élevé ou retour sur investissement faible | [!UICONTROL Campaign] ou [!UICONTROL Ad Group] | CPA `>` *X*<br> Alerte distincte : RSI `<` *X*<br> Fenêtre : [!UICONTROL Last 7 Days] ou une autre plage avec suffisamment de conversions. Faire correspondre chaque seuil à la définition et aux unités de la mesure sélectionnée. | Identifiez les campagnes ou les groupes publicitaires qui n’atteignent pas les objectifs d’efficacité. Pour les dépenses sans conversion, utilisez l’exemple « Coût élevé sans conversion » plutôt qu’un ratio CPA avec un dénominateur zéro. |
| Coût élevé sans conversions | [!UICONTROL Campaign] ou [!UICONTROL Ad Group] | [!UICONTROL Cost] `>` *X* ET *Conversions* `= 0`<br>Fenêtre : [!UICONTROL Last 7 Days]. | Identifiez les dépenses qui ne produisent pas les conversions souhaitées. |
| Coût par clic élevé pour le trafic de marque | [!UICONTROL Campaign], [!UICONTROL Ad Group] ou [!UICONTROL Keyword] | [!UICONTROL CPC] `>` *X* ET nom `contains "brand"`<br>Fenêtre : [!UICONTROL Last 7 Days]. Remplacez la condition de nom par votre convention de dénomination de marque ou une condition de classification d’étiquette disponible. | Identifiez les coûts de clic croissants pour le trafic de votre marque. Utilisez une convention de nommage ou une étiquette qui distingue de manière fiable le trafic de la marque. |
| Clics par mot-clé sans conversion | [!UICONTROL Keyword] | [!UICONTROL Clicks] `>` *X* ET *Conversions* `= 0`<br>Fenêtre : [!UICONTROL Last 7 Days]. | Identifiez les mots-clés qui attirent les clics sans produire les conversions souhaitées. |
| Impressions de mots-clés sans clics | [!UICONTROL Keyword] | [!UICONTROL Impressions] `>` *X* ET [!UICONTROL Clicks] `= 0`<br>Fenêtre : [!UICONTROL Last 7 Days]. | Identifiez les mots-clés avec exposition, mais sans activité de clic publicitaire. |
| Impressions publicitaires sans frais | [!UICONTROL Ad] | [!UICONTROL Impressions] `>` *X* ET [!UICONTROL Cost] `= 0`<br>Fenêtre : [!UICONTROL Last 7 Days]. | Identifiez les publicités avec des impressions, mais sans coût enregistré. Examinez les clics et le taux de clic publicitaire pour évaluer l’engagement. |
| Campagnes actives sans dépenses | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` ET [!UICONTROL Cost] `= 0`<br>Fenêtre : [!UICONTROL Yesterday]. | Identifier l’inactivité inattendue. Examinez la diffusion, les approbations, les budgets, la facturation et la synchronisation des données selon les besoins. |
| Campagnes actives sans conversions | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` ET *Conversions* `= 0`<br>Fenêtre : [!UICONTROL Yesterday] ou [!UICONTROL Last 7 Days] pour les campagnes avec un volume de conversion inférieur. | Identifiez les problèmes possibles de diffusion, de site ou de suivi. Examinez le trafic et le volume de conversion normal avant de tirer des conclusions. |
| Faible ratio instances Adobe Analytics/clics | [!UICONTROL Campaign] | Rapport instances/clics `< 0.5` ET [!UICONTROL Clicks] `> 0`<br>Fenêtre : [!UICONTROL Yesterday]. Créez d’abord une mesure numérique personnalisée pour `instances / clicks` à l’aide de la mesure d’instances [!DNL Analytics] disponible. | Indiquez un ratio inférieur à 50 % pour l’enquête. Utilisez le nom réel de la mesure importée et vérifiez que la mesure personnalisée est disponible en tant que condition d’alerte. |
| Aucune page vue Adobe Analytics | [!UICONTROL Campaign] | Pages vues `= 0`<br>Fenêtre : [!UICONTROL Yesterday]. Nécessite une mesure de page vue [!DNL Analytics] importée disponible en tant que condition d’alerte. | Identifier les campagnes sans pages vues enregistrées. Examinez le trafic et la disponibilité des données pour distinguer l’inactivité d’un éventuel problème de site ou de suivi. |
| Campagnes actives sans portfolio | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` ET [!UICONTROL Portfolio] `=` [!UICONTROL unassigned]. | Identifier les campagnes qui peuvent devoir être affectées à un portefeuille. Vérifiez si l’absence d’affectation est intentionnelle. |
| Campagnes actives sans libellé | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` ET classification de libellé `=` [!UICONTROL unassigned]. Exige que la colonne de classification et l’opérateur soient disponibles. | Identifier les libellés manquants qui peuvent entraîner une segmentation incomplète dans les rapports. Créez un modèle distinct pour chaque classification que vous devez vérifier indépendamment. |

Pour les exemples qui utilisent des conversions ou des mesures [!DNL Analytics], tenez compte des délais normaux de création de rapports et d’attribution lors du choix de la fenêtre de données et de l’heure de notification. Une alerte identifie les conditions correspondantes ; elle n’établit pas la cause d’un problème.

## La vue [!UICONTROL Custom Alerts]

Pour ouvrir le panneau [!UICONTROL Custom Alerts], cliquez sur ![Alerte personnalisée](/help/search-social-commerce/assets/custom-alert.png "Alerte personnalisée") en haut à droite.

Le panneau [!UICONTROL Custom Alerts] inclut la vue [!UICONTROL Alert Templates], qui répertorie tous les modèles d’alerte créés pour le compte et à partir desquels vous pouvez créer, modifier, suspendre, réactiver et supprimer des modèles d’alerte. La vue [!UICONTROL Triggered Alerts] répertorie les instances d’alerte générées.

## Actions disponibles

* [Affichage des alertes déclenchées](#alert-view)

* [Affichage de modèles d’alerte personnalisés](#alert-template-view)

* [Création d’un modèle d’alerte personnalisé](#alert-template-create)

* [Modification d’un modèle d’alerte personnalisé](#alert-template-edit)

* [Mettre en pause un modèle d’alerte personnalisé](#alert-template-pause)

* [Activation d’un modèle d’alerte personnalisé](#alert-template-activate)

* [Suppression d’un modèle d’alerte personnalisé](#alert-template-delete)

<!-- Not available as of 5/22:  * [Export data for triggered alerts](#alert-export-data) -->

## Affichage des alertes déclenchées {#alert-view}

1. Dans l’angle supérieur droit d’une page, cliquez sur ![Alerte personnalisée](/help/search-social-commerce/assets/custom-alert.png "Alerte personnalisée").

1. Cliquez sur l’onglet **[!UICONTROL Triggered Alerts]**.

1. (Facultatif) Filtrez la liste pour inclure des alertes pour un type d’entité spécifique ou recherchez une chaîne de texte dans le nom du modèle. Les requêtes de recherche ne respectent pas la casse.

## Affichage de modèles d’alerte personnalisés {#alert-template-view}

1. Dans l’angle supérieur droit d’une page, cliquez sur ![Alerte personnalisée](/help/search-social-commerce/assets/custom-alert.png "Alerte personnalisée"), qui ouvre l’onglet [!UICONTROL Alert Templates].

1. (Facultatif) Filtrez la liste pour inclure des alertes pour un type d’entité spécifique ou recherchez une chaîne de texte dans le nom du modèle. Les requêtes de recherche ne respectent pas la casse.

1. (Facultatif) Pour afficher tous les critères d’un modèle d’alerte, cliquez sur le nombre de critères (par exemple ![Exemple de bouton de critères d’alerte personnalisés](/help/search-social-commerce/assets/custom-alert-criteria.png "Exemple de bouton de critères d’alerte personnalisés")).

## Création d’un modèle d’alerte personnalisé {#alert-template-create}

Les nouveaux modèles d’alerte ont le statut « [!UICONTROL Active] ».

1. Effectuez l’une des opérations suivantes :

   * Dans l’angle supérieur droit d’une page, cliquez sur ![Alerte personnalisée](/help/search-social-commerce/assets/custom-alert.png "Alerte personnalisée") > **[!UICONTROL Create Custom Alert]**.

   * Dans l’angle supérieur droit d’une page, cliquez sur ![Alerte personnalisée](/help/search-social-commerce/assets/custom-alert.png "Alerte personnalisée") > **[!UICONTROL View Custom Alerts]**, qui s’ouvre sur l’onglet [!UICONTROL Alert Templates]. Cliquez sur **[!UICONTROL Create Alert]**.

1. Dans le formulaire [!UICONTROL Create Custom Alert], spécifiez les [paramètres d’alerte](#alert-template-settings) : **[!UICONTROL Alert name]**, **[!UICONTROL What entity to monitor?]**, **[!UICONTROL Alert me when]**, **[!UICONTROL Data Window]** et **[!UICONTROL Notify me]**.

1. Cliquez sur **[!UICONTROL Create Alert]**.

## Modification d’un modèle d’alerte personnalisé {#alert-template-edit}

1. Dans l’angle supérieur droit, cliquez sur ![Alerte personnalisée](/help/search-social-commerce/assets/custom-alert.png "Alerte personnalisée") > **[!UICONTROL View Custom Alerts]**, qui ouvre l’onglet [!UICONTROL Alert Templates].

1. (Facultatif) Filtrez la liste pour inclure des alertes pour un type d’entité spécifique ou recherchez une chaîne de texte dans le nom du modèle. Les requêtes de recherche ne respectent pas la casse.

1. En regard du nom du modèle, cliquez sur ![Modifier](/help/search-social-commerce/assets/edit-new.png "Modifier").

1. Dans le formulaire [!UICONTROL Edit Custom Alert], modifiez les [paramètres d’alerte](#alert-template-settings), y compris le **[!UICONTROL Alert name]** et les paramètres sous **[!UICONTROL Alert me when]**, **[!UICONTROL Data Window]** et **[!UICONTROL Notify me]**.

   Vous ne pouvez pas modifier le type d’entité surveillée lors de la modification d’un modèle d’alerte.

1. Cliquez sur **[!UICONTROL Update Alert]**.

## Mettre en pause un modèle d’alerte personnalisé {#alert-template-pause}

1. Dans l’angle supérieur droit, cliquez sur ![Alerte personnalisée](/help/search-social-commerce/assets/custom-alert.png "Alerte personnalisée") > **[!UICONTROL View Custom Alerts]**, qui ouvre l’onglet [!UICONTROL Alert Templates].

1. (Facultatif) Filtrez la liste pour inclure des alertes pour un type d’entité spécifique ou recherchez une chaîne de texte dans le nom du modèle. Les requêtes de recherche ne respectent pas la casse.

1. Dans la ligne du modèle, sélectionnez *[!UICONTROL Paused]*.

## Activation d’un modèle d’alerte personnalisé {#alert-template-activate}

1. Dans l’angle supérieur droit, cliquez sur ![Alerte personnalisée](/help/search-social-commerce/assets/custom-alert.png "Alerte personnalisée") > **[!UICONTROL View Custom Alerts]**, qui ouvre l’onglet [!UICONTROL Alert Templates].

1. (Facultatif) Filtrez la liste pour inclure des alertes pour un type d’entité spécifique ou recherchez une chaîne de texte dans le nom du modèle. Les requêtes de recherche ne respectent pas la casse.

1. Dans la ligne du modèle, sélectionnez *[!UICONTROL Active]*.

## Suppression d’un modèle d’alerte personnalisé {#alert-template-delete}

Vous ne pouvez supprimer que les modèles d’alerte que vous avez créés.

1. Dans l’angle supérieur droit, cliquez sur ![Alerte personnalisée](/help/search-social-commerce/assets/custom-alert.png "Alerte personnalisée") > **[!UICONTROL View Custom Alerts]**, qui ouvre l’onglet [!UICONTROL Alert Templates].

1. (Facultatif) Filtrez la liste pour inclure des alertes pour un type d’entité spécifique ou recherchez une chaîne de texte dans le nom du modèle. Les requêtes de recherche ne respectent pas la casse.

1. Dans la ligne du modèle, cliquez sur ![Supprimer](/help/search-social-commerce/assets/delete-new.png "Supprimer").

1. Dans la boîte de message de confirmation, cliquez sur **[!UICONTROL Delete]**.

## Paramètres du modèle d’alerte personnalisé {#alert-template-settings}

| Section | Paramètre | Description |
|--- |--- |--- |
| | [!UICONTROL Alert name] | Nom unique de l’alerte. Il doit contenir au moins cinq caractères. |
| | [!UICONTROL What entity to monitor?] | (Nouveaux modèles d’alerte uniquement) Type d’entité à évaluer : <i>[!UICONTROL Portfolio]</i>, <i>[!UICONTROL Campaign]</i>, <i>[!UICONTROL Ad Group]</i>, <i>[!UICONTROL Keyword]</i>, <i>[!UICONTROL Ad]</i>, <i>[!UICONTROL Account]</i> ou <i>[!UICONTROL Product Group]</i>. |
| [!UICONTROL Alert me when] | \[Conditions définies\] | Conditions de déclenchement de l’alerte à l’heure spécifiée sous [!UICONTROL Notify me]. Les colonnes disponibles varient selon le type d’entité. Toutes les conditions sont réunies à l’aide de la fonction booléenne ET, ce qui signifie que toutes les conditions spécifiées doivent être remplies.<ul><li><p>Pour définir une condition, procédez comme suit :</p><ol><li><p>Dans le menu [!UICONTROL Select Condition], sélectionnez un nom de colonne. Vous pouvez éventuellement saisir une chaîne de texte pour filtrer les noms des colonnes.</p></li><li><p>Définissez la condition sur la colonne :</p><ul><li><p>(Conditions sans champs de saisie) Cliquez sur ![Flèche vers le bas](/help/search-social-commerce/assets/arrow-down-expand.png "Flèche vers le bas") en regard du deuxième menu, puis cochez les cases en regard de chaque valeur à inclure.</p></li><li><p>(Toutes les autres conditions avec des champs de saisie) Select un opérateur dans le deuxième menu, puis saisissez la valeur applicable.</p><p>Par exemple, si vous avez sélectionné la colonne [!UICONTROL Clicks] et que vous souhaitez renvoyer uniquement des lignes contenant plus de 100 clics, sélectionnez [!UICONTROL greater than] et saisissez 100 dans le champ de saisie.</p><p>Selon le type de données, les opérateurs disponibles peuvent inclure <i>[!UICONTROL greater than]</i>, <i>[!UICONTROL less than]</i>, <i>[!UICONTROL equals]</i>, <i>[!UICONTROL contains]</i>, <i>[!UICONTROL doesn't contain]</i>, <i>[!UICONTROL starts with]</i>, <i>[!UICONTROL ends with]</i>, <i>[!UICONTROL no value]</i>, <i>[!UICONTROL has value]</i>, <i>[!UICONTROL before]</i>, <i>[!UICONTROL after]</i> ou <i>[!UICONTROL no date]</i>.</p><p>Pour les mesures numériques prises en charge, vous pouvez également sélectionner [!UICONTROL increases by] ou [!UICONTROL decreases by] pour comparer les performances sur plusieurs périodes. Ces opérateurs ne sont pas disponibles pour des propriétés telles que [!UICONTROL Budget]. Saisissez un montant positif pour identifier une augmentation ou une diminution d&#39;au moins ce montant, puis sélectionnez le [!UICONTROL Date comparison format] décrit ci-dessous.</p><p>**Remarque :** les valeurs de texte ne sont pas sensibles à la casse. Par exemple, si vous filtrez par campagnes avec « loan » dans le nom, les résultats peuvent inclure « Consumer Loans » et « loan applications » (demandes de prêt).</p></li></ul></li></ol></li><li><p>Pour ajouter une autre condition, cliquez sur [!UICONTROL Add Condition] et définissez la condition dans la nouvelle ligne.</p></li><li><p>Pour supprimer une condition, cliquez sur ![Supprimer](/help/search-social-commerce/assets/delete.png "Supprimer") en regard de la condition.</p></li></ul> |
| [!UICONTROL Alert me when] | [!UICONTROL Date comparison format] | (Lorsqu&#39;au moins une condition utilise [!UICONTROL increases by] ou [!UICONTROL decreases by]) Comment exprimer le changement entre la période sélectionnée et la période de comparaison :<ul><li><i>[!UICONTROL Variance(#)]</i> (valeur par défaut) : exprimez la modification sous la forme d’une valeur numérique. Les valeurs de condition de comparaison affichent un suffixe #.</li><li><i>[!UICONTROL Percentage(%)]</i> : Exprimez la modification en pourcentage. Les valeurs de condition de comparaison affichent un suffixe de %.</li></ul>Le format sélectionné s’applique à toutes les mesures utilisant la comparaison de dates dans l’alerte. Cela n&#39;a aucune incidence sur les autres conditions. La modification du format ne convertit pas les valeurs que vous avez saisies ; passez en revue les valeurs de condition de comparaison et ajustez-les si nécessaire. |
| [!UICONTROL Data Window] | [!UICONTROL Select date range] | Période glissante pour laquelle évaluer les conditions de l’alerte. Les mesures sont évaluées de manière agrégée sur l’ensemble de la période. Select un paramètre prédéfini, de *[!UICONTROL Yesterday]* à *[!UICONTROL Last 180 Days]*, ou sélectionnez *[!UICONTROL Custom]* pour spécifier un décalage de [!UICONTROL Window length] et [!UICONTROL Starting from]. Les fenêtres personnalisées sont des intervalles relatifs, et non des dates calendaires fixes, et avancent au fur et à mesure que l’alerte s’exécute.<br><br>Pour les conditions qui utilisent [!UICONTROL increases by] ou [!UICONTROL decreases by], Search, Social et Commerce sélectionne automatiquement la période de comparaison précédente de la même longueur. Par exemple, il compare [!UICONTROL Last 7 Days] à [!UICONTROL Previous 7 Days]. Une fenêtre personnalisée de sept jours est comparée aux sept jours immédiatement avant cette fenêtre. |
| [!UICONTROL Data Window] | [!UICONTROL Window length] | (Lorsque [!UICONTROL Custom] est sélectionné) Le nombre de jours dans l’intervalle glissant. Entrez un nombre entier d&#39;au moins 1. La valeur initiale est de 7 jours. |
| [!UICONTROL Data Window] | [!UICONTROL Starting from] | (Lorsque [!UICONTROL Custom] est sélectionné) Décalage, en jours, utilisé pour positionner l’intervalle glissant. Entrez un nombre entier d&#39;au moins 1. La valeur initiale est de 1 jour. Examinez l’intervalle calculé affiché sous les champs de fenêtre personnalisée. Les valeurs enregistrées sont restaurées lorsque vous modifiez le modèle d’alerte. |
| [!UICONTROL Notify me] | [!UICONTROL Trigger frequency] | Fréquence à laquelle l’alerte vérifie les conditions spécifiées et, lorsque toutes les conditions sont remplies, envoie des notifications par e-mail. Select [!UICONTROL Daily], [!UICONTROL Weekly] ou [!UICONTROL Every month], puis sélectionnez le jour et l’heure applicables. **Remarque :** Cette valeur n&#39;affecte pas la période d&#39;évaluation. |
| [!UICONTROL Notify me] | [!UICONTROL Email Recipients] | (Modifiable uniquement par le créateur du modèle d’alerte ; en lecture seule pour tous les autres) Utilisateurs enregistrés de Search, Social et Commerce auxquels envoyer des notifications lorsqu’une alerte est déclenchée. Par défaut, le nom de votre compte utilisateur est sélectionné. Vous pouvez éventuellement ajouter ou supprimer des utilisateurs ayant accès aux données de l’annonceur.<br><br>Lorsque l&#39;alerte comprend jusqu&#39;à 1 000 enregistrements, une version CSV de l&#39;alerte est jointe à l&#39;e-mail. |

<!-- Confirm the intended Starting from offset before adding a dated example. The current UI derives the window start by adding Window length and Starting from, rather than treating Starting from as the window's ending date. -->

<!--

Not available as of 5/22:

## Export data for triggered alerts {#alert-export-data}

You can export data for a triggered alert or data for the most recently triggered alert for an alert template as a [!DNL Microsoft Excel] workbook ([XLS](/help/search-social-commerce/glossary.md#w-x) file), a tab-separated values ([TSV](/help/search-social-commerce/glossary.md#s-t)) file, or a comma-separated values ([CSV](/help/search-social-commerce/glossary.md#c-d)) file. Downloadable reports are available for ten days after the alert is triggered and are then automatically deleted.

1. Do either of the following:

   * (To export data for the most recently triggered alert for an alert template) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert") > **[!UICONTROL View Custom Alerts]**, which opens to the [!UICONTROL Alert Templates] tab.

   * (To export data for a specific triggered alert) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert"). Click **[!UICONTROL Triggered Alerts]**.

1. In the [!UICONTROL Export] column next to the template or report name, click the name of a format, and then open or save the file according to your browser's normal procedure:

   * **[!UICONTROL XLS]:** For an [!DNL Excel] workbook with a single worksheet (XLS). The report includes one worksheet, labeled at the top with the parameters, with one row for each included component when data for the component is available. Rows with no data are omitted. Basic reports include a total for each numeric column.

   * **[!UICONTROL TSV]:** For a TSV file. The report includes the parameters and one row for each included component.

   * **[!UICONTROL CSV]:** For a CSV file. The report includes the parameters and one row for each included component.

-->
