---
title: Paramètres de destination des rapports
description: Affichez les détails requis pour vos destinations de rapport, par type de destination.
feature: DSP Custom Reports
exl-id: 1437ceea-111a-4c2e-a439-037b3a35865c
TQID: 'https://experienceleague.adobe.com/VB5UY9vm147LQJMKKyGOlhZdNcq6mVDYTT0Ef4RcwVs'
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
  - id: e8b92199-d82f-4b20-9fc3-ffe694f93ce5
    internal-label: Planner
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: d5a6146a6904947286f570f9acf0566b21d5b909
workflow-type: tm+mt
source-wordcount: '486'
ht-degree: 0%
---
# Paramètres de destination des rapports

Les détails requis pour les destinations de rapports autres que les e-mails varient selon le type de destination.

>[!NOTE]
>
> Vous pouvez également diffuser vos rapports personnalisés aux destinataires des e-mails, qui n’ont pas besoin d’une destination de rapport enregistrée. Vous pouvez spécifier des destinataires d’e-mail, au lieu des destinations enregistrées, dans les paramètres du rapport.

## [!UICONTROL FTP]

**[!UICONTROL Name]:** Un nom pour vous aider à identifier la destination.

**[!UICONTROL Server]:** Nom d’hôte du serveur.

**[!UICONTROL Port]:** numéro de port à utiliser sur le serveur. La valeur par défaut est *[!UICONTROL 21]*.

**[!UICONTROL Username]:** Nom d&#39;utilisateur pour la connexion au serveur.

**[!UICONTROL Password]:** Mot de passe de connexion au serveur.

**[!UICONTROL Path (Optional)]:** Chemin d’accès au serveur vers lequel les fichiers sont chargés.

## [!UICONTROL FTP SSL]

**[!UICONTROL Name]:** Un nom pour vous aider à identifier la destination.

**[!UICONTROL Server]:** Nom d’hôte du serveur.

**[!UICONTROL Port]:** numéro de port à utiliser sur le serveur. La valeur par défaut est *[!UICONTROL 21]*.

**[!UICONTROL Username]:** Nom d&#39;utilisateur pour la connexion au serveur.

**[!UICONTROL Password]:** Mot de passe de connexion au serveur.

**[!UICONTROL Path (Optional)]:** Chemin d’accès au serveur vers lequel les fichiers sont chargés.

## [!UICONTROL Google Sheets] {#google-sheets}

**[!UICONTROL Name]:** Un nom pour vous aider à identifier la destination.

**[!UICONTROL GCP Key (JSON content)]:** contenu de clé JSON complet pour le compte de service [!DNL Google Cloud] utilisé pour la diffusion de rapports, et non un nom de fichier ou un chemin d’accès. La clé doit être une clé de compte de service valide que [!DNL Google] accepte. Lorsque vous enregistrez la destination, DSP valide la clé avec [!DNL Google] mais ne vérifie pas l’accès à la feuille de calcul ou à la feuille de calcul cible du rapport.

Développez **[!UICONTROL How to create a GCP key]** pour obtenir des instructions sur l’activation de [!DNL Google Sheets API], la création d’un compte de service, le téléchargement de sa clé JSON et le partage de la feuille de calcul avec le compte de service en tant que *[!UICONTROL Editor]*.

Partagez chaque feuille de calcul cible avec l’adresse e-mail du compte de service, qui correspond à la valeur `client_email` dans la clé JSON, et autorisez la modification. Si vous remplacez la clé par les informations d’identification d’un autre compte de service, accordez au nouveau compte de service l’accès à toutes les feuilles de calcul utilisées par les rapports liés.

Si la clé est rejetée, vérifiez que le contenu JSON est complet et demandez à votre administrateur [!DNL Google Cloud] si la clé a été désactivée, supprimée ou révoquée. Si la vérification [!DNL Google] expire ou n’est pas disponible, essayez d’enregistrer à nouveau.

>[!IMPORTANT]
>
>La clé JSON contient des informations d’identification privées. Ne l’incluez pas dans les rapports, les feuilles de calcul ou les captures d’écran.

La destination stocke uniquement les informations d’identification. Spécifiez la feuille de calcul et la feuille de calcul cibles dans les [paramètres du rapport](/help/dsp/reports/report-settings.md#google-sheets-delivery). Pour connaître l’ensemble du workflow d’utilisation des données diffusées dans les tableaux de bord [!DNL Google Data Studio], voir « [Utiliser des données de rapport personnalisées dans Google Data Studio](/help/dsp/reports/report-google-data-studio.md) ».

## [!UICONTROL S3]

**[!UICONTROL Name]:** Un nom pour vous aider à identifier la destination.

**[!UICONTROL S3 Bucket URL]:** Chemin d’accès complet au dossier sur le compartiment [!DNL Amazon Simple Storage Service] (S3) vers lequel le rapport est chargé. Exemple : `s3://dsp_account/reports`

**[!UICONTROL Access Key ID]:** ID de clé d’accès au compartiment ([!DNL Amazon S3]) (fourni par [!DNL Amazon]).

**[!UICONTROL Secret Access Key]:** La clé d’accès secrète au compartiment ([!DNL Amazon S3]) (fournie par [!DNL Amazon]).

## [!UICONTROL SFTP]

**[!UICONTROL Name]:** Un nom pour vous aider à identifier la destination.

**[!UICONTROL Server]:** Nom d’hôte du serveur.

**[!UICONTROL Port]:** numéro de port à utiliser sur le serveur. La valeur par défaut est *[!UICONTROL 21]*.

**[!UICONTROL Username]:** Nom d&#39;utilisateur pour la connexion au serveur.

**[!UICONTROL Password]:** Mot de passe de connexion au serveur.

**[!UICONTROL Path (Optional)]:** Chemin d’accès au serveur vers lequel les fichiers sont chargés.

>[!MORELIKETHIS]
>
>* [À propos des destinations de rapport](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [Créer une destination de rapport](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [Modifier un [!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md)
>* [Supprimer une destination de rapport](/help/dsp/reports/report-destinations/report-destination-delete.md)
