---
title: À propos des rapports personnalisés
description: Découvrez les options permettant de créer des rapports personnalisés manuellement ou d’utiliser des modèles de rapport préconfigurés.
feature: DSP Custom Reports
exl-id: 321062f3-754b-4379-9587-003862c4221b
TQID: 'https://experienceleague.adobe.com/s4EiBrtWrkDbweibjuPa7KAv4s8pMtbLYEG-CEeXBdY'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
  - id: a8f4be51-fec2-5e52-b41e-a611c28e444c
    internal-label: DSP Custom Reports
subfeature_v2:
  - id: cc3b7f3c-58f0-4ba4-b808-391002930fd4
    internal-label: Custom reports
  - id: d9510790-d834-436d-8423-8d69cd50464a
    internal-label: Ads
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 8731ed75ef127c285618a232d247df931d0b7bcf
workflow-type: tm+mt
source-wordcount: '1760'
ht-degree: 0%
---
# À propos des rapports personnalisés

Les rapports personnalisés vous permettent de personnaliser vos données de rapport à l’aide des dimensions de campagne (telles que l’annonceur, l’emplacement, les sites ou les zones géographiques) et des mesures qui vous intéressent le plus. Vous pouvez effectuer l’une des opérations suivantes :

* Configurez les rapports de performances de campagne à un niveau granulaire.

* Faites votre choix parmi les modèles de rapport préconfigurés et, éventuellement, personnalisez-les davantage.

Vous pouvez générer des rapports une fois ou les planifier de manière quotidienne, hebdomadaire ou mensuelle à 03h00 dans le fuseau horaire spécifié, selon des critères précis (par exemple, tous les 15 jours ou le 1er de chaque mois). Une fois qu’un rapport est généré, vous pouvez le télécharger à partir de [!UICONTROL Reports] > [!UICONTROL Custom Reports] ou à partir de [destinations de rapport](/help/dsp/reports/report-destinations/report-destination-about.md) liées parmi les types suivants :

* [!DNL Amazon Simple Storage Service] ([!DNL S3])
* FTP
* FTP SSL <!-- (in beta) -->
* [!DNL Google Sheets]
* SFTP

>[!NOTE]
>
>Vous pouvez également afficher des données à la demande à tous les niveaux d’une campagne (campagne, package, emplacement ou publicité) [dans la vue de gestion de campagne appropriée](/help/dsp/campaign-management/reports/campaign-reports-about.md).

## Types de rapports disponibles

* **[!UICONTROL Custom]:** Ce rapport est un modèle vierge que vous pouvez utiliser pour créer votre propre rapport personnalisé à l’aide de la plupart des dimensions et des mesures. Les rapports [!UICONTROL Conversion], [!UICONTROL Device], [!UICONTROL Geo] et [!UICONTROL Site] sont des variantes de ce modèle avec des colonnes et des dimensions présélectionnées pour leurs cas d’utilisation respectifs.

