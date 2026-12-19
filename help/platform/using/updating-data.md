---
product: campaign
title: 更新資料
description: 更新資料
feature: Data Management
audience: platform
content-type: reference
topic-tags: profile-management
exl-id: f7dfbc22-4ac3-4b61-927f-34ecc4e35154
TQID: 'https://experienceleague.adobe.com/Ao7kTRz1lHY0sDhOLoWIZNkHEXnL2wIv-0BU0e-2cOs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 42177a5a7f07ed7b20667a89fddaa734ffb150ac
workflow-type: tm+mt
source-wordcount: '778'
ht-degree: 23%
---
# 更新資料{#updating-data}

>[!NOTE]
>
>此頁面僅適用於使用原生驗證連線至Campaign的運運算元。

可以手動或自動更新連結至收件者用戶檔案的資料。

## 設定自動更新 {#setting-up-an-automatic-update}

可透過工作流程設定自動更新。 有關更多資訊，請參閱[Campaign v8 文件](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/update-data.html?lang=zh-Hant){target="_blank"}。

## 執行大量更新 {#performing-a-mass-update}

若要執行手動更新，請在選取的收件者上按一下滑鼠右鍵以使用&#x200B;**[!UICONTROL Actions]**&#x200B;捷徑功能表，或使用&#x200B;**[!UICONTROL Actions]**&#x200B;圖示。

![](assets/s_ncs_user_action_icon.png)

有兩種型別的更新：大量更新一組收件者，以及兩個設定檔之間的資料合併。 對於每個動作，助理可以讓您設定更新。

### 大量更新 {#mass-update}

若要大量更新，請使用&#x200B;**[!UICONTROL Action > Mass update of selected lines...]**。 助理可以協助您設定並執行更新。

助理的第一步是指定要更新的欄位。

助理的左側區段會顯示可用欄位清單。 使用&#x200B;**[!UICONTROL Find]**&#x200B;欄位來執行這些欄位的搜尋。 按&#x200B;**Enter**&#x200B;鍵瀏覽清單。 符合您輸入內容的欄位名稱會以粗體顯示，如下所示。

連按兩下要更新的欄位，以在助理的右側區段中顯示。

![](assets/s_ncs_user_update_wizard01_1.png)

發生錯誤時，請使用&#x200B;**[!UICONTROL Delete]**&#x200B;按鈕，從要更新的欄位清單中刪除欄位。

選取或輸入值以套用至要更新之用戶檔案。

![](assets/s_ncs_user_update_wizard01_12.png)

您可以按一下&#x200B;**[!UICONTROL Distribution of values]**&#x200B;來針對目前資料夾中存在的收件者（不僅限於受更新影響的收件者），顯示所選欄位的值分佈。

![](assets/s_ncs_user_update_wizard01_2.png)

您可以定義篩選器以顯示此視窗中的值分佈，或修改目前檔案夾以顯示另一個檔案夾中的值分佈。 這些操作是唯讀動作，不影義所定義的更新設定。

![](assets/s_ncs_user_update_wizard01_3.png)

關閉此視窗並按一下&#x200B;**[!UICONTROL Next]**&#x200B;以顯示第二個更新助理步驟。 在此步驟中，您可以按一下&#x200B;**[!UICONTROL Start]**&#x200B;來啟動更新。

![](assets/s_ncs_user_update_wizard01_4.png)

有關更新執行的資訊會顯示在助理的上半部分。

**[!UICONTROL Stop]**&#x200B;可讓您取消更新，但某些記錄可能已更新，停止程式將不會取消這些更新。 進度列會顯示操作目前的進度。

### 合併資料 {#merge-data}

Select **[!UICONTROL Merge selected lines...]**&#x200B;將啟動兩個收件者設定檔的合併。 在選取選項之前，必須先選取要合併的設定檔。 使用助理設定並啟動合併。

助理會顯示要擷取來源設定檔中一個或另一個欄位中完成的每個欄位的值。 如果要合併的設定檔中的一或多個欄位有不同的值，則會顯示在&#x200B;**[!UICONTROL List of conflicts]**&#x200B;區段中。 然後，您可以使用清單下方的選項按鈕來選取預設用戶檔案，如下列範例所示：

![](assets/s_ncs_user_merge_wizard01_1.png)

按一下&#x200B;**[!UICONTROL Compute]**&#x200B;以顯示您選擇的結果。

![](assets/s_ncs_user_merge_wizard01_2.png)

檢查視窗兩個區段的&#x200B;**[!UICONTROL Result]**&#x200B;欄，然後按一下&#x200B;**[!UICONTROL Finish]**&#x200B;以執行合併。

## 匯出資料 {#exporting-data}

清單的內容可以匯出。 若要設定並執行匯出：

1. 選取要匯出的記錄。
1. 按一下滑鼠右鍵並選取&#x200B;**[!UICONTROL Export...]**。

   ![](assets/s_ncs_user_export_list.png)

1. 然後選取要擷取的資料。 根據預設，所有顯示的欄會新增至輸出欄。

   ![](assets/s_ncs_user_export_list_start.png)

   如需如何設定匯出助理的詳細資訊，請參閱[本節](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} （Campaign v8檔案）。

## 訂閱服務 {#subscribing-to-a-service}

大多數情況下，收件者會透過專屬的登陸頁面訂閱電子報，如[本節](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/send/subscriptions-and-referrals/managing-subscriptions){target="_blank"}所述。 不過，篩選的收件者的設定檔可以手動訂閱服務（電子報或病毒式服務）。 操作步驟：

1. 選取您想要訂閱服務的收件者，然後按一下滑鼠右鍵。
1. 選取 **[!UICONTROL Actions > Subscribe selection to a service]**。

   ![](assets/s_ncs_user_selection_subscribe_service.png)

1. Select所需的服務，然後按一下&#x200B;**[!UICONTROL Next]**：

   ![](assets/s_ncs_user_selection_subscribe_service_2.png)

   >[!NOTE]
   >
   >此編輯器可讓您建立新服務：按一下&#x200B;**[!UICONTROL Create]**&#x200B;按鈕。

1. 您可以&#x200B;**[!UICONTROL Send a confirmation message]**&#x200B;給收件者。 可在與所選服務相連結的訂閱場景中設定此訊息的內容。
1. 按一下&#x200B;**[!UICONTROL Start]**&#x200B;按鈕以執行訂閱程式。

   ![](assets/s_ncs_user_selection_subscribe_service_3.png)

視窗的上半段可讓您監視執行流程。 **[!UICONTROL Stop]**&#x200B;按鈕可讓您停止程式。 不過，已處理之收件者將訂閱服務。

如果取消核取&#x200B;**[!UICONTROL Do not keep a trace of this job in the database]**&#x200B;選項，您可以選取（或建立）執行資料夾，以儲存此處理序的資訊。

若要檢查此程式，請移至此作業相關收件者設定檔上的&#x200B;**[!UICONTROL Subscriptions]**&#x200B;標籤，或移至透過&#x200B;**[!UICONTROL Profiles and Targets > Services and Subscriptions]**&#x200B;節點存取的&#x200B;**[!UICONTROL Subscriptions]**&#x200B;標籤。

![](assets/s_ncs_user_selection_subscribe_service_4.png)

>[!NOTE]
>
>如需建立和設定資訊服務的詳細資訊，請參閱[本頁面](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/send/subscriptions-and-referrals/managing-subscriptions){target="_blank"}。
