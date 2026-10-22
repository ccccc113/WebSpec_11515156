# 暮光咖啡網站｜逆向詳細規格

> 來源實作：`WebPage_11515156/outline/index.html`  
> 文件用途：依目前 HTML、CSS、JavaScript 與內容記錄網站實際規格，供後續精確修改、重製及驗收。本文區分靜態文案、前端示範行為與真正未串接的商務服務。

## 1. 專案概要

| 項目 | 現況 |
|---|---|
| 品牌名稱 | 暮光咖啡（TWILIGHT COFFEE） |
| 網站型態 | 單頁式咖啡品牌介紹、咖啡教育、商品目錄與前端購物流程示範 |
| 語系 | 繁體中文，`<html lang="zh-TW">`，UTF-8 |
| 目標受眾 | 手沖咖啡愛好者、想了解咖啡產區與處理法的日常消費者 |
| 核心目標 | 介紹咖啡知識與商品、按風味篩選商品、試算粉水比、展示探索組促銷、模擬購物車與結帳 |
| 技術 | 單一 HTML5 檔案，內嵌 CSS 與原生 JavaScript；不需要建置工具或後端即可瀏覽 |
| 外部資源 | Google Fonts 與多張 Unsplash 圖片；離線時外部圖片及字型可能無法載入 |
| 資料持久化 | 無；購物車、訂閱、訂單皆為瀏覽器記憶體內的示範狀態，重新載入即重置 |

## 2. 文件設定與設計系統

### 2.1 Head 與字體

- `meta description` 說明暮光咖啡為手沖愛好者嚴選中階精品豆，介紹產區風土、處理法與風味特色。
- Title：`暮光咖啡 Twilight Coffee ｜ 手沖咖啡豆介紹與嚴選專門店`。
- Google Fonts：Cinzel（600、700）、Noto Sans TC（300、400、500、600、700）、Noto Serif TC（500、600、700、900）；包含 Google Fonts preconnect。
- 內文及表單使用 Noto Sans TC；中文標題使用 Noto Serif TC；英文小標、金額與數字主要使用 Cinzel。

### 2.2 色彩 Token

| Token | 色碼 | 用途 |
|---|---|---|
| `--twilight-forest` | `#143321` | 深森林綠、主標題與深色區塊 |
| `--twilight-dark` | `#0d2216` | 極深綠、導覽背景及深色文字 |
| `--primary-green` | `#204e33` | 品牌主綠、主要按鈕及價格 |
| `--olive-green` | `#356747` | 橄欖綠、次要強調及 hover |
| `--sage-accent` | `#5b926f` | 鼠尾草綠、邊框及柔和強調 |
| `--mint-light` | `#eaf3ed` | 淺薄荷色底與圖示背景 |
| `--mint-soft` | `#f2f7f4` | 卡片、表單等柔和底色 |
| `--dusk-amber` | `#d89f3d` | 琥珀金 CTA、價格、標籤及圖示 |
| `--dusk-amber-hover` | `#bf892e` | 琥珀金互動深色 |
| `--dusk-cream` | `#faf5ea` | 奶泡白輔助色（目前用途有限） |
| `--bg-white` | `#ffffff` | 白色內容區 |
| `--bg-light` | `#f7faf8` | 全頁及商品區淺色底 |
| `--bg-card` | `#ffffff` | 商品卡底色 |
| `--border-light` | `#e0eae2` | 淺色邊框與分隔線 |
| `--text-main` | `#182b20` | 主要內文 |
| `--text-muted` | `#577061` | 次要說明文字 |
| `--text-light` | `#f2f7f3` | 淺色文字 token |
| `--text-white` | `#ffffff` | 白色文字 |

另定義三級森林綠陰影 `--shadow-sm/md/lg`、圓角 `6px / 12px / 20px / 9999px` 與 cubic-bezier transition。整體視覺為森林綠、薄荷綠、白色與琥珀金。

### 2.3 全域版面與共用元件

- CSS reset：所有元素與偽元素採 `border-box`，margin、padding 歸零。
- HTML 使用 `scroll-behavior: smooth`、基準字級 16px；body 行高 1.7、`overflow-x: hidden`、字體平滑。
- `.container` 寬度 `min(1200px, calc(100% - 48px))`，置中；`.section` 預設上下 padding 95px。
- `.eyebrow` 使用 Cinzel、大寫、字距 `.2em`、左右各一條 18px 裝飾線；`.amber` 變體改為琥珀金。
- `.section-title` 使用 Noto Serif TC，字級 `clamp(1.9rem, 3.4vw, 2.6rem)`；`.section-desc` 最大寬度 660px 並置中。
- `.btn` 為 inline-flex，預設 padding 13px 30px、圓角 6px。樣式包含綠色漸層、琥珀金漸層、白色描邊與綠色描邊。
- 按鈕全域規則設 `outline: none`；未見通用 `:focus-visible` 替代樣式，鍵盤焦點可見性需列為改善項。

