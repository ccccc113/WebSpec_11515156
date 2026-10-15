# 藍天咖啡網站｜逆向詳細規格

> 來源檔案：`WebPage_11515156/onepage/index.html`  
> 文件用途：將目前開啟之藍天咖啡單頁式網站完整逆向整理為規格文件，作為後續維護、精確修改、功能擴充與重製驗收之依據。  
> 來源版本 SHA-256：`02812C6C8C042A7809358F919E9871B1D31A2B5C90AFD3F1FCA2E2ADFFD4ADED`

---

## 1. 專案概要

| 項目 | 規格細節 |
| :--- | :--- |
| **品牌名稱** | 藍天咖啡（BLUE SKY COFFEE） |
| **網站類型** | 單頁式精品手沖咖啡品牌形象與商品展示網站 |
| **語系設定** | 繁體中文，HTML 宣告 `lang="zh-Hant"`，編碼 `UTF-8` |
| **目標受眾** | 喜愛單品手沖咖啡、重視產區風土與生活儀式感的咖啡愛好者 |
| **主要功能目標** | 傳達品牌哲學、展示當季精選單品咖啡豆、示範手沖工藝參數、收集風味通信電子報訂閱 |
| **技術架構** | 純原生 HTML5 + CSS3 + Vanilla JavaScript，無須任何建置打包工具 |
| **外部相依** | 僅透過 Google Fonts 載入線上字體，所有視覺圖形皆由純 CSS 繪製，無任何外部圖檔相依 |
| **品牌核心標語** | 「讓風味，在藍天下慢慢抵達。」 |

### 1.1 品牌語調與設計哲學
- **語調風格**：克制、溫柔、晴朗、深邃，避免侵略性推銷用語。
- **文案核心意象**：圍繞「慢、清晰、晴朗、風土、水流、回甘」等字詞展開。
- **英文排版規範**：眉題（Eyebrow）與標籤一律採用英文字母大寫、較小字級（8px ~ 12px）搭配寬字距（`letter-spacing: .1em ~ .18em`）。

---

## 2. 基礎文件與 SEO 規格

### 2.1 HTML 標頭設定
```html
<!doctype html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="藍天咖啡，為手沖咖啡愛好者挑選當季精品咖啡豆，讓每一杯都清澈、明亮、值得細品。">
  <title>藍天咖啡｜讓風味，慢慢抵達</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;600;700&family=Noto+Serif+TC:wght@600;700;800;900&family=Playfair+Display:wght@600;700&display=swap" rel="stylesheet">
</head>
```

### 2.2 全域重設與輔助樣式
- **盒模型**：`* { box-sizing: border-box; }`
- **平滑捲動**：`html { scroll-behavior: smooth; }`
- **文字平滑**：`-webkit-font-smoothing: antialiased;`
- **全域文字預設**：`16px/1.7 "Noto Sans TC", sans-serif`
- **無障礙焦點**：`:focus-visible { outline: 3px solid var(--sky); outline-offset: 4px; }`
- **版心容器**：`.wrap { width: min(1120px, calc(100% - 48px)); margin: 0 auto; }`（手機版降為 `calc(100% - 34px)`）

---

## 3. 視覺系統規格

### 3.1 色彩代碼 Token (`:root`)

| 變數名稱 | 色碼數值 | 用途與出處 |
| :--- | :--- | :--- |
| `--navy` | `#062742` | 深海軍藍，用於首屏背景、頁尾底色、訂閱區底色、深色按鈕文字 |
| `--blue` | `#0c5b95` | 品牌晴空藍，用於重點文字高亮（`.text-blue`）、區塊眉題、線條裝飾 |
| `--sky` | `#75c6e8` | 天空淺藍，用於焦點環、Hero高亮字、裝飾光暈、品牌外環 |
| `--mist` | `#eaf5f7` | 薄霧淡藍，用於選豆商品展示區塊（`#coffee`）底色 |
| `--cream` | `#fbfaf6` | 暖米白，用於網頁整體 `body` 預設背景底色 |
| `--ink` | `#122534` | 墨深藍，用於淺色區域主要內文文字 |
| `--muted` | `#607482` | 霧灰藍，用於次要輔助文字、段落說明 |
| `--line` | `#d7e4e8` | 淺灰藍細線，用於步驟框線與分割線 |
| `--sand` | `#e5b66b` | 暖沙金，用於主要行動按鈕（CTA）、Toast 左側標註線、hover 高亮 |
| `--shadow` | `0 18px 50px rgba(6, 39, 66, .13)` | 漂浮陰影，用於卡片與彈出提示 |

