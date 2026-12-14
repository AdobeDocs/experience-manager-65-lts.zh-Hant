---
title: 最佳化Dynamic Media影像品質的最佳作法
description: 瞭解在Dynamic Media中最佳化影像品質的最佳實務
contentOwner: Rick Brough
products: SG_EXPERIENCEMANAGER/6.5/ASSETS
topic-tags: dynamic-media
content-type: reference
feature: Asset Management
role: User, Admin
solution: Experience Manager, Experience Manager Assets
exl-id: 30038003-e307-46d1-b5f9-624d98a672a7
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: 7d2b2ec8-499c-5434-9ffd-9218cd71f683
    internal-label: Asset Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 65d084d16fde8600a9561cd94c84c8a78d9b4258
workflow-type: tm+mt
source-wordcount: '1451'
ht-degree: 5%
---
# 最佳化Dynamic Media影像品質的最佳作法 {#best-practices-for-optimizing-the-quality-of-your-images}

最佳化影像品質可能是一個耗時的過程，因為許多因素都會產生可接受的演算結果。 由於個人對影像品質的認知不同，所以最後的結果會有部分主觀性。 結構化的測試是必要的。

Adobe Experience Manager包含100多項Dynamic Media影像傳送命令，用於調整及最佳化影像和演算結果。 下列准則可協助您使用一些基本指令和最佳作法，簡化程式並快速取得良好的結果。

## 影像格式(`&fmt=`)的最佳實務 {#best-practices-for-image-format-fmt}

* JPG或PNG是提供高品質影像，且大小與重量皆可管理的最佳選擇。
* 如果URL中未提供格式命令，則「動態媒體影像傳送」預設為JPG以進行傳送。
* JPG會以10:1的比例壓縮，且通常會產生較小的影像檔案大小。 PNG會以大約2:1的比例壓縮，除非影像有時具有白色背景。 不過，PNG檔案通常比JPEG的檔案大。
* JPG使用有失真壓縮，這表示壓縮期間會捨棄圖片元素（畫素）。 另一方面，PNG使用無失真壓縮。
* JPG通常會以比合成影像更好的逼真度壓縮像片影像，以銳利邊緣和對比度。
* 如果您的影像包含透明度，請使用PNG，因為JPG不支援透明度。

作為影像格式的最佳作法，請從最常見的設定`&fmt=JPG`開始。

## 影像大小相關最佳實務 {#best-practices-for-image-size}

動態縮小影像大小是最常見的工作之一。 它涉及指定大小，以及（選擇性）用來縮減影像規模的縮減取樣模式。

* 若要調整影像大小，請使用`&wid=<value>`和`&hei=<value>`。 這些引數會根據外觀比例自動設定影像寬度。
* 使用`&resMode=<value>`控制縮減取樣所使用的演演算法。 從`&resMode=sharp2`開始。 這個值可提供最佳的影像品質。 使用縮減取樣`value=bilin`的速度較快，但通常會導致鋸齒狀不自然感。

如需調整影像大小的最佳作法，請使用`&wid=<value>&hei=<value>&resMode=sharp2`。`&hei=<value>&resMode=sharp2`

## 影像銳利化的最佳作法 {#best-practices-for-image-sharpening}

影像銳利化是控制網站上影像的最複雜方面，也會發生許多問題。 若要進一步瞭解銳利化和不銳利化遮色片在Experience Manager中的運作方式，請參閱下列實用資源：

最佳實務白皮書[在Adobe Dynamic Media Classic中銳利化影像](/help/assets/assets/sharpening_images.pdf) （亦適用於Experience Manager）。

