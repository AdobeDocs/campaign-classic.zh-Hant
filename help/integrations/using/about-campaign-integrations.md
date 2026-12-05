---
product: campaign
title: 關於 Campaign 整合
description: 使用其他 Adobe 解決方案，並將其不同的功能與 Campaign 結合
feature: Overview
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: ceb584da-bc97-4b71-9499-59df5e6d10c3
TQID: 'https://experienceleague.adobe.com/PUFoWjnwax8oHM3dH-FJDH7b26p4qNBMaJfm2qWGNz0'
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
source-git-commit: 503b0c03759c7ca69626252699555a1c7724c324
workflow-type: tm+mt
source-wordcount: '921'
ht-degree: 4%
---
# 開始使用Adobe Campaign整合 {#about-campaign-integrations}

[!DNL Adobe CX Enterprise]是一組同級最佳的全方位整合式解決方案，建置於具有功能強大的通用解決方案和應用程式集的通用資料平台上。

在[此頁面](https://experienceleague.adobe.com/zh-hant/docs/core-services/interface/administration/integrations){_blank}中進一步瞭解Adobe Campaign與[!DNL CX Enterprise]解決方案之間可用的功能整合。

可與Adobe整合的Adobe Campaign解決方案和應用程式服務完整清單，以及相關檔案，請參閱[本節](#experience-cloud-integrations)。

>[!NOTE]
>
>作為從Campaign v7轉變到v8的一部分，Campaign Classic檔案集已簡化並重新組織。 Campaign v8檔案集中現在提供常見功能。 若要深入瞭解如何將Campaign連線至您的解決方案，請參閱[Campaign v8檔案](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/connect/integration){target=_blank}。
>
>[![影像](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/connect/integration){target="_blank"}

>[!CAUTION]
>
>這些整合需要實作Adobe Identity Management系統(IMS)，才能透過Adobe ID登入。 [在本頁中深入瞭解](../../integrations/using/about-adobe-id.md)。
>

## 連結您的解決方案 {#working-with-experience-cloud-solutions}

多個解決方案可以連結至[!DNL CX Enterprise]。 **組織**&#x200B;是客戶實體，可讓管理員設定群組和使用者，以及控制[!DNL CX Enterprise]中的單一登入(SSO)。 組織的作用就像一個登入公司，涵蓋所有[!DNL CX Enterprise]產品和解決方案。 通常，組織就是您的公司名稱。 但是，一個公司可以有許多組織。

在[Adobe Experience Cloud說明入口網站](https://experienceleague.adobe.com/zh-hant/docs/core-services/interface/administration/organizations){_blank}中詳細說明組織管理和連結[!DNL CX Enterprise]帳戶。

## 身分和Cookie管理 {#id-and-cookies}

安裝Adobe Campaign或將現有安裝與[!DNL CX Enterprise]整合時，[Adobe Experience Cloud Identity Service](https://experienceleague.adobe.com/zh-hant/docs/id-service/using/home){_blank}已啟用。 此服務會取代Adobe Campaign追蹤功能時最先使用的永久Cookie。

Adobe Experience Cloud Identity Service （身分識別服務）提供永續性的通用ID，可識別[!DNL CX Enterprise]中所有解決方案的訪客。

系統會為產生追蹤記錄的收件者指派不重複訪客ID。 此ID將會儲存在&#x200B;**[!UICONTROL nms:trackingLogRcp]**&#x200B;資料表的&#x200B;**[!UICONTROL Requester UUID (@sourceID)]**&#x200B;欄位中。 **在訪客ID服務實作前存在的收件者追蹤資料將不再可用**。

然後，具有相同CNAME的其他[!DNL CX Enterprise]解決方案將會識別該ID。 [了解更多資訊](https://experienceleague.adobe.com/zh-hant/docs/id-service/using/reference/analytics-reference/cname){_blank}。

## [!DNL CX Enterprise]整合 {#experience-cloud-integrations}

下清單格提供可用的[!DNL CX Enterprise]整合檔案的存取權。

### v7和v8的常見整合 {#v8-documentation}

這些整合在Campaign v7和v8中很常見。 這些僅記錄在Campaign v8檔案中。 僅適用於內部部署和混合部署的資訊可在表格連結的頁面中取得。

<table> 
 <thead> 
  <tr> 
   <th> 解決方案與應用程式<br /> </th> 
   <th> 使用案例<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>Adobe Experience Manager</strong><br /> </td> 
   <td> 設定此整合，以直接在<strong>Adobe Experience Manager</strong>.<br />中建立對應至Adobe Campaign資料庫的電子郵件內容或表單 <p><a href="https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/connect/ac-aem" target="_blank">深入瞭解</a>Adobe Campaign - Adobe Experience Manager整合。 另請參閱<a href="other-v7-specificities.md#aem">內部部署和混合式細節</a>。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Target</strong><br /> </td> 
   <td> 設定此整合以插入在Adobe Campaign建立和傳送的電子郵件開啟時由<strong>Adobe Target</strong>動態運算的影像。<br /> <p><a href="https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/connect/ac-at" target="_blank">深入瞭解</a>Adobe Campaign - Adobe Target整合。 另請參閱<a href="other-v7-specificities.md#target">內部部署和混合式細節</a>。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Audience Manager</strong><br /> </td> 
   <td> 設定此整合，以在CX Enterprise解決方案與您使用的應用程式之間共用對象。<br /> <p><a href="https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences" target="_blank">深入瞭解</a>Adobe Campaign - Adobe Audience Manager整合。 另請參閱<a href="other-v7-specificities.md#audience-sharing">內部部署和混合式細節</a>。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Assets</strong><br /> </td> 
   <td> 設定此整合，將您的CX Enterprise資料庫中的資產插入到Adobe Campaign中建立的電子郵件和登入頁面中。<br /> <p><a href="https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">深入瞭解</a>Adobe Campaign - Assets整合。 另請參閱<a href="other-v7-specificities.md#assets">內部部署和混合式細節</a>。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>AEM Assets</strong><br /> </td> 
   <td> 設定此整合，將您<strong>AEM Assets</strong>資料庫的資產插入到Adobe Campaign中建立的電子郵件和登入頁面中。<br /> <p><a href="https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">深入瞭解</a>Adobe Campaign - AEM Assets整合。 另請參閱<a href="other-v7-specificities.md#assets">內部部署和混合式細節</a>。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Experience Cloud觸發器</strong><br /> </td> 
   <td> 設定<strong>Adobe Experience Cloud Triggers</strong>與Adobe Campaign之間的整合，以針對Adobe Analytics在您網站上追蹤的特定行為，傳送個人化電子郵件給您的客戶。<br /> <p><a href="https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/connect/ac-triggers" target="_blank">深入瞭解</a>Adobe Campaign - Experience Cloud觸發器整合。 另請參閱<a href="other-v7-specificities.md#triggers">內部部署和混合式細節</a>。</p><br /> </td> 
  </tr> 
 </tbody> 
</table>

### V7整合 {#v7-documentation}

<table> 
 <thead> 
  <tr> 
   <th> 解決方案與應用程式<br /> </th> 
   <th> 使用案例<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>Adobe即時客戶資料平台(RTCDP)</strong><br /> </td> 
   <td> 設定Adobe Campaign與Adobe Real-time Customer Data Platform (RTCDP)之間的整合，以共用區段資料並將對象匯入至Adobe Campaign。<br /> <p><a href="../../integrations/using/get-started-sources-destinations.md">深入瞭解</a> Campaign - Adobe Real-time Customer Data Platform整合。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Identity Management系統(IMS) - Adobe ID</strong><br /> </td> 
   <td> 設定Adobe IMS以使用與其他Adobe Campaign解決方案相同的Adobe ID連線至CX Enterprise。<br /> 必須使用Adobe ID登入，才能使用連結至CX Enterprise整合的特定功能。<br /> <p><a href="../../integrations/using/about-adobe-id.md">進一步瞭解</a>如何使用Adobe Campaign實作Adobe ID。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Analytics聯結器</strong><br /> </td> 
   <td> 設定此整合以允許Adobe Campaign和Adobe Analytics透過關於電子郵件行銷活動後使用者行為的區段互動。 相反地，它會將Adobe Campaign傳送之電子郵件行銷活動的指標和屬性傳送至Adobe Analytics。<br /> <p><a href="../../integrations/using/gs-aa.md">深入瞭解</a> Campaign - Analytics聯結器整合。</p><br /> </td> 
  </tr> 
 </tbody> 
</table>