## 3. 頁面資訊架構與錨點

頁面由公告列、sticky 導覽列、Hero、六個主要內容區、Footer、購物車抽屜、Toast、結帳示意 Modal 與 inline script 組成。主要內容未以 `<main>` 包覆。

```text
body
├── .top-bar（公告及快速連結）
├── nav#navbar（品牌、主導覽、購物車入口）
├── header.hero（品牌主視覺及推薦商品）
├── section#beans-guide（咖啡豆知識及包裝標籤指南）
├── section#beans-catalog（商品目錄及風味篩選）
├── section#pour-calc（粉水比計算器及沖煮步驟）
├── section#starter-flight（探索組促銷）
├── section#reviews（顧客評價）
├── section#faq（常見問題）
├── footer#contact（品牌、導覽、訂閱、聯絡方式）
├── #cartOverlay + aside#cartDrawer（購物車）
├── #toastMsg（操作提示）
└── #orderModal（結帳完成示意）
```

| 錨點 | 區塊 |
|---|---|
| `#beans-guide` | 咖啡豆介紹與知識 |
| `#beans-catalog` | 六款手沖豆目錄 |
| `#pour-calc` | 手沖粉水比計算器 |
| `#starter-flight` | 初嚐探索禮盒 |
| `#reviews` | 顧客評價 |
| `#faq` | 常見問題 |
| `#contact` | 頁尾聯絡與電子報 |

## 4. 區塊詳細規格

### 4.1 公告列與導覽列

- `.top-bar` 位於文件最上方，深色 `#091a10` 背景；左側「日常嚴選」badge、品牌定位、滿 NT$800 免運訊息，右側為咖啡豆介紹、當季豆單、沖煮計算機快速連結。
- `nav#navbar` 使用 sticky 定位、top 0、z-index 1000、深綠半透明背景與 12px blur；公告列不 sticky，捲動後會離開視窗。
- 品牌區為綠金漸層圓形 SVG 圖示及中英文品牌名稱「暮光咖啡 / TWILIGHT COFFEE」。品牌連結使用 `href="#"`。
- 桌面導覽：咖啡豆介紹、熱銷豆款、手沖計算機、初嚐探索組、愛好者評價、常見問題；右側另有購物袋及「立即選購」CTA。
- 購物袋按鈕 `#openCartBtn` 有 `aria-label="查看購物車"`，badge `#cartCount` 初始文字為 2。
- 768px 以下 `.nav-links` 設 `display: none`，未提供漢堡選單；小螢幕仍可看到購物袋與 CTA，但主要導覽無替代入口。

### 4.2 Hero 首屏

- 高度至少 `85vh`；以 Unsplash 咖啡照片搭配深綠多段漸層遮罩，文字白色。
- 桌面版 `.hero-grid` 為 `1.15fr / .85fr`、欄距 55px，左側文案、右側商品卡。
- Hero tag：「專為手沖咖啡喜好者嚴選 ‧ 中階日常精品豆」。
- H1：「暮色漸濃，咖啡飄香／每一口手沖都是溫潤治癒」，「每一口手沖」為琥珀金。
- 說明文字強調中階莊園豆、產區風土、乾淨甜感與日常陪伴。
- CTA：「閱讀咖啡豆圖鑑」連 `#beans-guide`；「選購日常手沖豆」連 `#beans-catalog`。
- 三項靜態數據：`NT$ 280+`（親民平價中階莊園豆）、`100%`（當季新鮮採收履歷豆）、`48hr`（排程鮮烘快速宅配）。
- 推薦卡為衣索比亞耶加雪菲潔蒂普 G1：水洗、淺中焙、海拔 1,950m；檸檬草、柑橘、白茶、高性價比；價格 NT$340 / 200g。CTA 呼叫 `addToCart()`。
- Hero 背景與推薦卡圖片均使用 Unsplash 遠端圖片；卡片 hover 上移、圖片放大。
- `max-width: 1024px` 時改單欄置中，Hero 文案與按鈕置中，推薦卡最大寬 440px。

