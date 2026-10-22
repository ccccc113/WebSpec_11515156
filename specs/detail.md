# 藍圖咖啡 Blueprint Coffee｜完整網頁規格

> 規格來源：`WebPage_11515156/docs/index.html`（依目前開啟檔案逆向整理）  
> 用途：提供後續精確修改、重製與檢視網站內容的依據。描述以 HTML、CSS、JavaScript 的現況為準；預約表單目前僅為前端示意。

## 1. 專案概要

| 項目 | 現況 |
|---|---|
| 品牌 | 藍圖咖啡 Blueprint Coffee |
| 網站主張 | 精準手沖、誠實風味；將豆子與沖煮參數視為可被量測與重複驗證的工藝 |
| 網站型態 | 繁體中文單頁品牌形象、咖啡沖煮教育、精選豆單及體驗預約入口 |
| 目標對象 | 手沖咖啡愛好者、希望理解沖煮參數的消費者與體驗課潛在學員 |
| 主要目標 | 說明品牌理念及沖煮流程、展示本季咖啡豆、引導訪客預約週末手沖體驗課 |
| 技術 | 單一 HTML5 檔案，內嵌 CSS 與原生 JavaScript；無後端、框架或建置工具 |
| 外部資源 | Google Fonts：Fraunces、Work Sans、IBM Plex Mono；沒有外部圖片，Hero 示意圖以 inline SVG 繪製 |
| 來源檔案 | `WebPage_11515156/docs/index.html` |

## 2. 網頁設定與設計系統

### 2.1 HTML head

- 語言：`zh-Hant`；字元編碼 UTF-8；viewport 使用裝置寬度，初始縮放 1。
- Title：`藍圖咖啡 Blueprint Coffee ── 精準手沖,誠實風味`。
- 載入 Google Fonts：Fraunces（可變 optical size 9–144，weight 400–700）、Work Sans（300/400/500/600）、IBM Plex Mono（400/500）。
- 對 Google Fonts 網域設定 preconnect。離線時會退回各字體族的 generic fallback。

### 2.2 色彩變數

| CSS 變數 | 色碼/值 | 用途 |
|---|---|---|
| `--ink-black` | `#081A2E` | 深藍黑、導覽、CTA、Footer |
| `--blueprint` | `#0E2A47` | 藍圖深藍區域及 Hero 底色 |
| `--blueprint-line` | `#3E6E96` | 藍圖線條、邊框 |
| `--blueprint-line-soft` | `rgba(94,155,197,0.28)` | 輔助格線與分隔線 |
| `--paper` | `#F3EEE2` | 暖紙色、頁面底色及深底文字 |
| `--paper-dim` | `#E7E0CE` | 引言區底色 |
| `--brass` | `#B8863B` | 黃銅金、主要按鈕與強調 |
| `--brass-light` | `#D2A662` | 淺金 hover、Hero 強調字 |
| `--sky` | `#6FA8DC` | 天藍輔助色、眉標及示意圖標註 |
| `--ink-on-paper` | `#182A38` | 紙色背景上的深色文字 |
| `--max-w` | `1180px` | 主要內容最大寬度 |

整體採「工程藍圖 + 暖紙 + 黃銅」方向。Hero 與沖煮流程區使用深藍格線；紙色區域承載品牌與商品內容；等寬字體和尺寸標註營造實驗室、規格圖的閱讀感。

### 2.3 字體與全域元件

- 內文使用 Work Sans；主標題及 h1/h2/h3 使用 Fraunces；眉標、參數、規格數字使用 IBM Plex Mono。
- 全域 margin/padding 歸零、`box-sizing: border-box`；HTML 平滑捲動；Body 紙色底、文字色 `--ink-on-paper`、行高 1.6、字體平滑。
- `.container` 最大寬 1180px，水平 padding 32px，置中。
- `.eyebrow` 12.5px 等寬字、大寫、0.18em 字距，前方有 22px 細線。
- `h1,h2,h3` 使用 Fraunces 600、行高 1.15、字距 -0.01em。
- `.btn` inline-flex，padding 14px 26px、2px 圓角、Work Sans 15px；主按鈕為黃銅底深藍字，ghost 為透明底描邊。主按鈕 hover 變淺金並微幅上移。
- `.btn:focus-visible` 有 2px 天藍外框與 3px offset，具明確鍵盤焦點樣式。

## 3. 資訊架構與錨點

