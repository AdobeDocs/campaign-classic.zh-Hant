---
product: campaign
title: 最新版本
description: 最新 Campaign Classic v7 版本注意事項
feature: Release Notes
role: User
level: Beginner
exl-id: d65869ca-a785-4327-8e8d-791c28e4696c
TQID: 'https://experienceleague.adobe.com/Xq9y8r6xU-hypq1Eeo9ijaiGng7qqkWVqiCXW5fYx2c'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 8d0251fca564105652db7015893d93c5429e0c43
workflow-type: tm+mt
source-wordcount: '1643'
ht-degree: 100%
---
# 最新版本 {#latest-release}

本頁面列出&#x200B;**最新 Campaign Classic v7 版本**&#x200B;的新功能、改善和修正。 每個新版本都會提供以顏色具體化的狀態。 請於[本頁](rn-overview.md)進一步了解 Campaign Classic v7 版本編號狀態。

## 版本 7.4.5 {#release-7-4-5}

### 版本編號 9421 {#build-9421}

[!BADGE 一般可用性]{type=Positive url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hant#rn-statuses" tooltip="一般可用性"}

_2026 年 11 月 18 日_

#### 安全性改善 {#security-7-4-5-9421}

Adobe 已發佈 Adobe Campaign Classic 的安全性更新，以解決關鍵弱點。 我們鼓勵採用內部部署和混合部署的客戶儘快安裝更新。 Adobe 代管的執行個體已完成修復，客戶不需要採取任何動作。

必須重新啟動 Adobe Campaign 伺服器 (nlserver)，才能載入建置並完成部署。 重新啟動後，此修正預設即生效。

### 版本編號 9420 {#build-9420}

[!BADGE 已棄用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hant#rn-statuses" tooltip="已棄用"}

_2026 年 10 月 15 日_

#### 修正 {#fixes-7-4-5}

* 修正 Analytics 外部帳戶可能因「Gone」(410) 錯誤而失敗的問題。 (NEO-99019)
* 修正即使對應的訊息已成功傳送，部分傳遞仍可能卡在個人化待處理狀態的問題。 (NEO-94471)
* 修正內部鎖定機制可能進入重試迴圈，導致伺服器 CPU 使用率過高的問題。 (NEO-94845)
* 修正資料模型更新可能間歇失敗的問題。 (NEO-84347, NEO-84824)
* 修正建立或編輯傳遞時，可能誤出現「垃圾郵件檢查失敗」錯誤的問題。 (NEO-53888)
* 修正收件者在重複軟退回後未如預期遭到隔離的問題。 (NEO-94422)

## 版本 7.4.4 {#release-7-4-4}

### 版本編號 9404 {#build-9404}

[!BADGE 一般可用性]{type=Positive url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hant#rn-statuses" tooltip="一般可用性"}

_2026 年 11 月 18 日_

#### 安全性改善 {#security-7-4-4-9404}

Adobe 已發佈 Adobe Campaign Classic 的安全性更新，以解決關鍵弱點。 我們鼓勵採用內部部署和混合部署的客戶儘快安裝更新。 Adobe 代管的執行個體已完成修復，客戶不需要採取任何動作。

必須重新啟動 Adobe Campaign 伺服器 (nlserver)，才能載入建置並完成部署。 重新啟動後，此修正預設即生效。

### 版本編號 9403 {#build-9403}

[!BADGE 已棄用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hant#rn-statuses" tooltip="已棄用"}

_2026 年 10 月 15 日_

#### 安全性改善 {#security-7-4-4-9403}

Adobe 已發佈 Adobe Campaign Classic 的安全性更新，以解決關鍵弱點。 我們鼓勵採用內部部署和混合部署的客戶儘快安裝更新。 Adobe 代管的執行個體已完成修復，客戶不需要採取任何動作。 您可以在[安全性公告](https://www.adobe.com/trust/security/products/campaign/apsb26-162.html){target="_blank"}中找到更多資訊。

必須重新啟動 Adobe Campaign 伺服器 (nlserver)，才能載入建置並完成部署。 重新啟動後，此修正預設即生效。


### 版本編號 9402 {#build-9402}

[!BADGE 已棄用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hant#rn-statuses" tooltip="已棄用"}

_2026 年 9 月 11 日_

#### 安全性改善 {#security-7-4-4-9402}

Adobe 已發佈 Adobe Campaign Classic 的安全性更新，以解決關鍵弱點。 我們鼓勵採用內部部署和混合部署的客戶儘快安裝更新。 Adobe 代管的執行個體已完成修復，客戶不需要採取任何動作。 您可以在[安全性公告](https://helpx.adobe.com/tw/security/products/campaign/apsb26-142.html){target="_blank"}中找到更多資訊。

必須重新啟動 Adobe Campaign 伺服器 (nlserver)，才能載入建置並完成部署。 重新啟動後，此修正預設即生效。

### 版本編號 9401 {#build-9401}

[!BADGE 已棄用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hant#rn-statuses" tooltip="已棄用"}

_2026 年 8 月 25 日_

#### 安全性改善 {#security-7-4-4-9401}

Adobe 已發佈 Adobe Campaign Classic 的安全性更新，以解決關鍵弱點。 我們鼓勵採用內部部署和混合部署的客戶儘快安裝更新。 Adobe 代管的執行個體已完成修復，客戶不需要採取任何動作。 您可以在[安全性公告](https://helpx.adobe.com/tw/security/products/campaign/apsb26-134.html){target="_blank"}中找到更多資訊。

必須重新啟動 Adobe Campaign 伺服器 (nlserver)，才能載入建置並完成部署。 重新啟動後，此修正預設即生效。

#### 外部 URL 允許清單更新 {#security-enhancement-url-validation-9401}

此版本包含用於傳遞內容和附件的外部 URL 允許清單的更新。 確定您目前參考的所有網域都已新增至您執行個體的已核准允許清單。

身為行銷活動管理員，請使用「控制面板」將目前用於即時傳遞中的外部 URL 新增至允許清單，並對任何未來的新外部 URL 遵循相同程式。 在 2026 年 9 月 5 日之前完成此活動，以避免影響受影響的即時傳遞。 如需步驟，請參閱[新增 URL 權限](https://experienceleague.adobe.com/zh-hant/docs/control-panel/using/instances-settings/url-permissions){target="_blank"}。

### 版本編號 9400 {#build-9400}

[!BADGE 已棄用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hant#rn-statuses" tooltip="已棄用"}

_2026 年 8 月 11 日_

此建置包含多項產品改善、安全性修正，以及 Adobe Analytics 連接器的 Adobe Analytics 2.0 API 升級。

#### 安全性改善 {#security-7-4-4-9400}

Adobe 已發佈 Adobe Campaign Classic 的安全性更新，以解決關鍵弱點。 我們鼓勵採用內部部署和混合部署的客戶儘快安裝更新。 Adobe 代管的執行個體已完成修復，客戶不需要採取任何動作。 您可以在[安全性公告](https://helpx.adobe.com/tw/security/products/campaign/apsb26-123.html){target="_blank"}中找到更多資訊。

必須重新啟動 Adobe Campaign 伺服器 (nlserver)，才能載入建置並完成部署。 重新啟動後，此修正預設即生效。

#### Adobe Analytics 2.0 升級 {#analytics-2-0-7-4-4}

Adobe Analytics 1.4 API 即將終止服務。 如果您使用 Adobe Analytics 連接器，必須升級至此建置，並視您的部署和使用案例完成幾個移轉步驟。 [了解如何移轉至 Adobe Analytics 2.0 API](../../technotes/using/analytics-2-migration.md)。

## 版本 7.4.3 {#release-7-4-3}

### 建置 9399 {#build-9399}

[!BADGE 已棄用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hant#rn-statuses" tooltip="已棄用"}

_2026 年 8 月 3 日_

#### 安全性改善 {#security-7-4-3-9399}

Adobe 已發佈 Adobe Campaign Classic 的安全性更新，以解決關鍵弱點。 我們鼓勵採用內部部署和混合部署的客戶儘快安裝更新。 Adobe 代管的執行個體已完成修復，客戶不需要採取任何動作。 您可以在[安全性公告](https://helpx.adobe.com/tw/security/products/campaign/apsb26-120.html){target="_blank"}中找到更多資訊。

[重新啟動 Adobe Campaign 伺服器 (nlserver)](../../production/using/usual-commands.md#restart-services)，才能載入建置並完成部署。 重新啟動後，此修正預設即生效。

### 建置 9398 {#build-9398}

[!BADGE 已棄用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hant#rn-statuses" tooltip="已棄用"}

_2026 年 7 月 29 日_

#### 安全性改善 {#security-7-4-3-9398}

Adobe 已發佈 Adobe Campaign Classic 的安全性更新，以解決關鍵弱點。 我們鼓勵採用內部部署和混合部署的客戶儘快安裝更新。 Adobe 代管的執行個體已完成修復，客戶不需要採取任何動作。 您可以在[安全性公告](https://helpx.adobe.com/tw/security/products/campaign/apsb26-114.html){target="_blank"}中找到更多資訊。

[重新啟動 Adobe Campaign 伺服器 (nlserver)](../../production/using/usual-commands.md#restart-services)，才能載入建置並完成部署。 重新啟動後，此修正預設即生效。

### 建置 9397 {#build-9397}

[!BADGE 已棄用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hant#rn-statuses" tooltip="已棄用"}

_2026 年 6 月 30 日_

#### 安全性改善 {#security-7-4-3-9397}

此建置包含安全性修正，並取代先前的 Campaign Classic v7 建置。 此建置現已不再適用於內部部署和混合部署；我們鼓勵使用這些部署模式的客戶儘快升級至[建置 9398](#build-9398)或更新版本，以安裝更新。

#### 其他變更 {#changes-7-4-3-9397}

依預設，webForm.jsp 現在會忽略用戶端提供的 `ctx` 參數。 這是由 `disableCtxInWebForm` 參數所控制，其預設設定為「真」。

如果您的 webForm 要求目前傳入了 `ctx` 參數，您可以臨時重新啟用此行為，只需將下列項目新增至 <web> config-<instance>.xml 檔案的元素中即可。 計劃逐步淘汰此使用方式。

```
<web>
  ...
  <jsp disableCtxInWebForm="false" />
  ...
</web>
```

### 版本 9396 {#build-9396}

[!BADGE 已棄用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hant#rn-statuses" tooltip="已棄用"}

_2026 年 6 月 9 日_

此版本包含安全性修正。

### 版本 9394 {#build-9394}

[!BADGE 已棄用]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=zh-Hant#rn-statuses" tooltip="已棄用"}

>[!CAUTION]
>
> 用戶端主控台升級為強制。

_2026 年 3 月 31 日_

#### 安全性改善 {#security-7-4-3}

* 為了維持最佳的安全性、穩定性和合規性，Debian 已升級至版本 13，而 PostgreSQL 已升級至版本 17。 請參閱[相容性矩陣](compatibility-matrix.md)。

#### 修正 {#fixes-7-4-3}

>[!NOTE]
>
> 下列修正程式已逐步在後續的 7.4.3 版本中推出。 瀏覽至&#x200B;**[!UICONTROL Help > About...]** [功能表](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version)，檢查您是否擁有最新的 9394@28aaec9 版本。 如需詳細資訊，請聯絡您的 Adobe 代表。

* 修正了條碼元件允許不受限制的高度參數的問題，因為這可能會造成安全性弱點。 (NEO-89984)
* 修正了透過工作流程建立的清單中，列舉欄位缺少臨時名稱屬性的問題，因為這會導致介面中顯示不正確或空白列舉標籤。 (NEO-91158)
* 修正了在具有重複資料刪除活動的工作流程中使用 targetData 欄位時，傳送準備失敗並出現個人化錯誤的問題。 (NEO-87693)
* 修正了在 PostgreSQL 15 中，由於類型轉換需求，導致單一字元字串欄位與其他字串串連失敗的問題。 (NEO-88028)
* 修正了由於上層與下層傳遞 ID 不符，分散式行銷中的協作行銷活動追蹤記錄未寫入資料庫的問題。 (NEO-86836)
* 修正了即使訊息成功傳送，傳送記錄仍顯示訊息已取消的問題，尤其會影響波次排程的傳送。 (NEO-78933)
* 修正了資料庫清理工作流程無法有效清除資料的問題，因為這可能會影響效能。 (NEO-76439)

<!-- BUILD 7.0.9394.28aaec9 -->

* 修正了某些傳送的傳送統計資料未完全重新計算的問題，尤其是會影響成功指標。 (NEO-88106) <!-- moved from original 7.4.3 GA Fixes section -->
* 修正了開啟某些參考缺失上游目標定位結構描述的工作流程時，用戶端主控台可能當機的問題。 (NEO-28727)
* 修正了在啟動失敗後無法識別用戶端主控台版本的問題，因為安裝套件中缺少版本檔案。 (NEO-94798)

<!--
other fixes - ommitted from release notes

Internal/non-customer-facing:

* Fixed an internal DevOps build race condition when copying the `teradata_timezones.txt` file during build packaging. (NEO-66532) — internal only; the Jira description states "No impact for customers: either it builds (99.9% of the time) or it does not."
* Fixed an internal CI/CD issue where AWS CodeBuild jobs could fail randomly on EC2 Docker containers when copying files during build. (NEO-90823) — internal CI/CD infrastructure only

Customer-specific hotfixes:

* Fixed an issue where coupon assignment could fail during delivery message preparation due to a SQL syntax error when looking up coupon codes. (NEO-92857) — Verizon only
* Fixed an issue where the error count and status in the `nms:address` table were not consistently updated on the marketing server after recurring soft bounces, causing recipients to not be quarantined as expected even though they were correctly flagged on the mid-sourcing server. (NEO-94422) — Walgreens only
-->

