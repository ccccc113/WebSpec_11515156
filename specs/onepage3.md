# 暮光咖啡 Twilight Coffee｜完整網頁規格

> 規格來源：`WebPage_11515156/onepage/index.html`（UTF-8）。本文件記錄目前 HTML、CSS、JavaScript 與內容，以供後續精確修改及驗收。購物、訂閱及結帳皆為前端示範，未連接商務後端。

## 1. 專案概要

| 項目 | 現況 |
|---|---|
| 品牌 | 暮光咖啡 Twilight Coffee |
| 網站型態 | 單頁品牌介紹、咖啡教育、豆單選購與手沖資訊頁 |
| 語言 | 繁體中文，`lang="zh-TW"`，UTF-8 |
| 對象 | 手沖咖啡愛好者、希望了解產區風味並挑選日常精品豆的消費者 |
| 核心目標 | 介紹品牌與咖啡知識、展示六款豆子、提供粉水比計算、引導商品加入購物車 |
| 技術 | 單一 HTML5 檔案，內嵌 CSS 和原生 JavaScript，無框架/建置流程 |
| 外部資源 | Google Fonts（Cinzel、Noto Sans TC、Noto Serif TC）；Hero、商品、評價及購物車圖片來自 Unsplash |
| 儲存 | 無持久化；購物車及表單狀態只存在當前頁面記憶體 |

## 2. Head 與視覺系統

### 2.1 Head

- Title：`暮光咖啡 Twilight Coffee ｜ 手沖咖啡豆介紹與嚴選專門店`。
- Meta description 說明為手沖喜好者嚴選中階豆，介紹世界產區風土、處理法與風味。
- Google Fonts：Cinzel 600/700、Noto Sans TC 300/400/500/600/700、Noto Serif TC 500/600/700/900；含 Google Fonts preconnect。
- viewport 使用 device-width、initial-scale 1。

### 2.2 色彩變數

| 變數 | 色碼 | 用途 |
|---|---|---|
| `--twilight-forest` | `#143321` | 深森林綠、標題及深色視覺 |
| `--twilight-dark` | `#0d2216` | 極深綠、導覽/深底 |
| `--primary-green` | `#204e33` | 品牌主綠、按鈕及價格 |
| `--olive-green` | `#356747` | 橄欖綠、次要強調 |
| `--sage-accent` | `#5b926f` | 鼠尾草綠、hover/裝飾 |
| `--mint-light` | `#eaf3ed` | 淺薄荷底 |
| `--mint-soft` | `#f2f7f4` | 卡片及柔和底色 |
| `--dusk-amber` | `#d89f3d` | 琥珀金 CTA、徽章、價格 |
| `--dusk-amber-hover` | `#bf892e` | 琥珀 hover |
| `--dusk-cream` | `#faf5ea` | 奶油色輔助色 |
| `--bg-white` | `#fff` | 白底 |
| `--bg-light` | `#f7faf8` | 頁面淺底 |
| `--bg-card` | `#fff` | 卡片底 |
| `--border-light` | `#e0eae2` | 淺色分隔線 |
| `--text-main` | `#182b20` | 主文字 |
| `--text-muted` | `#577061` | 次要文字 |
| `--text-light` | `#f2f7f3` | 淺文字 |
| `--text-white` | `#fff` | 白字 |

字體：內文 Noto Sans TC、中文標題 Noto Serif TC、英文眉標/數字 Cinzel。全域 border-box/reset；HTML 平滑捲動、16px 根字級；Body 行高 1.7、水平溢位隱藏。`.container` 最大 1200px、視窗兩側至少各 24px；`.section` 上下 padding 95px。主要標題使用 `clamp()` 響應縮放。按鈕有綠/金漸層、描邊等變體及 hover 位移/陰影。共用陰影三級、6/12/20/9999px 圓角及 0.3 秒轉場。

## 3. 頁面結構與錨點

```text
body
├── .top-bar：公告與快速連結
├── nav#navbar：品牌、主導覽、購物車及選購
├── header.hero：品牌主張、CTA、數據及推薦商品卡
├── section#beans-guide：咖啡知識與包裝標籤指南
├── section#beans-catalog：六款商品與分類篩選
├── section#pour-calc：粉水比計算器與沖煮指南
├── section#starter-flight：初嚐探索組促銷
├── section#reviews：顧客評價
├── section#faq：常見問題
├── footer#contact：品牌、連結、訂閱、聯絡方式
├── #cartOverlay + aside#cartDrawer：購物車
├── #toastMsg：提示
└── #orderModal：結帳示意視窗
```

