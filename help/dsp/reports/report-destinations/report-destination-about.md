---
title: À propos des destinations de rapport
description: Découvrez comment gérer les emplacements de diffusion pour vos rapports personnalisés.
feature: DSP Custom Reports
exl-id: f1cc7a0d-13cb-4a27-816b-897f373984a6
TQID: 'https://experienceleague.adobe.com/l9Fbughu2gYhR6rZujlWI0NNXtvMXtk3flVcmYZTceQ'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 8731ed75ef127c285618a232d247df931d0b7bcf
workflow-type: tm+mt
source-wordcount: '223'
ht-degree: 3%
---
# À propos des destinations de rapport

Vous pouvez créer et gérer des emplacements de diffusion, appelés *[!DNL report destinations]*, pour vos rapports personnalisés. Une fois la configuration des destinations de rapport effectuée, vous pouvez configurer chacun de vos rapports personnalisés pour qu’ils soient diffusés vers un ou plusieurs emplacements d’un seul type de destination. Une fois un rapport enregistré, vous ne pouvez plus modifier le type de destination.

## Disponible [!UICONTROL Destination Types]

* [!DNL Amazon Simple Storage Service] ([!DNL S3])
* FTP
* FTP SSL (en version bêta)
* [!DNL Google Sheets] : la destination enregistrée contient les informations d’identification du compte de service. Chaque rapport spécifie sa feuille de calcul et sa feuille de calcul cibles séparément, et le formulaire de rapport accepte une cible active. Pour utiliser les données diffusées dans les tableaux de bord [!DNL Google Data Studio], voir « [Utiliser des données de rapport personnalisées dans Google Data Studio](/help/dsp/reports/report-google-data-studio.md) ».
* SFTP

>[!NOTE]
>
> Vous pouvez également diffuser vos rapports personnalisés aux destinataires des e-mails, qui n’ont pas besoin d’une destination de rapport enregistrée. Vous pouvez spécifier des destinataires d’e-mail, au lieu des destinations enregistrées, dans les paramètres du rapport.

## La Vue [!UICONTROL Report Destinations]

La vue [!UICONTROL Report Destinations] affiche toutes vos destinations existantes et le nombre de rapports liés à chacune d’elles. Vous pouvez filtrer la liste par type de destination.

Vous pouvez créer de nouvelles destinations, et modifier et supprimer des destinations existantes, à partir de cette vue.

>[!NOTE]
>
>La mise à jour des informations d’identification pour vos destinations de rapport existantes n’interrompt pas la diffusion des rapports tant que les informations d’identification sont valides.

![Destinations Du Rapport](/help/dsp/assets/report-destinations.png)

>[!MORELIKETHIS]
>
>* [Créer une destination de rapport](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [Paramètres de destination des rapports](/help/dsp/reports/report-destinations/report-destination-settings.md)
>* [Modifier un [!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md)
>* [Supprimer une destination de rapport](/help/dsp/reports/report-destinations/report-destination-delete.md)