```text
body
├── header（sticky 導覽列）
│   └── nav：品牌文字標誌、行動選單按鈕、導覽連結
├── section#top.hero：品牌主張、CTA、V60 手沖藍圖 SVG
├── section#about：品牌理念與規格表
├── section#process：五階段沖煮流程
├── section#beans：本季精選三款豆單
├── section#quote：顧客引言
├── section#cta：手沖體驗預約表單
└── footer：地址、營業時間、站內連結、Email、社群及版權
```

錨點對照：`#top` 回到首屏、`#about` 品牌故事、`#process` 沖煮藍圖、`#beans` 精選豆單、`#quote` 顧客回饋、`#cta` 預約體驗。所有內容直接位於 body，沒有 `<main>` 元素。

## 4. 區塊詳細規格

### 4.1 導覽列

- 使用語意 `<header>`，固定於頁面頂端的 sticky header；`top:0`、`z-index:50`、深藍黑半透明背景、6px backdrop blur、藍色透明底線。
- 左側文字 Logo：「藍圖咖啡」及小型英文 `BLUEPRINT COFFEE`，點擊前往 `#top`。
- 桌面導覽連結：品牌故事、沖煮藍圖、精選豆單、顧客回饋、立即預約。
- 860px 以下顯示 ☰ 按鈕，隱藏導覽列為頂部展開的深色直向選單；按鈕使用 `aria-expanded` 表示狀態，選單連結點擊後收合。

### 4.2 Hero 首屏 `#top`

- 深藍底，疊加水平與垂直間距 44px 的細藍格線；紙色文字。桌面左右雙欄，左欄略寬，區塊上下 padding 96px/110px。
- 左側 eyebrow：`SPECIALTY POUR-OVER LAB`，天藍色。
- 主標：`手沖,是一門／可以量測的工藝。`，其中「量測」以淺黃銅色呈現。主標大小 `clamp(34px,4.6vw,54px)`。
- 說明文強調產地、烘焙曲線與沖煮參數皆整理成可遵循的藍圖，萃取豆子真實風味。
- CTA：「預約手沖體驗」連到 `#cta`；「查看沖煮藍圖」連到 `#process`。
- 右側規格牌 `.blueprint-plate`：深藍半透明、藍色細框、四角工程標記。標題列標示 `FIG. 01 ── V60 DRIP SCHEMATIC` 與 `SCALE 1:1`。
- 規格牌內為 inline SVG V60 濾杯/分享壺示意圖，附尺寸線與標註：高度 120mm、水溫 92°C、粉水比 1:15、悶蒸 30 秒、總萃取 2:45、圖號 `REV. 03 / SINGLE ORIGIN`。SVG 設 `role="img"` 及描述性 `aria-label`。
- SVG 下方圖說：「每一支豆子,都有一張屬於自己的沖煮藍圖」。
- 900px 以下 Hero 改單欄、縮小上下 padding 至 64px/76px。

### 4.3 品牌理念 `#about`

- 暖紙色背景、兩欄排列，左側理念文字、右側規格表；860px 以下變單欄。
- eyebrow `OUR PHILOSOPHY`。標題：「我們只挑選，經得起精準對待的豆子。」
- 兩段內文：品牌以杯測及烘焙曲線雙重審核，強調風味可重複驗證；與中南美洲、東非小農合作，單一莊園、小批量進口並提供完整產地履歷。
- 右欄 `<dl>` 規格卡，列項如下：

| 規格欄位 | 顯示值 |
|---|---|
| 豆源模式 | 單一莊園直採 |
| 烘焙批量 | 5kg / 批，每週兩烘 |
| 杯測標準 | SCA 86 分以上 |
| 建議賞味期 | 烘焙後 30 天內 |
| 沖煮建議 | 隨包附贈參數卡 |

- 規格卡底色略深於紙色、淺褐色框線；每列等寬字體、上下內距 14px、底部細線，欄位與值左右對齊。

### 4.4 沖煮藍圖 `#process`

- 深藍背景搭配同 Hero 的 44px 方格線、紙色文字。
- 標題區眉標 `THE BLUEPRINT`，標題「五個步驟,決定一杯咖啡的誠實度。」
- 下方五步驟水平排列，以頂部線與直向分隔線形成規格表；每步包含編號/英文動詞、標題、說明、金色參數：

