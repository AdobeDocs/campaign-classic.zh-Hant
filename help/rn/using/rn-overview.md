---
product: campaign
title: 開始升級
description: 瞭解更多 Campaign Classic 升級
feature: Release Notes
role: User
level: Beginner
exl-id: 7a05fdff-8f9d-4e8d-812e-0f1509db5499
TQID: 'https://experienceleague.adobe.com/xs5sqsIqs9u-a9TrKo5EgFIpNTtxhy8y0-YIlDyUxp0'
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: e737155048b50f18207ab7d2f3dfd4a4b0d48557
workflow-type: tm+mt
source-wordcount: '1202'
ht-degree: 99%
---
# 版本更新 {#rn-overview}

Adobe Campaign Classic 定期發行的產品更新帶來了新的功能、錯誤修正，並改善了效能、安全性和可用性。 這些更新作為&#x200B;**產品版本編號**&#x200B;發行。 關於每個產品版本編號的詳細資訊，請參見[發行說明](latest-release.md)。

<!--
## Product versions

For Campaign, the version naming is the following:

1. Campaign Major version are v7 and v8.
1. A Minor version is a sub-version of a Major version. For example: v7.3, v7.4.
1. A Patch version is a post-release fix. For example: v7.3.2, v7.3.3.


Aligned with this naming, Campaign has 3 types of upgrades:

1. Major Upgrades - A major upgrade is an upgrade to a new version of Adobe Campaign (ex: v7 to v8)
1. Minor Upgrades - A minor upgrade brings new features, enhancements and fixes (ex: 7.4.X to 7.5.X)
1. Patch Upgrades - A patch upgrade includes fixes only (ex: 8.5.1 to 8.5.2)
-->

## 版本狀態 {#rn-statuses}

每個產品版本編號都帶有一個由[發行說明](latest-release.md)中的顏色所識別的狀態。

| 狀態 | 說明 |
|---|---|
| [!BADGE 一般可用性]{type=Positive} | 由 Adobe 建議、經過生產驗證的最新穩定版本。 |
| [!BADGE 有限可用性]{type=Informative} | 僅限隨選部署。 |
| [!BADGE 已棄用]{type=negative} | 無部署。 無錯誤修正。 現有實施必須升級。 |

## 版本週期 {#rn-cycle}

Adobe Campaign 會定期更新。 此定期更新的目的是為了讓您掌握最新、最佳的資訊，進而確保安全的使用環境，並改產品使用體驗。

這就是您需要&#x200B;**執行最新穩定 Adobe Campaign 版本編號**&#x200B;的重要原因。 此外，它還可確保您取得更好的支援體驗，因為通常可快速進行最近版本編號問題的識別、重制和修正。 同樣地，已在最近建立的版本編號中修正了許多您可能會遇到的問題。

>[!NOTE]
>
> 每個建置都是累積性的：除了本身的變更外，也包含同一版本先前建置中提供的所有功能、改善和修正。 若要取得先前修正的效益，您不需要安裝每個中間建置：安裝最新建置即可讓您取得先前建置中包含的所有內容。

