---
product: campaign
title: 關於簡訊訊息
description: 瞭解Campaign Classic v7中的SMS訊息，並找到Campaign v7和v8的常見頁面
feature: SMS
role: User
exl-id: 17c41870-f88a-45a8-8384-fe7c1caab5fa
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 42177a5a7f07ed7b20667a89fddaa734ffb150ac
workflow-type: tm+mt
source-wordcount: '505'
ht-degree: 5%
---
# 關於簡訊訊息{#about-sms-channel}

透過Adobe Campaign建立SMS傳送，將個人化文字訊息傳送給您的對象。

>[!NOTE]
>
>作為從Campaign v7轉變到v8的一部分，Campaign Classic檔案集已簡化並重新組織。 Campaign v8檔案集中現在提供常見功能。

>[!BEGINTABS]

>[!TAB 簡訊頻道檔案]

若要深入瞭解簡訊頻道，請參閱[Campaign v8檔案](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/send/sms/sms){target=_blank}。


[![影像](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/send/sms/sms){target="_blank"}


>[!TAB SMS傳遞建立]

在Campaign v8檔案&#x200B;**中瞭解建立及傳送SMS傳遞**&#x200B;的關鍵步驟：

* [建立SMS傳遞](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/send/sms/create-sms){target="_blank"}：瞭解如何建立SMS傳遞。
* [定義內容](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/send/sms/sms-content){target="_blank"}：瞭解如何定義及個人化SMS傳遞的內容。
* [Select對象](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/send/sms/sms-audience){target="_blank"}：瞭解如何設定SMS傳送的對象。
* [傳送SMS校樣](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/send/sms/sms-proofs){target="_blank"}：瞭解如何傳送SMS傳遞的校樣。
* [傳送給對象](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/send/sms/sms-send){target="_blank"}：瞭解如何傳送SMS傳送給對象。


>[!TAB 簡訊通道設定]

請參閱這些頁面，瞭解如何在Campaign v8檔案&#x200B;**中設定SMS頻道**：

* [SMS傳送設定](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/send/sms/config-sms/sms-delivery-settings){target="_blank"}：瞭解如何設定SMS傳送。
* [SMPP外部帳戶設定](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/send/sms/config-sms/smpp-external-account){target="_blank"}：瞭解如何設定SMPP外部帳戶。
* [驗證SMPP連線](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/send/sms/config-sms/smpp-connection){target="_blank"}：瞭解如何驗證SMPP連線。
* [中間來源基礎架構](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/send/sms/config-sms/sms-mid-sourcing){target="_blank"}：瞭解如何在中間來源基礎架構中設定SMS傳遞。
* [SMPP聯結器說明](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/send/sms/config-sms/smpp-connector-delivery){target="_blank"}：瞭解傳遞中SMPP聯結器的設定。


>[!ENDTABS]

## Campaign Classic專屬設定 {#v7-specificities}

以下頁面說明Campaign Classic v7專屬的SMS頻道設定和操作：

* [在獨立執行個體上設定SMS](sms-set-up.md)：建立SMPP外部帳戶、設定字母音譯、文字編碼和自動回覆。
* [在中間來源基礎結構上設定SMS](sms-set-up-mid.md)：在中間來源和行銷伺服器上建立SMS運運算元和外部帳戶。
* [SMS聯結器通訊協定和設定](sms-protocol.md)： SMPP通訊協定、PDU和聯結器設定。
* [其他設定](sms-send.md)：進階傳送引數、傳入訊息、inSMS結構描述和自動回覆。
* [簡訊疑難排解](troubleshooting-sms.md)：診斷外部帳戶、提供者和訊息傳送最常見的問題。