### 3.2 字體系統

| 用途 | 字型名稱 | 粗細權重 | 說明 |
| :--- | :--- | :--- | :--- |
| **主要內文、按鈕、導覽** | `Noto Sans TC` | 400, 500, 600, 700 | 具高辨識度的黑體，行高設定為 1.7 |
| **大標題、重點引言** | `Noto Serif TC` | 600, 700, 800, 900 | 具人文質感的宋體/明體，呈現手沖精品韻味 |
| **英文標章、數據、時間** | `Playfair Display` | 600, 700 | 經典襯線體，用於品牌標記 `B`、水溫 `92°C`、年份 `EST. 2025` 等 |

### 3.3 按鈕與連結規範
- **共通按鈕尺寸**：最小高度 50px，左右內距 23px，上下內距 10px，邊框圓角固定為 `2px`（保持俐落感，禁止大圓角）。
- **浮動回饋**：`:hover` 時套用 `transform: translateY(-2px);`。
- **沙金主按鈕 (`.button--sand`)**：底色 `#e5b66b`，文字 `#062742`；hover 時底色轉為 `#f1cb8b`。
- **白色描邊連結 (`.outline-link`)**：邊框 `rgba(255,255,255,.72)`，文字白色；hover 時反白為白底深藍字。
- **內頁錨點底線動畫**：導覽連結 hover 時，底線由右至左平滑展開至 100%（線條色為 `--sky`）。

---

## 4. 頁面資訊架構與區塊詳細規格

全站採用標準 HTML5 語意標籤組織，結構順序如下：

```text
body
├── header.site-header#top (頂部導覽列)
└── main
    ├── section.hero (首屏品牌主視覺)
    ├── section.story#story (品牌理念與哲學)
    ├── section.coffee#coffee (當季選豆商品展示)
    ├── section.brew#brew (沖煮日常三步驟)
    └── section.visit#visit (電子報訂閱 CTA)
├── footer.site-footer (頁尾資訊)
└── div.toast (動態提示浮窗)
```

---

### 4.1 頂部導覽列 (`.site-header`)

- **位置**：`position: absolute; top: 0; left: 0; width: 100%; z-index: 20;`
- **高度與邊界**：最小高度 78px，下邊框為 `1px solid rgba(255,255,255,.28)`。
- **左側品牌識別 (`.brand`)**：
  - 連結首頁頂端：`href="#top"`，無障礙標籤 `aria-label="回到藍天咖啡首頁"`。
  - 圓形印記 (`.brand-mark`)：29px × 29px 圓形，邊框 1px `--sky`，內部顯示英文大寫 `B`（字型 Playfair Display）。
  - 品牌文字 (`.brand-copy`)：
    - 中文：`藍天咖啡`（13px，字距 .08em，粗體 700）。
    - 英文：`BLUE SKY COFFEE`（8px，字距 .18em，半透明 0.7）。
- **手機漢堡按鈕 (`.menu-toggle`)**：
  - 屬性：`type="button"`、`aria-controls="navLinks"`、`aria-expanded="false"`、`aria-label="開啟導覽選單"`。
  - 圖示切換：預設顯示 `☰`，選單展開時切換為 `×`。
  - 斷點控制：桌面版隱藏（`display: none;`），螢幕寬度 `<= 820px` 時顯示。
- **選單連結清單 (`#navLinks.nav-links`)**：
  1. `我們的故事` → 錨點 `#story`
  2. `本季選豆` → 錨點 `#coffee`
  3. `沖煮日常` → 錨點 `#brew`
  4. `訂閱風味通信`（外框型 CTA 按鈕）→ 錨點 `#visit`

---

### 4.2 首屏主視覺 (`.hero`)