| 序號 | 步驟 | 說明 | 參數 |
|---|---|---|---|
| 01 / WEIGH | 秤重 | 電子秤量測粉與水，誤差控制於 0.1 克內 | 粉量 15g |
| 02 / GRIND | 研磨 | 中細研磨、顆粒均勻，避免過度萃取雜味 | 中細 / 白糖顆粒感 |
| 03 / BLOOM | 悶蒸 | 小水量喚醒咖啡粉並釋放二氧化碳 | 30 秒 |
| 04 / POUR | 注水 | 分三段緩慢注水，避免水流沖刷濾紙邊緣 | 3 段式 / 細口壺 |
| 05 / EXTRACT | 萃取 | 控制總時間與萃取率，呈現乾淨有層次風味 | 2:45 / 萃取率 20% |

- 960px 以下改兩欄；560px 以下改單欄。

### 4.5 本季精選豆單 `#beans`

- 暖紙色底。標題眉標 `THIS SEASON'S SELECTION`、主標「本季精選豆單」。
- 三款商品卡片，無商品圖片、無購買按鈕；每張以產區/處理法標籤、中文品名、產地/海拔、風味文字及建議比例/價格組成。
- 桌面三欄，卡片間距 2px 並以淺褐色作格線；卡片為 flex column，底部 meta 固定靠下。900px 以下兩欄，600px 以下單欄。

| 標籤 | 品名 | 產地/海拔 | 風味描述 | 建議比例 | 價格 |
|---|---|---|---|---|---:|
| ETHIOPIA · WASHED | 耶加雪菲 G1 | Yirgacheffe · 1,950m | 佛手柑、茉莉花香、清亮檸檬酸質；適合花香調手沖入門者 | 1:16 | NT$480 |
| PANAMA · NATURAL | 藝伎 日曬 | Boquete · 1,750m | 熱帶水果與紅酒發酵感、層次豐富；沖煮曲線講究 | 1:15 | NT$720 |
| COLOMBIA · HONEY | 薇拉小農蜜處理 | Huila · 1,850m | 焦糖甜感厚實、尾段核果香氣，穩定耐沖、適合日常 | 1:15.5 | NT$460 |

### 4.6 顧客回饋 `#quote`

- 背景為 `--paper-dim`，中央置中，最大寬度 760px。
- 以 Fraunces 大字呈現單則 blockquote：「以前覺得手沖很玄,直到看到他們給的參數卡,才知道原来每一杯背後都有邏輯可循。」
- 引言署名：「── 店內常客,週末手沖體驗課參加者」，使用黃銅色等寬字。

### 4.7 預約 CTA `#cta`

- 深藍黑背景、置中淺色文字。標題「預約你的手沖時刻」；說明每週六、日開放體驗課，現場帶訪客讀懂第一張沖煮藍圖。
- Email 表單最大寬 420px，輸入欄及黃銅色提交按鈕連成一組。Email input 有 `type="email"`、`required`、`aria-label="Email"`。
- 提交事件 inline 阻止預設送出，不呼叫 API；按鈕文字改為「已收到,我們會盡快聯繫」。輸入欄不清空，也沒有重置按鈕或成功訊息區。

### 4.8 Footer

- 深藍黑底，頂部藍色透明分隔線，桌面三欄、700px 以下單欄。
- 第一欄：品牌名稱 `藍圖咖啡 BLUEPRINT COFFEE`、標語「用可被驗證的方式,沖出誠實的一杯咖啡。」、地址「台北市大安區手沖街 92 號」、營業時間「週三至週日 11:00–19:00」。
- 第二欄「探索」：品牌故事、沖煮藍圖、精選豆單錨點連結。
- 第三欄「聯繫我們」：預約體驗課連結、`mailto:hello@blueprintcoffee.tw`、Instagram `@blueprint.coffee`（目前連至 `#top`）。
- 底部版權文字：`© 2026 BLUEPRINT COFFEE LAB.` 與 `ALL BREWS ARE MEASURED.`，IBM Plex Mono、可換行排列。

## 5. 互動行為

### 5.1 行動版導覽

- `#navToggle` 點擊時切換 `#navLinks` 的 `.open` class。
- 同步將按鈕的 `aria-expanded` 設成目前開啟狀態 true/false。
- 點擊任一導覽連結後移除 `.open` 並將 `aria-expanded` 重設為 false。
- CSS 以 `max-height:0` 到 `320px` 動畫展開；選單採 absolute 定位於導覽列下方。

### 5.2 捲動顯示動畫

- `.reveal` 初始為透明並向下位移 18px，轉場 0.7 秒。
- 若瀏覽器支援 IntersectionObserver 且使用者未設定 reduced motion，觀察 `.reveal` 元素；進入視窗 15% 後加 `.in` 並停止觀察。
- 若不支援 IntersectionObserver 或使用者偏好減少動態，直接將 `.in` 加到全部元素。
- `prefers-reduced-motion: reduce` 下取消 reveal 動畫、讓 HTML 使用非平滑捲動。
- `.blueprint-plate`、品牌理念文字/規格表、流程標題/步驟、豆單、引言及 CTA 內容均使用 reveal class。

