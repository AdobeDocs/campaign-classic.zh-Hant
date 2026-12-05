---
product: campaign
title: 開始使用報告功能
description: 瞭解Campaign Classic v7的報告功能，並找到Campaign v7和v8的常見頁面
feature: Reporting, Monitoring
exl-id: 5c0f1a52-3d4e-4b7a-9a59-6f1b2c8d7e41
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: cfda811a-e413-43a4-adf0-7370888f5cfc
    internal-label: Customize reports
  - id: afe938ea-bc18-44a4-a3fb-03e1031466cb
    internal-label: Cubes and multidimensional analysis
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
source-git-commit: 64e07f44352a5e0f6463e61cd3352c2193e553f3
workflow-type: tm+mt
source-wordcount: '616'
ht-degree: 6%
---
# 開始使用報告功能 {#reporting-overview}

>[!NOTE]
>
>作為從Campaign v7轉變到v8的一部分，Campaign Classic檔案集已簡化並重新組織。 Campaign v8檔案集中現在提供常見功能。 若要深入瞭解報告，請參閱[Campaign v8檔案](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target=_blank}。
>
>[![影像](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}

Adobe Campaign可讓您使用內建報表、描述性分析、自訂報表和多維資料集，針對資料庫的資料產生統計資料。 這些功能中大部分對Campaign v7和v8都是通用的：它們都記錄在Campaign v8檔案中。 此頁面會列出這些專案。 此外，影片也會展示Campaign Classic v7的專屬功能。

## Campaign v7和v8中的報告 {#v8-documentation}

* [開始使用報告](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}：報告工具和內建報告。
* [內建報告](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports){target="_blank"}：如何存取這些報告，以及[全域報告](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/analytics/reports/ac-reports/global-reports){target="_blank"}和[傳遞報告](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/analytics/reports/ac-reports/delivery-reports){target="_blank"}。
* [報告最佳實務](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/analytics/reports/best-practices){target="_blank"}：分析您的需求並最佳化報告的設計。
* [分析母體](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/analytics/reports/analyzing-populations/about-descriptive-analysis){target="_blank"}：使用助理建立描述性分析報告、管理報告及使用案例。
* [建立新報告](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/analytics/reports/custom-reports){target="_blank"}：建立自訂報告的關鍵步驟，然後[建立新報告](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/analytics/reports/creating-new-reports/creating-a-new-report){target="_blank"}，收集資料、表格、圖表、配置、條件式內容、進階功能、屬性、存取和動作。
* [開始使用立方體](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/analytics/reports/cubes/gs-cubes){target="_blank"}：建立立方體和指標，並使用樞紐分析表來探索資料。

## Campaign v7的報告細節 {#v7-specificities}

### 磁碟區 {#volumes}

* 使用Marketing Analytics模組時，報表資料不可超過1,000萬行。
* 以立方體為基礎的報表，僅能用作500萬條事實線以下資料磁碟區的標準。

>[!CAUTION]
>
>**Marketing Analytics**&#x200B;是Adobe Campaign模組。 您必須將它安裝在您的執行個體上，才能使用立方結構和樞紐分析表。

### 電子郵件傳送率 {#delivery-rates}

在Campaign v7中，電子郵件傳遞的&#x200B;**成功**&#x200B;率演化如下：

* 當訊息轉送至MTA時，速率從100%開始，記錄檔為&#x200B;**已傳送**。
* 當報告硬跳出時，速率會降低，記錄檔為&#x200B;**失敗**。
* 報告暫時跳出時，速率不會立即變更，記錄檔為&#x200B;**已傳送**。
* 當暫時退信重試成功時，速率不會變更，記錄檔為&#x200B;**已傳送**。
* 重試失敗時，速率會降低，記錄檔為&#x200B;**失敗**。

在Campaign v8中，當電子郵件回饋由電子郵件回饋服務(EFS)處理時，計算會不同。 深入瞭解[資料新鮮度與電子郵件傳遞率](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports#data-freshness){target="_blank"}。

### 資料新鮮度 {#data-freshness}

在Campaign v7中，傳遞會在行銷執行個體上執行，而可讓您更快傳回MTA意見回饋。 在Campaign v8中，每小時會從中間來源執行個體將傳送記錄複製到行銷執行個體，而計數器每10分鐘會更新一次。
