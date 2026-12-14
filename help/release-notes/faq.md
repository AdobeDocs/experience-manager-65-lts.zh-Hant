---
title: 常見問題集 (FAQ)
description: 關於 AEM 6.5 LTS 的常見問題集。
solution: Experience Manager
feature: Release Information
role: User,Admin,Developer
exl-id: d18c9dc3-fdcc-4558-b9b6-ecf1ce61048a
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 82ce00b2fc8e8cb0acef68aa1485e91e2936f018
workflow-type: tm+mt
source-wordcount: '547'
ht-degree: 60%
---
# AEM 6.5 LTS 常見問題集 (FAQ) {#faq}

此頁面旨在回答一些關於 AEM 6.5 LTS 的常見問題。

## AEM 6.5 LTS版本的目的是什麼？

Adobe致力維護其提供之應用程式的安全性和穩定性。 AEM 6.5長期支援(LTS)是AEM 6.5未來更新的基礎。 值得注意的是，AEM 6.5 LTS包含對Oracle Java 17和Java 21的支援，且是AEM分支，接受AEM的新功能和創新。

## 我是內部部署客戶，如果不升級至AEM 6.5 LTS會發生什麼事？

AEM 6.5 LTS包含重要安全性和穩定性更新，包括對Oracle Java 17和Java 21的支援。 建議貴組織計畫升級至6.5 LTS。 Adobe持續支援AEM 6.5直到2027年2月28日。 如需詳細資訊，請參閱[藍圖](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-release-information/aem-release-updates/update-releases-roadmap#aem65)。

## 如果我升級至AEM 6.5 LTS，現有的自訂和整合是否會受到影響？

雖然 AEM 6.5 LTS 以維持回溯相容性為目標，但有一些舊版功能和成品已移除。
請務必審閱[發行說明](/help/release-notes/release-notes.md#deprecated-and-removed-features)，並使用 [AEM Analyzer 工具](/help/sites-deploying/aem-analyzer.md)評估對自訂和整合功能的影響。

## 如何確保成功轉換至AEM 6.5 LTS？

為確保成功轉換，建議執行以下操作：

* 詳細審閱[發行說明](/help/release-notes/release-notes.md)和文件。
* 使用 [AEM Analyzer 工具](/help/sites-deploying/aem-analyzer.md)評估升級的複雜性。
* 針對升級過程進行規劃並分配足夠的時間和資源。
* 參與 Adobe 支援和賦能課程，以獲得指引和協助。

## 什麼是 AEM 6.5 LTS Service Pack？

AEM 6.5 LTS Service Pack 是累積更新，包含從 AEM 6.5 LTS 首次發佈以來的所有修正和改善。 建議套用最新的 Service Pack，確保您的 AEM 執行個體具有最新的功能和安全性修補程式。

## 我目前使用的是 AEM 6.5，可以直接升級到 AEM 6.5 LTS Service Pack，而無需升級到 AEM 6.5 LTS GA 版本嗎？

是的，您可以直接從 AEM 6.5 升級到任何 AEM 6.5 LTS Service Pack。 建議檢閱[發行說明](/help/release-notes/release-notes.md)和[升級到 AEM 6.5 LTS](/help/sites-deploying/upgrade.md) 區段。

## 我目前使用的是 AEM 6.5 LTS GA，我是否需要變更任何程式碼才能升級到 AEM 6.5 LTS Service Pack？

不，您不需要變更任何程式碼，即可從 AEM 6.5 LTS 升級至 AEM 6.5 LTS Service Pack。 不過，我們始終建議，將 Service Pack 套用到生產執行個體之前，應先檢閱[發行說明](/help/release-notes/release-notes.md)，並在中繼環境中測試您的自訂和整合。

## 我想建立新的AEM 6.5 LTS安裝程式，我可以直接從AEM 6.5 LTS Service Pack開始嗎？

是，您可以直接設定新的AEM 6.5 LTS Service Pack，而不需要設定AEM 6.5 LTS GA版本編號。 建議檢閱[發行說明](/help/release-notes/release-notes.md)和[自訂獨立安裝](/help/sites-deploying/custom-standalone-install.md)區段，了解更多詳細資訊。