錨點：`#beans-guide`、`#beans-catalog`、`#pour-calc`、`#starter-flight`、`#reviews`、`#faq`、`#contact`。目前主要內容沒有 `<main>` 包覆。

## 4. 各區塊規格

### 4.1 公告與導覽

- 公告列深色 `#091a10`，左側「日常嚴選」badge、品牌定位及全館滿 NT$800 免運；右側連到知識、豆單、計算機。
- 導覽列 sticky top 0、z-index 1000，深綠半透明背景、12px blur、細綠底線。
- 左側圓形綠金漸層 SVG 咖啡圖示及「暮光咖啡 / TWILIGHT COFFEE」。桌面連結：咖啡豆介紹、熱銷豆款、手沖計算機、初嚐探索組、愛好者評價、常見問題。
- 右側圓形購物車按鈕顯示件數，另有琥珀色「立即選購」CTA。
- 768px 以下隱藏 `.nav-links`，沒有替代行動選單。

### 4.2 Hero

- 深綠漸層覆蓋 Unsplash 咖啡背景，min-height 85vh，白字；桌面左右雙欄。
- 標籤「專為手沖咖啡喜好者嚴選 ‧ 中階日常精品豆」；標題「暮色漸濃，咖啡飄香／每一口手沖都是溫潤治癒」，部分字金色。
- 品牌理念說明平價中階莊園豆、乾淨甜感與風味平衡；CTA「閱讀咖啡豆圖鑑」及「選購日常手沖豆」。
- 三個數據：NT$280+、100% 當季新鮮採收履歷豆、48hr 排程鮮烘快速宅配。
- 右側推薦卡：衣索比亞耶加雪菲潔蒂普 G1、水洗、淺中焙、海拔 1,950m；檸檬草、柑橘、白茶、高性價比；NT$340/200g，含加入購物車按鈕。
- 卡片有玻璃模糊效果、金色浮動徽章；hover 上移、圖片放大及邊框轉金。
 **右欄圖片**：不使用 CSS 插畫，使用既有圖片
- 檔案位置
- `images\hero.jpg`
- 使用 `<img>` 元素顯示
- 圖片寬度：400px
- 圖片高度：300px
- 

### 4.3 咖啡知識 `#beans-guide`

- 白底，眉標 `COFFEE KNOWLEDGE`，介紹手沖豆產區、處理法、烘焙火候。
- 三張桌面教育卡：
  1. 三大處理法：水洗（純淨明亮）、日曬（熟果甜香）、蜜處理（酸甜平衡）。
  2. 世界產區風味：非洲衣索比亞/肯亞、中美洲瓜地馬拉/哥斯大黎加、南美及亞洲巴西/印尼。
  3. 烘焙度與水溫：淺至淺中焙 90–92°C、中焙 88–90°C、中深焙 85–88°C。
- 下方深綠雙欄「如何解讀暮光咖啡豆包裝？」：品牌品質主張及一張模擬產銷標籤，包含 LOT、莊園、品種、海拔、處理、焙度及風味。

### 4.4 商品目錄 `#beans-catalog`

- 淺底、標題「熱門手沖咖啡豆系列」，說明六款中階豆以 200g 裝、下單後新鮮烘焙。
- 篩選按鈕：全部 `all`、明亮花果 `fruit`、堅果可可 `nutty`、圓潤平衡 `balanced`。
- 商品卡含圖片、徽章、產地、品名、說明、四項規格、風味 pills、現價/原價及選購按鈕；圖片區高 240px，hover 卡片上移、圖片放大。桌面三欄。

| # | 商品 | 分類 | 現價（原價） | 主要風味 |
|---|---|---|---:|---|
| 1 | 衣索比亞・耶加雪菲 潔蒂普 G1 | fruit | NT$340（400） | 水洗、淺中焙；檸檬草、柑橘、白茶、蜂蜜 |
| 2 | 瓜地馬拉 高地莊園經典水洗花神 | nutty、balanced | NT$320（380） | 中焙低酸；烤堅果、牛奶巧克力、橙皮、焦糖 |
| 3 | 巴西 摩吉安娜黃波旁日曬 | nutty | NT$280（330） | 中焙；榛果花生、黑巧克力、黑糖、低酸 |
| 4 | 哥倫比亞 聖奧古斯丁水洗小農精選 | fruit、balanced | NT$320（380） | 淺中焙；紅蘋果、黑李、紅糖、多汁果感 |
| 5 | 印尼 蘇門答臘綠寶石曼特寧 G1 | nutty | NT$340（400） | 濕刨法、中深焙；杉木、黑巧克力、甘草 |
| 6 | 暮光經典日常手沖・靜謐之境 | balanced | NT$260（320） | 中焙拼配；焦糖太妃、柑橘、烤杏仁、平衡 |

