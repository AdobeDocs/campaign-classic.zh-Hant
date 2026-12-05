---
product: campaign
title: 其他v7整合特性
description: 瞭解僅適用於Campaign v7內部部署和混合部署適用於Campaign v8中提供的整合
feature: Integrations
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: 187621a5-98a5-4137-b448-3a17c1934003
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
  - id: e8d937ec-9046-41b5-834b-d22a624e0d37
    internal-label: Campaign overview
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 130c4ff598cebc007b35158b6f85310c3fc54609
workflow-type: tm+mt
source-wordcount: '984'
ht-degree: 1%
---
# 其他v7整合特性 {#other-v7-specificities}

以下整合是Campaign v7和v8的通用功能。 這些記錄在[Campaign v8檔案](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/connect/integration){target="_blank"}中。 此頁面說明僅適用於內部部署和混合部署的專案。

## Experience Cloud觸發器 {#triggers}

如需如何使用此功能的詳細資訊，請參閱[Campaign v8檔案](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/connect/ac-triggers){target="_blank"}。

以下是內部部署和混合部署的特性：

* 若要實作Experience Cloud觸發器，請將驗證型別更新至組態檔&#x200B;**config-&lt;instance-name>.xml**&#x200B;中的Developer Console專案，然後執行`config -reload`並重新啟動管線化程式：

  ```
  <pipelined ... authType="imsJwtToken"  ... />
  ```

* 設定管道選項後，請重新啟動管道化程式以使變更生效：

  ```
  nlserver restart pipelined@instance
  ```

* 如果管道化程式失敗，並出現「沒有任務對應到遮罩pipelined@instance」錯誤，表示您的Adobe Campaign版本不支援管道。 檢查管線元素是否存在於組態檔案中。 如果沒有，請升級至Campaign 20.3 / Gold Standard 11或更新版本。
* 如果管線處理序失敗，並出現「主體必須是有效的組織或使用者端」錯誤，請檢查組織ID (ImsOrgId)是否設定在&#x200B;**serverConf.xml**&#x200B;檔案中。 同時檢查執行個體組態檔案中的空白組織ID是否會覆寫預設組織ID。 若是如此，請將其移除。

## Adobe Experience Manager {#aem}

如需如何使用此功能的詳細資訊，請參閱[Campaign v8檔案](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/connect/ac-aem){target="_blank"}。

以下是內部部署和混合部署的特性：

我們強烈建議您為AEM建立專屬的安全區域。 如需詳細資訊，請參閱[安裝指南](../../installation/using/security-zones.md)。 若要允許Adobe Experience Manager透過登入和密碼連線至Adobe Campaign，請開啟&#x200B;**serverConf.xml**&#x200B;設定檔、存取所選安全性區域的&#x200B;**allowUserPassword**&#x200B;屬性，並將其設定為&#x200B;**true**。

## 資產 {#assets}