- **背景氛圍**：深海軍藍底色（`--navy`），搭配純 CSS 打造之放射狀天空藍光暈與多重裝飾圓環。
- **最小高度**：桌面版 704px；垂直內距上 122px / 下 72px。
- **版面網格**：雙欄格線 `1.02fr : 0.98fr`，欄距 45px。
- **左欄文案規格**：
  - 眉題：`HAND BREWED · SLOWLY ROASTED`（顏色 `--sky`）。
  - 主標題（H1）：`讓風味，在<span>藍天</span>下慢慢抵達。`（「藍天」套用高亮色 `--sky`，字級 `clamp(42px, 5.5vw, 68px)`）。
  - 導言說明（`.hero-lede`）：`藍天咖啡為喜歡手沖的您，挑選值得細品的單一產區咖啡豆。從第一縷花香，到最後一口回甘，每一杯都有屬於自己的晴朗天氣。`
  - 動作按鈕群：
    - 主按鈕：`探索本季咖啡豆 →`（`.button--sand`，連至 `#coffee`）。
    - 次按鈕：`認識藍天`（`.outline-link`，連至 `#story`）。
  - 品牌創立註記：`TAIPEI · TAIWAN · EST. 2025`（字型 Playfair Display）。
  - 捲動引導：左下角錨定 `SCROLL TO DISCOVER`，前置 38px 天空藍細線。
- **右欄 CSS 幾何插畫 (`.hero-art[aria-hidden="true"]`)**：
  - 包含元素：旭日圓環（`.sun`）、後山遮罩（`.mountain--back`）、前山幾何（`.mountain`）、地平線斜角（`.horizon`）。
  - 咖啡分享壺（`.coffee-vessel`）：純 CSS 拼接壺頸（`.vessel-neck`）、壺身水感高光漸層（`.vessel-body`）與透明握把（`.vessel-handle`）。
  - 水溫指標標籤（`.art-label`）：`92°C`（Playfair 22px）搭配「理想水溫 / 細細喚醒香氣」文字。

---

### 4.3 品牌故事與哲學 (`.story#story`)

- **背景**：純白底色（`#ffffff`），上下內距 118px。
- **排版**：雙欄格線 `.9fr : 1.1fr`，欄距 `clamp(45px, 8vw, 105px)`。
- **左欄視覺印記 (`.story-visual.reveal`)**：
  - 品牌圓形鋼印章（`.seal`）：直徑 310px 圓環，同心圓細線與虛線雙層裝飾。內部核心為 `B` 標誌，文字為「慢一點，更清楚。」與英文字「LET THE FLAVOUR SPEAK」。
  - 懸浮深藍備忘小卡（`.blue-note`）：寬度 235px 深藍資訊卡，眉題 `BLUE SKY NOTE`，引言文字「一杯好咖啡，從來不是匆忙完成的事。」
- **右欄敘事文案 (`.story-copy.reveal`)**：
  - 眉題：`OUR PHILOSOPHY`（品牌晴空藍）。
  - 標題（H2）：`在一杯之間，看見產地的<span class="text-blue">晴朗</span>。`
  - 段落一：`我們相信，精品咖啡的美好不該被複雜掩蓋。以小批次烘焙留住豆子的個性，再用穩定、誠實的手沖，讓風土與時間在杯中變得清晰。`
  - 段落二：`給懂得放慢腳步的人，也給每一個想重新認識咖啡的人。`
  - 底部連結：`看看我們如何沖煮 →`（連至 `#brew`，具底線懸浮動畫）。

---

### 4.4 本季選豆商品展示 (`.coffee#coffee`)

- **背景**：薄霧淡藍底色（`--mist`），上下內距 111px / 120px。
- **區塊標題**：
  - 眉題：`SEASONAL SELECTION`。
  - 標題（H2）：`今天，想喝哪一片<span class="text-blue">藍天</span>？`
  - 說明：`三款當季單品，為不同的晨光、午後與靜夜而選。`
- **商品卡網格 (`.coffee-grid`)**：3 欄等寬排列，間距 19px。
- **商品卡片詳細資料**：

| 卡片編號 | 背景底色 | 調性標籤 (`.card-top`) | 產區標示 (`.origin`) | 咖啡豆名稱 (`h3`) | 風味特徵 (`.flavour`) | 定價 (`.price`) | 按鈕 `data-coffee` |
| :---: | :---: | :--- | :--- | :--- | :--- | :---: | :--- |
| **01** | `--navy` (`#062742`) | `01 / BRIGHT` | ETHIOPIA · YIRGACHEFFE | **衣索比亞・耶加雪菲** | 白花、佛手柑、蜂蜜 | NT$ 520 / 200g | `衣索比亞・耶加雪菲` |
| **02** | `#106396` | `02 / JUICY` | KENYA · KIRINYAGA | **肯亞・祈安布** | 黑醋栗、洛神、葡萄柚 | NT$ 580 / 200g | `肯亞・祈安布` |
| **03** | `#164c68` | `03 / ROUND` | COLOMBIA · HUILA | **哥倫比亞・慧蘭** | 黃桃、焦糖、可可尾韻 | NT$ 460 / 200g | `哥倫比亞・慧蘭` |