商品圖片皆為 Unsplash 外部 URL；購物車加入資料由按鈕 inline `addToCart(name, price, img)` 提供。篩選依 `data-category` 字串是否包含所選分類。
**影片崁入**

- 使用 `<iframe>` 元素顯示
- Youtube編號：hMOYa4EBntI
- 寬度：560px
- 高度：315px

### 4.5 粉水比計算器 `#pour-calc`

- 計算卡及三步沖煮指南；1024px 以下改單欄。
- 粉量 number input 預設 15g、min 10、max 40；比例選項 1:15（預設）、1:14、1:16。
- 總水量 = 四捨五入（粉量 × 比例）；悶蒸水量 = 四捨五入（粉量 × 2）。初始結果 225ml、30ml；輸入或選項變更即時更新。
- 三步：悶蒸 30–35 秒；前段繞圈至總水量 60%；後段中心補水，避免尾段木質雜味。

### 4.6 初嚐探索組 `#starter-flight`

- 深綠促銷卡；主文案介紹耶加雪菲、瓜地馬拉、巴西黃波旁及經典特調各 100g。
- 優惠碼 `TWILIGHT80` 首購折 NT$80；按鈕透過 Clipboard API 複製。
- 清單：4 款現烘豆、沖煮指南/風味輪、滿額免運、7 天風味不滿意退換保證。
- 探索禮盒 4×100g，售價 NT$599、原價 NT$760，標示 78 折；加入購物車按鈕並標示 48 小時排烘出貨。

### 4.7 顧客評價 `#reviews`

- 標題「手沖愛好者真實好評回饋」，副文稱超過 3,000+ 杯居家手沖。
- 三張五星卡：王小姐 Emily（上班族、耶加雪菲回購）、劉先生 Chris（咖啡烘焙喜好者、重視產區及花神）、黃先生 Ray（工程師、日常配方）。包含頭像、評論、姓名及身份。

### 4.8 常見問題 `#faq`

四題：中階豆與競標豆差異；烘焙後養豆及保存；代客研磨；運費與到貨。內容包括烘焙後第 4–7 天開始喝、開封 30–45 天內飲用、滿 NT$800 免運、未滿運費 NT$65、48 小時內排烘出貨及出貨後約 2–3 工作天到貨。第一題初始展開，點擊題頭只展開一題；再次點同題可全部收合。題頭目前為可點擊 div。

### 4.9 Footer `#contact`

- 桌面四欄：品牌描述及手工剔瑕主張；咖啡豆系列連結；手沖小學堂連結；訂閱風味周報、聯絡資料。
- 訂閱欄位為 email，按鈕呼叫 `subscribeNewsletter()`；Footer 聯絡地址台北市大安區溫州街 22 號、`hello@twilightcoffee.com.tw`。
- 底部顯示 ©2026、作業用途、學號 11515156、學生陳孟宣及規格說明。
- 地址動作：點擊 台中市西屯區僑光路 100 號 時，連結至 Google Maps：https://www.google.com/maps/search/?api=1&query=僑光科技大學

### 4.10 購物車與狀態層

- 右側購物車抽屜搭配全頁遮罩；頂部標題/關閉鈕，中間商品清單和免運提示，底部小計、結帳按鈕及配送說明。
- 初始 cart 兩品：耶加雪菲 NT$340×1、瓜地馬拉花神 NT$320×1；初始數量 2、小計 NT$660。NT$800 免運門檻。
- 數量加減，減至 0 即刪除；可單獨刪除；頂部 badge、總額及運費差額即時更新。空車顯示空購物車訊息。
- 結帳空車使用 alert；非空則顯示示意訂單 Modal，關閉完成後清空購物車。訂單編號固定示例，不是真實交易。
- Toast 固定於畫面底部，顯示加入、刪除、優惠碼、訂閱等操作訊息，約 2.5 秒後消失。

## 5. JavaScript 函式/行為