* Modèles de rapport préconfigurés

  * **[!UICONTROL All-in Cost]** : (annonceurs avec Advertising Creative et Advertising DSP uniquement) utilisez ce rapport pour voir combien Advertising DSP a été attribué aux services publicitaires pour Adobe Creative. Vous pouvez afficher les données de création, d’attribut, de cible et d’autres données aux niveaux de la campagne, du package, de l’emplacement et des annonces.

  * **[!UICONTROL Billing]:** Utilisez ce rapport pour comprendre les mesures de facturation clés, telles que les mesures de dépenses pour la facturation des médias, par campagne. Vous pouvez afficher les détails par date et par attributs de chaque package, vol de package, emplacement, segment, flux ou appareil inclus. Les données ne sont pas disponibles pour les emplacements qui ciblent des ID universels.

    >[!NOTE]
    >
    >Ce rapport est basé sur les segments auxquels des impressions sont attribuées. Lorsqu’une impression appartenant à plusieurs segments est diffusée à un utilisateur ou à un appareil, un seul segment est crédité de l’impression et les dépenses s’ajoutent à votre total (facturé) réel.

  * **[!UICONTROL Content]:** Utilisez ce rapport pour comprendre la diffusion d’impressions et d’autres mesures par dimensions de contenu spécifiées (telles que le genre, la qualité de production et l’évaluation du contenu) afin que vous puissiez optimiser le ciblage et garantir la sécurité de la marque. Outre les dimensions de contenu, le rapport comprend la plupart des dimensions, mesures et filtres standard. Les données par dimension de contenu sont disponibles pour [!DNL FreeWheel], [!DNL Index], [!DNL Magnite], [!DNL Microsoft], [!DNL Nexxen], [!DNL Pubmatic], [!DNL Sharethrough] et [!DNL Triplelift]. Les éditeurs transmettent des signaux de contenu au cours du flux d’enchères, sous réserve de disponibilité.

  * **[!UICONTROL Conversion]:** Utilisez ce rapport pour comprendre les performances de vos campagnes en fonction des mesures de conversion capturées à l’aide du suivi des conversions d’Adobe Advertising. Ce rapport comprend l’attribution multipoint.

  * **[!UICONTROL Custom Creative]:** (annonceurs avec Advertising Creative uniquement) Utilisez ce rapport pour surveiller les performances de vos expériences publicitaires Advertising Creative.

  * **[!UICONTROL Device]:** Utilisez ce modèle prérempli pour afficher les mesures clés par dimensions liées à l’appareil.

  * **[!UICONTROL DSP Self-Attributed Conversions]:** Utilisez ce rapport pour voir la contribution d’Advertising DSP aux conversions, y compris les parcours clients dans lesquels DSP a joué un rôle, mais où une touche ultérieure (un clic de recherche Adobe Advertising, par exemple) a reçu un crédit de dernier clic dans d’autres rapports. Pour plus d’informations, voir « [FAQ sur les rapports personnalisés](/help/dsp/reports/faq-reports.md) ».

    **Important :** ce rapport ne modifie pas la méthodologie d’attribution existante ni l’attribution dans les rapports Adobe Analytics. Il fournit une vue complémentaire spécifique à DSP de la contribution à la conversion.

  * **[!UICONTROL Frequency (by Impression)]:** Utilisez ce rapport pour comprendre la distribution des impressions affichées pour les visiteurs uniques (par exemple, le nombre de visiteurs uniques qui ont vu une impression, deux impressions, trois impressions, etc.). Les données sont disponibles par emplacement ou campagne.

    >[!NOTE]
    >
    >* Les données sont disponibles après le 1er mars 2019.
    >* La fréquence est estimée sur la base d&#39;un échantillonnage de données.
    >* Pour certains stocks, les éditeurs ne transmettent pas d’identifiant d’appareil, ce qui empêche le suivi de la fréquence. Ce rapport inclut uniquement les impressions pour lesquelles un identifiant d’appareil était disponible.

  * **[!UICONTROL Frequency (by App/Site)]:** Utilisez ce rapport pour comprendre la portée de vos annonces par application ou site. Vous pouvez également voir le nombre d’utilisateurs uniques auxquels vos publicités ont été accessibles via une application ou un site spécifique (« utilisateurs uniques distincts »).

    >[!NOTE]
    >
    >* Les données sont disponibles après le 15 novembre 2018.
    >* Pour certains stocks privés, les éditeurs ne transmettent pas d’identifiant d’appareil, ce qui empêche le suivi de la fréquence.

  * **[!UICONTROL Geo]** : utilisez ce modèle prérempli pour afficher les mesures clés par dimensions géographiques.

  * **[!UICONTROL Household Conversions]:** Utilisez ce rapport pour afficher les conversions d’affichage publicitaire au niveau du foyer en fonction de l’adresse IP, plutôt qu’au niveau d’un appareil ou d’un cookie. Utilisez les informations pour mesurer et optimiser les performances des campagnes. Pour plus d’informations, voir « [FAQ sur les rapports personnalisés](/help/dsp/reports/faq-reports.md) ». Les données ne sont pas disponibles pour les emplacements qui ciblent des ID universels. Les destinations [!DNL Google Sheets] ne sont pas prises en charge pour ce type de rapport.

  * **[!UICONTROL Household Reach & Frequency]:** Utilisez ce rapport pour afficher les impressions, la portée et la fréquence pour une seule dimension dans les formats d’annonce publicitaire au niveau d’un foyer en fonction de l’adresse IP, plutôt qu’au niveau d’un appareil ou d’un cookie. Utilisez les informations pour optimiser votre mix média, améliorer les performances et identifier les opportunités de portée incrémentielle. Pour plus d’informations, voir « [FAQ sur les rapports personnalisés](/help/dsp/reports/faq-reports.md) ». Les données ne sont pas disponibles pour les emplacements qui ciblent des ID universels.

  * **[!UICONTROL Margin]:** Utilisez ce rapport pour afficher la marge, le profit et d’autres mesures de dépenses clés par campagne ou emplacement. Les données ne sont pas disponibles pour les emplacements qui ciblent des ID universels.

  * **[!UICONTROL Path to Conversion]:** Utilisez ce rapport pour identifier comment optimiser les budgets et personnaliser les annonces en fonction des séquences d’interaction publicitaire les plus performantes. Le rapport présente la séquence des points d’interaction au sein d’un même foyer qui mènent à chacune des mesures de conversion sélectionnées dans la plage de données spécifiée. Le rapport utilise une période de recherche en amont spécifiée entre la première interaction et une conversion et peut inclure une dimension :

    * [!UICONTROL Channel Assist Type] : indique comment les canaux marketing suivants ont facilité le processus de conversion : [!UICONTROL Audio Impression], [!UICONTROL CTV Impression], [!UICONTROL Display Click], [!UICONTROL Display Impression], [!UICONTROL Native Click], [!UICONTROL Native Impression], [!UICONTROL Search Click], [!UICONTROL Video Click] ou [!UICONTROL Video Impression].

    * [!UICONTROL Campaign ID] ou [!UICONTROL Campaign Name] : indique les campagnes qui ont aidé le processus de conversion.

    * [!UICONTROL Ad ID] ou [!UICONTROL Ad Name] indique les publicités DSP qui ont généré des conversions.

    * [!UICONTROL Ad ID & Paid Keyword (SSC)] ou [!UICONTROL Ad Name & Paid Keyword (SSC)] indique quels mots-clés Search, Social et Commerce ont donné lieu à des conversions.

    Les colonnes du rapport incluent « [!UICONTROL Event #1] » à « [!UICONTROL Event #10] », « [!UICONTROL Path Length] », « % \&lt;Nom de la mesure de conversion 1\> », « % \&lt;Nom de la mesure de conversion 2\> », etc.

    Jusqu’aux 10 points d’interaction les plus récents sont inclus. Les lignes du chemin sont classées en fonction du nombre de conversions.

    Pour une comparaison de ce rapport avec les rapports créés par [!DNL Advanced Measurement Services] et Adobe Analytics, voir « [FAQ sur les rapports personnalisés](/help/dsp/reports/faq-reports.md) ».

  * **[!UICONTROL Path Length]:** Utilisez ce rapport pour suivre le nombre de points d’interaction utilisateur requis pour les conversions au fil du temps afin que vous puissiez choisir la fréquence publicitaire optimale. Le rapport indique le nombre de conversions par longueur de chemin (points d’interaction), par exemple le nombre de conversions qui se sont produites après qu’un utilisateur n’a eu qu’une seule interaction publicitaire, deux interactions publicitaires, etc. Le rapport peut inclure des données pour plusieurs mesures de conversion et utilise une période de recherche en amont spécifiée entre la première interaction et une conversion. Les colonnes du rapport incluent « [!UICONTROL Path Length] », « [!UICONTROL Number of] \&lt;Nom de la mesure de conversion 1\> », « % \&lt;Nom de la mesure de conversion 1\> », « \&lt;Nom de la mesure de conversion 2\> », « % \&lt;Nom de la mesure de conversion 2\> », etc.

    Les données sont affichées pour chaque longueur de chemin allant jusqu’à 10 ; les données pour les longueurs de chemin supérieures à 10 sont regroupées.

  * **[!UICONTROL Segment]:** Utilisez ce modèle prérempli pour évaluer les performances par segment ciblé. Le rapport comprend le nom, la description et la clé du segment, ainsi que le nom du fournisseur de segments. Vous pouvez inclure des mesures de conversion et des données d’objectif personnalisées, mais pas de fréquence ni de mesures au niveau du foyer.

    >[!NOTE]
    >* Si une impression correspond à plusieurs segments, l’impression et toutes ses mesures standard, dépenses et performances sont attribuées à chaque segment correspondant. Les mesures des lignes de segment combinées peuvent être supérieures aux totaux de votre campagne.
    >* Les mesures de conversion et les données d’objectif personnalisées pour les segments sont disponibles après le 2 août 2019. Toutes les autres données pour les segments seront disponibles à partir du 1er juin 2018.

  * **[!UICONTROL Site]:** Par défaut, inclut les mesures standard, les dépenses nettes totales des médias et les dépenses nettes totales facturables par site.

  * **[!UICONTROL Time to Conversion]:** Utilisez ce rapport pour déterminer l’intervalle de recherche en amont d’attribution optimal et pour identifier les campagnes dont les temps de conversion sont plus longs, qui peuvent bénéficier d’un reciblage. Le rapport indique le nombre de conversions par la durée en jours entre la dernière interaction (exposition publicitaire ou clic) et la conversion. Le rapport peut inclure des données pour plusieurs mesures de conversion et utilise une période de recherche en amont spécifiée entre la première interaction et une conversion. Les colonnes du rapport incluent « [!UICONTROL Time Taken (in days)] », « [!UICONTROL Number of] \&lt;Nom de la mesure de conversion 1\> », « % \&lt;Nom de la mesure de conversion 1\> », « \&lt;Nom de la mesure de conversion 2\> », « % \&lt;Nom de la mesure de conversion 2\> », etc. Les conversions dont la durée est supérieure à la période de recherche en amont sont regroupées dans une ligne (par exemple, si le rapport utilise une période de recherche en amont de 30 jours, toutes les conversions dont la durée est supérieure à 30 jours sont regroupées dans une ligne avec une valeur « [!UICONTROL Time Taken (in days)] » de « 30+ »).

## Compte rendu des performances entre comptes {#cross-account-reporting}

Toute organisation disposant de plusieurs comptes DSP peut éventuellement activer les données entre comptes dans des rapports personnalisés, en fonction des besoins de l’organisation. Par exemple, vous pouvez donner au compte A l’accès aux données du compte B et donner au compte B l’accès aux données du compte C (mais pas au compte A). Pour activer et configurer cette fonctionnalité, contactez l’équipe chargée de votre compte Adobe.

Une fois la fonctionnalité activée pour votre organisation, vous pouvez [filtrer](report-settings.md) l’un des types de rapports suivants par compte : [!UICONTROL Custom], [!UICONTROL Site], [!UICONTROL Segment], [!UICONTROL Geo], [!UICONTROL Device], [!UICONTROL Frequency (by Impression)] et [!UICONTROL Conversion].

Les paramètres de votre compte à l’adresse [!UICONTROL Settings] > [!UICONTROL Account] indiquent a) les autres comptes dont les données sont disponibles pour votre compte et b) les autres comptes qui peuvent accéder aux données de votre compte.