- **卡片細節規格**：
  - 最小高度 384px，卡片內部均有右下角 260px 裝飾性同心同心圓光暈。
  - 卡片底部為價格與無背景文字按鈕 `加入收藏 ＋`。
  - 按鈕 hover 時邊框與文字轉為沙金色（`--sand`）。
  - 點擊按鈕觸發 Toast 通知，將該豆款名稱帶入回饋訊息。

---

### 4.5 沖煮日常工藝 (`.brew#brew`)

- **背景**：純白底色（`#ffffff`），上下內距 118px。
- **排版**：雙欄格線 `.93fr : 1.07fr`，欄距 `clamp(42px, 8vw, 90px)`。
- **左欄手沖意象插畫 (`.brew-art.reveal`)**：
  - 高度 414px，背景為 136 度淺淡藍對角分割漸層。
  - 水波紋同心圓（`.water-rings`）與中心垂直注水線。
  - V60 梯形漸層濾杯幾何切角（`.dripper`）與分享壺圓弧底座（`.carafe`）。
  - 右下角參數小標：`V60 / 15G : 240ML` 與大字 `2'45''`（Playfair 24px）。
- **右欄沖煮步驟清單 (`.brew-copy.reveal`)**：
  - 眉題：`A QUIET RITUAL`。
  - 標題（H2）：`把時間交給水，讓咖啡說<span class="text-blue">自己的話</span>。`
  - 說明：`不需要繁複儀式，只要三個安靜的步驟。每一個參數，都是為了讓你更靠近豆子原本的樣子。`
  - 三步驟清單（`.brew-steps`）：

| 步驟序號 | 步驟標題 | 步驟詳細指引 |
| :---: | :--- | :--- |
| **01** | **研磨，先聞見期待** | 15g 中細研磨，讓香氣從指尖開始展開。 |
| **02** | **悶蒸，等待第一個呼吸** | 以 92°C 熱水浸潤 30 秒，喚醒甜感與層次。 |
| **03** | **注水，保持自己的節奏** | 穩定畫圈，讓 240ml 的清澈在 2 分 45 秒完成。 |

- **排版結構**：每個步驟為左側 52px 數字（Playfair 24px 晴空藍）與右側標題/內文組成的網格列，上下皆有淺灰藍分割線。

---

### 4.6 電子報訂閱通信 (`.visit#visit`)

- **背景**：深海軍藍（`--navy`），上下內距 108px / 113px，文字置中。
- **裝飾**：左右外圍各有一顆 390px 半透明大型光暈圓環。
- **內容規格**：
  - 眉題：`THE BLUE SKY LETTER`（天空藍）。
  - 標題（H2）：`把下一杯好咖啡，寄到你的日常裡。`
  - 說明：`每月一封風味通信，分享新豆、沖煮靈感與只給會員的小小驚喜。`
  - 訂閱表單（`#subscribeForm`）：
    - 桌面版為單列水平組合框，高度 58px，白色細邊框。
    - 輸入框：`type="email"`、`aria-label="電子郵件地址"`、`placeholder="your@email.com"`、`required` 屬性。
    - 提交按鈕：沙金色背景、深海軍藍文字，標籤為「訂閱風味通信」。
    - 提交行為：攔截原生跳頁，清空輸入框，呼叫 Toast 提示。

---

### 4.7 頁尾資訊 (`.site-footer`)

- **背景**：極深墨藍（`#031c31`），文字顏色 `rgba(255,255,255,.68)`。
- **網格版面**：3 欄比例 `1.45fr : 0.8fr : 1fr`，欄距 55px，底部分隔留白 48px。
- **各欄內容規格**：
  1. **品牌理念欄**：包含圓形 `B` 標章、品牌雙語名稱，以及「為喜愛手沖咖啡的你，留下 一段慢慢品味、微微放晴的時間。」
  2. **網站主題導覽欄**：標題「網站主題」（天空藍大寫 11px），包含 3 個內頁錨點連結（我們的故事 `#story`、本季選豆 `#coffee`、沖煮日常 `#brew`）。
  3. **聯絡資訊欄**：標題「聯絡我們」（天空藍大寫 11px），包含電子郵件連結 `hello@bluesky.coffee`、實體地址 `<address>台中市西屯區僑光路 100 號</address>`、營業時間 `每日 10:00 — 19:00`。