| 函式 | 行為 |
|---|---|
| `renderCart()` | 依 cart 產生購物車項目，更新件數、小計及免運狀態 |
| `updateQty(index, delta)` | 更新數量；小於等於 0 時移除 |
| `removeItem(index)` | 移除商品、重繪及顯示 Toast |
| `addToCart(name, price, img)` | 依名稱部分比對合併數量或新增商品，提示成功 |
| `openCart()` / `closeCart()` | 開關遮罩及購物車抽屜 |
| `checkoutOrder()` | 空車警告；有商品則顯示完成示意視窗 |
| `closeOrderModal()` | 關閉 Modal、清空購物車 |
| `showToast(msg)` | 顯示 2.5 秒操作提示 |
| `copyCoupon()` | 複製 `TWILIGHT80`，成功/失敗皆提示 |
| `subscribeNewsletter()` | 僅檢查 email 是否含 `@`，顯示提示並清空；不送出資料 |
| `filterProducts(cat, btn)` | 更新 active 按鈕，依商品分類顯示或隱藏卡片 |
| `calculateBrew()` | 更新總注水及悶蒸水量 |
| `toggleFaq(header)` | 控制單題展開/收合 |

初始化執行 `renderCart()`、`calculateBrew()`。商品卡 onclick、FAQ onclick 為 inline handler；購物車清單以 template literal 建立 HTML。
## 6. 響應式規格

- `max-width:1024px`：Hero 置中單欄，教育卡及標籤指南單欄，商品兩欄，計算器及促銷卡單欄，Footer 兩欄。
- `max-width:768px`：主導覽連結隱藏；商品、評價、Footer 單欄；促銷 checklist 單欄。
- 沒有更窄斷點；section 保持 95px 垂直 padding，須留意小手機文字及按鈕是否溢位。

## 7. 無障礙與實作限制

- 有 `lang`、viewport、description、商品/評價圖片 alt、購物車按鈕 aria-label、計算器 label 關聯。
- button 全域 `outline:none`，未提供通用 focus-visible 替代；FAQ 題頭是 div，鍵盤操作及 ARIA 狀態不足。
- 抽屜/Modal 沒有完整 dialog 語意、焦點管理、Escape 關閉及背景捲動鎖定；Toast 沒有 live region，badge 沒有 aria-live。
- Google Fonts/Unsplash 需網路；購物車無持久化。訂閱、優惠折抵、訂單、金流、物流皆未真正串接。
- 粉量 min/max 只在 HTML 控制介面，JS 未 clamp；購物車商品 template literal 直接插入 HTML，未來若資料來自不可信輸入需改用安全 DOM 建構。

## 8. 修改定位

| 修改項目 | 位置 |
|---|---|
| SEO/頁面名稱/字型 | `<head>` meta、title、Google Fonts |
| 色彩、字型、圓角、陰影、全域版面 | CSS `:root` 及基礎規則 |
| 公告及導覽 | `.top-bar`、`nav#navbar` |
| Hero 文案、背景與推薦品 | `.hero` 樣式及 `header.hero` HTML |
| 咖啡知識/包裝示例 | `#beans-guide` |
| 商品資料及分類 | `#beans-catalog` 各 `.product-card`；同步調整 data-category 和 onclick |
| 計算公式/選項 | `#coffeeDose`、`#brewRatio`、`calculateBrew()` |
| 促銷及優惠碼 | `#starter-flight`、`copyCoupon()`、加入購物車參數 |
| 免運門檻 | `renderCart()` 與公告、FAQ、購物車靜態文案同步修改 |
| 評價/FAQ/Footer | 對應 `#reviews`、`#faq`、`footer#contact` |
| 購物車/訂單示意 | `#cartDrawer`、`#orderModal` 及購物車函式 |
| 響應式與無障礙 | CSS media queries、button focus、FAQ/抽屜/Modal 語意 |

## 9. 驗收清單

- [ ] 品牌、SEO、主要錨點與頁面區塊順序正確。
- [ ] 商品共六款；篩選器分類結果正確，選購按鈕名稱/價格/圖片一致。
- [ ] 初始購物車 2 件、NT$660；增減/刪除後 badge、小計及 NT$800 免運提示正確。
- [ ] 15g、1:15 結果為 225ml 總水及 30ml 悶蒸水；變更輸入即時更新。
- [ ] 優惠碼複製與訂閱提示可見；兩者均不誤認為已完成真實交易/訂閱。
- [ ] FAQ 同時至多展開一題，初始第一題開啟。
- [ ] 空車結帳有警告；非空顯示示意 Modal，完成後清空。
- [ ] 1024px、768px 與窄手機下版面欄數、導覽及溢位符合預期。
- [ ] 使用鍵盤確認可見焦點；調整互動時補足 FAQ、Toast、購物車抽屜及 Modal 的語意和焦點管理。
