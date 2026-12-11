---
title: Utiliser des données de rapport personnalisées dans [!DNL Google Data Studio]
description: Découvrez comment diffuser des données de rapport personnalisé DSP à [!DNL Google Sheets] pour les utiliser dans [!DNL Google Data Studio].
feature: DSP Custom Reports
source-git-commit: 1a2f941788dd063406ba3e8d02a995be21b319b4
workflow-type: tm+mt
source-wordcount: '491'
ht-degree: 0%
---
# Utiliser des données de rapport personnalisées dans [!DNL Google Data Studio]

Vous pouvez diffuser des données de rapport personnalisé DSP vers [!DNL Google Sheets] et utiliser le connecteur natif [!DNL Google Sheets] dans [!DNL Google Data Studio] pour créer des tableaux de bord. DSP transmet les données du rapport à une feuille de calcul ; [!DNL Google Data Studio] lit la feuille de calcul plutôt que de se connecter directement à DSP.

<!-- Author review before publication: Confirm release availability and end-to-end delivery. The supplied workflow specifies replacement rather than appending; the delivery implementation wasn't found for independent verification. Verify empty results, formats, metadata/header removal, numeric/date handling, size limits, and delivery-error notifications. Verify report editing and copying: the inspected UI loads existing subscriptions without restoring the spreadsheet and worksheet metadata used to save Google Sheets targets. -->

Les destinations [!DNL Google Sheets] ne sont pas prises en charge pour les rapports [!UICONTROL Household Conversions].

## Conditions préalables

* Un compte de service [!DNL Google Cloud] avec une clé JSON valide et l’autorisation de modifier la feuille de calcul cible. Voir les « [!UICONTROL Google Sheets] paramètres de destination » dans « [Paramètres de destination des rapports](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets) ».
* Une feuille de calcul et une feuille de calcul [!DNL Google Sheets] existantes pour les données du rapport.
* Accès à [!DNL Google Data Studio] à l’aide d’un compte [!DNL Google] pouvant lire la feuille de calcul.

Utilisez une feuille de calcul dédiée pour la diffusion de DSP. Conservez les données et les formules d’enrichissement dans des feuilles de calcul distinctes et ne configurez pas différents rapports à écrire dans la même feuille de calcul.

## Configurer la diffusion de rapports

1. Suivez la procédure décrite dans la section « [Créer une destination de rapport](/help/dsp/reports/report-destinations/report-destination-create.md) » pour créer une destination [!DNL Google Sheets] à l’aide de **[!UICONTROL GCP Key (JSON content)]** pour le compte de service. Consultez les [exigences en matière d’informations d’identification](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).

1. Suivez la procédure décrite dans la section « [Créer un rapport personnalisé](report-create.md) » pour configurer les données du rapport et planifier la diffusion. Select **[!UICONTROL Google Sheets]** comme **[!UICONTROL Destination Type]**, choisissez la destination enregistrée dans **[!UICONTROL GCP Key]**, puis saisissez les valeurs **[!UICONTROL Spreadsheet ID]** et **[!UICONTROL Sheet Name]**. Consultez les [paramètres de diffusion](report-settings.md) pour connaître les exigences en matière de champ.

1. Une fois le rapport exécuté, vérifiez que les données attendues sont disponibles dans la feuille de calcul.

Chaque diffusion remplace les données de rapport existantes dans la feuille de calcul cible plutôt que d&#39;ajouter de nouvelles lignes.

## Connecter la feuille de calcul à [!DNL Google Data Studio]

Pour créer des tableaux de bord et des visualisations dans [!DNL Google Data Studio], suivez les instructions de [!DNL Google] dans la section « [Se connecter à Google Sheets](https://docs.cloud.google.com/data-studio/connect-to-google-sheets) » pour connecter [!DNL Google Data Studio] à la feuille de calcul configurée dans les paramètres de diffusion de votre rapport DSP.

Avant de créer le tableau de bord, vérifiez la sortie DSP diffusée. Si des lignes de description du rapport (telles qu’un nom de rapport ou un horodatage de génération) apparaissent au-dessus des en-têtes de colonne, laissez ces lignes en dehors de la plage de données du connecteur. Vérifiez que les dates et mesures DSP sont interprétées correctement dans la source de données.

La génération du rapport DSP et l’actualisation des données [!DNL Google Data Studio] sont distinctes. Un planning de rapport DSP contrôle le moment où les nouvelles données sont diffusées à la feuille de calcul ; il ne garantit pas qu&#39;un tableau de bord ouvert affiche immédiatement les nouvelles données.

## Dépannage

* **Impossible d&#39;enregistrer la destination :** Vérifiez les [exigences de clé de compte de service](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).
* **La destination enregistrée n&#39;est pas répertoriée :** Vérifiez les [[!UICONTROL GCP Key] paramètres](report-settings.md#google-sheets-delivery) pour connaître les exigences du compte et les instructions pour actualiser la liste.
* **La feuille de calcul n&#39;est pas mise à jour :** Vérifiez le statut du rapport, l&#39;ID de la feuille de calcul et le nom exact de la feuille de calcul. Vérifiez que la feuille de calcul existe toujours et que le compte de service a toujours l&#39;autorisation de modifier la feuille de calcul. Si vous ne recevez toujours pas les données attendues, contactez l’équipe chargée de votre compte Adobe.
* **Le tableau de bord affiche les anciennes données :** Vérifiez les dernières données de la feuille de calcul avant d&#39;examiner les paramètres d&#39;actualisation de la source de données dans [!DNL Google Data Studio].
* **Les dates ou les mesures ont des types de champ incorrects :** Vérifiez les valeurs sources et les types de champ dans [!DNL Google Data Studio]. Conservez la cohérence des noms et de l’ordre des colonnes du rapport avec la source de données du tableau de bord.
* **Modifications de la clé de compte de service :** Suivez la procédure décrite dans « [Modifier une destination de rapport](/help/dsp/reports/report-destinations/report-destination-edit.md) » à l’aide des [informations d’identification mises à jour](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).

>[!MORELIKETHIS]
>
>* « [À propos des rapports personnalisés](report-about.md) »
>* « [Paramètres de rapport personnalisés](report-settings.md) »
>* « [À propos des destinations de rapport](/help/dsp/reports/report-destinations/report-destination-about.md) »
>* « [Paramètres de destination des rapports](/help/dsp/reports/report-destinations/report-destination-settings.md) »