### 4.3 咖啡豆知識 `section#beans-guide`

- 白色背景；置中眉題 `COFFEE KNOWLEDGE`、標題「手沖愛好者必讀：認識手裡的咖啡豆」及介紹段落。
- `.edu-grid` 桌機三欄，gap 30px；卡片淡薄荷底色、細邊框、12px 圓角、padding 34px 26px。hover 時上移、加陰影、背景轉白。
- 三張知識卡：
  1. **三大常見處理法**：水洗法（乾淨、花果酸明亮）、日曬法（熟果甜香、甜感厚實）、蜜處理（酸甜平衡、口感柔順）。
  2. **世界產區風味地圖**：非洲衣索比亞／肯亞花香、柑橘、黑醋栗；中美洲瓜地馬拉／哥斯大黎加花香堅果與蘋果；南美及亞洲巴西／印尼榛果、可可、焦糖與醇厚度。
  3. **烘焙度與手沖參數**：淺焙至淺中焙建議 90–92°C；中焙 88–90°C；中深焙 85–88°C。
- 下方 `.label-guide-box` 為深綠漸層雙欄區，左側說明如何看包裝，包含拒絕人工香精、兩次人工瑕疵剔除、單向排氣閥等品牌宣稱；右側虛線樣本標籤顯示 LOT #2026-TW、瓜地馬拉莊園、品種、海拔、處理、焙度與風味。
- 1024px 以下知識卡改單欄，標籤指南改單欄。

### 4.4 商品目錄 `section#beans-catalog`

- 背景 `--bg-light`；標題眉題 `SELECTION FOR POUR-OVER`，標題「熱門手沖咖啡豆系列」，說明頁面展示六款 200g 中階豆。
- 篩選按鈕：全部精選豆、明亮花果調（`fruit`）、堅果可可調（`nutty`）、圓潤平衡調（`balanced`）。按下後切換 active 樣式並依卡片 `data-category` 字串是否包含分類值顯示卡片；一款商品可同時屬於多類。
- 商品網格桌面三欄、1024px 以下兩欄、768px 以下單欄；圖片高度 240px，`object-fit: cover`。商品卡 hover 上移、加陰影、放大圖片。
- 每張商品卡包含產區、名稱、介紹、四項規格、風味 pill、現價、刪除線原價、選購按鈕。選購按鈕透過 inline `onclick` 將名稱、售價、Unsplash 圖片 URL 傳給 `addToCart()`。

| # | 分類 | 產區／品名 | 規格與風味重點 | 現價／原價 |
|---:|---|---|---|---:|
| 1 | `fruit` | 衣索比亞・耶加雪菲潔蒂普 G1 | 水洗、淺中焙、1,950m；檸檬草、柑橘、白茶、蜂蜜 | NT$340 / 400 |
| 2 | `nutty balanced` | 瓜地馬拉高地莊園經典水洗花神 | 水洗、中焙、1,700m；烤堅果、牛奶巧克力、橙皮、焦糖 | NT$320 / 380 |
| 3 | `nutty` | 巴西摩吉安娜黃波旁日曬 | 日曬、中焙、1,250m；榛果花生、黑巧克力、黑糖、低酸 | NT$280 / 330 |
| 4 | `fruit balanced` | 哥倫比亞聖奧古斯丁水洗小農精選 | 水洗、淺中焙、1,800m；紅蘋果、黑李、紅糖、多汁 | NT$320 / 380 |
| 5 | `nutty` | 印尼蘇門答臘綠寶石曼特寧 G1 | 濕刨、中深焙、1,500m；杉木、黑巧克力、甘草、醇厚 | NT$340 / 400 |
| 6 | `balanced` | 暮光經典日常手沖・靜謐之境 | 耶加雪菲＋瓜地馬拉拼配、中焙；焦糖太妃、熟成柑橘、烤杏仁 | NT$260 / 320 |

### 4.5 粉水比計算與沖煮指引 `section#pour-calc`