作為託管客戶，您無需採取任何動作便可透過最新穩定版本編號，自動享受升級的好處。 在[年度升級一節](#yearly-upgrade)中深入了解。 如果您從舊的版本編號移轉，Adobe 建議您先升級至此版本編號。

## Hotfix {#hotfixes}

在例外情況下，Adobe 可能會提供客戶專屬的 Hotfix，以便在標準版本提供修正之前解決問題。 Hotfix 請求會逐案評估，不屬於標準版本週期。

Hotfix 請求應透過 Adobe 客戶服務提出。 若核准，會為受影響的客戶和產品建置準備 Hotfix。 Hotfix 不是提供給所有客戶的一般版本；Adobe 可能在審閱後，核准與其他受影響的客戶共用。

交付 Hotfix 時，其詳細資料可能不會寫進公開的發行說明。 Adobe 之後可能會把 Hotfix 的修正納入適用版本的標準版本。 是否納入以及時程均不保證。 請參閱發行說明，了解每個標準版本包含的變更

這項客戶專屬的 Hotfix 流程不同於上述重大安全性修補原則。根據該原則，Adobe 可能在不事先通知的情況下，將重大安全性修補套用至代管環境。

### 託管環境的安全性修補 {#security-patching}

為保護託管環境的完整性，Adobe 保留隨時套用關鍵安全性修補程式且不事先通知的權利，以盡快修補漏洞。 這些修補程式會在不中斷服務的情況下部署。 此做法符合 Adobe 的安全性治理標準；根據這些標準，修補重大漏洞的急迫性優先於事先通知。

## 建議 {#rn-recommendations}

若要確保穩定設定，Adobe 建議您在所有伺服器上安裝執行相同用戶端設定的&#x200B;**相同的版本**。

此外，除[發行說明](latest-release.md)中另有提及外，用戶端主控台必須安裝&#x200B;**相同版本**&#x200B;作為伺服器執行個體。

若要保持最新的實施，請務必閱讀每個新發行版本的[已棄用和已移除功能](../../rn/using/deprecated-features.md)和[相容性對照表](../../rn/using/compatibility-matrix.md)頁面。

## 升級流程{#process-upgrade}

對於託管、受控服務或混合功能客戶，您需要聯絡 Adobe 客戶服務團隊，以升級您的環境。

對於內部部署客戶，您可以進行升級。 為此，請[下載最新穩定版本 (GA)](https://experience.adobe.com/#/downloads/content/software-distribution/en/campaign.html) 並升級所有環境。

深入了解[升級流程](../../production/using/build-upgrade.md)，同時參閱[版本升級常見問答集](../../platform/using/faq-build-upgrade.md)。

## 年度升級 {#yearly-upgrade}

Adobe 致力透過我們的軟體解決方案為您提供最佳體驗和價值。 針對在我們的解決方案中所運用的相關技術，公司致力確保您能夠取得最新版本來執行其任務。

Adobe Campaign Classic 特別使用多種技術來傳遞價值。 這種技術組合，需要您定期升級 Campaign Classic 執行個體，以確保使用最新版本來提供優越的安全性、穩定性和效能。

作為託管使用者，您無需採取任何動作，便可自動升級並使用最新的 GA 版本。 請參閱下列常見問題集以了解更多資訊。

### 我的組織為何需要此升級？

作為託管客戶，如果我們已識別您的帳戶需升級一個或多個與 Campaign Classic 相關的技術，以及升級您的基礎結構至目前版本編號 (例如從 v7.2.1 升級至 v7.3.3) 和/或版本 (例如從 v7 升級至 v8)，Adobe 會直接通知您。

如果是使用舊版本編號軟體的內部部署或混合型客戶，Adobe 鼓勵您改用最新的穩定版本編號 (GA)。

這將確保您的帳戶免受漏洞的侵擾，並可運用更新的效能技術。 此升級還可讓您的帳戶日後能夠更輕鬆定期升級，而且所需的手動作業和操作也更少。

### 此升級的流程和時間表為何？

Adobe 團隊將帶領並引導您的組織完成這個過程。

客戶服務代表、產品經理、工程師和 TechOps 專家以及產品顧問等專門的團隊，隨時樂意提供協助並確保順暢的體驗。

### 好處

<tr>
  <td>
      <img alt="安全性" src="assets/do-not-localize/security.png"/>
    <div>
    <strong>增強的安全性</strong>
    </div>
    <ul>
    <li>Adobe Campaign Classic 背後的技術組合可以共同帶來價值。</li>
    <li>您必須更新所有執行個體，以確保安全性。</li>
    <li>安全性需要持續關注及主動維護。</li>
    <li>安全風險無處不在，不容忽視：每次 Campaign Classic 升級都能提高安全性。</li>
    </ul>
  </td>

<td>
      <img alt="支援" src="assets/do-not-localize/support.png" />
    <div>
    <strong>改善的支援</strong>
    </div>
    <ul>
    <li>大部份的重大問題都可透過升級實際解決，並且可以避免。</li>
    <li>定期升級可協助您減少所面臨的挑戰並提高效率。</li>
    <li>客戶服務量會減少，以提高解決問題的速度，而且對於無關升級的問題將可獲得更多關注。</li>
    </ul>
  </td>
</tr>

<tr>
  <td>
      <img alt="維護" src="assets/do-not-localize/maintenance.png"/>
    <div>
    <strong>增強的維護與穩定性</strong>
    </div>
    <ul>
    <li>Adobe Campaign 團隊會持續找出方法改善產品穩定性及效能，並修正已知問題。</li>
    <li>升級可透過這些改進功能更新您的執行個體，並消除了快速成長的組織常見的挑戰和／或 Campaign Classic 執行個體中的複雜性。</li>
    <li>您組織的行銷團隊和 IT 團隊都能感受到支援 Campaign Classic 技術堆疊的各項改善。</li>
    </ul>
  </td>

<td>
      <img alt="建置升級" src="assets/do-not-localize/upgrades.png" />
    <div>
    <strong>更輕鬆的升級</strong>
    </a>
    </div>
    <ul>
    <li>升級 Campaign Classic 執行個體的工作量和複雜性會隨著兩個版本之間的距離而增加。</li>
    <li>您的組織等待的時間越長，升級過程就越複雜 (而您暴露的漏洞也越多)。</li>
    <li>定期更新可減少升級的停機時間及迴歸風險。</li>
    </ul>
  </td>
</tr>
</table>

## 其他資源{#support}

* [尋找您的 Campaign 版本](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version)。
* [說明與支援](../../campaign-classic-home.md)
* [控制面板發行版本](https://experienceleague.adobe.com/docs/control-panel/using/release-notes.html?lang=zh-Hant)
* [已棄用及已移除的功能](../../rn/using/deprecated-features.md)
* [版本編號升級常見問答集](../../platform/using/faq-build-upgrade.md)

若要接收最新 [!DNL Adobe CX Enterprise] 解決方案發行版本的通知，請訂閱 [Adobe Priority Product Update](https://www.adobe.com/tw/subscription/priority-product-update.html)。
