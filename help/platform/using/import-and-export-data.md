---
product: campaign
title: 匯入及匯出資料
description: 尋找說明匯入和匯出的Campaign v8頁面，以及內部部署和混合部署的特定資訊
feature: Monitoring
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 2cbf3f2b-515c-4aef-80c7-b26a76d7f434
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
source-git-commit: 62ea0fc1f8ee3e06d1edb6b6f5fc412e6120a4fc
workflow-type: tm+mt
source-wordcount: '688'
ht-degree: 5%
---

# 匯入及匯出資料 {#import-and-export-data}

Campaign可讓您將資料從檔案載入資料庫，並從中擷取資料。 您可以使用匯入和匯出助理來執行一次性作業，或在工作流程中加以自動化。

>[!NOTE]
>
>作為從Campaign v7轉變到v8的一部分，Campaign Classic檔案集已簡化並重新組織。 Campaign v8檔案集中現在提供常見功能。 此頁面會列出這些頁面，並說明內部部署和混合部署的特定資訊。
>
>[![影像](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"}

## 在Campaign v8檔案中匯入和匯出 {#v8-documentation}

* [匯入和匯出資料](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"} （Campaign v8檔案）：所有匯入和匯出頁面的概觀。
* [使用匯入和匯出助理](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} （Campaign v8檔案）：逐步設定匯入或匯出、對應欄位、調解資料並處理錯誤。
* [匯入範例](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/data/import-export/import-operations-samples){target="_blank"} （Campaign v8檔案）：匯入收件者清單、新增記錄、更新、插入及擴充資料的一般範例。
* [監視工作執行](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/data/import-export/monitoring-jobs-execution){target="_blank"} （Campaign v8檔案）：追蹤匯入和匯出工作、讀取其記錄檔和拒絕專案，以及瞭解其狀態。
* [壓縮及加密檔案](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"} （Campaign v8檔案）：壓縮及加密您匯出的檔案，並解壓縮及解密您匯入的檔案。
* [SFTP伺服器最佳實務](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"} （Campaign v8檔案）：安全地使用SFTP伺服器並疑難排解連線問題。
* [匯入和匯出最佳實務](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/data/import-export/import-export-best-practices){target="_blank"} （Campaign v8檔案）：保持資料一致並避免常見錯誤。

## 內部部署和混合部署專用 {#on-premise-hybrid}

### 安裝壓縮和加密公用程式 {#install-utilities}

如果您安裝的Adobe Campaign是內部部署，請在應用程式伺服器上安裝您要使用的公用程式（例如GPG或GZIP）以及必要的金鑰（加密金鑰）。 然後依照[壓縮及加密檔案](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"} （Campaign v8檔案）中所述的步驟進行。

### 設定前置處理命令 {#preprocessing-commands}

如果您使用混合式部署，您可以設定用來直接從伺服器組態檔(serverConf.xml)解壓縮或解密檔案的預先處理命令。 [瞭解如何在伺服器設定檔](../../installation/using/the-server-configuration-file.md#preprocesscommand)中設定前置處理命令。

### 控制面板需求 {#control-panel}

若要使用「控制面板」管理GPG金鑰或監視SFTP伺服器儲存空間，您的執行個體必須升級為[最新GA組建](../../rn/using/rn-overview.md)。 在[本章節](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version)中瞭解如何確認您的版本。

若要使用「控制面板」中產生的金鑰解密檔案，您的執行個體也必須託管於AWS上。 若要檢查您的執行個體是否託管在 AWS 上，請按照[本頁面](https://experienceleague.adobe.com/docs/control-panel/using/control-panel-home.html?lang=zh-Hant){target="_blank"}詳述的步驟操作。

### 疑難排解「無法解析主機名稱」錯誤 {#resolve-host-name}

當檔案傳輸失敗並出現「無法解析主機名稱」錯誤時，工作階段記錄檔和允許清單檢查會在[SFTP伺服器最佳實務](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"} （Campaign v8檔案）中說明。 此外，如果您可存取Adobe Campaign伺服器，請檢查下列專案：

1. 檢查伺服器名稱是否已新增至本機DNS伺服器。
1. 如果是，請在Adobe Campaign伺服器上執行下列命令以取得IP位址：

   `nslookup <server domain name>`

   這可確認FTP伺服器是否正常運作，以及是否可從Adobe Campaign應用程式伺服器連線。

1. 執行從Adobe Campaign伺服器到SFTP伺服器的tracert和telnet命令，檢視是否有任何連線問題。
