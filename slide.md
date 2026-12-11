---
marp: true
size: 16:9
paginate: true
lang: zh-TW
author: Denny Huang（黃一晉）
title: 軟體物料清單（SBOM）介紹：SPDX、CycloneDX 與機關實務
description: 臺北市政府開源指引培訓。介紹 SBOM、SPDX、CycloneDX、格式檢查與訪商維護，附 JSON 範例。
url: https://denny.one/sbom-training/
image: https://denny.one/sbom-training/assets/og-image.png
---

# 軟體物料清單（SBOM）

## 我們知道自己使用的軟體裡有什麼嗎？

Denny Huang（黃一晉）

臺北市政府開源指引培訓  
2026.12.09／12.11

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": ["PresentationDigitalDocument", "LearningResource"],
      "@id": "https://denny.one/sbom-training/#deck",
      "url": "https://denny.one/sbom-training/",
      "name": "軟體物料清單（SBOM）介紹：SPDX、CycloneDX 與機關實務",
      "headline": "軟體物料清單（SBOM）：我們知道自己使用的軟體裡有什麼嗎？",
      "description": "臺北市政府開源指引培訓投影片。從資安案例認識軟體物料清單（SBOM）、SPDX 與 CycloneDX 國際標準、格式檢查、廠商訪商與改版維護實務，附公開 JSON 範例。",
      "inLanguage": "zh-TW",
      "author": {
        "@type": "Person",
        "name": "Denny Huang（黃一晉）",
        "alternateName": ["Denny Huang", "黃一晉"],
        "url": "https://denny.one/"
      },
      "datePublished": "2026-12-09",
      "dateModified": "2026-12-11",
      "license": "https://creativecommons.org/licenses/by-sa/4.0/",
      "image": {
        "@type": "ImageObject",
        "url": "https://denny.one/sbom-training/assets/og-image.png",
        "width": 1280,
        "height": 720
      },
      "isAccessibleForFree": true,
      "educationalUse": "培訓教材",
      "audience": {
        "@type": "Audience",
        "audienceType": "機關業務、專案承辦、採購與資訊人員"
      },
      "about": [
        "Software Bill of Materials (SBOM)",
        "SPDX",
        "CycloneDX",
        "軟體供應鏈安全",
        "開源軟體授權與治理"
      ],
      "keywords": "SBOM, 軟體物料清單, Software Bill of Materials, SPDX, CycloneDX, 軟體供應鏈, 開源授權, 漏洞比對, 臺北市政府開源指引"
    },
    {
      "@type": "BreadcrumbList",
      "itemListElement": [
        {
          "@type": "ListItem",
          "position": 1,
          "name": "Denny Huang",
          "item": "https://denny.one/"
        },
        {
          "@type": "ListItem",
          "position": 2,
          "name": "軟體物料清單（SBOM）介紹",
          "item": "https://denny.one/sbom-training/"
        }
      ]
    }
  ]
}
</script>

<script>
document.head.insertAdjacentHTML('afterbegin', '<base target="_blank">');
document.querySelector('.bespoke-marp-osc')?.setAttribute('data-nosnippet', '');
if (window.location.hostname === 'denny.one') {
  window.dataLayer = window.dataLayer || [];
  window.gtag = function () { window.dataLayer.push(arguments); };
  window.gtag('js', new Date());
  window.gtag('config', 'G-SJL6EQRW3V');
  const script = document.createElement('script');
  script.async = true;
  script.fetchPriority = 'low';
  script.src = 'https://www.googletagmanager.com/gtag/js?id=G-SJL6EQRW3V';
  document.head.appendChild(script);
}
</script>

---

![w:333 投影片網址 QR Code](assets/slides-qr.png)

## [denny.one/sbom-training/](https://denny.one/sbom-training/)

---

# Denny Huang