- 白色背景，上下以淺綠邊線區隔；標題眉題 `BARISTA CALCULATOR`，標題為「手沖黃金粉水比 ‧ 萃取計算機」。
- 桌機雙欄，gap 60px；1024px 以下改為單欄。
- `#coffeeDose` 為粉量 number input，預設 15g，HTML min 10、max 40；輸入事件呼叫 `calculateBrew()`。
- `#brewRatio` 選項：1:15（預設）、1:14、1:16；change 事件呼叫 `calculateBrew()`。
- 計算公式：`totalWater = Math.round(dose * ratio)`；`bloomWater = Math.round(dose * 2)`。無效或空值 fallback 為 15。初始輸出 225ml 總水量與 30ml 悶蒸水量。HTML min/max 沒有在 JS 中另行強制限制。
- 右欄三個步驟：悶蒸注粉重約 2 倍水、等待 30–35 秒；前段繞圈注至總量 60%；後段中心注水至總量並在液面下降前移開濾杯。
- 標題文案提及「分段沖煮排程」，實際程式僅計算總水量與悶蒸水量，沒有產生各段水量或時間排程。

### 4.6 探索禮盒促銷 `section#starter-flight`

- 深綠三段漸層底色；內含半透明深綠 `.promo-card` 雙欄面板。1024px 以下改單欄並縮小 padding。
- 眉題 `STARTER FLIGHT BOX`；商品為「暮光初嚐」四重產區探索組，耶加雪菲、瓜地馬拉、巴西黃波旁、經典特調各 100g。
- 促銷內容列出沖煮指南卡、風味輪、滿額免運與七天風味不滿意退換等文字宣稱。
- 優惠碼 `TWILIGHT80`；「複製優惠碼」呼叫 `copyCoupon()`，Clipboard API 成功時提示已複製，失敗時顯示代碼文字。
- 商品盒價格 NT$599、原價 NT$760、標示限時 78 折；立即選購呼叫 `addToCart()`。
- 優惠驗證、實際折抵、庫存、退款、物流和支付均未實作，以上為靜態促銷文案及前端模擬。

### 4.7 顧客評價 `section#reviews`

- 白底，標題眉題 `REPUTATION & FEEDBACK`，標題「手沖愛好者真實好評回饋」，副文標示超過 3,000 杯居家手沖。
- 三欄評價卡，768px 以下單欄。卡片含五星字元、評價文字、遠端 Unsplash 頭像、姓名及角色；hover 上移、加陰影。
- 三則內容主題依序為耶加雪菲回購、瓜地馬拉風味與商品資訊、暮光經典配方的日常飲用。均為靜態展示資料。

### 4.8 常見問題 `section#faq`

- 淡色背景、標題眉題 FAQ；內容容器最大寬度 820px，題目卡片垂直排列。
- 共四題：中階豆與競標豆差異、養豆與保存、代客研磨、運費與到貨時間。初始第一題有 `.active`。
- 點擊 `.faq-header` 執行 `toggleFaq(this)`：先移除全部 `.faq-item.active`，若原題不是展開狀態再展開該題，同時最多開啟一題。
- 題頭使用可點擊的 `div`，不是原生 button；沒有鍵盤操作語意或 `aria-expanded` 同步。

### 4.9 Footer `footer#contact`

- 深色 `#091a10` 背景、上方細邊框；桌面四欄比例 `1.4fr / 1fr / 1fr / 1.2fr`、gap 48px；1024px 以下兩欄，768px 以下單欄。
- 品牌欄含品牌圖示、暮光咖啡雙語名稱、品牌介紹及手沖調校／手工剔瑕宣稱。
- 咖啡豆系列連結導向 `#beans-catalog`，另有探索禮盒連 `#starter-flight`；手沖小學堂連至知識、計算器與 FAQ。
- 訂閱風味周報輸入框 `#newsEmail` 為 `type="email"`，但不在 form 中；按鈕 inline 呼叫 `subscribeNewsletter()`。函式僅檢查字串含 `@`，成功顯示「感謝訂閱！NT$80 折扣碼已寄至您的信箱」並清空輸入值；沒有寄送 Email 或保存訂閱。
- 聯絡資訊：台北市大安區溫州街 22 號（暮光概念烘豆所）、`hello@twilightcoffee.com.tw`。
- Footer 底列標示 © 2026、學號 11515156、學生陳孟宣及作業規格說明。

## 5. 購物車、提示與結帳示意

### 5.1 購物車初始狀態及版面

- 全域 `cart` 初始有兩筆各一件商品：耶加雪菲 G1 NT$340、瓜地馬拉水洗花神 NT$320；初始化後 badge 顯示 2、小計 NT$660。
- 抽屜寬度 `min(420px, 100%)`，由右側滑入；背景遮罩固定全頁並帶 blur。抽屜分成標題列、免運提示、可捲動商品清單與底部小計／結帳按鈕。
- 按 `#openCartBtn` 開啟；點擊遮罩或 X 執行 `closeCart()`。
- 商品列含縮圖、名稱、單價、加減數量及移除。數量降至 0 即刪除；移除按鈕會顯示 Toast。
- `addToCart(name, price, img)` 以 `item.name.includes(name)` 找既有商品並增加數量；否則新增 id=`Date.now()` 的品項，更新畫面並提示。加入商品不會自動打開抽屜。

