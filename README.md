# 軟體物料清單（SBOM）介紹

臺北市政府開源指引培訓 · 2026 年 12 月 9 日、11 日 · Denny Huang（黃一晉）

**[閱讀投影片](https://denny.one/sbom-training/)**

機關承辦、採購與資訊人員可以用這份教材練習核對廠商交付的軟體版本與元件範圍。假設廠商交付預約系統 2.4 版，清單卻寫 2.3 版，即使格式檢查通過，你會請廠商提供什麼資料？[開啟課堂練習](https://denny.one/sbom-training/#practice%E7%B3%BB%E7%B5%B1-24sbom-23)

## 公開 SBOM 範例

| 開啟 JSON 範例 | 可以練習什麼 |
| --- | --- |
| [Laravel 專案（CycloneDX 1.6）](https://denny.one/sbom-training/materials/laravel-7.12.0.cdx-1.6.json) | 比較專案本身的版本與 `laravel/framework` 元件的版本。 |
| [Python 3.14.0 Windows x64（SPDX 2.3）](https://denny.one/sbom-training/materials/python-3.14.0-amd64.exe.spdx.json) | 找出 CPython 與 `bzip2` 之間的相依關係。 |

## 教材授權與改編

投影片原創內容採 CC BY-SA 4.0 授權。照片的作者與授權標在投影片頁尾，兩份 JSON 的來源與授權另見範例說明。[CC BY-SA 4.0 授權條款](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hant) · [範例來源與授權](materials/SOURCE_NOTES.txt)

改編時可編輯原稿，再用 Marp CLI 執行 `marp slide.md -o index.html` 重建網頁版。[投影片原稿](slide.md)
