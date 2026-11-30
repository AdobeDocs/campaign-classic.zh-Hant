---
product: campaign
title: Campaign內部部署、混合及託管功能矩陣
description: 瞭解託管部署和內部部署之間的主要差異
feature: Installation, Architecture
exl-id: a2c425a8-9bde-4259-9140-5ada5397ed5f
TQID: 'https://experienceleague.adobe.com/kHWVPyk02eyH47xBzGgik3fq6BSHGKpDXPMrEuVaYM8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: bae31391-3416-5fbd-bc4b-2cdcae2922db
    internal-label: Architecture
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e656c701-3899-4db3-989c-de0980ddfffa
    internal-label: Installation
source-git-commit: 62ea0fc1f8ee3e06d1edb6b6f5fc412e6120a4fc
workflow-type: tm+mt
source-wordcount: '337'
ht-degree: 37%
---
# 各型號的功能矩陣{#capability-matrix-per-model}



Adobe Campaign Classic 隨附了一套模組和選項。 這些模組的可用性及其使用方式會視您安裝的部署型別而定。 本文將分享完全託管(Managed Services)和內部部署之間特定功能主要差異的詳細資訊。

此頁面顯示託管(Managed Services)和內部部署之間的主要差異。 混合部署特性取決於Adobe所託管且在您的內部部署中託管的元素。

在本節[&#128279;](../../installation/using/hosting-models.md)中引進了不同的託管模型。

## 每個部署模式的可用性 {#capability-matrix}

| 功能 | 託管 | 混合式 | 內部部署 | 詳細資料 |
|-----------------------------------------------|------------------|-----------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 設定Campaign伺服器 | 按需 | 可用 | 可用 | [了解更多](../../installation/using/the-server-configuration-file.md) |
| 電子郵件密件副本 | 按需 | 按需 | 可用 | [了解更多](../../installation/using/email-archiving.md) |
| 管理訊息中心執行例項 | 按需 | 按需 | 可用 | [了解更多](../../message-center/using/about-transactional-messaging.md) |
| 管理中間來源平台 | 按需 | 按需 | 可用 | [了解更多](../../installation/using/mid-sourcing-server.md) |
| 透過Litmus的收件匣轉譯 | 按需 | 按需 | 可用 | [了解更多](../../delivery/using/inbox-rendering.md) |
| 與IMS整合(Adobe ID) | 按需 | 按需 | 按需 | [了解更多](../../integrations/using/about-adobe-id.md) |
| 加密/解密檔案傳輸的資料 | 按需 | 可用 | 可用 | [了解更多](../../platform/using/import-and-export-data.md) |
| 壓縮/解壓縮檔案 | 按需 | 可用 | 可用 | [了解更多](../../platform/using/import-and-export-data.md) |
| 網域名稱委派 | 按需 | 按需 | 不適用 | [了解更多](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/setting-up-new-subdomain.html?lang=zh-Hant) |
| 安裝SpamAssassin | 按需 | 可用 | 可用 | [了解更多](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/send/deliverability-management/spamassassin){target="_blank"} (Campaign v8 文件) |
| 存取傳遞能力報告 | 可用 | 按需 | 可用 | [了解更多](../../delivery/using/about-delivery-monitoring.md#deliverability-monitoring) |
| 設定LDAP驗證 | 無法使用 | 可用 | 可用 | [了解更多](../../installation/using/connecting-through-ldap.md) |


## 同盟資料存取{#fda}

Adobe Campaign提供&#x200B;**同盟資料存取** (FDA)選項，以處理儲存在一或多個外部資料庫中的資訊：您不需要變更Adobe Campaign資料的結構就可以存取外部資料。 [了解更多](../../installation/using/about-fda.md)

>[!CAUTION]
>
>相容的外部資料庫系統取決於您的託管模式。 深入瞭解[促銷活動相容性對照表](../../rn/using/compatibility-matrix.md)。
>

**另請參閱**

* [相容性對照表](../../rn/using/compatibility-matrix.md)
* [發行說明](../../rn/using/latest-release.md)
* [Campaign Classic升級](../../rn/using/rn-overview.md)
* [已棄用及已移除的功能](../../rn/using/deprecated-features.md)
* [[!DNL Gold Standard] 版本](../../rn/using/rn-overview.md)