## La vue [!UICONTROL Custom Reports]

[!UICONTROL Reports] > [!UICONTROL Custom Reports] répertorie vos rapports existants, y compris les rapports générés, ceux planifiés pour une génération ultérieure et ceux qui ont échoué. La colonne « [!UICONTROL Report Run] » indique les dates de déclenchement du rapport à partir du 22 août 2024. Par défaut, tous les rapports non archivés créés par l’utilisateur sont répertoriés, le plus récent en haut. Vous pouvez filtrer davantage la liste par statut, que le rapport soit récurrent ou ponctuel, le type de rapport, le type de destination et le créateur du rapport.

Vous pouvez créer des rapports personnalisés, modifier des rapports existants ou les dupliquer pour créer de nouveaux rapports, exécuter des rapports immédiatement, télécharger n’importe quelle instance de rapport des quatre derniers mois et supprimer des rapports.

## Statuts des rapports {#custom-report-status}

* **[!UICONTROL Yet to start]:** Le rapport n&#39;a jamais été exécuté.

* **[!UICONTROL Report generating]:** Le rapport est en cours de création.

* **[!UICONTROL Ready to download]:** (rapports récurrents uniquement) Une ou plusieurs instances du rapport peuvent être téléchargées et d’autres instances de rapport sont planifiées.