## 6. 響應式斷點摘要

| 斷點 | 行為 |
|---|---|
| `max-width: 960px` | 沖煮五步驟改兩欄；奇數/偶數步驟調整分隔線 |
| `max-width: 900px` | Hero 改單欄；豆單改兩欄 |
| `max-width: 860px` | 導覽改行動選單；品牌理念改單欄 |
| `max-width: 700px` | Footer 改單欄 |
| `max-width: 600px` | 豆單改單欄 |
| `max-width: 560px` | 沖煮步驟改單欄 |

頁面通用容器左右 padding 為 32px；Hero 格線容器也採 32px。需要在極窄螢幕檢查 Logo 中英文字與選單按鈕是否擠壓，以及 SVG 圖面縮放後的標註可讀性。

## 7. 無障礙與已知限制

- 已提供 `lang="zh-Hant"`、viewport、語意 header/nav/section/footer、V60 SVG 的 role 與 aria-label、表單欄位 aria-label、必填與 email 型別驗證、行動選單 aria-expanded、按鈕 focus-visible 樣式及 reduced-motion 支援。
- 行動選單沒有 Escape 鍵關閉、焦點移動/陷阱或選單外點擊關閉；按鈕名稱固定為「開啟選單」，開啟後未切換成「關閉選單」。
- CTA 表單只在瀏覽器端改按鈕文字，沒有寄信、預約資料儲存、格式錯誤自訂提示或伺服器回覆狀態。
- Google Fonts 仰賴網路，雖有 generic fallback；其餘圖像為 inline SVG，沒有遠端圖片相依。
- 頁面無商品購物車、價格選項、篩選器或實際電商功能；豆單是靜態展示。
- CSS 的 `header` sticky 規則作用於唯一外層 header（導覽），Hero 本身是 section，不會固定。
- 文案標點混用半形逗號及全形中文標點，後續如需統一編輯風格，可明確制定全站標點規則。

## 8. 修改定位

| 修改需求 | 位置 |
|---|---|
| 網頁語言、標題、字型 | `<head>` 的 lang、title、Google Fonts link |
| 品牌色與最大內容寬度 | CSS `:root` |
| 導覽項目、手機選單 | `<header><nav>`、`.nav-links`、`#navToggle` 及其 click handler |
| Hero 文案/CTA | `section#top` HTML；背景格線由 `.hero` CSS 控制 |
| V60 技術圖及參數標註 | `.blueprint-plate` 內 inline SVG |
| 品牌理念/規格表 | `section#about` |
| 五個沖煮步驟 | `section#process` 的 `.step` 元素 |
| 商品名稱/風味/價格/比例 | `section#beans` 的 `.bean-card` |
| 顧客引言 | `section#quote` |
| 預約表單行為 | `section#cta` form 的 inline onsubmit |
| 地址/營業時間/Email/社群 | `footer` 的 `.footer-grid` |
| 入場顯示動畫 | `.reveal`/`.reveal.in` CSS 與 IntersectionObserver script |
| 響應式版面 | 各 CSS `@media` 區塊 |

## 9. 修改後驗收清單

- [ ] 頁面識別為 Blueprint Coffee，語言、Title 及品牌主張一致。
- [ ] 錨點 `#top/#about/#process/#beans/#quote/#cta` 均存在並由導覽或 CTA 正確連結。
- [ ] 桌面導覽 sticky；860px 以下行動選單可開關，`aria-expanded` 狀態與選單一致，點選連結後收合。
- [ ] Hero 保持藍圖格線、主張文案、雙 CTA 和可讀的 V60 SVG 參數圖；900px 以下改單欄。
- [ ] 品牌規格表共五項；沖煮流程共五步；商品豆單共三款且名稱、產區、比例與價格正確。
- [ ] 900/860/700/600/560px 斷點下各區欄數與選單狀態符合規格。
- [ ] CTA Email 欄位可使用瀏覽器原生 email/required 驗證；提交只顯示前端示意文字，不應誤判為已完成實際預約。
- [ ] reduced-motion 偏好下無 reveal 位移動畫並停用平滑捲動；一般模式下元素進入視窗後顯示。
- [ ] 以鍵盤測試按鈕焦點樣式、選單與表單操作；手機寬度檢查文字、參數 SVG 及 Footer 不溢位。
