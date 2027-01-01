# VSCode Lite Edit

[![GitHub Release Date](https://img.shields.io/github/release-date/emptylight370/siyuan-vscodelite-edit?display_date=published_at)](https://github.com/emptylight370/siyuan-vscodelite-edit/releases/latest)
[![GitHub Release](https://img.shields.io/github/v/release/emptylight370/siyuan-vscodelite-edit)](https://github.com/emptylight370/siyuan-vscodelite-edit/releases/latest)
[![GitHub issue custom search in repo](https://img.shields.io/github/issues-search/emptylight370/siyuan-vscodelite-edit?query=state%3Aopen%20label%3A%22help%20wanted%22&label=Issues%20need%20help&labelColor=%23112E32)](https://github.com/emptylight370/siyuan-vscodelite-edit/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22help%20wanted%22)
[![GitHub Repo stars](https://img.shields.io/github/stars/emptylight370/siyuan-vscodelite-edit)](https://github.com/emptylight370/siyuan-vscodelite-edit)

> [!WARNING]
> 主題3.0.0及以上版本適配思源3.7.0，舊版本思源請自行下載安裝2.x版本主題。

從VSCode Lite脫胎而來，進一步美化介面。

使用深色模式測試，預計明亮模式沒有問題。

如果出現顯示錯誤請重新載入思源。

原作者：[TinkMingKing](https://github.com/TinkMingKing)

使用說明：[鏈滴](https://ld246.com/article/1728034766990)
設定說明：[GitHub](https://github.com/emptylight370/siyuan-vscodelite-edit/blob/scss/Configure.md)

# 特色

- 各級標題樣式（進一步調整）
- 微調版面配置及配色
- 個人化調整
- 調整代碼區塊
- 表格顯示效果
- 適配部分外掛
- 限制嵌入區塊顯示高度（可手動關閉）
- 多層列表序號樣式
- 設定編輯頁面
- 文件樹與大綱縮進
- 調整標記突顯樣式
- 雙分頁欄，可將釘選分頁單獨一行顯示
- 打字機模式，將游標所在區塊置中顯示
- 可增大底部懸浮提示間距，避免游標遮擋（於設定中啟用，需思源3.9.1以上版本生效）

# 設定

目前可以使用標題欄上的`VC`按鈕編輯設定檔。

受設定載入方式的限制，新版本新增的設定項需要在設定面板中手動啟用。這樣不會遺失先前的設定資料。

# 更新日誌

> 完整更新日誌請見[changelog](https://github.com/emptylight370/siyuan-vscodelite-edit/blob/scss/changelog.md)  
> 提交歷史日誌請見[whatschange](https://github.com/emptylight370/siyuan-vscodelite-edit/blob/scss/whatschange.md)

- v3.2.6
  - 修復匯出圖片時標題圖示錯誤(#48 thanks @dubstefu)
  - 改進集市樣式
- v3.2.5
  - 嵌入塊高度限制已失效，暫時移除
  - 改進背景圖片外掛適配
- v3.2.4
  - 適應思源 3.9.1 文件樹縮排改動，窄面板下保持每級固定縮排

# 特殊適配

## 自定義屬性

![readme_custom_attribute](resources/readme_custom_attribute.webp)

### 啟用方法

在區塊或文件的**自定義屬性面板**中新增`vsce`屬性，並在其中填入一個或多個有效的屬性值。若使用多個屬性值，需以空格分隔。

> [!IMPORTANT]
> 由於思源官方已發布[Callout block(提示區塊)](https://github.com/siyuan-note/siyuan/issues/16051)（[發布連結](https://ld246.com/article/1765878002926)），主題在之前的版本已移除自行實作的引述區塊Callout樣式。現在，你可以根據[此文件](https://ld246.com/article/1765879590836)進行遷移操作。

### 可用屬性值

|    可用屬性值     |    使用範圍    | 使用效果                               | 最低支援 | 最近更新 |
| :---------------: | :------------: | -------------------------------------- | -------- | -------- |
|     `no-tag`      | 文件或內容區塊 | 停用所選範圍中的段落內標籤樣式         | 2.3.0    | 2.3.0    |
|    `mark-hide`    | 文件或段落區塊 | 標記挖空，隱藏標記文字，滑鼠懸停顯示   | 2.3.8    | 2.3.8    |
|    `table-min`    |    表格區塊    | 強制使用最小欄寬，不影響手動設定       | 2.3.0    | 2.3.0    |
|    `no-thead`     |    表格區塊    | 停用表頭(`<thead>`)的顏色與置中對齊    | 2.3.0    | 2.3.0    |
|   `hide-thead`    |    表格區塊    | 視覺上隱藏表頭元素                     | 2.5.0    | 2.5.0    |
|     `row-bg`      |    表格區塊    | 為偶數列添加背景色                     | 3.0.12   | 3.0.12   |
|     `col-bg`      |    表格區塊    | 為偶數欄添加背景色                     | 3.0.12   | 3.0.12   |
| `av-no-add-entry` |   資料庫區塊   | 隱藏資料庫新增條目按鈕（新增功能正常） | 2.5.2    | 2.6.2    |
| `av-no-add-view`  |   資料庫區塊   | 隱藏資料庫新增檢視按鈕（新增功能正常） | 2.5.2    | 2.5.2    |
| `av-no-main-key`  |   資料庫區塊   | 隱藏資料庫主鍵                         | 3.0.0    | 3.0.0    |

## 外掛適配

外掛適配開關在沒有安裝對應外掛時建議關閉，減輕主題載入負擔。  
目前已適配的外掛有：

- 快捷鍵面板（`siyuan-plugin-keymap`）（分類標題顏色）
- 自定義塊樣式（`custom-block`）（修復由主題造成的嵌入區塊中自定義塊顯示問題）
- 替換背景圖（`siyuan-plugin-background-cover`）（透過覆寫部分外掛設定實現，相關設定不生效屬正常現象）
- 數學增強（`siyuan-plugin-math-enhance`）（限制外掛預覽寬度）

<details>
<summary>如果你想看，這裡是與替換背景圖片外掛一起使用的效果</summary>
<img src="resources/readme_background_plugin.jpg" alt="readme_background_plugin" />
</details>

## 程式碼片段

- [代碼區塊懸停顯示操作按鈕](https://ld246.com/article/1728146248791) by JeffreyChen
- [顯示釘選文件名稱（無圖示版本）](https://ld246.com/article/1728392178095) by JeffreyChen
- [修正列表序號陰影顯示位置](https://ld246.com/article/1749707279347/comment/1749718290195) by queguaiya

# 回饋

回報問題與已知問題：[issue list](https://github.com/emptylight370/siyuan-vscodelite-edit/issues) & [known issue](https://github.com/emptylight370/siyuan-vscodelite-edit/discussions/42)。

不使用GitHub或無法存取？  
[寄信給我](<mailto:emptylight@foxmail.com?subject=%5BVSCE%5D%20&body=SiYuan%20%E7%89%88%E6%9C%AC%3A%0D%0AVSCE%20%E4%B8%BB%E9%A1%8C%E7%89%88%E6%9C%AC%3A%0D%0A%E4%BD%9C%E6%A5%AD%E7%B3%BB%E7%B5%B1%3A%0D%0A%0D%0A(%E5%9C%A8%E6%AD%A4%E8%99%95%E8%BC%B8%E5%85%A5%E4%B8%A6%E5%88%AA%E9%99%A4%E9%80%99%E9%83%A8%E5%88%86)>)，  
或者[加入QQ頻道](https://pd.qq.com/s/7uxvabgbp)，  
或者[鏈滴社群](https://ld246.com/article/1728034766990)。

支持開發：[連結](https://blog.emptylight.cn/sponsor)

# 授權條款

跟隨上層儲存庫[TinkMingKing/siyuan-themes-vscodelite](https://github.com/TinkMingKing/siyuan-themes-vscodelite)使用GPL3.0授權條款

# 感謝

|                                     儲存庫                                     |                         作者                          |                              內容                              |  授權   |
| :----------------------------------------------------------------------------: | :---------------------------------------------------: | :------------------------------------------------------------: | :-----: |
|     [vscodelite](https://github.com/TinkMingKing/siyuan-themes-vscodelite)     |    [TinkMingKing](https://github.com/TinkMingKing)    |                             原主題                             | GPL3.0  |
|           [Savor](https://github.com/royc01/notion-theme/tree/main)            |          [royc01](https://github.com/royc01)          | 連接思源API程式碼(js)<br>設定檔程式碼(js)<br>列表層級效果(css) |   無    |
| [思源api](https://github.com/siyuan-note/siyuan/blob/master/docs/API_zh_CN.md) |                      思源開發者                       |                            API介面                             | AGPL3.0 |
|         [文件樹自訂](https://github.com/zxkmm/siyuan_doctree_compress)         |           [zxkmm](https://github.com/zxkmm)           |                         文件樹美化思路                         |   MIT   |
|            [Cliff-Dark](https://github.com/chenshinshi/Cliff-Dark)             | [Chensinshi](https://github.com/chenshinshi)&Crowds21 |                          背景透明思路                          |   無    |