### 5.2 小計與免運

- 件數為所有商品 qty 加總；小計為 price × qty 加總。
- 免運門檻 NT$800。達標顯示享有超商／宅配免運；未達標顯示距離門檻差額。
- 購物車清空時顯示空清單文案、badge 0、小計 NT$0、距離免運 NT$800。
- 頁面上方、FAQ 及抽屜免運文字皆為前端固定規則，未連接物流或正式運費計算服務。

### 5.3 結帳示意 Modal

- 空購物車按結帳會 `alert()` 提醒先選購。
- 非空時關閉抽屜並顯示 `#orderModal`。Modal 文字宣稱訂單成立，顯示固定編號 `TW-20261008-5521`；沒有後端訂單、付款、庫存或寄送作業。
- 點擊「繼續逛逛好豆」關閉 Modal、清空 `cart` 並重新繪製購物車。
- Modal 沒有 Escape 關閉、背景點擊關閉、dialog ARIA 語意或焦點管理。

### 5.4 Toast

- `#toastMsg` 固定在畫面底部中央，初始透明並向下位移 100px；`.show` 後顯示並回位。
- `showToast(msg)` 寫入 `#toastText`，加上 `.show`，2.5 秒後移除。連續觸發未清除舊 timer，舊計時器可能提早隱藏較新的訊息。
- Toast 用於加入商品、移除商品、複製優惠碼及訂閱提示；目前沒有 `role="status"` 或 `aria-live`。

## 6. JavaScript 函式與資料流

程式碼位於單一 inline `<script>`，函式宣告於全域，並由 inline HTML event handler 及事件監聽器呼叫；無模組化、IIFE 或後端 API。

| 函式 | 實際責任 |
|---|---|
| `renderCart()` | 依 cart 重建商品 HTML、件數、小計與免運狀態 |
| `updateQty(index, delta)` | 調整數量；小於等於 0 時移除，然後重繪 |
| `removeItem(index)` | 移除商品、重繪及 Toast |
| `addToCart(name, price, img)` | 依名稱部分比對合併或新增商品，更新並顯示 Toast |
| `openCart()` / `closeCart()` | 切換購物車遮罩與抽屜 `.active` |
| `checkoutOrder()` | 空車提示；非空顯示結帳示意 Modal |
| `closeOrderModal()` | 關閉示意 Modal、清空購物車並重繪 |
| `showToast(msg)` | 更新提示文字，顯示 2.5 秒後隱藏 |
| `copyCoupon()` | 複製固定優惠碼 `TWILIGHT80`，顯示成功或 fallback 提示 |
| `subscribeNewsletter()` | 用 `@` 子字串做簡易 Email 檢查、Toast 成功提示及清空欄位 |
| `filterProducts(cat, btn)` | 更新篩選按鈕 active 狀態，依 `data-category` 顯示／隱藏卡片 |
| `calculateBrew()` | 依粉量及比例計算總水量與悶蒸水量 |
| `toggleFaq(header)` | 單一展開 FAQ，其他題目收合 |

初始化時立即呼叫 `renderCart()` 與 `calculateBrew()`。商品清單 HTML 由 template literal 動態建構，再指定給 `innerHTML`。

## 7. 響應式版面

### 7.1 `max-width: 1024px`

- Hero 由雙欄改單欄、置中；說明置中，CTA 置中，統計列最大寬 500px，推薦卡最大寬 440px。
- 咖啡豆教育卡改單欄；包裝標籤指南改單欄。
- 商品網格改兩欄；粉水比計算區改單欄；促銷卡改單欄並縮小內距。
- Footer 改兩欄。

### 7.2 `max-width: 768px`

- `.nav-links` 隱藏，沒有行動版替代選單。
- 商品網格、評價網格、Footer 改單欄。
- 促銷 checklist 改單欄。

### 7.3 小螢幕現況

- 未定義 560px 等更窄斷點；主要 section 仍使用 95px 預設垂直留白、容器左右至少 24px。
- `.edu-details-list li`、包裝標籤欄位、促銷價格與按鈕、Footer newsletter 等較長內容需在窄螢幕實機確認是否擠壓或溢位。

## 8. 無障礙、外部依賴與已知限制