- **底部版權列 (`.footer-bottom`)**：
  - 上方帶有 `1px solid rgba(255,255,255,.17)` 分割線。
  - 左側版權宣告：`© 2025 BLUE SKY COFFEE. ALL RIGHTS RESERVED.`
  - 右側品牌口號：`BREW SLOW · LIVE BRIGHT`（Playfair 10px）。

---

## 5. 互動行為與 JavaScript 規格

本頁面所有邏輯包覆於立即執行函式運算式（IIFE）中，完全不污染全域命名空間。

### 5.1 手機版漢堡導覽切換
1. 點擊 `.menu-toggle` 按鈕時：
   - 切換 `.nav-links` 的 `.open` class。
   - 動態更新 `aria-expanded` 屬性（`true` / `false`）。
   - 動態更新 `aria-label` 屬性（`"關閉導覽選單"` / `"開啟導覽選單"`）。
   - 按鈕文字由 `☰` 切換為 `×`。
2. 點擊選單內的任一連結時：
   - 自動調用 `closeMenu()`，移除 `.open` class，按鈕恢復為 `☰` 與 `aria-expanded="false"`。

### 5.2 收藏按鈕與 Toast 提示系統
- **HTML 結構**：`<div class="toast" role="status" aria-live="polite"></div>`
- **外觀位置**：右下角固定定位（`right: 22px; bottom: 22px`），深藍底色，左側具 3px 沙金裝飾線。
- **動作回饋**：
  - 點擊商品卡「加入收藏」按鈕：讀取 `button.dataset.coffee`，顯示：  
    `已將「{咖啡名稱}」加入你的收藏。`
  - 提交電子報表單：清空表單欄位，顯示：  
    `謝謝訂閱，下一封晴朗的風味通信即將寄出。`
- **停留時間**：提示訊息顯示 2,600ms（2.6 秒）後自動淡出；若連續觸發，先清理舊計時器（`clearTimeout`）並刷新文字。

### 5.3 視差與捲動進場動畫 (`.reveal`)
- **進場樣式**：預設 `.reveal` 為 `opacity: 0; transform: translateY(18px);`。
- **觸發樣式**：加入 `.visible` 後，於 0.65 秒平滑回復為 `opacity: 1; transform: translateY(0);`。
- **觀察機制**：使用 `IntersectionObserver`，觸發門檻值 `threshold: 0.12`。當元素進入視窗後立即解除觀察（`observer.unobserve`）。
- **降級處理**：若瀏覽器不支援 `IntersectionObserver` 或使用者啟用無障礙減少動態效果，所有元素直接套用 `.visible`。

---

## 6. 響應式斷點設計規範

### 6.1 平板裝置 (`@media (max-width: 820px)`)
- **導覽列**：
  - 漢堡按鈕顯示，導覽列改為絕對定位滿寬下拉選單。
  - 選單展開高度透過 `max-height: 0` 至 `max-height: 300px` 進行高度滑動動畫，底色使用 `#05233c`。
  - CTA「訂閱風味通信」按鈕於選單底部置中全寬排版。
- **首屏主視覺**：
  - 雙欄轉為單欄，上文下圖，最小高度維持 710px。
  - 插畫縮小為原本 72%（`transform: scale(.72)`），隱藏 `92°C` 水溫標籤與右下捲動提示。
- **品牌故事與沖煮日常**：雙欄全部轉為單欄，圖片置中，最大寬度 525px。
- **選豆商品卡**：轉為雙欄排列；第 3 張卡橫跨全欄（`grid-column: span 2`）。
- **頁尾**：轉為雙欄，品牌欄橫跨全欄。

### 6.2 行動電話 (`@media (max-width: 560px)`)
- **版心容器**：寬度調整為 `calc(100% - 34px)`。
- **首屏主視覺**：
  - 最小高度 680px，主標題文字字級收斂至 40px。
  - 咖啡壺插畫進一步縮小至 57%（`transform: scale(.57)`），底部微調防止破版。