- [SITCON 學生計算機年會](https://sitcon.org/) 共同發起人
- [COSCUP 開源人年會](https://coscup.org/) 長期志工
- [HITCON 台灣駭客年會](https://hitcon.org/) 長期志工
- GDG Cloud Taipei Organizer
- 曾任雷亞遊戲（Rayark Inc.）資料分析團隊主管
- [About me](https://denny.one/)

---

# 如果今天這些服務都不能用了？

<style>
section .news-extract { border-left: 4px solid #b6bcc1; padding: 0.3em 0.7em; margin: 0.4em 0; }
section .news-source { font-size: 0.66em !important; line-height: 1.4; margin: 0 0 0.25em !important; }
section .news-body { font-size: 1em; line-height: 1.35; font-weight: 600; }
section .news-pair { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 26px; margin: 0.2em 0 0.45em; align-items: start; }
section .news-pair .news-extract { margin: 0; }
section .news-crop { display: block; width: auto !important; height: auto !important; max-width: 100% !important; max-height: 168px !important; object-fit: contain; object-position: left center; margin: 0 !important; }
section .news-pair .news-crop { max-height: 142px !important; }
section .news-caveat { font-size: 0.68em !important; line-height: 1.4; margin: 0.4em 0 !important; }
</style>

<div class="news-extract">
  <p class="news-source">上報 · 2026.10.22 · <a href="https://www.upmedia.mg/tw/international/headlines/272095">原文</a> · <a href="https://tw.news.yahoo.com/php%E5%9A%B4%E9%87%8D%E6%BC%8F%E6%B4%9E%E8%A1%9D%E6%93%8A%E5%85%A8%E7%90%83-%E9%AB%98%E5%B8%82%E6%97%A9%E8%8B%97%E5%80%8B%E4%BA%BA%E7%B6%B2%E7%AB%99-%E5%BA%A6%E9%97%9C%E9%96%89-%E8%B3%87%E5%AE%89%E7%BD%B2%E6%80%A5%E7%99%BC%E8%AD%A6%E5%91%8A-065900893.html">轉載</a></p>
  <div class="news-body" data-news-crop="upmedia">PHP嚴重漏洞衝擊全球！高市早苗個人網站一度關閉、資安署急發警告</div>
</div>

日本部分政府網站、銀行與餐飲預約服務暫停。

有主機服務 10/23 停用 PHP，到 11/4 還在安排恢復。

**就算只是預防性停機，服務也已經中斷了。**

<p class="news-caveat">參考來源：<a href="https://www.cna.com.tw/news/ait/202610220169.aspx">中央社（10/22）</a> · <a href="https://hminfo.canon.jp/faq/show/505?back=front%2Fcategory%3Ashow&amp;category_id=105&amp;page=1&amp;site_domain=default&amp;sort=sort_adjust_value&amp;sort_order=asc">Canon HOME（11/4）</a></p>

---

# 為什麼詐騙集團知道這麼多？

<div class="news-pair">
<div class="news-extract">
  <p class="news-source">中央社 · 2026.11.04 · <a href="https://www.cna.com.tw/news/aopl/202611040052.aspx">原文</a></p>
  <div class="news-body" data-news-crop="cna">訂位系統資安事件　新航4.6萬筆訂位紀錄恐受波及</div>
</div>
<div class="news-extract">
  <p class="news-source">台灣事實查核中心 · 2026.12.08 · <a href="https://tfc-taiwan.org.tw/fact-check-reports/cathay-pacific-booking-alert-line-scam-warning/">原文</a></p>
  <div class="news-body" data-news-crop="tfc">網傳「國泰航空訂位異常通知」是詐騙 誘導加入非官方LINE帳號</div>
</div>
</div>

<p>香港已有詐騙案用外洩的旅客與航班資料冒充客服，<br>有受害者損失 120 萬港幣。<span class="news-source">（<a href="https://www.hkpc.org/en/about-us/media-centre/media-message/2026/stay-alert-data-security-incident?template=hkpc_text">HKCERT，10/30</a>）</span></p>

**系統資料一旦外洩，姓名、航班和行程就會變成詐騙的素材。**

---

# 如果今天收到資安署的通知？

<div class="news-extract">
  <p class="news-source">資通安全署 · 2026.10.22 · <a href="https://web.moda.gov.tw/ACS/press/news/press/21134">原文</a></p>
  <div class="news-body" data-news-crop="acs">網站開發程式語言PHP釋出緊急安全更新 資安署呼籲儘速完成修補</div>
</div>

## 我們機關有哪些系統用到 PHP？

- 用的是哪個版本？
- 哪些系統可能受影響？
- 有資料可以查，還是要一家一家問廠商？

平時就有元件與版本資料，收到通知時才能更快盤點。

---

# 廠商交了一份 `sbom.json`

上午填的檢核表，有一項是 SBOM。

- 這份清單是哪套系統、哪個版本的？
- 裡面寫了哪些資訊？
- 有看不懂的地方，要怎麼問廠商？

---

# 如果某一批醬油出了問題？

![w:1000 便當與調味醬的原料組成](assets/food-composition.svg)

哪些便當可能用到了這批醬油？

---

# 一套預約系統用了哪些程式？

![w:1000 便民預約系統示意：直接與間接相依](assets/software-composition.svg)

軟體元件（Component）、套件／函式庫（Package / Library）  
直接相依（Direct Dependency）、間接相依（Transitive Dependency）

---

# Software Bill of Materials

## 軟體物料清單（SBOM）

記錄軟體裡的元件、版本、授權資訊及相依關係。

軟體供應鏈（Software Supply Chain）：從各元件的開發、整合到系統交付。

- 元件出現漏洞時，清查哪些系統可能受影響
- 檢視元件的授權資訊，供後續審查
- 系統改版、更換維護廠商時，有資料可以查

---

# Log4j（2021）：哪些系統可能受影響？

漏洞編號：[CVE-2021-44228](https://logging.apache.org/security.html#CVE-2021-44228) — `log4j-core`

| 假設機關有三套系統 | SBOM 記載的內容 | 版本比對結果 |
| --- | --- | --- |
| A | `log4j-core 2.14.1` | 在受影響版本內 |
| B | `log4j-core 2.17.1` | 不在受影響版本內 |
| C | Log4j，版本不明 | 無法判斷 |

只知道有用 Log4j，夠不夠？

---

# 三家廠商，三種清單

| 廠商 | 提供的內容 |
| --- | --- |
| A（Word） | 本系統使用 PostgreSQL 資料庫 |
| B（Excel） | Postgres，16.4 |
| C（JSON） | `"name": "postgresql"` / `"version": "16.4"` |

假設有 1,000 套系統，要怎麼一次找出哪些用了 PostgreSQL 16.4？

**機器可讀（Machine-readable）：讓電腦依照共同規則讀取資料。**

---

# Source SBOM、SPDX、JSON

| 分類 | 指的是什麼？ |
| --- | --- |
| 類型（Type） | 根據哪些資料產生？例如 Source SBOM |
| 標準（Standard） | 欄位與資料結構用什麼規格？例如 SPDX |
| 檔案格式（Serialization） | 資料怎麼寫進檔案？例如 JSON、XML |

---

# SBOM 是從哪裡產生的？

<style scoped>
.sbom-type-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 28px;
  align-items: start;
  text-align: center;
  margin: 0.55em 0;
}
.sbom-type-grid > div { min-width: 0; }
.sbom-type-grid h2 { font-size: 1.04em !important; margin: 0 0 0.5em !important; line-height: 1.25 !important; }
.sbom-type-grid img {
  display: block;
  box-sizing: border-box;
  width: 100% !important;
  height: auto !important;
  max-width: none !important;
  max-height: none !important;
  aspect-ratio: 3 / 2;
  object-fit: cover;
  object-position: center;
  margin: 0;
}
.sbom-type-grid p { font-size: 0.9em !important; line-height: 1.35 !important; margin: 0.4em 0 !important; }
.sbom-type-grid .sbom-detail { font-size: 0.82em !important; }
</style>

<!-- _footer: "照片來源：[Laliv g](https://commons.wikimedia.org/wiki/File:Bento_ingredients.jpg) / [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)　·　[Kent Wang](https://commons.wikimedia.org/wiki/File:Tsukiji_Market_2017_%2838052266396%29.jpg) / [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/)　·　[MassaWikiniki](https://commons.wikimedia.org/wiki/File:Homemade_lunch_box.jpg) / [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)" -->

<div class="sbom-type-grid">
  <div>
    <h2>Source SBOM</h2>
    <img src="assets/source-bento-ingredients.jpg" alt="便當食材" width="1275" height="720">
    <p>查看食譜與備料清單</p>
    <p class="sbom-detail">原始碼與套件資料</p>
  </div>
  <div>
    <h2>Build SBOM</h2>
    <img src="assets/build-tamagoyaki.jpg" alt="築地市場製作玉子燒" width="1080" height="720">
    <p>記錄料理過程</p>
    <p class="sbom-detail">軟體建置過程</p>
  </div>
  <div>
    <h2>Analyzed SBOM</h2>
    <img src="assets/analyzed-bento.jpg" alt="完成的手作便當" width="1080" height="810">
    <p>從成品辨識食材</p>
    <p class="sbom-detail">安裝檔等軟體成品</p>
  </div>
</div>

同一套軟體，用不同方式產生的清單可能不同。

---

# SPDX / CycloneDX

兩種常見的 SBOM 國際標準

| | SPDX | CycloneDX |
| --- | --- | --- |
| 維護組織 | Linux Foundation | OWASP Foundation |
| 標準編號 | ISO/IEC 5962 | ECMA-424 |
| 今天使用的範例 | 2.3 / JSON | 1.6 / JSON |

兩種都能記錄元件、版本、授權資訊及相依關係。

---

# Python 與 Laravel 的 SBOM

| 項目 | Python（SPDX 2.3） | Laravel（CycloneDX 1.6） |
| --- | --- | --- |
| 元件清單 | `packages` | `components` |
| 元件名稱 | `name`: `bzip2` | `name`: `framework` |
| 元件版本 | `versionInfo`: `1.0.8` | `version`: `v7.30.6` |

Laravel 範例在元件的 `licenses` 欄位標示 MIT 授權。

[Python 原始檔](https://www.python.org/ftp/python/3.14.0/python-3.14.0-amd64.exe.spdx.json) · [Laravel 原始檔](https://github.com/CycloneDX/cyclonedx-php-composer/blob/defcbfed77054ae9659eb6092422456bb24c1114/demo/laravel-7.12.0/results/bom.1.6.json)

---

# Laravel 的相依關係

| 元件 | 版本 |
| --- | --- |
| 示範專案 | `dev-master` |
| ↳ `laravel/laravel` | `v7.12.0` |
| 　 ↳ `laravel/framework` | `v7.30.6` |

同樣的相依關係，兩種標準的寫法不同：

CycloneDX：`dependencies` / `dependsOn`  
SPDX 2.3：`relationships` / `DEPENDS_ON`

---

# 選 SPDX 還是 CycloneDX？

- 機關是否有指定的標準與版本？
- 廠商能提供哪種？我們的工具讀得進去嗎？
- 能否先拿一份範例試讀，確認所需的欄位都有？

如果沒有另外要求，不必為了不同標準重複交付。

---

# Laravel 範例的基本資料

[Laravel 公開 SBOM](https://github.com/CycloneDX/cyclonedx-php-composer/blob/defcbfed77054ae9659eb6092422456bb24c1114/demo/laravel-7.12.0/results/bom.1.6.json)

| 項目 | 內容 |
| --- | --- |
| 專案名稱 | `cyclonedx-php-composer-demo` |
| 專案版本 | `dev-master` |
| 元件數量 | `components` 62 筆 |
| 產製工具 | `cyclonedx-php-composer` |
| 產製時間 | 未提供 |

---

# DEMO：Export SBOM

[GitHub 公開專案：PyPA sampleproject](https://github.com/pypa/sampleproject)

1. **Insights**
2. **Dependency graph**（相依關係）
3. **Export SBOM**（匯出清單）

匯出的是專案的相依清單（Source SBOM）。

[GitHub 官方操作說明](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/establish-provenance-and-integrity/export-dependencies-as-sbom)

---

# DEMO：SBOM Checker

[sbomify SBOM Checker](https://sbomify.com/tools/sbom-checker/)

1. 點選 **Paste JSON instead**
2. 貼上 [Laravel 完整 SBOM JSON](https://raw.githubusercontent.com/CycloneDX/cyclonedx-php-composer/defcbfed77054ae9659eb6092422456bb24c1114/demo/laravel-7.12.0/results/bom.1.6.json)
3. 點選 **Check pasted SBOM**

**Schema validation**：檢查欄位與資料結構是否符合規格。

內部系統的 SBOM，不要貼到公開網站。

---

# Schema Valid

![w:850 Laravel 範例先前線上檢查畫面：Schema Valid，其他項目另有缺漏](assets/laravel-check-result.png)

這份 SBOM 沒有產製時間，格式檢查仍然通過。

2026.11.19 實測畫面（局部）

---

# 有了 SBOM，還需要檢查哪些事？

| 想知道什麼？ | 怎麼確認？ |
| --- | --- |
| 格式正確嗎？ | 做 Schema 檢查 |
| 這份清單怎麼來的？ | 看產製者、工具與時間 |
| 是這次交付的軟體嗎？ | 核對版本、涵蓋範圍與建置紀錄 |
| 有資安或授權問題嗎？ | 另外做漏洞比對、授權審查 |

SBOM、弱點掃描報告、授權合規聲明是不同的資料。

---

# 不同的案件，可以有不同的做法

| 案件情境 | 可以考慮的做法 |
| --- | --- |
| 新開發的資訊系統 | 在開發、建置過程中產生 SBOM |
| 多年前建置的既有系統 | 利用現有資料，或分析軟體成品 |
| 採購套裝軟體 | 取得原廠提供的 SBOM |
| 需要獨立核對廠商資料 | 分析實際交付的軟體 |

依案件需求約定產製方式，不必每案都要求所有類型。

先確認版本、涵蓋範圍與限制；上線後還要考量部署與執行環境。

---

# SBOM 要找誰拿？

| 軟體怎麼來的？ | 可以先找誰？ |
| --- | --- |
| 自行或委外開發 | 開發與建置團隊 |
| 採購套裝軟體 | 原廠或供應商 |
| 既有系統／雲端服務 | 維護廠商或雲端服務商 |

先問對方手上有哪些元件與版本的資料。

---

# 產生與維護 SBOM 的成本

| 廠商 | 機關 |
| --- | --- |
| 整理軟體與元件資料 | 接收、核對清單與交付版本 |
| 補齊缺少的版本與授權資訊 | 找適當人員協助審查 |
| 改版後更新清單 | 保存、比對、追蹤問題 |

工具不一定收費，但舊系統若缺乏版本紀錄，整理資料仍需人力。

---

# 訪商時就可以問

- SBOM 能涵蓋本案哪些軟體、哪些元件？
- 能提供哪個標準與版本？什麼時候交？
- 會根據哪些資料產生？哪些元件可能無法列出？
- 手上已有什麼資料？哪些要另外整理？
- 改版後如何更新？資料缺漏時由誰補正？

請廠商依需求估價，機關將交付條件寫進採購文件。

---

# 收到 SBOM 之後，怎麼問廠商？

假設這次交付的是預約系統 2.4。

**機關：** 這份清單有包含前端和後端嗎？

**廠商：** 目前只有後端。我們附上 2.4 的建置紀錄，前端會在約定期限內補交。

現在可以先核對哪一部分？

---

# 機關與廠商怎麼分工？

| 角色 | 工作 |
| --- | --- |
| 業務／專案承辦 | 核對交付項目、整理問題、追蹤回覆 |
| 廠商 | 說明產製方式、補正與更新 |
| 資訊／資安人員 | 確認軟體版本、範圍與漏洞影響 |
| 採購／履約人員、主管 | 依契約辦理、協調分工與資源 |

實際權責依各機關分工。

---

# 系統改版，SBOM 也要更新

**Python 官方發布案例（Windows x64）**

| 軟體版本 | 安裝程式 | SBOM |
| --- | --- | --- |
| 3.14.0 | [EXE](https://www.python.org/ftp/python/3.14.0/python-3.14.0-amd64.exe) | [SPDX JSON](https://www.python.org/ftp/python/3.14.0/python-3.14.0-amd64.exe.spdx.json) |
| 3.14.1 | [EXE](https://www.python.org/ftp/python/3.14.1/python-3.14.1-amd64.exe) | [SPDX JSON](https://www.python.org/ftp/python/3.14.1/python-3.14.1-amd64.exe.spdx.json) |

機關：每個交付版本的 SBOM 都要留檔，不要只存連結。

廠商：可用 [GitLab Package Registry](https://docs.gitlab.com/user/packages/generic_packages/) 等平台，隨版本一起存放與發布。

---

# 閉源軟體也可能需要 SBOM

- 買來的專有軟體，可能用了開源套件。
- 自行開發的系統，也可能使用專有元件。

列出軟體使用了哪些元件，不等於公開原始碼。

---

# 臺灣的 SBOM 推動進度

| 時間 | 事項 |
| --- | --- |
| 2026.04 | 資安署、資安院邀集 8 家業者交流產製經驗 |
| 2026.06 | 套裝軟體共契：廠商填報軟體產品元件表，已有 SBOM 可併附 |
| 2026.08 | 資安院介紹 SBOM 管理流程 |
| 2026.09 | 政府委外資服聯合稽核發現 SBOM 管理不完整 |
| 2027（規劃） | 擴大聯合稽核至中央及地方各級政府 |

[資安署](https://moda.gov.tw/ACS/press/news/press/19580) · [政府軟體採購網](https://gsmarket.adi.gov.tw/portal/最新消息/詳細資料?id=706) · [聯合稽核](https://moda.gov.tw/ACS/press/news/press/20704)

---

# 檢核表裡的 SBOM

**臺北市政府發展與導入開源技術評估指引**

2026.12.04 函頒（府授資策字第 1153013194 號）

| 檢核事項（摘要） | 對應的工作 |
| --- | --- |
| 國際標準、機器可讀格式 | 選用 SPDX 或 CycloneDX 等標準 |
| 版本、產製工具與時間 | 確認這份清單對應哪套軟體、如何產生 |
| 授權合規聲明、持續維護 | 另行審查、隨軟體改版更新清單 |

[正式指引函頒公告與附件](https://www.fhehs.tp.edu.tw/news/%E5%87%BD%E9%A0%92%E3%80%8C%E8%87%BA%E5%8C%97%E5%B8%82%E6%94%BF%E5%BA%9C%E7%99%BC%E5%B1%95%E8%88%87%E5%B0%8E%E5%85%A5%E9%96%8B%E6%BA%90%E6%8A%80%E8%A1%93%E8%A9%95%E4%BC%B0%E6%8C%87%E5%BC%95%E3%80%8D/)

---

# Practice：系統 2.4，SBOM 2.3

| 交付與檢查項目 | 版本／結果 |
| --- | --- |
| 預約系統 | 2.4 |
| SBOM 內標示的軟體版本 | 2.3 |
| 格式檢查 | 通過 |

你會怎麼問廠商？接下來找誰協助？

---

# 可以怎麼回覆廠商？

目前格式檢查通過，但還無法確認清單是否對應 2.4。

> 請提供這份 SBOM 與 2.4 的版本對照或建置紀錄。  
> 如果清單尚未更新，請依約補正。

承辦追蹤回覆，請資訊人員協助核對。

---

# 回到你手上的案子

- SBOM 是哪套軟體、哪個版本的？
- 這份清單怎麼產生的？哪些元件沒有列進去？
- 已經檢查過什麼？還需要哪些資料？
- 下次系統改版，誰提供、誰確認新的清單？

---

# 我們不一定要會寫程式

## 但要能掌握自己使用的軟體。

---

# Q&A

---

<!-- _paginate: false -->

<style scoped>
img { vertical-align: middle; }
</style>

# Thanks for listening

<br>
<br>

###### 本投影片原創內容採用
[![w:60 CC BY-SA](assets/by-sa.png) 創用 CC「姓名標示－相同方式分享 4.0 國際」授權條款](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hant) 釋出
[![w:60](assets/marp.svg) Marp](https://marp.app/) 製作
[SBOM 範例來源與授權](materials/SOURCE_NOTES.txt) · [線上檢查畫面來源](https://sbomify.com/tools/sbom-checker/)

---

# 附錄：六種 SBOM 類型

| 類型 | 根據的資料 | 用途 | 限制 |
| --- | --- | --- | --- |
| Design | 設計規格 | 提早評估選用元件 | 尚未反映成品 |
| Source | 原始碼、套件資料 | 提早掌握相依關係 | 可能包含未打包元件 |
| Build | 建置紀錄 | 對應建置產物 | 可能遺漏動態相依 |
| Analyzed | 軟體成品 | 不需原始碼也能核對 | 可能漏判、誤判 |
| Deployed | 安裝環境 | 盤點已安裝元件 | 未必反映執行狀況 |
| Runtime | 執行環境 | 掌握動態載入元件 | 受觀察時間與操作範圍限制 |

同一份 SBOM 可包含多種類型的資訊。 [CISA 原文](https://www.cisa.gov/sites/default/files/2023-04/sbom-types-document-508c.pdf) · [HTML 版](https://sbom-catalog.openssf.org/sbom-types.html)

---

# 附錄：SPDX 與 CycloneDX 欄位對照

| 欄位意義 | SPDX 2.3 | CycloneDX 1.6 |
| --- | --- | --- |
| 規格版本 | `spdxVersion` | `specVersion` |
| 元件名稱 | `packages[].name` | `components[].name` |
| 元件版本 | `versionInfo` | `version` |
| 授權資訊 | `licenseDeclared` 等 | `licenses` |
| 相依關係 | `relationships` | `dependencies` |

不同規格版本會有差異；上表不全是必填欄位。

---

# 附錄：三個不同的 version

[Laravel 範例](https://raw.githubusercontent.com/CycloneDX/cyclonedx-php-composer/defcbfed77054ae9659eb6092422456bb24c1114/demo/laravel-7.12.0/results/bom.1.6.json)

| 意義 | 原始欄位 | 值 |
| --- | --- | --- |
| 規格版本 | `specVersion` | `1.6` |
| 清單版本 | 最外層 `version` | `1` |
| 軟體專案版本 | `metadata.component.version` | `dev-master` |

軟體專案的版本不等於各元件的版本。

---

# 附錄：元件資訊（CycloneDX）

Laravel 範例：`laravel/framework`，版本 `v7.30.6`

![w:960 群組、名稱、版本與 JSON 欄位對照](assets/component-fields.svg)

```json
{
  "group": "laravel",
  "name": "framework",
  "version": "v7.30.6"
}
```

[原始 SBOM（CycloneDX 1.6）](https://github.com/CycloneDX/cyclonedx-php-composer/blob/defcbfed77054ae9659eb6092422456bb24c1114/demo/laravel-7.12.0/results/bom.1.6.json)

---

# 附錄：相依關係（SPDX）

![w:960 CPython 相依於 bzip2](assets/spdx-dependency.svg)

```json
{
  "spdxElementId": "SPDXRef-PACKAGE-cpython",
  "relationshipType": "DEPENDS_ON",
  "relatedSpdxElement": "SPDXRef-PACKAGE-bzip2"
}
```

這兩個 ID 對應元件清單裡的 `SPDXID`。

[原始 SBOM（SPDX 2.3）](https://www.python.org/ftp/python/3.14.0/python-3.14.0-amd64.exe.spdx.json)

---

# 附錄：Python SBOM 的格式錯誤

[Python 3.14.0 Windows x64 的 SBOM](https://www.python.org/ftp/python/3.14.0/python-3.14.0-amd64.exe.spdx.json)

| 檔案中的值 | SPDX 2.3 Schema 接受的值 |
| --- | --- |
| `PACKAGE_MANAGER` | `PACKAGE-MANAGER` |

2026.11.19 線上檢查：21 處同類型錯誤。

[原始檢查畫面](assets/python-check-full.png)

---

# 附錄：SBOM 相關工具

| 想做什麼？ | 參考工具 |
| --- | --- |
| 檢視元件與相依關係 | [資安院 ex-sbom](https://material.nics.nat.gov.tw/material/maintainable/sbom-gui-tool/)（本機工具，會連網查詢） |
| 檢查 SBOM 格式 | [sbomify SBOM Checker](https://sbomify.com/tools/sbom-checker/)（線上工具） |
| 產生 SBOM | Syft、Trivy |
| 比對已知漏洞 | OSV-Scanner |

[資安院：SBOM 開源工具使用說明](https://material.nics.nat.gov.tw/material/maintainable/Guide_to_SBOM_and_OSV_Tools/)

內部系統的 SBOM，先確認工具會不會把資料傳到外部。

---

# 附錄：公開 SBOM 範例

- [Laravel：CycloneDX 1.6](https://github.com/CycloneDX/cyclonedx-php-composer/blob/defcbfed77054ae9659eb6092422456bb24c1114/demo/laravel-7.12.0/results/bom.1.6.json)
- [Python 3.14.0 Windows x64：SPDX 2.3](https://www.python.org/ftp/python/3.14.0/python-3.14.0-amd64.exe.spdx.json)
- [SPDX Maven 小型範例](https://github.com/spdx/spdx-examples/blob/08a3552c7a5348f79ae996196a5c4f99e068607e/software/example8/spdx2.3/examplemaven-0.0.1.spdx.json)

前兩份完整 JSON 隨教材包提供。

---

# 附錄：政策與規格來源

- [臺北市開源指引函頒公告與附件](https://www.fhehs.tp.edu.tw/news/%E5%87%BD%E9%A0%92%E3%80%8C%E8%87%BA%E5%8C%97%E5%B8%82%E6%94%BF%E5%BA%9C%E7%99%BC%E5%B1%95%E8%88%87%E5%B0%8E%E5%85%A5%E9%96%8B%E6%BA%90%E6%8A%80%E8%A1%93%E8%A9%95%E4%BC%B0%E6%8C%87%E5%BC%95%E3%80%8D/)
- [資安署：2026 年 SBOM 工作坊](https://moda.gov.tw/ACS/press/news/press/19580)
- [政府軟體採購網：1150204 公開徵求](https://gsmarket.adi.gov.tw/portal/最新消息/詳細資料?id=706)
- [資安院：SBOM 概念與應用流程](https://www.nics.nat.gov.tw/core_business/information_security_information_sharing/cybersecuritynews/37ad677d-7eed-4ab2-b6a7-3e9a84e376ba/)
- [SPDX 官方規格](https://spdx.dev/use/specifications/) · [CycloneDX 官方規格](https://cyclonedx.org/specification/overview/)
