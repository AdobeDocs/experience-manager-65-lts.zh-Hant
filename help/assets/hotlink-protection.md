---
title: 在Dynamic Media中啟用快速連結保護
description: 有關如何在Dynamic Media中啟動快速連結保護的資訊。
contentOwner: Rick Brough
topic-tags: dynamic-media
products: SG_EXPERIENCEMANAGER/6.5/ASSETS
content-type: reference
role: User, Admin
feature: Configuration
solution: Experience Manager, Experience Manager Assets
exl-id: 56eb956e-c6a8-464b-980a-28e0dab0da7c
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: da0dfbce-df02-4f8b-b32d-a4e3b1d05085
    internal-label: Configuration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: d74a0ca06e91959f1df22afe233214d51dd18eb0
workflow-type: tm+mt
source-wordcount: '195'
ht-degree: 3%
---
# 在Dynamic Media中設定直接連結保護 {#activating-hotlink-protection-in-dynamic-media}

直接連結是指協力廠商網站使用HTML程式碼顯示您網站影像時。 由於訪客的瀏覽器會直接從您的伺服器存取圖片，所以每次要求圖片時，就會使用頻寬。 直接連結&#x200B;*保護*&#x200B;是防止其他網站直接連結至您網頁上的圖片、CSS或JavaScript的方法。 此設定有助於減少動態媒體帳戶下不必要的頻寬使用量。

[Experience Manager客戶支援](https://experienceleague.adobe.com/zh-hant?support-solution=Experience+Manager#support)可以在CDN （內容傳遞網路）層級設定反向連結篩選器，如此一來，Dynamic Media內容只會提供至您網域許可網站清單上的網站。

>[!NOTE]
>
>此功能需要您使用Adobe Experience Manager Dynamic Media隨附的標準CDN。 此功能不支援任何其他自訂CDN。 若要啟用直接連結保護，管理員必須提交Adobe客戶支援票證，以要求變更您Dynamic Media帳戶的設定。 啟用直接連結保護不需額外付費。