- **各區塊留白**：故事、選豆、沖煮日常垂直留白由 118px 縮減至 76px。
- **選豆商品卡**：強制改為單欄卡片排列，最小高度調整為 330px。
- **訂閱表單**：由單列輸入框改為垂直堆疊排列，輸入框與按鈕各自佔滿 100% 寬度，高度 54px。
- **頁尾**：全部轉為單欄垂直堆疊，底部版權列文字改為上下各行排列。

### 6.3 減少動態效果支援 (`@media (prefers-reduced-motion: reduce)`)
- 全域取消平滑捲動：`html { scroll-behavior: auto; }`
- 消除所有過渡與動畫延遲：`transition-duration: .01ms !important; animation-duration: .01ms !important;`
- 所有進場元素立即顯示：`.reveal { opacity: 1; transform: none; }`

---

## 7. 無障礙與可用性標準 (A11y)

1. **語意層次**：嚴格依循 `H1`（首屏主標題）、`H2`（各區塊標題）、`H3`（商品卡與步驟名稱）標題層級，無跳級使用。
2. **螢幕閱讀器友善**：
   - 導覽區塊宣告 `aria-label="主要導覽"`。
   - 品牌連結具備 `aria-label="回到藍天咖啡首頁"`。
   - 純裝飾用幾何插圖容器皆明確加上 `aria-hidden="true"`。
   - 表單 Email 輸入框具備清楚的 `aria-label="電子郵件地址"`。
   - 動態回饋容器使用 `role="status"` 及 `aria-live="polite"`。
3. **鍵盤導覽**：所有互動連結與按鈕具備明確的藍色外框焦點提示（`outline: 3px solid var(--sky); outline-offset: 4px;`）。

---

## 8. 維護與修改指南

### 8.1 建議修改指引表

| 修改需求 | 建議修改位置與檔案片段 |
| :--- | :--- |
| **更換品牌名稱** | 修改 `<title>`、`<meta description>`、Header 中的 `.brand-copy` 與 Footer 版權文字。 |
| **更換主色調** | 修改 `:root` 中的 `--navy`、`--blue`、`--sky` 變數數值，全站自動連動。 |
| **調整咖啡豆品項與價格** | 修改 `#coffee` 區塊中 3 個 `.coffee-card` 的產區、名稱、風味描述、價格與 `data-coffee` 屬性。 |
| **更新手沖教學參數** | 修改 `#brew` 區塊中的 `.brew-caption`（濾杯/粉水比/時間）與 `.brew-steps` 3 個步驟內容。 |
| **串接真實電子報 API** | 修改 `<script>` 中 `#subscribeForm` 的 submit 事件監聽器，將 `event.preventDefault()` 後替換為 `fetch()` 請求，成功後調用 `showToast()`。 |

### 8.2 不可破壞的核心約束
- 必須保留 `#story`、`#coffee`、`#brew`、`#visit`、`#top` 錨點 ID，否則全站平滑捲動導覽將會失效。
- 必須保留商品按鈕上的 `data-coffee` 屬性，此為 JavaScript 抓取豆名傳遞至 Toast 的重要依賴。
- 避免引入外部不可靠之圖片連結，維持全站以純 CSS 向量幾何繪圖為原則，確保載入極速且離線依然可讀。

---

## 9. 驗收核對清單 (Checklist)

- [ ] HTML 宣告為 `<!doctype html>` 且 `lang="zh-Hant"`。
- [ ] 外部資源僅載入 Google Fonts（Noto Sans TC、Noto Serif TC、Playfair Display），無外部相依圖片。
- [ ] 包含完整 5 大核心區塊（Hero 主視覺、品牌故事、當季選豆、沖煮日常、訂閱通信）與 Header/Footer。
- [ ] 首頁主視覺包含純 CSS 幾何插畫（太陽、山嵐、咖啡壺與 92°C 標籤）。
- [ ] 本季選豆具備 3 款單品（衣索比亞・耶加雪菲 NT$520、肯亞・祈安布 NT$580、哥倫比亞・慧蘭 NT$460）。
- [ ] 點擊「加入收藏 ＋」會彈出對應名稱的 Toast 訊息並在 2.6 秒後淡出。
- [ ] 提交電子報表單會清空欄位並彈出感謝訂閱 Toast。
- [ ] 820px 以下行動選單能正常以漢堡圖示開關，點擊連結後自動收合。
- [ ] 560px 以下商品卡轉為單欄，訂閱表單垂直排列。
- [ ] 支援 `prefers-reduced-motion` 無障礙偏好設定。