<!--
To be reviewed and updated: Broken link.
See also [Sharpening an image with unsharp mask](https://helpx.adobe.com/photoshop/atv/cs6-tutorials/sharpening-an-image-with-unsharp-mask.html).
-->

使用Experience Manager，您可以在擷取、傳送或兩者同時進行時銳利化影像。 不過，您通常只應使用一種方法來銳利化影像，而非同時使用兩者。 使用URL在傳送時銳利化影像，通常可提供最佳結果。

您可以使用兩種影像銳利化方法：

* 使用`&op_sharpen`進行簡單銳利化。 它會在動態調整大小後，將基本銳利化套用至影像的最終檢視。 不過，此方法無法由使用者設定。 僅在必要時使用&amp;op_sharpen。
* 使用`&op_USM`進行遮色片銳利化調整。 它會套用不銳利化遮色片，這是業界標準的銳利化濾鏡。 依照下列准則，使用不銳利化遮色片來銳利化影像。 「不銳利化遮色片」可讓您控制下列三個引數：

  * `&op_sharpen=amount,radius,threshold`

    * **[!UICONTROL *amount *]**（0-5，效果強度）。
    * **[!UICONTROL *半徑&#x200B;*]**(0-250，在銳利化物件周圍繪製的「銳利化線條」寬度（以畫素為單位）。

    請注意，引數`radius`和`amount`有相反的效果。 您可以藉由增加`amount`來補償減少`radius`。 「半徑」允許更細微的控制，因為較低的值只會銳利化邊緣畫素，而較高的值會銳利化較寬的畫素範圍。

    * **[!UICONTROL *臨界值&#x200B;*]**（0-255，效果敏感度。）

          此參數可決定銳化像素與周圍區域的差異程度，之後才會被視為邊緣像素，濾鏡會銳化這些像素。 **[!UICONTROL threshold]**&#x200B;參數有助於避免色彩相似的區域過度銳利化，例如膚色。 例如，閾值為12會忽略膚色亮度的微小變化，以避免加上「雜訊」，同時仍會加上邊緣對比度至高對比區域，例如睫毛與皮膚相遇的區域。
      
      如需如何設定這三個引數的詳細資訊，包括篩選使用的最佳實務，請參閱下列資源：

      有關銳利化影像的Experience Manager說明主題。

      最佳做法白皮書[在Adobe Dynamic Media Classic中銳利化影像](/help/assets/assets/sharpening_images.pdf)。

    * Experience Manager也可讓您控制第四個引數：單色(0,1)。 此引數決定使用0值將遮色片銳利化調整分別套用至每個色彩元件，或是使用1值將影像亮度/強度套用至影像。

最佳作法是從「遮色片銳利化調整半徑」引數開始。 您可以開始使用的半徑設定如下：

* **[!UICONTROL 網站]** - 0.2-0.3畫素
* **[!UICONTROL 像片列印(250-300 ppi)]** - 0.3-0.5畫素
* **[!UICONTROL 膠印列印(266-300 ppi)]** - 0.7-1.0畫素
* **[!UICONTROL 畫布列印(150 ppi)]** - 1.5-2.0畫素

逐漸將數量從1.75增加到4。 如果銳利化仍不是想要的結果，請以小數增量增加半徑，然後再次將數量從1.75設定為4。 視需要重複。

將單色引數設定保留為0。

### JPEG壓縮的最佳作法(`&qlt=`) {#best-practices-for-jpeg-compression-qlt}

* 此引數會控制JPG編碼品質。 較高的值表示影像品質較高，但檔案大小較大；或者，較低的值表示影像品質較低，但檔案大小較小。 此引數的範圍為0至100。
* 若要最佳化品質，請勿將引數值設為100。 設定90或95與100之間的差異幾乎無法察覺，但100卻不必要地增加了影像檔案的大小。 因此，若要最佳化品質但避免影像檔案變得太大，請將`qlt=`值設為90或95。
* 若要針對較小的影像檔案大小進行最佳化，但將影像品質維持在可接受的等級，請將`qlt=`值設定為80。 值低於70到75會造成顯著的影像品質降低。
* 最佳做法是將`qlt=`值設定為85。
* 使用含有`qlt=`的色度旗標。

  * `qlt=`引數有第二個設定，可讓您使用值`,1`開啟RGB色度縮減取樣，或使用值`,0`關閉。
  * 從關閉RGB色度縮減取樣(`,0`)開始。 此設定通常會產生更好的影像品質，尤其是對於具有大量銳利邊緣和對比的人工合成影像。

JPG壓縮的最佳作法是使用`&qlt=85,0`。

## JPEG大小調整的最佳實務(`&jpegSize=`) {#best-practices-for-jpeg-sizing-jpegsize}

jpegSize是一個很有用的引數。 使用它可保證影像不會超過特定大小。 此引數用於傳遞至記憶體有限的裝置。

* 此引數設定為KB (`jpegSize=&lt;size_in_kilobytes&gt;`)。 它會定義影像傳送的允許大小上限。
* 使用`&jpegSize=`會與JPG壓縮引數`&qlt=`互動。 如果具有指定JPG壓縮引數(`&qlt=`)的JPG回應未超過jpegSize值，則影像會依定義傳回`&qlt=`。 否則，`&qlt=`會逐漸減少，直到影像符合所允許的大小上限，或直到系統判斷它無法符合併傳回錯誤為止。

如果您要將JPG影像傳遞至記憶體有限的裝置，最佳做法是設定`&jpegSize=`並新增引數`&qlt=`。

## 最佳實務摘要 {#best-practices-summary}

為了達到高影像品質和小檔案大小，最佳實務建議從下列參陣列合開始：

`fmt=jpg&qlt=85,0&resMode=sharp2&op_usm=1.75,0.3,2,0`

在大多數情況下，這種設定組合會產生卓越的結果。

如果影像需要進一步最佳化，請從半徑設定為0.2或0.3開始，逐步微調銳利化（不銳利化遮色片）引數。 然後，逐漸將數量從1.75增加到最大值4 （相當於Adobe Photoshop中的400%）。 檢查是否達到所需結果。

如果銳利化結果仍然不令人滿意，請以小數點為增量增加半徑。 對於每個小數點增量，請在1.75處重新啟動該數量，並逐漸將其增加到4。 重複此程式，直到您達到想要的結果為止。 雖然上述值是Creative Studio已驗證的方法，但您可以從其他值開始並遵循其他方法。 結果是否令您滿意是一個主觀問題；因此，需要進行結構性測試。

在實驗時，以下一般建議有助於進一步最佳化您的工作流程：

* 直接使用URL即時測試不同的引數。
* 如需參考最佳做法，請記得您可以將「動態媒體影像伺服」命令群組至影像預設集。 影像預設集是一組URL命令巨集，具有自訂預設集名稱，例如`$thumb_low$`和`&product_high$`。 URL路徑中的自訂預設集名稱會呼叫這些預設集。 這類功能可協助您針對網站上不同的影像使用模式管理命令和品質設定，並縮短URL的整體長度。
* Experience Manager也提供更進階的方式來調整影像品質，例如在擷取時套用銳利化。 若是進階使用案例，其中有多種選項可調整及最佳化演算結果，[Adobe Professional Services](https://business.adobe.com/tw/customers/consulting-services/main.html)可協助您使用自訂的insight及最佳實務。