- HTML 有 `lang="zh-TW"`、viewport、description；商品與評價圖片有 alt；購物車開啟按鈕有 aria-label；計算器 label 與 input 透過 for/id 關聯。
- FAQ 題頭是 `div` 點擊事件，鍵盤與 ARIA 狀態不完整；數量加減與刪除按鈕沒有具體 aria-label。
- 全域 button `outline: none`，未提供全域 focus-visible 樣式，鍵盤焦點提示不足。
- 購物車抽屜及訂單 Modal 缺少 dialog 語意、焦點管理、Escape 鍵行為及背景捲動鎖定。
- Toast 缺少 live-region 語意；購物車數量 badge 沒有 aria-live。
- Unsplash 圖片及 Google Fonts 需要網路；頁面未提供本地圖片 fallback。背景 Hero 同樣使用外部 Unsplash URL。
- 購物車資料僅存在記憶體；結帳訂單編號固定，不代表實際訂單。
- 電子報只有簡易 `@` 檢查，無真正寄信或訂閱；優惠碼沒有結帳折抵邏輯；物流、免運、支付、退換承諾未連接實際服務。
- JavaScript 直接以 template literal 拼入商品資料至 `innerHTML`；若未來商品名稱、圖片等改為外部輸入，需做適當輸出跳脫或改用 DOM API。

## 9. 後續精確修改定位

| 修改需求 | 主要位置 |
|---|---|
| 品牌文字、SEO、字體 | `<head>` 的 description、title、Google Fonts URL |
| 色彩、字型、陰影、圓角 | `<style>` 開頭 `:root` token |
| 公告文字及導覽項目 | `.top-bar` 與 `nav#navbar` HTML |
| Hero 文案、背景及推薦商品 | `.hero` CSS、`header.hero` HTML、`addToCart()` 參數 |
| 咖啡知識與標籤樣本 | `#beans-guide` 的 `.edu-grid` 及 `.label-guide-box` |
| 商品名稱、分類、規格、價格 | `#beans-catalog` 各 `.product-card`；同步修改 `data-category` 與 onclick 傳參 |
| 篩選分類 | `.filter-tab` 的 `filterProducts()` 參數與商品 `data-category` |
| 粉水比選項及算法 | `#coffeeDose`、`#brewRatio`、`calculateBrew()` |
| 探索組價格或優惠碼 | `#starter-flight` 內容、加入購物車參數與 `copyCoupon()` 固定碼 |
| 免運門檻 | `renderCart()` 中的 800 常數、空車提示及頁面靜態文案；修改時需同步更新 |
| FAQ 問答 | `#faq` 的 `.faq-item` HTML；互動由 `toggleFaq()` 控制 |
| Footer 聯絡與電子報 | `footer#contact`；真實訂閱需新增後端／郵件服務 |
| 小螢幕導覽與鍵盤支援 | `@media (max-width: 768px)` 導覽規則、FAQ 語意、focus-visible 樣式 |
| 真實結帳 | 需新增訂單 API、金流、配送與錯誤狀態處理；目前流程只是前端示意 |

## 10. 驗收檢查清單

- [ ] `lang`、title、description、品牌名稱均符合暮光咖啡實作。
- [ ] 頁面區塊順序為公告、導覽、Hero、咖啡知識、商品目錄、計算器、探索組、評價、FAQ、Footer、購物車與提示層。
- [ ] 導覽／CTA 連結的所有錨點均存在，並注意 768px 以下主導覽目前隱藏。
- [ ] 商品清單包含六款商品，分類與四個篩選按鈕的結果相符。
- [ ] 初始購物車兩件商品、小計 NT$660；免運門檻 NT$800，新增／減少／刪除後件數與金額更新正確。
- [ ] 15g、1:15 計算結果為總水量 225ml、悶蒸 30ml；變更粉量或比例後即時更新。
- [ ] 優惠碼複製成功與失敗路徑均可顯示提示；電子報輸入無效時警告，有效時顯示前端成功提示並清空。
- [ ] FAQ 同時最多展開一題，初始第一題展開。
- [ ] 空車結帳會警告；非空結帳顯示示意 Modal；關閉後購物車清空。不得將其驗收為真實下單或付款。
- [ ] 1024px 與 768px 斷點下欄數與元件排列符合描述，並檢查較窄手機的長文字溢位。
- [ ] 以鍵盤操作時檢查焦點可見性；若修改無障礙，FAQ、Toast、抽屜與 Modal 的語意和焦點狀態需一併驗收。