* **[!UICONTROL Failed]:** Le traitement du rapport a échoué. Pour savoir pourquoi des instances de rapport individuelles ont échoué pour une ligne de rapport, cliquez sur ![la flèche vers le bas](/help/dsp/assets/chevron-down.png "la flèche vers le bas") en regard de [!UICONTROL Download]. Les tâches de rapport ayant échoué sont indiquées par une icône d&#39;erreur (![indicateur d&#39;erreur](/help/dsp/assets/indicator-critical.png "indicateur d&#39;erreur")). Pour obtenir une description de l’erreur, placez le curseur sur l’icône d’erreur.

* **[!UICONTROL Completed]:** Pour les rapports non récurrents, le rapport est terminé. Pour les rapports récurrents, toutes les instances de rapport sont terminées. Vous pouvez télécharger tous les rapports terminés au cours des quatre derniers mois.

* **[!UICONTROL Archived]:** Le rapport est archivé et ne peut pas être exécuté. Ce statut est défini lorsque la génération d’un rapport échoue plusieurs fois. Actuellement, vous ne pouvez pas définir ce statut à partir de l’interface utilisateur.

>[!MORELIKETHIS]
>
>* [Créer un rapport personnalisé](/help/dsp/reports/report-create.md)
>* [Télécharger un rapport personnalisé](/help/dsp/reports/report-download.md)
>* [Paramètres de rapport personnalisés](/help/dsp/reports/report-settings.md)
>* [Questions fréquentes sur les rapports personnalisés](/help/dsp/reports/faq-reports.md)
>* [Types de rapports de performances dans les vues de gestion de campagnes](/help/dsp/campaign-management/reports/campaign-reports-about.md)
>* [Colonnes de rapport disponibles](/help/dsp/reports/report-columns.md)
>* [À propos des destinations de rapport](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [Utiliser des données de rapport personnalisées dans Google Data Studio](/help/dsp/reports/report-google-data-studio.md)