如需如何使用此功能的詳細資訊，請參閱[Campaign v8檔案](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"}。

以下是內部部署和混合部署的特性：

在Adobe Campaign內部部署環境的內容中，除非AEM Assets也是內部部署，否則無法與Assets整合。

從Adobe Experience Cloud共用的Assets可用於您的電子郵件和登入頁面，如下所示：

1. 建立新電子郵件或新登陸頁面。

   如果您使用Adobe Experience Manager資產庫的資產，請使用在[設定整合](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/connect/configuring-access-to-assets#integrating-with-aem-assets){target="_blank"}時建立的傳遞範本（Campaign v8檔案）。

   如果您沒有此特定範本，請確定在傳遞&#x200B;**Properties**&#x200B;中，**[!UICONTROL Content editing mode]** （**[!UICONTROL Advanced]**&#x200B;索引標籤）已設定為&#x200B;**DCE**，並且已提供您要用來存取AEM Assets資源程式庫的AEM外部帳戶。

1. 在編輯視窗中，選取選項以新增影像：

   * 如果您使用[標準編輯模式](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/emails/defining-the-email-content.html?lang=zh-Hant#adding-images){target="_blank"}，請選取&#x200B;**[!UICONTROL Image]** > **[!UICONTROL Select a shared asset]**。

     ![](assets/dam_insert_image_standard.png)

   * 如果您使用[進階編輯模式](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/content/editing-html-content/about-campaign-html-editor){target="_blank"} （Campaign v8檔案） (DCE)，請移至影像區塊，然後透過內容功能表選取&#x200B;**[!UICONTROL Select a shared asset]**。

     ![](assets/dam_insert_image_dce.png)

     >[!NOTE]
     >
     >使用DCE時，您無法從[網頁存取](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/new/campaign-ui#ui-access){target="_blank"} （Campaign v8檔案）的Adobe Campaign插入共用影像。

1. 在開啟的選取範圍視窗中，選取影像，然後確認。

   可用的影像來自您的Adobe Experience Cloud資料庫或AEM Assets資料庫，視您的Adobe Campaign執行個體的設定方式而定。 請參閱[設定Assets的存取權](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"} （Campaign v8檔案）區段。

   ![](assets/dam_shared_image_selection.png)

>[!NOTE]
>
>如果您透過Adobe Target整合，則可以使用共用影像作為預設影像。 請參閱[此頁面](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/connect/ac-at){target="_blank"} （Campaign v8檔案）。

## Adobe Target {#target}

如需如何使用此功能的詳細資訊，請參閱[Campaign v8檔案](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/connect/ac-at){target="_blank"}。

以下是內部部署和混合部署的特性：

作為託管或混合型客戶，請聯絡您的Adobe代表，以設定與Adobe Target的整合。 下列步驟僅適用於內部部署客戶。

這項整合需要：

* [!DNL Adobe CX Enterprise]和Adobe Target組織
* 已指定Adobe Target rawbox來與Adobe Campaign建立連線

若要在Adobe Campaign中設定這項整合，請遵循下列步驟：

1. 安裝&#x200B;**[!UICONTROL Integration with the Adobe Experience Cloud]**&#x200B;內建套件。 [了解更多](../../platform/using/working-with-data-packages.md#installing-a-standard-package)

   此套件可讓您透過Digital Asset Manager存取共用資產。

1. 啟用透過IMS （Adobe ID連線服務）的連線，以在您的電子郵件中使用透過Adobe Experience Cloud共用的影像。 [了解更多](../../integrations/using/about-adobe-id.md)
1. 瀏覽至&#x200B;**[!UICONTROL Administration > Platform > Options]**&#x200B;以設定Adobe Target的伺服器和組織（租使用者）選項：

   ![](assets/tar_options.png)

   * **[!UICONTROL TNT_EdgeServer]**：用於整合的Adobe Target伺服器。 依預設，已選取此選項。 此值對應至Adobe Target **[!UICONTROL Domain Server]**，後面接著值&#x200B;**/m2**。 例如： **tt.omtrdc.net/m2**。
   * **[!UICONTROL TNT_TenantName]**： Adobe Target組織名稱。 此值對應至Adobe Target **[!UICONTROL Client]**&#x200B;的名稱。

>[!CAUTION]
>
>對於混合式與託管式架構，必須在所有伺服器上設定這些選項，包括[中間來源伺服器](../../installation/using/mid-sourcing-server.md)和[執行執行個體](../../message-center/using/configuring-instances.md#execution-instance)。

## 客群共用 {#audience-sharing}

如需如何使用此功能的詳細資訊，請參閱[Campaign v8檔案](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences){target="_blank"}。

以下是內部部署和混合部署的特性：

在您將對象共用整合的請求提交至Adobe之前，請確定您的系統上已啟用Adobe Identity Management系統(IMS) 。 [了解更多資訊](../../integrations/using/about-adobe-id.md)。
